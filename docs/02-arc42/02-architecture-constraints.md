# 2. Architecture constraints

The limits the team works within: the language and platform, the organisation and the coding
conventions.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The language is Java. The README asks for Java JDK 8 or later. No version is pinned in the code. | `README.md`, `Project 1/App.java` |
| Only standard library packages are used: `java.awt`, `javax.swing`, `javax.sound.sampled` and `java.util`. No third-party library and no network access. | `Project 1/FlappyBird.java` |
| The user interface is a desktop Swing window. It is 360 by 640 pixels and cannot be resized. | `Project 1/App.java`, [ADR-0002](../04-adr/0002-use-java-swing-for-ui.md) |
| Sound is WAV, opened with `AudioSystem` and played with a `Clip`. | `Project 1/FlappyBird.java`, [ADR-0004](../04-adr/0004-javax-sound-clip-for-audio.md) |
| Sound files load from a path relative to the working directory, so the game must start from `Project 1/`. Sprites load through the class path, so they also need the class files on the class path. | `Project 1/FlappyBird.java`, [ADR-0005](../04-adr/0005-relative-asset-paths.md) |
| No build tool or dependency manager is used. The code is compiled with `javac`. | `Project 1/App.java`, `Project 1/FlappyBird.java`, [ADR-0006](../04-adr/0006-no-build-tool-default-package.md) |

## Organisational constraints

- No CI workflow, test suite or licence file was found in the repository.
- `.gitignore` ignores compiled class files (`*.class`), JAR files (`*.jar`), `target/`, `.idea/`,
  `.DS_Store` and `node_modules`.

## Conventions

- All classes are in the default package. No file has a `package` line.
- The game entities `Bird` and `Pipe` are inner classes of `FlappyBird`, not separate files.
- Each object-oriented technique is named in a comment where it is used, for example
  `//abstraction`, `//polymorphism` and `//encapsulate`.
- The window size constants `borderWidth` (360) and `borderHeight` (640) are written in both
  `Project 1/App.java` and `Project 1/FlappyBird.java`.
- A new game is a sibling `Project N/` folder at the repository root, laid out like `Project 1/`
  ([ADR-0007](../04-adr/0007-one-folder-per-game-project.md)).

**Evidence:** `README.md`, `.gitignore`, `Project 1/App.java`, `Project 1/FlappyBird.java`
