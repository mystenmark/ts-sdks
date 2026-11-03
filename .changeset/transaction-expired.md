---
'@mysten/sui': minor
---

Add the `TransactionExpired` execution error, which Sui returns when a transaction's consensus commit timestamp is after the `max_timestamp` of its `ValidDuring` or `Validity` expiration. Raise `MAX_PROTOCOL_VERSION` to 141.
