# Copilot Instructions

## Build, test, and lint commands

| Purpose | Command | Notes |
| --- | --- | --- |
| Show CLI surface | `python3 uptime-kuma-cli.py --help` | Safest entry point when learning the script. |
| Read-only smoke check | `python3 uptime-kuma-cli.py --list` | Reads directly from the local Uptime Kuma SQLite DB. |
| Export current monitors | `python3 uptime-kuma-cli.py --export` | Dumps raw `monitor` rows as JSON. |

There is no checked-in automated test suite, linter, or formatter configuration in this repository.

## High-level architecture

- The repository is a single-file Python CLI that manages Uptime Kuma by editing the SQLite database directly; it does not call the Uptime Kuma HTTP or WebSocket APIs.
- Runtime assumptions are hard-coded near the top of `uptime-kuma-cli.py`: the database path (`KUMA_DB`), Docker container name (`CONTAINER_NAME`), and Docker executable path (`sudo /usr/bin/docker`).
- `main()` keeps a legacy flat-flag interface (`--list`, `--add`, `--delete`, etc.) and dispatches by wrapping parsed arguments into tiny adapter classes before calling `cmd_*` handlers. A `subparsers` object is created but not used.
- Read operations (`cmd_list`, `cmd_export`) open the database in SQLite read-only URI mode and do not stop the container.
- All write operations run inside `ContainerPaused`, which stops the `uptime-kuma` container, opens the DB for writes, commits, then restarts the container even if a command raises.
- `build_monitor_row()` is the normalization boundary for monitor creation/import: it applies defaults, converts booleans to DB-friendly integers, maps friendly monitor types (`https` -> `http`, `tcp` -> `port`), and serializes `accepted_statuscodes` into `accepted_statuscodes_json`.
- Delete flows are responsible for cleaning dependent rows in `monitor_notification`, `monitor_tag`, `monitor_group`, and `heartbeat` before removing the `monitor` row.

## Key conventions

- Keep stdout machine-readable. Command results are emitted as JSON with `print(...)`; logging is configured on stderr via the `kuma-cli` logger.
- Preserve the existing flat-flag CLI surface for compatibility. New functionality should fit the current `--flag` dispatch pattern unless the interface is intentionally redesigned across the script.
- For `--add`, `--batch-add`, and `--batch-delete`, JSON may come from the flag value or stdin. `--edit` is stricter and only accepts `--json`.
- Friendly payload keys are already established and should stay consistent: `ignoreTls`, `upsideDown`, `retryInterval`, and `resendInterval` are mapped to snake_case DB columns internally.
- `cmd_edit()` accepts both the friendly keys above and raw database column names. If you change editable fields, update both the `field_map` and any related payload-building assumptions.
- `--import` deduplicates on monitor name and rebuilds each row through `build_monitor_row()`. Although the help text says it uses the same format as `--export`, import only preserves the subset of fields supported by `build_monitor_row()`.
