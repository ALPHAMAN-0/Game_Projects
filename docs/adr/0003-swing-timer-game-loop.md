# ADR-0003: Drive the game loop with a Swing timer

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The game must update the bird and pipes, then redraw, at a steady rate. The game is single-threaded
and draws in Swing. `Project 1/FlappyBird.java` creates a `javax.swing.Timer` with a 16 ms delay
(1000 divided by 60, rounded down by integer division) that calls `actionPerformed`. A second timer with a 1500 ms delay calls `placePipes`.

## Decision
We use two `javax.swing.Timer` objects: the game timer ticks every 16 ms and calls `move` and `repaint`. The pipe timer adds pipes every 1500 ms.

## Alternatives Considered

### Alternative 1: A thread with a sleep loop
- **Pros**: Full control of timing.
- **Cons**: Must coordinate with the Swing event thread for drawing.
- **Why not**: The repo does not say (inferred). The Swing timer is simpler.

### Alternative 2: `java.util.Timer` or a fixed time step with `System.nanoTime`
- **Pros**: Movement can be based on elapsed time.
- **Cons**: More code. Needs thread-safe access to the game state.
- **Why not**: The repo does not say (inferred).

## Consequences

### Positive
- The game logic and drawing run on the same thread. No locking is needed.
- The code is short.

### Negative
- Movement is per tick, not per second. Game speed depends on timer accuracy (see [R-02](../architecture/11-risks-and-technical-debt.md)).

### Risks
- A slow frame changes how the game plays. This is not measured.
