# 7. Deployment view

How the game is built and run. It is not hosted.

The game is compiled and run on a developer or player machine. The repository has no Dockerfile,
hosting configuration, CI workflow or deployment script. Production hosting is unknown: no
deployment files exist.

## Build and run

Documented in the [repository README](../../README.md#project-1-flappy-bird). Run these steps from
the `Project 1/` folder:

1. Install Java JDK 8 or later.
2. Compile: `javac App.java FlappyBird.java`
3. Run: `java App`

The compiled class files are ignored by git (`*.class` in `.gitignore`). The diagrams are in
[C4 deployment](../03-c4-model/05-deployment.md).

## Environment

- Runtime: Java JDK 8 or later (from the README). Not tested.
- Environment variables: none. Neither Java file reads one.
- Configuration files: none. All settings are constants in the code.
- Working directory: must be `Project 1/`, because sound files open with a relative path
  ([ADR-0005](../04-adr/0005-relative-asset-paths.md)).

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| Not applicable: the game reads no environment variables. | | |

**Evidence:** `README.md`, `Project 1/App.java`, `Project 1/FlappyBird.java`, `.gitignore`
