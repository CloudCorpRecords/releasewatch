# releasewatch

Release intelligence for AI coding tools: changes and cadence. releasewatch is a local forwarding client for the hosted MCP service at mcp.havoptic.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`list_tracked_tools`** — Deprecated: use list_tools.
- **`latest_releases`** — Deprecated: use get_latest_releases.
- **`release_history`** — Deprecated: use get_latest_releases with since. Required: `tool`.
- **`search_release_notes`** — Deprecated: use search_changes. Required: `query`.
- **`feature_timeline`** — Deprecated: use feature_adoption.
- **`list_tools`** — Catalog of the products Havoptic tracks (AI coding tools plus model/API platforms, agent SDKs and inference runtimes): id, name, vendor, category, release count and latest release.
- **`get_latest_releases`** — Newest releases (newest first) across all or selected tools.
- **`whats_changed_since`** — Digest of typed changes (breaking, security, features, fixes, …) since a date or relative window ('7d', '30d'), grouped by tool with breaking changes first. Required: `since`.
- **`search_changes`** — Search typed change items (title + evidence) and, unless kinds is set, legacy release notes — flags, error strings, feature names, config keys. Required: `query`.
- **`get_release`** — One release by id (e.g.
- **`get_upgrade_notes`** — Everything between two versions of one tool: breaking changes, deprecations, security fixes, features and fixes, plus an explicit coverage gap for legacy releases without typed changes. Required: `tool`, `from_version`.
- **`get_breaking_changes`** — Breaking changes (and, by default, deprecations) across tools in a window (default last 30 days), newest first.
- **`compare_tools`** — Compare 2–4 AI coding tools: release cadence, feature-matrix differences, recent changes, and Havoptic's editorial verdict per pair.
- **`feature_adoption`** — Who shipped a cross-tool feature first (MCP support, subagents, planning mode, hooks, checkpoints, …), which tools followed and their lag in days. Required: `feature`.
- **`cadence_stats`** — How fast tools ship: release counts over 7/30/90 days, average days between releases, and last release — for selected tools or all of them.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/releasewatch mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "releasewatch": {
      "command": "npx",
      "args": ["-y", "@reneturcios/releasewatch", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/releasewatch
docker run --rm ghcr.io/cloudcorprecords/releasewatch list_tracked_tools '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
releasewatch list_tracked_tools '{}'
releasewatch latest_releases '{}'
releasewatch --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.havoptic.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so releasewatch sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `releasewatch error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 15 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
