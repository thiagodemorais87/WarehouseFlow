# Modelo relacional (Mermaid)

> Gerado por `scripts/gerar_pdf_relacionamentos.py` a partir dos modelos. Não edite à mão.
> O GitHub renderiza o diagrama abaixo. A versão para o relatório é `Modelo_Relacional_WarehouseFlow.pdf`.

```mermaid
erDiagram
    roles |o--o{ users : "role_id"
    warehouses |o--o{ locations : "warehouse_id"
    locations ||--o{ stock : "location_id"
    products ||--o{ stock : "product_id"
    orders ||--o{ order_items : "order_id"
    products ||--o{ order_items : "product_id"
    users |o--o{ tasks : "assigned_user_id"
    orders ||--o{ tasks : "order_id"
    locations |o--o{ optimization_results : "suggested_location_id"
    tasks ||--o{ optimization_results : "task_id"
    users ||..o{ optimization_runs : "user_id (ref. logica)"
    orders ||..o{ optimization_runs : "order_id (ref. logica)"
    roles {
        serial id PK
        varchar name UK
    }
    users {
        serial id PK
        varchar name
        varchar email UK
        varchar password_hash
        integer role_id FK
        boolean is_active
        timestamp created_at
    }
    warehouses {
        serial id PK
        varchar name
        text address
    }
    locations {
        serial id PK
        integer warehouse_id FK
        varchar code UK
        varchar aisle
        varchar rack
        varchar shelf
        boolean is_active
    }
    products {
        serial id PK
        varchar sku UK
        varchar name
        text description
        decimal weight
        decimal volume
    }
    stock {
        serial id PK
        integer product_id FK
        integer location_id FK
        integer quantity
        timestamp last_updated
    }
    orders {
        serial id PK
        varchar type
        varchar status
        timestamp created_at
    }
    order_items {
        serial id PK
        integer order_id FK
        integer product_id FK
        integer quantity
    }
    tasks {
        serial id PK
        varchar type
        varchar status
        integer order_id FK
        integer assigned_user_id FK
        timestamp created_at
    }
    optimization_results {
        serial id PK
        integer task_id FK
        integer suggested_location_id FK
        jsonb suggested_route
        decimal score
        timestamp created_at
    }
    optimization_runs {
        serial id PK
        integer user_id
        varchar user_email
        timestamp executed_at
        varchar source
        integer order_id
        jsonb original_route
        jsonb nearest_neighbor_route
        jsonb two_opt_route
        double precision distance_before
        double precision nearest_neighbor_distance
        double precision two_opt_distance
        double precision distance_after
        double precision distance_reduction
        double precision reduction_percent
        double precision execution_time_ms
        integer locations_count
    }
```

Linha contínua = chave estrangeira; pontilhada = referência lógica (sem FK).
