# ADR-0006: No build tool, default package

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository has no Maven, Gradle, npm or other build manifest. Both Java files are in the
default package, with no `package` line. The README gives the build as two commands: `javac` on the
two source files, then `java` with the class `App`. The `.gitignore` file mentions an IDE folder
and a Maven-style output folder, which suggests that an IDE or Maven may have been used at some point (inferred).

## Decision
We compile with `javac` and run with `java`, with no build tool, and we keep all classes in the default package.

## Alternatives Considered

### Alternative 1: Maven or Gradle
- **Pros**: Standard layout, dependency management and a test runner.
- **Cons**: More setup for a small project.
- **Why not**: The repo does not say (inferred). No dependencies are needed.

### Alternative 2: Named packages with a folder per package
- **Pros**: Standard Java layout.
- **Cons**: Needs package directories and changes to the commands.
- **Why not**: The repo does not say (inferred).

## Consequences

### Positive
- Two commands build and run the game. No tool to install.

### Negative
- No automated build, test or dependency management. Each new project repeats the manual steps.
- Classes in the default package cannot be imported from named packages.

### Risks
- The build steps are not tested by any automated check (see [R-08](../architecture/11-risks-and-technical-debt.md)).
