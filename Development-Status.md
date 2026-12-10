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

Current head: `c053a75da2af019e6be3542ea8c282ff79f29f1b`.

- Documentation, Quick Linux, Quick Mixed Platforms, and the complete Multi-Platform workflow passed for this head: [Documentation](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48581794271), [Quick Linux](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48581794326), [Quick Mixed](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48581794156), and [Multi-Platform](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48581794248). Windows MSVC x86/x64 builds and CTest passed; Linux x86/x64/ARM64, Alpine/musl, macOS Intel/Apple Silicon, Android ABIs, WebAssembly, and glibc runtime-load checks passed.
- The [Full/platform artifact](https://github.com/gavrila/PARAZIT-Mod/actions/runs/48581794248/artifacts/16423343389) is `parazit-multiplatform-release`, with digest `sha256:af0a63a2aa00ef8fd1adfdf2187d8affe9e645a17d8c2e0add89ee2d8d9dfcc1`. All 15 SHA-256 manifest entries match and all 15 nested archives opened and were fully read. The PK3 has 347 entries, includes `parazit-2.5.2.dat` and three Bullet Whizz variants, and has no legacy-branded paths or text. PK3 SHA-256: `8cb1e009d3748dad53b1b1184389a97be43fb2e61de0758771157dd476d74738`.
- A Windows ET Legacy 2.86.2 dedicated-server smoke test using the current package's x86 qagame and PK3 loaded the module, PK3, and Oasis; `gamename` reported `parazit`; SQLite and the PRZAC server initialized. The server used a separate writable home, the loopback address, and port 27999, then exited; the port is closed. This minimal smoke copied the module and PK3 but not the loose PRZAC rule files, so it did not validate those file loaders at this head. No production config or database was changed.
- The server-config generator verifies 360 unique registered cvars (309 configurable and 51 read-only/state/development) with no duplicates. `przac_memoryScan` defaults to `0`; module reporting remains separately configurable.
- The test log showed non-fatal missing `level.db`/`map.db` notices in the fresh staging home and existing engine cvar warnings. PRZAC rule-file warnings in this minimal smoke are due to the omitted loose files, not a package failure.
- No human multiplayer rounds or graphical client/menu checks have been completed. Keep PR #15 in draft and do not publish Stable until the required two-client gameplay and GUI checklist is completed.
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
