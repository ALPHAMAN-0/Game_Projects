# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels, like
a map service. These pages are the single source of the diagrams. arc42 links here instead of
copying them.

| Level | Diagram | Shows | Page |
|-------|---------|-------|------|
| 1 | System Context | The Flappy Bird system as one box, its users and the external systems | [01-system-context.md](01-system-context.md) |
| 2 | Container | The runnable parts (the game app) and the data folders | [02-container.md](02-container.md) |
| 3 | Component | The parts inside the game app | [03-component.md](03-component.md) |
| 4 | Code | The Bird and Pipe entities and the game panel fields | [04-code.md](04-code.md) |
| + | Deployment | How the game is built and run on a machine | [05-deployment.md](05-deployment.md) |

The legend below shows the notation used in every diagram.

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram has at most about 15 to 20 elements. This repository has few, so each level fits on one
   diagram.
5. The same names are used at every level, in arc42, in the ADRs and in the RTM.
6. Only what the code shows is drawn. The asset folders are data stores. The audio device is an
   external system that the code reaches through the Java Sound API.

The element names used on every page are: Player, Developer, Flappy Bird, Game App, Image Assets,
Sound Assets, Audio Device, and the components App, Asset Loader, Game State, Game Timer, Pipe
Timer, Game Logic, Renderer, Key Input and Sound Player.

**Evidence:** `Project 1/App.java`, `Project 1/FlappyBird.java`, `Project 1/Image`, `Project 1/Song`
