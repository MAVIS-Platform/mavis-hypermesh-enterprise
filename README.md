# MAVIS HyperMesh Enterprise

Enterprise E-Commerce & FinTech storefront (10 Java 21 microservices + 6 stateful infra containers). Supports catalog browsing, real-time pricing, carts, stock reservation, saga checkout, fraud scoring, double-entry ledgering, and async notifications.

## System Context (C1)
- **Storefront Customer (PERSON):** Calls `api-gateway` (`HTTPS_REQUEST`) to browse catalog, preview cart, and checkout (`/api/v1/storefront/live-flow`, `/api/v1/checkout/live-flow`).
- **Store Operations Admin (PERSON):** Calls `api-gateway` (`HTTPS_REQUEST`) to monitor orders (`/api/v1/orders/overview`).
- **External Payment Gateway (EXTERNAL_SYSTEM):** Called by `payment-service` (`SERVICE_HTTP_CALL`) for card authorization & settlement.
- **External Notification & Webhook Provider (EXTERNAL_SYSTEM):** Called by `notification-worker` (`SERVICE_HTTP_CALL`) for order emails & webhooks.

## Microservices (C2 — Internal)
- `api-gateway`: Storefront BFF routing to `auth`, `catalog`, `cart`, `order`. *Down:* all traffic stops.
- `auth-service`: JWT & session verification (`postgres-core`, `redis-session`); called by `gateway`, `order`, `payment`. *Down:* login/APIs fail.
- `catalog-service`: Product catalog with price & stock (`pricing`, `inventory`, `postgres-core`, `redis-cache`); called by `gateway`, `cart`. *Down:* browsing breaks.
- `pricing-service`: Price quotes & discounts (`redis-cache`); called by `catalog`, `cart`, `order`. *Down:* quotes/checkout stall.
- `cart-service`: Cart state & checkout preview (`catalog`, `pricing`, `inventory`, `redis-session`); called by `gateway`. *Down:* cart fails.
- `order-service`: Checkout saga orchestrator calling `auth`, `pricing`, `inventory`, `payment`, `notification` (`postgres-orders`, `rabbitmq-broker`). *Down:* orders fail.
- `inventory-service`: Stock lookup & reservation (`postgres-core`, `redis-cache`); called by `catalog`, `cart`, `order`. *Down:* stock/checkout fail.
- `payment-service`: Payment auth & double-entry ledger calling `auth`, `fraud`, `notification` (`postgres-ledger`, `rabbitmq-broker`). *Down:* payments halt.
- `fraud-service`: Transaction risk scoring (`postgres-ledger`, `redis-cache`); called by `payment`. *Down:* payment approval blocks.
- `notification-worker`: Async event consumer & webhook sender (`postgres-orders`, `rabbitmq-broker`). *Down:* alerts delay only.

## Internal Infra (C2)
- `postgres-core`: Users, catalog, stock (`auth`, `catalog`, `inventory`).
- `postgres-orders`: Orders & alerts (`order`, `notification`).
- `postgres-ledger`: Ledger & risk (`payment`, `fraud`).
- `redis-cache`: Cache (`catalog`, `pricing`, `inventory`, `fraud`).
- `redis-session`: Sessions & carts (`auth`, `cart`).
- `rabbitmq-broker`: Events (`order`, `payment`, `notification`).
