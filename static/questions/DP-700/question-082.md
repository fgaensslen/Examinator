---
question: |
    You have a Fabric workspace that contains a lakehouse named Lakehouse1.
    In an external data source, you have data files that are 500 GB each. A new file is added every day.
    You need to ingest the data into Lakehouse1 without applying any transformations. The solution must meet the following requirements:

    - Trigger the process when a new file is added.
    - Provide the highest throughput.

    Which type of item should you use to ingest the data?
---
- [ ] Eventstream
- [ ] Dataflow Gen2
- [ ] Streaming dataset
- [x] Data pipeline
