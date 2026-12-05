# MBB ya Kin architecture

[Project overview](../README.md) · [Frontend guide](../frontend/README.md)

This guide describes the implemented architecture during active development. See the [project status](../README.md#project-status) and [validation evidence](../README.md#validation) for the scope of local testing.

## System structure

```mermaid
flowchart LR
    Customer[WhatsApp customer] <--> Adapter[Messaging adapter]
    Operator[Operator or administrator] --> Web[Nginx and React]
    Web --> API[FastAPI and business domains]
    Adapter <--> API
    API --> DB[(PostgreSQL)]
    API --> Queue[(Redis)]
    Queue <--> Worker[Celery worker]
    Worker --> DB
    API -.-> AI[Optional AI adapter]
    Worker -.-> Adapter
```

FastAPI keeps the business domains in a single backend with explicit service boundaries. PostgreSQL stores durable business facts. Redis supports temporary state and asynchronous work. Human and AI actions use the same domain rules, and the conversation's current owner determines who can act.

## Domain ownership

| Domain | Owns | Code entry point |
| --- | --- | --- |
| Products | Product families, sellable variant identity, and catalog lifecycle | [Catalog service](../backend/app/modules/catalog/service.py) |
| Pricing | USD prices, USD/CDF exchange rates, and derived quotes | [Pricing service](../backend/app/modules/pricing/service.py) |
| Stock | Counts, availability, movements, and allocation | [Inventory service](../backend/app/modules/inventory/service.py), [allocation](../backend/app/modules/m7_conversion/order_allocation.py) |
| Orders | Drafts, accepted terms, and guarded fulfillment transitions | [Order drafts](../backend/app/modules/m7_conversion/order_drafts.py), [dispatch](../backend/app/modules/m7_conversion/order_dispatch.py) |
| Payments | Durable pending payment intents and their recorded terms | [Payment intents](../backend/app/modules/m7_conversion/payment_intents.py) |
| Customers | Customer identity, preferences, and opt-out | [Customer profile service](../backend/app/modules/customer_profile/service.py) |
| Inbox | Conversation history, ownership, replies, and escalation | [Operator conversations API](../backend/app/api/v1/operator_conversations.py) |

The read-only [Product Offer service](../backend/app/modules/product_offer/service.py) combines product identity, price, and stock availability for Inbox, order preparation, and [AI capabilities](../backend/app/ai/capabilities.py). A missing stock count remains unknown. Looking up an offer or preparing a draft leaves inventory unchanged.

## From conversation to order

1. An operator takes ownership of a conversation and uses Product Offer to verify what the customer can buy.
2. The operator prepares a single-line draft. The order service checks the product, price, stock availability, customer, and conversation state. The draft records the terms the customer must confirm.
3. A valid inbound confirmation binds the draft to one pending order. If terms have changed, the customer must confirm the new terms. A replay returns the existing result rather than creating a second order.
4. A payment intent records the selected method and accepted commercial terms. The intent starts pending and unverified. External provider initiation and settlement are outside this flow.
5. The guarded fulfillment path requires an eligible paid and allocated order. It moves through `confirmed → preparing → delivering → delivered`. Dispatch consumes the stock allocation and deducts physical stock once. Customer receipt is recorded separately from dispatch.

A [delivery issue](../backend/app/modules/m7_conversion/order_delivery_issues.py) can block receipt confirmation while an administrator reviews the incident. Issue triage leaves payment, stock, and order lifecycle facts unchanged. The [order acceptance report](bca2-slice5-validation.md) covers steps through pending order creation. Its recorded run left payments and inventory unchanged.

## Resilience and external integrations

- **Duplicate requests.** Order confirmation, payment intent creation, and guarded stock operations use persisted state or operation keys to prevent duplicate business effects.
- **Handoffs.** When a human takes over, authority checks prevent stale AI work from continuing the conversation. See the [conversation ownership validation](bca2-slice6-validation.md).
- **Delivery.** The app records reply acceptance separately from transport delivery. The [messaging recovery report](recovery/evidence/final_messaging_evidence.md) describes the controlled Baileys run.
- **Optional providers.** AI adapters sit behind provider-neutral capabilities. [Relance V2](../backend/app/modules/m6_relance/delivery.py) records follow-up state and uses an offline delivery contract. See [`.env.example`](../.env.example) for the default feature gates.

Use the [README validation table](../README.md#validation) to match each claim to its evidence.
