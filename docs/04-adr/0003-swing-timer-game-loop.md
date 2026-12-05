---
status: accepted
date: 2025-05-03
decision-makers: project maintainers
---

# Drive the game loop with a Swing timer

## Context and Problem Statement

The game must update the bird and the pipes, and then redraw, at a steady rate. The game draws in
Swing and is single-threaded. How should the loop be driven?

## Considered Options

* Two `javax.swing.Timer` objects: a 16 ms game timer and a 1500 ms pipe timer
* A thread with a sleep loop
* `java.util.Timer`, or a fixed time step based on `System.nanoTime`

## Decision Outcome

Chosen option: "Two Swing timers", because the game logic and the drawing run on the same thread, so
no locking is needed, and the code stays short (reason inferred: the repository does not state it).

### Consequences

* Good, because the game logic and the drawing run on the same thread. No locking is needed.
* Good, because the code is short.
* Bad, because movement is per tick, not per second. The game speed depends on timer accuracy
  (see [R-02](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because a slow frame changes how the game plays. This is not measured.

### Confirmation

`Project 1/FlappyBird.java` creates the two `Timer` objects with delays of `1000/60` (16 ms, integer
division) and `1500`. The game creates no other thread (see
[arc42 §8 Threading](../02-arc42/08-crosscutting-concepts.md#threading)).

## Pros and Cons of the Options

### A thread with a sleep loop

* Good, because it gives full control of the timing.
* Bad, because it must coordinate with the Swing event thread for drawing (inferred).

### `java.util.Timer`, or a fixed time step

* Good, because movement can be based on elapsed time.
* Bad, because it needs more code and thread-safe access to the game state (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Project 1/FlappyBird.java`. The first commit with this file is `be9eac8` (2025-05-03). The original
reasoning was not recorded; points marked (inferred) are reconstructed. See also
[arc42 §4](../02-arc42/04-solution-strategy.md).
