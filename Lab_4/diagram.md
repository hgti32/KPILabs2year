# Оформити замовлення

Одна activity-діаграма на весь процес. Чотири шляхи Лаби 2 проходять по ній різними гілками.

Успіх Лаби 2 після `create()` оплати не має: покупцю йде «замовлення створено». `сплатити()` є лише на шляху спроби оплати.

```mermaid
flowchart TD
    start([початок]) --> sendSubmit

    subgraph buyer [Покупець]
        sendSubmit["надсилає submitOrder"]
        sendPay["надсилає сплатити"]
        hearEmpty["приймає: замовлення не створено, і не відповідає"]
        hearStock["приймає: замовлення не створено, і не відповідає"]
        hearOk["приймає: замовлення створено, і не відповідає"]
        hearPlain["приймає: замовлення створено, і не відповідає"]
        hearKeep["приймає: замовлення не видалено, і не відповідає"]
    end

    subgraph place [Оформлення]
        acceptSubmit["приймає submitOrder"]
        sendLines["надсилає lines і чекає"]
        empty{"список порожній?"}
        more{"є ще позиція?"}
        sendStock["надсилає stock і чекає"]
        lineOk{"stockEnough цієї позиції?"}
        price["setUnitPrice 800"]
        total["сума 1600"]
        make["create: створено, 1600"]
        payChoice{"покупець надсилає сплатити?"}
        tellPlain["надсилає: замовлення створено, і не чекає"]
        stopPlain([кінець])
        acceptPay["приймає сплатити"]
        sendAttempt["надсилає recordAttempt і чекає"]
        result{"результат спроби?"}
        tellEmpty["надсилає: замовлення не створено"]
        tellStock["надсилає: замовлення не створено, кошик без змін"]
        forkOk(("fork"))
        holdOk["лишає статус створено"]
        tellOk["надсилає: замовлення створено, і не чекає"]
        joinOk(("join"))
        forkKeep(("fork"))
        holdKeep["лишає статус створено"]
        tellKeep["надсилає: замовлення не видалено, і не чекає"]
        joinKeep(("join"))
        stopEmpty([кінець])
        stopStock([кінець])
        stopOk([кінець])
        stopKeep([кінець])
    end

    subgraph cart [Кошик]
        cartReply["відповідає списком позицій"]
    end

    subgraph variant [Варіант]
        stockReply["відповідає залишком"]
    end

    subgraph payment [Оплата]
        payReply["відповідає результатом спроби"]
    end

    sendSubmit -->|повідомлення| acceptSubmit
    acceptSubmit --> sendLines
    sendLines -->|повідомлення| cartReply
    cartReply --> empty
    empty -->|так| tellEmpty
    tellEmpty -->|без очікування| hearEmpty
    hearEmpty --> stopEmpty
    empty -->|ні| sendStock
    sendStock -->|повідомлення| stockReply
    stockReply --> lineOk
    lineOk -->|ні| tellStock
    tellStock -->|без очікування| hearStock
    hearStock --> stopStock
    lineOk -->|так| price
    price --> more
    more -->|так| sendStock
    more -->|ні| total
    total --> make
    make --> payChoice
    payChoice -->|ні| tellPlain
    tellPlain -->|без очікування| hearPlain
    hearPlain --> stopPlain
    payChoice -->|так| sendPay
    sendPay -->|повідомлення| acceptPay
    acceptPay --> sendAttempt
    sendAttempt -->|повідомлення| payReply
    payReply --> result
    result -->|успішно| forkOk
    forkOk --> holdOk
    forkOk --> tellOk
    holdOk --> joinOk
    tellOk -->|без очікування| hearOk
    hearOk --> joinOk
    joinOk --> stopOk
    result -->|неуспішно| forkKeep
    forkKeep --> holdKeep
    forkKeep --> tellKeep
    holdKeep --> joinKeep
    tellKeep -->|без очікування| hearKeep
    hearKeep --> joinKeep
    joinKeep --> stopKeep
```
