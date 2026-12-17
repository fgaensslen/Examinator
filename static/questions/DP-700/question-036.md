---
question: |
    You have a Fabric eventstream that loads data into a table named Bike_Location in a KQL database. The table contains the following columns:

    - BikepointID
    - Street
    - Neighbourhood
    - No_Bikes
    - No_Empty_Docks
    - Timestamp

    You need to apply transformation and filter logic to prepare the data for consumption. The solution must return data for a neighbourhood named Sands End when No_Bikes is at least 15. The results must be ordered by No_Bikes in ascending order.

    Solution: You use the following code segment:

    ```sql
    SELECT BikepointID, Street, Neighbourhood, No_Bikes, No_Empty_Docks, Timestamp
    FROM bike_location
    WHERE neighbourhood = 'Sands End'
    AND no_bikes >= 15
    ORDER BY no_bikes
    ```

    Does this meet the goal?
---

- [ ] Yes
- [x] No