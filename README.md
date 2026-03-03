# Microservices Lab

This project implements a complete microservices system with Item Service, Order Service, Payment Service, and API Gateway.

## Services

- **Item Service** (Port 8081): Manages items
- **Order Service** (Port 8082): Manages orders
- **Payment Service** (Port 8083): Manages payments
- **API Gateway** (Port 8080): Routes requests to appropriate services

## Technology Stack

- Spring Boot 3.2.0
- Java 17
- Docker & Docker Compose

## API Endpoints

All endpoints are accessible through the API Gateway at `http://localhost:8080`.

### Item Service
- GET /items - Get all items
- POST /items - Add new item (body: string)
- GET /items/{id} - Get item by ID

### Order Service
- GET /orders - Get all orders
- POST /orders - Place new order (body: JSON with item, quantity, customerId)
- GET /orders/{id} - Get order by ID

### Payment Service
- GET /payments - Get all payments
- POST /payments/process - Process payment (body: JSON with orderId, amount, method)
- GET /payments/{id} - Get payment by ID

## Running the Application

1. Ensure Docker and Docker Compose are installed.
2. From the project root, run:
   ```bash
   docker-compose build
   docker-compose up
   ```
3. Access the API Gateway at http://localhost:8080

## Testing

Use Postman or curl to test the endpoints through the gateway.

Example:
```bash
curl http://localhost:8080/items
```
