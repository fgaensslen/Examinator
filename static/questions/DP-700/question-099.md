---
question: |
    You have a table in a Fabric lakehouse that contains the following data.

    | SalesOrderNumber | OrderDate | CustomerName | Email |
    | :--- | :--- | :--- | :--- |
    | SO49172 | 2021-01-01 | Brian Howard | brian23@adventure-works.com |
    | SO49173 | 2021-01-01 | Linda Alvarez | linda19@adventure-works.com |
    | SO49174 | 2021-01-01 | Gina Hernandez | gina4@adventure-works.com |
    | SO49178 | 2021-01-01 | Beth Ruiz | beth4@adventure-works.com |
    | SO49179 | 2021-01-01 | Evan Ward | evan13@adventure-works.com |

    You have a notebook that contains the following code segment.

    ```python
    01 df = df.withColumn("CustomerName", when((col("CustomerName").isNull()) | (col("CustomerName")==""),lit("Unknown")).otherwise(col("CustomerName")))
    02 df = df.withColumn("Username",split(col("Email"), "@").getitem(1))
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
    blank_1: "Yes"
    blank_2: "No"
    blank_3: "No"
---
Line 01 will replace all the null and empty values in the CustomerName column with the Unknown value:
{blank_1}

Line 02 will extract the value before the @ character and generate a new column named Username:
{blank_2}

Line 03 will extract the year value from the OrderDate column and keep only the first occurrence for each year:
{blank_3}
