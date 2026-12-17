---
question: |
    You have a Fabric workspace named Workspace1 that contains the items shown in the following table.

    | Name | Type |
    | :--- | :--- |
    | Notebook1 | Notebook |
    | Notebook2 | Notebook |
    | Lakehouse1 | Lakehouse |
    | Pipeline1 | Data pipeline |
    | Model1 | Semantic model |

    For Model1, the Keep your Direct Lake data up to date option is disabled.
    You need to configure the execution of the items to meet the following requirements:

    - Notebook1 must execute every weekday at 8:00 AM.
    - Notebook2 must execute when a file is saved to an Azure Blob Storage container.
    - Model1 must refresh when Notebook1 has executed successfully.

    How should you orchestrate each item? To answer, select the appropriate options in the answer area.
    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Add Notebook1 to an Apache Spark job definition."
    - "Add Notebook1 to Pipeline1."
    - "From Real-Time hub, configure the execution of Notebook1."
    - "Add Notebook2 to an Apache Spark job definition."
    - "Add Notebook2 to Pipeline1."
    - "From Real-Time hub, configure the execution of Notebook2."
    - "Add Pipeline1 to an Apache Spark job definition."
    - "Configure the execution of Pipeline1 by using a schedule."
    - "From Real-Time hub, configure the execution of Pipeline1."
    - "Add Model1 to Pipeline1."
    - "From Real-Time hub, configure Model1 to refresh."
    - "Set Keep your Direct Lake data up to date to On."
correct_mapping:
    blank_1: "Add Notebook1 to Pipeline1."
    blank_2: "From Real-Time hub, configure the execution of Notebook2."
    blank_3: "Configure the execution of Pipeline1 by using a schedule."
    blank_4: "Add Model1 to Pipeline1."
---
Notebook1:
{blank_1}
Notebook2:
{blank_2}
Pipeline1:
{blank_3}
Model1:
{blank_4}
