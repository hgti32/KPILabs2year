# Компоненти магазину одягу

Стрілка «потребує X»: джерело має required-інтерфейс X, ціль його надає.

```mermaid
flowchart LR
    buyer["Покупець"]
    gateway["Платіжний шлюз"]

    subgraph shop ["Межа системи: магазин одягу"]
        ui["UI"]
        api["API"]
        place["Сервіс оформлення"]
        cart["Кошик"]
        variant["Варіанти"]
        orders["Замовлення"]
        pay["Оплата"]
        dao["Data Access"]
        db[("БД")]
    end

    buyer -->|потребує екран| ui
    ui -->|потребує submitOrder| api
    api -->|потребує placeOrder| place
    api -->|потребує поточного User| dao
    place -->|потребує lines| cart
    place -->|потребує stock| variant
    place -->|потребує create| orders
    place -->|потребує recordAttempt| pay
    cart -->|потребує Cart| dao
    variant -->|потребує ProductVariant| dao
    orders -->|потребує Order| dao
    pay -->|потребує Payment| dao
    pay -->|потребує результат спроби| gateway
    dao -->|потребує сховище| db
```
