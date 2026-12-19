---
question: |
    You need to recommend a Fabric streaming solution that will use the sources shown in the following table.

    | Name | Message size | Description |
    | :--- | :---: | :--- |
    | Source1 | 10 MB | Contains semi-structured data that has a bigint column in the messages |
    | Source2 | 25 MB | Contains structured data that has 19 columns |
    | Source3 | 5 MB | Contains unstructured data that has images in the messages |

    The solution must minimize development effort.

    What should you include in the recommendation for each source? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Apache Spark Structured Streaming"
    - "An eventstream"
    - "A data pipeline"
    - "A streaming dataflow"
correct_mapping:
    blank_1: "An eventstream"
    blank_2: "A streaming dataflow"
    blank_3: "Apache Spark Structured Streaming"
---
Source1:
{blank_1}
Source2:
{blank_2}
Source3:
{blank_3}