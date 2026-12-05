# MBB ya Kin

MBB ya Kin is a WhatsApp-first commerce and customer operations platform for teams in the Democratic Republic of the Congo. It brings customer conversations, product availability, pricing, and order acceptance into one operator workspace. The design accounts for intermittent connectivity and power interruptions.

## Project status

**MBB ya Kin is in active development.** The capabilities below describe the current GitHub code. Local tests and controlled runs cover specific workflows, including order confirmation, the operator Inbox, and messaging recovery. A live pilot and production deployment have yet to be validated. Live payment settlement and automated customer follow-up are outside the current validated scope.

## What an operator can do

In the React Inbox, an operator can take ownership of a conversation, look up an offer, and prepare a single-line order draft for one product variant. MBB reads the product variant, current price, and stock availability from their respective domains. The customer confirms the exact terms. A valid confirmation creates one pending order, and replaying it does not create another.

| Area | Implemented capability | Current limits |
| --- | --- | --- |
| Products, Pricing, and Stock | Product families and sellable variants, USD prices and derived Congolese franc (CDF) quotes, availability, and audited inventory operations | Administrators manage exact quantities and manual exchange rates. Automatic rate refresh is off by default. |
| Inbox and Customers | Conversation ownership, replies, notes, escalation, offer lookup, order drafts, customer records, and opt-out from verified inbound evidence | Inbox masks phone identity. An accepted reply still requires separate delivery evidence. |
| Orders and Payments | Order acceptance, provider-independent pending payment intents, and guarded preparation, dispatch, and receipt confirmation for eligible paid and allocated single-line orders | Order acceptance creates a pending order. Payment verification and stock allocation are separate steps. External settlement is outside the current payment flow. |
| AI and Relance | Optional AI-assisted search, draft preparation, and human handoff. Relance (customer follow-up) has an offline V2 delivery contract. | AI providers are disabled by default. Relance V2 has no live sender wiring. |

## Architecture

MBB is a modular monolith. FastAPI hosts the business domains, PostgreSQL stores authoritative business records, Redis supports temporary state and queues, and Celery runs selected background jobs. Nginx serves the React workspace and proxies its API calls over the same HTTPS origin. Messaging and AI providers connect through adapters.

For domain ownership, the order lifecycle, and the main code entry points, see the [current architecture](docs/architecture.md).

## Validation

| Evidence | What it covers |
| --- | --- |
| [Local runtime](docs/recovery/evidence/final_local_runtime_evidence.md) and [messaging recovery](docs/recovery/evidence/final_messaging_evidence.md) | Historical isolated startup and recovery, including controlled WhatsApp inbound-to-fallback delivery through Baileys. |
| [HTTPS Inbox](docs/bca2-slice3-validation.md) | Local browser authentication, ownership, reply acceptance, internal notes, and escalation. |
| [Order acceptance](docs/bca2-slice5-validation.md) | Customer confirmation and replay through one pending order and its read API, using a scripted AI adapter and no external effects. |
| [Conversation ownership](docs/bca2-slice6-validation.md) | Local integration checks for handoff and protection against work from a previous owner. |
| [Products → Stock → Inbox regression runner](scripts/run_products_stock_inbox_e2e.py) | A repeatable browser check covering catalog, pricing, stock, offer lookup, permissions, and customer and order navigation. |

Each report applies to the revision and conditions it records. The protected `local-stabilized-v1` tag identifies the local recovery baseline. The baseline and the evidence below apply to local validation.

## Develop locally

Use Python 3.12, a Node 22 release supported by the frontend dependencies, and Docker Compose v2 for isolated infrastructure.

1. Copy [`.env.example`](.env.example) to `.env` if needed. Keep external effects and scheduling disabled for local validation.
2. Provision the secret files required by the Compose services you select. [`scripts/init_secrets.sh`](scripts/init_secrets.sh) creates some placeholders. Supply missing files and replace placeholders before startup. Keep credentials and `secrets/` contents out of Git.
3. Use a disposable PostgreSQL database. The checked-in [database initialization script](scripts/init_db.sql) expects the database name `mbb`.
4. Install test dependencies from `backend/`.

   ```powershell
   python -m venv venv
   .\venv\Scripts\python.exe -m pip install -r requirements-test.txt
   ```

5. Follow the [frontend guide](frontend/README.md) for dependency installation, checks, and authenticated HTTPS setup. Use the required services from [base Compose](docker-compose.yml) and the relevant override. The [development override](docker-compose.dev.yml) adds Baileys and debug ports.

With Docker running, frontend and backend test dependencies installed, and Playwright Chromium cached, run the disposable browser regression from the repository root.

```powershell
python scripts/run_products_stock_inbox_e2e.py
```

Focused PostgreSQL suites use fixture-specific database settings. For example, the commerce browser API suites use `AI2B_TEST_DATABASE_URL`. Check fixture requirements and report skipped tests. See [repository development rules](AGENTS.md).

## Documentation

- [Current architecture](docs/architecture.md) covers the operating model, key workflows, and code map.
- [Frontend guide](frontend/README.md) covers the React workspace, local checks, and browser authentication.
- [Project foundation](Documentation/Project%20Definition%20%26%20Foundation.md), [goals](Documentation/Goal%20Statement.md), and [roadmap](Documentation/Implementation%20Roadmap%20%26%20Workflow.md) record the original lead-nurturing initiative and its targets.

The repository describes MBB as an internal project. See the [license file](LICENSE).
