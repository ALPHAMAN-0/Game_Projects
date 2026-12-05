---
status: accepted
date: 2025-05-03
decision-makers: project maintainers
---

# Play WAV sound with javax.sound.sampled Clip

## Context and Problem Statement

The game plays background music and a game over sound. The sound files are WAV files in
`Project 1/Song/`. Which audio API should play them?

## Considered Options

* `javax.sound.sampled.Clip`, from the standard library
* A third-party library for MP3 or OGG
* `javax.sound.midi`, or no sound at all

## Decision Outcome

Chosen option: "`javax.sound.sampled.Clip`", because it is part of the standard library, so the
project needs no dependency (reason inferred: the repository does not state it).

### Consequences

* Good, because there is no dependency. The standard library plays the sounds.
* Good, because a failed load is caught and the game continues (but see
  [R-04](../02-arc42/11-risks-and-technical-debt.md) for the restart).
* Bad, because only the formats that the JDK supports are possible, and the code expects WAV.
* Bad, because the music plays once and does not loop. The code calls `start` without a loop setting.

### Confirmation

`Project 1/FlappyBird.java` loads the files with `AudioSystem.getAudioInputStream` and plays them with
`AudioSystem.getClip`. The repository has no audio library dependency.

## Pros and Cons of the Options

### A third-party library for MP3 or OGG

* Good, because the files are smaller and more formats are supported.
* Bad, because it is an extra dependency. The project has no dependencies (inferred).

### `javax.sound.midi`, or no sound

* Good, because MIDI files are small, and no sound is the simplest option.
* Bad, because the existing assets are WAV, and no sound removes feedback that the game needs.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Project 1/FlappyBird.java`, `Project 1/Song/Squid Game.wav`, `Project 1/Song/Game Over.wav`. The first
commit with these files is `be9eac8` (2025-05-03). The original reasoning was not recorded; points
marked (inferred) are reconstructed.
