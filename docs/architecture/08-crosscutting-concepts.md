# 8. Crosscutting concepts

| Concept | How it is handled |
|---------|-------------------|
| Authentication and authorisation | Not applicable: single-player local game with no accounts. |
| Input validation | Not applicable: the only input is the Space key, and it has no data to validate. |
| Persistence | Not applicable: no save file and no high score storage. |
| Configuration | Constants in the code. No config file and no environment variables. |
| Internationalisation | Not applicable: all text is English and hard-coded in `Project 1/FlappyBird.java`. |

## Error handling

- Sound loading errors are caught in the `FlappyBird` constructor and written with
  `e.printStackTrace()` (`Project 1/FlappyBird.java`). The game keeps running.
- Image loading has no error handling. A missing image file stops the constructor (inferred).
- `App.main` declares `throws Exception`. Nothing in the code catches it.

## Logging

No logging framework is used. The only output is the stack trace written to standard error when a
sound fails to load.

## Threading

Swing timers call their listeners on the Swing event thread (standard Swing behaviour). The game
state is read and written only from those listeners and from key events (inferred from the code).
No other threads are created.

## Rendering

The panel draws itself in `paintComponent`, which calls `draw`. Sprites are drawn with
`drawImage` at fixed sizes: bird 34 by 24, pipes 64 by 512. The background fills the window.

## Physics and collision

- Gravity adds 1 to the vertical speed on each game tick. A jump sets the speed to -9.
- Pipes move left by 4 pixels on each game tick.
- Collision is an overlap test between two rectangles (`isCollision`).
- The bird's top is clamped at 0. The bottom edge ends the game.

## Scoring

Each pipe adds 0.5 when its right edge passes the bird's left edge. Each pair of pipes therefore
adds 1 point. The score is stored as a `double` and shown as an integer.

## Code style

Comments name the object-oriented technique used at that place (for example `//abstraction` or
`//polymorphism`). Fields named `widht` and `hight` are misspelt but are used consistently.
