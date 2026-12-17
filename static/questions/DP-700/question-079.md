---
question: |
    You have an Azure event hub. Each event contains the following fields:

    - BikepointID
    - Street
    - Neighbourhood
    - Latitude
    - Longitude
    - No_Bikes
    - No_Empty_Docks

    You need to ingest the events. The solution must only retain events that have a Neighbourhood value of Chelsea, and then store the retained events in a Fabric lakehouse.


    What should you use?
---

- [ ] a KQL queryset
- [x] an eventstream
- [ ] a streaming dataset
- [ ] Apache Spark Structured Streaming