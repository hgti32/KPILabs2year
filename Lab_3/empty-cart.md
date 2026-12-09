# Порожній кошик

```mermaid
sequenceDiagram
    actor Buyer as Покупець
    participant Cart as Кошик
    participant Order as Замовлення

    Buyer->>Order: submitOrder()
    activate Order
    Order->>Cart: lines()
    Cart-->>Order: порожній список
    opt кошик без позицій
        Order-->>Buyer: замовлення не створено
    end
    deactivate Order
```
