# E-Commerce Microservices - Complete Documentation

This directory contains comprehensive documentation for each microservice in the e-commerce platform. Each service document includes complete information about database design, API endpoints, system flows, and technical specifications.

## Service Documentation Structure

Each service document follows this standardized structure:

1. **Service Overview**: Technology stack, purpose, ports, key features
2. **Database Design**: Complete schema, indexes, data structures
3. **API Endpoints**: All REST endpoints with request/response examples
4. **System Flows**: Sequence diagrams and flow explanations
5. **Inter-Service Communication**: Dependencies and event publishing
6. **Error Handling**: Error codes and response formats
7. **Performance Considerations**: Caching, optimization, scaling
8. **Security**: Authentication, authorization, data protection
9. **Deployment**: Environment variables, health checks
10. **Future Enhancements**: Planned features

## Services

### Core Services

| Service | Tech Stack | Port | Database | Documentation |
|---------|-----------|------|----------|---------------|
| User Service | Laravel (PHP 8.2+) | 8000 | MySQL 8.0+ | [01-user-service.md](./01-user-service.md) ✅ |
| Product Service | Laravel (PHP 8.2+) | 8001 | MongoDB 6.0+ | [02-product-service.md](./02-product-service.md) ✅ |
| Search Service | Python FastAPI | 9008 | Elasticsearch 8.0+ | [03-search-service.md](./03-search-service.md) ✅ |
| Cart Service | Go 1.21+ | 9001 | Redis + MySQL | [04-cart-service.md](./04-cart-service.md) ✅ |
| Order Service | Go 1.21+ | 9002 | MySQL 8.0+ | [05-order-service.md](./05-order-service.md) ✅ |
| Payment Service | Go 1.21+ | 9003 | MySQL 8.0+ | [06-payment-service.md](./06-payment-service.md) ✅ |
| Inventory Service | Go 1.21+ | 9004 | MongoDB 6.0+ | [07-inventory-service.md](./07-inventory-service.md) ✅ |
| Review Service | Laravel (PHP 8.2+) | 8002 | MongoDB 6.0+ | [08-review-service.md](./08-review-service.md) ✅ |

### Supporting Services

| Service | Tech Stack | Port | Database | Documentation |
|---------|-----------|------|----------|---------------|
| Notification Service | Go 1.21+ | 9006 | PostgreSQL 15+ | [09-notification-service.md](./09-notification-service.md) ✅ |
| Analytics Service | Python FastAPI | 9010 | TimescaleDB 2.11+ | [10-analytics-service.md](./10-analytics-service.md) ✅ |
| Reporting Service | Python FastAPI | 9011 | PostgreSQL 15+ | [11-reporting-service.md](./11-reporting-service.md) ✅ |
| Recommendation Service | Node.js 20+ | 9009 | MongoDB 6.0+ | [12-recommendation-service.md](./12-recommendation-service.md) ✅ |

### Frontend

| Service | Tech Stack | Port | Documentation |
|---------|-----------|------|---------------|
| Frontend Service | Next.js 14+ (React 18+) | 3000 | [13-frontend-service.md](./13-frontend-service.md) ✅ |

## Service Interaction Map

```mermaid
graph TB
    Client[Client: Web/Mobile]
    Gateway[Kong API Gateway]
    
    Client --> Gateway
    
    Gateway --> UserSvc[User Service<br/>Laravel - 8000]
    Gateway --> ProductSvc[Product Service<br/>Laravel - 8001]
    Gateway --> SearchSvc[Search Service<br/>Python - 9008]
    Gateway --> CartSvc[Cart Service<br/>Go - 9001]
    Gateway --> OrderSvc[Order Service<br/>Go - 9002]
    Gateway --> PaymentSvc[Payment Service<br/>Go - 9003]
    Gateway --> InventorySvc[Inventory Service<br/>Go - 9004]
    Gateway --> ReviewSvc[Review Service<br/>Laravel - 8002]
    Gateway --> NotifSvc[Notification Service<br/>Go - 9006]
    Gateway --> RecommendSvc[Recommendation Service<br/>Node.js - 9009]
    
    OrderSvc --> CartSvc
    OrderSvc --> PaymentSvc
    OrderSvc --> InventorySvc
    
    CartSvc --> ProductSvc
    CartSvc --> InventorySvc
    
    SearchSvc --> ProductSvc
    
    ReviewSvc --> ProductSvc
    ReviewSvc --> OrderSvc
    
    RecommendSvc --> ProductSvc
    RecommendSvc --> OrderSvc
```

## Quick Navigation

### By Technology

**Go Services** (High Performance)
- [Cart Service](./04-cart-service.md)
- [Order Service](./05-order-service.md)
- [Payment Service](./06-payment-service.md)
- [Inventory Service](./07-inventory-service.md)
- [Notification Service](./09-notification-service.md)

**PHP/Laravel Services** (Full-Featured Web)
- [User Service](./01-user-service.md)
- [Product Service](./02-product-service.md)
- [Review Service](./08-review-service.md)

**Python Services** (Data & Analytics)
- [Search Service](./03-search-service.md)
- [Analytics Service](./10-analytics-service.md)
- [Reporting Service](./11-reporting-service.md)

**Node.js Services** (Real-time & ML)
- [Recommendation Service](./12-recommendation-service.md)

**Frontend**
- [Frontend Service (Next.js)](./13-frontend-service.md)

### By Database

**MySQL** (Relational)
- User Service
- Cart Service (secondary)
- Order Service
- Payment Service

**MongoDB** (Document)
- Product Service
- Inventory Service
- Review Service
- Recommendation Service

**PostgreSQL** (Advanced SQL)
- Notification Service
- Reporting Service

**TimescaleDB** (Time-Series)
- Analytics Service

**Elasticsearch** (Search)
- Search Service

**Redis** (Cache)
- All services use Redis for caching
- Cart Service uses Redis as primary store

## Communication Patterns

### Synchronous (REST)
- Client → API Gateway → Services
- Inter-service calls for immediate responses
- Used for: User operations, cart, checkout, etc.

### Asynchronous (Event-Driven via Kafka)
- Order placement saga
- Inventory updates
- Notification triggers
- Analytics events

### Event Topics

| Topic | Publishers | Consumers |
|-------|-----------|-----------|
| `orders.created` | Order Service | Inventory, Payment, Notification |
| `orders.completed` | Order Service | Analytics, Recommendation |
| `inventory.updated` | Inventory Service | Product, Search |
| `payments.processed` | Payment Service | Order, Notification |
| `users.registered` | User Service | Notification, Analytics |
| `reviews.created` | Review Service | Product, Recommendation |

## Getting Started

1. **Read Service Overview**: Start with the service you're interested in
2. **Understand Database**: Review the database design section
3. **Explore APIs**: Check API endpoints and examples
4. **Follow Flows**: Study system flow diagrams
5. **Check Dependencies**: Review inter-service communication

## Contributing

When adding or updating service documentation:

1. Follow the standard structure outlined above
2. Include comprehensive API examples
3. Add system flow diagrams (Mermaid)
4. Document all error cases
5. Specify performance metrics
6. Include deployment configuration

## Related Documentation

- [System Architecture](../01-system-architecture.md)
- [System Flow Design](../01-system-flow-design.md)
- [Deployment Architecture](../04-deployment-architecture.md)
- [Security Implementation](../16-security-implementation.md)
- [Observability Patterns](../17-observability-patterns.md)

---

**Legend**:
- ✅ Complete documentation
- 🚧 In progress
- 📝 Planned
