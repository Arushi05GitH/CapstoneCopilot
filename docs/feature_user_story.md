## User Story

**As a** registered user,
**I want to** receive an email notification when my order status changes,
**so that** I can track my order without having to log in and check manually.

---

## Acceptance Criteria

- [ ] Given an order status change occurs (any status), when the user has email notifications enabled, then they receive an email within 5 minutes containing the new status and a direct link to the order.
- [ ] Given email notifications are disabled, when the order status changes, then no email is sent and no error occurs.
- [ ] Given the email fails to deliver, when the delivery failure is confirmed, then the event is logged and an alert is raised in the #platform-alerts channel.

---

## Out of scope

- Push notifications (covered in STOR-482)
- SMS notifications

---

## Notes / open questions

- Confirm 5-minute SLA with product — is this a hard requirement or a target?