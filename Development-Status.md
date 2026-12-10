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

- Quick Linux 64-bit, Quick Mixed Platforms, and Documentation workflows passed
  for this exact head. The full Multi-Platform workflow is running at
  [Actions run 48441856374](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48441856374).
  Windows x86/x64 MSVC, Linux x86/x64/ARM64, Alpine/musl, macOS Apple Silicon,
  Android ABIs, and WebAssembly jobs have completed successfully; macOS Intel
  and final package assembly are still pending.
- The preceding combined head's Full package passed the 15-file SHA256 manifest
  and archive CRC checks, and its Windows x86 dedicated server loaded the
  versioned PK3 and Oasis map. This does not yet validate the new numeric PRZAC
  configuration parser or the current head's package; those checks will follow
  the current workflow's package build.
- The current source adds bounded numeric rules through `przac_cvarFile`, with
  built-in policy retained when that optional file is empty or unavailable.
  The rule parser is documented in the repository's PRZAC guide.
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
