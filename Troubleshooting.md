# Troubleshooting

| Symptom | Check |
| --- | --- |
| The engine loads the wrong mod or module | Confirm `fs_game parazit`, the engine architecture, the writable mod directory, and the server module filename. |
| Clients cannot join after an upgrade | Deploy the PK3 from the same release as the server module. Check the engine's download and purity settings. |
| Configuration changes have no effect | Check execution order and whether the cvar requires a map restart. Verify the file is in the writable mod directory. |
| An automatic role is missing | Check the confirmed GUID with `!userinfo`, verify the client's private key, and reconnect. Keep credentials out of support reports. |
| Lifetime data is missing | Enable collection, authenticate with the same account, join a playing team, and check SQLite and game initialization logs. |
| PRZAC reports incomplete modules | Review the player's `!przac_status`, confirm the client package matches the server, and check the integrity logs. |
| An upgrade starts with an empty database | Stop the server, confirm `fs_homepath` and `g_userConfig`, and compare against your pre-upgrade backup before attempting a restore. |

Include the mod version, engine version, operating system, and reproduction steps when requesting [support](https://github.com/gavrila/PARAZIT-Mod/issues). Redact keys, passwords, private addresses, and player identifiers.
