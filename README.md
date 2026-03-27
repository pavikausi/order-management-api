# Order Management System

## Overview
Clean Architecture ASP.NET Core Web API with JWT authentication and Docker. Handles Orders CRUD.

## Features
- JWT Authentication
- CRUD for Orders
- Clean Architecture (Domain, Infrastructure, WebApi)
- Docker & Docker Compose support
- Swagger UI

## Running Locally
dotnet run

## Using Docker
docker-compose up --build

## API Endpoints
- POST `/api/auth/login` → Get JWT token
- GET `/api/orders` → Get all orders
- POST `/api/orders` → Create order
- PUT `/api/orders/{id}` → Update order
- DELETE `/api/orders/{id}` → Delete order