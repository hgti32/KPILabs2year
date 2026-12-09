# Оплата відхилена

```mermaid
sequenceDiagram
    actor Buyer as Покупець
    participant Cart as Кошик
    participant Variant as Варіант
    participant Order as Замовлення
    participant Payment as Оплата

    Buyer->>Order: submitOrder()
    activate Order
    Order->>Cart: lines()
    Cart-->>Order: 1 позиція, 2 шт
    Order->>Variant: stock()
    Variant-->>Order: 5
    Order->>Order: stockEnough(2)
    Order->>Order: setUnitPrice(800)
    Order->>Order: create(створено, 1600)
    activate Payment
    alt результат спроби
        Order->>Payment: recordAttempt(неуспішно)
        Payment-->>Order: спроба збережена
    else успішно
        Payment-->>Order: не цей сценарій
    end
    deactivate Payment
    Note over Order: у цьому сценарії гілка неуспішно, статус лишається створено
    Order-->>Buyer: замовлення не видалено
    deactivate Order
```
