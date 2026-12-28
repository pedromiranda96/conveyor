# Report template

```markdown
---
review: R001
date: YYYY-MM-DD
mode: delivery          # pitch | delivery
outcome: needs-fixes    # needs-fixes | incomplete | pass
commit: <git HEAD>
dirty: false
rechecks: null          # earlier report, such as R001
---

# Review R001

<Two or three sentences: the state of the site and what matters most.>

## Required

### F001: <short title>

- Where: <page, section ID, file:line, width or state>
- Observed: <what happens, with screenshot or measured value>
- Expected: <what, and which document, reference, or usability reason>
- Fixed when: <verifiable condition>
- Needs from the user: <only if applicable>

## Advisory

<Same fields; continue the numbering.>

## Earlier findings

| Finding | Status | Evidence |
| --- | --- | --- |

## Coverage

| Check | How and at which widths | Result |
| --- | --- | --- |
| References | | passed / findings / not verified, and how to finish it |

## For the user

- <launch task or value only they can supply>
```
