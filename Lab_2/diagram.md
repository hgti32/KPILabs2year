# Діаграма прецедентів

Узагальнення покупця від відвідувача — суцільна лінія з порожнім трикутником. `include` і `extend` лишаються пунктирними.

```mermaid
classDiagram
    direction TB
    class visitor["Відвідувач"]
    class buyer["Покупець"]
    buyer --|> visitor

    class catalog["Переглянути каталог"]
    class cartuc["Зібрати кошик"]
    class login["Увійти"]
    class place["Оформити замовлення"]
    class confirm["Підтвердити позиції і суму"]
    class pay["Сплатити замовлення"]
    class retry["Повторити оплату"]
    class status["Переглянути статус замовлення"]

    visitor --> catalog
    visitor --> cartuc
    visitor --> login
    buyer --> place
    buyer --> status

    place ..> confirm : include
    pay ..> place : extend коли замовлення створене
    retry ..> pay : extend після невдалої спроби
```
