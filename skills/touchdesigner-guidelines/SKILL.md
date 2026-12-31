---
name: touchdesigner-guidelines
description: Apply 0xposed's conventions when building, editing, reviewing or organizing TouchDesigner networks, including operator names, Null checkpoints, node colors, layout and annotations.
---

# TouchDesigner guidelines

Use relevant official td-* skills when available. Where conventions conflict, follow these preferences. Keep the remaining technical guidance and verify operator details against the installed build.

## Before editing

Confirm the active TOE and target COMP. Inspect inputs, outputs, parameter modes and downstream references. Keep examples outside the reusable COMP. Preserve user values and automation.

## Outputs

Save generated screenshots and stills to "Outputs/Images" and videos to "Outputs/Videos" under the project root. Create folders as needed. Save assistant-created project copies and manual backups to "Outputs/Projects". Leave the automatic TouchDesigner "Backup" folder and existing source projects alone.

## Project folders

Use Title Case for project folders. Prefer Media/Audio, Media/Videos, Media/Images, Media/Models for imported 3D assets, Media/Geometry for procedural geometry and point clouds, and Media/Channels for channel data. Preserve folders created by TouchDesigner and use project-relative paths where possible.

When working through MCP, follow these folder conventions for generated files. Keep node names in camelCase as described below.

## Names

- Name internal operators, instances, Python variables and functions in camelCase by purpose, such as shadowBlur or restoreSize. Skip routine type prefixes. Default names are fine during exploration. Name reference targets early.
- Use PascalCase for exported components and Python classes, SCREAMING_SNAKE_CASE for constants and uTime or sColorMap for GLSL uniforms and samplers. Preserve API names and callbacks.
- Pair Title Case labels with valid TouchDesigner identifiers, such as Pixel Size and Pixelsize. Check references before renaming.

## Parameter labels and ranges

Design controls so an artist can anticipate what changing them will do. Some controls expose a specific property, while others shape an artistic result by adjusting several operations together. Both are useful. A label should describe the behavior the artist experiences.

- For a specific property, use its established name and meaningful unit, such as Scale (×), Opacity, Blur Radius (px) or Delay (s). Use a technical term only when it accurately describes what the control changes.
- For a combined artistic effect, name the perceived result, such as Color Bleed or Tape Noise. One control may change several underlying values together. Describe the overall result and important side effects in the guide. Add a qualifier when it distinguishes controls, such as Noise Size and Noise Speed. Use Amount, Strength or Intensity when useful instead of adding a suffix routinely.
- Use **Mix** for a blend between two results, such as Glow Mix. Default to 0–1, with 0 selecting the original or first result and 1 selecting the processed or second result. Keep familiar terms such as Opacity for their specific meaning.
- Show meaningful units in labels. Use Chance (%) with 0–100 and Rate (Hz) for cycles or trigger opportunities per second. Use s, ms, frames, px or degrees where applicable. Choose units from actual behavior; a 0–1 range alone does not imply a mix.
- For a speed multiplier, use Speed (×) when the control scales a defined base speed. At 0.5 it runs at half the base speed, at 1 it uses the base and at 2 it runs twice as fast. The base can be an artist-chosen timing rather than a physical unit. Explain what happens at 0 and whether negative values reverse motion when supported. If the control directly sets cycles per second, use Rate (Hz). For an artistic speed without a linear multiplier, use Speed and explain its behavior without claiming a unit.
- Choose slider ranges for useful artistic adjustments independently of hard limits. Make defaults, neutral values and endpoints predictable, such as 0 for no effect when implemented that way or 1 for a multiplier. Leave room above the default when stronger settings are useful. Include negative values only when they have a meaningful effect. Use hard limits for actual constraints and keep existing values and automation intact when changing ranges.
- Group related controls by effect or task. Use the group context to shorten labels where they remain clear. Keep equivalent controls consistent across components and name toggles for the action they enable, such as Animate Pixel Size.

When a control does not match an example, identify its behavior first. Determine what it changes, its unit or reference, its neutral value, its meaningful bounds and whether it combines several operations. Choose the most specific familiar label that reflects that behavior. If no established term fits, use a short descriptive label and explain the mapping in the guide. Do not invent a unit or imply a linear relationship that the control does not have.

- **Direction and position:** Use X/Y/Z consistently and state the coordinate space in the label or guide when ambiguous. For signed offsets, 0 is typically neutral and the sign indicates direction. State how normalized positions map to the image or space.
- **Time and repetition:** Use Duration, Hold or Delay for elapsed time, and Rate for a frequency. Chance applies per event or opportunity, not per second unless explicitly defined that way. State what triggers an opportunity when it is not obvious.
- **Bounds and variation:** Use Min and Max for endpoints, and Range for an extent. State the center and units of variation when needed. Define how invalid or reversed bounds are handled without silently changing existing controls.
- **Other familiar properties:** Use Opacity for alpha, Gain for multiplicative amplification, Offset for an additive change, and Threshold for a boundary. Label angles and physical or spatial units when meaningful. Pick types and precision appropriate to the property, such as integers for whole pixels or frames and floats for continuous values.
- **Ranges and defaults:** A slider's visual range is a useful working interval, not necessarily a restriction. Set hard limits only where values are invalid or the design intentionally restricts them. Avoid suggesting that every value in a normalized range is equally useful. Consider non-linear mappings when they improve control, and explain them when they affect interpretation. Set defaults intentionally and check that reset values and saved values have the intended relationship.

