---
name: assignment-question
description: "Checks a homework question against the assignment. Use when emailing a teacher about an assignment."
license: MIT
---

# Assignment question

The assignment name is copied from the sheet. One question.

This is for Students asking one question about the work that was assigned. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Lab report due Friday. Page 3 asks for the method.",
  "anchor": "lab report",
  "fact": "due Friday",
  "draft": "On the lab report due Friday, page 3 asks for the method. Did I miss a step?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
