---
name: project-structure-guidelines
description: Organize new repositories and project files, including creating a polished root README with a centered header and useful badges when appropriate. Use when scaffolding a project, establishing repository structure, or creating or revising its README.
---

# Project structure guidelines

## Repository setup

- Inspect existing files, tooling, and conventions first. For new repositories, choose a small layout suited to the project and its stack. Add source, tests, configuration, and documentation locations as needed.
- Keep the root easy to navigate. Use the ecosystem's standard filenames and locations for configuration, and add an appropriate `.gitignore` for generated files and local secrets.
- Create a root `README.md` when establishing a repository. Document the actual project and keep existing documentation conventions when revising an established project.

## README presentation

When a centered header suits the project, choose the opening that fits its assets and message.

- **Text title** — Put the project name in `<h1 align="center">` and a one-line description of what it does in `<p align="center">`.
- **Banner** — If existing artwork includes the project name, use it in place of the heading. Wrap the image in `<p align="center">`, use a repository-relative path, and give it the project name as alt text. Follow with a short centered tagline. If the tagline leaves the purpose unclear, add one sentence in `<blockquote align="center">` explaining what the tool does and when.

Keep navigation links and badges optional. A banner and tagline can stand alone.

- For useful status information, group linked Shields.io badges in one centered paragraph. Prefer flat black badges (`?style=flat&color=000000`) with descriptive alt text.
- Link each badge to its source, such as the published package, license file, or CI workflow. Verify the package name, repository, branch, and paths as applicable. Skip badges without a confirmed target.

## README body

- Return to left-aligned Markdown for the first useful action. For a CLI, lead with `## Run` or `## Use` and the simplest working command. Put any required setup directly before it.
- Group later sections by task, such as building or releasing. Where commands differ by platform, label each platform and use separate code blocks with the appropriate shell language.
- For configuration-heavy tools, show how to start from the sample file, annotate defaults beside the relevant settings, and include a working example. Check commands and paths against the repository.
- Check that relative links, image paths, and section anchors resolve. Keep package-level READMEs simple when a branded header would add little value.
