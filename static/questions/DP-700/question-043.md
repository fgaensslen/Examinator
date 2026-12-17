---
question: |
    You have a Fabric workspace named Workspace1 that contains a warehouse named Warehouse2.

    A team of data analysts has Viewer role access to Workspace1.

    You create a table by running the following statement.

    ```sql
    CREATE TABLE [Warehouse2].[dbo].[CreditCard]
    (
        CreditCard varchar(20) NOT NULL,
        ,CreditCardType varchar(10) NOT NULL
    )
    GO
    ```

    You need to ensure that the team can view only the first two characters and the last four characters of the CreditCard attribute.

    How should you complete the statement? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "SQL"
values_pool:
    - "ALTER"
    - "CREATE"
    - "DEFAULT"
    - "DROP"
    - "EMAIL"
    - "PARTIAL"
    - "REPLACE"
    - "UPDATE"
correct_mapping:
    blank_1: "ALTER"
    blank_2: "ALTER"
    blank_3: "PARTIAL"
---
{blank_1} TABLE dbo.CreditCard
{blank_2} COLUMN [CreditCard]
ADD MASKED
WITH (FUNCTION = '{blank_3}(2,"XXXX",4)')