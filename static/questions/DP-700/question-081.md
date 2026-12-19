---
question: |
    You have a Fabric workspace that contains two lakehouses named Lakehouse1 and Lakehouse2. Lakehouse1 contains staging data in a Delta table named Orderlines. Lakehouse2 contains a Type 2 slowly changing dimension (SCD) dimension table named Dim_Customer.

    You need to build a query that will combine data from Orderlines and Dim_Customer to create a new fact table named Fact_Orders. The new table must meet the following requirements:

    - Enable the analysis of customer orders based on historical attributes.
    - Enable the analysis of customer orders based on the current attributes.

    How should you complete the statement? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "SQL"
values_pool:
    - "c.is_current = 1"
    - "o.OrderDate > c.valid_to_datetime"
    - "o.OrderDate >= c.valid_from_datetime t"
    - "o.OrderDate < c.valid_to_datetime"
    - "o.OrderDate <= c.valid_from_datetime t"
correct_mapping:
    blank_1: "o.OrderDate >= c.valid_from_datetime t"
    blank_2: "o.OrderDate < c.valid_to_datetime"
---
SELECT
    o.OrderLineID order_line_id
    ,o.OrderDate order_date
    ,c.customer_key
    ,c.customer_id
    ,Quantity order_quantity
    ,UnitPrice unit_price
    ,TaxRate tax_rate
FROM Lakehouse1.orderlines o
INNER JOIN Lakehouse2.dim_customer c
    ON o.customer_id = c.customer_id
AND {blank_1}
AND {blank_2}
