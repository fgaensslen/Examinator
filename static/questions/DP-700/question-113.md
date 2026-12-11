---
question: "You have a Fabric workspace named Workspace1 that contains three notebooks named notebook_01, notebook_02, and notebook_03.

You are building a new notebook in Workspace1 that will contain the following Directed Acyclic Graph (DAG) definition.




You need to modify the DAG definition to meet the following requirements:

• Ensure that notebook_01 and notebook_02 run in parallel.
• Ensure that notebook_02 only runs after the execution of notebook_03 is complete.

How should you modify the DAG definition?"
---

- [ ] A. Create a second DAG definition. Move notebook_03 and notebook_02 to the new DAG definition.
- [ ] B. Move the notebook_03 declaration to the top of the DAG definition. Add a concurrency to notebook_02 and notebook_01.
- [x] C. Create two stages in the DAG definition. Add notebook_03 to the first stage. Add notebook_01 and notebook_02 to the second stage.
- [ ] D. Move the declaration of notebook_03 to the top of the DAG definition. Add a new stage that contains notebook_01 and notebook_02.