# EventSupply

**Event Supply** is an automated Mobile Legends: Bang Bang (MLBB) digital top-up storefront paired with **Event IQ**, an interactive event strategy and recharge optimization hub. 

Built as both a live micro-commerce platform and a production-grade full-stack engineering project, the system combines fast UPI checkout and real-time player ID verification with idempotent webhook processing, automated supplier failover, and player spending analytics.

-------------------------------------------------------------------------------------------------------------------------------------------------

## Key Features

### Storefront (`Event Supply`)
* **Instant Pre-Checkout IGN Verification:** Validates Player ID and Zone ID against the fulfillment API prior to payment to display the exact in-game nickname and eliminate wrong-account top-ups.
* **Hybrid Guest + 1-Tap Account Flow:** Supports frictionless guest checkout while allowing buyers to link a Google account to save Player IDs, view order receipts, and track lifetime spending.
* **Player Spending & Milestone Ledger:** Tracks total diamonds stacked per event phase, monthly INR spend, and loyalty rewards (automatic discount every 5th completed order).
* **Live Fulfillment Telemetry:** Displays real-time API operational status and average delivery latency calculated from completed order timestamps.

### Content & Strategy Hub (`Event IQ` — `/iq`)
* **Interactive Event Recharge Optimizer:** Calculates the lowest-cost pack combination (e.g., Weekly Diamond Pass + 86 Diamonds) to hit 100, 250, 500, or 1,000-diamond skin event milestones, with 1-click checkout population.
* **Embedded Quick-Recharge Cards:** Allows readers browsing Starlight value breakdowns or phase recharge guides to initiate an order without leaving the article.

### Backend & Reliability Engineering
* **Idempotent Webhook Pipeline:** Enforces database-level uniqueness on `gateway_payment_id` before dispatching top-up API calls so duplicate gateway callbacks never trigger double fulfillment.
* **Automated Supplier Failover (Circuit Breaker):** Routes orders to the primary fulfillment API (`Topix`) by default and fails over to the secondary provider (`BlueBuff`) if consecutive 5xx errors or balance thresholds occur.
* **Dynamic Stock & Margin Guardrails:** Background worker polls wholesale wallet balances every 60 seconds, automatically marking packs out of stock when available balance drops below `(pack_cost + safety_buffer)` and dispatching Telegram/Discord alerts.
* **Internal Admin Console (`/admin`):** Monitors live wholesale USD balance, webhook latency, fulfillment success rates, per-cycle unit economics, and manual provider overrides.

-------------------------------------------------------------------------------------------------------------------------------------------------

## System Architecture

[Client: Next.js / React on Cloudflare Pages]
       │
       ├── 1. POST /api/verify-player ──────────► [Topix /checkid API] (Returns IGN)
       │
       ├── 2. POST /api/checkout/create ────────► [Payment Gateway (UPI/Cards)]
       │                                                 │
       │                                      3. Signed Webhook (payment.captured)
       │                                                 ▼
       └── 4. GET /api/orders/:id ◄───────────── [Node.js / Express API (Static IPv4)]
                                                         │
                                         ┌───────────────┴───────────────┐
                                         ▼                               ▼
                              [PostgreSQL (Supabase)]         [Fulfillment Router]
                               - Idempotency Locks             ├── Primary: Topix API
                               - Order & Ledger State          └── Fallback: BlueBuff API
                               - Dynamic SKU Stock
