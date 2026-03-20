# Lab 5 - Layered RESTful Backend (Spring Boot + JPA)

## Overview
- Spring Boot 3 (Java 17)
- Spring Data JPA
- H2 in-memory database
- REST API for Product entity
- Input validation via `jakarta.validation`
- Global exception handling via `@RestControllerAdvice`
- Cleanup architecture: controller → service → repository

## Endpoints
- POST `/api/products` - create product
- GET `/api/products` - list all
- GET `/api/products/{id}` - read one
- PUT `/api/products/{id}` - update
- DELETE `/api/products/{id}` - delete

## Run
1. `mvn spring-boot:run` (requires Maven installed)
2. Open `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:lab5db`)

## Validation rules
- `name` required, max 100 chars
- `description` optional, max 250 chars
- `price` required > 0

## Global exception responses
- 400 validation errors (field details)
- 404 not found
- 500 general errors

## Tests
- `src/test/java/com/example/lab5/controller/ProductControllerIntegrationTest.java`
