# store-service Wiki

Welcome to the technical documentation of **store-service**, the catalogue microservice of **ShopLoc**, a multi-city local commerce platform with click & collect, loyalty and merchant tools.

## What this service does

store-service owns everything about shops and what they sell:

- Shops and their catalogue (products and services)
- Stock levels
- Customers' favourite shops (only the customer id is stored)
- A REST API used by the front end and by `order-service`

## Quick facts

| | |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4, Spring Data JPA |
| Database | PostgreSQL |
| API documentation | Swagger UI (OpenAPI) |
| Build | Maven |
| CI/CD | GitHub Actions |
| Repository | [shoploc-athena/store-service](https://github.com/shoploc-athena/store-service) |

## Pages

- [[Getting started]]: run the service locally
- [[API]]: endpoints, Swagger and request examples
- [[Data model]]: tables and fields
- [[Decisions]]: technical choices and their reasons

## Related repositories

| Repository | Purpose |
|---|---|
| `user-service` | Accounts, roles, authentication, loyalty |
| `order-service` | Cart, orders, payment, pick-up |
| `notification-analytics-service` | Notifications, statistics and reports |
| `shoploc-frontend` | Web application |
| `shoploc-infra` | Docker Compose, diagrams and project-wide documentation |

## Contributing

Read the [contributing guide](https://github.com/shoploc-athena/store-service/blob/develop/CONTRIBUTING.md) before opening a pull request: branch names, commit messages, review rules.
