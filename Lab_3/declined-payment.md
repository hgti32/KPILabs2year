# Оплата відхилена

```sequenceDiagram
    actor Buyer as Покупець
    participant Handler as Оформлення
    participant Cart as Кошик
    participant Variant as Варіант
    participant Order as Замовлення
    participant Payment as Оплата

    Buyer->>+Handler: 1. submitOrder()
    Handler->>Cart: 2. lines()
    activate Cart
    Cart-->>Handler: 3. 1 позиція, 2 шт
    deactivate Cart
    Handler->>+Variant: 4. stock()
    Variant-->>-Handler: 5. 5
    Handler->>Handler: 6. stockEnough(2)
    Handler->>+Order: 7. create(створено, 1600)
    Note over Order: unit_price 800, відправлення не створюється
    Order-->>-Handler: 8. замовлення створено
    Handler-->>-Buyer: 9. замовлення створено

    Buyer->>+Handler: 10. сплатити()
    Handler->>+Payment: 11. recordAttempt()

    alt результат спроби відхилений
        Payment-->>Handler: 12. неуспішно
        Note over Order: статус лишається створено
        Handler-->>Buyer: 13. замовлення не видалено
    else результат спроби успішний
        Payment-->>Handler: 14. успішно
        Handler-->>Buyer: 15. оплату підтверджено
    end

    deactivate Payment
    deactivate Handler

```
