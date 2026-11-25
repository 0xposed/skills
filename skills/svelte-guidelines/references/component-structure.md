# Svelte component and file organization

## Keep files focused

- Keep route files focused on route data and page composition. Extract behavior or UI when it is reused, independently meaningful, or too complex to follow inline.
- Organize by the smallest clear owner. For substantial shared systems, prefer explicit technical responsibilities such as `ui`, `motion`, and `rendering` over broad `features`, `common`, or `components` dumping grounds. Preserve established project vocabulary; compact experience folders such as `kiosk` or `product` can keep their related UI and behavior together.
- Extract shared state or complex reactive logic to a focused `*.svelte.ts` module when that makes its lifecycle and callers easier to understand. See [core-practices.md](core-practices.md) for SSR safety and state rules.
- Prefer instance-created state for page or component ownership; use context when descendants share that instance. Moving state into a module should not silently change its lifetime into a global singleton.
- Start small folders flat. Introduce subfolders only for substantial responsibilities; do not add `components/`, `state/`, or `lifecycle/` everywhere. Avoid repeated filename prefixes when the containing folder already supplies the context, while retaining useful names for exported components.
- Keep shared primitives in the shared UI layer and page-specific components near their route or named experience. Promote code when its ownership actually expands, not merely because it was extracted from a route.
- Split orchestration by concrete responsibilities such as navigation, input, preview, or rendering. Keep lifecycle helpers limited to setup, teardown, subscriptions, timers, persistence, and listeners; they should not absorb unrelated business logic.
- Judge file size by its contents. A large controller with intertwined state and side effects needs different treatment from a cohesive illustration or authored layout. Extract meaningful sections with their markup and styles when useful; do not split mechanically by line count or merely move the same complexity into `runtime.ts`.

## Choose the right reuse boundary

- Keep one-off markup inline. Repeated styling alone is not a reason to extract a Svelte component; share class recipes or class maps instead, following the `tailwind-guidelines` skill.
- Make a Svelte component when meaningful markup, behavior, accessibility semantics, state, lifecycle, or a distinct public contract benefits from its own name and props.
- Do not extract a component only to shorten a template. Also avoid keeping a component inline when that makes its behavior or responsibility hard to understand.

## Design component contracts and extensions

- Start with the responsibility the component owns and the rules it must preserve, such as interaction behavior, accessibility semantics, or structural relationships. Expose meaningful caller choices within that responsibility; do not turn every implementation detail into a prop.
- Choose the extension mechanism based on what changes: use `class` for local visual adjustments, named variants for recurring visual choices, snippets for caller-provided content, and composition for repeated additional structure or behavior. Substantially different semantics or interaction can justify separate components sharing lower-level pieces.
- Separate genuinely independent choices, such as size and intent, instead of enumerating every combination. Keep curated roles bundled when their properties intentionally belong together, such as a typography role that defines font, size, and spacing. Follow `tailwind-guidelines` for class-map implementation.
- Keep semantic element choice separate from visual appearance. Avoid props that silently override each other or only work in undocumented combinations; derive redundant values, constrain valid combinations with types, or split responsibilities when that makes the contract clearer.
- For native-element wrappers, use the relevant attribute types from `svelte/elements` and explicitly resolve collisions with custom props. Avoid broad `Record<string, unknown>` escape hatches that hide misspelled props and lose event typing.
- Make customization predictable: define which element receives caller attributes and classes, how defaults and overrides compose, and which structure or behavior remains owned by the component. Do not require callers to undo internal markup or styles to use a supported option.
- Extend from actual consumers and stable shared requirements. Keep business-specific flows in composed components instead of adding domain flags to shared primitives. For example, a `DeleteProductButton` can compose a `Button` with a confirmation flow without teaching every button about product deletion.

Review the API from a caller's perspective: can it be used correctly without reading its implementation? Hidden precedence, ignored props, and growing lists of special combinations are reasons to simplify the contract before adding another extension point.
