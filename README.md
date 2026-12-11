# StayBook – Hotel & Event Reservation API

A backend REST API built with **Java 21, Spring Boot, and PostgreSQL** that provides hotel room and event reservation functionality.

StayBook is designed to handle the core operations of a reservation platform, including user authentication, hotel and event reservations, availability validation, reservation cancellation, and concurrent booking requests.

The project emphasizes backend engineering principles such as RESTful API design, layered architecture, database transactions, concurrency control, security, and automated integration testing.

## Key Features

### Authentication & Security
- User authentication using JSON Web Tokens (JWT).
- Password hashing with BCrypt.
- Role based authorization for customers and administrators.
- Protected reservation endpoints.
- Validation of expired and invalid authentication tokens.
- Inactive user access restrictions.

### Hotel Reservations
- Create hotel room reservations.
- Check room availability before confirming reservations.
- Prevent overlapping reservations for the same room.
- Retrieve customer reservations.
- Cancel existing reservations.
- Use pessimistic database locking to prevent conflicting concurrent bookings.

### Event Reservations
- Create event reservations.
- Validate event availability and remaining capacity.
- Prevent reservations for full, cancelled, or completed events.
- Update available event capacity when reservations are created or cancelled.
- Protect booking operations against concurrent requests.

### Reservation Management
- Retrieve reservations belonging to the authenticated customer.
- Retrieve individual reservation details.
- Cancel reservations with ownership and administrator authorization checks.
- Use transactional operations to maintain database consistency.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Primary programming language |
| Spring Boot | Backend application framework |
| Spring Security | Authentication and authorization |
| JWT | Stateless authentication |
| Spring Data JPA | Database persistence |
| Hibernate | ORM |
| PostgreSQL | Relational database |
| Maven | Dependency management and build |
| JUnit 5 | Unit and integration testing |
| Testcontainers | PostgreSQL integration testing |
| Docker | Database containerization |
| GitHub Actions | Continuous integration |

## Architecture

StayBook follows a layered architecture that separates HTTP handling, business logic, persistence, and domain responsibilities.

```text
Client
  |
  v
REST Controllers
  |
  v
Service Layer
  |
  v
Repositories
  |
  v
PostgreSQL Database
```

**Main domain entities:**
- User
- Hotel
- Room
- Event
- Reservation

The service layer handles reservation rules and business validation, while repositories manage database operations.

## API Endpoints

The following reservation endpoints are currently implemented.

### Hotel Reservations

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/reservations/hotel` | CUSTOMER |

### Event Reservations

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/reservations/event` | CUSTOMER |

### Reservation Management

| Method | Endpoint | Access |
|---|---|---|
| GET | `/api/reservations` | CUSTOMER |
| GET | `/api/reservations/{id}` | CUSTOMER / ADMIN |
| PATCH | `/api/reservations/{id}/cancel` | CUSTOMER / ADMIN |

**Authentication:** Protected endpoints require a valid JWT access token.

The authenticated user's identity is obtained from the security context rather than accepting a user ID from the reservation request.

## Concurrency & Data Integrity

One of the main engineering challenges addressed in StayBook is handling simultaneous reservation requests.

For example, multiple customers may attempt to reserve the same hotel room or the last available seat at an event.

The application uses database locking and transactional operations to protect these workflows.

Implemented safeguards include:

- Pessimistic locking when accessing rooms for reservation creation.
- Availability checks to prevent overlapping hotel reservations.
- Event level locking when processing event reservations.
- Transactional reservation operations.
- Protection against duplicate reservation cancellation.
- Restoration of event capacity when reservations are cancelled.

Concurrency scenarios are covered by integration tests using PostgreSQL through Testcontainers.

## Testing

StayBook includes unit tests and integration tests covering important application behavior.

Testing includes:

- Service-layer business logic.
- Repository operations.
- JWT authentication and authorization.
- Invalid and expired tokens.
- Hotel reservation creation.
- Event reservation creation.
- Reservation cancellation.
- Concurrent hotel booking attempts.
- Concurrent event booking attempts.

Integration tests use **Testcontainers with PostgreSQL**, allowing tests to run against a real PostgreSQL database rather than relying on an in memory database.

### Run Tests

From the project root:

```bash
./mvnw clean verify -Dspring.profiles.active=test
```

## Running the Application Locally

### Prerequisites

- Java 21
- Docker
- Git

### 1. Clone the repository

```bash
git clone https://github.com/serventino-servenn/staybook_api.git
```

```bash
cd staybook_api
```

### 2. Configure PostgreSQL

Start a PostgreSQL database using Docker and configure the application's datasource credentials.

Make sure the database configuration in `application.yaml` matches your local PostgreSQL setup.

### 3. Build the application

```bash
./mvnw clean package
```

### 4. Start the application

```bash
./mvnw spring-boot:run
```

The application will start using the configured Spring Boot environment.

## Continuous Integration

GitHub Actions is used to automate the build and test process.

The workflow runs Maven builds and automated tests when changes are pushed or pull requests are opened against the main branch.

The CI environment uses PostgreSQL to validate database-dependent functionality.

## Engineering Practices

This project demonstrates practical backend development practices, including:

- Separation of concerns through layered architecture.
- RESTful API design.
- DTO based request and response handling.
- Centralized exception handling.
- Secure password storage.
- Stateless authentication with JWT.
- Role based access control.
- Transaction management.
- Database concurrency control.
- Automated unit and integration testing.
- Continuous integration with GitHub Actions.
- Git feature branches and pull request-based development.

## Project Status

StayBook is an actively developed backend portfolio project.

The current implementation focuses on the core hotel and event reservation workflows, authentication, authorization, data consistency, and integration testing.

Additional functionality and improvements will be introduced as development continues.

## Author

**Java Backend Developer**

- GitHub: [serventino-servenn](https://github.com/serventino-servenn)
- Project Repository: [StayBook API](https://github.com/serventino-servenn/staybook_api)

