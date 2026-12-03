---
name: opening-checklist
description: "The lights, the float, and the sign check are done. Use when writing an opening list, a morning open, or a shop start."
license: MIT
---

# Opening checklist

Every required check is marked done.

This is for People opening a shop or a desk. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Mark each required check done only after you did it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "checks": [
    {
      "id": "lights",
      "done": true
    },
    {
      "id": "float",
      "done": true
    },
    {
      "id": "sign",
      "done": true
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the checks. Do not deploy from this note.

Ask: Ship it, or change it?
