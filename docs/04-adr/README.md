# Architecture Decision Records

This folder records the significant technical decisions of Game_Projects in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-java-swing-for-ui.md) | Use Java Swing for the user interface | accepted | 2025-05-03 |
| [0003](0003-swing-timer-game-loop.md) | Drive the game loop with a Swing timer | accepted | 2025-05-03 |
| [0004](0004-javax-sound-clip-for-audio.md) | Play WAV sound with javax.sound.sampled Clip | accepted | 2025-05-03 |
| [0005](0005-relative-asset-paths.md) | Load assets by relative path | accepted | 2025-05-03 |
| [0006](0006-no-build-tool-default-package.md) | No build tool, default package | accepted | 2025-05-03 |
| [0007](0007-one-folder-per-game-project.md) | One folder per game project | accepted | 2025-05-03 |

The dates of ADRs 0002 to 0007 are the first git commit that contains the decision (`be9eac8`,
2025-05-03). ADR-0001 is dated by the commit that introduced the ADRs (`2006bf2`). These decisions
were backfilled from the code. Their original reasoning was not recorded.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
