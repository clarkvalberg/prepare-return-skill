# Prepare Return Skill

`prepare-return` is an OpenAI/Codex skill for turning a product photo, package label, receipt, order number, or inbox clue into a retail return outcome: a PDF label, QR/barcode, return authorization, or exact next action.

The skill is photo-first but not photo-only. It is designed for agentic return preparation across many retailers while keeping safety gates around paid, irreversible, or preference-sensitive choices.

## What It Helps With

- Identify the likely item and retailer from a photo or order clue.
- Search inbox/order context for the matching transaction.
- Check cancellation, shipping, delivery, return, and refund state.
- Navigate retailer return paths and recover from common portal failures.
- Ask for key user decisions when method choice affects cost, refund, timing, or commitment.
- Produce a return artifact when available: PDF label, QR code, barcode, RMA, or a clear next action.

## Public-Safe Design

This repo intentionally contains no real order numbers, addresses, emails, one-time codes, screenshots, labels, or retailer account data. Examples should use fake placeholders.

## Install

Copy the `prepare-return/` folder into a Codex skills directory, for example:

```bash
mkdir -p ~/.codex/skills
cp -R prepare-return ~/.codex/skills/
```

Then ask Codex to prepare a return from a product photo, package label, receipt, or order clue.

## Structure

```text
prepare-return/
├── SKILL.md
└── references/
    ├── decision-model.md
    ├── handoff-template.md
    └── retailer-paths.md
```
