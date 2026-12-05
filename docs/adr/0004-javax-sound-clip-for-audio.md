# ADR-0004: Play WAV sound with javax.sound.sampled Clip

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The game plays background music and a game over sound. The sound files are WAV files in
`Project 1/Song/`. `Project 1/FlappyBird.java` loads them with `AudioSystem.getAudioInputStream`
and opens them in a `Clip`. The music starts on construction and again on restart. The game over
sound plays once when the game ends.

## Decision
We use `javax.sound.sampled.Clip`, from the standard library, to play WAV files.

## Alternatives Considered

### Alternative 1: Third-party library for MP3 or OGG
- **Pros**: Smaller files and more formats.
- **Cons**: An extra dependency.
- **Why not**: The repo does not say (inferred). The project has no dependencies.

### Alternative 2: `javax.sound.midi` or no sound
- **Pros**: MIDI is small. No sound is simplest.
- **Cons**: MIDI is not used for the existing WAV assets. No sound removes feedback the game needs.
- **Why not**: The repo does not say (inferred).

## Consequences

### Positive
- No dependency. The standard library plays the sounds.
- A failed load is caught and the game continues.

### Negative
- Only formats that the JDK supports are possible, and the code expects WAV.
- Music plays once. It does not loop (the code calls `start` without a loop setting).

### Risks
- A failed load leaves the clip null, which breaks restart (see [R-04](../architecture/11-risks-and-technical-debt.md)).
