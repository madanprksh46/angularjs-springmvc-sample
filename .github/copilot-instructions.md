# GitHub Copilot Instructions

This repository is a RESTful sample application using AngularJS/Bootstrap as the frontend and Spring MVC as the REST API producer.

## Project Structure

- **Backend**: Java 8 + Spring MVC + Spring Security + Spring Data JPA + Hibernate
- **Frontend**: AngularJS + Bootstrap
- **Build Tool**: Apache Maven
- **Application Server**: Embedded Tomcat 7 (via `mvn tomcat7:run`)

## Key Packages

- `com.hantsylabs.restexample.springmvc.api` — REST controllers
- `com.hantsylabs.restexample.springmvc.config` — Spring configuration classes
- `com.hantsylabs.restexample.springmvc.domain` — JPA entities
- `com.hantsylabs.restexample.springmvc.model` — DTOs (form/details models)
- `com.hantsylabs.restexample.springmvc.repository` — Spring Data JPA repositories
- `com.hantsylabs.restexample.springmvc.service` — Service layer
- `com.hantsylabs.restexample.springmvc.exception` — Custom exceptions

## Development Guidelines

- Follow existing Spring MVC patterns for new REST endpoints
- Use `@RestController` and standard HTTP methods (GET, POST, PUT, DELETE)
- Validation is done via JSR-303 annotations and `BindingResult`
- Exception handling is centralized in `RestExceptionHandler`
- Use Spring Data JPA repositories for database access
- Map between entities and DTOs using `DTOUtils`

## Running the Application

```bash
mvn tomcat7:run
```

Access at: http://localhost:8080/angularjs-springmvc-sample/

Swagger UI: http://localhost:8080/angularjs-springmvc-sample/swagger-ui.html

## Running Tests

```bash
mvn test
```
