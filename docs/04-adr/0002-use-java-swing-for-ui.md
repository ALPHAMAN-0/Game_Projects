---
status: accepted
date: 2025-05-03
decision-makers: project maintainers
---

# Use Java Swing for the user interface

## Context and Problem Statement

The game is a single desktop window with a background, a bird, pipes and a score. The README asks
for Java JDK 8 or later and names no other dependency. Which user interface toolkit should draw the
window?

## Considered Options

* Java Swing (`JFrame`, `JPanel`) with custom painting
* JavaFX
* A game engine such as libGDX, or another language such as Python with pygame

## Decision Outcome

Chosen option: "Java Swing with custom painting", because it ships with the JDK, needs no extra
library, and the drawing code stays short (reason inferred: the repository does not state it).

### Consequences

* Good, because there are no extra dependencies. Only the JDK is needed.
* Good, because the drawing code is short and easy to follow.
* Bad, because Swing is an older toolkit. Its painting model needs care.
* Bad, because changing the toolkit would touch `Project 1/App.java` and all of
  `Project 1/FlappyBird.java`.

### Confirmation

`Project 1/App.java` imports `javax.swing.JFrame`. `Project 1/FlappyBird.java` imports
`javax.swing` and extends `JPanel`, and draws in `paintComponent`. No other UI library is imported.

## Pros and Cons of the Options

### JavaFX

* Good, because it is a newer toolkit with a scene graph and CSS styling (general knowledge).
* Bad, because it is a separate module, and it is not part of the standard JDK in later versions
  (inferred).

### libGDX, or pygame in Python

* Good, because the game loop, input and audio helpers are built in.
* Bad, because it adds a dependency, or the code would no longer be Java.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Project 1/App.java`, `Project 1/FlappyBird.java`, `README.md`. The first commit with these sources is
`be9eac8` (2025-05-03). The original reasoning was not recorded; points marked (inferred) are
reconstructed.
