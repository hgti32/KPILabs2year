# Spec for data model: Clothing Store

Текст цієї специфікації написаний від руки.

## 1. Намір

Модель B2C-магазину одягу: варіанти (розмір, колір, залишок), кошик гостя або користувача, ціна в чеку, окремі оплата і доставка.

## 2. Сутності та атрибути

1. **User** — `name` (string), `email` (string, унікальний).
2. **Product** — `title` (string), `description` (string).
3. **ProductVariant** — `size` (string), `color` (string), `price` (decimal, актуальна ціна), `stock` (int).
4. **Cart** — `session_id` (string). Атрибута `user_id` немає: користувач задається зв'язком, і для гостя він порожній.
5. **CartItem** — асоціативна сутність `Cart` і `ProductVariant`. `quantity` (int).
6. **Order** — `status` (string: «створено», «оплачено», «відправлено»), `total_amount` (decimal, збережений агрегат позицій).
7. **OrderItem** — асоціативна сутність `Order` і `ProductVariant`. `quantity` (int), `unit_price` (decimal, ціна на момент оформлення).
8. **Payment** — `payment_method` (string), `payment_status` (string). Кілька спроб оплати. Без `id` (PK) і `order_id` (FK): замовлення задає зв'язок.
9. **Shipment** — `tracking_number` (string), `delivery_status` (string). Запис з'являється, коли замовлення відправляють, не в статусі «створено».

## 3. Зв'язки

- `User |o--o{ Cart`: у кошика нуль або один користувач, у користувача нуль або багато кошиків.
- `User ||--o{ Order`: один покупець оформлює багато замовлень.
- `Product ||--|{ ProductVariant`: один товар має один або багато варіантів.
- `Cart ||--o{ CartItem`, `ProductVariant ||--o{ CartItem`.
- `Order ||--|{ OrderItem`, `ProductVariant ||--o{ OrderItem`.
- `Order ||--o{ Payment`: одне замовлення має нуль або багато спроб оплати.
- `Order ||--o| Shipment`: одне замовлення має не більше одного відправлення, і не з моменту створення.

## 4. Критерії прийняття та нормалізація (3NF)

- **1NF:** атрибути атомарні, без масивів і складених полів.
- **2NF:** зв'язки багато-до-багатьох розбиті через `CartItem` і `OrderItem`, бо в них є власні атрибути.
- **3NF:** загальні дані товару в `Product`, розмір, колір, ціна і залишок — у `ProductVariant`.
- **Денормалізації:** (1) `OrderItem.unit_price` фіксує ціну чека і не змінюється разом із `ProductVariant.price`; (2) `Order.total_amount` зберігає суму позицій.
- **Прийнято**, якщо кардинальності розділу 3 збігаються з `diagram.md`, у `Cart` немає `user_id`, у `Payment` немає PK/FK.
