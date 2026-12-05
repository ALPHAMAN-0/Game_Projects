# 6. Runtime view

## Scenario 1: start-up

The player runs `java App` from `Project 1/`.

```mermaid
sequenceDiagram
    participant Main as App main
    participant Frame as JFrame
    participant Game as FlappyBird
    participant Audio as Java Sound
    Main->>Frame: create window 360 by 640, not resizable, exit on close
    Main->>Game: new FlappyBird
    Game->>Game: load background, bird and two pipe images
    Game->>Game: start pipe timer 1500 ms and game timer 16 ms
    Game->>Audio: open and start Squid Game.wav
    Game->>Audio: open Game Over.wav
    Main->>Frame: add panel, pack, request focus, show
```

## Scenario 2: one frame of play

The game timer fires about every 16 ms.

```mermaid
sequenceDiagram
    participant Timer as Game timer
    participant Game as FlappyBird
    participant Swing as Swing paint
    Timer->>Game: actionPerformed
    Game->>Game: move: add gravity to speed, move bird, move pipes by -4
    Game->>Game: add 0.5 to score for each pipe that has passed the bird
    Game->>Game: check collision with each pipe and the bottom edge
    Game->>Swing: repaint
    Swing->>Game: paintComponent, then draw
```

## Scenario 3: game over and restart

```mermaid
sequenceDiagram
    actor Player
    participant Game as FlappyBird
    participant Timers as Timers
    participant Audio as Java Sound
    Game->>Game: move sets gameover on collision or fall
    Game->>Timers: stop pipe timer and game timer
    Game->>Audio: stop background music
    Game->>Audio: play Game Over.wav
    Player->>Game: presses Space
    Game->>Game: bird back to start height, pipes cleared, score 0
    Game->>Timers: start pipe timer and game timer
    Game->>Audio: restart background music
```

Note: a jump key press in the middle of play also runs `keyPressed`, so Space always sets the
vertical speed to -9 (see [section 5](05-building-block-view.md)).
