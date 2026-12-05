# 8. Crosscutting concepts

The concepts that run through the whole game: what applies, how each one works, and where it is in
the code.

| Concept | How it is handled |
|---------|-------------------|
| Authentication and authorisation | Not applicable: a single-player local game with no accounts. |
| Input validation | Not applicable: the only input is the Space key, which has no data to validate. |
| Persistence | Not applicable: no save file and no high score storage. |
| Configuration | Constants in the code. No config file and no environment variables. |
| Internationalisation | Not applicable: all text is English and hard-coded in `Project 1/FlappyBird.java`. |
| Networking and security | Not applicable: the game makes no network calls. |

## Error handling

- Sound loading errors are caught in the `FlappyBird` constructor and written with
  `e.printStackTrace()` (`Project 1/FlappyBird.java`). The game keeps running.
- Image loading has no error handling. If an image file is missing, `getResource` returns `null`
  and the constructor fails with an exception (inferred from the code).
- `App.main` declares `throws Exception`. Nothing in the code catches it.

## Logging

No logging framework is used. The only output is the stack trace written to standard error when a
sound fails to load.

## Threading

Swing timers call their listeners on the Swing event thread, as standard Swing does. Key events
also arrive on that thread (inferred from Swing behaviour). The game state is read and written only
from those listeners and from key events. No other threads are created.

## Rendering

The panel draws itself in `paintComponent`, which calls `draw`. Sprites are drawn with `drawImage`
at fixed sizes: bird 34 by 24 pixels, pipes 64 by 512 pixels. The background fills the window. On
game over, `drawCryingCharacter` draws a yellow face, and the score is drawn in black. During play
the score is drawn in white at the top left.

## Physics and collision

- Gravity adds 1 to the vertical speed on each game tick. A jump sets the speed to -9.
- Pipes move left by 4 pixels on each game tick.
- Collision is an overlap test between two rectangles (`isCollision`).
- The bird's top is clamped at 0. The bottom edge ends the game. The top edge does not (see
  [R-06](11-risks-and-technical-debt.md)).
- A new pair of pipes is placed with the top pipe's y between -384 and -128. The bottom pipe starts
  160 pixels below the bottom edge of the top pipe. That 160-pixel space is the gap the bird flies
  through.

## Scoring

Each pipe adds 0.5 when its right edge passes the bird's left edge. Each pair of pipes therefore
adds 1 point. The score is stored as a `double` and shown as an integer.

## Assets and file paths

- Sprites load with `getClass().getResource("./Image/...")`, which resolves on the class path.
- Sounds load with `new File("./Song/...")`, which resolves against the working directory.
- Both folder names must match the file names in the code exactly.

## Code style

Comments name the object-oriented technique used at that place (for example `//abstraction` or
`//polymorphism`). Fields named `widht` and `hight` are misspelt but used consistently (see
[R-09](11-risks-and-technical-debt.md)).

**Evidence:** `Project 1/FlappyBird.java`, `Project 1/App.java`
