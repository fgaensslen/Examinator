---
question: |
    You have a Fabric lakehouse that contains a table named Table1. Table1 stores data in the following format.

    | OrderNumber | OrderDate | CustomerName | Email |
    | :---: | :--- | :--- | :--- |
    | 872341 | 2025-03-28 | Dennis Awkland | dennis.awkland@fabric.io |
    | 872342 | 2025-03-28 | Ben Hoffmann | ben.hoffmann@fabric.io |
    | 872343 | 2025-03-28 | Linda Andersen | linda.andersen@fabric.io |
    | 872344 | 2025-03-28 | Karim Betak | karim.betak@fabric.io |
    | 872345 | 2025-03-28 | Louis Benton | louis.benton@fabric.io |

    You have a notebook that contains the following code segment.

    ```python
    01 df = df.withColumn("CustomerName", when((col("CustomerName").isNull()), lit("Unknown")).otherwise(col("CustomerName")))
    02 df = df.withColumn("FirstName", split(col("Email"), "@").getitem(1))
    03 df = df.dropDuplicates(["OrderDate"]).select(col("OrderDate"), year("OrderDate").alias("Year"), ("CustomerName"), ("Username"))
    04 display(df.head(10))
    ```

    For each of the following statements, select Yes if the statement is true. Otherwise, select No.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Yes"
    - "No"
correct_mapping:
    blank_1: "No"
    blank_2: "No"
    blank_3: "Yes"
---
Line 01 will replace all null and empty values in the CustomerName column with the Unknown value:
{blank_1}

Line 02 will extract the value before the first period and generate a new column named FirstName:
{blank_2}

Line 03 will extract the year value from the OrderDate column and name the column as Year:
{blank_3}
