# ORDER MANAGEMENT SYSTEM (OMS)

## Enterprise Final Technical Design Document

---

## 1. Executive Summary

Tài liệu này mô tả **thiết kế kỹ thuật cuối cùng (Final Enterprise Design)** cho hệ thống **Order Management System (OMS)** được xây dựng theo kiến trúc **Modular Monolith**.

Mục tiêu chính:
- Đảm bảo **Strong Consistency** cho nghiệp vụ cốt lõi (Order – Inventory – Payment)
- Giữ kiến trúc **đơn giản, dễ vận hành**, tránh over-engineering
- Chuẩn bị sẵn nền tảng để **tách Microservice trong tương lai** nếu cần

Tài liệu được viết theo chuẩn **Technical Design Document (TDD)** trong doanh nghiệp.

---

## 2. Business Context & Requirements

### 2.1 Business Goals

- Xử lý đơn hàng chính xác, không overselling
- Thanh toán an toàn, hỗ trợ nhiều cổng
- Dễ mở rộng nghiệp vụ trong tương lai

### 2.2 Non-Functional Requirements

| Yêu cầu | Mô tả |
|------|------|
| Consistency | Strong consistency trong transaction |
| Performance | Response < 300ms cho API chính |
| Scalability | Scale theo chiều ngang ở mức ứng dụng |
| Availability | 99.9% |
| Maintainability | Code dễ đọc, dễ mở rộng |

---

## 3. Architecture Overview

### 3.1 Architectural Style

- Modular Monolith
- Layered Architecture
- Single Deployment Unit
- Single Database

### 3.2 High-level Diagram

```
Client
  ↓
API Layer (Controller)
  ↓
Application Service (@Transactional)
  ↓
┌─────────────┬──────────────┬──────────────┐
│ OrderModule │ InventoryMod │ PaymentMod   │
└─────────────┴──────────────┴──────────────┘
  ↓
Shared Database (PostgreSQL)
  ↓
Redis / RabbitMQ
```

---

## 4. Module Decomposition

### 4.1 Order Module

**Responsibilities**:
- Tạo và quản lý đơn hàng
- Điều phối nghiệp vụ Order – Inventory – Payment

**Key Entities**:
- Order
- OrderItem

---

### 4.2 Inventory Module

**Responsibilities**:
- Quản lý tồn kho
- Đảm bảo không overselling

**Concurrency Strategy**:
- Pessimistic Lock (`SELECT FOR UPDATE`)
- Optional Redis Distributed Lock khi scale

---

### 4.3 Payment Module (Critical Module)

**Responsibilities**:
- Tích hợp nhiều cổng thanh toán
- Lưu transaction phục vụ đối soát
- Đảm bảo idempotency webhook

**Design Pattern**:
- Strategy Pattern cho Payment Gateway

---

## 5. Transaction & Consistency Design

### 5.1 Transaction Boundary

- Mỗi Use Case = 1 Transaction
- Transaction đặt tại Application Service

### 5.2 Transaction Flow (Place Order)

1. Validate request
2. Create Order (PENDING)
3. Deduct Inventory (Pessimistic Lock)
4. Initialize Payment
5. Commit Transaction

---

## 6. Concurrency Control

### 6.1 Inventory Locking

```sql
SELECT * FROM inventory WHERE product_id = ? FOR UPDATE;
```

### 6.2 Redis Lock (Optional)

- Dùng khi có nhiều instance ứng dụng
- Bảo vệ critical section

---

## 7. Database Design

### 7.1 Core Tables

- orders
- order_items
- inventory
- payment_transactions

### 7.2 Payment Transaction Table

```sql
payment_transactions(
  id,
  order_id,
  provider,
  provider_txn_id,
  amount,
  status,
  raw_response,
  created_at,
  updated_at
)
```

---

## 8. Payment Processing & Idempotency

### 8.1 Webhook Handling

- Unique index (provider, provider_txn_id)
- Webhook gọi nhiều lần chỉ xử lý một lần

### 8.2 Failure Scenario

- Payment thành công nhưng Order chưa cập nhật
- Retry & reconciliation job

---

## 9. Async Processing & Messaging

RabbitMQ được sử dụng cho:
- Retry thanh toán
- Delay job (auto-cancel order)
- Audit log

Không dùng để giao tiếp nghiệp vụ chính.

---

## 10. Configuration Management

- Spring Boot configuration theo environment
- application.yml / application-prod.yml

---

## 11. Source Code Structure

```
oms-application
 ├── order
 ├── inventory
 ├── payment
 ├── common
```

---

## 12. Observability & Error Handling

- Centralized logging
- Trace ID cho mỗi request
- Custom Business Exception

---

## 13. Security Considerations

- Idempotency key
- Rate limiting
- Input validation

---

## 14. Future Evolution

- Tách Payment thành Microservice
- Áp dụng Saga khi cần
- Thêm Reporting Service

---

## 15. Architecture Decision Summary

| Decision | Reason |
|--------|--------|
| Modular Monolith | Strong consistency, dễ vận hành |
| Single DB | Đơn giản, hiệu quả |
| Pessimistic Lock | Tránh overselling |
| Strategy Pattern | Dễ mở rộng payment |

---

**End of Enterprise Design Document**

