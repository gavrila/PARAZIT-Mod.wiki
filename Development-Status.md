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
draft. It currently contains bounty and nemesis tracking, first-blood controls,
a match MVP announcement, a snapshot-limited private post-death camera, a
PARAZIT camera settings menu, authenticated leaderboard UI, and protection
against kicking armed dynamite. These features remain under review.

The latest branch's quick builds, documentation build, full platform builds,
and versioned client PK3 inspection passed. Menu and gameplay verification in
ET: Legacy is still required before merge. Do not treat successful compilation
alone as proof that the menus or gameplay work correctly.

## PARAZIT-Mod 2.5.2 Fun Game Modes

Last Man Standing, Gun Game, Zombie Mode and configurable random events remain
planned work. Objective mode remains the default and must stay functional.

## Validation policy

Development packages are for testing. Do not publish a stable release until
the required platforms compile, automated tests pass, package contents are
inspected, runtime behavior is verified, and the documentation matches the
released code.
