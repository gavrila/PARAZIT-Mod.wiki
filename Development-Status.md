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
and Documentation workflows. Current full multi-platform build results are
available in [Actions run 48437460928](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48437460928).

## PARAZIT-Mod 2.5.2 Game Modes

Draft [pull request #15](https://github.com/gavrila/PARAZIT-Mod/pull/15) is
based on the 2.5.0 profile branch and integrates the 2.5.1 combat branch. It
adds native opt-in Gun Game and Zombie Mode, configurable timed movement
events, and keeps ET's built-in Last Man Standing. Objective gameplay and
random events remain unchanged by default.

Current head: `20dccca29f62fe6fd13fd898baee926e7fec896a`.

- Quick Linux, Quick Mixed Platforms, and Documentation workflows passed.
- Windows x86/x64, Linux x86/x64/ARM64/musl, Android builds completed so far,
  and WASM builds completed so far passed. The final Multi-Platform workflow
  remains in progress while the macOS Apple Silicon runner is queued; see the
  linked Actions run for live status.
- A headless ET Legacy 2.86.2 Windows x86 dedicated server loaded the 2.5.2
  PK3 and the current-head qagame module, initialized PARAZIT SQLite and PRZAC,
  loaded Oasis, and read the packaged forced-CVAR, cheat-CVAR, signature, and
  MD5 rules. Gun Game and Zombie Mode cvars applied after the required map
  restart. No human multiplayer gameplay, bot behavior, or graphical menus
  have been verified.
- The current Full package is not ready until the remaining platform workflow
  completes. The previous head's package and checksum manifest were verified;
  use only an artifact built from the current head for RC validation.

The ET: Legacy GUI launch was denied by the authorized Computer Use control.
Omni-Bot is not installed locally. Do not treat compilation, module loading,
or cvar activation as proof of in-game gameplay or visual correctness.

## Manual validation

Use the version-matched client/server packages and the complete
[manual graphical and gameplay test checklist](https://github.com/gavrila/PARAZIT-Mod/blob/parazit-2.5.2-development/docs/MANUAL_GAMEPLAY_TESTS.md).
It covers clean install, menus at four aspect ratios, mouse/keyboard navigation,
profile privacy and persistence, 2.5.1 combat behavior, Objective/LMS baselines,
Gun Game, Zombie Mode, random-event bounds, bots, reconnects, and transitions.

## Validation policy

Keep PR #15 in draft and do not publish Stable until the current full
multi-platform build, exact-head package validation, and required manual
multiplayer and graphical tests pass. No 2.5.2 Stable release is claimed.
