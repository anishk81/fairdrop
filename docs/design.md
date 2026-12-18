# FairDrop: design doc v1

## Problem
In a flash sale, thousands of buyers try to buy a small stock (e.g. 100 units) in the same second.
Naive systems "read stock, then write", so two buyers both see 1 left and both buy: oversell.
They also double-charge on retries, lose orders when a server crashes, and let bots take everything.

## Success bars (how I'll know it works)
- Zero oversells: 2,000 concurrent buyers for 100 units → exactly 100 orders, every run
- No double charges: duplicate requests or webhooks never create a second payment
- No lost orders: killing any service mid-sale loses nothing (checked by an invariant script)
- Latency: reserve call p99 < 300 ms at 2,000 concurrent buyers; then scale to 10,000+
- Fairness: buyers are admitted roughly in arrival order; per-user limit of 1 unit

## Components
- API (FastAPI): sale info, reserve, checkout, order status
- Redis: live stock counter + reservations with expiry (atomic via Lua), later the waiting room
- Postgres: source of truth for sales, orders, payments
- Fake payment provider: randomly slow, failing, or sending duplicate webhooks
- Later: Kafka (Redpanda) for events, Prometheus/Grafana for metrics

## Checkout flow
1. Buyer reserves → Redis atomically decrements stock and holds it for 5 min
2. Buyer pays with an idempotency key → payment provider
3. On success → order confirmed in Postgres; if unpaid after 5 min → stock returns

## Data model (Postgres)
- products(id, name, price_paise)
- sales(id, product_id, total_units, starts_at, ends_at)
- orders(id, sale_id, user_id, status[reserved|paid|expired|failed], idempotency_key UNIQUE, created_at)
- payments(id, order_id, status, provider_ref UNIQUE, amount_paise, created_at)
- Constraint: UNIQUE(sale_id, user_id) → one unit per user per sale