# Deployment

How to build, deploy and check the RemitSure contract. Testnet only for now: the contract is not audited.

## Prerequisites

- Rust from `rust-toolchain.toml` with the `wasm32v1-none` target: `rustup target add wasm32v1-none`
- Stellar CLI 28 or newer: `stellar version`

## Build

```bash
make check    # format, clippy, tests and the WASM build, exactly what CI runs
```

The WASM lands in `target/wasm32v1-none/release/remitsure_remittance.wasm`. Note its hash, so anyone can compare it with the deployed contract:

```bash
shasum -a 256 target/wasm32v1-none/release/remitsure_remittance.wasm
```

## Deploy to testnet

```bash
make deploy-testnet    # builds the WASM, then runs scripts/deploy-testnet.sh
```

The script expects a built WASM. It creates and funds the `remitsure-admin` identity with friendbot if it does not exist, deploys the WASM with that identity as admin (the constructor takes `--admin`), and prints the new contract id. Override the identity or network with `STELLAR_IDENTITY` and `STELLAR_NETWORK`, see `.env.example`.

Back up the admin secret (`stellar keys show remitsure-admin`) somewhere safe. It is the only key that can manage verified badges.

## After deploying

1. Put the contract id in the backend (`REMITSURE_CONTRACT_ID`) and the frontend (`NEXT_PUBLIC_REMITSURE_CONTRACT_ID`).
2. Set the backend's `INDEXER_START_LEDGER` to the deploy ledger, so the indexer backfills from the start.
3. Update the contract id in the README and in [EVENTS.md](EVENTS.md).

## Smoke test on testnet

```bash
C=<contract id>
XLM=CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC   # native XLM on testnet
stellar keys generate payee --network testnet --fund
stellar keys generate sender --network testnet --fund
PAYEE=$(stellar keys address payee); SENDER=$(stellar keys address sender)

stellar contract invoke --id $C --source-account payee --network testnet -- \
  register_payee --payee $PAYEE --name "Test School" --category School
stellar contract invoke --id $C --source-account sender --network testnet -- \
  send --sender $SENDER --payee $PAYEE --token $XLM --amount 10000000 \
  --reference "Smoke test" --expires_at $(( $(date +%s) + 86400 ))
stellar contract invoke --id $C --source-account payee --network testnet -- claim --id 1
stellar contract invoke --id $C --source-account sender --network testnet -- get_remittance --id 1
```

The last call should show `"status":"Claimed"`. A scripted version is tracked in [#16](https://github.com/remitsure/remitsure-contracts/issues/16).

## Upgrades

The contract has no upgrade function yet ([#7](https://github.com/remitsure/remitsure-contracts/issues/7)). A fix means deploying a new contract and pointing the backend and frontend at it. Pending remittances on the old contract stay claimable and refundable there.
