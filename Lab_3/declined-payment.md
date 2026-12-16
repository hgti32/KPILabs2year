# Оплата відхилена

```mermaid
sequenceDiagram
    actor Buyer as Покупець
    participant Handler as Оформлення
    participant Cart as Кошик
    participant Variant as Варіант

    Buyer->>Handler: submitOrder()
    activate Handler
    Handler->>Cart: lines()
    Cart-->>Handler: 1 позиція, 2 шт
    Handler->>Variant: stock()
    Variant-->>Handler: 5
    Handler->>Handler: stockEnough(2)
    create participant Order as Замовлення
    Handler->>Order: create(створено, 1600)
    Note over Order: unit_price 800, відправлення не створюється
    Order-->>Handler: замовлення створено
    Handler-->>Buyer: замовлення створено
    Buyer->>Handler: сплатити()
    create participant Payment as Оплата
    Handler->>+Payment: recordAttempt()
    alt результат спроби відхилений
        Payment-->>Handler: неуспішно
        Note over Order: статус лишається створено
        Handler-->>Buyer: замовлення не видалено
    else результат спроби успішний
        Payment-->>Handler: успішно
    end
    deactivate Payment
    deactivate Handler
```
