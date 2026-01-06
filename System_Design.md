# 🏗️ Amazon Order System - Detailed System Design

## Table of Contents

1. [System Overview](#system-overview)
2. [Architecture Patterns](#architecture-patterns)
3. [Service Design](#service-design)
4. [Data Flow](#data-flow)
5. [Event-Driven Architecture](#event-driven-architecture)
6. [Consistency Models](#consistency-models)
7. [Error Handling](#error-handling)
8. [Design Patterns](#design-patterns)

## System Overview

### Scale Estimates

- **Daily Orders**: 10 million orders/day
- **Peak Orders**: 50,000 orders/minute (during sales events)
- **Users**: 500 million+ registered users
- **Products**: 500 million+ products
- **Storage**: Petabytes of order data
- **Read/Write Ratio**: 80:20 (read-heavy)

### Capacity Planning

```
Peak Load: 50,000 orders/minute
Average Order Size: 2.5 items
Peak Items: 125,000 items/minute

Order Creation:
- Write: 50,000/min = 833/sec
- With 3x replication: ~2,500 writes/sec per region

Order Retrieval:
- Read: 400,000/min = 6,666/sec
- With caching (80% hit rate): ~1,333 DB reads/sec
```

## Architecture Patterns

### 1. Microservices Architecture

**Benefits:**
- Independent scaling
- Technology diversity
- Fault isolation
- Team autonomy

**Challenges:**
- Service communication overhead
- Distributed transactions
- Data consistency
- Network latency

**Solution:**
- Event-driven communication
- Saga pattern for distributed transactions
- Eventual consistency where acceptable
- Service mesh for communication

### 2. Event-Driven Architecture

**Event Types:**
- OrderCreated
- OrderPaid
- OrderShipped
- OrderDelivered
- OrderCancelled
- InventoryReserved
- InventoryReleased
- PaymentProcessed
- PaymentFailed

**Event Flow:**
```
Order Service → OrderCreated Event → Kafka
                                    ├─→ Inventory Service (reserve)
                                    ├─→ Payment Service (process)
                                    ├─→ Notification Service (email)
                                    └─→ Analytics Service (metrics)
```

### 3. CQRS (Command Query Responsibility Segregation)

**Command Side (Write):**
- Optimized for writes
- Strong consistency
- Normalized data
- Transaction support

**Query Side (Read):**
- Optimized for reads
- Denormalized data
- Read replicas
- Materialized views

**Benefits:**
- Independent scaling
- Optimized data models
- Better performance

## Service Design

### Order Service

#### Responsibilities
- Order lifecycle management
- Order state transitions
- Order validation
- Order history

#### Data Model
```json
{
  "orderId": "ORD-123456789",
  "userId": "USR-987654321",
  "status": "PENDING_PAYMENT",
  "items": [
    {
      "productId": "PROD-001",
      "quantity": 2,
      "price": 29.99,
      "subtotal": 59.98
    }
  ],
  "totalAmount": 69.98,
  "shippingAddress": {...},
  "billingAddress": {...},
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-15T10:30:00Z"
}
```

#### State Machine
```
PENDING_PAYMENT → PAID → PROCESSING → SHIPPED → DELIVERED
                      ↓
                  CANCELLED
```

#### API Endpoints
- `POST /orders` - Create order
- `GET /orders/{orderId}` - Get order
- `PUT /orders/{orderId}` - Update order
- `DELETE /orders/{orderId}` - Cancel order
- `GET /orders` - List orders

#### Database Schema
```sql
CREATE TABLE orders (
    order_id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    shipping_address JSONB NOT NULL,
    billing_address JSONB NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_created_at (created_at)
);

CREATE TABLE order_items (
    id BIGSERIAL PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    product_id VARCHAR(50) NOT NULL,
    quantity INT NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    subtotal DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);
```

### Inventory Service

#### Responsibilities
- Inventory checks
- Stock reservation
- Inventory updates
- Multi-warehouse management

#### Key Operations
1. **Check Availability**
   - Query inventory for product
   - Check warehouse availability
   - Return available quantity

2. **Reserve Inventory**
   - Lock inventory for order
   - Set expiration time
   - Release on timeout/cancel

3. **Update Inventory**
   - Decrease on shipment
   - Increase on return
   - Handle overselling

#### Database Schema
```sql
CREATE TABLE inventory (
    product_id VARCHAR(50) PRIMARY KEY,
    warehouse_id VARCHAR(50) NOT NULL,
    available_quantity INT NOT NULL,
    reserved_quantity INT NOT NULL DEFAULT 0,
    total_quantity INT NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    INDEX idx_warehouse (warehouse_id)
);

CREATE TABLE inventory_reservations (
    reservation_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    product_id VARCHAR(50) NOT NULL,
    warehouse_id VARCHAR(50) NOT NULL,
    quantity INT NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    status VARCHAR(20) NOT NULL,
    INDEX idx_order_id (order_id),
    INDEX idx_expires_at (expires_at)
);
```

#### Distributed Locking
- Use Redis for distributed locks
- Lock key: `inventory:{product_id}:{warehouse_id}`
- TTL: 5 minutes
- Retry mechanism with exponential backoff

### Payment Service

#### Responsibilities
- Payment processing
- Payment gateway integration
- Refund processing
- Payment reconciliation

#### Payment Flow
```
1. Order Service → Payment Service (process payment)
2. Payment Service → Payment Gateway (charge)
3. Payment Gateway → Payment Service (callback)
4. Payment Service → Order Service (update status)
5. Payment Service → Notification Service (send receipt)
```

#### Idempotency
- Use idempotency keys
- Store payment attempts
- Prevent duplicate charges
- Handle retries safely

#### Database Schema
```sql
CREATE TABLE payments (
    payment_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    user_id VARCHAR(50) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    currency VARCHAR(3) NOT NULL,
    payment_method VARCHAR(20) NOT NULL,
    status VARCHAR(20) NOT NULL,
    gateway_transaction_id VARCHAR(100),
    idempotency_key VARCHAR(100) UNIQUE,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    INDEX idx_order_id (order_id),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status)
);
```

### Shipping Service

#### Responsibilities
- Shipping cost calculation
- Carrier integration
- Delivery tracking
- Address validation

#### Shipping Cost Calculation
- Weight-based pricing
- Distance-based pricing
- Carrier-specific rates
- Promotional shipping

#### Database Schema
```sql
CREATE TABLE shipments (
    shipment_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    carrier VARCHAR(50) NOT NULL,
    tracking_number VARCHAR(100),
    status VARCHAR(20) NOT NULL,
    shipping_cost DECIMAL(10,2) NOT NULL,
    estimated_delivery_date DATE,
    actual_delivery_date DATE,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    INDEX idx_order_id (order_id),
    INDEX idx_tracking_number (tracking_number)
);
```

## Data Flow

### Order Creation Flow

```
1. User → API Gateway → Order Service
2. Order Service → Inventory Service (check availability)
3. Order Service → Payment Service (validate payment method)
4. Order Service → Create order (DB write)
5. Order Service → Publish OrderCreated event (Kafka)
6. Inventory Service → Reserve inventory (on event)
7. Payment Service → Process payment (on event)
8. Notification Service → Send confirmation email (on event)
```

### Order Cancellation Flow

```
1. User → API Gateway → Order Service (cancel order)
2. Order Service → Check order status
3. Order Service → Update order status to CANCELLED
4. Order Service → Publish OrderCancelled event
5. Inventory Service → Release reserved inventory (on event)
6. Payment Service → Process refund (on event)
7. Notification Service → Send cancellation email (on event)
```

## Event-Driven Architecture

### Event Schema

```json
{
  "eventId": "evt-123456789",
  "eventType": "OrderCreated",
  "aggregateId": "ORD-123456789",
  "aggregateType": "Order",
  "version": 1,
  "timestamp": "2024-01-15T10:30:00Z",
  "payload": {
    "orderId": "ORD-123456789",
    "userId": "USR-987654321",
    "totalAmount": 69.98,
    "items": [...]
  },
  "metadata": {
    "correlationId": "corr-123",
    "causationId": "evt-123456788"
  }
}
```

### Event Topics

- `orders.created`
- `orders.paid`
- `orders.shipped`
- `orders.delivered`
- `orders.cancelled`
- `inventory.reserved`
- `inventory.released`
- `payments.processed`
- `payments.failed`
- `payments.refunded`

### Event Consumers

**OrderCreated Event:**
- Inventory Service (reserve inventory)
- Payment Service (process payment)
- Notification Service (send confirmation)
- Analytics Service (record metrics)
- Search Service (index order)

**OrderCancelled Event:**
- Inventory Service (release inventory)
- Payment Service (process refund)
- Notification Service (send cancellation)
- Analytics Service (update metrics)

## Consistency Models

### Strong Consistency (Required)

- Order creation
- Payment processing
- Inventory reservation
- Order cancellation

**Implementation:**
- Database transactions
- Distributed transactions (Saga pattern)
- Two-phase commit where needed

### Eventual Consistency (Acceptable)

- Order search indexing
- Analytics updates
- Notification delivery
- Cache invalidation

**Implementation:**
- Event-driven updates
- Background jobs
- Retry mechanisms

## Error Handling

### Error Types

1. **Transient Errors**
   - Network timeouts
   - Temporary service unavailability
   - Rate limiting

   **Handling:**
   - Retry with exponential backoff
   - Circuit breaker pattern
   - Fallback mechanisms

2. **Permanent Errors**
   - Invalid input
   - Business rule violations
   - Insufficient inventory

   **Handling:**
   - Return error immediately
   - Log for analysis
   - Notify user

3. **Partial Failures**
   - Order created but payment failed
   - Payment processed but inventory unavailable

   **Handling:**
   - Saga pattern for compensation
   - Idempotent operations
   - Manual intervention queue

### Retry Strategy

```yaml
Retry Configuration:
  Max Attempts: 3
  Initial Delay: 100ms
  Max Delay: 5s
  Backoff Multiplier: 2
  Jitter: true
```

### Circuit Breaker

```yaml
Circuit Breaker:
  Failure Threshold: 5
  Success Threshold: 2
  Timeout: 60s
  Half-Open Max Calls: 3
```

## Design Patterns

### 1. Saga Pattern

**Use Case:** Distributed transactions across services

**Implementation:**
- Choreography-based saga
- Each service handles its own compensation
- Event-driven coordination

**Example:**
```
Order Created → Reserve Inventory → Process Payment
     ↓              ↓                    ↓
  On Failure: Release Inventory → Refund Payment
```

### 2. CQRS Pattern

**Use Case:** Separate read and write models

**Implementation:**
- Write model: Normalized, transactional
- Read model: Denormalized, optimized for queries
- Event sourcing for synchronization

### 3. Event Sourcing

**Use Case:** Complete audit trail and state reconstruction

**Implementation:**
- Store all events
- Rebuild state from events
- Snapshot for performance

### 4. API Gateway Pattern

**Use Case:** Single entry point for clients

**Responsibilities:**
- Request routing
- Authentication/Authorization
- Rate limiting
- Request/Response transformation
- Protocol translation

### 5. Bulkhead Pattern

**Use Case:** Fault isolation

**Implementation:**
- Separate thread pools
- Resource isolation
- Prevent cascade failures

### 6. Throttling Pattern

**Use Case:** Rate limiting and backpressure

**Implementation:**
- Token bucket algorithm
- Sliding window
- Per-user limits
- Per-service limits

---

**Next Steps:**
- Review [API_Design.md](./API_Design.md) for API specifications
- Review [Database_Schema.md](./Database_Schema.md) for database design
- Review [Scalability.md](./Scalability.md) for scaling strategies

