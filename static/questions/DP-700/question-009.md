---
question: |
    You have a Fabric workspace named Workspace1 that contains a lakehouse named Lakehouse1. Lakehouse1 contains the following tables:

    - Orders
    - Customer
    - Employee

    The Employee table contains Personally Identifiable Information (PII).
    A data engineer is building a workflow that requires writing data to the Customer table, however, the user does NOT have the elevated permissions required to view the contents of the Employee table.
    You need to ensure that the data engineer can write data to the Customer table without reading data from the Employee table.
    Which three actions should you perform? Each correct answer presents part of the solution.

    NOTE: Each correct selection is worth one point.
---

- [ ] Share Lakehouse1 with the data engineer.
- [ ] Assign the data engineer the Contributor role for Workspace2.
- [ ] Assign the data engineer the Viewer role for Workspace2.
- [x] Assign the data engineer the Contributor role for Workspace1.
- [x] Migrate the Employee table from Lakehouse1 to Lakehouse2.
- [x] Create a new workspace named Workspace2 that contains a new lakehouse named Lakehouse2.
- [ ] Assign the data engineer the Viewer role for Workspace1.