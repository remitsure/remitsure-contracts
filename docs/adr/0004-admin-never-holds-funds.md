# 0004: The admin manages the verified badge and never moves funds

Status: Accepted

## Context

Senders need some signal that "Greenfield College" in the directory really is the college. Someone has to vouch for that. Giving that person control over funds would make RemitSure custodial and turn the admin key into the single biggest risk.

## Decision

The admin can only call `set_verified` and `set_admin`. No function lets the admin move, freeze or redirect a remittance. The verified badge is informational: unverified payees can still receive, and the app warns the sender.

## Consequences

- A compromised admin key can mislead senders with a false badge, but cannot take locked money.
- There is no admin recovery path for mistakes. A wrong payee can only be fixed by the payee rejecting.
- Verification is an off chain process that needs documenting and, later, more than one verifier.
