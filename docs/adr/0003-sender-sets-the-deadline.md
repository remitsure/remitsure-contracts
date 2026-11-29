# 0003: The sender sets the deadline, capped at 366 days

Status: Accepted

## Context

If a payee never claims, the sender must be able to get their money back. Someone has to choose how long the payee has. School terms, rent cycles and hospital billing all run on different schedules, so one fixed window would not fit.

## Decision

The sender passes `expires_at` (unix seconds) to `send`. It must be in the future and no more than 366 days ahead. Before it, only the payee can settle (claim or reject). From it onwards, the sender can refund and the payee can no longer claim.

## Consequences

- The sender picks a window that matches the bill. The app offers presets from 7 to 90 days.
- `claim` needs `now < expires_at` and `refund` needs `now >= expires_at`, so there is never a moment when both are possible.
- Expiry is computed from the ledger timestamp, not stored as a status. An expired remittance still reads as `Pending` until someone settles it, and clients must compare the deadline themselves.
- Long deadlines interact with storage TTLs. See [#1](https://github.com/remitsure/remitsure-contracts/issues/1).
