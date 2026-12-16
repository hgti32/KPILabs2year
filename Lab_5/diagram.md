# Компоненти магазину одягу

Вузол у дужках — інтерфейс. Стрілка «надає» йде від компонента, який його надає. Стрілка «потребує» йде від того, кому він потрібен.

Успіх Лаби 2 до оплати не доходить. Спроба оплати йде через `сплатити()` і `recordAttempt()`. Шлюз відповідає «успішно» або «неуспішно». Після «успішно» сервіс потребує від Замовлення `setStatus(оплачено)`. Порожній кошик і малий залишок до цих інтерфейсів не доходять.

```mermaid
flowchart LR
    buyer["Покупець"]
    gateway["Платіжний шлюз"]
    ifResult(["результат спроби"])

    subgraph shop ["Межа системи: магазин одягу"]
        ifScreen(["екран"])
        ui["UI"]
        ifSubmit(["submitOrder()"])
        ifPay["сплатити()"]
        api["API"]
        ifPlace(["placeOrder()"])
        ifPaySvc(["сплатити() сервісу"])
        ifUser(["поточний User"])
        place["Сервіс оформлення"]
        ifLines(["lines()"])
        ifStock(["stock()"])
        ifCreate(["create()"])
        ifStatus(["setStatus(оплачено)"])
        ifAttempt(["recordAttempt()"])
        cart["Кошик"]
        variant["Варіанти"]
        orders["Замовлення"]
        pay["Оплата"]
        ifCart(["Cart"])
        ifVariant(["ProductVariant"])
        ifOrder(["Order"])
        ifPayment(["Payment"])
        dao["Data Access"]
        ifStore(["сховище"])
        db[("БД")]
    end

    buyer -->|потребує| ifScreen
    ui -->|надає| ifScreen
    ui -->|потребує| ifSubmit
    api -->|надає| ifSubmit
    ui -->|потребує| ifPay
    api -->|надає| ifPay
    api -->|потребує| ifPlace
    place -->|надає| ifPlace
    api -->|потребує| ifPaySvc
    place -->|надає| ifPaySvc
    api -->|потребує| ifUser
    dao -->|надає| ifUser
    place -->|потребує| ifLines
    cart -->|надає| ifLines
    place -->|потребує| ifStock
    variant -->|надає| ifStock
    place -->|потребує| ifCreate
    orders -->|надає| ifCreate
    place -->|потребує| ifStatus
    orders -->|надає| ifStatus
    place -->|потребує| ifAttempt
    pay -->|надає| ifAttempt
    cart -->|потребує| ifCart
    dao -->|надає| ifCart
    variant -->|потребує| ifVariant
    dao -->|надає| ifVariant
    orders -->|потребує| ifOrder
    dao -->|надає| ifOrder
    pay -->|потребує| ifPayment
    dao -->|надає| ifPayment
    pay -->|потребує| ifResult
    gateway -->|надає| ifResult
    dao -->|потребує| ifStore
    db -->|надає| ifStore
```
