# Threat model

This document describes what each role in the RemitSure contract can and cannot do, which attacks we have considered, and which risks are still open. It is meant for contributors, reviewers and anyone preparing an audit. It is not a substitute for an external audit, which is required before mainnet.

Read [ARCHITECTURE.md](ARCHITECTURE.md) first for the lifecycle, storage and events.

## What we protect

1. **Locked funds.** Money sent for a payee may leave the contract only by three paths: `claim` to the named payee before the deadline, `reject` back to the sender, or `refund` to the sender after the deadline.
2. **The purpose of a payment.** Only the payee named at send time can ever receive it. Nobody can redirect it, including the admin.
3. **Honest receipts.** Every outcome emits an event and is stored on the remittance record, so anyone can check where the money went.

## Trust assumptions

- **The admin is trusted only for the verified badge.** The admin can mark payees as verified and hand over the admin role. It cannot move, freeze or redirect funds. A compromised admin key could mark an impostor as verified, which would mislead senders, but it could not take locked money.
- **The token contract is trusted.** `send` accepts any token address today. A malicious token could report a transfer that never happened and still produce a receipt. See [#5](https://github.com/remitsure/remitsure-contracts/issues/5) for the planned allowlist. Until then, the app only offers well known assets.
- **Payee identity is checked off chain.** The contract cannot know that an address really belongs to Greenfield College. The verified badge is the admin's statement that it checked. Unverified payees can still receive, and the app warns senders.
- **Soroban behaves as documented.** This includes `require_auth`, ledger timestamps, storage TTL rules and the host's ban on contract re entry.

## What each role can and cannot do

| Role   | Can                                                                               | Cannot                                                                                              |
| ------ | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Admin  | Set or remove the verified badge, hand over the admin role                        | Move, freeze or redirect any funds, edit a remittance, register or edit payees on someone's behalf  |
| Sender | Send to a registered payee, refund their own remittance after the deadline        | Refund before the deadline, refund someone else's remittance, claim, change the payee after sending |
| Payee  | Register itself once, claim before the deadline, reject at any time while pending | Claim after the deadline, claim a remittance meant for another payee, verify itself                 |
| Anyone | Read any remittance or payee                                                      | Change any state                                                                                    |

## Attacks considered

| Threat                                           | Mitigation today                                                                                                                                                                                     | Status      |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| Someone acts as another address                  | Every state changing call uses `require_auth` on the acting address (`sender`, `payee` or `admin`)                                                                                                   | Mitigated   |
| A third party claims someone else's payment      | `claim` loads the remittance and requires auth from the stored `payee`, not from a caller supplied address                                                                                           | Mitigated   |
| Settle the same remittance twice                 | `claim`, `reject` and `refund` all require `Status::Pending` and set a final status                                                                                                                  | Mitigated   |
| Payee claims and sender refunds at the deadline  | `claim` needs `now < expires_at` and `refund` needs `now >= expires_at`, so the two windows never overlap                                                                                            | Mitigated   |
| Re entry during the token transfer               | The Soroban host forbids a contract from being re entered while it is executing                                                                                                                      | Mitigated   |
| Sender pays themselves to fake a receipt         | `send` rejects `sender == payee` with `SelfPayment`                                                                                                                                                  | Mitigated   |
| Deadline typo locks money for decades            | Deadlines more than 366 days ahead are rejected with `InvalidExpiry`                                                                                                                                 | Mitigated   |
| Oversized name or reference bloats storage       | Names are capped at 64 bytes and references at 96 bytes                                                                                                                                              | Mitigated   |
| Zero or negative amounts                         | `send` rejects `amount <= 0`                                                                                                                                                                         | Mitigated   |
| Impostor registers as a well known school        | Verified badge, set only by the admin after an off chain check. The app warns on unverified payees                                                                                                   | Partly open |
| Fake token produces a receipt without real value | None in the contract yet. Allowlist planned in [#5](https://github.com/remitsure/remitsure-contracts/issues/5)                                                                                       | Open        |
| Remittance archived while still pending          | TTL is extended on write, but long deadlines can outlive it. See [#1](https://github.com/remitsure/remitsure-contracts/issues/1) and [#2](https://github.com/remitsure/remitsure-contracts/issues/2) | Open        |
| Admin role handed to a mistyped address          | None yet. Two step transfer planned in [#6](https://github.com/remitsure/remitsure-contracts/issues/6)                                                                                               | Open        |
| A bug is found after deploy                      | No upgrade or pause yet. See [#7](https://github.com/remitsure/remitsure-contracts/issues/7) and [#9](https://github.com/remitsure/remitsure-contracts/issues/9)                                     | Open        |

## Invariants

These must hold after every call. Tests and future property tests ([#12](https://github.com/remitsure/remitsure-contracts/issues/12)) check them.

1. The contract's balance of a token equals the sum of `amount` over all pending remittances in that token.
2. A remittance changes status at most once, from `Pending` to one of `Claimed`, `Rejected` or `Refunded`.
3. Funds from a remittance only ever reach its stored `payee` (claim) or its stored `sender` (reject or refund).
4. Remittance ids are unique and increase by one, starting at 1.

## Before mainnet

- External security audit
- Token allowlist, two step admin, upgrade and pause (issues linked above)
- TTL policy that covers the longest allowed deadline
- Move the admin role to a multisig account

## Reporting a vulnerability

Please do not open a public issue. Follow [SECURITY.md](../SECURITY.md).
