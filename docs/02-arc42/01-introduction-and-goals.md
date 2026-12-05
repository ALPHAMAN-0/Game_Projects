# 1. Introduction and goals

The purpose of the repository and of its Flappy Bird game, and the goals that shape the design.

## Purpose

Game_Projects is a collection of small game projects written in Java. Each project lives in its
own `Project N/` folder at the repository root ([ADR-0007](../04-adr/0007-one-folder-per-game-project.md)).
The repository holds one project today, Project 1, a clone of the classic Flappy Bird game
([repository README](../../README.md)).

## Requirements overview

Project 1 is a desktop version of Flappy Bird. The player makes the bird fly through the gaps
between pipes. Its key features:

- Space makes the bird jump. Gravity pulls it down between jumps.
- A pair of pipes at a random height appears every 1.5 seconds.
- Touching a pipe or the bottom edge ends the game.
- The score rises by 0.5 for each pipe that passes the bird, so one point for each pair of pipes.
- Background music plays, and a game over sound plays when the game ends.
- Space starts a new game after game over.
- Closing the window exits the program.

The full list of functional and non-functional requirements, with their IDs and status, is in the
[RTM](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Usability | The jump responds on the next game tick, and the controls are one key. NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)). Motivation (inferred from the code). |
| 2 | Functional suitability | Collisions and scoring match what the player sees. FR-04 and FR-05 ([RTM](../05-rtm/README.md#functional-requirements)). Motivation (inferred): the game is a skill game. |
| 3 | Reliability | A missing sound file does not stop play. NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)). Partly met: a restart after a failed music load fails (R-04). Motivation (inferred). |

Simplicity is a design aim that the code shows: one panel class, and comments that name the
object-oriented technique used at each point. No requirement row covers it.

## Stakeholders

| Role | Concern |
|------|---------|
| Maintainer (the repository owner) | Keep the projects compiling, readable and easy to extend. |
| Player | A responsive, fair game with sound. |
| Developer | Read the code, compile it, and add new projects or features. The code comments suggest a learning context (inferred). |

**Evidence:** `README.md`, `Project 1/README.md`, `Project 1/App.java`, `Project 1/FlappyBird.java`
