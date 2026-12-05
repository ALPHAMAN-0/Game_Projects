# 11. Risks and technical debt

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | Pipes are added every 1.5 seconds but never removed from the list. The list, and the work done on each tick, grows during a long session. | `placePipes` adds to `pipes`. Only `keyPressed` clears it, on restart. (`Project 1/FlappyBird.java`) | Remove pipes that have left the left edge of the window. |
| R-02 | Physics runs once per timer tick, not per unit of time. Game speed depends on how accurately the system fires the timer. | `move` changes speed and position by fixed amounts. (`Project 1/FlappyBird.java`) | Scale movement by the time since the last tick. |
| R-03 | The README describes features the code does not have: mouse click jump, pause and resume, and a win state. The README state diagram shows them. | No mouse listener. `isPaused` is declared but never read. No win check. (`Project 1/FlappyBird.java`, `README.md`) | Implement the features, or remove them from the README. |
| R-04 | If the background music fails to load, pressing Space after game over throws a `NullPointerException`. The music does not restart. | `StartingSongClip` stays null after a failed load, and `keyPressed` calls it. (`Project 1/FlappyBird.java`) | Check for null before using the clip. |
| R-05 | Sound files load from a path relative to the working directory. The game fails to find them when started from any other folder. | The sound path is a file path that starts with the folder name `Song`. (`Project 1/FlappyBird.java`) | Load all assets from the classpath, or resolve paths from the class location. |
| R-06 | The bird can leave the top of the window with no game over. The README says the game detects collision with screen boundaries. | `bird.y = Math.max(bird.y, 0)` and only the bottom edge sets game over. (`Project 1/FlappyBird.java`) | Decide the intended rule, then document or change it. |
| R-07 | Window size constants are repeated in two files. | `borderWidth` and `borderHeight` in `Project 1/App.java` and `Project 1/FlappyBird.java` | Put the constants in one place and use them in both. |
| R-08 | No automated tests and no build file. Compile and run steps are typed by hand. | No test files and no manifest in the repository. | Add a build file and a small test suite. |
| R-09 | Misspelt field names (`widht`, `hight`) and an unused field (`isPaused`). | `Project 1/FlappyBird.java` | Rename the fields and remove or use `isPaused`. |
| R-10 | Errors are printed with `printStackTrace` and not logged. | Constructor of `FlappyBird` (`Project 1/FlappyBird.java`) | Use a logger, or show a message to the player. |
