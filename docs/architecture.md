# Architecture

> This proposal is based on the approved requirements in `docs/requirements.md`.
> Technology details and open decisions are identified explicitly and may require
> confirmation before implementation.

## Component Table

| ID | Component | Responsibility | Inputs | Outputs | Related Requirement IDs |
|---|---|---|---|---|---|
| C-1 | Stripe webhook route | Accept `POST /webhooks/stripe`, preserve raw request bytes, coordinate verification and processing, and map outcomes to HTTP responses | HTTP headers and raw request bytes | HTTP 200, 400, or retryable 5xx | FR-1, FR-2, FR-3, NFR-1, NFR-2, NFR-3, NFR-4, NFR-5 |
| C-2 | Signature verifier | Verify `Stripe-Signature` against the unchanged payload using Stripe's SDK | Raw request bytes, signature header, endpoint secret | Verified Stripe event or verification error | FR-1, FR-2, NFR-1, NFR-5 |
| C-3 | Secret provider | Retrieve the webhook endpoint secret from AWS Secrets Manager using the agreed secret identifier and workload identity | Configured secret identifier | Secret value or explicit retrieval error | NFR-2, NFR-5 |
| C-4 | Idempotency store | Track event IDs and processing state; distinguish completed duplicates from in-progress deliveries | Verified event ID and processing state | New claim, processed duplicate, in-progress result, or storage error | FR-3, NFR-3, NFR-4 |
| C-5 | Event dispatcher | Dispatch the in-scope `payment_intent.succeeded` event to the order pipeline | Verified Stripe event | Order-pipeline operation or explicit error | FR-1, NFR-4, NFR-5 |
| C-6 | Order pipeline adapter | Apply the verified payment event using existing order-domain logic | Verified payment-intent event | Processing success or explicit failure | FR-1, NFR-4, NFR-5 |

## Component Diagram

```mermaid
flowchart LR
  Stripe[Stripe] -->|POST raw payload + Stripe-Signature| Route[C-1 Webhook route]
  Route -->|raw bytes + signature| Verify[C-2 Signature verifier]
  Secrets[AWS Secrets Manager] -->|endpoint secret| SecretProvider[C-3 Secret provider]
  SecretProvider -->|secret| Verify
  Verify -->|verified event| Store[C-4 Idempotency store]
  Store -->|new event claim| Dispatcher[C-5 Event dispatcher]
  Dispatcher -->|payment_intent.succeeded| Adapter[C-6 Order pipeline adapter]
  Adapter -->|apply payment update| Orders[Order pipeline]
  Orders -->|success / failure| Adapter
  Adapter --> Dispatcher
  Dispatcher --> Store
  Store --> Route
  Verify -->|invalid signature| Route
  SecretProvider -->|retrieval error| Route
  Store -->|already processed or in progress| Route
  Dispatcher -->|processing error| Route
  Route -->|HTTP response| Stripe
```

## Sequence Diagram

```mermaid
sequenceDiagram
  participant S as Stripe
  participant R as C-1 Webhook route
  participant V as C-2 Signature verifier
  participant K as C-3 Secret provider
  participant I as C-4 Idempotency store
  participant D as C-5 Event dispatcher
  participant O as C-6 Order pipeline adapter

  S->>R: POST raw payload + Stripe-Signature
  R->>K: Get configured endpoint secret
  alt Secret retrieval fails
    K-->>R: Explicit retrieval error
    R-->>S: 5xx; do not process event
  else Secret available
    K-->>R: Endpoint secret
    R->>V: Verify signature against raw bytes
    alt Missing or invalid signature
      V-->>R: Verification error
      R-->>S: 400; no event persisted
    else Valid signature
      V-->>R: Verified event
      R->>I: Atomically claim event ID
      alt Event already processed
        I-->>R: Already processed
        R-->>S: 200; no reprocessing
      else Event is in progress
        I-->>R: In-progress duplicate
        R-->>S: 5xx; Stripe may retry
      else New event
        I-->>R: Claim acquired
        R->>D: Dispatch verified event
        D->>O: Process payment_intent.succeeded
        alt Processing succeeds
          O-->>D: Success
          D->>I: Mark event processed
          I-->>D: Persisted
          D-->>R: Success
          R-->>S: 200
        else Order-pipeline processing failure
          O-->>D: Error
          D-->>R: Explicit failure
          R-->>S: 5xx to allow Stripe retry
        end
      end
    end
  end
```

## Data-Flow Description

1. Stripe posts to `/webhooks/stripe`. The HTTP layer retains the exact raw request bytes; JSON parsing or reserialization must not alter them before verification.
2. The route retrieves the endpoint secret through the secret provider. If retrieval fails, it returns HTTP 5xx and does not process the event. The secret identifier is not yet confirmed.
3. The signature verifier validates the header and raw body with Stripe's SDK. Verification occurs before any event persistence or order-pipeline call. Missing or invalid signatures return HTTP 400 and persist nothing.
4. After verification, the idempotency store uses Stripe's `event.id` to claim or look up processing state. A completed event is acknowledged with HTTP 200 without reprocessing. A concurrent delivery while processing returns HTTP 5xx for Stripe retry.
5. The dispatcher sends the in-scope `payment_intent.succeeded` event through the order-pipeline adapter. If order processing fails, the route returns HTTP 5xx and relies on Stripe retry. Do not report a failed or uncertain operation as successfully processed.
6. On success, record the event as processed and return HTTP 200. Keep event state sufficient to distinguish completed events from work currently in progress. Retention duration and recovery from abandoned in-progress claims remain open decisions.

