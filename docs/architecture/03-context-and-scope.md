# 3. Context and scope

## Business context

The game is a single-player game. A player sits at a desktop, controls the bird with the Space key
and hears the game sound. The game has no accounts, no network features, no high score storage
and no multiplayer mode.

| Partner | Input or output |
|---------|-----------------|
| Player | Presses Space to jump and Space to restart. Closes the window to exit. |
| Image files | Sprites for the background, bird and pipes, read from `Project 1/Image` |
| Sound files | Background music and game over sound, read from `Project 1/Song` |
| Java Sound and the operating system | Plays the sound clips |
| Display | Shows the Swing window |

## Technical context

```mermaid
flowchart LR
    player["Player"] -->|"Space key and window close"| game["Flappy Bird app on the JVM"]
    game -->|"reads sprites"| images["Project 1/Image"]
    game -->|"reads WAV files"| songs["Project 1/Song"]
    game -->|"plays sound through javax.sound.sampled"| audio["Audio device"]
    game -->|"draws with Swing"| screen["Display window"]
```

## Scope

- In scope: the Flappy Bird game in `Project 1/`.
- Out of scope: `Project 1/Photo/` (development diagrams and screenshots) and
  `Project 1/Presentation/` (a PowerPoint file). Neither is used at run time.
