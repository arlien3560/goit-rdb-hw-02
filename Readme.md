# Звіт з виконання домашнього завдання: Нормалізація бази даних

## Етапи нормалізації

### 1. Перша нормальна форма (1NF)
- Дія: Забезпечення атомарності даних.
- Було розділено складні значення в колонках «Назва товару» та «Кількість».
- Кожна позиція товару в замовленні тепер займає окремий рядок.
- Результат: усунено групи повторень, але з'явилася надлишковість у даних замовлення (номер замовлення та дата дублюються).

### 2. Друга нормальна форма (2NF)
- Дія: Усунення часткових залежностей.
- Дані про товари винесено в окрему сутність.
- Створено таблицю `Order_Details` для зв'язку замовлень з товарами.
- Результат: назва товару більше не залежить безпосередньо від первинного ключа замовлення.

### 3. Третя нормальна форма (3NF)
- Дія: Усунення транзитивних залежностей.
- Дані про клієнта (прізвище, адреса) винесено в окрему таблицю `Clients`.
- В таблиці `Orders` залишено лише посилання на `client_id`.
- Результат: адреса клієнта залежить тільки від самого клієнта, а не від номера замовлення.

## ER-діаграма та структура бази даних

На основі проведеної нормалізації розроблено наступну структуру:
- `Clients`: `client_id`, `last_name`, `address`
- `Products`: `product_id`, `product_name`
- `Orders`: `order_id`, `client_id` (FK), `order_date`
- `Order_Details`: `detail_id`, `order_id` (FK), `product_id` (FK), `quantity`

## SQL-скрипт для створення таблиць

```sql
CREATE TABLE Clients (
    client_id INT PRIMARY KEY AUTO_INCREMENT,
    last_name VARCHAR(100) NOT NULL,
    address VARCHAR(255) NOT NULL
);

CREATE TABLE Products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    client_id INT,
    order_date DATE NOT NULL,
    FOREIGN KEY (client_id) REFERENCES Clients(client_id)
);

CREATE TABLE Order_Details (
    detail_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT,
    product_id INT,
    quantity INT NOT NULL,
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);
```
