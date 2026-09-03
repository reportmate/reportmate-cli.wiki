# Output Formats

What each command prints, where it prints it, and what the process exits with.
This is the page to read before wiring the CLI into a script.

## The `--output` flag

`--output` is global and takes `table` or `json`, defaulting to `table`. It only
changes anything on two commands.

| Command | `--output table` | `--output json` |
|---|---|---|
| `devices` | Table | Pretty JSON |
| `events` | Table | Pretty JSON |
| every other command | Pretty JSON | Pretty JSON |

`device`, `module`, `health`, `archive`, `unarchive`, `delete`, `api-keys`,
`admin`, `settings` and `raw` have no table renderer and print JSON whatever you
pass. That is deliberate for `device` in particular — the document is deeply
nested and has no sensible column layout.

There is no CSV, YAML, TSV, or template output, and no `--fields` or `--columns`
selection. Reach for `jq` on the JSON.

## JSON output

JSON is pretty-printed with indentation and a trailing newline, and is the API
response body unmodified — the CLI does not unwrap, rename, or reshape it. If
serialization somehow fails, an empty line is printed rather than an error,
which is worth knowing if you ever see one.

```
reportmate devices --output json | jq -r '.devices[] | [.serialNumber, .platform] | @tsv'
```

Because the body is passed through untouched, the exact shape is the API's, not
the CLI's. Check the response against the API's OpenAPI document rather than
assuming a key exists.

## Table output

Tables are rendered with `comfy-table` in its default style: ASCII box drawing,
one header row, columns sized to content.

`devices` renders four columns.

| Column | Source key |
|---|---|
| Serial | `serialNumber` |
| Name | `deviceName` |
| Platform | `platform` |
| Last Seen | `lastSeen` |

The renderer accepts either a bare JSON array or an object with a `devices`
array. When the response carries a `total`, it is printed on its own line below
the table.

```
+---------+------------+----------+----------------------+
| Serial  | Name       | Platform | Last Seen            |
+=========+============+==========+======================+
| WS-0001 | design-01  | Windows  | 2026-09-03T14:02:11Z |
| WS-0002 | design-02  | Windows  | 2026-09-03T13:55:40Z |
+---------+------------+----------+----------------------+
total: 2
```

`events` renders four columns, each resolved from the first key present in the
row.

| Column | Keys tried, in order |
|---|---|
| Time | `timestamp`, `ts`, `createdAt` |
| Serial | `serialNumber`, `device`, `deviceId` |
| Kind | `kind`, `eventType`, `status` |
| Message | `message` |

Messages longer than 80 characters are truncated to 77 characters plus `...`.
Use `--output json` when you need the full text.

Any value that is missing, or that is not a JSON string, renders as `-`. A
numeric or boolean field therefore shows as `-` in the table even though it is
present in the JSON. If a table looks emptier than the data, check the JSON.

An unrecognised response shape produces a header row and no data rows rather
than an error, so an empty table is not proof of an empty fleet.

## Streams and exit codes

Data goes to stdout. Errors go to stderr, prefixed by `Error:`, and include the
method, path, HTTP status and the full upstream response body.

```
Error: GET /api/v1/devices -> 401 Unauthorized: {"detail":"X-API-Key was not recognized (sole credential presented)"}
```

| Exit code | Meaning |
|---|---|
| 0 | Success, including `--help` and `--version` |
| 1 | Any runtime failure — non-2xx response, network or TLS error, timeout, unparseable JSON, missing configuration, or a local guard such as a missing `--confirm` |
| 2 | Command-line parsing error, from `clap` |

There is no distinct exit code per HTTP status. A script that needs to tell a
404 from a 500 has to parse stderr.

## Piping

On Unix the CLI restores the default `SIGPIPE` disposition at startup, so
closing the pipe early terminates the process cleanly instead of panicking with
`failed printing to stdout: Broken pipe`. Note that the shell then reports the
signal exit status (typically 141) rather than 0.

```
reportmate devices --output json | head -20
```

Windows has no `SIGPIPE`; this is a no-op there.

## Empty and null responses

An HTTP success with an empty body prints `null`. That is a successful command,
not a failure — some mutation endpoints return nothing.
