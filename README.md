# opening-checklist

People opening a shop or a desk.

Every required check is marked done.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/opening-checklist
```

Manual:

```bash
cp -r skills/opening-checklist ~/.claude/skills/opening-checklist
```

## Command

```bash
python skills/opening-checklist/scripts/check.py check skills/opening-checklist/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
