# Events

Events are the contract's public API for anything that reads the chain, starting with the [remitsure-backend](https://github.com/remitsure/remitsure-backend) indexer. They are defined in [`contracts/remittance/src/events.rs`](../contracts/remittance/src/events.rs). Changing a name or a field is a breaking change and needs a matching change in `remitsure-backend/src/indexer/events.ts`.

## How they are encoded

Each event is declared with `#[contractevent]`, which produces this shape on chain:

- **First topic:** the struct name in snake case, as a `Symbol`. For example `RemittanceSent` becomes `remittance_sent`.
- **Further topics:** fields marked `#[topic]`, in order. Every RemitSure event except `admin_changed` has exactly one, either the remittance `id` (`u64`) or the `payee` (`Address`).
- **Data:** a map of the remaining fields, keyed by field name as a `Symbol`.

Value types:

| Rust type  | On chain        | Notes                                                                                                    |
| ---------- | --------------- | -------------------------------------------------------------------------------------------------------- |
| `Address`  | `ScAddress`     | `G...` for accounts, `C...` for contracts                                                                |
| `u64`      | `U64`           | Ids and unix timestamps in seconds                                                                       |
| `i128`     | `I128`          | Amounts in the token's smallest unit (7 decimals for XLM and USDC). Keep as a string or bigint off chain |
| `String`   | `String`        | UTF 8                                                                                                    |
| `bool`     | `Bool`          |                                                                                                          |
| `Category` | `Vec([Symbol])` | Unit enum variants encode as a one element vec, for example `["School"]`                                 |

The test `event_topics_match_the_indexer` in [`test.rs`](../contracts/remittance/src/test.rs) fails if a topic name changes.

## Reference

### `payee_registered`

Emitted by `register_payee`.

| Part  | Field      | Type       |
| ----- | ---------- | ---------- |
| Topic | `payee`    | `Address`  |
| Data  | `name`     | `String`   |
| Data  | `category` | `Category` |

### `payee_verified`

Emitted by `set_verified`, both when the badge is added and when it is removed.

| Part  | Field      | Type      |
| ----- | ---------- | --------- |
| Topic | `payee`    | `Address` |
| Data  | `verified` | `bool`    |

### `remittance_sent`

Emitted by `send` after the funds have moved into the contract.

| Part  | Field        | Type      | Notes                                 |
| ----- | ------------ | --------- | ------------------------------------- |
| Topic | `id`         | `u64`     | Starts at 1, increases by one         |
| Data  | `sender`     | `Address` |                                       |
| Data  | `payee`      | `Address` |                                       |
| Data  | `token`      | `Address` | Token contract (SAC for XLM or USDC)  |
| Data  | `amount`     | `i128`    |                                       |
| Data  | `reference`  | `String`  | What the money is for, up to 96 bytes |
| Data  | `expires_at` | `u64`     | Claim deadline, unix seconds          |

### `remittance_claimed`

Emitted by `claim`. The funds went to the payee.

| Part  | Field    | Type      |
| ----- | -------- | --------- |
| Topic | `id`     | `u64`     |
| Data  | `payee`  | `Address` |
| Data  | `amount` | `i128`    |

### `remittance_rejected`

Emitted by `reject`. The funds went back to the sender.

| Part  | Field    | Type      |
| ----- | -------- | --------- |
| Topic | `id`     | `u64`     |
| Data  | `payee`  | `Address` |
| Data  | `amount` | `i128`    |

### `remittance_refunded`

Emitted by `refund` after the deadline. The funds went back to the sender.

| Part  | Field    | Type      |
| ----- | -------- | --------- |
| Topic | `id`     | `u64`     |
| Data  | `sender` | `Address` |
| Data  | `amount` | `i128`    |

### `admin_changed`

Emitted by `set_admin`. It has no topic besides its name.

| Part | Field       | Type      |
| ---- | ----------- | --------- |
| Data | `old_admin` | `Address` |
| Data | `new_admin` | `Address` |

## Reading events yourself

With the Stellar CLI:

```bash
stellar events --network testnet --start-ledger <ledger> \
  --id CBMGPXSBSDKU55QGZTILUOZLUB5IBVBQ2YLJPXDYYCR6CXV42W7LABKF --output pretty
```

With RPC directly, call `getEvents` with a `contract` filter for the contract id. Soroban RPC keeps roughly the last 7 days of events, so anything that needs full history must store events as it goes, which is what the backend indexer does.
