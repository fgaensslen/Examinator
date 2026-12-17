---
question: |
    You have a Fabric workspace that contains a warehouse named Warehouse1. Warehouse1 contains a table named DimCustomers. DimCustomers contains the following columns:

    - CustomerName
    - CustomerID
    - BirthDate
    - EmailAddress

    You need to configure security to meet the following requirements:

    - BirthDate in DimCustomer must be masked and display 1900-01-01.
    - EmailAddress in DimCustomer must be masked and display only the first leading character and the last five characters.

    How should you complete the statement? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "SQL"
values_pool:
    - "default()"
    - "partial(1900-01-01)"
    - "random(1900-01-01, 1900-01-01)"
    - "email()"
    - "partial(1,\"@\",5)"
    - "random(1,\"@\",5)"
correct_mapping:
    blank_1: "default()"
    blank_2: "partial(1,\"@\",5)"
---
ALTER TABLE DimCustomer
ALTER COLUMN BirthDate
ADD MASKED WITH (FUNCTION = '{blank_1}')

ALTER TABLE DimCustomer
ALTER COLUMN EmailAddress
ADD MASKED WITH (FUNCTION = '{blank_2}')
