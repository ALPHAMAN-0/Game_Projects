# Requirements traceability matrix

**Date of reconstruction**: 2026-12-05

## Sources

- `README.md` (root) and `Project 1/README.md`. They describe features, controls and a state diagram.
- Everything else is `Inferred from code`, from reading `Project 1/App.java` and `Project 1/FlappyBird.java`.

## Status legend

- **Implemented**: the code does what the requirement says. Read, not run.
- **Partial**: the code does part of the requirement, or does it with a known gap.
- **Not implemented**: the requirement is described in the docs but missing from the code.
- **Unverified**: cannot be checked by reading the code alone (for example, a Java version).

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The bird jumps when the player presses Space | `README.md` (Controls) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-swing-timer-game-loop.md) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-02 | The bird falls with gravity between jumps | `README.md` (Features) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-swing-timer-game-loop.md) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-03 | Pipes appear at random heights every 1.5 seconds | `README.md` (Features) | [§5](../architecture/05-building-block-view.md) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-04 | Touching a pipe or the bottom edge ends the game | `README.md` (Features: screen boundaries) | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Project 1/FlappyBird.java` | None (no automated test) | Partial (the top edge only stops the bird, see R-06) |
| FR-05 | The score rises as the bird passes pipes | `README.md` (Features) | [§8](../architecture/08-crosscutting-concepts.md) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-06 | Background music plays, and a game over sound plays at game over | `README.md` (Features) | [§4](../architecture/04-solution-strategy.md), [ADR-0004](../adr/0004-javax-sound-clip-for-audio.md) | `Project 1/FlappyBird.java`, `Project 1/Song` | None (no automated test) | Implemented |
| FR-07 | Space restarts the game after game over, and the game over screen shows the score | Inferred from code (the README state diagram also shows restart) | [§6](../architecture/06-runtime-view.md) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-08 | A mouse click makes the bird jump | `README.md` (Controls) | [§4](../architecture/04-solution-strategy.md) | None. There is no mouse listener in `Project 1/FlappyBird.java`. | None (no automated test) | Not implemented |
| FR-09 | The game can be paused and resumed | `README.md` (state diagram: Paused) | [§11](../architecture/11-risks-and-technical-debt.md) | None. `isPaused` is declared but never read in `Project 1/FlappyBird.java`. | None (no automated test) | Not implemented |
| FR-10 | The game has a win state | `README.md` (state diagram: win) | [§11](../architecture/11-risks-and-technical-debt.md) | None. No win condition in `Project 1/FlappyBird.java`. | None (no automated test) | Not implemented |
| NFR-01 | The window has a fixed size of 360 by 640 and cannot be resized | Inferred from code | [§2](../architecture/02-architecture-constraints.md), [§10](../architecture/10-quality-requirements.md) | `Project 1/App.java` | None (no automated test) | Implemented |
| NFR-02 | The code runs on Java JDK 8 or later | `README.md` (How to Run) | [§2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-use-java-swing-for-ui.md) | `Project 1/FlappyBird.java`, `Project 1/App.java` | None (no automated test). Not run for this document. | Unverified |
| NFR-03 | The game compiles and runs with `javac` and `java` from `Project 1/`, with no build tool | `README.md` (How to Run) | [§7](../architecture/07-deployment-view.md), [ADR-0006](../adr/0006-no-build-tool-default-package.md) | `Project 1/App.java` | None (no automated test). Not run for this document. | Unverified |
| NFR-04 | Sound errors are logged and do not stop the game | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-javax-sound-clip-for-audio.md) | `Project 1/FlappyBird.java` | None (no automated test) | Partial (restart throws NullPointerException if the music failed to load, see R-04) |

## Coverage summary

- Requirements: 14 in total, 10 functional (FR) and 4 non-functional (NFR).
- Requirements with automated tests: 0 of 14.
- Status: 7 Implemented, 2 Partial, 3 Not implemented, 2 Unverified.
- Functional: 6 Implemented, 1 Partial, 3 Not implemented.
- Non-functional: 1 Implemented, 1 Partial, 2 Unverified.

## Gaps

Requirements without automated tests: all 14. The repository has no test files.

Documented features missing from the code:
- FR-08: mouse click jump (`README.md`, Controls).
- FR-09: pause and resume (`README.md`, state diagram).
- FR-10: win state (`README.md`, state diagram).

Other gaps:
- FR-04: the top edge does not end the game, but the README says screen boundaries do.
- NFR-04: a failed music load causes a restart error (see [R-04](../architecture/11-risks-and-technical-debt.md)).
