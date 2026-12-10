# Client HUD and scoreboard

These settings are archived locally by the client. Each accepts `0` for off or
`1` for on. `cg_parazitKillCam` defaults to `1`; the other settings in this
table default to `0`.

| Setting | Effect |
| --- | --- |
| `cg_parazitKillDetails` | Adds lethal headshots, streaks of at least three, and qualifying multikills to the existing kill message. Enable `cg_drawKillNotifications` to see the text. |
| `cg_parazitKillCam` | Draws the optional private post-death camera when the server also enables `g_parazitKillCam`. It uses only entities already present in the victim's ordinary snapshot and is not a replay. |
| `cg_parazitObjectiveCam` | Client preference for the engine Limbo objective view. Defaults to `1`; server authorization through `g_parazitObjectiveCam` is also required. |
| `cg_parazitHeadshotSound` | Plays the packaged headshot sound for a lethal headshot. |
| `cg_parazitScoreboardRank` | Shows team rank in the scoreboard's current XP or kills order. |
| `cg_parazitScoreboardRoles` | Shows `R` for referees and `SC` for shoutcasters. |
| `cg_parazitScoreboardIntegrity` | Shows `AC` for a received PRZAC heartbeat when the server authorizes the viewer. |

The server sends the heartbeat indicator only to authenticated players with
the PRZAC status command permission. The indicator describes a received
heartbeat. Existing country flags, latency, and match statistics remain
available. Old servers continue to display the original kill notification
fields, and the server's existing `g_killingSpree` setting governs multikills.
