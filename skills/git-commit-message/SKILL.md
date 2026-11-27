---
name: git-commit-message
description: Review Git changes, propose focused Conventional Commit messages, and interactively commit approved changes.
---

# Git commit messages

When asked to suggest, refine, or make commits:

1. Inspect the worktree and relevant diff. Distinguish staged, unstaged, and untracked changes; do not infer the changes from the prompt alone. If the user specifies which changes to include, follow that scope.
2. Decide whether the diff represents one cohesive change or several independent changes. When a large diff contains separable work (for example, documentation updates, multiple features, and a dependency upgrade), recommend splitting it into smaller, focused commits instead of proposing one catch-all message.
3. Present the proposed commit groups and messages in chat before changing the index or creating commits. Use one entry per commit, with its message and included files or hunks. Invite the user to approve, edit a message, change the grouping, or exclude a group. Treat this as the interactive review step; do not imply that a custom popup exists.
4. Wait for the user's approval of the proposed plan before staging or committing. A general request to help make commits authorizes the workflow, but does not approve commit contents or messages that have not yet been presented. Incorporate requested edits and show the revised plan for approval.
5. After approval, stage only the approved files or hunks for each focused commit, then commit them with the approved message. Preserve unrelated staged, unstaged, and untracked work. If existing staged changes cannot be safely separated from the approved work, stop before altering the index and ask how the user wants to proceed.
6. Use concise Conventional Commit subjects in imperative mood, without a final period, and keep them to 72 characters or fewer when practical. Use `type(scope): subject` when the scope adds useful context. Common types include `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, and `chore`. Use `!` for breaking changes.
7. Report which commits were created and any changes that remain uncommitted. If the user only asks for suggestions, return the proposal and do not commit.

## Examples

Examples use a fictional e-commerce app (catalog, products, cart, and checkout) for consistency. This context is illustrative, not a requirement for projects using the skill.

- **DON'T:**

  ```text
  feat: update product page
  ```

- **DO:**

  ```text
  fix(cart): retain quantity when updating an item
  ```

  Use a specific subject like this only when it matches the inspected diff.
