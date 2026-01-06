# 📡 Amazon Order System - API Design

## Table of Contents

1. [API Overview](#api-overview)
2. [Authentication](#authentication)
3. [API Versioning](#api-versioning)
4. [Error Handling](#error-handling)
5. [Rate Limiting](#rate-limiting)
6. [Order APIs](#order-apis)
7. [Payment APIs](#payment-apis)
8. [Inventory APIs](#inventory-apis)
9. [Shipping APIs](#shipping-apis)
10. [Webhooks](#webhooks)

## API Overview

### Base URL
```
Production: https://api.amazon-orders.com/v1
Staging: https://api-staging.amazon-orders.com/v1
```

### API Principles
- **RESTful Design**: Follow REST conventions
- **JSON Format**: All requests/responses in JSON
- **Idempotency**: Critical operations are idempotent
- **Versioning**: URL-based versioning
- **Pagination**: Cursor-based pagination
- **Filtering**: Query parameter filtering

### Response Format

**Success Response:**
```json
{
  "success": true,
  "data": {
    // Response data
  },
  "metadata": {
    "requestId": "req-123456789",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

**Error Response:**
```json
{
  "success": false,
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "Order with ID ORD-123456789 not found",
    "details": {
      "orderId": "ORD-123456789"
    }
  },
  "metadata": {
    "requestId": "req-123456789",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

## Authentication

### OAuth 2.0 / JWT

**Request Header:**
```
Authorization: Bearer <access_token>
```

**Token Refresh:**
```
POST /auth/refresh
{
  "refreshToken": "refresh_token_here"
}
```

### API Keys (Service-to-Service)
```
X-API-Key: <api_key>
X-Service-Name: order-service
```

## API Versioning

**URL-based versioning:**
```
/v1/orders
/v2/orders
```

**Header-based versioning (optional):**
```
Accept: application/vnd.amazon-orders.v1+json
```

## Error Handling

### HTTP Status Codes

- `200 OK` - Success
- `201 Created` - Resource created
- `400 Bad Request` - Invalid request
- `401 Unauthorized` - Authentication required
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found
- `409 Conflict` - Resource conflict
- `422 Unprocessable Entity` - Validation error
- `429 Too Many Requests` - Rate limit exceeded
- `500 Internal Server Error` - Server error
- `503 Service Unavailable` - Service unavailable

### Error Codes

| Code | Description |
|------|-------------|
| `INVALID_REQUEST` | Request validation failed |
| `UNAUTHORIZED` | Authentication required |
| `FORBIDDEN` | Insufficient permissions |
| `ORDER_NOT_FOUND` | Order does not exist |
| `INSUFFICIENT_INVENTORY` | Not enough stock available |
| `PAYMENT_FAILED` | Payment processing failed |
| `ORDER_ALREADY_CANCELLED` | Order already cancelled |
| `INVALID_ORDER_STATE` | Invalid order state transition |
| `RATE_LIMIT_EXCEEDED` | Too many requests |
| `SERVICE_UNAVAILABLE` | Service temporarily unavailable |

## Rate Limiting

### Limits

- **Authenticated Users**: 1000 requests/hour
- **Service Accounts**: 10000 requests/hour
- **Public Endpoints**: 100 requests/hour

### Headers

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1642248000
```

## Order APIs

### Create Order

**Endpoint:** `POST /orders`

**Request:**
```json
{
  "userId": "USR-987654321",
  "items": [
    {
      "productId": "PROD-001",
      "quantity": 2,
      "price": 29.99
    },
    {
      "productId": "PROD-002",
      "quantity": 1,
      "price": 49.99
    }
  ],
  "shippingAddress": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "zipCode": "94102",
    "country": "USA"
  },
  "billingAddress": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "zipCode": "94102",
    "country": "USA"
  },
  "paymentMethodId": "PM-123456789",
  "idempotencyKey": "idemp-key-123456789"
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "orderId": "ORD-123456789",
    "status": "PENDING_PAYMENT",
    "totalAmount": 109.98,
    "items": [
      {
        "productId": "PROD-001",
        "quantity": 2,
        "price": 29.99,
        "subtotal": 59.98
      },
      {
        "productId": "PROD-002",
        "quantity": 1,
        "price": 49.99,
        "subtotal": 49.99
      }
    ],
    "shippingAddress": {...},
    "billingAddress": {...},
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

**Errors:**
- `400` - Invalid request
- `409` - Duplicate order (idempotency key)
- `422` - Validation error
- `503` - Service unavailable

### Get Order

**Endpoint:** `GET /orders/{orderId}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "orderId": "ORD-123456789",
    "userId": "USR-987654321",
    "status": "SHIPPED",
    "totalAmount": 109.98,
    "items": [...],
    "shippingAddress": {...},
    "billingAddress": {...},
    "payment": {
      "paymentId": "PAY-123456789",
      "status": "COMPLETED",
      "amount": 109.98,
      "method": "CREDIT_CARD"
    },
    "shipment": {
      "shipmentId": "SHIP-123456789",
      "trackingNumber": "1Z999AA10123456784",
      "carrier": "UPS",
      "status": "IN_TRANSIT",
      "estimatedDeliveryDate": "2024-01-20"
    },
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-16T08:15:00Z"
  }
}
```

**Errors:**
- `404` - Order not found
- `403` - Insufficient permissions

### Update Order

**Endpoint:** `PUT /orders/{orderId}`

**Request:**
```json
{
  "shippingAddress": {
    "street": "456 New St",
    "city": "Los Angeles",
    "state": "CA",
    "zipCode": "90001",
    "country": "USA"
  }
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "orderId": "ORD-123456789",
    "status": "PENDING_PAYMENT",
    "updatedAt": "2024-01-15T11:00:00Z"
  }
}
```

**Errors:**
- `400` - Invalid request
- `404` - Order not found
- `422` - Invalid order state (e.g., already shipped)

### Cancel Order

**Endpoint:** `DELETE /orders/{orderId}`

**Query Parameters:**
- `reason` (optional): Cancellation reason

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "orderId": "ORD-123456789",
    "status": "CANCELLED",
    "cancelledAt": "2024-01-15T11:30:00Z",
    "refund": {
      "refundId": "REF-123456789",
      "amount": 109.98,
      "status": "PROCESSING"
    }
  }
}
```

**Errors:**
- `404` - Order not found
- `422` - Cannot cancel (e.g., already delivered)

### List Orders

**Endpoint:** `GET /orders`

**Query Parameters:**
- `userId` (optional): Filter by user ID
- `status` (optional): Filter by status
- `startDate` (optional): Start date (ISO 8601)
- `endDate` (optional): End date (ISO 8601)
- `limit` (optional): Page size (default: 20, max: 100)
- `cursor` (optional): Pagination cursor

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "orders": [
      {
        "orderId": "ORD-123456789",
        "status": "SHIPPED",
        "totalAmount": 109.98,
        "createdAt": "2024-01-15T10:30:00Z"
      },
      ...
    ],
    "pagination": {
      "nextCursor": "cursor-123",
      "hasMore": true,
      "total": 150
    }
  }
}
```

## Payment APIs

### Process Payment

**Endpoint:** `POST /orders/{orderId}/payments`

**Request:**
```json
{
  "paymentMethodId": "PM-123456789",
  "amount": 109.98,
  "idempotencyKey": "pay-idemp-key-123"
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "paymentId": "PAY-123456789",
    "orderId": "ORD-123456789",
    "status": "COMPLETED",
    "amount": 109.98,
    "method": "CREDIT_CARD",
    "transactionId": "TXN-123456789",
    "processedAt": "2024-01-15T10:35:00Z"
  }
}
```

**Errors:**
- `400` - Invalid request
- `404` - Order not found
- `402` - Payment failed
- `409` - Duplicate payment

### Get Payment

**Endpoint:** `GET /payments/{paymentId}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "paymentId": "PAY-123456789",
    "orderId": "ORD-123456789",
    "status": "COMPLETED",
    "amount": 109.98,
    "method": "CREDIT_CARD",
    "transactionId": "TXN-123456789",
    "processedAt": "2024-01-15T10:35:00Z"
  }
}
```

### Refund Payment

**Endpoint:** `POST /payments/{paymentId}/refunds`

**Request:**
```json
{
  "amount": 109.98,
  "reason": "Order cancelled",
  "idempotencyKey": "refund-idemp-key-123"
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "refundId": "REF-123456789",
    "paymentId": "PAY-123456789",
    "amount": 109.98,
    "status": "PROCESSING",
    "reason": "Order cancelled",
    "createdAt": "2024-01-15T11:30:00Z"
  }
}
```

## Inventory APIs

### Check Inventory

**Endpoint:** `GET /inventory/products/{productId}`

**Query Parameters:**
- `warehouseId` (optional): Specific warehouse

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "productId": "PROD-001",
    "warehouses": [
      {
        "warehouseId": "WH-001",
        "availableQuantity": 100,
        "reservedQuantity": 5,
        "totalQuantity": 105
      },
      {
        "warehouseId": "WH-002",
        "availableQuantity": 50,
        "reservedQuantity": 2,
        "totalQuantity": 52
      }
    ],
    "totalAvailable": 150,
    "totalReserved": 7
  }
}
```

### Reserve Inventory

**Endpoint:** `POST /inventory/reservations`

**Request:**
```json
{
  "orderId": "ORD-123456789",
  "items": [
    {
      "productId": "PROD-001",
      "quantity": 2,
      "warehouseId": "WH-001"
    }
  ],
  "expiresIn": 300
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "reservationId": "RES-123456789",
    "orderId": "ORD-123456789",
    "items": [
      {
        "productId": "PROD-001",
        "quantity": 2,
        "warehouseId": "WH-001",
        "reserved": true
      }
    ],
    "expiresAt": "2024-01-15T10:35:00Z"
  }
}
```

### Release Inventory

**Endpoint:** `DELETE /inventory/reservations/{reservationId}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "reservationId": "RES-123456789",
    "released": true,
    "releasedAt": "2024-01-15T11:30:00Z"
  }
}
```

## Shipping APIs

### Calculate Shipping

**Endpoint:** `POST /shipping/calculate`

**Request:**
```json
{
  "items": [
    {
      "productId": "PROD-001",
      "quantity": 2,
      "weight": 1.5,
      "dimensions": {
        "length": 10,
        "width": 8,
        "height": 6
      }
    }
  ],
  "shippingAddress": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "zipCode": "94102",
    "country": "USA"
  },
  "originWarehouse": "WH-001"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "options": [
      {
        "carrier": "UPS",
        "service": "GROUND",
        "cost": 8.99,
        "estimatedDays": 5,
        "estimatedDeliveryDate": "2024-01-20"
      },
      {
        "carrier": "UPS",
        "service": "EXPRESS",
        "cost": 24.99,
        "estimatedDays": 2,
        "estimatedDeliveryDate": "2024-01-17"
      },
      {
        "carrier": "FEDEX",
        "service": "STANDARD",
        "cost": 9.99,
        "estimatedDays": 4,
        "estimatedDeliveryDate": "2024-01-19"
      }
    ]
  }
}
```

### Get Tracking

**Endpoint:** `GET /shipping/tracking/{trackingNumber}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "trackingNumber": "1Z999AA10123456784",
    "carrier": "UPS",
    "status": "IN_TRANSIT",
    "events": [
      {
        "timestamp": "2024-01-16T08:00:00Z",
        "location": "San Francisco, CA",
        "status": "PICKED_UP",
        "description": "Package picked up"
      },
      {
        "timestamp": "2024-01-16T14:30:00Z",
        "location": "Oakland, CA",
        "status": "IN_TRANSIT",
        "description": "In transit to destination"
      }
    ],
    "estimatedDeliveryDate": "2024-01-20",
    "currentLocation": "Oakland, CA"
  }
}
```

## Webhooks

### Webhook Events

- `order.created`
- `order.paid`
- `order.shipped`
- `order.delivered`
- `order.cancelled`
- `payment.processed`
- `payment.failed`
- `payment.refunded`
- `shipment.tracking_updated`

### Webhook Payload

```json
{
  "eventId": "evt-123456789",
  "eventType": "order.shipped",
  "timestamp": "2024-01-16T08:00:00Z",
  "data": {
    "orderId": "ORD-123456789",
    "shipmentId": "SHIP-123456789",
    "trackingNumber": "1Z999AA10123456784",
    "carrier": "UPS"
  }
}
```

### Webhook Security

- **Signature Verification**: HMAC-SHA256 signature
- **Retry Mechanism**: Exponential backoff
- **Idempotency**: Event ID deduplication

---

**Next Steps:**
- Review [Database_Schema.md](./Database_Schema.md) for database design
- Review [Scalability.md](./Scalability.md) for scaling strategies

