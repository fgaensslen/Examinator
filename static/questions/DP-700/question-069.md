---
question: |
    You have a Fabric warehouse named Warehouse1 that contains a table named Table1. Table1 contains the following columns that store string values:

    - FirstName
    - Phone
    - Email

    You have two Microsoft Entra security groups named Group1 and Group2. The members of both groups can query Table1 and see full values for FirstName, Phone, and Email.

    You need to configure Table1 to meet the following requirements:

    - The members of Group1 must see masked values for Phone, showing only the last three characters of each phone number.
    - The Group1 members must see unmasked values for FirstName.
    - The members of Group2 must see unmasked values for all the columns.
    - The solution must use Fabric warehouse-supported permissions and T-SQL.

    What should you configure? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "default()"
    - "email()"
    - "random()"
    - "partial()"
    - "ALTER ANY MASK"
    - "SELECT on Table1"
    - "UNMASK at the database scope"
    - "UNMASK on Table1(FirstName)"
correct_mapping:
    blank_1: "partial()"
    blank_2: "UNMASK at the database scope"
---
Masking function for Table1:
{blank_1}
Permission to allow Group2 to see unmasked values for all the columns:
{blank_2}