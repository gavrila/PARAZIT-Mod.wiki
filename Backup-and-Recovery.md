# Backup and recovery

PARAZIT-Mod 2.4.5 adds an opt-in scheduler for private server snapshots and a manual dedicated-console command.

| Setting | Default | Supported values |
| --- | --- | --- |
| `g_parazitBackupInterval` | `0` | Disabled at `0`. Use `5`–`1440` minutes for automatic backups. |
| `g_parazitBackupRetention` | `7` | Keep `1`–`100` completed snapshots per mod directory. |

Run `parazit_backup` from the dedicated console or RCON. The snapshot contains a
consistent SQLite copy, available server configuration, and administration
files. The server requires restrictive filesystem permissions. Keep
`.parazit-backups` outside the public download directory, even when the server
and download service use the same host. The server publishes the backup directory
only after its database check succeeds. WebAssembly does not provide an
operating-system-backed private backup directory.

## Restore an offline server

1. Stop all servers sharing the target homepath.
2. Keep the current configuration, database, and SQLite sidecar files in a private rollback location.
3. Choose a completed snapshot. Read the original database filename from the second line of `COMPLETE`.
4. Run `sqlite3 players.sqlite "PRAGMA quick_check;"`. Continue only if it returns `ok`.
5. Stage the verified snapshot beside the current database, then replace the database with the staged copy. Move any stale `-wal` and `-shm` files to the rollback location before restart.
6. Restore only the configuration files you intend to revert. Restart and verify player authentication, levels, and statistics before reopening the server.

See [installation and upgrades](Installation-and-Upgrades) for the standard update procedure.
