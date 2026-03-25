# Changelog

## 0.3.0 (2026-03-25)

### Added
- `memory_optimize` — new MCP tool (8th tool). Reads MEMORY.md and USER.md,
  compresses verbose entries with abbreviation substitution, and migrates any
  C/D/V/? facts found in those files into the hermes-memory DB automatically.
  Only acts when either file exceeds the threshold (default 55%). Safe to call
  on a schedule. Supports `dry_run=true` for preview without writing.
- `hermes_memory/core/optimize.py` — compression engine with `COMPRESS_MAP`
  (FR/EN abbreviations), `_extract_and_migrate`, and `optimize()`.
- 10 new tests in `tests/test_optimize.py` — all passing (52 total).

## 0.2.0 — 2026-03-24

**Feat: Hermes plugin integration** — hermes-memory now ships a Hermes v0.4.0
plugin at `~/.hermes/plugins/hermes-memory/` that integrates with the new
plugin lifecycle and slash command system.

  - `on_session_end` hook: auto-cools all active scopes when a session closes,
    preventing facts from staying hot across session boundaries.
  - `on_session_start` hook: logs session open (foundation for future warm-cache).
  - `/memory` slash command (alias `/mem`) with four subcommands:
    - `/memory status` — gauge percentage, active facts count, active scopes
    - `/memory search <query>` — FTS5 search across all facts
    - `/memory reflect <topic>` — grouped synthesis by fact type
    - `/memory purge` — hard-delete cold/superseded facts
  - Implemented `register_command()` on `PluginContext` and
    `get_plugin_command_handler()` module function in hermes-agent's
    `hermes_cli/plugins.py` (were documented but unimplemented).

**Feat: `${ENV_VAR}` in config.yaml** — `HERMES_MEMORY_DB` path now resolved
from environment variable, making cross-VPS installs portable. Default export
added to `~/.bashrc` and `~/.profile`.

**Feat: MCP standalone toolset** — `hermes-memory` appears as `mcp-hermes-memory`
in `hermes tools`, toggleable per platform (hermes-agent v0.4.0 feature #1907).

## 0.1.3 — 2026-03-24

**Fix:** `memory_search(limit=N)` and `memory_reflect(limit=N)` were raising
`'N' is not of type 'integer'` when the MCP client serialized the param as a
JSON string instead of a number. Schema type widened to `["integer", "string"]`
on both `limit` params; handler coercion via `int()` was already in place.

Same root cause as the `memory_tick` fix in 0.1.2.

## 0.1.2 — 2026-03-24

**Fix:** `memory_tick(turn=N)` was rejecting valid calls with
`'1' is not of type 'integer'`. The MCP JSON Schema validator runs before the
handler, and some client contexts serialize `turn` as a string. Schema type
widened to `["integer", "string"]`; the handler's `int()` coercion handles both.

## 0.1.1 — 2026-03-23

Initial public release.

- SQLite + FTS5 backend, zero infrastructure
- MEMORY_SPEC v1.0 notation: C / D / V / ? / ✓ / ~
- Two-tier hot/cold architecture with automatic scope lifecycle
- Gauge pressure management: merge (70%) → archive (85%) → synthesis/push (95%)
- Contradiction detection per (type, target, scope)
- Seven MCP tools: memory_write, memory_search, memory_tick, memory_status,
  memory_reflect, memory_export, memory_purge
- 39 tests
