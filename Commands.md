# Commands

The complete command surface at HEAD. Every command makes exactly one HTTP
request; the endpoint each one calls is listed so you can reason about
permissions and rate limits.

## Global flags

| Flag | Values | Default | Notes |
|---|---|---|---|
| `--output` | `table`, `json` | `table` | Global; accepted anywhere on the line. Only `devices` and `events` have a table renderer — see [[Output Formats]] |
| `--help`, `-h` | | | Available on every command and subcommand |
| `--version`, `-V` | | | Prints the build's version string |

There are no other global flags. In particular there is no `--api-url`,
`--token`, `--profile`, `--verbose`, `--quiet`, `--timeout`, or `--no-color`
flag; the target and credential come from the environment only
(see [[Configuration]]).

## Summary

| Command | Method and path | Scope |
|---|---|---|
| `devices` | `GET /api/v1/devices` | read |
| `device <serial>` | `GET /api/v1/device/{serial}` | read |
| `device <serial> --module <m>` | `GET /api/v1/device/{serial}/modules/{m}` | read |
| `module <name>` | `GET /api/v1/{name}` | read |
| `events` | `GET /api/v1/events` | read |
| `health` | `GET /api/v1/health/live` | read |
| `health --ready` | `GET /api/v1/health/ready` | read |
| `archive <serial>` | `PATCH /api/v1/device/{serial}/archive` | admin |
| `unarchive <serial>` | `PATCH /api/v1/device/{serial}/unarchive` | admin |
| `delete <serial> --confirm` | `DELETE /api/v1/device/{serial}?confirm=true` | admin |
| `api-keys list` | `GET /api/v1/admin/api-keys` | admin |
| `api-keys create <name>` | `POST /api/v1/admin/api-keys` | admin |
| `api-keys revoke <key-id>` | `DELETE /api/v1/admin/api-keys/{key_id}` | admin |
| `admin cleanup-usage` | `DELETE /api/v1/admin/usage-history/cleanup` | admin |
| `admin clear-errors` | `DELETE /api/v1/admin/installs/clear-errors` | admin |
| `settings get` | `GET /api/v1/settings` | read |
| `settings set <json>` | `PUT /api/v1/settings` | internal secret |
| `raw <path>` | `GET <path>` | depends on the path |

Scopes are enforced by the API, not by the CLI. See [[Authentication]].

---

## devices

Lists the fleet. This is the only command besides `events` that renders a table
by default.

| Flag | Type | Default | Sent as |
|---|---|---|---|
| `--limit` | integer | server default (all) | `limit` |
| `--offset` | integer | none | `offset` |
| `--include-archived` | boolean flag | off | `includeArchived=true` |

The API accepts `limit` between 1 and 1000. The CLI does not validate the value
locally, so an out-of-range number reaches the server and comes back as a 422.

```
reportmate devices --limit 100 --offset 100
```

```
reportmate devices --include-archived
```

The table renderer reads `serialNumber`, `deviceName`, `platform` and `lastSeen`
from each row, and prints a `total:` line when the response carries one. Fields
the response does not include render as `-`.

## device

Shows one device by serial number. Output is always JSON regardless of
`--output`, because the document is deeply nested and has no useful table shape.

| Argument / flag | Required | Notes |
|---|---|---|
| `<serial>` | yes | Positional; the device serial number |
| `--module <name>` | no | Fetch only that module document |

```
reportmate device WS-0001
```

```
reportmate device WS-0001 --module hardware
```

The module name is passed straight through to
`/api/v1/device/{serial}/modules/{name}`; the CLI keeps no list of valid module
names and does not check it.

## module

Fleet-wide report for a module. Always prints JSON.

| Argument / flag | Required | Notes |
|---|---|---|
| `<name>` | yes | Path segment under `/api/v1/`. Leading and trailing slashes are trimmed |
| `--param KEY=VALUE` | no | Repeatable; appended as URL-encoded query parameters |

Because the name is a path fragment rather than an enum, nested reports work by
writing the slash yourself.

```
reportmate module hardware
```

```
reportmate module installs/full --param limit=100
```

Module endpoints the API exposes under `/api/v1/` include `hardware`,
`applications`, `installs`, `installs/full`, `network`, `security`,
`security/certificates`, `management`, `inventory`, `system`, `peripherals`,
`identity` and `profiles`. The CLI does not restrict you to that list — any
`/api/v1/<name>` GET route works, and an unknown one returns the API's 404.

A `--param` without an `=` is rejected before any request is made:

```
--param must be key=value, got: limit
```

## events

Recent fleet events, rendered as a table by default.

