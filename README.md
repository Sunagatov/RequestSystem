# Request System

A Spring Boot application for managing requests and users through web pages and a REST API.

<p>
  <a href="https://buymeacoffee.com/lucky_1uck">
    <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
  </a>
</p>

## Features

- FreeMarker pages for listing users and requests and submitting new records.
- JSON CRUD endpoints for users and requests.
- PostgreSQL persistence with Spring Data JPA.
- Spring Security configuration and custom user-details integration.

## Stack

Java 8 · Spring Boot 2.2 · Spring MVC · FreeMarker · PostgreSQL · Maven

## Run locally

1. Install JDK 8, Maven and PostgreSQL.
2. Create a local database named `requestsystem` and review [script.sql](script.sql) for the supplied SQL setup.
3. Configure `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` for that database.
4. Start the application:

   ```bash
   mvn package
   mvn spring-boot:run
   ```

The default HTTP port is `8080`.

| Interface | Paths |
| --- | --- |
| Web pages | `/requests`, `/users` |
| REST collections | `/api/requests`, `/api/users` |
| Individual REST records | `/api/requests/{id}`, `/api/users/{id}` |

## Code map

- [Entities](src/main/java/com/zufar/requestsystem/entity) and [repositories](src/main/java/com/zufar/requestsystem/repository): stored data.
- [Services](src/main/java/com/zufar/requestsystem/service): application logic.
- [REST controllers](src/main/java/com/zufar/requestsystem/restcontroller) and [UI controllers](src/main/java/com/zufar/requestsystem/uicontroller): HTTP interfaces.
- [Templates](src/main/resources/templates): FreeMarker pages.
- [Security configuration](src/main/java/com/zufar/requestsystem/configuration/SecurityConfig.java): access rules.

Hibernate is configured with `ddl-auto=update`; use a dedicated local database.

## ☕ Support the project

If this project helps you learn or build, you can support its development.

<p>
  <a href="https://buymeacoffee.com/lucky_1uck">
    <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
  </a>
</p>
