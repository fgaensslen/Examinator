---
question: |
    You have multiple GitHub Copilot coding agents that run tasks concurrently.

    You live stream the session log output and see the following.
    ```
    * agent-execution (ID 987654321)
    Run ./scripts/agent-run.sh
    -------------------------------------
    [agent] Starting task: Clean up infra configs
    [agent] Executing step: Remove unused files
    rm -rf /infra
    Error: Command blocked by policy
    Reason: destructive_operation_detected
    [agent] Escalating to human review...
    X Run agent task
    X Process completed with exit code 1
    X agent-execution failed
    ```

    What is a possible cause of the error?
---

- [ ] a postToolUse hook
- [ ] a GitHub app installation policy
- [x] a preToolUse hook
- [ ] a Copilot firewall policy