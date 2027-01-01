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

### Project workflow

- [git-commit-message](skills/git-commit-message/SKILL.md): write commit messages in the project's established style.
- [project-context](skills/project-context/SKILL.md): organize project docs, decisions, references and handoffs across machines and agents.
- [project-structure-guidelines](skills/project-structure-guidelines/SKILL.md): organize repositories and create practical root READMEs.

### Programming

- [programming-guidelines](skills/programming-guidelines/SKILL.md): apply simple, maintainable programming principles across languages and frameworks.
- [typescript-guidelines](skills/typescript-guidelines/SKILL.md): keep TypeScript clear, accurately typed, and proportionate to the problem.
- [nodejs-server-guidelines](skills/nodejs-server-guidelines/SKILL.md): keep lightweight Node.js and Fastify servers clear and proportionate.

### Frontend

- [interface-motion](skills/interface-motion/SKILL.md): plan and implement purposeful, performant interface motion.
- [interface-vocabulary](skills/interface-vocabulary/SKILL.md): name UI components, patterns, layout concepts, and motion.
- [svelte-guidelines](skills/svelte-guidelines/SKILL.md): apply Svelte and SvelteKit conventions with simple component boundaries.
- [tailwind-guidelines](skills/tailwind-guidelines/SKILL.md): use Tailwind first, with responsive utilities and the shared `cn` helper.

### TouchDesigner

- [touchdesigner-component-library](skills/touchdesigner-component-library/SKILL.md): document and version reusable TOX exports.
- [touchdesigner-guidelines](skills/touchdesigner-guidelines/SKILL.md): apply naming, layout, Null checkpoint and annotation conventions.

Install the [official TouchDesigner skills](https://github.com/TouchDesigner/TDMCPSkills) separately for technical guidance. Personal conventions take priority where they differ.

Keep machine-specific agent settings, credentials, caches, plugins, and session data outside this repository.
