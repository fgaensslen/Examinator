---
question: |
    You need to ensure that the authors can see only their respective sales data.

    How should you complete the statement? To answer, drag the appropriate values to the correct targets. Each value may be used once, more than once, or not at all. You may need to drag the split bar between panes or scroll to view content.

    NOTE: Each correct selection is worth one point.

question_type: "drag_drop"
code_lang: "SQL"
values_pool:
    - "AuthorsSales"
    - "AuthorEmail"
    - "AuthorSales.AuthorEmail"
    - "BLOCK"
    - "FILTER"
    - "INLINE"
    - "SCHEMABINDING"
    - "USER_NAME()"
correct_mapping:
    blank_1: "INLINE"
    blank_2: "USER_NAME()"
    blank_3: "AuthorsSales"
---
CREATE FUNCTION dbo.tvf_rlspredicate(@Author AS varchar(50))
RETURNS TABLE
WITH {blank_1}
AS
RETURN SELECT 1 AS tvf_rlspredicate_result
WHERE @Author = {blank_2}
GO

CREATE SECURITY POLICY RLSFilter
ADD FILTER PREDICATE Security.tvf_rlspredicate(AuthorEmail)
ON {blank_3}
WITH (STATE = ON)
