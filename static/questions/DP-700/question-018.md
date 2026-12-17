---
question: |
    You have an Azure Data Lake Storage Gen2 account named storage1 and an Amazon S3 bucket named storage2.
    You have the Delta Parquet files shown in the following table.

    | Name | Stored in | Size | Description |
    | :--- | :--- | :--- | :--- |
    | ProductFile | storage1 | 50 MB | Contains a list of products and their details |
    | TripsFile | storage2 | 3 GB | Contains one month of taxi trip data |
    | StoreFile | storage1 | 25 MB | Contains a list of store addresses |

    You have a Fabric workspace named Workspace1 that has the cache for shortcuts enabled. Workspace1 contains a lakehouse named Lakehouse1. Lakehouse1 has the following shortcuts:

    - A shortcut to ProductFile aliased as Products
    - A shortcut to StoreFile aliased as Stores
    - A shortcut to TripsFile aliased as Trips

    The data from which shortcuts will be retrieved from the cache?
---

- [ ] Trips and Stores only
- [ ] Products and Store only
- [x] Stores only
- [ ] Products only
- [ ] Products, Stores, and Trips