---
question: |
    You have a GitHub repository that uses the following GitHub Copilot CLI command in a Bash script.
    ```
    #!/usr/bin/env bash
    set -euo pipefail
    PROMPT="Update dependencies, run tests, and open a pull request if changes are needed."copilot --autopilot --yolo --max--autopilot-continuous 10 -p "$PROMPT"
    ```
    For each of the following statements, select Yes if the statement is true. Otherwise, select No.

    NOTE: Each correct selection is worth one point.
question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Yes"
    - "No"
correct_mapping:
    blank_1: "Yes"
    blank_2: "Yes"
    blank_3: "No"
---
The command will prevent runaway loops.
{blank_1}
The command will allow the agent to use all tools.
{blank_2}
The command will allow targeted human intervention at key decision points.
{blank_3}