---
question: |
    You have a Fabric workspace.

    You are debugging a statement and discover the following issues:

    - Sometimes, the statement fails to return all the expected rows.
    - The PurchaseDate output column is NOT in the expected format of mmm dd, yy.

    You need to resolve the issues. The solution must ensure that the data types of the results are retained. The results can contain blank cells.


    How should you complete the statement? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "SQL"
values_pool:
    - "convert(varchar(20), item_name)"
    - "convert(varchar(max), item_name)"
    - "try_cast(item_name as varchar(20))"
    - "convert(varchar, purchase_date, 7)"
    - "convert(varchar, purchase_date, 109)"
    - "convert(varchar, purchase_date, 112)"
correct_mapping:
    blank_1: "try_cast(item_name as varchar(20))"
    blank_2: "convert(varchar, purchase_date, 7)"
---
SELECT
    item_id as ItemId,
    {blank_1} as ItemName,
    item_description as ItemDescription,
    {blank_2} as PurchaseDate
FROM
    Table1
WHERE
    item_type = @itemtype_parameter
