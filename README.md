# uptime-kuma-cli

A small Python CLI for managing **Uptime Kuma** monitors by editing the **SQLite database directly**.

> [!WARNING]
> This tool does **not** use the Uptime Kuma HTTP or WebSocket APIs. It stops the `uptime-kuma` container for write operations, edits `kuma.db` directly, then starts the container again. Use it carefully and keep backups.

## What it does

`uptime-kuma-cli.py` is a single-file script for common monitor operations:

- list monitors
- export monitors as JSON
- add one or many monitors
- edit monitors
- pause or resume monitors
- delete monitors
- import monitors from JSON

It is designed for direct, scriptable administration and prints JSON to **stdout**. Operational logs go to **stderr**.

## How it works

The script has two modes of operation:

| Mode | Commands | Behavior |
| --- | --- | --- |
| Read-only | `--list`, `--export` | Opens the database in SQLite read-only mode. The container stays running. |
| Write | `--add`, `--batch-add`, `--edit`, `--delete`, `--delete-name`, `--batch-delete`, `--pause`, `--resume`, `--import` | Stops the `uptime-kuma` container, writes to the database, commits, then starts the container again. |

## Assumptions and prerequisites

This script is opinionated and relies on hard-coded runtime values:

| Item | Value / expectation |
| --- | --- |
| Python | Python 3 |
| Docker binary | `sudo /usr/bin/docker` |
| Container name | `uptime-kuma` |
| Database path | `/var/lib/docker/volumes/uptime-kuma_uptime-kuma-data/_data/kuma.db` |
| Default user ID for new monitors | `1` |

Before using it, make sure:

1. Uptime Kuma is running in Docker with the container name `uptime-kuma`.
2. The database exists at the hard-coded path above.
3. The user running the script can execute `sudo /usr/bin/docker stop uptime-kuma` and `sudo /usr/bin/docker start uptime-kuma`.

## Installation

There is nothing to install. Clone the repository and run the script directly:

```bash
git clone <repo-url>
cd uptime-kuma-cli
python3 uptime-kuma-cli.py --help
```

You can also make it executable:

```bash
chmod +x uptime-kuma-cli.py
./uptime-kuma-cli.py --help
```

## Usage

```bash
python3 uptime-kuma-cli.py --help
```

### Command reference

| Command | Description |
| --- | --- |
| `--list` | List monitors as a compact JSON array. |
| `--export` | Export raw `monitor` rows as JSON. |
| `--add [JSON]` | Add one monitor from a JSON object passed inline or via stdin. |
| `--batch-add [JSON]` | Add multiple monitors from a JSON array passed inline or via stdin. |
| `--edit ID --json JSON` | Update a monitor by ID. |
| `--pause ID` | Set `active = 0` for a monitor. |
| `--resume ID` | Set `active = 1` for a monitor. |
| `--delete ID` | Delete a monitor by ID. |
| `--delete-name NAME` | Delete a monitor by exact name. |
| `--batch-delete [JSON]` | Delete multiple monitors from a JSON array of IDs. |
| `--import FILE` | Import monitors from a JSON file. |

## JSON input

### `--add` / `--batch-add`

`--add` expects a JSON object. `--batch-add` expects a JSON array of objects.

`name` is required. Common supported fields:

| Field | Notes |
| --- | --- |
| `name` | Required monitor name. |
| `url` | URL for HTTP-style checks. |
| `type` | Defaults to `http`. Friendly aliases: `https` becomes `http`, `tcp` becomes `port`. |
| `active` | Boolean; defaults to `true`. |
| `interval` | Check interval in seconds; defaults to `60`. |
| `maxretries` | Defaults to `3`. |
| `ignoreTls` | Boolean; stored as `ignore_tls`. |
| `upsideDown` | Boolean; stored as `upside_down`. |
| `retryInterval` | Stored as `retry_interval`. |
| `resendInterval` | Stored as `resend_interval`. |
| `method` | HTTP method; defaults to `GET`. |
| `hostname`, `port`, `keyword`, `body`, `headers` | Optional monitor-specific fields. |
| `accepted_statuscodes` | Defaults to `["200-299"]`. |
| `dns_resolve_type`, `dns_resolve_server` | DNS monitor settings. |
| `basic_auth_user`, `basic_auth_pass` | Optional basic auth values. |
| `description` | Optional description. |
| `user_id` | Defaults to `1`. |

### `--edit`

`--edit` always requires `--json`.

Friendly edit keys:

- `name`
- `url`
- `active`
- `interval`
- `type`
- `maxretries`
- `ignoreTls`
- `upsideDown`
- `maxredirects`
- `retryInterval`
- `resendInterval`
- `method`
- `hostname`
- `port`
- `keyword`
- `description`

Raw database column names are also accepted for fields not covered by the friendly mapping.

### `--batch-delete`

Expects a JSON array of monitor IDs:

```json
[12, 13, 14]
```

### `--import`

`--import` expects a JSON file containing an array of monitor objects.

Important behavior:

- it skips monitors whose `name` already exists
- it rebuilds imported rows through the script's monitor builder
- although the help text says it uses the same format as `--export`, only fields supported by the script are preserved on import

## Examples

### List monitors

```bash
python3 uptime-kuma-cli.py --list
```

### Export all monitors

```bash
python3 uptime-kuma-cli.py --export > monitors.json
```

### Add one monitor

```bash
python3 uptime-kuma-cli.py --add '{"name":"Example","url":"https://example.com"}'
```

### Add from stdin

```bash
echo '{"name":"Example","url":"https://example.com"}' | python3 uptime-kuma-cli.py --add
```

### Add multiple monitors

```bash
python3 uptime-kuma-cli.py --batch-add '[
  {"name":"Example","url":"https://example.com"},
  {"name":"SSH","type":"port","hostname":"example.com","port":22}
]'
```

### Edit a monitor

```bash
python3 uptime-kuma-cli.py --edit 42 --json '{"interval":120,"ignoreTls":true}'
```

### Pause or resume a monitor

```bash
python3 uptime-kuma-cli.py --pause 42
python3 uptime-kuma-cli.py --resume 42
```

### Delete by ID or name

```bash
python3 uptime-kuma-cli.py --delete 42
python3 uptime-kuma-cli.py --delete-name "Example"
```

### Batch delete

```bash
python3 uptime-kuma-cli.py --batch-delete '[42,43,44]'
```

### Import monitors from a file

```bash
python3 uptime-kuma-cli.py --import monitors.json
```

## Safety notes

- **Back up first.** `--export` is the easiest way to capture the current `monitor` table before changes.
- **Write operations cause downtime.** The script stops the Uptime Kuma container before modifying the database.
- **Deletes remove related rows.** Deletion also clears dependent records from `monitor_notification`, `monitor_tag`, `monitor_group`, and `heartbeat`.
- **There is very little validation.** If you pass invalid or incomplete data, the database may accept it even if Uptime Kuma would not.
- **This is best suited for controlled environments.** Review the script before using it against production data.
