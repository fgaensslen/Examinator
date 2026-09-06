---
question: |
    You have a GitHub Copilot coding agent named Orchestrator that runs a multi-phase workflow by using the following subagents:

    - Explorer gathers context by using read-only tools.
    Modifier applies focused edits.
    - You are adding a new agent named Summarizer that generates a concise summary after modifications are complete. Summarizer includes the following YAML frontmatter.
    ```
    ---
    name: Summarizer
    description: Produce a concise summary of recent changes
    tools: ['fetch']
    user-invocable: false
    disable-model-invocation: true
    ---
    ```
    The Orchestrator agent lists all three agents in its agents property.

    After adding the Summarizer agent, Orchestrator successfully runs Explorer and Modifier but fails to run Summarizer.

    What is a possible cause of the failure?
---

- [x] Summarizer cannot be invoked as a subagent because disable-model-invocation is set to true.
- [ ] Orchestrator is missing a handoff entry to trigger Summarizer.
- [ ] Orchestrator cannot call Summarizer because user-invocable is set to false.
- [ ] Summarizer is missing the editing tools required to complete the workflow.