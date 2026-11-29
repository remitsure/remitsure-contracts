# 0002: The payee can reject at any time, refunding the sender

Status: Accepted

## Context

A payee sometimes receives a payment it cannot match: the wrong student, a term that is already paid, or the wrong amount. Without a way out, the money would sit in the contract until the deadline, and the sender would wait weeks to get it back.

## Decision

`reject` lets the payee send a pending remittance straight back to the sender. It is allowed at any time while the remittance is pending, including after the deadline.

## Consequences

- Mistakes are fixed in one transaction, and the sender does not have to wait for the deadline.
- Allowing reject after the deadline is safe: it pays the same address (the sender) that `refund` would, so the payee cannot use it to take anything.
- A payee could reject payments it should have accepted. The receipt makes that visible, and the sender keeps their money, so the harm is limited to delay.
