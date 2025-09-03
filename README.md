# Order Aggregator Service

## Overview
Spring Boot-based REST API for aggregating orders. Includes real-time aggregation, Redis caching, Kafka streaming, JWT security, and Prometheus observability.

## Features
- Create, update, and view orders  
- Real-time popular items and daily revenue aggregation  
- Kafka-based streaming for order events  
- Redis caching for fast aggregation queries  
- JWT-based security for APIs  
- Docker Compose setup for PostgreSQL, Kafka, and Redis  

## Prerequisites
- Java 17+  
- Maven 3.8+  
- Docker & Docker Compose  

## Running Locally
1. Start Docker services:
   ```bash
   docker-compose up -d
Run the Spring Boot application:

bash
Copy code
mvn spring-boot:run
Test APIs:

POST /orders → Add new orders

GET /aggregate/popular-items → Get popular items

GET /aggregate/daily-revenue → Get daily revenue

Metrics
Prometheus endpoint: http://localhost:8080/actuator/prometheus

Notes
Ensure Kafka, Redis, and PostgreSQL services are running via Docker before starting the application.

JWT token is required for all secured endpoints.