Полезные SQL-команды для курса
1. Основные команды для работы с таблицами

```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE,
    amount NUMERIC
);
```
