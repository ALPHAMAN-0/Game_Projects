# 4. Solution strategy

The game is one Swing panel that holds the state, runs a timer-driven loop and draws itself.
Each key choice has its own ADR.

| Area | Choice | Decision record |
|------|--------|-----------------|
| Language and UI toolkit | Java with Swing (`JFrame`, `JPanel`) and custom painting in `paintComponent` | [ADR-0002](../adr/0002-use-java-swing-for-ui.md) |
| Game loop | `javax.swing.Timer` ticks every 16 ms. A second timer places pipes every 1500 ms. | [ADR-0003](../adr/0003-swing-timer-game-loop.md) |
| Audio | `javax.sound.sampled.Clip` plays WAV files | [ADR-0004](../adr/0004-javax-sound-clip-for-audio.md) |
| Assets | Loaded by relative path from the working directory | [ADR-0005](../adr/0005-relative-asset-paths.md) |
| Build and packaging | No build tool. Default package. Compile with `javac`. | [ADR-0006](../adr/0006-no-build-tool-default-package.md) |
| Structure of game objects | `Bird` and `Pipe` are inner classes of `FlappyBird`. Not separately recorded: a small layout choice, described in [section 5](05-building-block-view.md). | None |

Quality goals are met in this way. A fixed-tick loop keeps the jump and collision code simple. Few
moving parts keep the code easy to read (see [section 10](10-quality-requirements.md)).
