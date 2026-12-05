# 1. Introduction and goals

## Purpose

Game_Projects is a collection of small game projects written in Java. Each project lives in its
own `Project N/` folder at the repository root. The repository holds one project today, Project 1,
a clone of the Flappy Bird game ([README](../../README.md)).

## Key features of Project 1

- The bird jumps when the Space key is pressed and falls with gravity (`Project 1/FlappyBird.java`).
- Pipes are generated at random heights every 1.5 seconds.
- Touching a pipe or the bottom edge ends the game.
- The score rises by 0.5 for each pipe that passes the bird, so one point for each pair of pipes.
- Background music plays, and a game over sound plays when the game ends.
- Space restarts the game after a game over.

## Quality goals

1. **Playability**: the jump responds on the next game tick, and collisions match what the player sees.
2. **Simplicity**: the code stays small and easy to read. The code comments name the object-oriented
   technique used at each point, which suggests a teaching context (inferred).
3. **Portability**: the game runs on any desktop with a Java Development Kit and Swing (inferred from the code and the README).

## Stakeholders

| Role | Concern |
|------|---------|
| Repository maintainers | Keep the projects compiling, readable and easy to extend |
| Players | A responsive, fair game with sound |
| Students or other developers (inferred) | Read the code, compile it and add new projects or features |
