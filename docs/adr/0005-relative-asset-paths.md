# ADR-0005: Load assets by relative path

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The game needs images and sound files. `Project 1/FlappyBird.java` loads images through the class resource lookup, using a path that
starts with `./Image`, and sound files through a file path that starts with `./Song`. The README
tells the user to run `javac` and `java` from `Project 1/`. So the working directory is the
project folder, and the asset folders sit beside the code.

## Decision
We load assets with paths relative to the `Project 1/` working directory. No asset is packed into a JAR file.

## Alternatives Considered

### Alternative 1: Load every asset from the classpath, packed in a JAR
- **Pros**: Works from any working directory. Assets travel with the JAR.
- **Cons**: Needs a JAR build step, or a classpath setup.
- **Why not**: The repo does not say (inferred). The project has no build step (see [ADR-0006](0006-no-build-tool-default-package.md)).

### Alternative 2: Absolute file paths
- **Pros**: No dependency on the working directory.
- **Cons**: Breaks on any other machine.
- **Why not**: Absolute paths would not work for anyone else (inferred).

## Consequences

### Positive
- Setup is simple. Copy the folder and run the two commands.

### Negative
- The game must start from `Project 1/`. Images and sounds are loaded in two different ways.

### Risks
- Running from another folder fails to find the sound files. The error is printed to standard error and the game runs without sound (see [R-05](../architecture/11-risks-and-technical-debt.md)).
