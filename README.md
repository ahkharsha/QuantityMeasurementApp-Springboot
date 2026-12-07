# Quantity Measurement App (Spring Boot REST API)

A Spring Boot 3.4.0 REST API for converting, comparing, and computing arithmetic operations across physical quantities (Length, Volume, Weight, and Temperature), built with a layered Controller-Service-Repository architecture.

Part of the **[QuantityMeasurementApp](https://github.com/ahkharsha/QuantityMeasurementApp)** ecosystem.

## Repository Branches

* **`dev`** - Full Spring Boot application source code (`pom.xml`, H2 in-memory persistence, Swagger/OpenAPI, JUnit 5 & Mockito test suite).
* **`cloud-deployment`** - Containerized AWS/Jenkins deployment configuration (`Dockerfile`, `Jenkinsfile`, MySQL datasource setup).
* **`main`** - Repository overview and branch documentation.

## Tech Stack

* Java 21 (`pom.xml` target; verified compiling and passing tests on JDK 17 via `-Dmaven.compiler.release=17`)
* Spring Boot 3.4.0 (Web, Data JPA, Security, Validation, Actuator)
* H2 Database (in-memory dev/test) & MySQL Connector/J (`cloud-deployment`)
* Springdoc OpenAPI / Swagger UI (`2.8.0`)
* JUnit 5, AssertJ, MockMvc & Mockito

## REST API Endpoints (`/api/v1/quantities`)

| Method | Path | Description |
| :--- | :--- | :--- |
| `POST` | `/api/v1/quantities/compare` | Compare two quantities across compatible units |
| `POST` | `/api/v1/quantities/convert` | Convert a quantity into a target unit |
| `POST` | `/api/v1/quantities/add` | Add two compatible quantities |
| `POST` | `/api/v1/quantities/add-with-target-unit` | Add two quantities and format in an explicit target unit |
| `POST` | `/api/v1/quantities/subtract` | Subtract two compatible quantities |
| `POST` | `/api/v1/quantities/subtract-with-target-unit` | Subtract two quantities and format in an explicit target unit |
| `POST` | `/api/v1/quantities/divide` | Divide two compatible quantities (with divide-by-zero protection) |
| `GET` | `/api/v1/quantities/history/operation/{operation}` | Fetch persisted operation history by operation type |
| `GET` | `/api/v1/quantities/history/type/{type}` | Fetch persisted operation history by measurement category |
| `GET` | `/api/v1/quantities/count/{operation}` | Count recorded executions for an operation |
| `GET` | `/api/v1/quantities/history/errored` | Fetch failed/errored operation logs |

## Verified Test Suite (`dev` branch)

Executed with Maven 3.9.9 (`mvn test -Dmaven.compiler.release=17` on OpenJDK 17.0.21.1):

* **Total Tests:** `17` run, `0` failures, `0` errors, `0` skipped (`BUILD SUCCESS`, ~21 s warm runtime)
* **`QuantityMeasurementApplicationTests`** (`@SpringBootTest` + `TestRestTemplate` + H2): `12` integration tests passing (including parameterized multi-unit checks, precision checks, overflow, and incompatible-unit `400` handling)
* **`QuantityMeasurementControllerTest`** (`@WebMvcTest` + `MockMvc` + Mockito): `5` controller unit tests passing (`200`, `400`, `404`, `500` error mapping)

## How to Run & Test Locally

```bash
git clone https://github.com/ahkharsha/QuantityMeasurementApp-Springboot.git
cd QuantityMeasurementApp-Springboot
git checkout dev

# Run tests (use -Dmaven.compiler.release=17 if running on JDK 17)
mvn test

# Start the application (port 8080)
mvn spring-boot:run
```

* **Swagger UI:** `http://localhost:8080/swagger-ui.html`
* **H2 Console:** `http://localhost:8080/h2-console`
