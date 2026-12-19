---
question: |
    You have a KQL database that contains two tables named Stream and Reference. Stream contains streaming data in the following format.

    | Column name | Data type |
    | :--- | :--- |
    | Timestamp | Datetime |
    | GeoLocation | Dynamic |
    | Temperature | Decimal |
    | DeviceId | Int |

    Reference contains reference data in the following format.

    | Column name | Data type |
    | :--- | :--- |
    | DeviceId | Int |
    | DeviceName | String |

    Both tables contain millions of rows.

    You have the following KQL queryset.

    ```kql
    01 Stream
    02 | extend lat = todouble(GeoLocation.Latitude), long = todouble(GeoLocation.Longitude)
    03 | join kind=inner Reference on DeviceId
    04 | project Timestamp, lat, long, Temperature, DeviceName
    05 | filter Temperature > 10
    06 | render scatterchart with (Kind = map)
    ```

    You need to reduce how long it takes to run the KQL queryset.
    
    Solution: You add the make_list() function to the output columns.

    Does this meet the goal?
---
- [ ] Yes
- [x] No
