# Inventory Data Model

## Purpose

Inventory represents the stock state of a product.

## Data Model

```mermaid
erDiagram
    PRODUCT ||--|| INVENTORY : has

    PRODUCT {
        bigint id PK
        varchar sku
        varchar name
    }

    INVENTORY {
        bigint id PK
        bigint product_id FK
        bigint on_hand
        bigint reserved
        bigint version
    }
```

## Invariants

- `on_hand >= 0`
- `reserved >= 0`
- `reserved <= on_hand`

## Derived State

```text
available = on_hand - reserved
```