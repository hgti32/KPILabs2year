```mermaid
flowchart TB
    visitor["Відвідувач"]
    buyer["Покупець"]
    buyer -.->|узагальнення| visitor

    catalog(["Переглянути каталог"])
    cart(["Зібрати кошик"])
    login(["Увійти"])
    place(["Оформити замовлення"])
    confirm(["Підтвердити позиції і суму"])
    pay(["Сплатити замовлення"])
    retry(["Повторити оплату"])
    status(["Переглянути статус замовлення"])

    visitor --- catalog
    visitor --- cart
    visitor --- login
    buyer --- place
    buyer --- pay
    buyer --- status

    place -.->|include| confirm
    retry -.->|extend після невдалої спроби| pay
```
