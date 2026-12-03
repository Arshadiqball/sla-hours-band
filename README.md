# sla-hours-band

People setting a response target inside the agreed band.

The hours are from 1 to 24.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sla-hours-band
```

Manual:

```bash
cp -r skills/sla-hours-band ~/.claude/skills/sla-hours-band
```

## Command

```bash
python skills/sla-hours-band/scripts/check.py check skills/sla-hours-band/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
