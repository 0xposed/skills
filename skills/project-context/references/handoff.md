# Handoff and resume

A reader with a fresh checkout should be able to explain what happened, why it matters and what to do next. Use ordinary Markdown and repository-relative paths that work without the original assistant, its memory or this skill.

## Prepare a checkpoint

1. Locate the active task, existing handoff and relevant decisions. Reconcile the user's latest direction with the actual files. Preserve unrelated work and flag disagreement between notes and implementation.
2. In Git, inspect the branch, HEAD, upstream, status, staged and unstaged diffs, and relevant untracked files. Check ignored dependencies individually when they affect reproduction. Outside Git, identify the snapshot or files being transferred.
3. Update the project's current-state file, defaulting to `docs/planning/NOW.md`. Replace stale current-state text, keep independent work intact and link to durable records. Keep it short enough to scan in one sitting.
4. Check that the next step can be understood from the checkpoint and its direct links. Add a link from the docs index if needed. Keep machine-specific state and unpublished changes in the transfer report below.

### Suggested checkpoint

```md
# Current work

Updated YYYY-MM-DD

## Goal
What the user wants and what would count as done.

## Current state
What works, what remains incomplete and the relevant entry points.

## Decisions
Which constraints matter, why alternatives were rejected and links to records.

## Verification
What ran, on which revision or working state, the outcome and remaining gaps.

## Next
First concrete action, how to check it, then any pending questions or blockers.
```

Omit empty sections. Include setup commands, required tool versions and environment variable names only when relevant and verified. Keep secret values, personal paths and raw chat history out of the checkpoint. A brief explanation must stand on its own if a linked conversation is unavailable.

## Transfer report

Report the branch and exact commit available for transfer in chat. If preparing a future commit, label the current hash as the base. Never invent the future hash or write a self-referential commit ID into its own checkpoint.

- Distinguish local edits, staged files, committed work and remote availability. Staged files still need a commit. A local commit alone does not reach another machine.
- Identify any required untracked or ignored assets, local settings, external services and dependencies that need separate setup. Give safe retrieval instructions when known.
- If a commit was authorized and created, check the resulting tree for the checkpoint and essential files. Confirm the remote branch contains that commit using fresh remote evidence before claiming it is available elsewhere. Report unknown availability when offline or limited to cached tracking refs.
- Never stage, commit, push or switch branches just to prepare a recap. Follow explicit requests and any applicable approval workflow.

### Prompt for another agent

Adapt this to the actual paths and task. Include it with a cross-agent handoff.

> Read the repository instructions and docs/planning/NOW.md. Compare the current branch, working tree and relevant files with the checkpoint. Follow only the links needed for the active task. Summarize the goal, completed work, decisions and reasons, open questions, verification gaps and next action. Flag discrepancies before continuing.

## Resume

Check that the intended revision is present and account for later commits and local edits. Distinguish a missing asset from a rejected idea. Inspect the smallest relevant evidence before repeating a reported fix or test result. If no checkpoint exists, reconstruct a bounded recap from recent changes, applicable decisions and the current request. Label missing context and never assume access to earlier conversations.
