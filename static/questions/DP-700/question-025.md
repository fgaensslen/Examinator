---
question: |
    You have two Fabric workspaces named Workspace1 and Workspace2.
    You have a Fabric deployment pipeline named deployPipeline1 that deploys items from Workspace1 to Workspace2. DeployPipeline1 contains all the items in Workspace1.
    You recently modified the items in Workspace1.
    
    The workspaces currently contain the items shown in the following table.

    | Workspace | Items |
    | :--- | :--- |
    | Workspace1 | Model1<br>Notebook1<br>Report1<br>Lakehouse1<br>Pipeline1 |
    | Workspace2 | Model1<br>Notebook2<br>Report1<br>Lakehouse2 |

    Items in Workspace1 that have the same name as items in Workspace2 are currently paired.
    You need to ensure that the items in Workspace1 overwrite the corresponding items in Workspace2. The solution must minimize effort.
    
    What should you do?
---

- [ ] Delete all the items in Workspace2, and then run deployPipeline1.
- [ ] Rename each item in Workspace2 to have the same name as the items in Workspace1.
- [ ] Back up the items in Workspace2, and then run deployPipeline1.
- [x] Run deployPipeline1 without modifying the items in Workspace2.