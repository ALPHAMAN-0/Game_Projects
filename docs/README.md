# Game_Projects documentation

This folder holds the documentation for the Game_Projects repository. The repository is a
collection of small game projects written in Java. It holds one project today:
[Project 1: Flappy Bird](../Project%201/README.md).

Docs were reconstructed from the code on 2026-12-05. Anything marked `(inferred)` is a reading of
the code, not a statement from the authors.

## What each folder holds

| Folder or file | Content |
|----------------|---------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/](adr/README.md) | Architecture decision records (ADRs), with an index and a template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) |

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change that changes the design described here updates these docs in the same pull request.
- A new architectural decision gets a new ADR.
- An accepted ADR is never rewritten. A decision that changes is superseded by a new ADR.
- Every new requirement gets a row in the traceability matrix.
