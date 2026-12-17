---
question: |
    You need to create the product dimension.
    How should you complete the Apache Spark SQL code?

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "SQL"
values_pool:
    - "FULL JOIN"
    - "INNER JOIN"
    - "LEFT ANTI JOIN"
    - "LEFT OUTER JOIN"
    - "RIGHT OUTER JOIN"
    - "CategoryID = 1;"
    - "CategoryName is not null;"
    - "IsActive = 1;"
    - "IsActive is not null;"
    - "ProductNumber is not null;"
    - "SubCategoryID = 1;"
    - "SubCategoryName is not null;"
correct_mapping:
    blank_1: "INNER JOIN"
    blank_2: "INNER JOIN"
    blank_3: "IsActive = 1;"
---
SELECT ProductID, ProductNumber, ProductName, ModelName, SubCategoryName, CategoryName
FROM ContosoLake.Products p
{blank_1} ContosoLake.ProductSubCategories s ON p.SubCategoryID = s.SubCategoryID
{blank_2} ContosoLake.ProductCategories c ON c.CategoryID = s.CategoryID
WHERE {blank_3}
