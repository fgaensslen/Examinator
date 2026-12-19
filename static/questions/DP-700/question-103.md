---
question: |
    You have an Azure SQL database named DB1.

    In a Fabric workspace, you deploy an eventstream named EventStreamDB1 to stream record changes from DB1 into a lakehouse.

    You discover that events are NOT being propagated to EventStreamDB1.

    You need to ensure that the events are propagated to EventStreamDB1.
    
    What should you do?
---
- [ ] Create a read-only replica of DB1.
- [ ] Create an Azure Stream Analytics job.
- [ ] Enable Extended Events for DB1.
- [x] Enable change data capture (CDC) for DB1.
