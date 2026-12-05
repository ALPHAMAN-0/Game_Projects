# C4 deployment: where the game runs

The repository has no hosting or deployment files, so this diagram shows how the game is built and
run on a developer or player machine. Production hosting is unknown. This diagram is supplementary.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]<br/>Compiles and runs the game"])
    subgraph machine ["Developer or player machine [Deployment node: desktop OS with JDK 8 or later]"]
        src["<b>Java sources</b><br/>[Container: App.java and FlappyBird.java]"]
        cls["<b>Class files</b><br/>[Artifact: produced by javac]"]
        app["<b>Game App</b><br/>[Container: Java, Swing, run by java App]"]
        imgs[("<b>Image Assets</b><br/>[Container: PNG and JPG files]")]
        snds[("<b>Sound Assets</b><br/>[Container: WAV files]")]
    end

    dev -->|"Compiles with<br/>[javac]"| src
    src -->|"Produces"| cls
    dev -->|"Runs with<br/>[java App, from Project 1]"| app
    cls -->|"Is loaded by"| app
    app -->|"Reads sprites from"| imgs
    app -->|"Reads WAV files from"| snds

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class dev c4person
    class src,app c4container
    class imgs,snds c4container
    class cls c4artifact
    style machine fill:none,stroke:#444444
```

Legend: the dashed box is an artifact (the class files that `javac` produces, which git ignores).

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer | Person | Terminal | Compiles and runs the game |
| Developer or player machine | Deployment node | Desktop OS with JDK 8 or later | Where the game is built and run |
| Java sources | Container | `Project 1/App.java`, `Project 1/FlappyBird.java` | The source code |
| Class files | Artifact | Produced by `javac` | The compiled classes, run by `java App` |
| Game App | Container | Java, Swing | The running game |
| Image Assets | Container (data store) | `Project 1/Image` | Sprite files |
| Sound Assets | Container (data store) | `Project 1/Song` | WAV files |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | Java sources | Compiles | javac |
| Java sources | Class files | Produces | javac |
| Developer | Game App | Runs from `Project 1/` | java App |
| Class files | Game App | Loaded by the JVM | Class path |
| Game App | Image Assets | Reads sprites | Class path |
| Game App | Sound Assets | Reads WAV files | Working directory |

**Evidence:** `README.md`, `Project 1/README.md`, `.gitignore`, `Project 1/App.java`
