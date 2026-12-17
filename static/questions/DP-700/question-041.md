---
question: |
    You have an Azure key vault named KeyVault1 that contains secrets.

    You have a Fabric workspace named Workspace1. Workspace contains a notebook named Notebook1 that performs the following tasks:

    - Loads stage data to the target tables in a lakehouse
    - Triggers the refresh of a semantic model

    You plan to add functionality to Notebook1 that will use the Fabric API to monitor the semantic model refreshes.

    You need to retrieve the registered application ID and secret from KeyVault1 to generate the authentication token.

    Solution: You use the following code segment:

    Use notebookutils.credentials.getSecret and specify the key vault URL and the name of the linked service.

    Does this meet the goal?
---
- [ ] Yes
- [x] No
