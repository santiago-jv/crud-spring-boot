# Library CRUD API

A Spring Boot REST service for libraries, books and users. The controllers are in `src/main/java/com/dev/api/controllers`. The service layer handles operations on the JPA models.

## Local development

Use JDK 17 and a dedicated MySQL database. Review `src/main/resources/application.properties`, especially the schema settings. Set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` for your local database.

```sh
sh mvnw test
sh mvnw spring-boot:run
```

On Windows use `mvnw.cmd`. To add a book, create a library first and send a POST request to `/books/library/{libraryId}` using its ID. Provide non-empty `name` and `description` strings in the JSON body.