Trust boundaries are the public HTTP endpoint, the application process, AWS Secrets Manager, the idempotency persistence layer, and the order pipeline. Treat request data as untrusted until signature verification succeeds. Never log secrets, signature headers, or sensitive payloads.

## Technology Choices

| Choice | Options Considered | Selected Technology | Reason |
|---|---|---|---|
| Runtime and language | TypeScript on Node.js; other runtime/language | TypeScript on Node.js 22 | Matches the project stack and provides typed service code. |
| HTTP server | Express; Fastify; Node.js built-in HTTP | Framework undecided; use the repository's established server framework if present | The repository has no application structure to anchor this choice yet. Any selected framework must support an unmodified raw body for the webhook route. |
| Stripe validation | Stripe SDK webhook utilities; custom HMAC implementation | Official Stripe Node SDK webhook verification | Uses Stripe's supported signature validation and avoids bespoke cryptographic logic. |
| Secret storage | AWS Secrets Manager; environment configuration; source-controlled value | AWS Secrets Manager | Matches the story note. Resolve secret identifier and workload permissions with the platform team; do not hard-code secrets. |
| Idempotency persistence | Relational database unique constraint; key-value store; in-memory cache | Durable store with atomic event-ID claims; exact datastore undecided | Supports detecting completed and concurrent deliveries; in-memory-only state cannot reliably deduplicate across restarts. |
| Automated tests | Mocha + Chai; other test frameworks | Mocha + Chai | Matches the project stack; test signature outcomes, persistence invariants, duplicate handling, and retry behavior. |
| Linting | ESLint; other linters | ESLint | Matches the project stack and provides consistent static checks. |

## Error-Handling Strategy

- Reject missing or invalid signatures with HTTP 400 before dispatch or persistence. Do not disclose validation details in the HTTP response.
- If secret retrieval fails, signature verification cannot be trusted; return an explicit server error and do not process or persist the event.
- Treat malformed requests as client errors using the repository's HTTP conventions; exact malformed-request behavior is not specified in the requirements.
- Return HTTP 200 for successful processing and already-processed duplicates.
- Return HTTP 5xx if secret retrieval or order-pipeline processing fails. Return a retryable HTTP 5xx for a delivery that finds the same event currently in progress.
- Do not mark an event processed until the order operation succeeds. Preserve enough state to distinguish an already-processed event from one still in progress.
- Never log secrets, signature headers, or sensitive payloads. Other logging and alerting requirements are unspecified.

## Security Design

- Verify the Stripe signature against the exact raw request bytes before processing or persisting the event.
- Reject missing or invalid `Stripe-Signature` values with HTTP 400 and make no event-persistence or order-pipeline calls.
- Obtain the endpoint secret from AWS Secrets Manager through a least-privilege workload identity. The secret name/key is unresolved; do not invent or hard-code it.
- Keep secrets out of source control, client responses, logs, and error messages. Never log signatures or sensitive payloads.
- Use TLS at the public ingress and protect the persistence layer and service-to-service order-pipeline calls with deployment-standard access controls.
- Trust event contents only after signature verification; validate required event fields before applying domain changes.

## Folder Structure

Proposed logical structure; adapt to the repository's existing conventions when implementation begins:

```text
src/
  app.ts
  routes/
    stripe-webhook.ts
  webhooks/
    stripe-signature-verifier.ts
    stripe-event-dispatcher.ts
  persistence/
    stripe-event-store.ts
  orders/
    payment-event-adapter.ts
  secrets/
    aws-secrets-provider.ts
tests/
  unit/
  integration/
docs/
  backend_user_story.md
  requirements.md
  architecture.md
```

## Traceability Matrix

This matrix covers every requirement ID in `docs/requirements.md`.

| Requirement ID | Components | Architectural Coverage |
|---|---|---|
| FR-1 | C-1, C-2, C-3, C-5, C-6 | Valid signature is verified before the supported event is dispatched to the order pipeline; successful processing returns HTTP 200. |
| FR-2 | C-1, C-2 | Invalid or missing signatures return HTTP 400 before any event persistence or order processing. |
| FR-3 | C-1, C-4 | The verified Stripe event ID is claimed atomically; already-processed duplicates return HTTP 200 without reprocessing. |
| NFR-1 | C-1, C-2 | Verify the signature using unchanged request bytes before processing or persistence. |
| NFR-2 | C-1, C-3 | Retrieve the signing secret from AWS Secrets Manager; on retrieval failure, return 5xx without processing. Do not log the secret. |
| NFR-3 | C-1, C-4 | Return retryable 5xx when the same event arrives while the first delivery is still processing. |
| NFR-4 | C-1, C-5, C-6 | Return HTTP 5xx when order-pipeline processing fails so Stripe can retry. |
| NFR-5 | C-1, C-2, C-3, C-4, C-5, C-6 | Do not log secrets, signatures, or sensitive webhook payloads. |

## Assumptions and Open Questions

- **Secret identifier:** Confirm the AWS Secrets Manager secret name/key with the platform team.
- **Processed-event retention:** Confirm how long event IDs must be retained to support Stripe retries.
- **Technology selection:** Confirm the HTTP framework and durable store based on deployment constraints; the repository currently has no application implementation to establish these choices.
- **Order pipeline contract and recovery:** Define transaction boundaries and how to recover abandoned in-progress claims if the service crashes during processing.
- **Out-of-scope events:** Behavior for valid events other than `payment_intent.succeeded` remains unspecified for a follow-up.
- **Operational goals:** No response-time, availability, or alerting target is specified.
- **Approval status:** Updated proposal approved by the user on 2026-12-30.
