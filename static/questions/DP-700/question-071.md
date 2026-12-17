---
question: |
    You have a Fabric data warehouse that contains the following tables.

    | Name | Type | Depends on |
    | :--- | :--- | :--- |
    | DimGeography | Dimension | None |
    | DimCustomer | Dimension | DimGeography |
    | DimVendor | Dimension | DimGeography |
    | DimProduct | Dimension | None |
    | FactSale | Fact | DimProduct, DimCustomer, DimVendor |
    | FactInventory | Fact | DimProduct, DimVendor |

    You need to refresh the tables by using an automated pipeline. The solution must ensure that table updates occur in the correct order to maintain referential integrity.


    Which two tables should you refresh first? Each correct answer presents part of the solution.

    NOTE: Each correct selection is worth one point.
---

- [x] DimGeography
- [ ] DimCustomer
- [x] DimProduct
- [ ] FactSale
- [ ] FactInventory