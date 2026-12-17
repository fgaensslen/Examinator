---
question: |
    You are building a data orchestration pattern by using a Fabric data pipeline named Dynamic Data Copy as shown in the exhibit.
    ![](question-044_1.png)
    
    Dynamic Data Copy does NOT use parametrization.

    You need to configure the ForEach activity to receive the list of tables to be copied.

    How should you complete the pipeline expression? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Lookup Schema and Tables"
    - "Batch Object Copy"
    - "Dynamic Data Copy"
    - "Extraction Loop"
    - "output"
    - "output.count"
    - "output.pipelineReturnValue"
    - "output.value"
correct_mapping:
    blank_1: "Lookup Schema and Tables"
    blank_2: "output.value"
---
@activity('{blank_1}').
{blank_2}
