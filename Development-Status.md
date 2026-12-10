# Development status

## Latest stable release

PARAZIT-Mod 2.4.5 is the latest tagged stable release. Use the
[GitHub Releases page](https://github.com/gavrila/PARAZIT-Mod/releases) for
versioned packages and release notes.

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
adds native opt-in Gun Game and Zombie Mode, configurable timed movement
events, and keeps ET's built-in Last Man Standing. Objective gameplay and
random events remain unchanged by default.

Current head: `7bfe0fd2a79afd721914aeec352a31253663b30f`.

- Windows MSVC x86/x64 builds and CTest pass, including the new camera authorization regression test. Linux x86_64, Linux ARM64, and Alpine/musl builds pass. Android, WebAssembly, Linux i386, macOS, documentation, mixed quick build, and the release-package aggregation are still running for this head. See [Multi-Platform workflow](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48597198768).
- The first camera implementation build exposed a strict qboolean conversion error in the Objective authorization parser. It was corrected before this head and the Windows/Linux ARM64 builds and Windows CTest now pass.
- A Windows ET Legacy 2.86.2 dedicated-server smoke used the MSVC x86 module built from `7bfe0fd`, the 347-entry development PK3, and Oasis on loopback. It loaded PARAZIT, SQLite, and all loose PRZAC rules: 1 CVAR rule, 26 forced CVARs, 31 cheat CVARs, 19 signatures, and 306 hashes. The PRZAC listener started. Console resets confirmed the compiled defaults `g_missileCams 63`, `g_parazitKillCam 1`, and `g_parazitObjectiveCam 1`. Setting the Objective cvar to `0` took effect, and the server shut down cleanly.
- The earlier code-11 smoke was caused by launching the dedicated server without an interactive TTY; its closed stdin made ET Legacy exit before game initialization. With a TTY, the same server loaded qagame normally. This was a test-harness issue, not a PRZAC failure.
- Clean generated configuration and a migrated configuration both loaded. The migration test used a copy of the local 2.4.5 `xmod.db` and synthetic legacy PRZAC files in an isolated home. The production database hash did not change; the copy produced a backup and `parazit.db`. SQLite integrity checks returned `ok`, row counts (55 users, 1 ban, 94 maps) and the GUID-set digest were preserved, and legacy PRZAC files/screenshots remained available after import.
- The cvar generator verifies 361 unique registered cvars (310 configurable, 51 read-only/state/development) with no duplicates. `przac_memoryScan` remains disabled by default and module reporting remains separately configurable.
- Two-human gameplay and graphical validation remain open: combat/camera privacy, Gun Game progression, Zombie infection/round completion, bot interaction, mode transitions, menus/HUD at supported aspect ratios, and keyboard/mouse navigation. Keep PR #15 in draft; do not publish Stable until manual acceptance is complete.
## Manual validation

Use the version-matched client/server packages and the complete
[manual graphical and gameplay test checklist](https://github.com/gavrila/PARAZIT-Mod/blob/parazit-2.5.2-development/docs/MANUAL_GAMEPLAY_TESTS.md).
It covers clean install, menus at four aspect ratios, mouse/keyboard navigation,
profile privacy and persistence, 2.5.1 combat behavior, Objective/LMS baselines,
Gun Game, Zombie Mode, random-event bounds, bots, reconnects, and transitions.

## Validation policy

Keep PR #15 in draft and do not publish Stable until the required manual
multiplayer and graphical tests are complete and reviewed. No 2.5.2 Stable
release is claimed.

- Native objective-camera request authorization is covered by `camera_rules_test` in Windows CTest. The client options menu now exposes the Objective preference; the server rejects requests from alive players and the renderer drops cached feeds when authorization is disabled.
