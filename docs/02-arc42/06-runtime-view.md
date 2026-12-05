# 6. Runtime view

How the parts of the game work together in the scenarios that matter most: start-up, one frame of
play, and game over with restart. The participants are the components of
[C4 Level 3](../03-c4-model/03-component.md#game-app).

## Scenario 1: start-up

The Player runs `java App` from `Project 1/`. `App` shows the window first, then creates the game
panel. The panel's constructor loads the assets and starts the timers.

```mermaid
sequenceDiagram
    actor Player
    participant App
    participant Loader as Asset Loader
    participant PipeT as Pipe Timer
    participant GameT as Game Timer
    participant Sound as Sound Player
    Player->>App: runs java App from Project 1
    App->>App: create JFrame 360 by 640, not resizable, exit on close
    App->>App: show window
    App->>Loader: create game panel
    Loader->>Loader: load background, bird and two pipe images
    Loader->>PipeT: start, 1500 ms
    Loader->>GameT: start, 16 ms
    Loader->>Sound: open and start Squid Game.wav
    Loader->>Sound: open Game Over.wav
    App->>App: add panel, pack, request focus, show
```

## Scenario 2: one frame of play

The game timer fires about every 16 ms.

```mermaid
sequenceDiagram
    participant GameT as Game Timer
    participant Logic as Game Logic
    participant State as Game State
    participant Render as Renderer
    GameT->>Logic: actionPerformed
    Logic->>State: add gravity to vertical speed, move bird
    Logic->>State: clamp bird top at 0
    Logic->>State: move each pipe left by 4 pixels
    Logic->>State: add 0.5 to score for each pipe that has passed the bird
    Logic->>State: check collision with each pipe and with the bottom edge
    Logic->>Render: repaint
    Render->>State: read state and draw background, bird, pipes and score
```

## Scenario 3: game over and restart

```mermaid
sequenceDiagram
    actor Player
    participant Logic as Game Logic
    participant GameT as Game Timer
    participant PipeT as Pipe Timer
    participant Sound as Sound Player
    participant Keys as Key Input
    Logic->>Logic: move sets game over on collision or when the bird falls
    Logic->>PipeT: stop
    Logic->>GameT: stop
    Logic->>Sound: stop background music
    Logic->>Sound: play Game Over sound from the start
    Player->>Keys: presses Space
    Keys->>Keys: set speed to -9, then reset to 0, bird to start height, pipes cleared, score 0
    Keys->>PipeT: start
    Keys->>GameT: start
    Keys->>Sound: restart background music from the start
```

Notes:

- A Space press in the middle of play also runs `keyPressed`, so Space always sets the vertical
  speed to -9 (see [section 5](05-building-block-view.md)).
- If the background music failed to load, the restart in scenario 3 throws a
  `NullPointerException` after the timers have restarted. The game runs without music (see
  [R-04](11-risks-and-technical-debt.md)).

**Evidence:** `Project 1/FlappyBird.java`, `Project 1/App.java`