Choose labels and ranges to match the actual behavior. These examples illustrate the conventions.

| Control | Label and range example | Meaning |
| --- | --- | --- |
| Blend two images | VHS Mix, 0–1 | 0 is the original image, 1 is the processed image. |
| Adjust one visual effect | Color Bleed, 0–1 | 0 disables the bleed and higher values increase it. |
| Adjust a specific property | Blur Radius (px), 0–50 | The value describes the radius in pixels. |
| Set a probability | Tracking Chance (%), 0–100 | 0 means never and 100 means every opportunity. |
| Set repetition | Tracking Rate (Hz), 0–3 | Sets opportunities per second. A separate chance control determines whether each opportunity triggers. |
| Multiply a speed | Burst Speed (×), 0–2 | 1 uses the chosen base timing, 0.5 is half as fast and 2 is twice as fast. |
| Set a position | Zoom Center X, 0–1 | A normalized position across the image. Keep X and Y labels and ranges consistent. |

Document non-obvious units, neutral values and interactions in the guide. Preserve established parameter identifiers and references when improving labels on existing components.

When reviewing a control, check its actual mapping before naming it. Test the default and both ends of the slider, then check whether the label, units and direction match the result. For combined artistic controls, check that the range remains useful throughout and describe any important interactions. These examples are starting points, not fixed limits for every component.

## DAT languages

When creating or editing a DAT, set its language to match its content. Use Python for Python scripts, GLSL for shaders and Text for plain documentation or prose. Choose the appropriate language for other supported content types. Verify the setting after saving. This applies to standalone scripts, callbacks, shader DATs and reusable components across all TouchDesigner projects.

## Networks

- Give each component one job. Start with native TOPs for image processing. Use GLSL when custom processing warrants it.
- Arrange connected processing chains left to right, with each downstream operator to the right of its input. Keep the main path easy to trace. Do not stack a sequential chain vertically to save width.
- Stack parallel sources or independent branches vertically when they feed a shared operator, with the receiving operator to their right. Match the top-to-bottom branch order to the receiver's actual input order, with the first input at the top. Avoid crossed input wires that suggest a different order. Check connector indices and preserve the existing wiring when arranging nodes. For two inputs, align the receiver with the primary or top chain when that makes the main flow clear, or place it between the chains when they have equal importance. For several inputs, generally center the receiver across the incoming branches to keep wires balanced and traceable. Put secondary and debug branches below the main path when practical. Keep helper and parameter-driving operators close to the operators they support without implying a wired sequence.
- Align related nodes and leave consistent, comfortable spacing based on their actual dimensions. Keep wires and labels visible. Reduce crossings, backward wires and wires passing through nodes where practical, while preserving meaningful feedback loops and existing connections.
- Place stages in reading order and use whitespace to separate distinct jobs. Group a stage in a Network Box when it improves navigation. Avoid rearranging unrelated networks or forcing existing work into a rigid grid. Check the layout at an overview scale and close up.
- Use a named Null as a checkpoint where upstream processing can change independently of expressions, feedback or shared consumers. Point consumers at the checkpoint. A single input → downsample → restoreSize → output chain needs no extra Null before Out.
- Group distinct stages with neutral gray Network Boxes (Shift+B) and short Title Case titles. Keep usage instructions in the guide. Reserve Comments (Shift+C) for non-obvious constraints that a maintainer might accidentally break.
- When using MCP, verify the annotation mode and body text. Include utility operators when inspecting annotations.

Use a medium neutral gray for Network Boxes (RGB 82, 84, 88 / 255) for readable grouping. Use the same gray for Comments and check text contrast in the editor.

## Node colors

Color In operators pure green (#00FF00), named checkpoint Nulls blue (#3B82F6) and Out operators fully saturated red (#FF0000). Apply the same colors across connector families. Use descriptive names for multiple inputs or outputs. Keep processing nodes at their defaults and comments neutral. Only add a checkpoint when it serves a purpose. Set OP.color using RGB bytes divided by 255.

## Check the result

Exercise one typical case and one edge case. Inspect the cooked output and check callbacks on the next frame. Trace errors upstream. Duplicate reusable COMPs to check that each copy reads its own controls. Report what changed live, what was saved and what remains untested.

For reusable TOX exports, also apply touchdesigner-component-library when available.
