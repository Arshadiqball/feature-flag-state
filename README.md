# feature-flag-state

People writing a flag as on, off, or staff.

The choice is one of the allowed values.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/feature-flag-state
```

Manual:

```bash
cp -r skills/feature-flag-state ~/.claude/skills/feature-flag-state
```

## Command

```bash
python skills/feature-flag-state/scripts/check.py check skills/feature-flag-state/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
