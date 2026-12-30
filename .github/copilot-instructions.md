# Copilot SDLC Instructions

## Product
- Build a TypeScript/Node.js service for order-status email notifications and secure Stripe payment webhooks.

## Tech Stack
- TypeScript
- Node.js 22
- Mocha
- Chai
- ESLint

## SDLC Phase Order
Follow this exact order: requirements -> architecture -> design review -> plan -> implementation -> review -> verify -> PR.
- Keep phase documentation under `docs/` and use descriptive Markdown filenames.

## Coding Rules
- Use `async`/`await` for asynchronous operations.
- Throw `Error` objects; do not throw strings or plain objects.
- Write the exact text `Not Found` for missing data.
- Follow existing project structure and patterns once code is present.
- Keep changes focused and add or update focused tests for behavior changes.

## Security Rules
- Read GitHub tokens only from `GITHUB_TOKEN`; never use hard-coded or alternate GitHub token sources.
- Never log secrets, tokens, credentials, payload signatures, or sensitive personal data.
- Validate the Stripe signature before processing or persisting webhook events.
- Reject invalid or missing webhook signatures with HTTP 400.
