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
| `g_parazitPersistentStats` | `0` | Set to `1` to collect authenticated human lifetime totals in 2.4.3 development builds. |
| `g_parazitReconnectWindow` | `0` | Set to `1`–`300` seconds for authenticated team cooldown restoration in 2.4.3 development builds. |

For the complete registered defaults and command reference, build the Sphinx documentation from the same commit as the mod. [Documentation build instructions](https://github.com/gavrila/PARAZIT-Mod/blob/main/docs/README.md)
