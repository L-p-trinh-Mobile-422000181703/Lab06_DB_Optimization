# Product Management API — Design Spec

## Overview

A simple product management REST API built with Express.js and Prisma ORM, backed by PostgreSQL. Containerized using Docker with multi-stage builds and orchestrated via Docker Compose.

## Architecture

```
Client  →  Express.js API  →  Prisma ORM  →  PostgreSQL
```

All services run in Docker containers via `docker-compose.yml`.

## API Endpoints

| Method | Route              | Description          |
|--------|--------------------|----------------------|
| POST   | `/api/products`    | Create a product     |
| GET    | `/api/products`    | List all products    |
| GET    | `/api/products/:id`| Get product by ID    |

### POST /api/products

Request body:
```json
{
  "name": "string (required)",
  "description": "string (optional)",
  "price": "number (required)",
  "category": "string (required)",
  "quantity": "integer (optional, default 0)"
}
```

Response: `201` with created product object.

### GET /api/products

Response: `200` with array of all products.

### GET /api/products/:id

Response: `200` with product object, or `404` if not found.

## Data Model

```prisma
model Product {
  id          Int      @id @default(autoincrement())
  name        String
  description String?
  price       Float
  category    String
  quantity    Int      @default(0)
  createdAt   DateTime @default(now())
}
```

## Project Structure

```
├── src/
│   └── index.js            # Express app, routes, Prisma client
├── prisma/
│   └── schema.prisma       # Prisma schema with Product model
├── Dockerfile              # Multi-stage build
├── docker-compose.yml      # app + db services
├── package.json
├── .dockerignore
└── .env                    # DATABASE_URL (not committed)
```

## Docker Setup

### Dockerfile (Multi-stage)

- **Stage 1 (build):** `node:20-alpine`, install all deps, generate Prisma client
- **Stage 2 (production):** `node:20-alpine`, copy only production deps + generated Prisma client, run app

### docker-compose.yml

- **db**: `postgres:16-alpine`, port 5432, persistent volume, health check
- **app**: built from Dockerfile, port 3000, depends on `db`, runs Prisma migrate + start on boot

### Environment Variables

- `DATABASE_URL`: `postgresql://postgres:postgres@db:5432/productdb`
- `PORT`: `3000`

## Decisions

- **Prisma ORM**: User-selected for database access
- **Create + Read only**: No update/delete per requirements (Option B)
- **Alpine images**: Smaller Docker images for both Node.js and PostgreSQL
- **Multi-stage build**: Separates build dependencies from production image