| Flag | Type | Default | Sent as |
|---|---|---|---|
| `--limit` | integer | server default (100) | `limit` |

```
reportmate events --limit 20
```

The table has Time, Serial, Kind and Message columns. Each is resolved from the
first key present in the row — time from `timestamp`, `ts` or `createdAt`;
serial from `serialNumber`, `device` or `deviceId`; kind from `kind`,
`eventType` or `status`. Messages longer than 80 characters are truncated to 77
plus an ellipsis. Use `--output json` when you need the untruncated message.

There is no `--offset`, `--type`, or date-range flag on this command even though
the API supports those query parameters. Reach them with `raw`.

## health

Checks the API. Always prints JSON.

| Flag | Endpoint |
|---|---|
| (none) | `/api/v1/health/live` |
| `--ready` | `/api/v1/health/ready` — the API also probes its database |

```
reportmate health --ready
```

Note that the CLI sends its credential on health requests like any other, and
refuses to run at all without one, so a failing `health` does not distinguish
"API is down" from "your credential is wrong". The error text tells you which
(see [[Troubleshooting]]).

## archive / unarchive

Archive or restore a device. Archived devices are excluded from `devices` unless
you pass `--include-archived`. Both take one positional serial and print the
API's JSON response.

```
reportmate archive WS-0001
```

```
reportmate unarchive WS-0001
```

## delete

Permanently deletes a device and its data. Irreversible.

| Argument / flag | Required | Notes |
|---|---|---|
| `<serial>` | yes | Positional |
| `--confirm` | yes in practice | Without it the CLI refuses before sending anything |

There is no interactive prompt. Without `--confirm` the command fails locally
with `refusing to delete WS-0001 without --confirm`; with it, `confirm=true` is
also sent as a query parameter to the API.

```
reportmate delete WS-0001 --confirm
```

## api-keys

Manages per-client API keys. All three subcommands print JSON and require the
admin scope.

`api-keys list` takes no arguments.

```
reportmate api-keys list
```

`api-keys create <name>` posts `{"client_id": <name>, "scopes": [...]}`. The
positional name is the client id / owner label.

| Flag | Repeatable | Default | Values |
|---|---|---|---|
| `--scope` | yes | `read` | `read`, `ingest`, `admin` |

```
reportmate api-keys create ci-reader
```

```
reportmate api-keys create fleet-ops --scope read --scope admin
```

The response contains the full secret. The API stores only a hash of it, so this
is the only time it is shown — capture it from this output or reissue the key.

`api-keys revoke <key-id>` takes the server-generated key id — the `id` field
from `api-keys create` or `api-keys list`, not the client name you chose and not
the full secret. Revocation is a soft delete on the API side; the key is marked
inactive and its audit trail is kept.

```
reportmate api-keys revoke k7d2f9a1
```

## admin

Two maintenance operations, both `DELETE` requests, both requiring the admin
scope. Both print JSON.

| Subcommand | Flag | Default | Server range |
|---|---|---|---|
| `cleanup-usage` | `--months` | 18 | 1–36 |
| `clear-errors` | `--days` | 10 | 1–365 |

`cleanup-usage` deletes usage-history rows older than the retention window.

```
reportmate admin cleanup-usage --months 12
```

`clear-errors` clears stale install errors and warnings recorded against devices
that have not been seen in the given number of days.

```
reportmate admin clear-errors --days 30
```

Neither has a dry-run flag or a confirmation prompt. Both run immediately.

## settings

Reads and replaces the server-side org settings document.

`settings get` needs only a normal read credential.

```
reportmate settings get
```

`settings set` is a **replace**, not a merge — whatever you send becomes the
whole document. It requires `REPORTMATE_INTERNAL_SECRET`; the API restricts
`PUT /api/v1/settings` to internal-service callers, so a scoped API key or the
shared passphrase cannot reach it even with the admin scope.

The argument is either a JSON object literal or `@` followed by a file path. It
is parsed locally first, so malformed JSON fails before the request.

```
reportmate settings set @settings.json
```

```
reportmate settings set '{"retentionMonths": 18}'
```

## raw

The escape hatch: GET any API path and print the JSON. Use it for endpoints the
CLI has no command for.

| Argument | Notes |
|---|---|
| `<path>` | Must start with `/`. Appended to `REPORTMATE_API_URL` verbatim |

```
reportmate raw /api/v1/events?limit=5&type=error
```

`raw` is GET-only — there is no way to POST, PUT, PATCH or DELETE an arbitrary
path. A path not starting with `/` fails locally with
`path must start with /, e.g. /api/v1/dashboard`. Nothing in the path is
encoded, so quote it in your shell when it contains `&` or `?`.
