---
question: |
    The data analysts must only have read access to the Delta tables in the gold layer.

    The data analysts must NOT have access to the data in the bronze and silver layers.

    The data engineers must be able to commit changes to source control in WorkspaceA.

    You need to ensure that the data analysts can access the gold layer lakehouse.

    What should you do?
---

- [ ] Add the DataAnalyst group to the Viewer role for WorkspaceA.
- [ ] Share the lakehouse with the DataAnalysts group and grant the Build reports on the default semantic model permission.
- [x] Share the lakehouse with the DataAnalysts group and grant the Read all SQL Endpoint data permission.
- [ ] Share the lakehouse with the DataAnalysts group and grant the Read all Apache Spark permission.