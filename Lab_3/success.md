# Успішне оформлення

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
    loop по позиціях кошика
        Handler->>Variant: stock()
        Variant-->>Handler: 5
        Handler->>Handler: stockEnough(2)
    end
    create participant Order as Замовлення
    Handler->>Order: create(створено, 1600)
    Note over Order: unit_price 800, відправлення не створюється
    Order-->>Handler: замовлення створено
    Handler-->>Buyer: замовлення створено
    deactivate Handler
```
