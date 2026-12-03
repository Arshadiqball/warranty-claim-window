# warranty-claim-window

People stating a warranty window from the card.

The end date is after the start, and both dates appear in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/warranty-claim-window
```

Manual:

```bash
cp -r skills/warranty-claim-window ~/.claude/skills/warranty-claim-window
```

## Command

```bash
python skills/warranty-claim-window/scripts/check.py check skills/warranty-claim-window/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
