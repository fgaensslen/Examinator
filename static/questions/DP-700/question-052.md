---
question: |
    You are building a Fabric notebook named MasterNotebook1 in a workspace. MasterNotebook1 contains the following code.

    ```python
    DAG = {
        "activities": [
            {
                "name": "execute_notebook_1",
                "path": "notebook_01",
                "timeoutPerCellInSeconds": 600,
                "args": {
                    "input_value": "999"
                },
                "retry": 1,
                "retryIntervalInSeconds": 30
            },
            {
                "name": "execute_notebook_2",
                "path": "notebook_02",
                "timeoutPerCellInSeconds": 400,
                "args": {
                    "input_value": "888"
                },
                "retry": 1,
                "retryIntervalInSeconds": 30
            },
            {
                "name": "execute_notebook_3",
                "path": "notebook_03",
                "timeoutPerCellInSeconds": 600,
                "args": {
                    "input_value": "777"
                },
                "retry": 1,
                "retryIntervalInSeconds": 30
            },
            {
                "name": "execute_notebook_3",
                "path": "notebook_03",
                "timeoutPerCellInSeconds": 600,
                "args": {
                    "input_value": "777"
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

    You need to ensure that the notebooks are executed in the following sequence:

    1. Notebook_03
    2. Notebook_01
    3. Notebook_02


    Which two actions should you perform? Each correct answer presents part of the solution.

    NOTE: Each correct selection is worth one point.
---

- [ ] Move the declaration of Notebook_02 to the bottom of the Directed Acyclic Graph (DAG) definition.
- [ ] Add dependencies to the execution of Notebook_03.
- [ ] Split the Directed Acyclic Graph (DAG) definition into three separate definitions.
- [x] Add dependencies to the execution of Notebook_02.
- [ ] Change the concurrency to 3.
- [x] Move the declaration of Notebook_03 to the top of the Directed Acyclic Graph (DAG) definition.