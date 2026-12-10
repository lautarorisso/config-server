# Config Server

Spring Cloud Config Server for the [Incident Management System](https://github.com/lautarorisso/incident-management-system). It holds the configuration of every service in that system and serves it to them at startup.

> **Not a standalone project.** It is part of the Incident Management System and is deployed together with it. That repository includes this one as a Git submodule (`services/config-server`) and its Docker Compose builds and starts it next to the other services. To run the system, follow the [Incident Management System quick start](https://github.com/lautarorisso/incident-management-system#quick-start); you don't need to clone this repository on its own.

## How it works

- Runs on port `8888` with the `native` profile: the configuration is the YAML files at the root of this repository, one per service, named after its `spring.application.name`.
- Registers in Eureka (`discovery-service`), and the services find it there: they use `spring.config.import: "optional:configserver:"` with discovery, so they pull their configuration from it when it is up.
- Values that change per environment (database, RabbitMQ, Keycloak) stay as `${VARIABLE:default}` placeholders, filled from each service's environment in Docker Compose.

| File | Service |
|------|---------|
| `api-gateway.yaml` | API Gateway: routes and JWT validation with Keycloak |
| `discovery-service.yaml` | Eureka server |
| `incident-service.yaml` | Incidents: PostgreSQL, Flyway, RabbitMQ, JWT |
| `notification-service.yaml` | Notifications: MongoDB, RabbitMQ, mail |
| `user-service.yaml` | Users and teams: PostgreSQL, Flyway, JWT |

## Changing the configuration

Edit the service's YAML file and commit it here. Then, in the Incident Management System repository, move the submodule to the new commit (`git -C services/config-server pull` and commit the updated `services/config-server`) and rebuild: `docker compose up -d --build config-server`, then restart the affected service.

## Running it alone

Only useful to work on the server itself. Requires Java 21.

```bash
./mvnw test                                   # context test
CONFIG_DIR=./ ./mvnw spring-boot:run          # serves the YAML files in this folder
curl http://localhost:8888/incident-service/default
```

Without a Eureka server at `EUREKA_URI` (default `http://localhost:8761/eureka/`) it logs registration errors but still serves the configuration.

## Stack

Java 21 · Spring Boot 3.5 · Spring Cloud 2025.0 (Config Server, Eureka client)

## License

[MIT](LICENSE)
