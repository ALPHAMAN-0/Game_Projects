# ADR-0002: Use Java Swing for the user interface

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The game is a single desktop window with a background, a bird and pipes, and a score. The README
asks for Java JDK 8 or later and has no other dependencies. `Project 1/App.java` builds a
`JFrame`, and `Project 1/FlappyBird.java` extends `JPanel` and draws in `paintComponent`.

## Decision
We use Java Swing (`JFrame`, `JPanel`) and custom painting with `Graphics.drawImage` for the window and the game drawing.

## Alternatives Considered

### Alternative 1: JavaFX
- **Pros**: A newer UI toolkit with a scene graph and CSS styling.
- **Cons**: Separate module, and not part of the standard JDK for later versions (inferred).
- **Why not**: The repo does not say. Swing needs no extra library (inferred).

### Alternative 2: A game engine such as libGDX or a language such as Python with pygame
- **Pros**: Built-in game loop, input and audio helpers.
- **Cons**: Extra dependency or another language. The code would no longer be Java.
- **Why not**: The repo does not say. The project is Java (inferred).

## Consequences

### Positive
- No extra dependencies. Only the JDK is needed.
- Drawing code is short and easy to follow.

### Negative
- Swing is an older toolkit. Its look and its painting model need care.

### Risks
- Changing to another toolkit would touch `Project 1/App.java` and all of `Project 1/FlappyBird.java`.
