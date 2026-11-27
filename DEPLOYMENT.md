# AGENT deployment plan

Project: fluent-fortress-461617-j2. Proposed service: algo-bot, us-central1.

Paper mode only until data quality, persistent accounting, exchange calendar, risk controls and broker authorization are verified. Never store credentials in Git. Use Secret Manager and authenticated Cloud Run requests. Use Firestore for durable state and transactional idempotency. Configure Cloud Scheduler only after endpoint testing. Live broker integration is not established.
