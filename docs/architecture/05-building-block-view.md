# 5. Building block view

## Level 1: repository

```mermaid
flowchart TD
    app["App in Project 1 App.java"] --> game["FlappyBird panel in Project 1 FlappyBird.java"]
    game --> bird["Bird inner class"]
    game --> pipe["Pipe inner class"]
    game --> img["Image folder"]
    game --> snd["Song folder"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| App | Creates the 360 by 640 `JFrame`, adds the game panel, shows the window | `Project 1/App.java` |
| FlappyBird | Game panel. Holds game state, the loop, physics, collision, scoring, drawing, keyboard input and sound | `Project 1/FlappyBird.java` |
| Bird (inner class of FlappyBird) | Position, size and sprite of the bird | `Project 1/FlappyBird.java` |
| Pipe (inner class of FlappyBird) | Position, size, sprite and passed flag of a pipe | `Project 1/FlappyBird.java` |
| Image assets | Background, bird and two pipe sprites | `Project 1/Image` |
| Sound assets | Background music and game over sound | `Project 1/Song` |
| Photo (not run-time) | Development diagrams and screenshots | `Project 1/Photo` |
| Presentation (not run-time) | Project presentation file | `Project 1/Presentation` |

## Level 2: FlappyBird

The `FlappyBird` class is the only class with logic. It has these parts.

```mermaid
flowchart TD
    ctor["Constructor loads images and sounds"] --> gl["Game timer every 16 ms"]
    ctor --> pt["Pipe timer every 1500 ms"]
    gl --> mv["move: gravity, pipe motion, score, collision"]
    gl --> rp["repaint"]
    rp --> dr["draw: background, bird, pipes, score"]
    pt --> pp["placePipes: add a top and a bottom pipe"]
    kb["keyPressed Space"] --> jp["jump, or restart after game over"]
```

| Part | Responsibility |
|------|----------------|
| Constructor `FlappyBird()` | Loads the four images, starts both timers and starts the music |
| `actionPerformed` | Game timer callback. Runs `move`, then `repaint`. Stops everything on game over. |
| `move` | Applies gravity to the bird, moves pipes left by 4 pixels, adds score, and sets game over on collision or when the bird falls below the window |
| `isCollision` | Rectangle overlap test between the bird and a pipe |
| `placePipes` | Adds a top pipe and a bottom pipe at a random height, with a 160 pixel gap |
| `draw` and `paintComponent` | Draws the background, bird, pipes, score or the game over screen |
| `keyPressed` | Space sets the vertical speed to -9. After game over, Space also resets the game. |
| `stopAudio` and `GameOverSoundEffect` | Stop the music and play the game over sound |
