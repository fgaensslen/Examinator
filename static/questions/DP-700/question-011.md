---
question: |
    You have a Fabric workspace named Workspace1_DEV that contains the following items:

    - 10 reports
    - Four notebooks
    - Three lakehouses
    - Two data pipelines
    - Two Dataflow Gen1 dataflows
    - Three Dataflow Gen2 dataflows
    - Five semantic models that each has a scheduled refresh policy

    You create a deployment pipeline named Pipeline1 to move items from Workspace1_DEV to a new workspace named Workspace1_TEST.
    You deploy all the items from Workspace1_DEV to Workspace1_TEST.
    For each of the following statements, select Yes if the statement is true. Otherwise, select No.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Yes"
    - "No"
correct_mapping:
    blank_1: "No"
    blank_2: "Yes"
    blank_3: "No"
---
Data from the semantic models will be deployed to the target stage:
{blank_1}
The Dataflow Gen1 dataflows will be deployed to the target stage:
{blank_2}
The scheduled refresh policies will be deployed to the target stage:
{blank_3}