---
question: |
    You have a Fabric workspace that contains a warehouse named Warehouse1. Warehouse1 contains the following tables and columns.

    | Table name | Column name | Data type |
    | :--- | :--- | :--- |
    | Employee | EmployeeID | Int |
    | Employee | EmployeeName | Varchar(128) |
    | Employee | EmployeePosition | Varchar(64) |
    | Contract | EmployeeID | Int |
    | Contract | ContractType | Varchar(64) |
    | Contract | StartDate | Datetime2 |
    | Contract | EndDate | Datetime2 |

    You need to denormalize the tables and include the ContractType and StartDate columns in the Employee table. The solution must meet the following requirements:

    - Ensure that the StartDate column is of the date data type.
    - Ensure that all the rows from the Employee table are preserved and include any matching rows from the Contract table.
    - Ensure that the result set displays the total number of employees per contract type for all the contract types that have more than two employees.

    How should you complete the statement? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "SQL"
values_pool:
    - "CAST"
    - "CONVERT"
    - "REPLACE"
    - "SUBSTRING"
    - "CROSS JOIN"
    - "INNER JOIN"
    - "LEFT OUTER JOIN"
    - "RIGHT OUTER JOIN"
    - "CONTAINS"
    - "HAVING"
    - "LIMIT"
    - "WHERE"
correct_mapping:
    blank_1: "CAST"
    blank_2: "LEFT OUTER JOIN"
    blank_3: "HAVING"
---
WITH result AS (
    SELECT  e.EmployeeID, 
            e.EmployeeName,
            e.EmployeePosition,
            c.ContractType,
            {blank_1}(c.StartDate AS date) AS StartDate
    FROM Employee AS e
    {blank_2} Contract AS c ON e.EmployeeID = c.EmployeeID
)
SELECT  COUNT(DISTINCT EmployeeID) AS TotalEmployees,
        ContractType
FROM result
GROUP BY ContractType
{blank_3} COUNT(DISTINCT EmployeeID) > 2
