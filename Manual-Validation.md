# Manual graphical and gameplay validation

Use the matching build from the 2.5.2 draft only. Record the engine version,
package SHA-256, map, resolution, and outcome. This checklist is separate from
CI build and package validation.

Run the matching dedicated server and client modules from the same package.
Use at least two human clients for combat modes and three for infection and
team-balance scenarios. `g_parazitGameMode` is latched; restart the server after
changing it.

## Clean install and menus

- [ ] Launch with a new writable homepath containing base ET data and only the
  versioned PARAZIT PK3; do not install a separate media archive.
- [ ] Open the main menu, Options, PARAZIT Clan, chat, voice chat, Limbo, Player
  Profile, ranks, challenges, achievements, and leaderboard.
- [ ] Check 4:3 (1024x768), 16:9 (1920x1080), 16:10 (1920x1200), and ultrawide
  (3440x1440) layouts.
- [ ] Navigate menus by mouse and keyboard; check focus, back, cancel, send,
  admin chat, and confirmations.
- [ ] Confirm chat panels contain text and controls, omit the removed logo, and
  show no missing-asset or menu-script errors.
- [ ] Check the profile's authenticated player name, avatar, title, country
  flag when available, permanent rank, level progress, KD, headshots, accuracy,
  wins/losses, playtime, and objective totals against SQLite.
- [ ] Open rank, daily/weekly challenge, achievement, medal, customization, and
  leaderboard pages. Check navigation and persistence after reconnect without
  duplicate rewards.
- [ ] Change avatar and title; reconnect with the same authenticated GUID and
  then a second GUID. Confirm private profile data cannot be read or changed by
  another identity.

## Combat experience (2.5.1)

- [ ] Verify First Blood, revenge, headshot, streak, and multikill notices with
  client preferences enabled and disabled.
- [ ] Enable the post-death camera. Confirm it only shows the killer already in
  the victim's normal snapshot and never grants free spectator view, hidden
  enemy locations, or historical positions. Check server-disabled behavior,
  timeout, respawn, disconnect, and spectator transitions.
- [ ] Trigger bounty and nemesis states between authenticated human players.
  Check notices, reward/repeat limits, and confirm bots or unauthenticated
  clients cannot farm permanent rewards.
- [ ] Finish matches with multiple players. Verify one MVP announcement using
  the documented contribution rules; cover ties, draws, disconnects, and no
  eligible human players.
- [ ] Test camera options and the lifetime leaderboard by mouse and keyboard;
  ensure existing missile-camera behavior remains intact.
- [ ] Check `g_parazitObjectiveCam 1` and client preference `cg_parazitObjectiveCam 1`
  permit eligible Limbo views. Set each to `0` separately and verify a previously
  selected/cached objective feed stops; confirm alive players cannot request one.
- [ ] Test loose dynamite interaction; armed objective dynamite must stay fixed.

## Regular play and LMS

- [ ] Run Objective with `g_parazitGameMode 0`; test teams, classes, objectives,
  bots, PRZAC, profile progress, MapVote, and round transitions.
- [ ] Run LMS (`g_gametype 5`) on a compatible map; test warmup, survivor flow,
  follow restrictions, round/match limits, and map transitions.

## Gun Game

- [ ] Set `g_parazitGameMode 1`, restart the server, and join with two clients and optional
  Omni-Bots.
- [ ] Check all ten weapon stages and `g_parazitGunGameKillsPerLevel` settings
  of 1 and 2.
- [ ] Confirm death resets the stage and partial stage kills.
- [ ] Confirm pickups cannot bypass the weapon stage.
- [ ] Confirm a final firearm kill does not win; a final knife or throwing-knife
  kill queues intermission.
- [ ] Confirm bots receive and advance the same loadout.

## Zombie Mode

- [ ] Set `g_parazitGameMode 2`, restart the server, and connect two or more players.
- [ ] Verify first zombie announcement, human-team assignment, role-locked team
  changes, and knife-only zombie spawns.
- [ ] Verify infected players cannot pick up weapons or ammo.
- [ ] Test infection delays of 0, 1, and 60 seconds, including limbo and respawn.
- [ ] Test bot infection, disconnect/reconnect, spectator return, and map restart.
- [ ] Confirm no-human match completion and verify it waits while a human remains.

## Random events and transitions

- [ ] Confirm the disabled default leaves regular gravity and speed unchanged.
- [ ] Check each event mask (`1`, `2`, `4`, `7`), announcement, duration, and
  restoration; verify mask `0` selects nothing.
- [ ] Check interval boundaries 59/60/3600/3601 seconds and duration boundaries
  4/5/300/301 seconds.
- [ ] Test warmup, pause, intermission, map restart, bots, reconnects, and
  authenticated profile progression with each mode.
- [ ] Save screenshots at all four aspect ratios and logs for stage advances,
  infections, events, match end, and map transitions.

Report failures before approving a stable release. Do not treat compilation or
PK3 extraction as a substitute for these client/gameplay checks.
