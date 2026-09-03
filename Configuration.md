# Configuration

The CLI is configured entirely by environment variables. There is **no config
file**, no profiles, no `login` command, and no credential-store integration.
The source notes `~/.config/reportmate/config.toml` and named profiles as a
possible future addition; neither exists at HEAD, and the CLI reads nothing from
disk except a file you explicitly pass to `settings set @path`.

Configuration is read once at startup, before any subcommand runs. A missing URL
or credential fails immediately, even for `--help`-adjacent work like `health`.

## Variables

| Variable | Required | Default | What it does |
|---|---|---|---|
| `REPORTMATE_API_URL` | yes | none | Base URL of the ReportMate API. Trailing slashes are stripped. Whitespace-only counts as unset |
| `REPORTMATE_API_KEY` | one credential required | none | Scoped per-client key, format `rm_<id>_<secret>`. Sent as `X-API-Key`. Preferred |
| `REPORTMATE_PASSPHRASE` | one credential required | none | Legacy shared client passphrase. Sent as `X-Client-Passphrase`. Used only when `REPORTMATE_API_KEY` is unset |
| `REPORTMATE_INTERNAL_SECRET` | no | none | Internal-service secret, sent as `X-Internal-Secret`. Only `settings set` needs it. Whitespace-only is treated as unset |

That is the complete list. Nothing else in the repo reads the environment at
runtime; `RM_VERSION` is read at *compile* time only and is documented in
[[Installation]].

## Precedence

There is no layering and no flag override — an environment variable is the only
source for each of these values.

`REPORTMATE_API_KEY` wins over `REPORTMATE_PASSPHRASE`. If both are set, the
passphrase is never sent. Note the check is on presence, not on content: an
empty-string `REPORTMATE_API_KEY` still counts as set and will be sent as an
empty header, producing a 401 rather than falling back to the passphrase. Unset
the variable rather than blanking it.

`REPORTMATE_INTERNAL_SECRET`, when set, is added to **every** request alongside
the primary credential, not only to `settings set`.

## Setting them

On macOS and Linux, export them in your shell profile or a per-project file you
source.

```
export REPORTMATE_API_URL=https://reportmate.example.com
export REPORTMATE_API_KEY=rm_ops_9f4c1d2b8a7e
```

On Windows PowerShell, for the current session:

```
$env:REPORTMATE_API_URL = "https://reportmate.example.com"
$env:REPORTMATE_API_KEY = "rm_ops_9f4c1d2b8a7e"
```

To persist them for your Windows user account:

```
[Environment]::SetEnvironmentVariable("REPORTMATE_API_URL", "https://reportmate.example.com", "User")
```

## Multiple instances

With no profile support, switching between a production and a staging API means
switching environment variables. A small shell function or a `direnv` file per
directory is the practical workaround.

```
REPORTMATE_API_URL=https://staging.example.com reportmate devices --limit 5
```

## Fixed behaviour you cannot configure

| Behaviour | Value | Notes |
|---|---|---|
| HTTP timeout | 120 seconds | Hard-coded in the client builder; no flag or variable |
| TLS backend | rustls with a bundled root store | The OS trust store is not consulted. No `--insecure` and no way to add a CA |
| User agent | `reportmate-cli/<version>` | Derived from the build's version string |
| `Accept` header | `application/json` | Sent on every request |
| Proxy | honoured from the environment | `reqwest` picks up `HTTPS_PROXY`/`HTTP_PROXY`/`NO_PROXY` by default; the CLI itself sets nothing, so this is library behaviour rather than a documented CLI feature |
| Retries | none | A failed request is a failed command |
