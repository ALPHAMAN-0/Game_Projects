# 4. Solution strategy

The main technology choices and how they meet the quality goals of §1.

The game is one Swing panel that holds the state, runs a timer-driven loop and draws itself. Each
key choice has its own ADR.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language and user interface | Java with Swing. `App` creates a `JFrame`. `FlappyBird` extends `JPanel` and draws in `paintComponent`. | [ADR-0002](../04-adr/0002-use-java-swing-for-ui.md) |
| Game loop and timing | Two `javax.swing.Timer` objects. The game timer ticks every 16 ms and calls `move` and `repaint`. The pipe timer adds pipes every 1500 ms. | [ADR-0003](../04-adr/0003-swing-timer-game-loop.md) |
| Audio | `javax.sound.sampled.Clip` plays WAV files from the standard library. | [ADR-0004](../04-adr/0004-javax-sound-clip-for-audio.md) |
| Assets | Sprites load through the class path. Sounds load by a path relative to the working directory. | [ADR-0005](../04-adr/0005-relative-asset-paths.md) |
| Build and packaging | No build tool. Default package. Compile with `javac`, run with `java`. | [ADR-0006](../04-adr/0006-no-build-tool-default-package.md) |
| Repository layout | One `Project N/` folder for each game. | [ADR-0007](../04-adr/0007-one-folder-per-game-project.md) |
| Structure of game objects | `Bird` and `Pipe` are inner classes of `FlappyBird`. A small layout choice, not recorded as an ADR. | None |
| Responsiveness and fair collisions (§1 goals 1 and 2) | A fixed tick: each tick applies gravity, moves the pipes, checks collisions and repaints. A jump is applied when the key is pressed, and the next tick moves the bird. | [ADR-0003](../04-adr/0003-swing-timer-game-loop.md) |

The fixed-tick loop keeps the jump and collision code simple. Few moving parts keep the code easy
to read. The quality scenarios are in [section 10](10-quality-requirements.md).

**Evidence:** `Project 1/FlappyBird.java`, `Project 1/App.java`, `README.md`
