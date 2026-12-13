# Не вистачає залишку

```mermaid
sequenceDiagram
    actor Buyer as Покупець
    participant Handler as Оформлення
    participant Cart as Кошик
    participant Variant as Варіант

    Buyer->>Handler: submitOrder()
    activate Handler
    Handler->>Cart: lines()
    Cart-->>Handler: 1 позиція, кількість 2
    loop по позиціях кошика
        Handler->>Variant: stock()
        Variant-->>Handler: 1
    end
    Handler->>Handler: stockEnough(2) не проходить
    Note over Cart: кошик без змін
    Handler-->>Buyer: замовлення не створено
    deactivate Handler
```
