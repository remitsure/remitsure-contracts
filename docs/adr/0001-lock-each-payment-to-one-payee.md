# 0001: Lock each payment to one named payee

Status: Accepted

## Context

People abroad send money home for a specific bill, such as school fees, and it often gets spent on something else before it reaches the bill. A plain transfer to a relative cannot prevent that. We considered sending to a relative with spending rules, sending to a shared escrow that a relative later points somewhere, and sending straight to the bill holder.

## Decision

Every remittance names exactly one payee at send time, and that address is the only one that can ever claim it. The payee must have registered first. Nobody can change the payee after sending, including the admin.

## Consequences

- The purpose of the payment is enforced by the contract, not by trust.
- The bill holder needs a Stellar address, so schools, landlords and hospitals have to onboard. This is the main adoption cost and the reason for the payee directory and the verified badge.
- Split payments (half to the school, half to a uniform vendor) need one remittance per payee for now. A batch call is planned in [#19](https://github.com/remitsure/remitsure-contracts/issues/19).
