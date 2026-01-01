# Hotel API Performance Comparison

A comprehensive performance analysis platform comparing four modern API protocols (REST, SOAP, GraphQL, and gRPC) through a hotel reservation system.

## Features

- **Multi-Protocol Support**: Same business logic exposed via REST, SOAP, GraphQL, and gRPC
- **Performance Testing**: Built-in support for load testing and benchmarking
- **Database Integration**: MySQL database with JPA/Hibernate
- **Monitoring Ready**: Compatible with Prometheus, Grafana, and distributed tracing tools

## Technologies

- **Framework**: Spring Boot 3.2.0
- **Language**: Java 17
- **Database**: MySQL 8.0
- **Build Tool**: Maven
- **Protocols**: REST, SOAP (Apache CXF), GraphQL, gRPC

## Prerequisites

- Java 17 or higher
- Maven 3.6+
- Docker and Docker Compose

## Installation

1. **Start Database**

   ```bash
   docker-compose up -d
   ```

   MySQL will be available on port 3307.

2. **Build Project**

   ```bash
   mvn clean install
   ```

   This will generate gRPC sources from `src/main/proto/hotel.proto` and compile the project.

3. **Run Application**
   ```bash
   mvn spring-boot:run
   ```
   Application starts on port **8080** (Web) and **9090** (gRPC).

## API Endpoints

### REST API

- Base URL: `http://localhost:8080/api/rest`
- Examples:
  - `GET /reservations` - List all reservations
  - `POST /reservations?clientId=1&chambreId=1` - Create reservation
  - `GET /clients` - List all clients
  - `GET /chambres` - List all rooms

### SOAP API

- WSDL: `http://localhost:8080/soap-api/reservations?wsdl`
- Endpoint: `http://localhost:8080/soap-api/reservations`

### GraphQL API

- GraphiQL Interface: `http://localhost:8080/graphiql`
- Endpoint: `http://localhost:8080/graphql`
- Example Query:
  ```graphql
  query {
    getAllReservations {
      id
      client {
        nom
      }
      chambre {
        type
      }
    }
  }
  ```

### gRPC API

- Server: `localhost:9090`
- Recommended Tools: BloomRPC or Postman (with gRPC support)

## Project Structure

```
src/main/
├── java/com/hotel/performance/
│   ├── controller/     # REST and GraphQL controllers
│   ├── soap/           # SOAP service implementation
│   ├── grpc/           # gRPC service implementation
│   ├── model/          # Entity models (Client, Chambre, Reservation)
│   ├── repository/     # JPA repositories
│   └── service/        # Business logic
├── proto/              # gRPC protocol definitions
└── resources/
    ├── graphql/        # GraphQL schema
    └── application.properties
```

## Performance Testing

See `TESTING-GUIDE.md` for detailed testing instructions using:

- **JMeter**: Complex HTTP/SOAP scenarios
- **k6**: Scripted load testing
- **Gatling**: High-performance testing
- **ghz**: gRPC load testing
