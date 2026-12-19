---
question: |
    You have a Fabric workspace that contains a large table named Table1. Table1 contains 2 billion rows.

    You have a data source that generates a data file every 30 minutes. The file contains only changes that occurred since the last file was generated.

    You plan to deploy a data pipeline that will process each data file when it is generated and load the contents into Table1.

    You need to recommend which loading pattern to use for the following operations:

    - Create new records.
    - Delete existing records.

    The solution must support the versioning of existing records.


    What should you recommend for each operation? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Full"
    - "Incremental"
    - "Snapshot"
correct_mapping:
    blank_1: "Incremental"
    blank_2: "Snapshot"
---
Create new records:
{blank_1}

Delete existing records:
{blank_2}
