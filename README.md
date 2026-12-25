# MAVIS HyperMesh Enterprise

Enterprise E-Commerce & FinTech Microservices Platform (16-container mesh: 10 Java 21 microservices and 6 stateful infrastructure containers), built to demonstrate and stress-test **MAVIS Studio Live** at platform scale.

## System Context (C1)

### Users (PERSON)
- **Storefront Customer** (`HTTPS_REQUEST` -> `api-gateway`): Browses the product catalog (`/api/v1/catalog/browse`), previews the shopping cart, and runs checkout (`/api/v1/storefront/live-flow`, `/api/v1/checkout/live-flow`).
- **Store Operations Admin** (`HTTPS_REQUEST` -> `api-gateway`): Monitors order overviews (`/api/v1/orders/overview`) and oversees storefront operations.

### External Systems (EXTERNAL_SYSTEM)
- **External Payment Gateway** (`payment-service` -> `SERVICE_HTTP_CALL`): Authorizes card payments and settles external payment transactions.
- **External Notification & Webhook Provider** (`notification-worker` -> `SERVICE_HTTP_CALL`): Delivers outbound order confirmation emails and webhook notifications.

## Containers (C2 — Internal to System Boundary)

All containers below are internal to **MAVIS HyperMesh Enterprise** (declared in `docker-compose.yml`).

### Microservices (Java 21)
- `api-gateway`: Edge API Gateway & Storefront BFF routing traffic to `auth-service`, `catalog-service`, `cart-service`, and `order-service`.
- `auth-service`: Shared identity, JWT, and session verification.
- `catalog-service`: Product catalog aggregation using pricing and inventory.
- `pricing-service`: Real-time price quoting and discount calculations.
- `cart-service`: Shopping cart state and checkout preview.
- `order-service`: Core order orchestrator and saga coordinator.
- `inventory-service`: Stock lookup and reservation management.
- `payment-service`: Payment authorization and double-entry ledger.
- `fraud-service`: Transaction fraud scoring and risk checks.
- `notification-worker`: Async event consumer and webhook dispatcher.

### Internal Stateful Infrastructure
- `postgres-core`: PostgreSQL database for identity, catalog, and inventory.
- `postgres-orders`: PostgreSQL database for orders and notification state.
- `postgres-ledger`: PostgreSQL database for payment ledger and fraud checks.
- `redis-cache`: Redis cache for catalog, pricing, inventory, and fraud.
- `redis-session`: Redis store for user sessions and shopping carts.
- `rabbitmq-broker`: RabbitMQ broker for async order, payment, and notification events.

## Runtime & Observability
- **18 inter-service HTTP + 12 infra links** (depth-4 chains, diamond fan-out/in, shared auth/pricing/inventory hubs).
- **OTel tracing:** `GET /api/v1/storefront/live-flow` spans all 10 services (`<75MB` RAM/JVM).
