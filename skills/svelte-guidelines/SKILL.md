---
name: svelte-guidelines
description: Apply Svelte and SvelteKit conventions for component logic, server-safe state, component boundaries, and lightweight file organization.
---

# Svelte and SvelteKit guidelines

Use these conventions when writing or reviewing Svelte and SvelteKit code. First check the project's Svelte and SvelteKit versions, dependencies, scripts, and nearby patterns. Preserve the project's established syntax and tooling; avoid adding dependencies without a clear need.

- Follow the active repository's established structure. If the user provides a separate project as an organizational reference, inspect it only when available and in scope; adapt useful structural patterns without importing its project-specific conventions as universal rules.

Use `programming-guidelines` for shared principles on scope, dependencies, and file boundaries.

- For Svelte 5 component logic, props, events, data loading, and SSR-safe state, read [core-practices.md](references/core-practices.md).
- For file organization, component boundaries, and APIs for variants and composition, read [component-structure.md](references/component-structure.md).
- For graphics organization, runtime ownership, and GSAP targeting, read [rendering-and-motion.md](references/rendering-and-motion.md) when working on rendering or animation.
- Use Tailwind utilities by default for component styling. A Svelte `<style>` block is an escape hatch for specific effects, not the default home for ordinary styles. For exceptions and class reuse, use the `tailwind-guidelines` skill. Preserve established non-Tailwind projects unless a styling migration is requested.
- Prefer current Svelte syntax for new code, but do not convert existing components just to modernize them.

Keep changes localized and preserve existing behavior. Run project checks when the user requests verification.
