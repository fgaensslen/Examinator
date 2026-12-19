---
question: |
    You have a Fabric warehouse named DW1 that contains four staging tables named ProductCategory, ProductSubcategory, Product, and SalesOrder. ProductCategory, ProductSubcategory, and Product are used often in analytical queries.

    You need to implement a star schema for DW1. The solution must minimize development effort.


    Which design approach should you use? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Added to the model as individual tables"
    - "Denormalized by being added to the SalesOrder table"
    - "Denormalized into a single product dimension table"
    - "The product name and the date"
    - "The unique system-generated identifier"
    - "The product category name"
correct_mapping:
    blank_1: "Denormalized into a single product dimension table"
    blank_2: "The unique system-generated identifier"
---
ProductCategory, ProductSubcategory, and Product must be:
{blank_1}

The joining key must be:
{blank_2}
