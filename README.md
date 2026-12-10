# Todo App

A Spring Boot web application project for managing to-do items. The build uses Java 17, Spring MVC, Thymeleaf, Spring Data JPA, and a MySQL runtime driver.

## Requirements

- Java 17
- MySQL
- Maven (or the included Maven Wrapper)

## Configure and run

Configure the database connection for your local MySQL instance in the application configuration. Do not commit production passwords or credentials.

Run the application:

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`. Build and test with:

```bash
./mvnw test
./mvnw package
```

## License

Original project code is licensed under the MIT License. See [LICENSE](LICENSE).