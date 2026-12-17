---
question: |
    You have two Fabric notebooks named Load_Salesperson and Load_Orders that read data from Parquet files in a lakehouse. Load_Salesperson writes to a Delta table named dim_salesperson. Load_Orders writes to a Delta table named fact_orders and is dependent on the successful execution of Load_Salesperson.

    You need to implement a pattern to dynamically execute Load_Salesperson and Load_Orders in the appropriate order by using a notebook.

    How should you complete the code? To answer, drag the appropriate values to the correct targets. Each value may be used once, more than once, or not at all. You may need to drag the split bar between panes or scroll to view content.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "JSON"
values_pool:
    - "activities"
    - "broadcast"
    - "dependencies"
    - "execute"
    - "notebooks"
    - "runMultiple"
correct_mapping:
    blank_1: "activities"
    blank_2: "dependencies"
    blank_3: "runMultiple"
---
DAG = {
    "{blank_1}": [
        {
            "name": "Load_Salesperson",
            "path": "Load_Salesperson",
            "timeoutPerCellInSeconds": 300
        },
        {
            "name": "Load_Orders",
            "path": "Load_Orders",
            "timeoutPerCellInSeconds": 600,
            "{blank_2}": ["Load_Salesperson"]
        }
    ],
    "timeoutInSeconds": 43200
}

mssparkutils.notebook.{blank_3}(DAG)
