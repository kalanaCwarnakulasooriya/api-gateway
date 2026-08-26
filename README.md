# Spring Cloud API Gateway - Platform Super Repo

**Student Name**: Enterprise Cloud Developer  
**Student ID**: IJSE-ITS-2130-STUDENT  
**GCP Project ID**: healthcare-eca-2130  

## Overview
Spring Cloud Gateway acts as the single entry point for all frontend requests, managing routing, CORS policies, load balancing, and cross-cutting concerns.

## Ports & Configuration
- **Port**: `8080`
- **Config Server URL**: `http://localhost:8888`
- **Eureka Server**: `http://localhost:8761/eureka/`

## Routing Rules
- `/api/v1/patients/**` -> `patient-service` (Port 8081)
- `/api/v1/doctors/**` -> `doctor-service` (Port 8082)
- `/api/v1/appointments/**` -> `appointment-service` (Port 8083)

## Execution
```bash
./mvnw clean spring-boot:run
```
