# SkillTest-Cloud-and-Containers
# Overview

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

## Deliverables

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
├── docker-compose.yml
└── README.md
```

Each service folder also contains `app.js` and `package.json`.
## Setup
Build Docker files

User-Service

![**📸 Screenshot 1:**] (screenshots/user_dockerfile.png)

Product-Service

![**📸 Screenshot 2:**] (screenshots/product_dockerfile.png)

Order-Service

![**📸 Screenshot 3:**] (screenshots/order_dockerfile.png)

Gateway-Service

![**📸 Screenshot 4:**] (screenshots/gateway_dockerfile.png)

Docker Compose yaml file

![**📸 Screenshot 5:**] (screenshots/Docker_compose_yaml.png)

Docker Compose and running status

**📸 Screenshot 6:** `screenshots/docker_compose_and_ps.png`

**📸 Screenshot 7:** `screenshots/container_logs.png`

**📸 Screenshot 8:** `screenshots/docker_images.png`

**📸 Screenshot 9:** `screenshots/running_containers.png`

**📸 Screenshot 10:** `screenshots/docker_networks.png`

**📸 Screenshot 11:** `screenshots/network_inspect.png`


## Tested Each Service

**📸 Screenshot 12:** `app_test.png`

**📸 Screenshot 13:** `gateway-list-orders.png`

