---
status: accepted
date: 2025-05-03
decision-makers: project maintainers
---

# One folder per game project

## Context and Problem Statement

The repository is a collection of small game projects. Where should each game's files live, so that
the games stay separate and new ones are easy to add?

## Considered Options

* One `Project N/` folder for each game, at the repository root
* One repository for each game
* One shared folder or package for all games

## Decision Outcome

Chosen option: "one `Project N/` folder for each game, at the repository root", because each game
stays self-contained, and the repository holds several games (reason inferred: the repository does not
state it).

### Consequences

* Good, because each game can be copied, compiled and run on its own.
* Good, because a new game follows the same layout as the README's Project Structure section.
* Bad, because code shared between games has to be copied, and constants are repeated (see
  [R-07](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because each game repeats the manual build steps ([ADR-0006](0006-no-build-tool-default-package.md)).

### Confirmation

The [README](../../README.md) shows the Project Structure of `Project 1/`. The only game folder is
`Project 1/`, and [arc42 §2](../02-arc42/02-architecture-constraints.md) lists the layout as a
convention.

## Pros and Cons of the Options

### One repository for each game

* Good, because each game has its own history and its own settings.
* Bad, because there are more repositories to manage (inferred).

### One shared folder or package for all games

* Good, because code can be shared.
* Bad, because each game is no longer self-contained (inferred).

## More Information

Backfilled on 2026-12-06 from the code and git history. Evidence: `Project 1/` (added in commit
`be9eac8`, 2025-05-03) and `README.md` (its Project Structure section, added in `aaf9740`,
2026-03-25). The original reasoning was not recorded; points marked (inferred) are reconstructed.
