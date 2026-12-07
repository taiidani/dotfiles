---
name: ticket
description: Read a Jira ticket and perform research or work to assist in resolving the ticket.
---

# Ticket

This skill is used to look at a Jira ticket using the `jira` skill, and then perform research or work to assist in resolving the ticket. It can be used to gather information about the ticket, identify potential solutions, and implement targeted fixes with minimal refactoring and side effects.

The user may invoke this for multiple purposes:

- To gather information and further flesh out the ticket description.
- To ask questions about the state of the ticket and its requirements.
- To ask for help in implementing a solution to the ticket.

Different tickets may require different approaches, and the skill will adapt its behavior based on the specific ticket being worked on.

- If research is required, the skill will use the `start-research` skill to gather information and provide relevant context.
- If implementation is required, the skill will use a skill based on the ticket type:
  - Bug tickets: Use the `start-bug` skill to triage the bug, determine possible solutions, and implement targeted fixes with minimal refactoring and side effects.
  - Feature tickets (default): Use the `start-feature` skill to gather requirements, design a solution, and implement the feature with minimal refactoring and side effects.

Do not make any changes to the ticket itself, such as changing its status or adding comments, without explicit user confirmation. The skill will always seek user input before making any changes to the ticket.
