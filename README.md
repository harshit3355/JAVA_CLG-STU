# Student Records — Spring Boot CRUD with Thymeleaf and Azure SQL

A server-rendered Spring Boot application for managing user records: list, add, edit, delete. Built on Spring MVC, Spring Data JPA, and Thymeleaf, with Azure SQL Database as the backing store.

## Why this exists

A reference implementation of the classic layered Spring Boot CRUD application, kept small enough to read in one sitting. Every layer is present exactly once — controller, service, repository, entity, template — which makes it a useful starting skeleton or a teaching example for how Spring Boot wires those pieces together without any framework magic left unexplained.

It also demonstrates something most tutorials skip: connecting Spring Boot to **Azure SQL Database** rather than a local MySQL or H2 instance, including the encrypted connection string and the SQL Server dialect configuration that requires.

## Architecture

```
Browser
   |
   v
UserController        @Controller, server-rendered
   |                  routes: /  /add  /edit/{id}  /delete/{id}
   v
UserService           business logic
   |
   v
UserRepository        Spring Data JPA
   |
   v
User entity  -->  Azure SQL Database
```

Views are Thymeleaf templates: `index.html` (the list), `add-user.html`, `edit-user.html`.

## Routes

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | List all users |
| `GET` | `/add` | Show the create form |
| `POST` | `/add` | Save a new user |
| `GET` | `/edit/{id}` | Show the edit form |
| `POST` | `/edit/{id}` | Save changes |
| `GET` | `/delete/{id}` | Delete a user |

## Tech stack

- Java with Spring Boot
- Spring MVC, Spring Data JPA, Spring Validation
- Thymeleaf for server-side rendering
- Lombok
- Azure SQL Database via the `mssql-jdbc` driver (a MySQL driver is also on the classpath if you prefer MySQL)
- Maven, with the wrapper committed

## Setup

**1. Configure the database**

`src/main/resources/application.properties` ships with placeholders. Fill in your Azure SQL details:

```properties
spring.datasource.url=jdbc:sqlserver://<SERVER_NAME>.database.windows.net:1433;database=<DB_NAME>;encrypt=true;trustServerCertificate=false;hostNameInCertificate=*.database.windows.net;loginTimeout=30;
spring.datasource.username=<USER_NAME>@<SERVER_NAME>
spring.datasource.password=<DB_PASSWORD>
```

For anything beyond local experimentation, supply these through environment variables rather than committing them:

```properties
spring.datasource.password=${DB_PASSWORD}
```

`spring.jpa.hibernate.ddl-auto=update` is set, so Hibernate creates and migrates the schema on startup. Convenient in development; replace it with Flyway or Liquibase before production.

**2. Allow your IP through the Azure firewall**

Azure SQL rejects connections from unknown addresses by default. Add a firewall rule for your client IP in the Azure portal, or startup will fail with a connection timeout.

**3. Run**

```bash
./mvnw spring-boot:run          # Linux / macOS
mvnw.cmd spring-boot:run        # Windows
```

Open <http://localhost:8080>.

## Build

```bash
./mvnw clean package
java -jar target/*.jar
```

## Notes

- **Switching to MySQL** is a matter of changing the JDBC URL, dropping the `database-platform` line, and letting Spring Boot infer the dialect — the driver is already on the classpath.
- **Delete is a `GET`.** Simple, and fine for a demo, but it means any prefetcher or crawler that follows the link deletes a record. Make it a `POST` with a CSRF token for anything real.
- **There is no authentication.** Every route is open. Add Spring Security before exposing this anywhere.
- `spring.jpa.show-sql` and Hibernate SQL debug logging are on, which is noisy but useful while learning.
