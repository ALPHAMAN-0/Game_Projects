# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is when this record was written.

## Context
The repository holds several small game projects. Their design choices, such as the UI toolkit,
the game loop and the asset paths, are visible only in the code. Future changes can break
those choices without anyone noticing. A short written record of each decision helps reviewers
and contributors.

## Decision
We record architecture decisions as ADRs in `docs/adr/`, in the Nygard format, one file per decision.

## Alternatives Considered

### Alternative 1: Keep decisions only in the README and code comments
- **Pros**: No extra files. Nothing to keep up to date.
- **Cons**: Decisions and their reasons are hard to find. The README already contradicts the code in places (see [section 11](../architecture/11-risks-and-technical-debt.md)).
- **Why not**: The repository is growing into several projects, and decisions need a stable place (inferred).

### Alternative 2: Use a wiki or an external tool
- **Pros**: Rich editing and search.
- **Cons**: Separate from the code. Changes do not travel with a pull request.
- **Why not**: The docs-as-code rule keeps docs next to the code (inferred).

## Consequences

### Positive
- Each decision has a number, a date and a status.
- Reviewers can see when a decision changes.

### Negative
- Each new decision needs a new file.

### Risks
- Records go stale if they are not updated with the code.
