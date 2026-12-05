# Game_Projects: documentation

Game_Projects is a collection of small game projects written in Java. It holds one project today,
[Project 1: Flappy Bird](../Project%201/README.md), a desktop clone of the Flappy Bird game built with
Java Swing and played with the keyboard.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files were already in the repository, outside this `docs/` folder. They were left unchanged.

- [Repository README](../README.md): the collection and its Flappy Bird section.
- [Project 1 README](../Project%201/README.md): the Project 1 folder. It holds only a title.
- [ARCHITECTURE.md](../ARCHITECTURE.md): an earlier architecture summary at the repository root.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `2006bf2` | Whole repository. The 2026-12-05 docs were migrated to the five-pillar layout, facts were re-checked against the code, and ADR-0007 was added. |
