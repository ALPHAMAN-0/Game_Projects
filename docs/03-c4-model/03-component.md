# C4 Level 3: Component, Game App

## Game App

This diagram zooms into the Game App container. Its components are parts of the two Java classes,
`App` and `FlappyBird`. It is for developers.

```mermaid
flowchart TB
    player(["<b>Player</b><br/>[Person]"])
    imgs[("<b>Image Assets</b><br/>[Container: PNG and JPG files]")]
    snds[("<b>Sound Assets</b><br/>[Container: WAV files]")]
    audio["<b>Audio Device</b><br/>[External System]"]
    subgraph appBoundary ["Game App [Container: Java, Swing]"]
        app["<b>App</b><br/>[Component: Java class]<br/>Creates and shows the window"]
        loader["<b>Asset Loader</b><br/>[Component: FlappyBird constructor]<br/>Loads sprites and the sound clips"]
        state["<b>Game State</b><br/>[Component: fields and inner classes Bird and Pipe]<br/>Position, speed, pipes, score, game over flag"]
        gtimer["<b>Game Timer</b><br/>[Component: javax.swing.Timer]<br/>Fires every 16 ms"]
        ptimer["<b>Pipe Timer</b><br/>[Component: javax.swing.Timer]<br/>Fires every 1500 ms"]
        logic["<b>Game Logic</b><br/>[Component: Java methods]<br/>Gravity, pipe motion, scoring, collisions, pipe placement"]
        render["<b>Renderer</b><br/>[Component: paintComponent and draw]<br/>Draws the background, bird, pipes and score"]
        keys["<b>Key Input</b><br/>[Component: KeyListener]<br/>Space makes the bird jump, or restarts the game"]
        sound["<b>Sound Player</b><br/>[Component: javax.sound.sampled Clip]<br/>Plays and stops the music and the game over sound"]
    end

    app -->|"Creates the game panel that holds<br/>the state and the components"| loader
    loader -->|"Reads sprites using<br/>[class path lookup]"| imgs
    loader -->|"Reads WAV files using<br/>[relative file path]"| snds
    loader -->|"Opens the music clips for"| sound
    gtimer -->|"Calls every 16 ms"| logic
    ptimer -->|"Calls every 1500 ms, adds pipes via"| logic
    logic -->|"Reads and writes"| state
    logic -->|"Requests a repaint from"| render
    logic -->|"Stops the music and plays the game over sound with"| sound
    render -->|"Reads the state to draw"| state
    player -->|"Presses Space using<br/>[keyboard events]"| keys
    keys -->|"Sets the speed or resets the state in"| state
    keys -->|"Restarts the music with"| sound
    sound -->|"Plays clips using<br/>[javax.sound.sampled]"| audio

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class player c4person
    class imgs,snds c4container
    class audio c4external
    class app,loader,state,gtimer,ptimer,logic,render,keys,sound c4component
    style appBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| App | Component | Java class (`Project 1/App.java`) | Creates the 360 by 640 window, adds the game panel, shows the window |
| Asset Loader | Component | `FlappyBird` constructor | Loads the four sprites and the two sound clips |
| Game State | Component | Fields and inner classes `Bird` and `Pipe` | Holds the bird, pipes, speed, gravity, score and game over flag |
| Game Timer | Component | `javax.swing.Timer` | Fires every 16 ms and calls the game logic |
| Pipe Timer | Component | `javax.swing.Timer` | Fires every 1500 ms and adds a pair of pipes |
| Game Logic | Component | `actionPerformed`, `move`, `isCollision`, `placePipes` | Applies gravity, moves pipes, scores, detects collisions, places pipes |
| Renderer | Component | `paintComponent`, `draw`, `drawCryingCharacter` | Draws the background, bird, pipes, score and game over screen |
| Key Input | Component | `keyPressed` | Space sets the vertical speed to -9, and resets the game after game over |
| Sound Player | Component | `Clip` objects | Plays the background music, stops it, and plays the game over sound |
| Image Assets | Container (data store) | `Project 1/Image` | Sprite files |
| Sound Assets | Container (data store) | `Project 1/Song` | WAV files |
| Audio Device | External system | Java Sound | Plays the clips |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| App | Asset Loader | Creates the game panel, which loads its assets | Java constructor call |
| Asset Loader | Image Assets | Reads sprites | Class path resource lookup |
| Asset Loader | Sound Assets | Reads WAV files | File path relative to the working directory |
| Asset Loader | Sound Player | Opens the music clips | Java Sound |
| Game Timer | Game Logic | Calls every 16 ms | `javax.swing.Timer` |
| Pipe Timer | Game Logic | Adds a pair of pipes every 1500 ms | `javax.swing.Timer` |
| Game Logic | Game State | Reads and writes the game state | Field access |
| Game Logic | Renderer | Requests a repaint | Swing repaint |
| Game Logic | Sound Player | Stops the music and plays the game over sound | Java Sound |
| Renderer | Game State | Reads the state to draw | Field access |
| Player | Key Input | Presses Space | Keyboard events |
| Key Input | Game State | Sets the speed, or resets the game after game over | Field access |
| Key Input | Sound Player | Restarts the background music | Java Sound |
| Sound Player | Audio Device | Plays the clips | `javax.sound.sampled` |

**Evidence:** `Project 1/App.java`, `Project 1/FlappyBird.java`

## Asset folders

No component diagram for Image Assets and Sound Assets: they are plain folders of sprite and WAV
files, with no internal structure.
