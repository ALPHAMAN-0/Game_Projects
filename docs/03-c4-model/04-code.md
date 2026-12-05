# C4 Level 4: Code, game entities

This diagram shows the fields and the inner classes of the game panel. It covers only the core
entities, because the game has no database or domain model. It is for developers.

```mermaid
classDiagram
    class FlappyBird {
        +Bird bird
        +ArrayList pipes
        +int velocityY
        +int gravity
        +double score
        +boolean gameover
        +boolean isPaused
        +move()
        +placePipes()
        +isCollision(Bird, Pipe) boolean
    }
    class Bird {
        +int x
        +int y
        +int widht
        +int hight
    }
    class Pipe {
        +int x
        +int y
        +int widht
        +int hight
        +boolean passed
    }
    FlappyBird "1" *-- "1" Bird : has
    FlappyBird "1" *-- "0..*" Pipe : has
```

## Elements

| Element | Type | Responsibility |
|---------|------|----------------|
| FlappyBird | Class (extends `JPanel`) | Game state, loop logic, drawing and input |
| Bird | Inner class of FlappyBird | The bird's position, size and image |
| Pipe | Inner class of FlappyBird | A pipe's position, size, image and passed flag |

`widht` and `hight` are the field names in the code, misspelt on purpose here so the diagram matches
it (see [R-09](../02-arc42/11-risks-and-technical-debt.md)). `isPaused` is declared but never read.

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| FlappyBird | Bird | Has one bird | Composition (inner class) |
| FlappyBird | Pipe | Has zero or more pipes | Composition (inner class) |

**Evidence:** `Project 1/FlappyBird.java`
