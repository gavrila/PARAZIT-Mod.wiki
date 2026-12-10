# PRZAC integrity and diagnostics

PRZAC is the native client/server integrity system shipped with PARAZIT-Mod.
It exchanges heartbeats, requests client CVAR values, validates configured and
built-in restrictions, scans configured cheat CVAR and module-signature lists,
and records diagnostics in the server's PRZAC log. Screenshot requests are an
administrator action; PRZAC does not provide an administrator with remote
control of a player's client.

## Server configuration files

The server package includes configuration under `przac/`:

| File | Purpose |
| --- | --- |
| `przac_cvars.cfg` | Optional numeric expected-value/tolerance rules. |
| `przac_forcecvar.cfg` | Enforce exact client CVAR values or numeric ranges. |
| `przac_cvarscan.cfg` | Scan for configured cheat CVAR names and actions. |
| `przac_cheats.cfg` | Known cheat signatures and MD5 rules. |
| `przac_md5.cfg` | Module hash policy and denylist entries. |
| `przac.log` | Server-side diagnostics, created at runtime. |
| `screenshots/` | Requested screenshot evidence, created at runtime. |

The main settings are `przac_enable`, `przac_checkCvars`,
`przac_autoKick`, `przac_autoBan`, `przac_heartbeatTimeout`,
`przac_cvarFile`, `przac_forceCvarFile`, `przac_cheatCvarFile`,
`przac_cheatDbFile`, `przac_md5File`, `przac_logFile`, and
`przac_screenshotPath`. Their compiled defaults are listed in the
[server cvar reference](Cvar-Reference).

## Numeric CVAR policy

`przac_cvarFile` uses one CSV rule per line:

```text
cvar_name,expected_value,tolerance
```

The accepted inclusive range is `expected_value +/- tolerance`. For example,
`r_fullbright,0,0` requires exactly zero. Names may contain ASCII letters,
digits, `_`, and `.`. Numbers must be finite decimals; tolerance must be
non-negative. Files are limited to 64 KiB and 128 unique rules. Duplicate
names replace earlier rules; malformed lines are skipped with a line-number
diagnostic. An explicit valid rule takes precedence over the built-in policy
for that CVAR. The shipped file has a conservative `r_fullbright,0,0` rule.
When a valid empty file is loaded, built-in checks remain active. When the file
cannot be read, the last loaded explicit rules are retained.

`przac_moduleScan` controls loaded-module path/hash reporting and signature checks. `przac_memoryScan` separately opts into a Windows-only scan of selected readable regions in the current game process. It defaults to `0`; when enabled, the client sends only fixed server-defined rule identifiers and scan status, never memory contents. The feature has no effect on non-Windows clients. Neither setting enumerates other processes. PRZAC does not implement debugger detection or general function-hook/code-integrity detection; the implemented anti-tamper signal is limited to renderer-flag checks.`r`n`r`nUse the admin `!przac_reload` command to reload server rule files after editing
them. Keep custom values aligned with the supported ET Legacy client and
renderer versions; an overly strict setting can cause false positives.

## Forced CVAR rules

`przac_forceCvarFile` accepts:

```text
forcecvar <name> <value>
sv_cvar <name> EQ <value>
sv_cvar <name> IN <minimum> <maximum>
```

Exact-value rules request a fixed value. `IN` rules allow a numeric range and
are checked continuously by supported PARAZIT-Mod clients while PRZAC is
enabled. Rule reloads replace the active set. `configname "..."` is optional
file metadata and is ignored by the parser.

## Administrative commands

PRZAC commands require the project's configured administrator permission and
are entered in chat with the `!` prefix:

| Command | Use |
| --- | --- |
| `!przac_status [player]` | Show PRZAC status for connected players. |
| `!przac_screenshot <player> [quality]` | Request one player's screenshot. |
| `!przac_screenshotall [quality]` | Request screenshots from connected players. |
| `!przac_reload` | Reload CVAR, forced-CVAR, cheat-CVAR, signature, and MD5 rules. |

Standard `!kick` and `!ban` commands manage punishments. PRZAC violations are
logged and may trigger automatic kick or ban according to server settings.
Automatic bans require a validated identity and writable PARAZIT SQLite
database; an unavailable authenticated identity or database does not create a
permanent ban.

## Diagnostics and limits

Use `!przac_status` to inspect module and heartbeat reporting. A module count
is diagnostic and is not proof that an unreported module is safe. Empty client
CVAR replies are not treated as proof of an illegal setting. PRZAC excludes
engine passwords and the local auto-role key from CVAR replies. Do not collect
or publish player IP addresses, authentication keys, or private credentials in
logs, screenshots, Wiki pages, or issue reports.

See the repository's [PRZAC guide](https://github.com/gavrila/PARAZIT-Mod/blob/parazit-2.5.2-development/docs/PRZAC.md)
and [manual gameplay validation checklist](https://github.com/gavrila/PARAZIT-Mod/blob/parazit-2.5.2-development/docs/MANUAL_GAMEPLAY_TESTS.md)
for the candidate-specific implementation and release checks.

## Validation status

The 2.5.2 candidate has not completed graphical client or human multiplayer
validation. See [development status](Development-Status) before testing a
development package; no Stable release is claimed.
