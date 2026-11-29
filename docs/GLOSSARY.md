# Glossary

Terms used across the RemitSure contract, backend and frontend.

| Term           | Meaning                                                                                                                                  |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Remittance     | Money a sender locks in the contract for one payee. It has an id, an amount, a reference, a deadline and a status.                       |
| Sender         | The person who sends and locks the money. Usually someone abroad paying a bill back home.                                                |
| Payee          | The school, landlord, hospital or utility the money is for. It registers once and is the only address that can claim.                    |
| Reference      | Free text saying what the money is for, for example "Term 1 fees, Ada Obi, JSS2". Up to 96 bytes. Shown to the payee and on the receipt. |
| Deadline       | `expires_at`, the unix time until which the payee can claim. After it, the sender can refund.                                            |
| Claim          | The payee collects a pending remittance before the deadline.                                                                             |
| Reject         | The payee turns a pending remittance down. The money goes straight back to the sender.                                                   |
| Refund         | The sender takes back a remittance that was not claimed by the deadline.                                                                 |
| Pending        | Funds are locked and waiting for the payee. The only status that can change.                                                             |
| Receipt        | The public record of a remittance: who sent it, to whom, for what, and how it ended, with transaction links.                             |
| Verified badge | A flag the admin sets after checking a payee off chain. Informational only, unverified payees can still receive.                         |
| Admin          | The address that manages verified badges. It cannot move funds.                                                                          |
| Category       | The kind of payee: School, Landlord, Hospital, Utility or Other.                                                                         |
| Token          | The Stellar asset contract used for payment, for example native XLM on testnet or USDC.                                                  |
| Stroop         | The smallest unit of XLM and of most Stellar assets. 1 XLM is 10,000,000 stroops. Amounts in the contract use this unit.                 |
| TTL            | Time to live of a storage entry on Soroban, in ledgers. Entries that are not extended are archived.                                      |
| Indexer        | The part of the backend that reads contract events from RPC and stores them in Postgres.                                                 |
| Anchor         | A regulated Stellar service that converts between tokens and local currency (SEP-24). Planned for payee cash out.                        |
