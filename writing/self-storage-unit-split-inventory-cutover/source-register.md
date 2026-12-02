# Source register

| Source | Provenance and access | Use and limitation |
| --- | --- | --- |
| [PostgreSQL 18 transactions tutorial](https://www.postgresql.org/docs/18/tutorial-transactions.html) | Official PostgreSQL Global Development Group documentation, accessed December 2, 2026, HTTP 200. | Supports all-or-nothing updates within a transaction. It does not synchronize external channels or choose a valid unit layout. |
| [PostgreSQL 18 explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html) | Official PostgreSQL reference, accessed December 2, 2026, HTTP 200. | Explains conflicting row-level locks and concurrent writers. The common-footprint serialization and state design are original proposals. |
| [AWS transactional outbox guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) | AWS Prescriptive Guidance architecture reference, accessed December 2, 2026, HTTP 200. | Supports recording a state change and its event in one transaction, and treating duplicated and out-of-order deliveries explicitly. No deployment or channel capability is inferred. |
