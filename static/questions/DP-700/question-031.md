---
question: |
    You have a Fabric workspace that contains a warehouse named Warehouse1.
    In Warehouse1, you create a table named DimCustomer by running the following statement.

    ```sql
    CREATE TABLE dbo.DimCustomer (
        Customerkey VARCHAR(255) NOT NULL,
        Name VARCHAR(255) NOT NULL,
        Email VARCHAR(255) NOT NULL
    );
    ```

    You need to set the Customerkey column as a primary key of the DimCustomer table.

    Which three code segments should you run in sequence?

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "DROP CONSTRAINT PK_DimCustomer"
    - "ADD CONSTRAINT PK_DimCustomer PRIMARY KEY NONCLUSTERED (Customerkey)"
    - "NOT ENFORCED"
    - "ALTER TABLE dbo.DimCustomer"
    - "ADD CONSTRAINT PK_DimCustomer PRIMARY KEY CLUSTERED (Customerkey)"
    - "ENFORCED"
correct_mapping:
    blank_1: "ALTER TABLE dbo.DimCustomer"
    blank_2: "ADD CONSTRAINT PK_DimCustomer PRIMARY KEY CLUSTERED (Customerkey)"
    blank_3: "NOT ENFORCED"
---
1. Action:
{blank_1}
2. Action:
{blank_2}
3. Action:
{blank_3}
