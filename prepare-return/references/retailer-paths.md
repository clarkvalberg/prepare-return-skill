# Retailer Path Heuristics

Use these general paths without hard-coding one retailer.

## Inbox Search

Search for:

- exact order number;
- SKU/style/barcode;
- retailer plus product name;
- shipment or delivery notification;
- return portal link;
- cancellation request or confirmation;
- refund or return authorization.

Prefer transactional emails over marketing emails. Treat generated email summaries as leads until the underlying message or order page confirms the details.

## Portal Order

Try these paths before declaring blocked:

1. Authenticated account orders page.
2. Guest order lookup using order number plus email, ZIP, or phone.
3. Return portal link from email.
4. Returns partner portal linked by the retailer.
5. Official policy/help pages for windows and exceptions.
6. Support chat/email only with confirmation when self-service fails.

## Common Artifacts

- PDF shipping label.
- QR code for carrier drop-off.
- In-store barcode.
- Return authorization or RMA number.
- Packing slip or commercial invoice for international returns.
- Confirmation page with deadline and refund method.

## Common Failure Modes

- Authenticated page fails but guest lookup works.
- Marketing email looks like an order email but lacks order details.
- Return started but label not downloaded.
- QR/barcode is available only in browser/app and not printable.
- One method is free while another is paid.
- Cancellation was requested but not confirmed and shipment proceeded.
