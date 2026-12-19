---
question: |
    You have a Fabric workspace named Workspace1 that contains three notebooks named notebook_01, notebook_02, and notebook_03.
    
    You are building a new notebook in Workspace1 that will contain the following Directed Acyclic Graph (DAG) definition.

    ```python
    DAG = {
        "activities": [
            {
                "name": "run_notebook_1",
                "path": "notebook_01",
                "timeoutPerCellInSeconds": 100,
                "args": {"input_value": "999"},
                "retry": 1,
                "retryIntervalInSeconds": 30
            },
            {
                "name": "run_notebook_2",
                "path": "notebook_02",
                "timeoutPerCellInSeconds": 400,
                "args": {"input_value": "888"},
                "retry": 1,
                "retryIntervalInSeconds": 30
            },
            {
                "name": "run_notebook_3",
                "path": "notebook_03",
                "timeoutPerCellInSeconds": 600,
                "args": {
                    "input_value": "777",
                    "execute_before": "notebook_01",
                    "execute_before": "notebook_02"
                },
                "retry": 1,
                "retryIntervalInSeconds": 30
            }
        ],
        "timeoutInSeconds": 43200,
        "concurrency": 0
    }

    mssparkutils.notebook.runMultiple(DAG, {"displayDAGViaGraphviz": True})
    ```

    You need to modify the DAG definition to meet the following requirements:

    - Ensure that notebook_01 and notebook_02 run in parallel.
    - Ensure that notebook_02 only runs after the execution of notebook_03 is complete.


    How should you modify the DAG definition?
---
- [ ] Create a second DAG definition. Move notebook_03 and notebook_02 to the new DAG definition.
- [ ] Move the notebook_03 declaration to the top of the DAG definition. Add a concurrency to notebook_02 and notebook_01.
- [x] Create two stages in the DAG definition. Add notebook_03 to the first stage. Add notebook_01 and notebook_02 to the second stage.
- [ ] Move the declaration of notebook_03 to the top of the DAG definition. Add a new stage that contains notebook_01 and notebook_02.
