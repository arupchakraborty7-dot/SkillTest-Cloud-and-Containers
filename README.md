# SkillTest-Cloud-and-Containers

## Overview

Containerized Node.js microservices (User, Product, Order, Gateway) orchestrated with Docker Compose on a shared bridge network.

## Architecture

```
                    ┌──────────────────────┐
   Client / curl ──▶│  gateway-service     │ :3003
                    └─────────┬────────────┘
                              │  (microservices-net)
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
 ┌────────────────┐  ┌──────────────────┐  ┌────────────────┐
 │  user-service  │  │  product-service │  │  order-service │
 │     :3000      │  │      :3001       │  │     :3002      │
 └────────────────┘  └──────────────────┘  └────────────────┘
```

| Service         | Container Port | Host Port | Endpoints                                  |
|-----------------|----------------|-----------|--------------------------------------------|
| user-service    | 3000           | 3000      | `/health`, `/users`                        |
| product-service | 3001           | 3001      | `/health`, `/products`                     |
| order-service   | 3002           | 3002      | `/health`, `GET /orders`, `POST /orders`   |
| gateway-service | 3003           | 3003      | `/health`, `/api/users`, `/api/products`, `GET/POST /api/orders` |

The gateway reaches the other services by their Compose service names (`user-service`, `product-service`, `order-service`) over the shared `microservices-net` network.

## Project Structure

```
Microservices/
├── user-service/
│   └── Dockerfile
├── product-service/
│   └── Dockerfile
├── order-service/
│   └── Dockerfile
├── gateway-service/
│   └── Dockerfile
├── screenshots/
├── docker-compose.yaml
└── README.md
```

Each service folder also contains `app.js`, `package.json` and `.dockerignore`.

## Prerequisites

- Docker Engine and Docker Compose v2
- `curl` or a web browser for testing

## Setup Instructions

```bash
git clone https://github.com/arupchakraborty7-dot/SkillTest-Cloud-and-Containers.git
cd SkillTest-Cloud-and-Containers
docker compose up --build -d
docker compose ps
```

To stop everything:

```bash
docker compose down
```

## Dockerfiles

### User Service

**Screenshot 1:** `user_dockerfile.png`

![User Service Dockerfile](screenshots/user_dockerfile.png)

### Product Service

**Screenshot 2:** `product_dockerfile.png`

![Product Service Dockerfile](screenshots/product_dockerfile.png)

### Order Service

**Screenshot 3:** `order_dockerfile.png`

![Order Service Dockerfile](screenshots/order_dockerfile.png)

### Gateway Service

**Screenshot 4:** `gateway_dockerfile.png`

![Gateway Service Dockerfile](screenshots/gateway_dockerfile.png)

## Docker Compose File

**Screenshot 5:** `Docker_compose_yaml.png`

![Docker Compose file](screenshots/Docker_compose_yaml.png)

## Docker Compose and Running Status

**Screenshot 6:** `docker_compose_and_ps.png`

![docker compose up and ps](screenshots/docker_compose_and_ps.png)

**Screenshot 7:** `container_logs.png`

![Container logs](screenshots/container_logs.png)

**Screenshot 8:** `docker_images.png`

![Docker images](screenshots/docker_images.png)

**Screenshot 9:** `running_containers.png`

![Running containers](screenshots/running_containers.png)

**Screenshot 10:** `docker_networks.png`

![Docker networks](screenshots/docker_networks.png)

**Screenshot 11:** `network_inspect.png`

![Network inspect](screenshots/network_inspect.png)

## How to Test Each Service

```bash
# User service
curl http://localhost:3000/health
curl http://localhost:3000/users

# Product service
curl http://localhost:3001/health
curl http://localhost:3001/products

# Order service
curl http://localhost:3002/health
curl http://localhost:3002/orders

# Gateway (forwards to the other services)
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
curl -X POST http://localhost:3003/api/orders -H "Content-Type: application/json" -d '{"userId":1,"productId":2}'
```

**Screenshot 12:** `app_test.png`

![Application test](screenshots/app_test.png)

**Screenshot 13:** `gateway-list-orders.png`

![Gateway list orders](screenshots/gateway-list-orders.png)
