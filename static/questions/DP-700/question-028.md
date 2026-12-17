---
question: |
    You have a Fabric workspace that contains a lakehouse and a notebook named Notebook1. Notebook1 reads data into a DataFrame from a table named Table1 and applies transformation logic. The data from the DataFrame is then written to a new Delta table named Table2 by using a merge operation.
    You need to consolidate the underlying Parquet files in Table1.
    
    Which command should you run?
---

- [ ] VACUUM
- [ ] BROADCAST
- [x] OPTIMIZE
- [ ] CACHE