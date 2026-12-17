---
question: |
    You have a Fabric workspace that contains a lakehouse named Lakehouse1.
    
    You plan to create a data pipeline named Pipeline1 to ingest data into Lakehouse1. You will use a parameter named param1 to pass an external value into Pipeline1. The param1 parameter has a data type of int.
    
    You need to ensure that the pipeline expression returns param1 as an int value.

    How should you specify the parameter value?
---
- [x] "@pipeline().parameters.param1"
- [ ] "@{pipeline().parameters.param1}"
- [ ] "@{pipeline().parameters.[param1]}"
- [ ] "@@{pipeline().parameters.param1}"
