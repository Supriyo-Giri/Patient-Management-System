# Patient Management System

A production-ready Patient Management System built using Java Spring Boot and a microservices architecture. The project demonstrates enterprise backend development practices, including RESTful APIs, gRPC communication, event-driven architecture with Apache Kafka, JWT-based authentication, containerization with Docker, and deployment on AWS using Infrastructure as Code.

## Overview

The application is designed as a collection of independent microservices that communicate through synchronous (REST/gRPC) and asynchronous (Kafka) messaging. It follows modern cloud-native design principles and can be deployed locally using Docker or on AWS.

## Features

- Patient CRUD operations
- JWT-based authentication and authorization
- API Gateway for request routing
- Billing service using gRPC
- Analytics service using Apache Kafka
- PostgreSQL persistence
- OpenAPI (Swagger) documentation
- Integration testing
- Dockerized services
- AWS deployment using CloudFormation

---

## Architecture

```
                   Client
                      │
                      ▼
               API Gateway
                      │
     ┌────────────────┼────────────────┐
     ▼                ▼                ▼
Patient Service   Auth Service   Billing Service
     │                                 ▲
     │                                 │
     └──────────── gRPC ───────────────┘
     │
     ▼
 PostgreSQL

     │
     │ Kafka Events
     ▼
Analytics Service
     │
PostgreSQL
```

---

## Microservices

### Patient Service

Responsible for:

- Patient management
- Validation
- Publishing Kafka events
- Calling Billing Service through gRPC

### Billing Service

Responsible for:

- Billing operations
- gRPC server implementation

### Analytics Service

Responsible for:

- Consuming Kafka events
- Processing analytics data

### Authentication Service

Responsible for:

- User authentication
- JWT generation
- Token validation

### API Gateway

Responsible for:

- Routing requests
- JWT validation
- Authentication filtering

---

## Technology Stack

### Backend

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- Spring Validation

### Database

- PostgreSQL

### Communication

- REST
- gRPC
- Apache Kafka

### Security

- JWT
- BCrypt Password Encoding

### DevOps

- Docker
- Docker Compose

### Cloud

- AWS ECS
- AWS RDS
- AWS MSK
- AWS VPC
- Application Load Balancer
- CloudFormation
- AWS CLI
- LocalStack

### Documentation

- OpenAPI / Swagger

### Testing

- JUnit
- Spring Boot Test
- Integration Testing

---

## Project Structure

```
patient-management-system
│
├── api-gateway
├── auth-service
├── patient-service
├── billing-service
├── analytics-service
├── infrastructure
├── docker-compose.yml
└── README.md
```

---

## API Endpoints

### Authentication

| Method | Endpoint |
|----------|----------------|
| POST | /auth/login |
| POST | /auth/validate |

### Patients

| Method | Endpoint |
|----------|---------------------|
| GET | /patients |
| GET | /patients/{id} |
| POST | /patients |
| PUT | /patients/{id} |
| DELETE | /patients/{id} |

---

## Getting Started

### Clone the repository

```bash
git clone https://github.com/your-username/patient-management-system.git

cd patient-management-system
```

### Run using Docker

```bash
docker compose up --build
```

### Run individual services

```bash
./mvnw spring-boot:run
```

---

## Running Tests

```bash
./mvnw test
```

---

## API Documentation

Swagger UI is available after the services are running.

```
http://localhost:8080/swagger-ui.html
```

---

## Deployment

The infrastructure is provisioned using AWS CloudFormation.

Resources include:

- VPC
- ECS Cluster
- PostgreSQL (RDS)
- Amazon MSK
- Application Load Balancer
- ECS Services

Deployment example:

```bash
aws cloudformation deploy
```

---

## Future Enhancements

- Appointment Service
- Doctor Management Service
- Notification Service
- Email Integration
- Redis Caching
- Elasticsearch
- Prometheus and Grafana Monitoring
- Kubernetes Deployment
- GitHub Actions CI/CD
- Role-Based Access Control (RBAC)
- Distributed Tracing
- API Rate Limiting
- File Upload Service

---

## Screenshots

Screenshots can be added for:

- API Gateway
- Swagger Documentation
- Docker Containers
- Kafka Topics
- AWS Infrastructure
- Database Schema

---

## Learning Outcomes

This project demonstrates experience with:

- Microservices Architecture
- Spring Boot
- RESTful APIs
- gRPC
- Apache Kafka
- Docker
- JWT Authentication
- API Gateway
- PostgreSQL
- Integration Testing
- AWS Cloud Services
- Infrastructure as Code

---

## Author

**Supriyo Giri**

B.Tech Computer Science and Engineering

Java Backend Developer | Spring Boot | Microservices | AWS

GitHub: https://github.com/Supriyo-Giri

LinkedIn: https://linkedin.com/in/supriyo-giri-49ba07200/

---

## License

This project is intended for educational and portfolio purposes.