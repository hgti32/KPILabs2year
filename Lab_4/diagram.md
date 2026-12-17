# Оформити замовлення

Одна activity-діаграма на весь процес. Чотири шляхи Лаби 2 проходять по ній різними гілками.

Успіх Лаби 2 після `create()` оплати не має: покупцю йде «замовлення створено». `сплатити()` є лише на шляху спроби оплати. Після відповіді «успішно» дві смуги ділять дії: Замовлення ставить «оплачено» і покупцю йде підсумок. «Лишити статус створено» дією не є.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 56, "rankSpacing": 64, "padding": 20}}}%%
flowchart TD
    start([початок]) --> sendSubmit
    sendSubmit["Покупець: надсилає submitOrder"] -->|повідомлення| acceptSubmit
    acceptSubmit["Оформлення: приймає submitOrder"] --> sendLines
    sendLines["Оформлення: надсилає lines і чекає"] -->|повідомлення| cartReply
    cartReply["Кошик: відповідає списком позицій"] --> empty

    empty{"список порожній?"} -->|так| tellEmpty
    tellEmpty["Оформлення: надсилає замовлення не створено"] -->|без очікування| hearEmpty
    hearEmpty["Покупець: приймає не створено, і не відповідає"] --> stopEmpty
    stopEmpty([кінець])

    empty -->|ні| sendStock
    sendStock["Оформлення: надсилає stock і чекає"] -->|повідомлення| stockReply
    stockReply["Варіант: відповідає залишком"] --> lineOk

    lineOk{"stockEnough цієї позиції?"} -->|ні| tellStock
    tellStock["Оформлення: не створено, кошик без змін"] -->|без очікування| hearStock
    hearStock["Покупець: приймає не створено, і не відповідає"] --> stopStock
    stopStock([кінець])

    lineOk -->|так| price
    price["Оформлення: setUnitPrice 800"] --> more
    more{"є ще позиція?"} -->|так| sendStock
    more -->|ні| total
    total["Оформлення: сума 1600"] --> make
    make["Оформлення: create створено, 1600"] --> payChoice

    payChoice{"покупець надсилає сплатити?"} -->|ні| tellPlain
    tellPlain["Оформлення: замовлення створено, і не чекає"] -->|без очікування| hearPlain
    hearPlain["Покупець: приймає створено, і не відповідає"] --> stopPlain
    stopPlain([кінець])

    payChoice -->|так| sendPay
    sendPay["Покупець: надсилає сплатити"] -->|повідомлення| acceptPay
    acceptPay["Оформлення: приймає сплатити"] --> sendAttempt
    sendAttempt["Оформлення: надсилає recordAttempt і чекає"] -->|повідомлення| payReply
    payReply["Оплата: відповідає результатом спроби"] --> result

    result{"результат спроби?"} -->|неуспішно| tellKeep
    tellKeep["Оформлення: замовлення не видалено, і не чекає"] -->|без очікування| hearKeep
    hearKeep["Покупець: приймає не видалено, і не відповідає"] --> stopKeep
    stopKeep([кінець])

    result -->|успішно| barFork
    barFork["━━━━━━━━"] --> setPaid
    barFork --> tellPaid
    setPaid["Замовлення ставить статус оплачено"] --> barJoin
    tellPaid["Оформлення: надсилає підсумок, і не чекає"] -->|без очікування| hearPaid
    hearPaid["Покупець: приймає підсумок, і не відповідає"] --> barJoin
    barJoin["━━━━━━━━"] --> stopPaid
    stopPaid([кінець])

    style barFork fill:#111,stroke:#111,color:#111
    style barJoin fill:#111,stroke:#111,color:#111
```
