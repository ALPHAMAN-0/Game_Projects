# Requirements Traceability Matrix

The requirements come from the repository README (feature list, controls, run steps and the state
diagram) and from behaviour the code clearly implements (marked `Inferred from code`). They were
traced against commit `2006bf2` on 2026-12-06. The IDs from the 2026-12-05 matrix are kept: they are
never renumbered or reused. The new rows are FR-11, FR-12, NFR-05 and NFR-06.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The bird jumps when the player presses Space | `README.md` (Controls) | [§5 Level 2](../02-arc42/05-building-block-view.md#level-2-flappybird), [C4 Key Input](../03-c4-model/03-component.md#game-app) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-02 | The bird falls with gravity between jumps | `README.md` (Features) | [§8 Physics and collision](../02-arc42/08-crosscutting-concepts.md#physics-and-collision), [ADR-0003](../04-adr/0003-swing-timer-game-loop.md) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-03 | Pipes appear at random heights every 1.5 seconds | `README.md` (Features) | [§6 Scenario 1](../02-arc42/06-runtime-view.md#scenario-1-start-up), [C4 Pipe Timer](../03-c4-model/03-component.md#game-app) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-04 | Touching a pipe or the bottom edge ends the game | `README.md` (Features: collision with pipes and screen boundaries) | [§8 Physics and collision](../02-arc42/08-crosscutting-concepts.md#physics-and-collision), [§11 R-06](../02-arc42/11-risks-and-technical-debt.md) | `Project 1/FlappyBird.java` | None (no automated test) | Partial |
| FR-05 | The score rises as the bird passes pipes | `README.md` (Features: score tracking) | [§8 Scoring](../02-arc42/08-crosscutting-concepts.md#scoring) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-06 | Background music plays, and a game over sound plays at game over | `README.md` (Features: sound effects) | [§4](../02-arc42/04-solution-strategy.md), [ADR-0004](../04-adr/0004-javax-sound-clip-for-audio.md) | `Project 1/FlappyBird.java`, `Project 1/Song` | None (no automated test) | Implemented |
| FR-07 | Space restarts the game after game over, with the score reset and the music restarted | `README.md` (state diagram: restart). The score reset is inferred from code. | [§6 Scenario 3](../02-arc42/06-runtime-view.md#scenario-3-game-over-and-restart) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-08 | A mouse click makes the bird jump | `README.md` (Controls) | [§11 R-03](../02-arc42/11-risks-and-technical-debt.md) | None. There is no mouse listener in `Project 1/FlappyBird.java`. | None (no automated test) | Not implemented |
| FR-09 | The game can be paused and resumed | `README.md` (state diagram: Paused) | [§11 R-03](../02-arc42/11-risks-and-technical-debt.md) | None. `isPaused` is declared but never read in `Project 1/FlappyBird.java`. | None (no automated test) | Not implemented |
| FR-10 | The game has a win state | `README.md` (state diagram: win) | [§11 R-03](../02-arc42/11-risks-and-technical-debt.md) | None. There is no win condition in `Project 1/FlappyBird.java`. | None (no automated test) | Not implemented |
| FR-11 | The current score is shown during play | Inferred from code | [C4 Renderer](../03-c4-model/03-component.md#game-app), [§5 Level 2](../02-arc42/05-building-block-view.md#level-2-flappybird) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| FR-12 | Closing the window exits the program | Inferred from code | [§5 Level 1](../02-arc42/05-building-block-view.md#level-1-repository) | `Project 1/App.java` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The window has a fixed size of 360 by 640 and cannot be resized | Inferred from code | [§2](../02-arc42/02-architecture-constraints.md), [§10](../02-arc42/10-quality-requirements.md) | `Project 1/App.java` | None (no automated test) | Implemented |
| NFR-02 | The code runs on Java JDK 8 or later | `README.md` (How to Run) | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0002](../04-adr/0002-use-java-swing-for-ui.md) | `Project 1/FlappyBird.java`, `Project 1/App.java` | None (no automated test). Not run for these docs. | Unverified |
| NFR-03 | The game compiles and runs with `javac` and `java` from `Project 1/`, with no build tool | `README.md` (How to Run) | [§7](../02-arc42/07-deployment-view.md), [ADR-0006](../04-adr/0006-no-build-tool-default-package.md) | `Project 1/App.java` | None (no automated test). Not run for these docs. | Unverified |
| NFR-04 | Sound load errors are reported and do not stop the game | Inferred from code | [§8 Error handling](../02-arc42/08-crosscutting-concepts.md#error-handling), [ADR-0004](../04-adr/0004-javax-sound-clip-for-audio.md) | `Project 1/FlappyBird.java` | None (no automated test) | Partial |
| NFR-05 | Game state changes run on the Swing event thread only | Inferred from code | [§8 Threading](../02-arc42/08-crosscutting-concepts.md#threading), [ADR-0003](../04-adr/0003-swing-timer-game-loop.md) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |
| NFR-06 | A Space press changes the bird's vertical speed at once, and the next game tick moves the bird | Inferred from code | [§10 QS-01](../02-arc42/10-quality-requirements.md#quality-scenarios), [§4](../02-arc42/04-solution-strategy.md) | `Project 1/FlappyBird.java` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 18 (12 FR, 6 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 11 / 2 / 3 / 2 / 0 |

## Gaps

- **No automated test:** all 18 requirements. The repository has no test files.
- **Stated but not implemented:** FR-08 (mouse click jump), FR-09 (pause and resume) and FR-10
  (win state). All three are in the README.
- **Partial:** FR-04 (the top edge does not end the game, but the README says screen boundaries do;
  see [R-06](../02-arc42/11-risks-and-technical-debt.md)). NFR-04 (a restart after a failed music load
  throws; see [R-04](../02-arc42/11-risks-and-technical-debt.md)).
- **Unverified:** NFR-02 and NFR-03. They depend on the Java version and the run steps, and this review
  did not run them.
