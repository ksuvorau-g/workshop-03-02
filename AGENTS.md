# TODO Management App - Agents Documentation

## Project Overview
A simple TODO management application with a Java 21 Spring Boot backend and React frontend.

## Technology Stack

### Backend
- **Java Version**: 21
- **Build Tool**: Maven
- **Framework**: Spring Boot
- **Architecture**: RESTful API

### Frontend
- **Framework**: React
- **Build Tool**: npm/yarn

## Project Structure

### Backend Structure
```
backend/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── todo/
│   │   │           ├── controller/
│   │   │           ├── model/
│   │   │           ├── repository/
│   │   │           ├── service/
│   │   │           └── TodoApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   └── test/
│       └── java/
│           └── com/
│               └── todo/
└── pom.xml
```

### Frontend Structure
```
frontend/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   ├── services/
│   ├── App.js
│   └── index.js
├── package.json
└── README.md
```

## Development Guidelines

### Backend Development
- Use Spring Boot starter dependencies
- Follow REST API best practices
- Implement proper error handling
- Use JPA for database operations

### Frontend Development
- Use functional components with hooks
- Implement proper state management
- Follow React best practices
- Create reusable components

## Future Enhancements
- Authentication and authorization
- Database integration (PostgreSQL/MySQL)
- Unit and integration tests
- Docker containerization
- CI/CD pipeline
