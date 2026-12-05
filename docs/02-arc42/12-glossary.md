# 12. Glossary

The terms used in the code and in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture decision record. A short record of one decision, kept in [../04-adr/](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| Bird | The inner class of `FlappyBird` that holds the bird's position, size and image. |
| C4 model | A set of diagrams at several zoom levels (context, container, component, code). See [../03-c4-model/](../03-c4-model/README.md). |
| Clip | `javax.sound.sampled.Clip`. A sound loaded into memory and played. |
| Collision | Overlap of the bird rectangle with a pipe rectangle, or with the bottom edge. |
| Default package | Java classes with no `package` line. Both game classes are in it. |
| Event thread | The Swing thread that runs listeners and painting (standard Swing term). |
| Game over | The state after a collision or a fall. The timers stop and the game over sound plays. |
| Gap | The 160-pixel space between the top pipe and the bottom pipe. |
| Gravity | The amount added to the vertical speed on each tick (1). |
| JDK | Java Development Kit. The README asks for version 8 or later. |
| JFrame | A Swing top-level window. |
| JPanel | A Swing panel that can be drawn on. `FlappyBird` extends it. |
| MADR | Markdown Architectural Decision Records, the format of the ADRs in this repository. |
| Pipe | An obstacle sprite. Pipes come in pairs, top and bottom. |
| Project N | A game folder at the repository root, for example `Project 1/`. |
| RTM | Requirements traceability matrix, in [../05-rtm/README.md](../05-rtm/README.md). |
| Sprite | A bitmap image drawn on the screen. |
| Swing | Java's GUI toolkit (`javax.swing`). |
| Tick | One run of the game timer, about every 16 milliseconds. |
| WAV | The audio file format used for the game sounds. |

**Evidence:** `Project 1/FlappyBird.java`, `Project 1/App.java`, `docs/04-adr/README.md`
