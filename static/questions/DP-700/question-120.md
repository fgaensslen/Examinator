---
question: "You have two Fabric workspaces named Workspace1 and Workspace2. Workspace1 is assigned to a Fabric capacity that contains a KQL database named DB1. Workspace2 contains a lakehouse named Lakehouse1. Lakehouse1 contains a Delta table named Table1 that is updated every few minutes.

You need to ensure that you can query Table1 from DB1. The solution must ensure that the queries have access to near-real-time (NRT) data.

What should you create?"
---

- [ ] A. in Workspace2, an eventstream to stream Table1 changes into DB1
- [ ] B. a data pipeline to copy Table1 into a lakehouse in Workspace1
- [ ] C. in the Files folder of Lakehouse1, a OneLake shortcut to Table1
- [x] D. in DB1, a OneLake shortcut to Table1