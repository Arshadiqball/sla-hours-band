---
name: sla-hours-band
description: "The hours are from 1 to 24. Use when writing this value."
license: MIT
---

# SLA hours

The hours are from 1 to 24.

This is for People setting a response target inside the agreed band. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Stay inside the band.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "hours": 8
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the value.

Ask: Ship it, or change it?
