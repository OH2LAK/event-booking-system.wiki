# Development

Contributions are welcome: bug reports, documentation fixes, translation improvements and code. The repository is <https://github.com/OH2LAK/event-booking-system>.

## Run it locally

```bash
npm install
# needs a PostgreSQL; the schema is applied automatically on start
DATABASE_URL=postgres://user:pass@localhost:5432/vushf ADMIN_PASSWORD=secret SESSION_SECRET=x node src/server.js
```

Or use Docker Compose ([Quick Start](Quick-Start)). `npm run seed-demo` fills an empty database with a fictional event.

## Tests

```bash
npm run test:unit        # currency, SMS and webhook-safety unit tests, no database needed
npm run check-locales    # validates the translation files in src/locales/

# end-to-end against a running instance (creates TEST* bookings; use a throwaway database)
BASE_URL=http://localhost:3000 ADMIN_PASSWORD=secret SETUP_PASSWORD=other node tests/smoke.js

# API and webhooks (the SERVER needs API_WEBHOOK_ALLOW_PRIVATE=1 so it may call the test receiver)
BASE_URL=http://localhost:3000 ADMIN_PASSWORD=secret SETUP_PASSWORD=other node tests/api.js
```

Both end-to-end scripts also test the event shutdown when `SMOKE_ALLOW_SHUTDOWN=1` is set. **That erases all data**, so use it only on a throwaway database. The hosting platform has its own test: `cd platform && npm test` (needs a Postgres, or `embedded-postgres`).

## Code map

| Path | What |
| --- | --- |
| `src/server.js` | Express app: pages, the RPC endpoint used by the pages, the public API mount |
| `src/service.js` | Booking logic: availability, creating and changing bookings |
| `src/pricing.js`, `src/settings.js`, `src/currency.js` | Prices, admin-editable settings, currencies |
| `src/emails.js`, `src/sms.js` | Notifications |
| `src/pages.js` | HTML pages (a server-side template with inline client code) |
| `src/report.js`, `src/reportRoutes.js` | Report and check-in tool |
| `src/api.js`, `apiModel.js`, `apiKeys.js`, `webhooks.js`, `openapi.js` | Public API, keys, webhooks, OpenAPI description |
| `src/gdpr.js`, `src/privacy.js` | Export, erasure, retention, shutdown |
| `src/i18n.js`, `src/locales/*.json` | Translations |
| `public/` | Browser scripts for the setup cards (`admin-*.js`) and the RPC shim |
| `db/schema.sql` | Database schema; every statement is idempotent and applied at start |
| `platform/`, `infra/`, `site/`, `demo/` | Hosting platform, Terraform, project website, public demo |

The pages talk to the server through `/api/rpc/<method>` with a session cookie (admin and setup roles). The public REST API is separate: `/api/v1` with bearer keys. Both call the same functions in `src/service.js`, so the rules (capacity, pricing, emails) are the same everywhere.

## Translations

Each language is one flat JSON file in `src/locales/`, with the keys in the same order as `en.json`. Every language except the partial ones must contain every key; `npm run check-locales` tells what is missing. To translate with a spreadsheet:

```bash
npm run export-locales    # writes a CSV with all languages
npm run import-locales    # reads the edited CSV back into the JSON files
```

To add a language: copy `en.json`, translate it, add the code to `LANGS` in `src/i18n.js` and to the list in `scripts/locales.js`, and run the check. See [Languages](Languages).

## The API description

`npm run openapi` regenerates `docs/openapi.json` from `src/openapi.js`. Run it after changing the API, and update [API Reference](API-Reference) and `docs/API.md` together.

## Documentation

The in-repository documents are in `docs/` (admin guide, database reference, GDPR, languages, currencies, API). This wiki is the friendlier front door; if they disagree, check the code and fix both.
