---
name: dealroom-cli
description: Install and use the dealroom command-line client for Dealroom data in files, scripts and pipelines. Use when the user wants an export (CSV, JSON, NDJSON), more rows than a conversation can hold, a repeatable script or CI job, or asks to install, log in to or troubleshoot the dealroom CLI. For questions answered in the conversation, use the Dealroom MCP tools and the dealroom-research skill instead.
---

# Dealroom CLI

The `dealroom` CLI reads the same Dealroom API as the MCP tools, from a
terminal. Use it when the result belongs in a file or a pipeline: exports,
walks over thousands of rows, scheduled jobs. Use the MCP tools when the answer
belongs in the conversation.

## Install

Check first: `dealroom version`. If it is missing, install it on Linux or
macOS (amd64 or arm64). No `sudo`, no prompts, progress on stderr:

```bash
curl -fsSL https://storage.googleapis.com/dealroom-cli-releases/cli/install.sh | sh
```

It installs to `~/.local/bin/dealroom` after checking the archive's SHA-256
against the release manifest. If `~/.local/bin` is not on `PATH`, call it by
its full path or tell the user to add it. `DEALROOM_INSTALL_DIR` installs
elsewhere; `DEALROOM_VERSION` pins a release. Ask before running the installer
if the user has not asked for the CLI.

## Log in

The CLI uses an API key (a client ID and secret), not the browser login the
MCP server uses. The user creates one in Dealroom under **Settings → Developer
→ API keys** and can download it as a `.env` file.

- The secret must never reach the chat, a command line or shell history.
  Don't ask for it, don't read the `.env` file, and don't pass
  `--client-secret`. Have the user run `dealroom auth login` in their own
  terminal: it prompts for the ID and a masked secret.
- In a script, the CLI reads `DEALROOM_CLIENT_ID` and `DEALROOM_CLIENT_SECRET`
  from the environment. In CI, inject them as secrets and don't source `.env`.
  Locally, load the `.env` file with tracing off so neither is printed
  (`set +x; set -a; . ./.env; set +a`).
- `dealroom auth status` shows which environments have a credential;
  `dealroom env` shows which one a command will use. The default is
  `production`; `--env beta` or `DEALROOM_ENV=beta` selects beta.

## Use it well

- Start with `dealroom help --json`: the full command tree, flags, exit codes
  and environment variables in one document. Don't guess flags.
- Filter keys and values come from the API, as with the MCP tools:
  `dealroom filters search <term> --for companies` finds a key,
  `dealroom filters values <key> --for companies` its values. `--for` names
  the collection (`companies`, `investors`, `transactions`, …).
- `--json` prints the API envelope unchanged; `--ndjson` one row per line;
  `--select uuid,name,funding.total` keeps only the fields you read.
- `--paginate --max-rows <n>` walks pages up to a bound you set. Always set
  one: every row costs credits. `--show-credits` reports what a run cost.
- Count with `dealroom aggregate …`, never by walking a list.
- A CSV of legacy numeric ids (a team with legacy ID access only):
  `dealroom legacy-ids resolve <file.csv> --column <name> --column-type <type>` (or `--column-number <n>`, from 1)
  writes a copy with a `<name> UUID` column beside it. Free of credits.
- Exit codes: `0` success, `3` not authenticated, `7` transient (retry
  later). `dealroom help --json` lists the rest.
