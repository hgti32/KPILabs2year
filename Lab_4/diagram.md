# Оформити замовлення

Одна activity-діаграма на весь процес. Чотири шляхи Лаби 2 проходять по ній різними гілками.

```mermaid
flowchart TD
    start([початок]) --> sendSubmit

    subgraph buyer [Покупець]
        sendSubmit["надсилає submitOrder"]
        hearEmpty["приймає: замовлення не створено, і не відповідає"]
        hearStock["приймає: замовлення не створено, і не відповідає"]
        hearOk["приймає: замовлення створено, і не відповідає"]
        hearKeep["приймає: замовлення не видалено, і не відповідає"]
    end

    subgraph ord [Замовлення]
        acceptSubmit["приймає submitOrder"]
        sendLines["надсилає lines і чекає"]
        empty{"список порожній?"}
        more{"є ще позиція?"}
        sendStock["надсилає stock і чекає"]
        lineOk{"stockEnough цієї позиції?"}
        price["setUnitPrice 800"]
        total["сума 1600"]
        make["create: створено, 1600"]
        declined{"відхилена спроба в цьому оформленні?"}
        sendPay["надсилає recordAttempt неуспішно і чекає"]
        keep["статус лишається створено"]
        noPay["оплати в цьому проході немає"]
        tellEmpty["надсилає: замовлення не створено"]
        tellStock["надсилає: замовлення не створено, кошик без змін"]
        forkOk(("fork"))
        noShipOk["відправлення не створюється"]
        tellOk["надсилає: замовлення створено, і не чекає"]
        joinOk(("join"))
        forkKeep(("fork"))
        noShipKeep["відправлення не створюється"]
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
        payReply["відповідає: спроба збережена"]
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
    make --> declined
    declined -->|так| sendPay
    sendPay -->|повідомлення| payReply
    payReply --> keep
    keep --> forkKeep
    forkKeep --> noShipKeep
    forkKeep --> tellKeep
    noShipKeep --> joinKeep
    tellKeep -->|без очікування| hearKeep
    hearKeep --> joinKeep
    joinKeep --> stopKeep
    declined -->|ні| noPay
    noPay --> forkOk
    forkOk --> noShipOk
    forkOk --> tellOk
    noShipOk --> joinOk
    tellOk -->|без очікування| hearOk
    hearOk --> joinOk
    joinOk --> stopOk
```
