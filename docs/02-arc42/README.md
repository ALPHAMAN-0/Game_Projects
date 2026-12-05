# arc42 architecture documentation

This is the architecture documentation for the Game_Projects repository, written with the arc42
template. The repository is a collection of small Java game projects. It has one project today,
Project 1 (Flappy Bird): a single desktop window built with Java Swing. The game logic, drawing,
keyboard input and sound all live in one panel class. The design has no network, no database,
no build tool and no configuration file.

## Sections

| § | Section | Summary |
|---|---------|---------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the game does, its key features and its quality goals. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Java and Swing, WAV audio, a fixed window, no build tool, default package. |
| 3 | [Context and scope](03-context-and-scope.md) | The player, the asset folders and the audio device. Photo and Presentation are out of scope. |
| 4 | [Solution strategy](04-solution-strategy.md) | One Swing panel with two timers, Clip audio, asset paths, compiled with javac. |
| 5 | [Building block view](05-building-block-view.md) | The App and FlappyBird classes, and the parts inside FlappyBird. |
| 6 | [Runtime view](06-runtime-view.md) | Start-up, one frame of play, and game over with restart. |
| 7 | [Deployment view](07-deployment-view.md) | Not hosted. Compiled and run on a developer or player machine. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Threading, rendering, physics, scoring, error handling and asset paths. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The index of the seven ADRs. |
| 10 | [Quality requirements](10-quality-requirements.md) | The quality tree and the quality scenarios. None is measured. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Gaps between the README and the code, and debt in the code. |
| 12 | [Glossary](12-glossary.md) | Terms used in these docs: Swing, Clip, tick, pipe and others. |

## Quick tour

For a ten-minute overview, read §1 (goals), §3 (context), §4 (strategy) and §5 (building blocks).
The diagrams are in the [C4 model](../03-c4-model/README.md). The requirements are in the
[RTM](../05-rtm/README.md).

**Evidence:** `README.md`, `Project 1/App.java`, `Project 1/FlappyBird.java`
