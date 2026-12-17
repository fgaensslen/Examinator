---
question: |
    You have a Google Cloud Storage (GCS) container named storage1 that contains the files shown in the following table.

    | Name | Size | Description |
    | :--- | :--- | :--- |
    | ProductFile | 50 MB |
    | TripsFile | 3 GB | Contains one month of taxi trip data |
    | StoreFile | 25 MB | Contains a list of store addresses |

    You have a Fabric workspace named Workspace1 that has the cache for shortcuts enabled. Workspace1 contains a lakehouse named Lakehouse1. Lakehouse1 has the shortcuts shown in the following table.

    | Name | Source | Last accessed |
    | :--- | :--- | :--- |
    | Products | ProductFile | 12 hours ago |
    | Stores | StoreFile | 4 hours ago |
    | Trips | TripsFile | 48 hours ago |

    You need to read data from all the shortcuts.
    Which shortcuts will retrieve data from the cache?
---

- [ ] Stores only
- [ ] Products only
- [x] Stores and Products only
- [ ] Products, Stores, and Trips
- [ ] Trips only