# desenvolvendo-api-com-springwebflux

Reactive Heroes API built with Spring WebFlux, Java 8, and DynamoDB. The Maven artifact is `HeroesApi` (`com.digitalinnovation:livecoding`).

The application exposes a CRUD-style HTTP API at `/heroes` and uses a local DynamoDB endpoint (`http://localhost:8000`, region `us-east-1`). OpenAPI/Swagger UI is available at `/swagger-ui-heroes-reactive-api.html`.

## Requirements

- JDK 8
- Maven (or the included `mvnw` wrapper)
- AWS credentials from the AWS CLI (the `application.properties` file tells you not to paste keys into the file)
- A local DynamoDB instance listening on port 8000, for example [DynamoDB Local](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html)

## How to run

Start DynamoDB Local first, then:

```bash
./mvnw spring-boot:run
```

Or, on Windows:

```bat
mvnw.cmd spring-boot:run
```

## HTTP endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/heroes` | List all heroes |
| `GET` | `/heroes/{id}` | Find a hero by id (`404` when missing) |
| `POST` | `/heroes` | Create a hero |
| `DELETE` | `/heroes/{id}` | Delete a hero by id |

## Tests

```bash
./mvnw test
```

The test class is `src/test/java/com/digitalinnovation/livecoding/HeroesApiApplicationTests.java`.
