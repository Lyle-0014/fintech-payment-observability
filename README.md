# Observe a fintech payment from intake to notification

This small Node service accepts one payment event, decides whether the payment can be recorded or needs review, and leaves behind the signals I would want while shipping an MVP. Infrai puts the flag check, metric, structured audit entry, and captured exception behind a single `INFRAI_API_KEY`, so the payment path has one observability boundary instead of separate Sentry and LaunchDarkly wiring.

## Run one payment through the service

Install the packages, set the key, and start the intake route:

```bash
npm install
export INFRAI_API_KEY="your-key"
npm start
```

Send a captured payment worth 7,500.00 in minor units:

```bash
curl -X POST http://localhost:3000/payment-events \
  -H 'Content-Type: application/json' \
  -d '{
    "event_id":"evt_pay_1042",
    "payment_id":"pay_1042",
    "account_id":"acct_creator_7",
    "amount_minor":750000,
    "currency":"USD",
    "status":"captured",
    "occurred_at":"2026-09-06T09:30:00.000Z"
  }'
```

With `review-large-payments` enabled, the response is a visible state transition:

```json
{
  "event_id": "evt_pay_1042",
  "payment_id": "pay_1042",
  "action": "review",
  "notification": {
    "kind": "review_notice",
    "subject": "Payment is being reviewed"
  }
}
```

## The trail attached to that decision

The route checks `GET /v1/flags/is_enabled/{key}` before making the risk-sensitive choice. It then reports a `payments.processed` counter through `POST /v1/metrics/report` and writes the decision plus notification wording to `POST /v1/logs/ingest`. If that observability sequence raises, `infrai.errors.capture` sends the exception payload to `POST /v1/errors/capture`.

Every write carries an `idempotency_key` derived from `event_id`. A 429 response is decoded, waits for `Retry-After` when present, and retries with the same key. The client always reads the `{ok, data, error, metadata}` envelope before interpreting the HTTP status, which keeps an ordinary API rejection available to the route as a typed `InfraiError`.

The log entry is also the notification record: it keeps the payment reference, decision, notification kind, subject, timestamp, and trace ID together without putting card data into telemetry. The one real gotcha in payment observability is accidental sensitive-data collection; this request schema deliberately has no PAN, security code, or bank credential fields.

## Check the business rule offline

The focused test supplies a captured USD payment with `amount_minor: 750000` while large-payment review is enabled. It expects `action: "review"` and a `review_notice`, rather than a receipt.

```bash
npm test
npm run typecheck
```

This repository stops at preparing the notification record. A real product can hand that concrete notification object to its existing email, push, or in-app delivery worker.

## License

MIT

## Before you deploy: Fintech Payment Observability

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Fintech Payment Observability.

**Account & key**

**Fintech Payment Observability:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Fintech Payment Observability: Observability**
- **Fintech Payment Observability:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.
