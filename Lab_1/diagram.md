```mermaid
erDiagram
    User |o--o{ Cart : has
    User ||--o{ Order : places
    Product ||--|{ ProductVariant : "has variants"
    Cart ||--o{ CartItem : contains
    ProductVariant ||--o{ CartItem : "refers to"
    Order ||--|{ OrderItem : contains
    ProductVariant ||--o{ OrderItem : "refers to"
    Order ||--o{ Payment : paid_by
    Order ||--o| Shipment : shipped_via

    User {
        string name
        string email
    }
    Product {
        string title
        string description
    }
    ProductVariant {
        string size
        string color
        decimal price
        int stock
    }
    Cart {
        string session_id
    }
    CartItem {
        int quantity
    }
    Order {
        string status
        decimal total_amount
    }
    OrderItem {
        int quantity
        decimal unit_price
    }
    Payment {
        string payment_method
        string payment_status
    }
    Shipment {
        string tracking_number
        string delivery_status
    }
```
