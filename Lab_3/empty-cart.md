# Порожній кошик

```mermaid
sequenceDiagram
    actor Buyer as Покупець
    participant Handler as Оформлення
    participant Cart as Кошик

    Buyer->>+Handler: 1. submitOrder()
    Handler->>Cart: 2. lines()
    activate Cart
    Cart-->>Handler: 3. порожній список
    deactivate Cart

    break список порожній
        Handler-->>-Buyer: 4. замовлення не створено
    end

```
