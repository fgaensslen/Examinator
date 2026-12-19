---
question: |
    You have an Azure subscription that contains a blob storage account named sa1. sa1 contains two files named File1.csv and File2.csv.
    You have a Fabric tenant that contains the items shown in the following table.

    | Name | Description |
    | :--- | :--- |
    | Workspace1 | Fabric workspace |
    | Pipeline1 | Data pipeline in Workspace1 |
    | flh1 | Lakehouse in Workspace1 |


    You need to configure Pipeline1 to perform the following actions:

    - At 2 PM each day, process File1.csv and load the file into flh1.
    - At 5 PM each day, process File2.csv and load the file into flh1.

    The solution must minimize development effort.
    
    What should you use?
---
- [ ] a data pipeline trigger
- [x] a data pipeline schedule
- [ ] a job definition
- [ ] an activator
