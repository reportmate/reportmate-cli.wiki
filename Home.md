# reportmate-cli

`reportmate-cli` is the admin command-line interface for ReportMate. It is a
single cross-platform binary, written in Rust, that talks to the ReportMate API
over HTTPS and prints either a table or JSON.

It runs on your workstation. It is not an agent: it collects nothing from the
machine it runs on, and it is unrelated to `reportmate-client-win` and
`reportmate-client-mac`, which are the agents installed on managed endpoints.

## Scope — read this first

This repo is small and early. At HEAD it is about 600 lines of Rust across five
files, and it is best understood as a thin, honest wrapper over the REST API
rather than a finished admin tool. Specifically:

- Every command maps to exactly one API request. There is no local caching, no
  client-side filtering, no retry, and no pagination beyond passing `--limit`
  and `--offset` through to the server.
- Configuration is **environment variables only**. There is no config file, no
  profiles, and no `login` command. The source notes a config file as a future
  idea; it does not exist.
- Responses are handled as untyped JSON. Only the device list and the event list
  have table renderers; everything else prints JSON regardless of `--output`.
- There is no shell-completion command, no `--verbose`/`--quiet`, no proxy flag,
  and no colour control.
- The test suite covers URL encoding and query-string building only. Nothing
  that performs a network request is tested.

Everything documented in this wiki was read out of the code at HEAD. Nothing is
aspirational.

## Where it sits

The CLI is a client of the ReportMate API, the same API the web dashboard and
the device agents use. Agents POST telemetry in; the CLI reads it back out and
performs a handful of administrative mutations.

| Repo | What it is |
|---|---|
| [reportmate-api](https://github.com/reportmate/reportmate-api) | FastAPI ingest + query backend |
| [reportmate-app-web](https://github.com/reportmate/reportmate-app-web) | Next.js dashboard |
| [reportmate-client-win](https://github.com/reportmate/reportmate-client-win) | Windows agent (C# / .NET) |
| [reportmate-client-mac](https://github.com/reportmate/reportmate-client-mac) | macOS agent |
| [reportmate-cli](https://github.com/reportmate/reportmate-cli) | Cross-platform admin CLI |
| [reportmate-mcp](https://github.com/reportmate/reportmate-mcp) | MCP server exposing the fleet to AI agents |
| [terraform-azurerm-reportmate](https://github.com/reportmate/terraform-azurerm-reportmate) | Azure deployment module |
| [terraform-aws-reportmate](https://github.com/reportmate/terraform-aws-reportmate) | AWS deployment module |
| [selfhosted-docker-reportmate](https://github.com/reportmate/selfhosted-docker-reportmate) | Docker Compose stack + Packer appliance |
| [reportmate-website](https://github.com/reportmate/reportmate-website) | Marketing site, reportmate.app |

## Pages

| Page | What is on it |
|---|---|
| [[Getting Started]] | Zero to a first successful query |
| [[Installation]] | Release binaries per platform, and building from source |
| [[Commands]] | Every command, subcommand and flag, with the endpoint each calls |
| [[Configuration]] | The four environment variables |
| [[Authentication]] | Credential types, headers, and the scope each command needs |
| [[Output Formats]] | Table vs JSON, which commands honour `--output`, exit codes |
| [[Development]] | Build, test, lint, and how releases are cut |
| [[Troubleshooting]] | Failure modes with their actual error text |

## License

AGPL-3.0-or-later. A commercial license is available; see
`COMMERCIAL-LICENSE.md` in the repo.
