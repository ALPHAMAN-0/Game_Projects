# 12. Glossary

| Term | Meaning in these docs |
|------|-----------------------|
| ADR | Architecture decision record. A short record of one decision, kept in [../adr/](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| Clip | `javax.sound.sampled.Clip`. A sound loaded into memory and played. |
| Collision | Overlap of the bird rectangle with a pipe rectangle, or with the bottom edge. |
| Default package | Java classes with no `package` line. Both game classes are in it. |
| Event thread | The Swing thread that runs listeners and painting (standard Swing term). |
| Game over | The state after a collision or fall. The timers stop and the game over sound plays. |
| Gap | The 160 pixel space between the top pipe and the bottom pipe. |
| Gravity | The amount added to the vertical speed on each tick (1). |
| JDK | Java Development Kit. The README asks for version 8 or later. |
| JFrame | A Swing top-level window. |
| JPanel | A Swing panel that can be drawn on. `FlappyBird` extends it. |
| Pipe | An obstacle sprite. Pipes come in pairs, top and bottom. |
| RTM | Requirements traceability matrix, in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md). |
| Sprite | A bitmap image drawn on the screen. |
| Swing | Java's GUI toolkit (`javax.swing`). |
| Tick | One run of the game timer, about every 16 milliseconds. |
| WAV | The audio file format used for the game sounds. |
