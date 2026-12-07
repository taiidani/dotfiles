---
name: start-research
description: Workflow skill, used to perform deep research on a specific topic or question.
---

# Start Research Workflow

This workflow skill is used to perform deep research on a specific topic or question.

It performs its work in the current jj workspace, and should focus on deeply understanding the codebase, its architecture, documentation, and related peer codebases in order to become an expert in the given topic. It will not modify any files inside the current workspace.

The workflow generally follows these steps:

1. Work with the user to determine the specific question or topic being discussed. This may involve asking clarifying questions to fine-tune the research focus.
2. Perform deep research to assist with providing the necessary information. Review existing documentation, or consulting the knowledge base to ensure that the research is focused and relevant.
3. Confirm the accuracy of the findings by cross-referencing multiple sources and performing adversarial testing to ensure that the information is reliable and accurate.
4. Present high confidence information to the user, along with any relevant context or caveats.
7. Await user confirmation that the research has concluded. If the user is not satisfied with the information provided, the workflow may return to step 2 to perform additional research.
8. Once the user confirms that research has concluded, the workflow will await the execution of the `finish` skill to clean up temporary files and record learnings to the knowledge base.

## Conventions

- The workflow will not commit any new files to the current or any other workspace. Temporary files in gitignored or /tmp directories are the only permitted side effects.
- The workflow will never push changes to a remote repository without explicit user confirmation.
- The workflow will not make any assumptions about the user's intentions or preferences, and will always seek user input before making changes to the codebase.
