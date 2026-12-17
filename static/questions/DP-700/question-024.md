---
question: |
    You have three users named User1, User2, and User3.
    You have the Fabric workspaces shown in the following table.

    | Name | Workspace admin |
    | :--- | :--- |
    | Workspace1 | User1 |
    | Workspace2 | User2 |

    You have a security group named Group1 that contains User1 and User3.
    The Fabric admin creates the domains shown in the following table.

    | Name | Domain admin |
    | :--- | :--- |
    | Domain1 | User1 |
    | Domain2 | User2 |

    User1 creates a new workspace named Workspace3.
    You add Group1 to the default domain of Domain1.
    For each of the following statements, select Yes if the statement is true. Otherwise, select No.
    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Yes"
    - "No"
correct_mapping:
    blank_1: "No"
    blank_2: "Yes"
    blank_3: "No"
---
User3 has Viewer role access to Workspace3:
{blank_1}
User3 has Domain contributor access to Domain1:
{blank_2}
User2 has Contributor role access to Workspace3:
{blank_3}
