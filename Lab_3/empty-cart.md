# Порожній кошик

```mermaid
sequenceDiagram
    actor Buyer as Покупець
    participant Handler as Оформлення
    participant Cart as Кошик

    Buyer->>Handler: submitOrder()
    activate Handler
    Handler->>Cart: lines()
    Cart-->>Handler: порожній список
    break список порожній
        Handler-->>Buyer: замовлення не створено
        deactivate Handler
    end
```
