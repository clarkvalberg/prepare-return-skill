---
name: prepare-return
description: Prepare retail returns from product photos, package labels, receipts, order numbers, or inbox/order clues; use when Codex should identify the order, check cancellation/return eligibility, choose or ask about return methods, and produce a label, QR/barcode, or exact next action.
---

# Prepare Return

Turn the smallest reliable clue, preferably a product photo with a visible label/tag/package, into the strongest safe return outcome available: label PDF, QR/barcode, return authorization, store-return code, or an exact next action.

## Core Workflow

1. Identify the item and retailer.
   - Extract brand, retailer, SKU/style, barcode, size, color, order-slip text, shipping labels, and visible product details.
   - Treat blurry photo text as leads, not certainty.
   - If the photo is ambiguous, search orders and inbox context before asking for another photo.

2. Match the order.
   - Search exact identifiers first, then retailer/product/date combinations.
   - Prefer transactional messages and authenticated order pages over marketing or summary snippets.
   - If multiple plausible orders remain, show a short candidate set and ask the user to choose before initiating a return.

3. Determine current state.
   - Distinguish cancellation requested, cancellation confirmed, shipped despite cancellation request, delivered, return started, return submitted, refund issued, exchange-only, final sale, and outside-window states.
   - Record exact order numbers, return authorization numbers, delivery dates, deadlines, and refund estimates when available.

4. Check live return options.
   - Use authenticated order pages and official retailer pages; return policies change.
   - Note return window, cost, in-store option, QR/barcode option, printable-label option, pickup option, packaging requirements, refund method, exchange options, and exceptions.

5. Drive the return flow safely.
   - Proceed automatically for clear, no-cost, standard return-label/QR/barcode generation when the user asked to return the item.
   - Stop for confirmation before paid shipping, restocking fees, refund-method tradeoffs, exchange/repair/replacement choices, pickup scheduling, support messages in the user's voice, or uncertain order matches.
   - Read `references/decision-model.md` before choosing among non-equivalent methods.

6. Capture the artifact.
   - Download label PDFs when available.
   - Capture QR/barcode pages as screenshots or leave the exact page open if export is unavailable.
   - Save artifacts with retailer/order/return identifiers when available.
   - Never invent a label, QR, tracking number, return authorization, refund amount, or submission state.

7. Hand off clearly.
   - For chat, do not use markdown tables.
   - Lead with `Return ready`, `Return partially ready`, or `Blocked`.
   - Include item/order, evidence, return method, artifact/link if available, exact next action, deadline, refund estimate, cost, and caveat.
   - Use `references/handoff-template.md` when the handoff has several details.

## Path Finding

Try these paths before declaring blocked:

1. Authenticated account order page.
2. Guest order lookup by order number plus email, ZIP, or phone.
3. Return portal linked from order/shipping email.
4. Carrier or returns partner portal linked by the retailer.
5. Official help/policy page for current windows and exceptions.
6. Support chat/email only with user confirmation when self-service paths fail.

Read `references/retailer-paths.md` for more detailed search and portal heuristics.

## Safety And Privacy

- Use one-time login codes from the user's email only when the user asked for the return and the flow is low-risk.
- Do not expose one-time codes, full addresses, phone numbers, payment details, private local paths, or real order examples in reusable/public materials.
- Do not send support emails/chats in the user's voice without explicit confirmation unless the action is a purely mechanical form submission already authorized by the return request.
- If publishing or sharing examples, use fake order numbers and fake personal data.
