---
name: feature-flag-state
description: "The flag state is on, off, or staff. Use when writing a feature flag, a rollout note, or a toggle."
license: MIT
---

# Feature flag state

The choice is one of the allowed values.

This is for People writing a flag as on, off, or staff. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Pick from the list. Do not invent a new label.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "options": [
    "on",
    "off",
    "staff"
  ],
  "chosen": "staff"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the choice.

Ask: Ship it, or change it?
