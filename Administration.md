# Administration

Enable `g_admin` and use native privileges to grant the smallest set of commands an administrator needs. From the game, `!help` shows available commands and `!help COMMAND` displays detailed usage. The server console and RCON are trusted operators. Give RCON credentials only to people who need server-console access.

| Command | Purpose |
| --- | --- |
| `!userinfo PLAYER` | Review a player's identity and account information, subject to permissions. |
| `!kick`, `!ban`, `!mute`, `!unmute` | Enforce server rules through existing privileges. Use `!help` for the supported duration syntax. |
| `!przac_status [PLAYER]` | Check integrity monitoring and current diagnostics. |
| `!przac_reload` | Reload integrity rules after editing the server's files. |
| `!adminaudit [1–20]` | Review recent permission decisions. Available in 2.4.5 and later. |
| `!stats [PLAYER]`, `!stats --top` | Show round and lifetime stats or the lifetime kill leaderboard. Available in 2.4.5 and later. |
| `!stats --reset PLAYER` | Reset an online authenticated player's lifetime totals from the server console. Available in 2.4.5 and later. |

For automatic roles, configure a confirmed 40-character PARAZIT GUID and unique 32-character hexadecimal key per player in the appropriate private allowlist. Give each key privately to its player, who sets `cg_parazitAutoRoleKey` before connecting. Players eligible for both roles use the same key in both lists. Password-based role login remains available. Leave both settings empty when automatic grants are unused.

See the [command reference](Command-Reference) for the documented command list.

## Temporary moderation

Use `!mute PLAYER -duration 30s REASON` for one temporary mute or
`!mute PLAYER REASON` to apply the server's `g_muteTime`. Explicit durations
accept a whole number followed by `s`, `m`, `h`, or `d`, up to 365 days.
Temporary bans and mutes remain in SQLite across restarts and expire while a
player is offline. Use the existing command and role permissions to restrict
who can issue them.
