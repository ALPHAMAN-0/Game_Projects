# C4 Level 2: Container, Flappy Bird

This diagram zooms into the Flappy Bird system. It shows the runnable game app and the two asset
folders it reads, with the people and the external system around them. It is for technical people.

```mermaid
flowchart TB
    player(["<b>Player</b><br/>[Person]"])
    dev(["<b>Developer</b><br/>[Person]"])
    subgraph boundary ["Flappy Bird [Software System]"]
        app["<b>Game App</b><br/>[Container: Java 8 or later, Swing]<br/>Shows the window, runs the game loop, draws and plays sound"]
        imgs[("<b>Image Assets</b><br/>[Container: PNG and JPG files]<br/>Sprites for the background, bird and pipes")]
        snds[("<b>Sound Assets</b><br/>[Container: WAV files]<br/>Background music and game over sound")]
    end
    audio["<b>Audio Device</b><br/>[External System]"]

    player -->|"Plays using<br/>[keyboard events]"| app
    dev -->|"Compiles and runs using<br/>[javac and java]"| app
    app -->|"Reads sprites at start-up using<br/>[class path lookup]"| imgs
    app -->|"Reads WAV files at start-up using<br/>[relative file path]"| snds
    app -->|"Plays audio using<br/>[javax.sound.sampled]"| audio

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class player,dev c4person
    class app,imgs,snds c4container
    class audio c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Player | Person | Keyboard and window | Plays the game |
| Developer | Person | javac and java | Compiles and runs the game |
| Game App | Container | Java 8 or later, Swing (`JFrame`, `JPanel`) | The window, the game loop, drawing, keyboard input and sound |
| Image Assets | Container (data store) | PNG and JPG files in `Project 1/Image` | The sprites read at start-up |
| Sound Assets | Container (data store) | WAV files in `Project 1/Song` | The music and game over sound read at start-up |
| Audio Device | External system | Operating system audio, reached through Java Sound | Plays the clips |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Player | Game App | Plays the game | Keyboard events |
| Developer | Game App | Compiles and runs the game | javac and java |
| Game App | Image Assets | Reads sprites at start-up | Class path resource lookup |
| Game App | Sound Assets | Reads WAV files at start-up | File path relative to the working directory |
| Game App | Audio Device | Plays music and the game over sound | javax.sound.sampled Clip |

**Evidence:** `Project 1/App.java`, `Project 1/FlappyBird.java`, `Project 1/Image`, `Project 1/Song`
