# assignment-question

Students asking one question about the work that was assigned.

The assignment name is copied from the sheet. One question.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/assignment-question
```

Manual:

```bash
cp -r skills/assignment-question ~/.claude/skills/assignment-question
```

## Command

```bash
python skills/assignment-question/scripts/check.py check skills/assignment-question/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
