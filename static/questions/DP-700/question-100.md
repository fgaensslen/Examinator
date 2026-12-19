---
question: |
    You have a Fabric workspace that contains an eventhouse named Eventhouse1.

    In Eventhouse1, you plan to create a table named DeviceStreamData in a KQL database. The table will contain data based on the following sample.

    | Timestamp | DeviceId | StreamData |
    | :--- | :--- | :--- |
    | 2024-05-18 12:45:17.165240 | 81416f30-60a2-4e75-9b19-2a84ea059735 | `{"index":0,"eventId":"719afca0-be30-4559-bb5e-59feade642f6","isActive":false,"latitude":5.390012,"longitude":-40.100235,"tags":["tempor"]}` |
    | 2024-05-18 12:45:21.76423 | bb66de1e-02aa-4e17-8c8a-116cd4d58d52 | `{"index":0,"eventId":"782222b2-fbc0-43c0-82d6-ecd49a99dbf5","isActive":true,"latitude":-56.153786,"longitude":130.870907,"tags":["adipisicing"]}` |
    | 2024-05-18 12:45:23.98642 | 717bfe7d-0e5d-498f-9f21-e60aaf258056 | `{"index":0,"eventId":"d5738286-0da4-41f8-8e5f-f75e209310e9","isActive":true,"latitude":-21.39289,"longitude":123.950442,"tags":["ad"]}` |
    | 2024-05-18 12:45:25.58523 | 1a390071-4faf-4df5-a479-2238d840017f | `{"index":0,"eventId":"9572e141-8692-4d16-89e8-002f9b7e22b6","isActive":true,"latitude":-84.926214,"longitude":-11.499007,"tags":["ex"]}` |
    | 2024-05-18 12:45:27.43343 | 2f0ba7d8-6dff-4081-bf7f-d0da9d4c3260 | `{"index":0,"eventId":"98a42b87-ce84-4bb2-99f0-4fb5c75ff63f","isActive":true,"latitude":49.909139,"longitude":-177.505775,"tags":["laboris"]}` |

    You need to use a KQL query to develop the solution for Eventhouse1.


    Which three code segments should you run in sequence? To answer, move the appropriate code segments from the list of code segments to the answer area and arrange them in the correct order.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "StreamData:long"
    - ".create table EventStreamData ("
    - "StreamData:dynamic )"
    - ".create function EventStreamData ("
    - "TimeStamp:datetime, DeviceId:string"
correct_mapping:
    blank_1: ".create table EventStreamData ("
    blank_2: "TimeStamp:datetime, DeviceId:string"
    blank_3: "StreamData:dynamic )"
---
1. Action:
{blank_1}
2. Action:
{blank_2}
3. Action:
{blank_3}
