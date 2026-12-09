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

The full planned 2.5.0 scope is not complete yet. Achievements and medals still
need implementation and validation before the version can be considered done.

## PARAZIT-Mod 2.5.1 Combat Experience

[Pull request #13](https://github.com/gavrila/PARAZIT-Mod/pull/13) is an open
draft. It currently contains bounty and nemesis tracking, first-blood controls,
a match MVP announcement, a snapshot-limited private post-death camera, a
PARAZIT camera settings menu, authenticated leaderboard UI, and protection
against kicking armed dynamite. These features remain under review.

The latest branch changes still require successful Actions checks, a rebuilt
and inspected versioned client PK3, and an in-game runtime check before merge.
Do not treat successful compilation alone as proof that the menus or gameplay
work correctly.

## PARAZIT-Mod 2.5.2 Fun Game Modes

Last Man Standing, Gun Game, Zombie Mode and configurable random events remain
planned work. Objective mode remains the default and must stay functional.

## Validation policy

Development packages are for testing. Do not publish a stable release until
the required platforms compile, automated tests pass, package contents are
inspected, runtime behavior is verified, and the documentation matches the
released code.
