# Oder Aggregator Service

## Overview
Spring Boot-based REST API for aggregating orders. Includes real-time aggregation, Redis caching, Kafka streaming, JWT security, and Prometheus observability.

## Features
- Create, update and view oders
- Real-time popular items and daily revenue aggregation
- Kafka-based streaming
- Redis Caching for fast aggregation queries
- JWT based security
- Docker compose for PostgresSQL, Kafak and Redis

## Prerequisites
- Java 17+
- Maven 3.8+
- Docker & Docker Compose

## Running Locally
1. Start docker service
    docker-compose up -d
2. Run as Spring boot application
    mvn spring-boot:run
3. TEST APIs
    - POST/Orders -> Add orders
    - GET/aggregate/popular-items
    - Get/aggregate/daily-revenue

## Metrics
- Prometheus endpoints: htt://localhost:8080/actuator/prometheus
