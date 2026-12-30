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

## Parameter labels

- Use **Mix** for a 0–1 blend between the original and a processed layer or value, such as Effect Mix. Use 0 for the original and 1 for the processed result.
- Use **Amount** or **Strength** for the intensity of an operation, such as Blur Amount or Noise Strength.
- Use **Opacity** for a layer's visibility through its alpha. Use **Weight** for a contribution in a weighted combination.
- Use the parameter's units when helpful, such as Rotation (Degrees) or Delay (Frames). Use **Enable** for a toggle that activates a feature.
- Name controls for what they do. Keep labels consistent across related components and use useful slider ranges independently of hard limits.
## Networks

- Give each component one job. Start with native TOPs for image processing. Use GLSL when custom processing warrants it.
- Arrange the main path left to right with secondary branches below. Check actual node bounds, wires and labels.
- Use a named Null as a checkpoint where upstream processing can change independently of expressions, feedback or shared consumers. Point consumers at the checkpoint. A single input → downsample → restoreSize → output chain needs no extra Null before Out.
- Group distinct stages with neutral gray Network Boxes (Shift+B) and short Title Case titles. Keep usage instructions in the guide. Reserve Comments (Shift+C) for non-obvious constraints that a maintainer might accidentally break.
- When using MCP, verify the annotation mode and body text. Include utility operators when inspecting annotations.

Use a medium neutral gray for Network Boxes (RGB 82, 84, 88 / 255) for readable grouping. Use the same gray for Comments and check text contrast in the editor.

## Node colors

Use pure green (#00FF00) for In operators, blue (#3B82F6) for named checkpoint Nulls and fully saturated red (#FF0000) for Out operators. Keep these colors consistent across connector families and use descriptive names for multiple inputs or outputs. Keep processing nodes at their defaults and comments neutral. Only add a checkpoint when it serves a purpose. Set OP.color using RGB bytes divided by 255.

## Check the result

Exercise one typical case and one edge case. Inspect the cooked output and check callbacks on the next frame. Trace errors upstream. Duplicate reusable COMPs to check that each copy reads its own controls. Report what changed live, what was saved and what remains untested.

For reusable TOX exports, also apply touchdesigner-component-library when available.
