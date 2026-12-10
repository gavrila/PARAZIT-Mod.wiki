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

Current head: `b0033e034e307e6388f4f0684a5b8ba458db6ef1`.

- Quick Linux 64-bit, Quick Mixed Platforms, Documentation, and Multi-Platform
  workflows passed for this exact head: [Quick Linux](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48441856232),
  [Quick Mixed](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48441856247),
  [Documentation](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48441856321),
  and [Multi-Platform](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48441856374).
  Coverage includes Windows x86/x64, Linux x86/x64/ARM64, Alpine/musl, macOS
  Intel/Apple Silicon/universal, Android ABIs, WebAssembly, CTest, and Linux
  runtime module loads on Fedora 44, Ubuntu 24.04, and Debian 12.
- The downloadable [Full/platform artifact](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48441856374/artifacts/16353292304)
  is `parazit-multiplatform-release`, from exact head
  `b0033e034e307e6388f4f0684a5b8ba458db6ef1`. Its GitHub artifact digest is
  `sha256:9a7484d2fa3bf71832fd392874d2d317d25dfcc00df5241ed4a62bc562ab04f2`;
  downloaded bytes matched. All 15 SHA256 manifest entries and all 15 package
  and PK3 archives passed verification. The PK3 has 344 entries, includes
  `parazit-2.5.2.dat`, and contains only current PARAZIT/PRZAC package paths. The Full ZIP includes the
  Windows x86 server module and PRZAC server configs; its private config is the
  blank distributed template.
- ET Legacy 2.86.2 headless startup from that exact Full ZIP loaded its Windows
  x86 qagame, versioned PK3, and Oasis map. PRZAC loaded 1 numeric CVAR rule,
  26 forced CVARs, 31 cheat CVARs, 19 signatures, and 306 MD5 rules. PARAZIT
  SQLite initialized. No obsolete unimplemented-parser or forced-CVAR
  `configname` warning appeared. `g_parazitGameMode` values 1 and 2 took effect
  after `map_restart`; this validates configuration application, not gameplay
  rounds.
- The clean test home lacked optional `GeoIP.dat` and historical `level.db`;
  those absence warnings are test-fixture conditions. ET Legacy also reports
  pre-existing `CVAR_SERVER_CREATED`/`CVAR_PROTECTED` warnings during startup.
- The bounded numeric-rule parser is documented in the repository's PRZAC
  guide and the new [Wiki PRZAC page](PRZAC-Anti-Cheat).
- No client GUI, human multiplayer rounds, or Omni-Bot behavior has been
  verified. Omni-Bot is disabled and is not installed locally; the ET: Legacy
  GUI launch was denied by the authorized Computer Use control.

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
