# 0005: Events are a public API with one topic key each

Status: Accepted

## Context

The web app needs lists and history (all payments to a payee, all payments from a sender), which the contract cannot serve cheaply. An indexer has to rebuild that from events, so the event format is effectively an API.

## Decision

Every state change emits a `#[contractevent]` struct. The first topic is the snake case event name, and the second is the one key the event is about: the remittance `id` or the `payee` address. All other fields go in the data map. Event definitions live in one file, `events.rs`, and a test checks the topic names the indexer depends on.

## Consequences

- An indexer can filter by event name and key without decoding the data.
- Renaming an event or a field breaks the backend indexer, so such changes need a coordinated release. See [EVENTS.md](../EVENTS.md).
- Events carry enough data to rebuild every record, so the backend never has to call the contract to fill gaps.
