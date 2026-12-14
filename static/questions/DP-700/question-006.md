---
question: |
    You have a Fabric workspace that contains a warehouse named DW1. DW1 contains the following tables and columns.

    | Table name | Column name | Description |
    | :--- | :--- | :--- |
    | SalesOrderDetail | ProductID | Contains the product ID of the ordered product |
    | SalesOrderDetail | ModifiedDate | Contains the date of an order |
    | SalesOrderDetail | OrderQty | Contains the order quantity |
    | Product | ProductID | Contains the unique ID of a product |
    | Product | Name | Contains a product name |

    You need to create an output that presents the summarized values of all the order quantities by year and product. The results must include a summary of the order quantities at the year level for all the products.
    How should you complete the code? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.
question_type: "drag_drop"
code_lang: "SQL"
values_pool:
    - "SELECT CAST"
    - "SELECT CONVERT"
    - "SELECT YEAR"
    - "CUBE(YEAR(SO.ModifiedDate), P.Name)"
    - "GROUPING SETS ((YEAR(SO.ModifiedDate), P.Name), (YEAR(SO.ModifiedDate)))"
    - "ROLLUP(YEAR(SO.ModifiedDate), P.Name)"
correct_mapping:
    blank_1: "SELECT YEAR"
    blank_2: "GROUPING SETS ((YEAR(SO.ModifiedDate), P.Name), (YEAR(SO.ModifiedDate)))"
---
{blank_1}(SO.ModifiedDate) AS OrderDate
    , P.Name AS ProductName
    , SUM(SO.OrderQty) AS OrderQty
FROM [dbo].[SalesOrderDetail] SO
INNER JOIN [dbo].[Product] P
    ON P.ProductID = SO.ProductID
GROUP BY
{blank_2}
ORDER BY OrderDate