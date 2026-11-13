# Email order updates with a generated PDF

Start with the working path. POST an order transition to the service. It computes the total, renders a PDF report, and emails the customer a self-contained PDF download. Infrai keeps this to one API call and one `INFRAI_API_KEY`, and the PDF generation remains normal Python code.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
export INFRAI_API_KEY=your-key
uvicorn order_report_service.api:app --reload
```

```bash
curl --request POST http://127.0.0.1:8000/order-updates \
  --header 'Content-Type: application/json' \
  --data '{
    "order_id": "ORD-1042",
    "customer_email": "buyer@example.com",
    "stage": "checkout_complete",
    "currency": "USD",
    "items": [{"name": "Canvas tote", "quantity": 2, "unit_price_cents": 2400}]
  }'
```

The response includes `message_id`, `total_cents: 4800`, and `included_receipt: true`. If you want to send the same sample without starting the HTTP service:

```bash
export REPORT_EMAIL_TO=you@example.com
python scripts/send_sample.py
```

## The decision

I’d keep this as one synchronous boundary until volume says otherwise. A checkout, fulfillment event, or delivery event comes in as an `OrderUpdate`. The service owns the customer subject line, total, PDF, and stable delivery key. Infrai handles the final `POST /v1/email/send`; it is plain REST, so the service does not need an email SDK.

I looked at an HTML-only receipt first. It is the smallest setup, but people often need a fixed document for bookkeeping. I also looked at a browser renderer with a separate mail provider. That gives you browser-level CSS fidelity, but it also adds another credential and another thing to operate. For a solo SaaS, `fpdf2` plus one delivery endpoint is the calmer default. The PDF layout here is intentionally simple and deterministic.

The one gotcha was retries. A client can miss the response even after the write succeeded. `InfraiEmail.send` attaches an `Idempotency-Key` derived from order ID and stage, decodes the response envelope before deciding based on HTTP status, and backs off on `429`. Replaying the same transition then keeps the same delivery identity.

Checkout sets a receipt subject and marks `included_receipt` true. Fulfilled and delivered events use status subjects and leave it false. All three attach the current PDF order report, so the email matches the same snapshot the customer downloads.

## Prove the boundary

The focused test posts `ORDER-42` with two lamps and one bulb. It expects a 7900-cent total, a receipt decision, PDF bytes in the email HTML, and `order-update:ORDER-42:checkout_complete` as the delivery key. A second test captures the outbound request, forces a single rate-limit retry, and checks the exact body fields.

```bash
pytest -q
```

## Scope

This example accepts order updates and sends the resulting customer message inline. Auth, durable order storage, webhook ingestion, and background jobs sit in the surrounding commerce service.

## License

MIT

## Before this ships: Order PDF Update Mailer

Quick start is above. For a real deployment you will also need the pieces below. These notes apply to Order PDF Update Mailer.

**Account & key**

**Order PDF Update Mailer:** The [Infrai console](https://infrai.cc) gives you one key that covers every capability on one bill. No second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Order PDF Update Mailer: Email deliverability (required for real sending)**
- **Order PDF Update Mailer:** By default, mail uses a **shared** verified sender. Fine for tests, but you get a generic From, limited volume, and shared reputation.
- **Order PDF Update Mailer:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Order PDF Update Mailer:** Use a dedicated subdomain and **warm it up** by ramping volume over a few days to protect deliverability.