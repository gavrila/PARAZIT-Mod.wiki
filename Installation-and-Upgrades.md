# Installation and upgrades

1. Download the package for your installed engine from the [release page](https://github.com/gavrila/PARAZIT-Mod/releases). Match the server module to the engine operating system and architecture.
2. Install the client PK3 and matching server module in the `parazit` mod directory. Keep public configuration and editable rules as loose files in the server's writable mod directory.
3. Edit `server.cfg` and `parazit.cfg`, then fill only the required fields in the local `server-private.cfg`.
4. Start the engine with `+set fs_game parazit +exec server.cfg`. Use the correct dedicated executable for your platform. If the writable directory is custom, set `fs_homepath` explicitly.

To upgrade, stop the server and back up the writable mod directory before copying new binaries or assets. Preserve `server-private.cfg`, existing player data, custom rules, and the same writable directory. Let the server open the database on first startup and check its console. The default database migration preserves player IDs, GUIDs, and privileges and retains the original plus a backup. Custom database names configured with `g_userConfig` stay in use. PRZAC imports supported previous rules and data into `przac/`, leaving the originals in place.

See [server configuration](Server-Configuration) and [troubleshooting](Troubleshooting).
