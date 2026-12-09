# Development status

## Latest stable release

PARAZIT-Mod 2.4.5 is the latest tagged stable release. Use the
[GitHub Releases page](https://github.com/gavrila/PARAZIT-Mod/releases) for
versioned packages and release notes.

## PARAZIT-Mod 2.5.0 Player Evolution

The Player Evolution work is integrated in the main development branch but is
not a stable release. The current profile supports authenticated SQLite totals,
permanent rank progress, daily and weekly eligible-kill goals, and profile title
and avatar customization. Bots, warmup, team kills and repeated farming are
excluded from progression. A graphical lifetime-kill leaderboard is part of
the 2.5.1 draft, not yet integrated into main.

The remaining 2.5.0 profile pages and five lifetime progression medals are
proposed in [pull request #14](https://github.com/gavrila/PARAZIT-Mod/pull/14).
The medals are derived from eligible progression kills at thresholds of 1, 25,
100, 500 and 1,000, so they persist with the existing authenticated SQLite
counter without a second reward ledger. The PR is a draft; its full platform
build and package validation passed, and the PK3 includes the profile, rank,
challenge and achievement menu definitions plus the original PARAZIT panel art.
ET: Legacy runtime verification remains required before merge.

## PARAZIT-Mod 2.5.1 Combat Experience

[Pull request #13](https://github.com/gavrila/PARAZIT-Mod/pull/13) is an open
draft containing bounty and nemesis tracking, first-blood controls, a match
MVP announcement, a snapshot-limited private post-death camera, PARAZIT camera
settings, authenticated leaderboard UI, and armed-dynamite protection. Its
changes are also integrated in the combined draft [pull request
#15](https://github.com/gavrila/PARAZIT-Mod/pull/15) for compatibility testing.

The standalone 2.5.1 branch's quick builds, documentation build, full platform
builds, and versioned client PK3 inspection passed. ET Legacy dedicated-server
startup loaded its package and native qagame module on Oasis. Menu and
multiplayer gameplay verification remains required before merge. Do not treat
successful compilation or module loading alone as proof that the menus or
gameplay work correctly.

## PARAZIT-Mod 2.5.2 Game Modes

[Pull request #15](https://github.com/gavrila/PARAZIT-Mod/pull/15) is an open
draft based on the 2.5.0 profile branch and integrates the 2.5.1 combat branch.
It implements native, opt-in Gun Game,
Zombie Mode, and timed random movement events; it reuses ET's built-in Last Man
Standing support. Objective gameplay and random events remain unchanged by
default. The pull request adds regression coverage, cvar documentation, and a
manual visual/gameplay checklist. Combined PR #15 commit `f12b223` has fresh
Linux, Windows, macOS, Android, WebAssembly, documentation, and packaging checks
in progress. The preceding 2.5.2 candidate passed all platform builds and
produced a Full package whose SHA-256 manifest verified. ET: Legacy dedicated
startup loaded the versioned PK3 and native qagame module, initialized the
PARAZIT database, and ran Oasis headless. Multiplayer mode behavior and
graphical menus remain for manual validation; Omni-Bot is not installed locally.
The PR remains a draft and no stable release is claimed.

## Validation policy

Development packages are for testing. Do not publish a stable release until
the required platforms compile, automated tests pass, package contents are
inspected, runtime behavior is verified, and the documentation matches the
released code.
