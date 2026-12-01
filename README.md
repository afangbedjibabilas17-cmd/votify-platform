# VOTIFY

Initial Railway deployment package for the existing VOTIFY demo interface.

## Run locally

Requires Node.js 20 or later.

```bash
npm start
```

Open http://localhost:3000

Health check: http://localhost:3000/health

## Important status

This first deployment only hosts the supplied demonstration interface. The current interface stores its demo state in the browser (`localStorage`) and includes simulated voting/payment flows. It is **not yet a production voting or payment system**.

Before real use, the project needs a server-side API, PostgreSQL persistence, authenticated organizer/admin accounts, verified payment-provider callbacks, idempotent payment processing, vote integrity controls, audit logs, backups, and security testing. Never commit passwords, API keys, payment secrets, or real personal data to this repository.
