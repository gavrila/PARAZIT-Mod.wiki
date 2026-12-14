# Development status

## 2.6.0 maintenance preview

[PR #18](https://github.com/gavrila/PARAZIT-Mod/pull/18) preserves launcher selections between rounds and removes Engineer Alarm Trap and Bullet Whizz from the proposed build. The published v2.6.0 package retains its original features and configuration. See the [maintenance CVAR reference](Maintenance-CVAR-Reference) for the branch configuration.

## Current development

PARAZIT-Mod 2.6.0 is in isolated validation. See [WWII Extended Arsenal](WWII-Extended-Arsenal) for the two Soldier launchers, [Changelog](Changelog) for gameplay and configuration changes, and [Server CVAR reference](Cvar-Reference) for settings. Development is tracked in [draft pull request #17](https://github.com/gavrila/PARAZIT-Mod/pull/17).

## Published releases

Use [GitHub Releases](https://github.com/gavrila/PARAZIT-Mod/releases) for versioned packages and release notes.

## PARAZIT-Mod 2.5.0 Player Evolution

The 2.5.0 profile progression work is not part of a stable release. The
combined development pull request includes authenticated SQLite totals,
permanent rank progress, daily and weekly eligible-kill goals, profile title
and avatar customization, four profile pages, five lifetime medals, and a
leaderboard. Bots, warmup, team kills, unauthenticated players, and repeated
farming are excluded from progression.

This work is proposed in [pull request #14](https://github.com/gavrila/PARAZIT-Mod/pull/14)
and is integrated into the combined draft [pull request
#15](https://github.com/gavrila/PARAZIT-Mod/pull/15). It has passed standalone
platform builds, CTest, package validation, and server-module load checks.
Manual client-menu and multiplayer verification remains open.

## PARAZIT-Mod 2.5.1 Combat Experience

[Pull request #13](https://github.com/gavrila/PARAZIT-Mod/pull/13) contains
First Blood/revenge notifications, human-only bounty and nemesis state, match
MVP announcements, a snapshot-limited private post-death camera, camera
settings, lifetime leaderboard integration, and armed-dynamite safeguards.
It is integrated with 2.5.0 and 2.5.2 in draft [pull request
#15](https://github.com/gavrila/PARAZIT-Mod/pull/15).

The standalone 2.5.1 build, documentation, package, and dedicated startup
checks passed. The combined head passes Quick Linux, Quick Mixed Platforms,
Documentation, and Multi-Platform workflows. Current artifacts are available
in [Actions run 48437460928](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48437460928).

## PARAZIT-Mod 2.5.2 Game Modes

Draft [pull request #15](https://github.com/gavrila/PARAZIT-Mod/pull/15) is
based on the 2.5.0 profile branch and integrates the 2.5.1 combat branch. It
keeps Objective and Last Man Standing and adds optional native random events. Objective gameplay and
random events remain unchanged by default.

Previously validated head: `cf4b0a71618f0fe88d9a970e1f950bd9a8ea18d4`.

- GitHub Actions passed for this exact head: Windows MSVC x86/x64, Linux x86_64/ARM64/i386, Alpine/musl, macOS Intel/Apple Silicon, Android ABIs, WebAssembly, Ubuntu/Fedora/Debian module loading, documentation, regression checks, and release package aggregation. See [Multi-Platform workflow](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48640626826).
- The package job validated the versioned PK3 and all 12 platform packages, produced the Full and Server Config ZIP archives, and generated SHA-256 checksums. These are temporary Actions artifacts, not a Stable release.
- The Windows ET Legacy 2.86.2 headless run loaded the x86 qagame, the development PK3, Oasis, PARAZIT SQLite, Omni-Bot 0.92 with 147 goals, and loose PRZAC configuration on loopback. PRZAC read 1 CVAR rule, 26 forced CVARs, 31 cheat CVARs, 19 signatures, and 306 hashes; its listener initialized and the server shut down cleanly. The code-11 smoke failure was caused by a no-TTY launch closing stdin before initialization; using a TTY resolved that harness failure.
- An isolated migrated-config check preserved the copied 2.4.5 database records and GUID set, passed SQLite integrity, created the migration backup and `parazit.db`, and left production data unchanged. The configuration generator verifies 360 unique cvars without duplicates; optional `przac_memoryScan` stays disabled by default.
- The earlier Windows build passed local package and server startup checks. The current build is pending fresh validation after the scope change.
- Graphical menu/HUD and camera checks remain outstanding at 4:3, 16:9, 16:10, and ultrawide resolutions, including keyboard and mouse navigation. Computer Use launch of the graphical game is restricted. Keep PR #15 in draft and do not publish Stable before the gameplay and visual acceptance checks pass.

## Manual validation

Use the version-matched client/server packages and the complete
[manual graphical and gameplay test checklist](https://github.com/gavrila/PARAZIT-Mod/blob/parazit-2.5.2-development/docs/MANUAL_GAMEPLAY_TESTS.md).
It covers clean install, menus at four aspect ratios, mouse/keyboard navigation,
profile privacy and persistence, 2.5.1 combat behavior, Objective/LMS baselines,
random-event bounds, bots, reconnects, and transitions.

## Validation policy

Keep PR #15 in draft and do not publish Stable until the required manual
multiplayer and graphical tests are complete and reviewed. No 2.5.2 Stable
release is claimed.

- Native objective-camera request authorization is covered by `camera_rules_test` in Windows CTest. The client options menu now exposes the Objective preference; the server rejects requests from alive players and the renderer drops cached feeds when authorization is disabled.
