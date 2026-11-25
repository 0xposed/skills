<h1 align="center">Agent skills</h1>

<p align="center">Clear code. Deliberate interfaces. Less ceremony.</p>

<p align="center">
  <a href="#skills-in-this-repository">Skills</a> ·
  <a href="#install">Install</a>
</p>

<blockquote align="center">
  Reusable guidance for coding agents on practical architecture, Svelte, TypeScript, Tailwind, and interface motion.
</blockquote>

## Skills in this repository

- `git-commit-message`: write commit messages in the project's established style.
- `interface-motion`: plan and implement purposeful, performant interface motion.
- `interface-vocabulary`: name UI components, patterns, layout concepts, and motion.
- `nodejs-server-guidelines`: keep lightweight Node.js and Fastify servers clear and proportionate.
- `programming-guidelines`: apply simple, maintainable programming principles across languages and frameworks.
- `svelte-guidelines`: apply Svelte and SvelteKit conventions with simple component boundaries.
- `tailwind-guidelines`: use Tailwind first, with responsive utilities and the shared `cn` helper.
- `typescript-guidelines`: keep TypeScript clear, accurately typed, and proportionate to the problem.

## Install

Install with the [Skills CLI](https://github.com/vercel-labs/skills), choosing the skills and agents during setup:

```sh
npx skills add 0xposed/skills
```

Add `-g` to install across projects. To update installed skills, run `npx skills update`.

For manual installation, copy the desired folders from `skills/` into your agent's supported skills directory, keeping each `SKILL.md` and its references together.

Keep machine-specific agent settings, credentials, caches, plugins, and session data outside this repository.
