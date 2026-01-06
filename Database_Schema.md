# 🗄️ Amazon Order System - Database Schema

## Table of Contents

1. [Database Strategy](#database-strategy)
2. [Order Service Database](#order-service-database)
3. [Inventory Service Database](#inventory-service-database)
4. [Payment Service Database](#payment-service-database)
5. [Shipping Service Database](#shipping-service-database)
6. [User Service Database](#user-service-database)
7. [Indexing Strategy](#indexing-strategy)
8. [Partitioning Strategy](#partitioning-strategy)
9. [Data Retention](#data-retention)

## Database Strategy

### Multi-Database Approach

- **Order Service**: PostgreSQL (ACID compliance)
- **Inventory Service**: PostgreSQL + Redis (caching)
- **Payment Service**: PostgreSQL (transactional)
- **Shipping Service**: PostgreSQL
- **Analytics**: ClickHouse (time-series)
- **Search**: Elasticsearch (full-text search)
- **Cache**: Redis (in-memory)

### Database Replication

- **Primary Database**: Write operations
- **Read Replicas**: Read operations (3-5 replicas)
- **Cross-Region Replication**: Disaster recovery
- **Replication Lag**: < 100ms

## Order Service Database

### Orders Table

```sql
CREATE TABLE orders (
    order_id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL CHECK (status IN (
        'PENDING_PAYMENT',
        'PAID',
        'PROCESSING',
        'SHIPPED',
        'DELIVERED',
        'CANCELLED',
        'REFUNDED'
    )),
    total_amount DECIMAL(10,2) NOT NULL CHECK (total_amount >= 0),
    currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    shipping_address JSONB NOT NULL,
    billing_address JSONB NOT NULL,
    payment_method_id VARCHAR(50),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    cancelled_at TIMESTAMP,
    cancelled_reason VARCHAR(255),
    
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_created_at (created_at),
    INDEX idx_user_status (user_id, status),
    INDEX idx_created_at_status (created_at, status)
) PARTITION BY RANGE (created_at);
```

### Order Items Table

```sql
CREATE TABLE order_items (
    id BIGSERIAL PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    product_id VARCHAR(50) NOT NULL,
    product_name VARCHAR(255) NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10,2) NOT NULL CHECK (unit_price >= 0),
    subtotal DECIMAL(10,2) NOT NULL CHECK (subtotal >= 0),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    INDEX idx_order_id (order_id),
    INDEX idx_product_id (product_id)
);
```

### Order Status History Table

```sql
CREATE TABLE order_status_history (
    id BIGSERIAL PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    previous_status VARCHAR(20),
    new_status VARCHAR(20) NOT NULL,
    changed_by VARCHAR(50),
    reason VARCHAR(255),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    INDEX idx_order_id (order_id),
    INDEX idx_created_at (created_at)
);
```

### Order Events Table (Event Sourcing)

```sql
CREATE TABLE order_events (
    event_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    event_type VARCHAR(50) NOT NULL,
    event_version INT NOT NULL,
    payload JSONB NOT NULL,
    metadata JSONB,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_order_id (order_id),
    INDEX idx_event_type (event_type),
    INDEX idx_created_at (created_at)
) PARTITION BY RANGE (created_at);
```

## Inventory Service Database

### Inventory Table

```sql
CREATE TABLE inventory (
    product_id VARCHAR(50) NOT NULL,
    warehouse_id VARCHAR(50) NOT NULL,
    available_quantity INT NOT NULL DEFAULT 0 CHECK (available_quantity >= 0),
    reserved_quantity INT NOT NULL DEFAULT 0 CHECK (reserved_quantity >= 0),
    total_quantity INT NOT NULL CHECK (total_quantity >= 0),
    reorder_level INT NOT NULL DEFAULT 10,
    reorder_quantity INT NOT NULL DEFAULT 100,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    PRIMARY KEY (product_id, warehouse_id),
    INDEX idx_warehouse_id (warehouse_id),
    INDEX idx_available_quantity (available_quantity),
    INDEX idx_updated_at (updated_at)
);
```

### Inventory Reservations Table

```sql
CREATE TABLE inventory_reservations (
    reservation_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    product_id VARCHAR(50) NOT NULL,
    warehouse_id VARCHAR(50) NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    status VARCHAR(20) NOT NULL CHECK (status IN (
        'RESERVED',
        'CONFIRMED',
        'RELEASED',
        'EXPIRED'
    )),
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    released_at TIMESTAMP,
    
    INDEX idx_order_id (order_id),
    INDEX idx_product_warehouse (product_id, warehouse_id),
    INDEX idx_expires_at (expires_at),
    INDEX idx_status (status)
);
```

### Inventory Transactions Table

```sql
CREATE TABLE inventory_transactions (
    id BIGSERIAL PRIMARY KEY,
    product_id VARCHAR(50) NOT NULL,
    warehouse_id VARCHAR(50) NOT NULL,
    transaction_type VARCHAR(20) NOT NULL CHECK (transaction_type IN (
        'RESERVE',
        'CONFIRM',
        'RELEASE',
        'ADJUSTMENT',
        'RESTOCK',
        'RETURN'
    )),
    quantity INT NOT NULL,
    previous_quantity INT NOT NULL,
    new_quantity INT NOT NULL,
    reference_id VARCHAR(50),
    notes VARCHAR(255),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(50),
    
    INDEX idx_product_warehouse (product_id, warehouse_id),
    INDEX idx_transaction_type (transaction_type),
    INDEX idx_created_at (created_at),
    INDEX idx_reference_id (reference_id)
);
```

## Payment Service Database

### Payments Table

```sql
CREATE TABLE payments (
    payment_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    user_id VARCHAR(50) NOT NULL,
    amount DECIMAL(10,2) NOT NULL CHECK (amount > 0),
    currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    payment_method VARCHAR(20) NOT NULL CHECK (payment_method IN (
        'CREDIT_CARD',
        'DEBIT_CARD',
        'PAYPAL',
        'GIFT_CARD',
        'BANK_TRANSFER'
    )),
    payment_method_id VARCHAR(50),
    status VARCHAR(20) NOT NULL CHECK (status IN (
        'PENDING',
        'PROCESSING',
        'COMPLETED',
        'FAILED',
        'REFUNDED',
        'PARTIALLY_REFUNDED'
    )),
    gateway_transaction_id VARCHAR(100),
    gateway_response JSONB,
    idempotency_key VARCHAR(100) UNIQUE,
    failure_reason VARCHAR(255),
    processed_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_order_id (order_id),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_gateway_transaction_id (gateway_transaction_id),
    INDEX idx_idempotency_key (idempotency_key),
    INDEX idx_created_at (created_at)
) PARTITION BY RANGE (created_at);
```

### Refunds Table

```sql
CREATE TABLE refunds (
    refund_id VARCHAR(50) PRIMARY KEY,
    payment_id VARCHAR(50) NOT NULL,
    order_id VARCHAR(50) NOT NULL,
    amount DECIMAL(10,2) NOT NULL CHECK (amount > 0),
    currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    reason VARCHAR(255),
    status VARCHAR(20) NOT NULL CHECK (status IN (
        'PENDING',
        'PROCESSING',
        'COMPLETED',
        'FAILED'
    )),
    gateway_refund_id VARCHAR(100),
    gateway_response JSONB,
    idempotency_key VARCHAR(100) UNIQUE,
    processed_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (payment_id) REFERENCES payments(payment_id),
    INDEX idx_payment_id (payment_id),
    INDEX idx_order_id (order_id),
    INDEX idx_status (status),
    INDEX idx_created_at (created_at)
);
```

### Payment Methods Table

```sql
CREATE TABLE payment_methods (
    payment_method_id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL,
    type VARCHAR(20) NOT NULL,
    provider VARCHAR(50),
    last_four_digits VARCHAR(4),
    expiry_month INT,
    expiry_year INT,
    billing_address JSONB,
    is_default BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_user_id (user_id),
    INDEX idx_is_default (is_default),
    INDEX idx_is_active (is_active)
);
```

## Shipping Service Database

### Shipments Table

```sql
CREATE TABLE shipments (
    shipment_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    carrier VARCHAR(50) NOT NULL,
    service_type VARCHAR(50) NOT NULL,
    tracking_number VARCHAR(100) UNIQUE,
    status VARCHAR(20) NOT NULL CHECK (status IN (
        'PENDING',
        'LABEL_CREATED',
        'PICKED_UP',
        'IN_TRANSIT',
        'OUT_FOR_DELIVERY',
        'DELIVERED',
        'EXCEPTION',
        'RETURNED'
    )),
    shipping_cost DECIMAL(10,2) NOT NULL CHECK (shipping_cost >= 0),
    weight DECIMAL(8,2),
    dimensions JSONB,
    origin_address JSONB NOT NULL,
    destination_address JSONB NOT NULL,
    estimated_delivery_date DATE,
    actual_delivery_date DATE,
    delivered_to VARCHAR(255),
    delivery_signature VARCHAR(255),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_order_id (order_id),
    INDEX idx_tracking_number (tracking_number),
    INDEX idx_status (status),
    INDEX idx_carrier (carrier),
    INDEX idx_estimated_delivery_date (estimated_delivery_date)
);
```

### Shipment Tracking Events Table

```sql
CREATE TABLE shipment_tracking_events (
    id BIGSERIAL PRIMARY KEY,
    shipment_id VARCHAR(50) NOT NULL,
    tracking_number VARCHAR(100) NOT NULL,
    event_type VARCHAR(50) NOT NULL,
    location VARCHAR(255),
    description TEXT,
    timestamp TIMESTAMP NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (shipment_id) REFERENCES shipments(shipment_id) ON DELETE CASCADE,
    INDEX idx_shipment_id (shipment_id),
    INDEX idx_tracking_number (tracking_number),
    INDEX idx_timestamp (timestamp)
);
```

## User Service Database

### Users Table

```sql
CREATE TABLE users (
    user_id VARCHAR(50) PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone_number VARCHAR(20),
    date_of_birth DATE,
    is_active BOOLEAN DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_email (email),
    INDEX idx_username (username),
    INDEX idx_is_active (is_active)
);
```

### Addresses Table

```sql
CREATE TABLE addresses (
    address_id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL,
    address_type VARCHAR(20) NOT NULL CHECK (address_type IN (
        'SHIPPING',
        'BILLING',
        'BOTH'
    )),
    street VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100),
    zip_code VARCHAR(20) NOT NULL,
    country VARCHAR(100) NOT NULL,
    is_default BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_is_default (is_default)
);
```

## Indexing Strategy

### Primary Indexes
- Primary keys on all tables
- Foreign key indexes

### Secondary Indexes
- Frequently queried columns
- Composite indexes for common query patterns
- Partial indexes for filtered queries

### Index Maintenance
- Regular index analysis
- Reindexing for fragmentation
- Monitoring index usage

## Partitioning Strategy

### Time-Based Partitioning

**Orders Table:**
```sql
-- Monthly partitions
CREATE TABLE orders_2024_01 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE orders_2024_02 PARTITION OF orders
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
```

**Payments Table:**
```sql
-- Monthly partitions
CREATE TABLE payments_2024_01 PARTITION OF payments
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
```

**Order Events Table:**
```sql
-- Weekly partitions for high-volume events
CREATE TABLE order_events_2024_w01 PARTITION OF order_events
    FOR VALUES FROM ('2024-01-01') TO ('2024-01-08');
```

### Benefits
- Improved query performance
- Easier data archival
- Parallel query execution
- Reduced index size

## Data Retention

### Retention Policies

- **Active Orders**: Indefinite (until delivered/cancelled)
- **Completed Orders**: 7 years (compliance)
- **Order Events**: 2 years (then archive)
- **Payment Data**: 7 years (compliance)
- **Tracking Events**: 1 year
- **Analytics Data**: 3 years

### Archival Strategy

1. **Hot Storage**: Recent data (last 90 days)
2. **Warm Storage**: Older data (90 days - 2 years)
3. **Cold Storage**: Archived data (2+ years)
4. **Backup**: Long-term backups (7+ years)

### Archival Process

```sql
-- Move old orders to archive
INSERT INTO orders_archive
SELECT * FROM orders
WHERE created_at < NOW() - INTERVAL '2 years';

-- Delete from main table after archival
DELETE FROM orders
WHERE created_at < NOW() - INTERVAL '2 years';
```

## Database Optimization

### Query Optimization
- Use EXPLAIN ANALYZE for query plans
- Optimize slow queries
- Use appropriate JOIN types
- Avoid N+1 queries

### Connection Pooling
- PgBouncer for connection pooling
- Max connections: 200 per instance
- Connection timeout: 30 seconds

### Monitoring
- Query performance monitoring
- Slow query logging
- Index usage tracking
- Connection pool metrics

---

**Next Steps:**
- Review [Scalability.md](./Scalability.md) for scaling strategies
- Review [System_Design.md](./System_Design.md) for architecture details

