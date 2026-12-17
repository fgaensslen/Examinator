---
question: |
    You have a Fabric F32 capacity that contains a workspace. The workspace contains a warehouse named DW1 that is modelled by using MD5 hash surrogate keys.
    
    DW1 contains a single fact table that has grown from 200 million rows to 500 million rows during the past year.
    
    You have Microsoft Power BI reports that are based on Direct Lake. The reports show year-over-year values.
    
    Users report that the performance of some of the reports has degraded over time and some visuals show errors.
    
    You need to resolve the performance issues. The solution must meet the following requirements:

    - Provide the best query performance.
    - Minimize operational costs.

    Which should you do?
---
- [ ] Create views.
- [ ] Modify the surrogate keys to use a different data type.
- [ ] Change the MD5 hash to SHA256.
- [x] Increase the capacity.
- [ ] Disable V-Order on the warehouse.
