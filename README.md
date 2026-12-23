# Case study — In-store product catalog & ordering (PM)

**Role:** Product Manager  
**Context:** Retail eyewear — in-store staff app for browsing assortment, restock, and customer try-on orders  
**Note:** This is a **sanitized** public write-up for portfolio use. It describes patterns and decisions at a high level only. No proprietary specs, code, credentials, or internal documents are included.

---

## Problem

Store staff needed one application to:

1. Browse a trustworthy product catalog (product facts, price, availability)
2. Place restock and try-on orders that reach warehouse / ERP systems
3. Work across markets (multiple countries, languages, warehouses) without duplicating the whole catalog per country

Upstream master data, pricing, and stock each lived in different systems with different grains. The store app could not become a copy of every upstream table.

## What I owned as PM

- Clarified the **consumer boundary**: a shared product-data platform publishes a contract; the store app **projects** what it needs and may discard unused attributes
- Framed catalog as **three independent streams** joined for the store UI — not one “hydrated product” blob from the platform
- Prioritized delivery (try-on path ahead of restock where needed), backlog grooming, and open decisions (identity, environments, fulfillment assumptions)
- Produced continuity material for engineering and stakeholders (status, open topics, contacts, testing posture)

## Solution shape (high level)

```text
Sources (PIM / pricing / warehouse ATP)
        →  platform adapters
        →  domain events (product / price / stock)
        →  store-app projection DB
        →  BFF joins for this store
        →  SPA (restock + try-on)
```

Orders follow a separate path: store app persists the order, then an order service hands off to enterprise booking and warehouse systems. Catalog stock updates are not the same as place-order.

### Multi-market data model (illustrative)

One SKU is **not** stored four times as a full product per country.

| Store | Key | Example rows for one SKU |
|-------|-----|---------------------------|
| Product | SKU + **locale** | `de-DE`, `pl-PL` (language / content) |
| Price | SKU + **country** | `DE`, `AT`, `CH`, `PL` |
| Stock | SKU + **warehouse** | central warehouses as subscribed |

At read time the store’s session supplies country / locale; the backend joins on SKU. Stock may be aggregated or warehouse-scoped depending on product rules still being refined.

## Outcomes / artifacts (non-confidential)

- Shared vocabulary: platform publishes; app projects; unused fields are not “bugs”
- Clearer backlog split: identity / order path / environment readiness vs later features (assortment rules, glazability, international UX)
- Documented open decisions with owners and next steps for the team continuing the work

## Skills demonstrated

- Product discovery across platform + consumer app boundaries  
- Event-driven catalog thinking (grain, join keys, multi-market)  
- Stakeholder alignment (engineering, warehouse, pricing/PIM contacts)  
- Prioritization under incomplete environments and open architecture decisions  
- Handover / continuity for a successor team  

## What this repo is not

- Not the production application  
- Not internal ADRs, tickets, or designs  
- Not a claim of sole authorship of the engineering stack  

For interview depth, I can walk through trade-offs (why join in the consumer, why price is by country and stock by warehouse) without sharing employer-confidential material.

---

## Interactive demo

Fake UI (original code, fictional brand):  
https://anirudh-bhalla.github.io/store-catalog-demo/  
Repo: https://github.com/anirudh-bhalla/store-catalog-demo
