---
name: start-feature
description: Workflow skill, used to develop a new feature or significant change to a codebase.
---

# Start Feature Workflow

This workflow skill is used to develop a new feature or significant change to a codebase.

It performs its work in a separate jj workspace, identified by `~/<github-org>/worktrees/<repo-name>/<workspace-name>`, and should produce its work in new commits on top of `main@origin`. It will not modify any files outside of the target workspace.

The workflow generally follows these steps:

1. Develop a plan with the user, providing a series of clarifying questions until confidence is high that the change is well scoped. This may involve reviewing the codebase, consulting documentation, or seeking early input from the user.
2. Iterate upon the plan until the user confirms that it is ready for implementation. This may involve refining the plan, adding additional details, or making adjustments based on feedback from the user.
3. Implement the selected solutions by making jj commits (`jj new`) to the codebase, while minimizing refactoring and side effects. This may involve writing new code, modifying existing code, or applying patches.
4. Test the implemented solutions to ensure that the feature is working as intended and that no new issues have been introduced. This may involve running automated tests, performing manual testing, or both.
5. Document the changes made to the codebase, including any new features, bug fixes, or other modifications. This may involve updating documentation, adding comments to the code, or creating release notes.
6. Break the work that was performed into well scoped, clear, descriptive commits.
7. Create a jj bookmark for the workspace, so that the user can easily return to it later if needed.
6. Await user confirmation that the changes made are satisfactory. If the user is not satisfied, the workflow may return to step 2 to explore alternative solutions.
7. Once the user confirms that the implementation is sound, the workflow will await the execution of the `finish` skill to clean up temporary files, the feature workspace, and record learnings to the knowledge base.

## Conventions

- The workflow will not modify any files outside of the target workspace.
- The workflow will never push changes to a remote repository without explicit user confirmation.
- The workflow will not make any assumptions about the user's intentions or preferences, and will always seek user input before making changes to the codebase.
- The workflow will prioritize solutions that minimize refactoring and side effects, and will avoid making changes that could introduce new bugs or issues.
- The workflow will maintain a clear and organized commit history, with descriptive commit messages that accurately reflect the changes made to the codebase.
