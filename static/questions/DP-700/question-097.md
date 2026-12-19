---
question: |
    You are implementing a medallion architecture in a Fabric lakehouse.
    You plan to create a dimension table that will contain the following columns:

    - ID
    - CustomerCode
    - CustomerName
    - CustomerAddress
    - CustomerLocation
    - ValidFrom
    - ValidTo

    You need to ensure that the table supports the analysis of historical sales data by customer location at the time of each sale.

    Which type of slowly changing dimension (SCD) should you use?
---
- [x] Type 2
- [ ] Type 0
- [ ] Type 1
- [ ] Type 3
