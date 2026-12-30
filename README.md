<h1 align="center">Agent skills</h1>

<p align="center">Reusable skills for coding agents.</p>

<p align="center">
  <a href="#skills">Skills</a> ·
  <a href="#install">Install</a>
</p>

<blockquote align="center">
  Practical guidance for repository setup, maintainable code, frontend development, TouchDesigner, and everyday Git workflows.
</blockquote>

## Install

Install with the [Skills CLI](https://github.com/vercel-labs/skills), choosing the skills and agents during setup:

```sh
npx skills add 0xposed/skills
```

Add `-g` to install across projects. To update installed skills, run `npx skills update`.

For manual installation, copy the desired folders from `skills/` into your agent's supported skills directory, keeping each `SKILL.md` and its references together.

## Skills

- `git-commit-message`: write commit messages in the project's established style.
- `interface-motion`: plan and implement purposeful, performant interface motion.
- `interface-vocabulary`: name UI components, patterns, layout concepts, and motion.
- `nodejs-server-guidelines`: keep lightweight Node.js and Fastify servers clear and proportionate.
- `project-structure-guidelines`: organize repositories and create practical, polished root READMEs.
- `programming-guidelines`: apply simple, maintainable programming principles across languages and frameworks.
- `svelte-guidelines`: apply Svelte and SvelteKit conventions with simple component boundaries.
- `tailwind-guidelines`: use Tailwind first, with responsive utilities and the shared `cn` helper.
- `typescript-guidelines`: keep TypeScript clear, accurately typed, and proportionate to the problem.

### TouchDesigner

- [TouchDesigner Guidelines](skills/touchdesigner-guidelines/SKILL.md) covers naming, layout, Null checkpoints and annotations.
- [TouchDesigner Component Library](skills/touchdesigner-component-library/SKILL.md) covers reusable TOX exports, documentation and versioning.

Install the [official TouchDesigner skills](https://github.com/TouchDesigner/TDMCPSkills) separately for technical guidance. Personal conventions take priority where they differ.

Keep machine-specific agent settings, credentials, caches, plugins, and session data outside this repository.
