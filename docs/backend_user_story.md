## User Story

**As a** backend engineer integrating with the payment service,
**I want** the webhook handler to verify Stripe signatures before processing any event,
**so that** we can reject spoofed requests before they reach our order pipeline.

---

## Acceptance Criteria

- [ ] Given a POST to `/webhooks/stripe` with a valid `Stripe-Signature` header, when the payload matches the signature, then the event is processed and returns HTTP 200.
- [ ] Given a POST with an invalid or missing signature, when validation fails, then the request is rejected with HTTP 400 and nothing is persisted.
- [ ] Given Stripe retries a previously processed event (idempotency key match), when the duplicate is detected, then it returns HTTP 200 without reprocessing.

---

## Out of scope

- Handling event types beyond `payment_intent.succeeded` (follow-up stories in the Payments epic)

---

## Notes / open questions

- Webhook secret stored in AWS Secrets Manager — confirm key name with platform team.