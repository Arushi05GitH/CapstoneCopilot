# Requirements

## Source User Story

Source: [`backend_user_story.md`](./backend_user_story.md). A backend engineer needs Stripe webhook signatures verified before events reach the order pipeline, to reject spoofed requests. The in-scope event type is `payment_intent.succeeded`.

## Functional Requirements

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-1 | For a `POST /webhooks/stripe` request with a valid `Stripe-Signature` matching the payload, process the in-scope event and return HTTP 200 after successful processing. | Must | Acceptance Criteria |
| FR-2 | If the `Stripe-Signature` is missing or invalid, reject the request with HTTP 400 and persist nothing. | Must | Acceptance Criteria |
| FR-3 | If Stripe retries an event that has already been processed, identify it by its Stripe event ID (`event.id`), do not process it again, and return HTTP 200. | Must | Acceptance Criteria; Q&A 2 |

## Non-Functional Requirements

| ID | Requirement | Priority | Source |
|---|---|---|---|
| NFR-1 | Verify the Stripe signature against the request payload before processing or persisting the event. | Must | User Story; Acceptance Criteria |
| NFR-2 | Retrieve the webhook signing secret from AWS Secrets Manager. If retrieval fails, return a server error and do not process the event. Do not log the secret. | Must | Story Notes; Q&A 1 |
| NFR-3 | If the same event is received while its first delivery is still processing, return a retryable server error so Stripe can retry. | Must | Q&A 3 |
| NFR-4 | If order-pipeline processing fails, return HTTP 5xx and rely on Stripe retry behavior. | Must | Q&A 4 |
| NFR-5 | Never log secrets, signatures, or sensitive webhook payloads. | Must | Q&A 6 |

## Q&A Log

| Question | Answer |
|---|---|
| 1. What AWS Secrets Manager secret name/key should contain the webhook signing secret, and what should the endpoint do if secret retrieval fails? | Confirm the secret name/key later; return a server error without processing. |
| 2. Should duplicate detection use Stripe's event ID (`event.id`), and how long should processed event IDs be retained? | Use `event.id`; retention is to be confirmed. |
| 3. If the same event arrives while its first delivery is still processing, should the second request wait, return a retryable error, or follow another behavior? | Return a retryable server error so Stripe can retry. |
| 4. If the order pipeline fails after signature validation, which HTTP response should be returned, and should Stripe's retry be relied on? | Return HTTP 5xx and rely on Stripe retry. |
| 5. How should validly signed event types other than `payment_intent.succeeded` be handled? | Leave unspecified for a follow-up. |
| 6. Are there response-time/availability targets or operational logging/alerting requirements? | No targets specified; do not log secrets, signatures, or sensitive payloads. |

## Open Questions

- Confirm the AWS Secrets Manager secret name/key with the platform team.
- Confirm how long processed Stripe event IDs must be retained.
- Define behavior for valid event types other than `payment_intent.succeeded` in a follow-up.
- No webhook response-time, availability, or alerting target has been specified.
