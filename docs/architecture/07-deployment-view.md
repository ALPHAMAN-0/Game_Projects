# 7. Deployment view

The game is not hosted. It is compiled and run on a developer or player machine. No Dockerfile,
hosting configuration, CI workflow or deployment script was found in the repository.

## Build and run

Documented in [README](../../README.md) and `Project 1/README.md`. Run these commands from the
`Project 1/` folder:

1. Install Java JDK 8 or later.
2. Compile: `javac` with the two Java source files, `App.java` and `FlappyBird.java`
3. Run: `java` with the class `App`

The compiled class files are ignored by git (see `.gitignore`).

```mermaid
flowchart LR
    src["Java sources in Project 1"] -->|"javac"| cls["Class files"]
    cls -->|"java App, run from Project 1"| jvm["JVM with Swing window"]
    img["Image folder"] --> jvm
    snd["Song folder"] --> jvm
```

## Environment

- Runtime: Java JDK 8 or later (from the README). The version was not tested.
- Environment variables: none. Neither Java file reads an environment variable.
- Configuration files: none. All settings are constants in the code.
- Working directory: must be `Project 1/`, because sound files are opened with a relative path
  (see [ADR-0005](../adr/0005-relative-asset-paths.md)).
