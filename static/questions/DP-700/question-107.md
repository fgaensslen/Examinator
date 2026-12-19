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

    Data retention in case of failure is required to be two days.
    
    What should you use?
---
- [x] an eventstream
- [ ] Apache Spark Structured Streaming
- [ ] a streaming dataset
- [ ] a KQL queryset
