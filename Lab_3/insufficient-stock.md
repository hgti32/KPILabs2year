# Не вистачає залишку

```mermaid
sequenceDiagram
    actor Buyer as Покупець
    participant Cart as Кошик
    participant Variant as Варіант
    participant Order as Замовлення

    Buyer->>Order: submitOrder()
    activate Order
    Order->>Cart: lines()
    Cart-->>Order: 1 позиція, кількість 2
    loop по позиціях кошика
        Order->>Variant: stock()
        Variant-->>Order: 1
    end
    alt stockEnough(2)
        Note over Order: не цей сценарій
    else залишку мало
        Order-->>Buyer: замовлення не створено
    end
    Note over Cart: кошик без змін
    deactivate Order
```
