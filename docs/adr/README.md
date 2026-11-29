# Architecture decision records

Short notes on decisions that shape the contract, why we made them, and what they cost. Each record is numbered and never rewritten. If a decision changes, add a new record that supersedes the old one.

| #                                              | Decision                                                   | Status   |
| ---------------------------------------------- | ---------------------------------------------------------- | -------- |
| [0001](0001-lock-each-payment-to-one-payee.md) | Lock each payment to one named payee                       | Accepted |
| [0002](0002-payee-can-reject-at-any-time.md)   | The payee can reject at any time, refunding the sender     | Accepted |
| [0003](0003-sender-sets-the-deadline.md)       | The sender sets the deadline, capped at 366 days           | Accepted |
| [0004](0004-admin-never-holds-funds.md)        | The admin manages the verified badge and never moves funds | Accepted |
| [0005](0005-events-are-public-api.md)          | Events are a public API with one topic key each            | Accepted |

To propose a new decision, copy the format of an existing record into a pull request and explain the context and trade offs.
