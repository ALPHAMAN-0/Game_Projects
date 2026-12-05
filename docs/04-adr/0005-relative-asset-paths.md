---
status: accepted
date: 2025-05-03
decision-makers: project maintainers
---

# Load assets by relative path

## Context and Problem Statement

The game needs image and sound files. How should the code find them? The README tells the user to
run `javac` and `java` from `Project 1/`, and the asset folders sit beside the code.

## Considered Options

* Relative paths: sprites through the class path, sounds through the working directory
* Load every asset from the class path, packed in a JAR file
* Absolute file paths

## Decision Outcome

Chosen option: "relative paths", because setup is simple: copy the folder and run the two commands.
No JAR is built, because the project has no build step (reason inferred: the repository does not
state it).

### Consequences

* Good, because setup is simple. The user copies the folder and runs two commands.
* Bad, because the game must start from `Project 1/`. The images and the sounds are loaded in two
  different ways.

### Confirmation

`Project 1/FlappyBird.java` loads sprites with `getClass().getResource("./Image/...")` and sounds with
`new File("./Song/...")`. No JAR or packaging step exists in the repository.

## Pros and Cons of the Options

### Load every asset from the class path, packed in a JAR

* Good, because it works from any working directory, and the assets travel with the JAR.
* Bad, because it needs a JAR build step or a class path setup (inferred).

### Absolute file paths

* Good, because it does not depend on the working directory.
* Bad, because it breaks on any other machine.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Project 1/FlappyBird.java`, `Project 1/App.java`, `README.md`. The first commit with these files is
`be9eac8` (2025-05-03). The original reasoning was not recorded; points marked (inferred) are
reconstructed.

Correction on conversion: the 2026-12-05 text said that all assets are relative to the working
directory. Sprites are resolved on the class path, which is the folder that holds the class files.
Only the sounds depend on the working directory. The risk is in [R-05](../02-arc42/11-risks-and-technical-debt.md).
