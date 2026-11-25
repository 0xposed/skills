# Rendering and motion boundaries

## Organize graphics by responsibility

- Prefer `rendering/` for graphics infrastructure, including WebGL, WebGPU, Three.js, and Threlte. Preserve an established `gl/` folder unless renaming is part of the task. Separate backend folders only when distinct implementations actually exist.
- Start flat and add folders when they improve navigation. Useful responsibilities include `objects/` for scene entities, `materials/` for material construction, `passes/` for postprocessing and compositing, and `interaction/` for picking, dragging, or camera controls. These are options, not a scaffold to create upfront.
- Keep implementation used by one object beside that object. For example, `objects/sphere/` can contain its component, material, and shader source. Use shared folders for genuinely shared code rather than scattering one object's implementation across technical categories.
- Reserve `shaders/` exclusively for shader-language source files: GLSL `.frag`, `.vert`, `.frag.glsl`, and `.vert.glsl`, or WebGPU `.wgsl`. Keep TypeScript wrappers, uniforms, shader assembly, and material configuration outside this folder.
- Treat Three.js TSL as TypeScript shader-graph code: keep it in `materials/`, beside its owning object, or in `nodes/` for shared node functions. WGSL can contain vertex, fragment, and compute entry points; do not force it into GLSL-style fragment/vertex pairs.
- Keep settings beside the subsystem they configure. Add folders such as `debug/` or `camera/` only when their contents warrant a separate responsibility.

## Keep runtime ownership explicit

- Let Svelte components integrate DOM, reactive inputs, and lifecycle with imperative graphics. A runtime coordinates setup, frames, and disposal; object, material, interaction, and pass implementations remain with their owners when substantial.
- Give resource-owning modules explicit cleanup contracts. Preserve disposal of geometries, materials, textures, render targets, listeners, and frame callbacks, including resources that finish loading after unmount.
- Keep reusable rendering infrastructure independent of route navigation and business state. Experience-specific orchestration can translate application state into rendering inputs and handle callbacks such as object selection.
- Keep DOM animation and GSAP orchestration in `motion/` or beside the owning experience. Where DOM and graphics share scroll progress, use a small shared read model; keep timelines and rendering engines outside the state module.

## Target GSAP animations deliberately

- Prefer `bind:this` element references for individual targets. For groups or timelines, use explicit `data-motion` hooks scoped to the owning component's root, for example `[data-motion="item"]` within a bound section.
- Dedicated custom classes are acceptable when already established; do not rename them solely for consistency. Never select Tailwind utilities as animation hooks. Selector scoping matters more than whether the hook uses a class or a data attribute.
- Set up DOM animations after elements exist. Use a root-scoped GSAP context for selector-based animations and revert it on teardown. Ensure animations created later by callbacks are also owned and cleaned up; do not assume an earlier context automatically captures them.
- Keep animation hooks distinct from styling. Changing typography or layout classes should not change which elements animate.
