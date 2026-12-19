---
question: |
    You have a Fabric workspace that contains an eventhouse and a KQL database named Database1. Database1 has the following:

    - A table named Table1
    - A table named Table2
    - An update policy named Policy1

    Policy1 sends data from Table1 to Table2.

    The following is a sample of the data in Table2.

    | Timestamp (datetime) | DeviceId (guid) | StreamData (dynamic) |
    | :--- | :--- | :--- |
    | 2024-05-18 12:45:17.163240 | 81416f30-60a2-4e75-9b19-2a84ea059735 | `[{"index":0,"eventId":"719afca0-be30-4559-bb5e-59feade642f6"}]` |
    | 2024-05-18 12:45:21.764723 | bb66de1e-02aa-4e17-8c8a-116cd4d58d52 | `[{"index":0,"eventId":"782222b2-fbc0-43c0-82d6-ecd49a99dbf5"}]` |
    | 2024-05-18 12:45:23.986420 | 717bfe7d-0e5d-498f-9f21-e60aaf258056 | `[{"index":0,"eventId":"d5738286-0da4-41f8-8e5f-f75e209310e9"}]` |

    Recently, the following actions were performed on Table1:

    - An additional element named temperature was added to the StreamData column.
    - The data type of the Timestamp column was changed to date.
    - The data type of the DeviceId column was changed to string.

    You plan to load additional records to Table2.

    Which two records will load from Table1 to Table2? Each correct answer presents a complete solution.

    NOTE: Each correct selection is worth one point.

    | Option | Timestamp | DeviceId | StreamData |
    | :---: | :--- | :--- | :--- |
    | A | 2024-05-18 | 81416f30-60a2-4e75-9b19-2a84ea059735 | `[{"index":10,"eventId":"729afca2-be30-4559-bb5e-59feade642f3","temperature":32}]` |
    | B | 2024-05-21 | 81416f30-60a2-4e75-9b19-2a84ea059735 | `[{"index":0,"eventId":"719afca0-be30-4559-bb5e-59feade642f6","temperature":27}]` |
    | C | 2024-05-23 | 81416f3060a24e759b192a84ea05973532dhdyte3 | `[{"index":0,"eventId":"719afca0-be30-4559-bb5e-59feade642f6"}]` |
    | D | 2024-05-24 | 81416f30-60a2-4e75-9b19-2a84ea059735 | `[{"index":0,"eventId":"719afca0-be30-4559-bb5e-59feade642f6"}]` |
---
- [x] A
- [ ] B
- [ ] C
- [x] D
