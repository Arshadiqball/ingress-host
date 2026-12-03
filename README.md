# ingress-host

People naming hosts an ingress may serve.

Every host is on the DNS list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/ingress-host
```

Manual:

```bash
cp -r skills/ingress-host ~/.claude/skills/ingress-host
```

## Command

```bash
python skills/ingress-host/scripts/check.py check skills/ingress-host/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
