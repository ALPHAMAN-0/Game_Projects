# 10. Quality requirements

The quality goals of §1, broken down into quality scenarios. The scenarios are read from the code.
None of them has been measured.

## Quality tree

```mermaid
flowchart LR
    q["Quality"] --> us["Usability"]
    q --> fs["Functional suitability"]
    q --> rel["Reliability"]
    q --> port["Portability"]
    q --> maint["Maintainability"]
    us --> qs1["QS-01 Responsive jump"]
    fs --> qs2["QS-02 Fair collision"]
    rel --> qs3["QS-03 Missing sound"]
    port --> qs4["QS-04 Build with JDK 8"]
    maint --> qs5["QS-05 Long session"]
```

The maintainability branch is inferred from the small code base and its comments. It has no
requirement row.

## Quality scenarios

| ID | Quality | Scenario (source, stimulus, response) | Measure | Related requirement | Current state |
|----|---------|----------------------------------------|---------|---------------------|---------------|
| QS-01 | Usability | The player presses Space during play. The vertical speed is set to -9 at once. The bird moves on the next game tick, at most about 16 ms later. | The game timer delay of 16 ms is a code constant, not measured. | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Met by design (inferred from the code) |
| QS-02 | Functional suitability | The bird rectangle overlaps a pipe rectangle while the game runs. | Target not defined | FR-04 ([RTM](../05-rtm/README.md#functional-requirements)) | Met by design (inferred from the code) |
| QS-03 | Reliability | A sound file is missing or fails to load. The game keeps running. | Target not defined | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Partial: a restart after a failed music load throws (R-04) |
| QS-04 | Portability | A developer with JDK 8 or later compiles and runs the game from `Project 1/` with `javac` and `java`. | Target not defined | NFR-02, NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Not verified: no build was run for these docs |
| QS-05 | Stability over time | A long play session. Pipes are added every 1.5 seconds. | Target not defined | FR-03 ([RTM](../05-rtm/README.md#functional-requirements)) | Not met by design: pipes are never removed from the list (R-01) |

**Evidence:** `Project 1/FlappyBird.java`, `Project 1/App.java`, `README.md`
