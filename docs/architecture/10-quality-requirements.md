# 10. Quality requirements

## Quality tree

- Quality
  - Functionality
    - Jump responds at once to the Space key
    - Collisions end the game
    - Score counts passed pipes
  - Usability
    - Simple controls, one key
    - Sound feedback at start and at game over
  - Performance
    - Game logic runs about every 16 ms (a code constant, not measured)
  - Maintainability
    - Small code base in one class, with clear comments
  - Portability
    - Runs with Java JDK 8 or later (README claim, not tested)

## Quality scenarios

These targets are read from the code. None of them was measured.

| ID | Quality | Stimulus | Environment | Response | Current state |
|----|---------|----------|-------------|----------|---------------|
| QS-01 | Responsiveness | Player presses Space | Game running | Vertical speed is set to -9 at once. The bird moves on the next game tick, at most about 16 ms later. | Met by design (inferred from code) |
| QS-02 | Fair collision | Bird rectangle overlaps a pipe rectangle | Game running | Game over on the same tick | Met by design (inferred from code) |
| QS-03 | Portability | Developer with JDK 8 or later | Compile and run from `Project 1/` | The game compiles and runs with `javac` and `java` | Not verified (no build was run for this document) |
| QS-04 | Stability over time | A long play session | Pipes added every 1.5 seconds | Frame rate stays steady | Not met by design (pipes are never removed, see [section 11](11-risks-and-technical-debt.md)) |
