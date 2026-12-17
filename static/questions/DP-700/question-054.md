---
question: |
    You have a Fabric workspace that contains a warehouse named Warehouse1. Warehouse1 contains a table named Customer. Customer contains the following data.

    | CustomerID | FirstName | LastName | Phone | CreditCard |
    | :---: | :--- | :--- | :--- | :--- |
    | 1 | John | Doe | 555-123-4567 | 1234567812345670 |
    | 2 | Jane | Smith | 555-987-6543 | 8765432187654320 |
    | 3 | Michael | Johnson | 555-555-5555 | 1234987654321230 |
    | 4 | Emily | Davis | 555-222-3333 | 4321123456789870 |
    | 5 | David | Brown | 555-444-5555 | 5678123498761230 |

    You have an internal Microsoft Entra user named User1 that has an email address of user1@contoso.com.

    You need to provide User1 with access to the Customer table. The solution must prevent User1 from accessing the CreditCard column.

    How should you complete the statement? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "SQL"
values_pool:
    - "ALTER"
    - "EXECUTE"
    - "READ"
    - "SELECT"
    - "VIEW"
    - "User1"
    - "[User1]"
    - "[user1@contoso.com]"
correct_mapping:
    blank_1: "SELECT"
    blank_2: "[user1@contoso.com]"
---
GRANT {blank_1} ON Customers(CustomerID, FirstName, LastName, Phone)
TO {blank_2}
