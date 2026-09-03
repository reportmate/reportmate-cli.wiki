# Authentication

How the CLI proves who it is, and which credential each command needs. All
authorization decisions are made by the API — the CLI only chooses a header and
sends it.

## Credentials

| Credential | Environment variable | Header sent | Character |
|---|---|---|---|
| Scoped API key | `REPORTMATE_API_KEY` | `X-API-Key` | Per-client, scope-limited, individually revocable. Preferred |
| Shared passphrase | `REPORTMATE_PASSPHRASE` | `X-Client-Passphrase` | Legacy. Shared across the fleet, not scoped, not individually revocable |
| Internal secret | `REPORTMATE_INTERNAL_SECRET` | `X-Internal-Secret` | Internal-service credential. Only `settings set` requires it |

The CLI will not start without `REPORTMATE_API_URL` and at least one of the
first two. `REPORTMATE_API_KEY` takes precedence when both are present.

If `REPORTMATE_INTERNAL_SECRET` is set it is attached to every request in
addition to the primary credential — it is not scoped to the one command that
needs it. Because the API treats the internal secret as a full-access
credential, exporting it in a general-purpose shell effectively gives every
command you run full privileges. Set it only in the shell where you are about
to run `settings set`.

## API key format

A key looks like `rm_<id>_<secret>`. The `id` is a public lookup handle; the
`secret` is hashed on the server and stored only as a hash. The full key is
returned exactly once, by `api-keys create`, and cannot be retrieved afterwards.

```
reportmate api-keys create ci-reader --scope read
```

Use the whole `rm_..._...` string as `REPORTMATE_API_KEY`. Use the separate `id`
field from that same response when you later want to revoke it.

## Scopes

The API defines three scopes and derives the one a request needs from its method
and path.

| Scope | Covers |
|---|---|
| `read` | GET requests |
| `ingest` | POST telemetry — used by the device agents, not by this CLI |
| `admin` | Anything under an `/admin` path, plus every PUT, PATCH and DELETE |

Mapped onto the CLI:

| Commands | Scope needed |
|---|---|
| `devices`, `device`, `module`, `events`, `health`, `settings get`, `raw` | `read` |
| `archive`, `unarchive`, `delete` | `admin` |
| `api-keys list`, `api-keys create`, `api-keys revoke` | `admin` |
| `admin cleanup-usage`, `admin clear-errors` | `admin` |
| `settings set` | internal secret — the admin scope is not sufficient |

Note that `api-keys create` is a POST but lives under `/admin`, so it needs
`admin` rather than `ingest`.

Only per-client API keys are scope-limited. The shared passphrase and the
internal secret are granted all scopes by the API for backward compatibility, so
a passphrase can perform destructive admin operations. That is the main argument
for moving off it.

## Recommended setup

1. Mint yourself a read-only key for day-to-day querying, and use it as your
   default `REPORTMATE_API_KEY`.
2. Mint a separate admin-scoped key, kept out of your default shell profile, for
   `archive`, `delete`, `api-keys` and `admin` work.
3. Give automation its own named key per consumer, so one can be revoked without
   affecting the others.

```
reportmate api-keys create fleet-audit --scope read
```

## What the CLI does not do

- It does not store credentials. Nothing is written to disk, to a keychain, or
  to a credential manager. There is no `login` or `logout`.
- It does not read a credential from a flag or from stdin, which means the key
  never appears in your shell history via the CLI itself — but it does live in
  your environment, and therefore in whatever file exports it.
- It does not redact anything. Error output includes the full upstream response
  body, so be careful pasting failures into a ticket.
- It does not verify a credential before running a command; an invalid one
  surfaces as a 401 from the API.
- It offers no way to skip TLS verification and no way to add a CA. The build
  enables reqwest's `rustls-tls` feature, which uses a bundled root store rather
  than the operating system's, so a privately-issued API certificate will be
  rejected with no flag available to override it.
