# Changelog

## 0.1.0 (2026-12-10)

- First release: a forwarding client for the hosted com.havoptic/releases MCP server (v2.1.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `list_tracked_tools`, `latest_releases`, `release_history`, `search_release_notes`, `feature_timeline`, `list_tools`, `get_latest_releases`, `whats_changed_since`, `search_changes`, `get_release`, `get_upgrade_notes`, `get_breaking_changes`, `compare_tools`, `feature_adoption`, `cadence_stats` — the kept captured surface, 15 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `releasewatch error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
