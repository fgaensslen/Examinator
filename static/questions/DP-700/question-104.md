---
question: |
    You have a KQL database that contains a table named Readings.

    You need to build a KQL query to compare the MeterReading value of each row to the previous row based on the Timestamp value.

    A sample of the expected output is shown in the following table.

    | City | Area | MeterReading | Timestamp | PrevMeterReading | PrevTimestamp |
    | :--- | :--- | :---: | :--- | :---: | :--- |
    | Kansas | Area1 | 1500 | 2024-07-30 10:00:00 | | |
    | Kansas | Area2 | 1520 | 2024-07-30 11:00:00 | 1500 | 2024-07-30 10:00:00 |
    | Kansas | Area1 | 1550 | 2024-07-30 12:00:00 | 1520 | 2024-07-30 11:00:00 |
    | Kansas | Area2 | 1580 | 2024-07-30 13:00:00 | 1550 | 2024-07-30 12:00:00 |

    How should you complete the query?

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "KQL"
values_pool:
    - "evaluate"
    - "lookup"
    - "take"
    - "sort"
    - "extend"
    - "project"
    - "summarize"
correct_mapping:
    blank_1: "sort"
    blank_2: "extend"
    blank_3: "project"
---
Readings
| filter City == "Kansas"
| {blank_1} by Timestamp
| {blank_2} PrevMeterReading = prev(MeterReading),
    PrevTimestamp = prev(Timestamp)
| {blank_3} City, Area, MeterReading, Timestamp, PrevMeterReading, PrevTimestamp
