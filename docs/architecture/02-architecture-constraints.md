# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Language is Java. The README asks for Java JDK 8 or later. No version is pinned in the code. | `README.md`, `Project 1/App.java` |
| Only standard library packages are used: `java.awt`, `javax.swing`, `javax.sound.sampled` and `java.util`. | `Project 1/FlappyBird.java` |
| The user interface is a desktop Swing window. The window is fixed at 360 by 640 pixels and cannot be resized. | `Project 1/App.java` |
| Audio files must be WAV files. They are opened with `AudioSystem` from `javax.sound.sampled`. | `Project 1/FlappyBird.java` |
| Sound files are read with a path relative to the working directory, so the game must start from `Project 1/`. | `Project 1/FlappyBird.java`, see [ADR-0005](../adr/0005-relative-asset-paths.md) |
| No build tool or dependency manager is used. The code is compiled with `javac`. | `Project 1/App.java` and `Project 1/FlappyBird.java`, see [ADR-0006](../adr/0006-no-build-tool-default-package.md) |

## Organisational constraints

- No CI workflow, test suite or contribution guide was found in the repository.
- The repository is public on GitHub. The `.gitignore` file ignores compiled class files, JAR files,
  the usual build output folder, IDE settings folder, macOS metadata files and Node modules.

## Conventions

- All classes are in the default package. No file has a `package` line.
- Game entities (`Bird`, `Pipe`) are inner classes of `FlappyBird`, not separate files.
- Each object-oriented technique is named in a comment at the place where it is used,
  for example `//abstraction`, `//polymorphism` and `//encapsulate`.
- Window size constants (`borderWidth` 360, `borderHeight` 640) are written in both
  `Project 1/App.java` and `Project 1/FlappyBird.java`.
- Each new project is a sibling folder `Project N/` at the repository root, following the layout of
  `Project 1/` (see [README](../../README.md)).
