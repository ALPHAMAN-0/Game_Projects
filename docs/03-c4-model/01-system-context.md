# C4 Level 1: System Context, Flappy Bird

This diagram shows the Flappy Bird system as one box, the people who use it and the external system
it talks to. It is for everyone.

```mermaid
flowchart TB
    player(["<b>Player</b><br/>[Person]<br/>Flies the bird with the Space key"])
    dev(["<b>Developer</b><br/>[Person]<br/>Compiles and runs the game"])
    game["<b>Flappy Bird</b><br/>[Software System]<br/>Desktop game: the bird flies between pipes"]
    audio["<b>Audio Device</b><br/>[External System]<br/>Plays the music and sound effects"]

    player -->|"Plays the game using<br/>[keyboard and window]"| game
    dev -->|"Compiles and runs using<br/>[javac and java]"| game
    game -->|"Plays audio using<br/>[javax.sound.sampled]"| audio

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class player,dev c4person
    class game c4system
    class audio c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Player | Person | Keyboard and window | Plays the game: presses Space to jump and restart, and closes the window to exit |
| Developer | Person | javac and java | Compiles the sources and runs the game from `Project 1/` |
| Flappy Bird | Software system | Java, Swing | The desktop game |
| Audio Device | External system | Operating system audio, reached through Java Sound | Plays the background music and the game over sound |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Player | Flappy Bird | Plays the game | Keyboard events and the window |
| Developer | Flappy Bird | Compiles and runs the game | javac and java |
| Flappy Bird | Audio Device | Plays the music and sound effects | javax.sound.sampled Clip |

**Evidence:** `README.md`, `Project 1/App.java`, `Project 1/FlappyBird.java`
