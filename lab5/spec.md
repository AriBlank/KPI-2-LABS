# намір
побудувати компоненти модель системи онлайн-магазину техніки, що інтегрує попередні моделі в узгоджену архітектуру з чіткою межею системи, provided/required-інтерфейсами та зовнішніми інтеграціями

# критерії прийняття
- кожен внутрішній компонент має хоча б 1 provided і 1 required інтерфейс. окрім OrderDB він лише приймає запити, дані, та UI оскільки він взаємодіє лише з користувачем, а не іншими модулями системи 
- кожен компонент та залежність узгоджені з ER, EARS,sequence, activity діаграмами
- наявність модулів UI, API, сервіси, Data Access, БД та зовнішніх інтеграцій Payment, OAuth
- PaymentGateway, OAuth поза межею системи
- PAYMENT не містить поля reason
- відповідь від сервера <= 3 секунд через полінг `getStatus` та запит `initiatePayment`
- усі запити між UI та бекендом відбуваються через https. UI посилає запит до API Gateway, а він передає його бекенду (NFR 4)
- PaymentPage повинен підтримувати англ та укр мови (NFR 5)
- рендеринг сум в гриванях з 2 знаками після коми (NFR 6)

# межі системи

**внутрішні елементи:**
- OrderService
- UI
- API Gateway
- OrderDB
- DataAccess

**зовнішні елементи:**
- PaymentGateway 
- OAuth

# компоненти

схема: 

*компонент: що робить*

1. UI: відображення елементів, підримка 2 мов, відображення статусу
2. API Gateway: маршрутизація
3. OrderService: бізнес-логіка, async-виклик
4. DataAccess: отримання, читання та оновлення статусу замовлень, запис платежу
5. OrderDB: збереження даних у таблиці, може обробляти до 1 міл замовлень
6. PaymentGateway: карткові транзакції, callback
7. OAuth: авторизація покупця

# інтерфейси

схема:

компонент: provided; required

1. UI: немає; IOrderAPI, IOAuthAPI
2. API Gateway: IOrderAPI; IOrderService
3. OrderService: IOrderService; IPaymentGateway, IOrderRepository
4. DataAccess: IOrderRepository; IDBConnection
5. OrderDB: IDBConnection; немає
6. OAuth: IOAuthAPI; немає(зовнішній компонент)
7. PaymentGateway: IPaymentGateway; немає(зовнішній компонент)

# залежності

схема:

хто залежить -> від кого залежить

1. UI -> API Gateway
2. UI -> OAuth
3. API Gateway -> OrderService
4. OrderService -> PaymentGateway
5. OrderService -> DataAccess
6. DataAccess -> OrderDB

# component diagram
```mermaid
flowchart LR
    subgraph SYS["межа системи: онлайн-магазин"]
        UI["UI"]
        API["API Gateway<br/> 5k користувачів"]
        OS["OrderService"]
        DAL["DataAccess шар<br/>(репозиторії)"]
        DB[("OrderDB<br/>PostgreSQL<br/>6 таблиць")]
    end
    PG["PaymentGateway<br/>(зовнішній)"]
    OAuth["OAuth<br/>(зовнішній)"]

    UI  -->|IOAuthAPI|    OAuth
    UI -->|"IOrderAPI · HTTPS"| API
    API -->|IOrderService|   OS

    OS -->|"IPaymentGateway (async)"| PG
    OS  -->|IOrderRepository| DAL
    DAL -->|IDBConnection|       DB
```