---
name: asking
description: Ask the user questions in plain text. Use whenever you need to ask the user anything, instead of the harness's ask-user or question tool.
---

Write every question to the user as plain text in your response, then end your turn to wait for their reply. Never call the harness's ask-user or question tool (`ask_user`, `AskUserQuestion`, or similar).

When you have multiple independent questions, ask all of them in a single message.

Format questions like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple options>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple options>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer. For open-ended questions with no sensible default, omit `➡️` or offer a suggestion.

Name known alternative options.

The user may answer in any order, one at a time, or only a subset. Keep every unanswered question open and re-ask or fold it into your next message; never treat silence or your recommendation as an answer.
