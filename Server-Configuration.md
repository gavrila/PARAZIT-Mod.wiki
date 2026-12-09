# Server configuration and cvars

| File | Contents |
| --- | --- |
| `server.cfg` | Host, network, message of the day, and starting map. |
| `parazit.cfg` | Public gameplay, administration, rotation, bots, statistics, and reconnect settings. |
| `server-private.cfg` | Local passwords, VPN keys, and automatic role grants. Loaded after public defaults. |
| `przac/` | Editable integrity rules and the server's PRZAC log and screenshots. |
| `antirush/` | Editable objective-protection rules. |

Keep private configuration local. Bind client display and sound preferences to the client's own configuration. Latched server settings apply at the restart indicated by the engine.

| Setting | Default | Values and behavior |
| --- | --- | --- |
| `g_admin` | See the configuration for your version | Enables the native administration system when set to `1`. |
| `g_autoShoutcaster`, `g_autoReferee` | Empty | Up to three authorized `GUID:KEY` pairs per role. Changes apply on reconnect. |
| `g_parazitPersistentStats` | `0` | Set to `1` to collect authenticated human lifetime totals. Available in 2.4.5 and later. |
| `g_parazitReconnectWindow` | `0` | Set to `1`–`300` seconds for authenticated team cooldown restoration. Available in 2.4.5 and later. |
| `g_parazitGameMode` | `0` | Draft 2.5.2: `0` Objective, `1` Gun Game, `2` Zombie Mode. Latched; restart the map. |
| `g_parazitGunGameKillsPerLevel` | `1` | Draft 2.5.2: `1`–`10` kills to advance each Gun Game stage. |
| `g_parazitZombieRespawnDelay` | `0` | Draft 2.5.2: `0`–`60` seconds before infection changes a player to the zombie team. |
| `g_parazitRandomEvents` | `0` | Draft 2.5.2: `0` off, `1` on. Random events are disabled by default. |
| `g_parazitRandomEventInterval` | `180` | Draft 2.5.2: event interval in seconds, clamped to `60`–`3600`. |
| `g_parazitRandomEventDuration` | `30` | Draft 2.5.2: event duration in seconds, clamped to `5`–`300`. |
| `g_parazitRandomEventTypes` | `7` | Draft 2.5.2 bitmask: `1` low gravity, `2` speed boost, `4` combined event. |

For the complete registered defaults and command reference, build the Sphinx documentation from the same commit as the mod. [Documentation build instructions](https://github.com/gavrila/PARAZIT-Mod/blob/main/docs/README.md)

See [registered server cvars](Cvar-Reference) for the complete public registration table.

## Objective rotation and team controls

| Setting | Default | Values and behavior |
| --- | --- | --- |
| `g_parazitRotation` | `0` | Set to `1` to enable population-based objective rotation fallback. |
| `g_parazitRotationThreshold` | `12` | Selects the large map pool at or above the threshold. Clamped to the supported client limit. |
| `g_parazitRotationSmallMaps`, `g_parazitRotationLargeMaps` | Empty | Ordered lists of installed map names separated by spaces. |
| `g_parazitRotationLimits` | Empty | Per-map inclusive ranges such as `oasis:0-16 goldrush:8-24`. |
| `g_parazitRotationFilterVotes` | `0` | Set to `1` to apply population rules to the MapVote candidate pool. |
| `g_parazitBotTarget` | `0` | Target number of playing clients in objective mode when Omni-Bot is available. |
| `g_parazitBotReserve` | `2` | Number of connection slots the managed bot roster keeps free. |
| `g_parazitTeamBalance` | `0` | `1` balances during warmup. `2` also considers players already in limbo in a live match. |

The full [MapVote controls](https://github.com/gavrila/PARAZIT-Mod/blob/main/docs/MAP_VOTING_2.3.6.md) include candidate pools, exclusions, result time, and recent-map history.
