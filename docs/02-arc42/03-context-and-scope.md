# 3. Context and scope

The game's place among its users and the systems it touches, and what is inside and outside the
project.

## Business context

The game is a single-player game. A player sits at a desktop, controls the bird with the Space
key and hears the game sound. The game has no accounts, no network features, no high score
storage and no multiplayer mode.

| Partner | What it sends to the game | What it gets back |
|---------|---------------------------|-------------------|
| Player | Presses Space to jump and to restart. Closes the window to exit. | Sees the bird, pipes, score and game over screen. Hears the music and the game over sound. |
| Image Assets (`Project 1/Image`) | Sprites for the background, bird and pipes, read at start-up. | Nothing. The folder is read-only at run time. |
| Sound Assets (`Project 1/Song`) | Background music and the game over sound, read at start-up. | Nothing. The folder is read-only at run time. |
| Audio Device | Receives the clips that Java Sound plays. | Nothing. |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Space key | Swing `KeyListener` key events | The game panel, which has focus |
| Window close | Swing `JFrame` with `EXIT_ON_CLOSE` | The window manager |
| Sprite files | PNG and JPG, loaded with `getClass().getResource` | The class path |
| Sound files | WAV, opened with `AudioSystem.getAudioInputStream` from a `File` | The working directory (`./Song/`) |
| Audio output | `javax.sound.sampled.Clip` | Java Sound to the operating system audio device |
| Drawing | AWT `Graphics` calls in `paintComponent` | Swing painting to the display |

The diagrams are in [C4 Level 1: System Context](../03-c4-model/01-system-context.md) and
[C4 Level 2: Container](../03-c4-model/02-container.md).

## Scope

- In scope: the Flappy Bird game in `Project 1/`: `App.java`, `FlappyBird.java`, and the `Image` and
  `Song` folders.
- Out of scope: `Project 1/Photo/` (development diagrams and screenshots) and
  `Project 1/Presentation/` (a PowerPoint file). Neither is used at run time.
- No other project exists in the repository today.

**Evidence:** `Project 1/App.java`, `Project 1/FlappyBird.java`, `Project 1/Image`, `Project 1/Song`,
`Project 1/Photo`, `Project 1/Presentation`
