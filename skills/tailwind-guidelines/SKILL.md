---
name: tailwind-guidelines
description: Apply Tailwind-first styling across frameworks, including responsive utilities, CSS escape hatches, and cn class composition.
---
# Tailwind-first styling

## Default to Tailwind

- Use Tailwind utilities by default for ordinary styling. A long class list is fine when its individual utilities are readable. Use a small custom CSS rule when a single expression is unwieldy, such as a layered box shadow or a complex gradient. Judge the readability of the expression, not the number of classes.
- Component scoping alone does not justify custom CSS. Keep ordinary utilities in the markup even when one effect needs a custom rule.
- Valid exceptions include complex layered masks and compositing, custom multi-stage keyframes, and narrowly targeted library-generated markup whose classes cannot be controlled directly. A pseudo-element, hover state, or media query alone is not an exception. Keep specialized rules together and scoped to their owner where possible; one exception does not justify moving the component's remaining styling into CSS.
- Use global CSS for genuinely global concerns such as Tailwind imports, fonts, theme tokens, resets, shared base styles, and frequently reused custom utilities. Avoid moving ordinary component styles into separate CSS files without a reason.
- Organize reusable theme values and typography roles centrally, then consume them through Tailwind utilities. For a single static theme, direct Tailwind v4 `@theme` tokens are enough. If the app needs multiple themes or semantic overrides, keep a small set of role-based CSS variables (for example, background/foreground, primary/primary-foreground, and border) and map them to utilities with `@theme inline`. Plain CSS variables alone do not create Tailwind utilities.
- Borrow shadcn's semantic-token approach, not its entire token inventory or component conventions. Add roles only when the UI uses them; pair foreground and background roles deliberately and check contrast. Treat any reference stylesheet as an organizational example, not a palette or project structure to copy blindly.
- Use inline styles for runtime values such as measured positions or progress. Keep static styling in Tailwind or CSS.
- When a runtime value must affect a CSS-only rule, pass it through a CSS custom property; avoid generating utility names dynamically.

## Custom utilities

- Prefer built-in utilities for ordinary styling and theme tokens for shared design values. Introduce custom utilities for recurring, cohesive visual treatments that standard utilities express poorly, such as a glass shadow or a directional mask fade.
- Give each custom utility one stable visual meaning. When a specialized effect is used frequently across the project, define it in the global Tailwind stylesheet with @utility in Tailwind v4. Apply it as a normal utility class. Keep one-off effects in the owning component's scoped CSS.
- Do not create utilities solely to shorten class attributes. Avoid names such as `product-card` that bundle layout, typography, spacing, and interaction into a disguised component class; keep component structure and variant recipes in components or class maps.

## Responsive styles

- For responsive values known in source code, use Tailwind breakpoint prefixes (`sm:`, `md:`, `lg:`) in markup or class maps. Tailwind breakpoints are mobile-first: unprefixed classes apply by default and prefixed classes apply at that breakpoint and above.
- Do not add a dependency just to express ordinary responsive layout. Use an existing runtime-responsive helper when a component API accepts responsive CSS values at runtime that cannot be represented cleanly as a finite set of Tailwind class choices.
- Avoid constructing Tailwind class names by concatenating fragments. Use complete class strings in markup or class maps so Tailwind can detect them at build time.

## Reuse class styles

When class strings repeat, decide whether the repeated styling represents a named visual choice:

- Use a small class map for a few semantic styles, such as text roles or page variants.
- For a reusable component with a small, finite set of meaningful visual variants, use a typed union and an exhaustive `Record<Variant, string>` class map. Compose its selected entry with base and caller classes using the existing `cn` helper. Keep semantic element choice (for example, heading level or link versus button) separate from visual variant.
- Avoid variant APIs for one-off styling and avoid enumerating combinations such as `primarySmallDisabled`; model independent concerns separately when they are genuinely configurable. Keep each Tailwind class string complete and static so the scanner can detect it.
- Use the project's existing `cn` helper for conditional composition and Tailwind conflict resolution (typically `clsx` plus `tailwind-merge`). Do not introduce a second helper or duplicate that setup.
- Keep `cn` for conditional or caller-provided classes, especially where caller classes may override defaults. Do not wrap every static class string in it.

The semantic-token approach is inspired by [shadcn/ui theming](https://ui.shadcn.com/docs/theming); adopt only the roles the project needs.
