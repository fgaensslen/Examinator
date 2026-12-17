---
question: |
    You have a Fabric workspace.

    You plan to deploy two Apache Spark environments that will each contain one of the following notebooks:

    - Notebook1: A data ingestion notebook that will run as a scheduled Spark job
    - Notebook2: An ad hoc notebook for interactive data analysis that will be used by a team of analysts and data scientists

    You need to configure the Spark environments to meet the following requirements:

    - For the environment that contains Notebook1, minimize compute costs.
    - For the environment that contains Notebook2, support multiple concurrent users.

    What should you use for each environment? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "A custom Spark pool that has multiple nodes and concurrency mode enabled"
    - "A custom Spark pool that has a single small node and high concurrency mode enabled"
    - "A serverless Spark environment"
    - "A starter pool"
correct_mapping:
    blank_1: "A starter pool"
    blank_2: "A custom Spark pool that has multiple nodes and concurrency mode enabled"
---
Environment for Notebook1:
{blank_1}

Environment for Notebook2:
{blank_2}
