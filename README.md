# spring-boot-r2dbc-demo

[![Java CI with Maven](https://github.com/hendisantika/spring-boot-r2dbc-demo/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/spring-boot-r2dbc-demo/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?logo=springboot)
![Dependabot](https://img.shields.io/badge/Dependabot-enabled-025E8C?logo=dependabot)

Demo project for **Spring Boot Reactive** using **Spring WebFlux** and **Spring Data R2DBC** with **PostgreSQL**.

## Tech Stack

| Component            | Version / Library                               |
|----------------------|-------------------------------------------------|
| Java                 | 25 (Temurin / Corretto)                         |
| Spring Boot          | 4.2.0                                           |
| Web                  | Spring WebFlux (Reactor Netty)                  |
| Data access          | Spring Data R2DBC + `r2dbc-postgresql`          |
| Database migration   | Flyway (`src/main/resources/db/migration`)      |
| Database             | PostgreSQL                                      |
| API documentation    | springdoc-openapi (Swagger UI)                  |
| Build tool           | Maven Wrapper (Maven 3.10.x)                    |
| Others               | Lombok, Spring Boot DevTools                    |

## Prerequisites

- JDK **25**
- PostgreSQL running on `localhost:5432` with a database named `spring_reactive`
- (Optional) Docker, to spin up PostgreSQL quickly:

```shell
docker run -d --name postgres-r2dbc \
  -e POSTGRES_PASSWORD=hendi34 \
  -e POSTGRES_DB=spring_reactive \
  -p 5432:5432 postgres:17
```

Connection settings live in `src/main/resources/application.yml` (`spring.r2dbc.*` and `spring.flyway.*`).

## Build & Run

```shell
# clone
git clone https://github.com/hendisantika/spring-boot-r2dbc-demo.git
cd spring-boot-r2dbc-demo

# build & run tests
./mvnw clean verify

# run the application
./mvnw spring-boot:run
```

The application starts on <http://localhost:8080>.

## API Endpoints

### Students — `/api/v1/students`

| Method   | Path                                 | Description                                   |
|----------|--------------------------------------|-----------------------------------------------|
| `GET`    | `/api/v1/students`                   | Stream all students (`text/event-stream`)     |
| `GET`    | `/api/v1/students/{id}`              | Get a student by id                           |
| `POST`   | `/api/v1/students`                   | Create a student                              |
| `GET`    | `/api/v1/students/filter?name=...`   | Filter students by name                       |
| `DELETE` | `/api/v1/students/{id}`              | Delete a student by id                        |

Sample request:

```shell
curl -X POST http://localhost:8080/api/v1/students \
  -H 'Content-Type: application/json' \
  -d '{"firstname":"Hendi","lastname":"Santika","age":30}'
```

### Customers — `/customers`

| Method | Path                | Description                                         |
|--------|---------------------|-----------------------------------------------------|
| `GET`  | `/customers`        | List all customers                                  |
| `GET`  | `/customers/search` | Search customers by example (query params = fields) |

## API Documentation

- Swagger UI: <http://localhost:8080/swagger-ui>
- OpenAPI spec: <http://localhost:8080/v3/api-docs>

## Continuous Integration

GitHub Actions workflow [`.github/workflows/maven.yml`](.github/workflows/maven.yml):

- Builds and tests the project with **JDK 25 (Temurin)** on every push and pull request to `main`.
- Submits the Maven dependency graph to GitHub on push to `main` (improves Dependabot alerts).

## Dependency Updates

[Dependabot](.github/dependabot.yml) keeps dependencies up to date:

- **Maven** — daily, with grouped PRs for Spring Boot, springdoc, database drivers, test libraries and Maven plugins.
- **GitHub Actions** — weekly, grouped into a single PR.

## Author

**Hendi Santika**

- Link: [s.id/hendisantika](https://s.id/hendisantika)
- Telegram: [@hendisantika34](https://t.me/hendisantika34)
