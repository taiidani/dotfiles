---
name: finish
description: Conclude a development or research workflow when explicitly requested by the user. Preserve deliverables, record durable knowledge, safely clean up session-owned resources, and report the handoff.
disable-model-invocation: true
---

# Finish Workflow

Run this workflow only when explicitly requested by the user.
Do not infer permission to finish from passing tests, completed implementation, or an approval of the work.
Finishing does not authorize pushing changes, rewriting existing commits, or updating external tickets.

## 1. Inventory and Verify

Review the available session history and current repository state before making changes.
The user may have edited, rebased, or squashed commits since the last turn; do not rely on remembered change IDs or workspace state.

Identify:

- Deliverables, their current locations, and any unresolved work or failed checks.
- Temporary files and jj workspaces created by this session.
- Files or artifacts that must survive cleanup, including ignored and untracked files.

Only consider resources whose creation and ownership can be established from the session or a session-owned resource record.
Do not infer ownership from a name, location under `/tmp`, or the existence of a workspace alone.
If context is incomplete or ownership is uncertain, retain the resource and ask the user before deleting it.

## 2. Preserve Work and Record Knowledge

Ensure deliverables have a durable location before removing their source files or workspace.
For workspace changes, verify that the intended commits are retained by a bookmark or another retained workspace.
Inspect ignored and untracked files separately; jj history does not preserve them.
If preservation requires moving files, creating a bookmark, or making a new commit, follow the repository's VCS rules and ask about ambiguous destinations or scope.
Do not discard unfinished work merely because the workflow is ending.

Use the `obsidian` skill to resolve the knowledge base and read its `agent/AGENTS.md` before accessing other vault content.
Record durable architecture, conventions, decisions, and reusable findings, not a session transcript.
Update existing notes when appropriate, and record actionable follow-up work where the vault guidance permits it.
Mark completed action items according to that guidance rather than deleting unrelated task history.
If there is nothing durable to record, do not create a note merely to mark the session's end.

If the repository is out of scope for the knowledge base, skip persistence and report that fact.
If the vault or its guidance is unavailable, report the problem and ask how to proceed.
Retain any material needed for a later write; do not delete the only copy of unrecorded findings.

## 3. Clean Up Verified Session Resources

For each resource, confirm that it is no longer needed, its useful contents are preserved, and it has not acquired unrelated user work.
If any check fails or is uncertain, leave that resource in place and explain why.
Continue only with other resources that independently pass these checks.

- Remove only verified disposable session files, using explicit paths rather than broad globs or sweeping shared directories such as `/tmp`.
- Never delete the default workspace, a pre-existing workspace, or another session's resources.
- Before removing a session workspace, switch to a retained workspace and verify its path.
- Run `jj --no-pager workspace forget <workspace-name>` from the retained workspace, then remove only the verified session workspace directory.
- Treat a missing resource as already cleaned up; repeated invocation must not target a replacement resource at the same path without rechecking ownership.

If a workspace or directory may still be in use by the user or another process, retain it and ask before removing it.
Do not remove bookmarks or abandon commits as part of cleanup.

## 4. Report the Handoff

Provide a concise final summary containing:

- Deliverables and the commits, bookmarks, or paths that retain them.
- Checks actually run and their results, including any not run or still failing.
- Knowledge notes updated, or why persistence was skipped or blocked.
- Resources removed and resources retained, with reasons.
- Outstanding work, decisions, or questions for the next session.

Do not claim that cleanup, persistence, or verification succeeded unless it was checked.
If a required step remains blocked, describe the workflow as partially finished rather than complete.
