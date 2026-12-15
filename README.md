<div align="center">
  <h1>Request System</h1>
  <p><strong>📋 Manage requests and users through FreeMarker pages and a Spring Boot REST API.</strong></p>
  <p>
    <a href="#run-locally">🚀 Run locally</a> ·
    <a href="#code-map">🗂️ Code map</a> ·
    <a href="src/main/java/com/zufar/requestsystem/configuration/SecurityConfig.java">🛡️ Access rules</a> ·
    <a href="https://github.com/Sunagatov/RequestSystem/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="pom.xml"><img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-357A38?style=flat-square"></a>
    <a href="pom.xml"><img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://github.com/Sunagatov/RequestSystem/releases/latest"><img src="https://img.shields.io/github/v/release/Sunagatov/RequestSystem?style=flat-square&amp;logo=github&amp;label=Release" alt="Latest release"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

> 🕰️ **2020 project.** The instructions use the original toolchain. Use an isolated local environment.

<a name="release-files"></a>

## 📦 Release downloads

[Download the JAR](https://github.com/Sunagatov/RequestSystem/releases/download/v2026.12.15/RequestSystem-2026.12.15.jar) · [Release notes](https://github.com/Sunagatov/RequestSystem/releases/latest) · [SHA256SUMS](https://github.com/Sunagatov/RequestSystem/releases/download/v2026.12.15/SHA256SUMS)

Use Java 8 and an isolated PostgreSQL database. Set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `SPRING_SECURITY_USER_NAME` and `SPRING_SECURITY_USER_PASSWORD` before launching the JAR.

## 🧭 Compare the two interfaces

| Record | Browser view | JSON collection |
| --- | --- | --- |
| Requests | [/requests](src/main/java/com/zufar/requestsystem/uicontroller/RequestUIController.java) | [/api/requests](src/main/java/com/zufar/requestsystem/restcontroller/RequestController.java) |
| Users | [/users](src/main/java/com/zufar/requestsystem/uicontroller/UserUIController.java) | [/api/users](src/main/java/com/zufar/requestsystem/restcontroller/UserController.java) |

Create a fictional request through the form. With an authorised session, look up its ID in the JSON collection and compare the fields with the page. Follow [the request service](src/main/java/com/zufar/requestsystem/service/RequestService.java) to see how both interfaces reach persistence.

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
