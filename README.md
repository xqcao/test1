# User Management API

A Spring Boot REST API for managing users with CRUD operations using Java 17 and Maven.

## Features

- Create, Read, Update, Delete users
- Search users by name or email
- Input validation
- Error handling with custom exceptions
- H2 in-memory database with console access
- JUnit 5 tests

## Technology Stack

- Java 17
- Spring Boot 3.2.0
- Spring Data JPA (Hibernate)
- H2 Database
- Maven
- JUnit 5

## Getting Started

### Prerequisites
- Java 17+
- Maven 3.6+

### Running the Application

1. Clone the project and navigate to the project directory
2. Run the application using Maven:
   ```bash
   mvn spring-boot:run
   ```

The API will be available at `http://localhost:8080`

### Database Console

Access the H2 database console at:
- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:userdb`
- Username: `sa`
- Password: `password`

## API Endpoints

### Get All Users
```
GET /api/users
```

### Get User by ID
```
GET /api/users/{id}
```

### Create User
```
POST /api/users
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "phone": "1234567890"
}
```

### Update User
```
PUT /api/users/{id}
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@example.com",
  "phone": "1234567890"
}
```

### Delete User
```
DELETE /api/users/{id}
```

### Search Users
```
GET /api/users/search?keyword=john
```

## Running Tests

```bash
mvn test
```

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/example/demo/
│   │       ├── controller/
│   │       │   └── UserController.java
│   │       ├── service/
│   │       │   └── UserService.java
│   │       ├── repository/
│   │       │   └── UserRepository.java
│   │       ├── model/
│   │       │   └── User.java
│   │       ├── exception/
│   │       │   ├── ResourceNotFoundException.java
│   │       │   └── GlobalExceptionHandler.java
│   │       └── UserManagementApiApplication.java
│   └── resources/
│       └── application.properties
└── test/
    └── java/
        └── com/example/demo/
            └── UserServiceTest.java
```