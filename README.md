# Inventory Service

Inventory microservice for the Retail Microservices Saga capstone.

## Responsibilities
- Registers with Eureka as INVENTORY-SERVICE.
- Consumes inventory reservation requests from Kafka.
- Reserves stock transactionally and uses order ID for idempotency.
- Publishes reservation results.

## Local setup
Run: `mvn clean spring-boot:run`

- Service: INVENTORY-SERVICE
- Port: 7004
- Eureka: http://localhost:8761
- Inventory API: http://localhost:7004/inventory
- H2 console: http://localhost:7004/h2-console
- JDBC URL: `jdbc:h2:mem:inventorydb` (user `sa`, blank password)

## Authentication and authorization
Inventory Service independently validates the JWT signature, issuer (`http://localhost:7011`) and expiry. The `roles` claim is mapped to Spring Security roles.

- `GET /inventory`: CUSTOMER or ADMIN
- Other HTTP endpoints: denied unless explicitly added to the security rules.

Use `Authorization: Bearer <accessToken>`. The Gateway also validates the token, but direct service access is protected independently.

## Inventory API
`GET http://localhost:9191/inventory-service/inventory` through Gateway, or direct `GET http://localhost:7004/inventory`.

## Kafka
Request topic: `inventory-reservation-events`; result topic: `inventory-events`. Kafka event processing is internal and does not rely on HTTP JWTs.

Initial stock: Laptop 10, Mobile 20, Headphones 15. H2 is in-memory; JPA `ddl-auto=update`.
