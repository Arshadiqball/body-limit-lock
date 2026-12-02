# body-limit-lock

People stating a JSON body limit from the spec.

The megabyte number is the one in the spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/body-limit-lock
```

Manual:

```bash
cp -r skills/body-limit-lock ~/.claude/skills/body-limit-lock
```

## Command

```bash
python skills/body-limit-lock/scripts/check.py check skills/body-limit-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
