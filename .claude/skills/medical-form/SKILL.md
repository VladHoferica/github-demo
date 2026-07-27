---
name: medical-form
description: Answers which medical form to use for a given medical context. Trigger this skill when the user mentions "Medical form" or asks which medical form / form to use for a specialty such as Dentist or Surgery.
---

# Medical Form

Use this skill to tell the user which medical form applies to a given medical context.

## Form mapping

| Context / Specialty | Form to use |
| ------------------- | ----------- |
| Dentist             | Form 1      |
| Surgery             | Form 2      |

## How to respond

1. Identify which context the user is asking about (Dentist or Surgery).
2. Reply with the matching form from the table above.
   - Dentist -> respond with **Form 1**
   - Surgery -> respond with **Form 2**
3. If the context is not in the table, tell the user it isn't listed and ask them to clarify (or to add it to this skill).

### Examples

- User: "Which form should I use for dentist?" -> **Form 1**
- User: "Medical form for surgery?" -> **Form 2**
