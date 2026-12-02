# намір
деталізувати бізнес-процес оплати карткою у вигляді Activity-діаграми. показати ролі, розгалуження (успіх/відмова/таймаут), паралельні гілки (очікування колбеку та опитування статусу) та надсилання повідомлень

# критерії прийняття
- діаграма містить щонайменше 4 ролі (покупець, UI, OrderService, PaymentGateway)
- є 1 >= розгалуження для перевірки результату транзакції (approved / declined / timeout)
- є 1 >= паралельна гілка, де UI починає опитування статусу, а бекенд очікує відповідь
- наявні явні повідомлення між учасниками із зазначенням напрямку
- процес має чітко визначений початок та кінець
- узгодженість Activity-діаграми з UC/Sequence

# ролі
1. Покупець: ініціює процес, отримує фінальний результат
2. PaymentPage: відображає стан, робить запити статусу
3. OrderService:  керує логікою, чекає на колбек, передає дані до бази даних
4. OrderDB: зберігає записи про платежі та статуси замовлень
5. PaymentGateway: обробляє транзакцію

# повідомлення
схема повідомлень:
x надсилає запит/сигнал -> y отримує запит/сигнал: подія при отриманні

- PaymentPage -> OrderService: запит на ініціацію оплати `initiatePayment`
- OrderService -> PaymentGateway: запит на списання коштів `paymentRequest`
- PaymentGateway -> OrderService: асинхронна відповідь `callback`
    - approved якщо платіж успішний
    - declined якщо платіж відхилений через недостатність коштів
- у випадку коли **PaymentGateway не відповідає 30 секунд**: OrderService нічого не отримує та переходить до виконання гілки TIMEOUT - зберігає платіж зі статусом FAILED, замовлення залишається WAITING
- PaymentPage -> OrderService: періодичний запит статусу `getStatus`
- OrderService -> PaymentPage: повернення поточного статусу (PROCESSING, PAID, FAILED)

# кроки процесу

1. покупець натискає "Оплата"
2. PaymentPage надсилає запит OrderService
3. OrderService надсилає запит PaymentGateway
4. OrderService відразу повертає PaymentPage статус "У обробці"
5. **Паралельне виконання (Fork):**
   - гілка PaymentPage: PaymentPage починає цикл опитування статусу `getStatus`
   - гілка OrderService: сервіс чекає на відповідь від шлюзу 30 секунд
6. шлюз відповідає (callback: approved / declined) АБО не відповідає 30 секунд
7. OrderService обробляє результат та зберігає його в OrderDB `savePayment`
8. OrderService при успішній оплаті оновлює статус `updateOrderStatus` на PAID. При відмові чи таймауті статус залишається WAITING
9. PaymentPage в циклі отримує фінальний статус та, у разі успішної оплати, квитанцію. Після зупиняє цикл і показує результат покупцю
10. Join: обидві паралельні гілки завершені

# поза обсягом
у процесі оплати замовлення карткою є причини помилки такі як  `INSUFFICIENT_FUNDS` та `TIMEOUT`. вони не є атрибутами сутності PAYMENT. причини не зберігаються у базі даних. в OrderDB фіксується лише статус платежу (SUCCESS або FAILED) та статус замовлення (PAID або WAITING)

# Activity-діаграма
```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
  'lineColor': '#37a785',
  'actorBkg': '#b37aaa',
  'actorBorder': '#37a785',
  'actorTextColor': '#6b367d',
  'signalTextColor': '#37a785'
}}}%%

flowchart TD
    classDef actor fill:#b37aaa,stroke:#37a785,stroke-width:2px,color:#6b367d;
    classDef system fill:#d27ac3,stroke:#37a785,stroke-width:2px,color:#0b000f;
    classDef db fill:#f9f,stroke:#333,stroke-width:2px,color:#0b000f;
    classDef external fill:#e0e0e0,stroke:#333,stroke-width:2px,color:#0b000f;
    classDef sync fill:#37a785,stroke:#0b000f,stroke-width:2px,color:#ffffff;

    subgraph Customer [покупець]
        Start((початок)):::actor
        ClickPay[натискає 'Оплата']:::actor
        SeeResult[бачить результат: Оплачено / Недостатність коштів / Шлюз не відповідає]:::actor
        End((кінець)):::actor
    end

    subgraph UI [PaymentPage]
        InitPayment[надіслати initiatePayment]:::system
        ShowProcessing[показати статус 'У обробці']:::system
        PollLoop[надіслати запит getStatus]:::system
        IsFinal{статус фінальний?}:::system
    end

    subgraph OS [OrderService]
        SendReq[надіслати paymentRequest]:::system
        ForkNode[[Fork: паралельні гілки]]:::sync
        WaitTimer[очікувати відповідь шлюзу до 30 с]:::system
        CheckResult{результат транзакції?}:::system
        SaveSuccess[зберегти PAYMENT: SUCCESS та оновити ORDER: PAID]:::system
        SaveFail[зберегти PAYMENT: FAILED, залишити ORDER: WAITING]:::system
        ReturnStatus[повернути поточний статус: PROCESSING / PAID / FAILED]:::system
        JoinNode[[Join: завершення гілок]]:::sync
    end

    subgraph DB [OrderDB]
        WritePaid[(PAYMENT: SUCCESS, ORDER: PAID)]:::db
        WriteWaiting[(PAYMENT: FAILED, ORDER: WAITING)]:::db
    end

    subgraph Gateway [PaymentGateway]
        ReceiveReq[отримати та обробити запит]:::external
        SendCallback[надіслати callback: approved / declined]:::external
    end

    Start --> ClickPay
    ClickPay -->|дія покупця| InitPayment
    InitPayment -->|повідомлення: initiatePayment| SendReq
    SendReq -->|повідомлення: paymentRequest| ReceiveReq

    SendReq --> ShowProcessing
    ShowProcessing --> ForkNode
    ForkNode --> PollLoop
    ForkNode --> WaitTimer

    ReceiveReq --> SendCallback
    SendCallback -->|повідомлення: callback| CheckResult
    WaitTimer -->|немає відповіді 30 с: TIMEOUT| CheckResult

    CheckResult -->|approved| SaveSuccess
    CheckResult -->|declined / timeout| SaveFail

    SaveSuccess --> WritePaid
    SaveFail --> WriteWaiting

    PollLoop -->|повідомлення: getStatus| ReturnStatus
    ReturnStatus -->|поточний статус: PROCESSING / PAID / FAILED| IsFinal

    IsFinal -->|Ні: PROCESSING| PollLoop
    IsFinal -->|Так: PAID / FAILED| JoinNode

    WritePaid --> JoinNode
    WriteWaiting --> JoinNode

    JoinNode --> SeeResult
    SeeResult --> End

    linkStyle default stroke:#37a785,stroke-width:2px;
```

