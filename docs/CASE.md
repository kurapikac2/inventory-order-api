# One order, even after a retry

A client reserves four of five units and loses the response. Retrying with the same key returns the original order, leaving one unit available. A different key starts an independent attempt.

```mermaid
flowchart LR
    A[POST /orders] --> B[Validate and group lines]
    B --> C{Key supplied?}
    C -->|Yes| D[Transaction lock per key]
    D --> E{Order exists?}
    E -->|Yes| F[Return current order or conflict]
    C -->|No| G[Conditional stock update]
    E -->|No| G
    G --> H[Commit order and lines]
```

## Try it

Apply the EF migration `OrderRequestKeys` before starting an existing database. Supply an optional `Idempotency-Key` header on `POST /orders`. Use 1–128 ASCII letters, digits, hyphens or underscores. Omit the header for independent orders.

With the demo write key, send `{"items":[{"productId":1,"quantity":4}]}` twice using the same idempotency key. Expect HTTP 201 and the same Location. Changing the total to three returns 409. Splitting four into two lines of two is equivalent.

PostgreSQL takes a transaction-scoped advisory lock before the lookup. A unique index is the final constraint. Keys are global to this single-writer demo and retained for the order lifetime. Retries return the current status, even after cancellation. Failed attempts leave no key behind. A multi-tenant version would scope keys and lookups by authenticated principal.

[Order service](../InventoryOrderApi/Services/OrderService.cs) · [Concurrent retries](../InventoryOrderApi.Tests/PostgresReservationTests.cs) · [HTTP tests](../InventoryOrderApi.Tests/ApiWorkflowTests.cs)

## Logical data model

```mermaid
erDiagram
    CATEGORY ||--o{ PRODUCT : contains
    ORDER_HEADER ||--|{ ORDER_LINE : includes
    PRODUCT ||--o{ ORDER_LINE : referenced_by
```
