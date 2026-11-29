# Roadmap

Where the RemitSure contract is heading. Items link to open issues where one exists. GitHub is the source of truth for status: see [open issues](https://github.com/remitsure/remitsure-contracts/issues).

## Now: harden the MVP

- Storage TTLs that always outlive the claim deadline ([#1](https://github.com/remitsure/remitsure-contracts/issues/1), [#2](https://github.com/remitsure/remitsure-contracts/issues/2))
- Stricter input checks for references and names ([#3](https://github.com/remitsure/remitsure-contracts/issues/3), [#4](https://github.com/remitsure/remitsure-contracts/issues/4))
- Full error path coverage and a property test for the balance invariant ([#11](https://github.com/remitsure/remitsure-contracts/issues/11), [#12](https://github.com/remitsure/remitsure-contracts/issues/12))
- End to end tests on a local Stellar network in CI ([#13](https://github.com/remitsure/remitsure-contracts/issues/13))

## Next: safe operations

- Token allowlist so only trusted assets can be locked ([#5](https://github.com/remitsure/remitsure-contracts/issues/5))
- Two step admin transfer ([#6](https://github.com/remitsure/remitsure-contracts/issues/6)), upgrade ([#7](https://github.com/remitsure/remitsure-contracts/issues/7)) and an emergency pause ([#9](https://github.com/remitsure/remitsure-contracts/issues/9))
- Payee profile updates ([#8](https://github.com/remitsure/remitsure-contracts/issues/8)) and a version getter ([#10](https://github.com/remitsure/remitsure-contracts/issues/10))
- Reproducible release builds with a published WASM hash ([#14](https://github.com/remitsure/remitsure-contracts/issues/14))

## Later: real world payments

- Pay several bills in one transaction ([#19](https://github.com/remitsure/remitsure-contracts/issues/19))
- USDC as the default asset, with payees cashing out to local currency through a Stellar anchor (SEP-24)
- Partial claims, for invoices paid in instalments
- More than one verifier, so payee verification does not depend on a single key

## Before mainnet

- External security audit
- Admin role held by a multisig account
- TTL and upgrade policy documented and tested
- A pilot with a small number of schools on testnet first

## How to influence this

Open an issue describing the problem you want solved, or comment on an existing one. See [CONTRIBUTING.md](CONTRIBUTING.md).
