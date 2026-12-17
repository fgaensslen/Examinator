---
question: |
    You are building a data loading pattern for Fabric notebook workloads.

    You have the following code segment:

    ```python
    def loading_pattern_sample(df_source):
        try:
            deltaTable = DeltaTable.forName(spark, target_table)
        except Exception:
            try:
                df_source.write.format('delta').mode('overwrite').saveAsTable(f"{target_table}")
            except Exception as e:
                print(f':Load for table {target_table} failed with error: {str(e)}')
                raise
            return

        try:
            change_detection_columns = [col for col in df_source.columns if col not in candidate_key]
            match_condition = ' AND '.join([f'target.{col} = source.{col}' for col in candidate_key])
            update_condition = ' OR '.join([f'target.{col} != source.{col}' for col in change_detection_columns])
            update_expr = {col: f'source.{col}' for col in change_detection_columns}

            merge_operation = deltaTable.alias('target').merge(
                source=df_source.alias('source'),
                condition=match_condition
            ).whenMatchedUpdate(
                condition=update_condition,
                set=update_expr
            ).whenNotMatchedInsertAll()

            merge_operation.execute()
        except Exception as e:
            print(f'Insert operation for table {target_table} failed with error: {str(e)}')
        return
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
The target table will always be overwritten:
{blank_1}

The merge operation will always run:
{blank_2}

The loading pattern supports both full and incremental loading requirements:
{blank_3}
