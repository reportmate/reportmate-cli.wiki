# Getting Started

The shortest path from nothing to a fleet listing. You need a ReportMate API
you can reach and a credential for it.

## 1. Get the binary

Download the archive for your platform from the
[Releases page](https://github.com/reportmate/reportmate-cli/releases) and
extract the `reportmate` binary onto your `PATH`. See [[Installation]] for the
per-platform details and for building from source.

## 2. Point it at your API

The CLI is configured entirely through environment variables. Two are required:
the API base URL and one credential.

```
export REPORTMATE_API_URL=https://reportmate.example.com
export REPORTMATE_API_KEY=rm_ops_9f4c1d2b8a7e
```

On Windows PowerShell:

```
$env:REPORTMATE_API_URL = "https://reportmate.example.com"
$env:REPORTMATE_API_KEY = "rm_ops_9f4c1d2b8a7e"
```

Both must be set in every shell that runs the CLI — there is no config file and
no `login` command that persists anything. See [[Configuration]].

## 3. Check the connection

`health` hits the API's liveness endpoint. It is the cheapest way to confirm the
URL and credential are both good.

```
reportmate health
```

Add `--ready` to make the API also probe its database.

```
reportmate health --ready
```

## 4. List the fleet

```
reportmate devices --limit 20
```

You get a four-column table: serial, device name, platform, last seen. The
server's total, when it sends one, is printed underneath.

```
+---------+------------+----------+----------------------+
| Serial  | Name       | Platform | Last Seen            |
+=========+============+==========+======================+
| WS-0001 | design-01  | Windows  | 2026-09-03T14:02:11Z |
| WS-0002 | design-02  | Windows  | 2026-09-03T13:55:40Z |
+---------+------------+----------+----------------------+
total: 2
```

## 5. Look at one device

Pass a serial number. Device detail is deeply nested, so this always prints
JSON, whatever `--output` says.

```
reportmate device WS-0001
```

Narrow it to a single module document when you only care about one area:

```
reportmate device WS-0001 --module installs
```

## 6. Use it from a script

`--output json` is global and works on the two commands that have a table view.
Everything else is JSON already.

```
reportmate devices --output json | jq -r '.devices[].serialNumber'
```

Next: [[Commands]] for the full surface, [[Authentication]] for which credential
you need for which command.
