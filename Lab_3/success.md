# Успішне оформлення

```mermaid
sequenceDiagram
    actor Buyer as Покупець
    participant Cart as Кошик
    participant Variant as Варіант
    participant Order as Замовлення

    Buyer->>Order: submitOrder()
    activate Order
    Order->>Cart: lines()
    Cart-->>Order: 1 позиція, 2 шт
    loop по позиціях кошика
        Order->>Variant: stock()
        Variant-->>Order: 5
        Order->>Order: stockEnough(2)
        Order->>Order: setUnitPrice(800)
    end
    Order->>Order: create(створено, 1600)
    Note over Order: відправлення не створюється
    Order-->>Buyer: замовлення створено
    deactivate Order
```
