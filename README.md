# purpose-list

People naming why a record is processed.

Every purpose is on the privacy notice.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/purpose-list
```

Manual:

```bash
cp -r skills/purpose-list ~/.claude/skills/purpose-list
```

## Command

```bash
python skills/purpose-list/scripts/check.py check skills/purpose-list/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
