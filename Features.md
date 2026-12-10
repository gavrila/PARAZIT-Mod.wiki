# Gameplay and integrity features

## Map voting and rotation

Objective MapVote can show previews, live counts, and a final result. Administrators control eligible maps, exclusions, and recent-map history. Population-aware rotation supports per-map player limits, time windows, popularity and weighting. Rotation eligibility can also filter MapVote candidates. The original next-map command remains available as a fallback.

## Bots and team balance

Omni-Bot support is native. The 2.4.5 release adds managed bot population with human slot reservations, per-map targets and difficulty, plus optional human team balance during warmup or limbo. Privileged and locked players retain protection from automatic moves.

## PRZAC and administration

PRZAC can run cvar checks, validate reported modules, and monitor client heartbeats. Authenticated administrators can inspect recent module counts and audit records. A module report is a diagnostic signal. Use confirmed player identities when investigating an issue.

## Player statistics and reconnects

The 2.4.5 release includes opt-in SQLite totals keyed to authenticated player accounts. The server samples live counters and writes periodically, at intermission, and on shutdown. Reconnect protection restores eligible session data in the configured window. Existing XP Save remains responsible for session XP.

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

## 2.5.0 Player Evolution (development)

The development branch adds a graphical Player Profile backed by authenticated
SQLite identity. It displays lifetime combat and objective totals, permanent
PARAZIT rank and level progress, daily and weekly eligible-kill challenges,
custom titles and selectable avatars. The open [2.5.0 profile progression
pull request](https://github.com/gavrila/PARAZIT-Mod/pull/14) adds separate
rank, challenge, achievement and medal pages. Five lifetime medals unlock at
1, 25, 100, 500 and 1,000 credited progression kills. Progress points exclude
bots, team kills, warmup kills and repeated farming against the same opponent.
Profile customization is restricted to the authenticated player. These changes
are under review and are not part of a stable release yet.

## 2.5.1 Combat Experience (draft)

The open development pull request adds optional human-only bounty and nemesis
announcements, first-blood controls, and a match MVP announcement. Its private
post-death camera uses only the attacker's entity when that entity is already
present in the victim's normal client snapshot. It does not request spectator
state or record a replay. Clients can toggle it from **PARAZIT Options →
Cameras**; server setting `g_parazitKillCam` must also be enabled. It is on in
the distributed development config. The same menu controls six server-authorized missile feeds, enabled by default
with `g_missileCams 63`, and the Limbo objective camera through
`cg_parazitObjectiveCam`. The server allows or denies Limbo objective requests
with `g_parazitObjectiveCam` (default `1`); requests are restricted to dead
players in Limbo and spectators. Disabling either the server cvar or the client
preference immediately stops a cached feed. The objective camera remains
outside the missile bitmask.

The profile's Leaders page displays the same top-ten lifetime-kill leaderboard
as `!stats --top`. The existing projectile kick option can move loose, unarmed
dynamite, while armed objective charges remain fixed. These changes are still
under review. The latest Windows MSVC x86/x64 builds and CTest pass, and a
Windows dedicated-server smoke loaded the development PK3 and PRZAC rules. Full
platform packaging and menu/gameplay verification in ET: Legacy remain
outstanding; this draft is not a stable release.

## 2.5.2 Game Modes (draft)

The open [2.5.2 pull request](https://github.com/gavrila/PARAZIT-Mod/pull/15)
adds native Gun Game, Zombie Mode, and timed movement events without Lua
dependencies for these features. Objective gameplay remains the default.
Last Man Standing reuses the engine's existing `g_gametype 5` implementation.
See [game modes](Game-Modes) for setup and [manual validation](Manual-Validation)
for the pending client-side checks. These features are still in review and are
not part of a stable package.
