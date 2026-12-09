# PARAZIT game modes

This page describes draft 2.5.2 behavior. Keep the 2.4.5 stable configuration
unchanged unless you are testing a matching 2.5.2 development build. These
settings require matching server and client modules.

| Cvar | Default | Values |
| --- | --- | --- |
| `g_parazitGameMode` | `0` | `0` Objective, `1` Gun Game, `2` Zombie Mode. Latched; restart the server to apply reliably. |
| `g_parazitGunGameKillsPerLevel` | `1` | `1`–`10` enemy kills required for each weapon-stage advance. |
| `g_parazitZombieRespawnDelay` | `0` | `0`–`60` seconds before infected players join the zombie team. |
| `g_parazitRandomEvents` | `0` | `0` disabled, `1` enabled. |
| `g_parazitRandomEventInterval` | `180` | `60`–`3600` seconds; values are clamped. |
| `g_parazitRandomEventDuration` | `30` | `5`–`300` seconds; values are clamped. |
| `g_parazitRandomEventTypes` | `7` | Bitmask: `1` low gravity, `2` speed boost, `4` combined event. `0` selects no event. |

## Last Man Standing

Use the engine's built-in `g_gametype 5` and LMS cvars such as
`g_lms_roundlimit` and `g_lms_matchlimit`. Use a map with compatible LMS
spawns and scripts.

## Gun Game

Set `g_parazitGameMode 1`, then restart the map. Players progress through
knife, team sidearm, team SMG, Sten, M97, PPSH, Garand, FG42, Panzerfaust, and
a final knife. Enemy kills advance the stage; death resets stage and partial
kills. Pickups are disabled. The final knife or throwing-knife kill queues
normal match intermission. Bots use the same weapon progression.

## Zombie Mode

Set `g_parazitGameMode 2`, then restart the map. At least two live-team players
are needed. The server chooses a human as the first zombie, assigns the other
players to the human team, locks team selection to the assigned role, and
announces infections. Zombies spawn with a knife and cannot pick up weapons or
ammo. A zombie kill infects its human victim after the configured delay. The
round ends when no connected humans remain. Bots can join either side.

Use a map with viable team spawns. Objective-specific buildables and map scripts
are not redesigned for this mode.

## Timed events

Set `g_parazitRandomEvents 1` to enable periodic low-gravity, speed-boost, or
combined movement events. Configure allowed event types with the bitmask and
choose a duration and interval. The server announces each event and restores
the configured `g_gravity` and `g_speed` values afterward. The default is off.

```cfg
set g_parazitGameMode "1"
set g_parazitGunGameKillsPerLevel "2"
set g_parazitRandomEvents "1"
set g_parazitRandomEventInterval "180"
set g_parazitRandomEventDuration "30"
set g_parazitRandomEventTypes "7"
```
