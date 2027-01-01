# Organization

Start with the existing structure. For a new project, introduce only the parts that help readers answer real questions.

| Location | Purpose |
| --- | --- |
| `docs/INDEX.md` | Short map with one line per entry point |
| `docs/creative/` | Creative direction, brief, visual studies and interaction intent |
| `docs/creative/refs/` | Source images and inspiration when suitable for the repository |
| `docs/technical/` | Architecture, implementation notes, setup and troubleshooting |
| `docs/planning/NOW.md` | Current goal, progress, next step and blockers |
| `docs/planning/ROADMAP.md` | Longer-term priorities and open possibilities |
| `docs/decisions/` | Consequential creative or technical choices and their rationale |
| `docs/experiments/<topic>/` | Findings and comparison screenshots from a trial |
| `docs/research/` | Reusable source notes and unresolved questions |

Use a single canonical page for each fact. Split by reader need when a topic becomes hard to scan. Link the creative objective to the relevant technical explanation. Keep reference material and operating instructions separate when they serve different audiences.

When organizing files, check incoming links and asset consumers first. Preserve original evidence, resolve naming collisions without overwriting and check relative paths, case and anchors after moves. Leave runtime assets in place unless their relocation is part of the task.

When asked to configure agent guidance, use the repository's existing instruction files. Keep the durable knowledge in shared documents. Point readers to the current plan on resume, the relevant topic for a change and the decision record when revisiting a choice. Avoid duplicating project history across agent-specific files.

## Sources

- [AGENTS.md format](https://agents.md/) and [Codex instruction discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [Diátaxis](https://diataxis.fr/) distinguishes tutorials, how-to guides, reference and explanation. The folders above are a suggested adaptation.
