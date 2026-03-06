# Share Car App

A Spring Boot microservices demo showcasing a **layered architecture with Java 10 modules**. The project demonstrates how to enforce clean architectural boundaries using the Java Platform Module System (JPMS) alongside a multi-module Maven build.

## Architecture

The application is split into three Maven modules, each with its own `module-info.java`:

| Module | Role | Dependencies |
|--------|------|--------------|
| **api** | REST controllers, service interfaces, DTOs | None |
| **service** | Business logic implementations | api |
| **app** | Spring Boot entry point, repository implementations | service |

Modules communicate through interfaces located in `spi` packages. The Java module system enforces that implementation details stay hidden — for example, `service` exports its `spi` package only to `app`.

## Tech Stack

- **Java 10** with JPMS (module-info.java)
- **Spring Boot 2.0.3** (Web, Context, Beans)
- **Apache Maven** (multi-module)
- **Jackson** for JSON serialization

## How It Works

The app exposes a simple Echo endpoint that demonstrates the full request flow across layers:

```
GET /echo/{message}
```

1. `EchoApi` (api) receives the request and delegates to `EchoService`
2. `DefaultEchoService` (service) calls `EchoRepository` and assembles the response
3. `DefaultEchoRepository` (app) returns the persisted/echoed message

## How to Run

1. Compile the project:
   ```bash
   mvn clean compile
   ```
2. Run the application using your IDE's Spring Boot run configuration, or:
   ```bash
   cd app && mvn spring-boot:run
   ```

