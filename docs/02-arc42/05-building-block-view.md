# 5. Building block view

The static structure of the game: the blocks, what each one is responsible for, and where it lives.

## Level 1: repository

The run-time system is one desktop app with two asset folders. Its containers are drawn in
[C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Game App | The window (`App`) and the game panel (`FlappyBird`), compiled with `javac` and run with `java` | `Project 1/App.java`, `Project 1/FlappyBird.java` |
| FlappyBird (game panel) | Holds the game state, the loop, physics, collision, scoring, drawing, keyboard input and sound | `Project 1/FlappyBird.java` |
| Image Assets | Background, bird and two pipe sprites | `Project 1/Image` |
| Sound Assets | Background music and the game over sound | `Project 1/Song` |
| Photo (not run time) | Development diagrams and screenshots | `Project 1/Photo` |
| Presentation (not run time) | Project presentation file | `Project 1/Presentation` |

`App` creates the 360 by 640 `JFrame`, adds the game panel, and shows the window. It has no
logic of its own.

## Level 2: FlappyBird

The `FlappyBird` class holds all the logic. Its parts are the components of
[C4 Level 3: Game App](../03-c4-model/03-component.md#game-app).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Asset Loader | The constructor loads four images and two WAV files | `Project 1/FlappyBird.java` |
| Game State | Bird and Pipe objects, vertical speed, gravity, score, game over flag. `isPaused` is declared but never read. | `Project 1/FlappyBird.java` |
| Game Timer | `javax.swing.Timer` every 16 ms. Calls `actionPerformed`. | `Project 1/FlappyBird.java` |
| Pipe Timer | `javax.swing.Timer` every 1500 ms. Calls `placePipes`. | `Project 1/FlappyBird.java` |
| Game Logic | `actionPerformed` (one tick), `move` (gravity, pipe motion, score, collision), `isCollision`, `placePipes` | `Project 1/FlappyBird.java` |
| Renderer | `paintComponent`, `draw` and `drawCryingCharacter`: background, bird, pipes, score, game over screen | `Project 1/FlappyBird.java` |
| Key Input | `keyPressed`: Space sets the vertical speed to -9. After game over, Space also resets the game. | `Project 1/FlappyBird.java` |
| Sound Player | Starts and stops the background clip and plays the game over clip | `Project 1/FlappyBird.java` |

The `Bird` and `Pipe` inner classes hold position, size and image. A `Pipe` also has a `passed`
flag that records whether the bird has scored it.

**Evidence:** `Project 1/App.java`, `Project 1/FlappyBird.java`
