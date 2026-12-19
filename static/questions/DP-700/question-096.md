---
question: |
    You are building a data loading pattern by using a Fabric data pipeline. The source is an Azure SQL database that contains 25 tables. The destination is a lakehouse.

    In a warehouse, you create a control table named Control.Object as shown in the exhibit.

    | # | schema_name | table_name |
    | :---: | :--- | :--- |
    | 1 | Warehouse | ColdRoomTemperatures |
    | 2 | Warehouse | Colors |
    | 3 | Warehouse | PackageTypes |
    | 4 | Warehouse | StockGroups |
    | 5 | Warehouse | StockItems |
    | 6 | dbo | BuildVersion |
    | 7 | dbo | ErrorLog |
    | 8 | Application | SystemParameters |
    | 9 | Purchasing | PurchaseOrderLines |
    | 10 | Purchasing | PurchaseOrders |

    You need to build a data pipeline that will support the dynamic ingestion of the tables listed in the control table by using a single execution.

    Which three actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Add a ForEach activity to iterate over the list of tables and copy the source data to the lakehouse Delta table."
    - "Add a Get metadata activity to query a list of tables and copy the source data to the lakehouse Delta table."
    - "Add a Lookup activity to query the Control.Object table."
    - "Add an Until activity."
    - "Add a Copy data activity."
    - "Add a Copy data activity to iterate over the list of tables."
correct_mapping:
    blank_1: "Add a Lookup activity to query the Control.Object table."
    blank_2: "Add a ForEach activity to iterate over the list of tables and copy the source data to the lakehouse Delta table."
    blank_3: "Add a Copy data activity."
---
1. Action:
{blank_1}
2. Action:
{blank_2}
3. Action:
{blank_3}