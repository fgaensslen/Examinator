---
question: "You have a Fabric workspace that contains a lakehouse named Lakehouse1.

You plan to create a data pipeline named Pipeline1 to ingest data into Lakehouse1. You will use a parameter named param1 to pass an external value into Pipeline1. The param1 parameter has a data type of int.

You need to ensure that the pipeline expression returns param1 as an int value.

How should you specify the parameter value?"
---

- [x] A. "@pipeline().parameters.param1"
- [ ] B. "@{pipeline().parameters.param1}"
- [ ] C. "@{pipeline().parameters.[param1]}"
- [ ] D. "@@{pipeline().parameters.param1}"