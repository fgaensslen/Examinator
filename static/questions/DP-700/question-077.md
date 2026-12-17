---
question: |
    You have an Azure Event Hubs data source that contains weather data.
    You ingest the data from the data source by using an eventstream named Eventstream1. Eventstream1 uses a lakehouse as the destination.
    You need to batch ingest only rows from the data source where the City attribute has a value of Kansas. The filter must be added before the destination. The solution must minimize development effort.


    What should you use for the data processor and filtering? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "A data pipeline"
    - "A Dataflow Gen2 dataflow"
    - "An eventstream with a custom endpoint"
    - "An eventstream with an external data source"
    - "A Filter activity in a data pipeline"
    - "A Filter in a Dataflow Gen2 dataflow"
    - "A KQL statement"
    - "An eventstream processor"
correct_mapping:
    blank_1: "An eventstream with an external data source"
    blank_2: "An eventstream processor"
---
Data processor:
{blank_1}

Filtering:
{blank_2}
