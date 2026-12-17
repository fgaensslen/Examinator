---
question: |
    You have a Fabric tenant that is linked to a Microsoft Entra tenant. The Microsoft Entra tenant contains a user named User1 and two groups named Group1 and Group2.

    The Fabric tenant contains the workspaces shown in the following table.

    | Name | Contents |
    | :--- | :--- |
    | Workspace1 | A warehouse for the finance department<br>Reports for the finance department |
    | Workspace2 | A warehouse for the human resources (HR) department<br>Reports for the HR department<br>A warehouse for the legal department<br>Reports for the legal department |
    | Workspace3 | Reports for the operations department |
    | Workspace4 | Reports for the operations department |

    You need to meet the following access requirements:

    - User1 must have read access to the following:
      - The operations department reports
      - The HR department warehouse and reports
      - The legal department warehouse and reports
    - User1 must be able to create new items in Workspace2.
    - Group1 must have access to the finance department warehouse and reports.
    - Group1 must be able to add new users to the finance department workspace.
    - Group2 must have access to only the HR warehouse and the legal warehouse.

    The solution must follow the principle of least privilege.


    What should you do? To answer, select the appropriate options in the answer area.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "TEXT"
values_pool:
    - "Assign the Admin role for Workspace1."
    - "Assign the Contributor role for Workspace1."
    - "Assign the Viewer role for Workspace1."
    - "Assign the Viewer role for Workspace2."
    - "Assign the Contributor role for Workspace2."
    - "Configure only item security for Workspace2."
    - "Assign the Contributor role for Workspace2 and the Viewer role for Workspace4."
    - "Assign the Viewer role for Workspace4 and the Member role for Workspace2."
    - "Configure only item security for Workspace2 and assign the Member role for Workspace4."
    - "Assign the Viewer role for Workspace2 and the Contributor role for Workspace4."
    - "Assign the Member role for Workspace2 and the Viewer role for Workspace4."
correct_mapping:
    blank_1: "Assign the Admin role for Workspace1."
    blank_2: "Configure only item security for Workspace2."
    blank_3: "Assign the Contributor role for Workspace2 and the Viewer role for Workspace4."
---
To Group1:
{blank_1}

To Group2:
{blank_2}

To User1:
{blank_3}
