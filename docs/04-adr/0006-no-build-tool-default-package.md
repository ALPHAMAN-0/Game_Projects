---
status: accepted
date: 2025-05-03
decision-makers: project maintainers
---

# No build tool, default package

## Context and Problem Statement

The repository has no Maven, Gradle, npm or other build manifest. Both Java files are in the default
package. How should the project be compiled and run?

## Considered Options

* No build tool: compile with `javac`, run with `java`, keep all classes in the default package
* Maven or Gradle
* Named packages, with a folder for each package

## Decision Outcome

Chosen option: "no build tool, default package", because two commands build and run the game and no
dependencies are needed (reason inferred: the repository does not state it).

### Consequences

* Good, because two commands build and run the game. No tool needs to be installed.
* Bad, because there is no automated build, test or dependency management. Each new project repeats
  the manual steps.
* Bad, because classes in the default package cannot be imported from named packages.

### Confirmation

No build manifest has ever been committed: the git history has no `pom.xml`, `build.gradle`,
`package.json` or similar file. Both Java files have no `package` line. The README gives the two
build commands.

## Pros and Cons of the Options

### Maven or Gradle

* Good, because it gives a standard layout, dependency management and a test runner.
* Bad, because it is more setup for a small project with no dependencies.

### Named packages, with a folder for each package

* Good, because it is the standard Java layout.
* Bad, because it needs package directories and changes to the commands (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Project 1/App.java`, `Project 1/FlappyBird.java`, `.gitignore`, `README.md`. The sources first
appear without a build file in `be9eac8` (2025-05-03). The README build commands first appear in
`aaf9740` (2026-03-25). The `.gitignore` lists `target/` and `.idea/`, which suggests that an IDE or
Maven may have been used at some point (inferred). The original reasoning was not recorded; points
marked (inferred) are reconstructed. See [R-08](../02-arc42/11-risks-and-technical-debt.md).
