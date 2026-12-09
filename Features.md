# Gameplay and integrity features

## Map voting and rotation

Objective MapVote can show previews, live counts, and a final result. Administrators control the eligible maps, exclusions, and recent-map history. Population-aware objective rotation selects the small or large map pool. Development builds in the 2.4 series add per-map population limits and can apply rotation eligibility to voting. The original next-map command remains available as a fallback.

## Bots and team balance

Omni-Bot support is native. Development builds from 2.4.1 add a managed bot population with human slot reservations and optional human team balance during warmup or limbo. Privileged and locked players retain existing protection from automatic moves.

## PRZAC and administration

PRZAC can run cvar checks, validate reported modules, and monitor a client heartbeat. Development builds from 2.4.2 pace client scan replies and expose recent module counts to authorized administrators. A module report is a diagnostic signal. Use persistent administration logs and confirmed player identities when investigating an issue.

## Player statistics and reconnects

Development builds from 2.4.3 include opt-in SQLite totals keyed to authenticated player accounts. The server samples live counters and writes periodically, at intermission, and on shutdown. The same-map reconnect feature restores the team-switch cooldown within the configured window. Existing XP Save remains responsible for session XP.

Guides for [Antirush](https://github.com/gavrila/PARAZIT-Mod/blob/main/docs/ANTIRUSH.md) and [VPN filtering](https://github.com/gavrila/PARAZIT-Mod/blob/main/docs/VPN_BLOCKER.md) are maintained with the source.

## 2.4.4 client HUD and scoreboard

The client can show lethal headshots, streak details, and multikill counts in the
kill notification. Headshot sounds and scoreboard labels are optional. The
scoreboard can display team rank, referee and shoutcaster roles, and a PRZAC
heartbeat marker restricted to authenticated viewers with the PRZAC status
permission. Country flags, ping, XP, and match counters remain available.

## 2.4.5 rotation and roster

Automatic rotation can exclude recently played maps, apply server-local time
windows, and select candidates with configured weights and stored MapVote
popularity. Managed Omni-Bot players use eligible teams and underrepresented
classes. Administrators can override the bot target and difficulty per map.
Warmup skill balancing can swap a pair of eligible humans using stored K/D
totals to reduce the gap without changing team sizes.

See [backup and recovery](Backup-and-Recovery) for the new private backup command
and scheduler. Server and client packages should be upgraded together.
