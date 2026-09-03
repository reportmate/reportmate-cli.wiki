# Troubleshooting

Failure modes whose cause is visible in the source, with the text you will
actually see. Errors go to stderr prefixed with `Error:`; the exit code is 1 for
everything here except argument-parsing failures, which exit 2.

## `REPORTMATE_API_URL not set`

```
Error: REPORTMATE_API_URL not set (e.g. https://api.reportmate.app)
```

The variable is missing, or set to whitespace. Configuration loads before any
command runs, so this appears even for `health`. Export it — see
[[Configuration]].

## `no credential`

```
Error: no credential: set REPORTMATE_API_KEY (preferred) or REPORTMATE_PASSPHRASE
```

Neither credential variable is set. Note that setting one to an *empty* string
does not produce this message — it counts as present and is sent as an empty
header, which comes back as a 401 instead. Unset it rather than blanking it.

## 401 from every command

```
Error: GET /api/v1/devices -> 401 Unauthorized: {"detail":"X-API-Key was not recognized (sole credential presented)"}
```

The key is wrong, revoked, or truncated. Check that `REPORTMATE_API_KEY` holds
the complete `rm_<id>_<secret>` string — a shell that split it on an underscore
or dropped a quote is the usual cause. Remember `REPORTMATE_API_KEY` shadows
`REPORTMATE_PASSPHRASE` entirely, so a stale key blocks a working passphrase.

## 403 on an admin command

```
Error: PATCH /api/v1/device/WS-0001/archive -> 403 Forbidden: {"detail":"This credential lacks the required 'admin' scope."}
```

Your key is scoped `read`. The API derives the required scope from the method
and path: anything under `/admin`, and every PUT, PATCH and DELETE, needs
`admin`. Mint or use an admin-scoped key. See [[Authentication]].

## 403 on `settings set` with an admin key

`PUT /api/v1/settings` is restricted to internal-service callers, so the admin
scope is not enough. Set `REPORTMATE_INTERNAL_SECRET` for that command. Unset it
again afterwards — the CLI attaches it to every request, and the API treats it
as a full-access credential.

## 404 from `module` or `raw`

```
Error: GET /api/v1/hardwear -> 404 Not Found: {"detail":"Not Found"}
```

The CLI does not validate module names or raw paths; it concatenates and sends.
A typo, a module the API does not expose, or a path missing the `/api/v1`
prefix all land here. Confirm the path against the API's OpenAPI document.

## 422 on `--limit`

The API bounds `limit` to 1–1000 for both `devices` and `events`, and the CLI
performs no local range check, so an out-of-range value reaches the server and
returns a validation error. Same for `admin cleanup-usage --months` (1–36) and
`admin clear-errors --days` (1–365).

## `--param must be key=value`

```
Error: --param must be key=value, got: limit
```

Every `--param` needs an `=`. Only the first `=` splits, so a value may itself
contain `=`. Both halves are percent-encoded before the request goes out.

## `path must start with /`

```
Error: path must start with /, e.g. /api/v1/dashboard
```

`raw` takes a path, not a URL. Drop the scheme and host — the base URL comes
from `REPORTMATE_API_URL`.

## `raw` silently drops part of my query string

Nothing in a `raw` path is escaped, so an unquoted `&` is interpreted by your
shell, not by the CLI, and everything after it is lost or backgrounded. Quote
the whole argument.

```
reportmate raw "/api/v1/events?limit=5&type=error"
```

## `refusing to delete`

```
Error: refusing to delete WS-0001 without --confirm
```

A local guard, checked before any request. Re-run with `--confirm` if you really
mean it — the deletion is permanent and there is no interactive prompt.

## Empty table, non-empty JSON

The table renderers only display JSON *string* values; anything else — a number,
a boolean, a nested object, or a missing key — renders as `-`. They also fall
back to an empty body when the response is neither a bare array nor an object
with the expected `devices` / `events` key. If a table looks wrong, re-run with
`--output json` and inspect the real shape before assuming the fleet is empty.

## Command hangs, then fails after two minutes

The HTTP timeout is hard-coded at 120 seconds with no retry. A large `module`
report or a `devices` call with no `--limit` on a big fleet can genuinely exceed
it. Page the request with `--limit` and `--offset` rather than waiting.

## TLS failure against a private certificate

The build uses rustls with a bundled root store and does not consult the
operating system's trust store, and there is no `--insecure` flag or CA option.
An API fronted by a privately-issued certificate will fail to connect and there
is no CLI-side workaround; terminate TLS with a publicly-trusted certificate
instead.

## `failed printing to stdout: Broken pipe`

This should not happen on Unix — the CLI restores the default `SIGPIPE`
disposition at startup precisely to avoid it. If you see it, you are on a build
predating that fix, or on a platform where the reset is a no-op. Note that a
clean early-close still makes the shell report exit status 141, which is
expected and not an error.

## `--version` shows `0.1.0`

That is a locally-built binary. Release builds stamp the version from the git
tag through the `RM_VERSION` build-time variable; without it the Cargo package
version is used. See [[Development]].
