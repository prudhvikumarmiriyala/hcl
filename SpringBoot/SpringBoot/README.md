# Spring Boot Product API

Requires Java 21 or a compatible newer JDK. Open the folder containing pom.xml in IntelliJ, or run `mvnw.cmd spring-boot:run` in Windows CMD.

- GET http://localhost:8080/products — list products (initially `[]`).
- POST http://localhost:8080/products — add a product using Content-Type: application/json.

Example request body:
```json
{"id":1,"name":"Laptop","price":50000,"quantity":2}
```

Products are stored in memory and lost on restart. No database is required.
