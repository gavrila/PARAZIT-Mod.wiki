# Rotation and roster

## 2.4.5 scheduling, popularity, and roster settings

| Setting | Default | Values |
| --- | --- | --- |
| `g_parazitRotationHours` | Empty | Space-separated `map:open-close`, using server-local hours `0`–`23`. Opening is inclusive and closing is exclusive. A range such as `18-06` wraps across midnight. Equal hours allow all day. |
| `g_parazitRotationMinAge` | `0` | `0`–`12` recent maps to exclude from automatic rotation. MapVote retains its own age setting. |
| `g_parazitRotationWeights` | Empty | Space-separated `map:weight` entries with weights `1`–`100`. A map without a configured weight starts at `1`. |
| `g_parazitRotationPopularity` | `0` | `1` adds up to 100 persisted MapVote ballots to each map's selection weight. |
| `g_parazitBotMaps` | Empty | Space-separated `map:target` or `map:target:difficulty` overrides. Targets use `0`–`64` and remain subject to human slot reservations. |
| `g_parazitBotDifficulty` | `0` | `0` leaves Omni-Bot settings as configured. `1`–`6` applies the Omni-Bot runtime difficulty command. |
| `g_parazitBalanceCountBots` | `0` | Use `1` to count bots in team populations. Only humans are candidates for an automatic team move. |
| `g_parazitBalanceThreshold` | `2` | Population difference required for a move, clamped to `2`–`64`. |
| `g_parazitBalanceSkill` | `0` | Warmup skill balancing threshold, `0`–`100`. A nonzero value enables a pair swap when two equally populated human teams can improve their average K/D score. Uses recorded lifetime kills and deaths when available, otherwise the round counters. |

Managed bots fill the least represented class on the selected team. When vote
filtering is enabled, the chosen population pool, per-map limits, and time
windows apply to the MapVote candidate list. A valid vote winner still takes
precedence over the automatic rotation. With no eligible map, the original
next-map command remains the fallback.
