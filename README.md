# SAHAYAK · Node.js edition

**A local prototype for WhatsApp medicine reminders and family check-ins.**

This repository contains the JavaScript/Node.js implementation of SAHAYAK, separate from the [Python/Flask implementation](https://github.com/mrritikray/sahayak). It explores medicine scheduling, patient confirmations and family notifications through a simulated messaging workflow.

`JavaScript` · `Node.js 22+` · `SQLite` · `WhatsApp integration`

## Features

- Patient and authorized family-member profiles.
- Multiple medicine schedules and automated reminder records.
- Explicit patient responses and no-response handling.
- Reminder history, demo simulator and family alerts.
- Optional WhatsApp integration using the official Meta API.

## Quick start

Requires Node.js 22 or newer and Git.

```powershell
git clone https://github.com/mrritikray/sahayak01.git
cd sahayak01
npm run setup
Copy-Item .env.example server\.env
```

Choose your own local admin password in `server/.env` before demonstrating. Open two terminals in the repository:

```bash
npm run dev:server
```

```bash
npm run dev:client
```

Open **http://localhost:5173** and sign in with the configured local admin account. The default demo mode simulates outbound messages without sending to real recipients.

## Tests and documentation

```bash
npm test
```

The [detailed setup guide](docs/DETAILED-SETUP.md) documents the original test suite, sample demo workflow, optional integration configuration and troubleshooting.

> **Project status:** Prototype for demonstration and learning, not a certified medical device, emergency-monitoring service, or production healthcare application. A missing response is an unconfirmed status, not medically verified non-adherence. Use fictional data and never commit credentials.

