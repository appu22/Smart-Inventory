# Smart Inventory & Invoice Generator

A Spring Boot backend for product and inventory management, with planned
customer management and invoice generation.

## Current project status

Implemented: - Java 21, Spring Boot 4.1.2 and Maven project setup. -
MySQL connection with Spring Data JPA / Hibernate. - Product entity,
repository, service and REST controller. - Product request and response
DTOs. - Product list (`GET`) and product creation (`POST`) endpoints. -
Transactional product creation. - SLF4J logging with Logback console and
rolling-file appenders. - Centralized exception-handling foundation
using `@RestControllerAdvice`. - `ResourceNotFoundException`,
`DuplicateResourceException` and `ErrorResponse`.

Planned / not yet completed: - Swagger / OpenAPI integration. - Product
GET-by-ID, update and delete endpoints. - Request validation and
duplicate-SKU handling. - Customer, inventory and invoice modules. -
Automated tests, security and deployment.

## Technology stack

  Area          Technology
  ------------- -----------------------------
  Language      Java 21
  Framework     Spring Boot 4.1.2
  Build         Maven
  Persistence   Spring Data JPA / Hibernate
  Database      MySQL 8
  Web           Spring WebMVC
  Logging       SLF4J + Logback
  API testing   Postman
  IDE           Spring Tool Suite (STS)

## Project structure

``` text
src/main/java/com/smartinventory/
├── common/exception/
│   ├── ResourceNotFoundException.java
│   ├── DuplicateResourceException.java
│   ├── ErrorResponse.java
│   └── GlobalExceptionHandler.java
├── controller/
│   └── ProductController.java
├── dto/
│   ├── ProductRequest.java
│   └── ProductResponse.java
├── entity/
│   └── Product.java
├── repository/
│   └── ProductRepository.java
├── service/
│   └── ProductService.java
└── SmartInventoryApplication.java

src/main/resources/
├── application.properties
└── logback-spring.xml
```

## Prerequisites

-   JDK 21
-   Maven (or the included Maven wrapper)
-   MySQL Server 8
-   Git

## Database setup

Create the database:

``` sql
CREATE DATABASE smart_inventory;
```

Configure `src/main/resources/application.properties`. Example:

``` properties
spring.application.name=smart-inventory
spring.datasource.url=jdbc:mysql://localhost:3306/smart_inventory
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.open-in-view=false
```

Set `DB_USERNAME` and `DB_PASSWORD` in your environment or STS run
configuration. Never commit real credentials. Your local configuration
may differ; keep machine-specific secrets out of version control.

## Run the application

From the project root:

``` bash
./mvnw spring-boot:run
```

On Windows PowerShell:

``` powershell
.\mvnw.cmd spring-boot:run
```

Alternatively, run `SmartInventoryApplication.java` as a Spring Boot App
in STS.

The application uses port `8080` unless configured otherwise.

## Current Product API

Base URL:

``` text
http://localhost:8080/api/v1/products
```

### List products

``` http
GET /api/v1/products
```

Returns saved products. An empty array (`[]`) is expected when the table
has no records.

### Create a product

``` http
POST /api/v1/products
Content-Type: application/json
```

Example JSON:

``` json
{
  "name": "Dell Latitude 5410",
  "sku": "DELL-5410-001",
  "description": "Intel Core i5, 10th Gen, 8GB RAM, 256GB SSD",
  "price": 25000.00,
  "quantity": 5
}
```

Successful creation should return `201 Created` and the saved product
response.

## Logging

Logging is configured in `src/main/resources/logback-spring.xml`.

-   Console logging is enabled.
-   File logging is configured at
    `${user.dir}/logs/smart-inventory.log`.
-   Archived logs use date- and size-based rolling.
-   Archive retention is configured for 30 days, with a 500 MB total
    archive cap.

The `logs/` directory is generated at runtime and should not be
committed. Logging levels are configured in `application.properties`.

## Exception handling

The application uses centralized exception handling with
`@RestControllerAdvice`.

-   `ResourceNotFoundException` maps to HTTP 404.
-   `DuplicateResourceException` maps to HTTP 409.
-   Unexpected exceptions map to a generic HTTP 500 response.

`ErrorResponse` defines the common error payload: timestamp, status,
error, message and request path. The handler should be tested as
additional endpoints and validation are added.

## API testing

Use Postman to test the current Product endpoints. Swagger / OpenAPI is
planned but has not yet been integrated.

## Development conventions

-   Keep controllers focused on HTTP request and response handling.
-   Keep business logic in services.
-   Use repositories for persistence.
-   Use request and response DTOs instead of exposing entities directly.
-   Prefer constructor injection.
-   Use SLF4J parameterized logging.
-   Handle API exceptions centrally.
-   Never commit credentials, local secrets, generated logs or build
    output.

## Roadmap

1.  Test global exception handling.
2.  Integrate Swagger / OpenAPI.
3.  Complete Product CRUD and validation.
4.  Build Customer management.
5.  Build Inventory management.
6.  Build Invoice management and PDF generation.
7.  Add automated tests, security and deployment documentation.
