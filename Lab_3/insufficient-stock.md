# Не вистачає залишку

```mermaid
sequenceDiagram
    actor Buyer as Покупець
    participant Handler as Оформлення
    participant Cart as Кошик
    participant Variant as Варіант

    Buyer->>+Handler: 1. submitOrder()
    Handler->>Cart: 2. lines()
    activate Cart
    Cart-->>Handler: 3. 1 позиція, кількість 2
    deactivate Cart

    loop по позиціях кошика
        Handler->>+Variant: 4. stock()
        Variant-->>-Handler: 5. 1
    end

    Handler->>Handler: 6. stockEnough(2) не проходить
    Note over Cart: кошик без змін
    Handler-->>-Buyer: 7. замовлення не створено

```
