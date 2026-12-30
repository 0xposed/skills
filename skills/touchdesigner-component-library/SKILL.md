---
name: touchdesigner-component-library
description: Package, rename, document, version or update reusable TouchDesigner components and TOX files for the TOXs library. Use for component exports, Info pages, embedded guides and library organization.
---

# TouchDesigner component library

Locate the library in the selected checkout or workspace. Confirm the Git root, catalog and category folders. Resolve export paths relative to that root. If several copies match, confirm the destination before writing. Check Git status and preserve staged work. Inspect the active TouchDesigner project, component inputs, outputs, custom parameters and existing docs via MCP. Use the installed operator help for parameter names. Preserve live settings and unrelated project edits.

Use relevant official td-* skills and touchdesigner-guidelines when available. These library conventions take priority for packaging. Match the exported COMP, folder and .tox names in PascalCase.

Choose one lowercase category by primary purpose. Pixelate and Dither are effects because artists choose them for their look. A technical resize for delivery belongs in utilities. Use utilities for signal adaptation, effects for input treatments, generators for sources, materials for surface appearance, visuals for complete art-directed looks or scenes, motion for animation drivers and tools for production helpers. A full logo scene belongs in visuals even with an input. Create only categories in use. Store the files under category/Name/ and link the folder in the catalog.

Set the exported COMP's node color by its primary category. Use HSV with 100% saturation and 100% value across categories. Vary only the hue and verify the actual node colors. Use the internal role colors from touchdesigner-guidelines inside the COMP. Verify colors after reloading the TOX.

| Category | Hex |
| --- | --- |
| Utilities | #00E1FF |
| Effects | #9700FF |
| Generators | #00FF75 |
| Materials | #FFCF00 |
| Visuals | #FF006E |
| Motion | #005CFF |
| Tools | #FF4D00 |

Rename on an isolated export copy unless live migration is requested. Check expressions, DAT code, exports, bindings, viewer paths, docked companions and shader references. Compare rendered output before and after a naming-only change with identical inputs. Include the disconnected preview when supported. Document renamed paths.

Use input and output for a single pair of connectors.

Show read-only Component, Author (0xposed), Version (v-prefixed), Category and I/O on Info. Preserve credits. Open Guide is the only button. Use a Parameter Execute DAT to call par.owner.op('doc').openViewer() for a short plain-text guide with one example.

Version each component independently starting at v1.0.0. Keep CHANGELOG.md beside its README and TOX, linked from the README and catalog version. Record user-visible changes newest first under Added, Changed, Fixed or Removed as needed. Group pending work under Unreleased. Include migration steps for breaking changes. When updating a TOX, sync its Info, guide, README, catalog row and changelog. Increment patch for fixes, minor for compatible features and major for breaking changes. Leave unrelated components alone. Repository documentation edits need no version bump. No library-wide release or tag is required.

## Controls and export checks

- Preserve public identifiers, types, connector order, dimensions and alpha behavior. Match saved values to their defaults.
- Set useful slider ranges independently of hard limits. Include negative values for signed controls and room above neutral for gain controls.
- Use native parameter defaults. Omit custom Reset buttons.
- Remove unused shader templates and stale references after checking dependencies. Compare renders before and after cleanup.
- Test disconnected behavior, square, portrait, landscape, odd dimensions and transparency. Check CPU and GPU cook costs on representative inputs and report any gaps.

## Standalone verification

Keep demo sources and sample state in the working project. Export clean defaults. For stateful components, create, edit and remove a test value. Load a second instance and check that changes stay local. For image utilities, verify dimensions and fallback behavior with optional inputs disconnected.

Export a standalone copy. Check clone and external TOX dependencies, file-backed DATs and absolute project references. Embed required resources where possible. Keep intentional external dependencies documented. Save the named COMP with its .save method. Reload the exact exported file into a fresh test container. Verify dimensions, advertised controls, default values, errors and warnings. Test Open Guide when a viewer is available. Clean up only your own temporary operators. Report untested behavior and provide local links. Leave publishing and commits to an explicit request.
