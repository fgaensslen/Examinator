---
question: |
    You have a Fabric workspace that contains 10 pipelines named Pipeline1 through Pipeline10. The pipelines load, transform, and publish data to a lakehouse named Lakehouse1.

    Each pipeline takes 30 minutes to run. The pipelines run in numerical sequence based on their name. The pipeline process must start every eight hours.

    You need to configure orchestration to minimize the number of pipeline runs and scheduling activities, while ensuring that all the pipelines run in the correct order. The solution must minimize administrative effort.
    
    What should you do?
---
- [ ] Schedule Pipeline1 to run every eight hours and add a trigger dependency so that each subsequent pipeline starts when the previous one completes successfully.
- [x] Create a master pipeline that runs every eight hours and uses an Execute Pipeline activity to call the other pipelines sequentially.
- [ ] Configure a time-based schedule to run each pipeline independently every eight hours.
- [ ] Add an event-based trigger to each pipeline so that the pipeline starts when a new dataset is written to Lakehouse1.
