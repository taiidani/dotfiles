---
name: start-bug
description: Workflow skill, used to triage a bug, determine possible solutions, and implement targeted fixes with minimal refactoring and side effects.
---

# Start Bug Workflow

This workflow skill is used to triage a bug, determine possible solutions, and implement targeted fixes with minimal refactoring and side effects.

It performs its work in the current jj workspace, and should produce its work in a new commit on top of the current commit. It will not modify any files outside of the current workspace.

The workflow generally follows these steps:

1. Triage the bug by gathering information about the bug, including its symptoms, error messages, and any relevant logs or stack traces. This may involve reproducing the bug in a controlled environment to better understand its behavior.
2. Determine possible solutions by analyzing the root cause of the bug and identifying potential fixes. This may involve reviewing the codebase, consulting documentation, or seeking input from the user.
3. Present the possible solutions to the user, along with their pros and cons, and ask the user to select one or more solutions to implement.
4. Implement the selected solutions by making jj commits (`jj new`) to the codebase, while minimizing refactoring and side effects. This may involve writing new code, modifying existing code, or applying patches.
5. Test the implemented solutions to ensure that the bug has been resolved and that no new issues have been introduced. This may involve running automated tests, performing manual testing, or both.
6. Document the changes made to the codebase, including any new features, bug fixes, or other modifications. This may involve updating documentation, adding comments to the code, or creating release notes.
7. Await user confirmation that the bug has been resolved and that the changes made are satisfactory. If the user is not satisfied, the workflow may return to step 2 to explore alternative solutions.
8. Once the user confirms that the bug has been resolved, the workflow will await the execution of the `finish` skill to clean up temporary files and record learnings to the knowledge base.

## Conventions

- The workflow will not modify any files outside of the current workspace.
- The workflow will never push changes to a remote repository without explicit user confirmation.
- The workflow will not make any assumptions about the user's intentions or preferences, and will always seek user input before making changes to the codebase.
- The workflow will prioritize solutions that minimize refactoring and side effects, and will avoid making changes that could introduce new bugs or issues.
- The workflow will maintain a clear and organized commit history, with descriptive commit messages that accurately reflect the changes made to the codebase.
