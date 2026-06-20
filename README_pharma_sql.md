# Pharma SQL Business Case — часть 2

## Данные

Используются две таблицы:

1. `pharma_orders` — заказы аптек:
   - pharmacy_name
   - order_id
   - drug
   - price
   - count
   - city
   - report_date
   - customer_id

2. `customers` — клиенты:
   - customer_id
   - date_of_birth
   - first_name
   - last_name
   - second_name
   - gender

Расчет оборота / суммы продаж:
`sales_amount = price * count`.

---

## SQL_1. Топ-3 аптеки по объему продаж

Используемые функции и конструкции: `GROUP BY`, `SUM`, `ORDER BY`, `LIMIT`.

```sql
SELECT
  pharmacy_name,
  SUM(price * count) AS total_sales
FROM public.pharma_orders
GROUP BY pharmacy_name
ORDER BY total_sales DESC
LIMIT 3;
```

Бизнесовый ответ: максимальный оборот показали аптеки `Cтоличная`, `Доктор Айболит`, `Здравсити`.

---

## SQL_2. Топ-3 лекарства по объему продаж

Используемые функции и конструкции: `GROUP BY`, `SUM`, `ORDER BY`, `LIMIT`.

```sql
SELECT
  drug,
  SUM(price * count) AS total_sales
FROM public.pharma_orders
GROUP BY drug
ORDER BY total_sales DESC
LIMIT 3;
```

Бизнесовый ответ: наибольший оборот дали лекарства `Ибупрофен`, `Цитрамон`, `Аквафорте`.

---

## SQL_3. Аптеки с оборотом более 1.8 млн

Используемые функции и конструкции: `GROUP BY`, `SUM`, `HAVING`, `ORDER BY`.

```sql
SELECT
  pharmacy_name,
  SUM(price * count) AS total_sales
FROM public.pharma_orders
GROUP BY pharmacy_name
HAVING SUM(price * count) > 1800000
ORDER BY total_sales DESC;
```

Бизнесовый ответ: оборот более 1.8 млн имеют `Cтоличная`, `Доктор Айболит`, `Здравсити`.

---

## SQL_4. Накопленная сумма продаж по каждой аптеке

Используемые функции и конструкции: оконная функция `SUM(...) OVER`, `PARTITION BY`, `ORDER BY`.

```sql
SELECT
  pharmacy_name,
  report_date,
  order_id,
  price * count AS sales_amount,
  SUM(price * count) OVER (
    PARTITION BY pharmacy_name
    ORDER BY report_date, order_id
  ) AS running_sales_by_pharmacy
FROM public.pharma_orders
ORDER BY pharmacy_name, report_date, order_id;
```

Бизнесовый ответ: запрос показывает динамику накопления продаж по каждой аптеке от заказа к заказу.

---

## SQL_5. Количество уникальных клиентов в аптеках

Используемые функции и конструкции: `JOIN`, `COUNT(DISTINCT ...)`, `GROUP BY`, `ORDER BY`.

```sql
SELECT
  o.pharmacy_name,
  COUNT(DISTINCT c.customer_id) AS unique_customers_count
FROM public.pharma_orders AS o
JOIN public.customers AS c
  ON o.customer_id = c.customer_id
GROUP BY o.pharmacy_name
ORDER BY unique_customers_count DESC;
```

Бизнесовый ответ: наибольшее количество уникальных клиентов у аптеки `Cтоличная`.

---

## SQL_6. Лучшие клиенты

Используемые функции и конструкции: `JOIN`, `SUM`, `GROUP BY`, `ROW_NUMBER() OVER`, `ORDER BY`.

```sql
SELECT
  customer_rank,
  customer_id,
  full_name,
  total_orders_amount
FROM (
  SELECT
    c.customer_id,
    CONCAT(c.last_name, ' ', c.first_name, ' ', c.second_name) AS full_name,
    SUM(o.price * o.count) AS total_orders_amount,
    ROW_NUMBER() OVER (
      ORDER BY SUM(o.price * o.count) DESC
    ) AS customer_rank
  FROM public.pharma_orders AS o
  JOIN public.customers AS c
    ON o.customer_id = c.customer_id
  GROUP BY
    c.customer_id,
    c.last_name,
    c.first_name,
    c.second_name
) AS ranked_customers
WHERE customer_rank <= 10
ORDER BY customer_rank;
```

Бизнесовый ответ: топ-клиент по сумме заказов — Буров Бажен Германович.

---

## SQL_7. Накопленная сумма по клиентам

Используемые функции и конструкции: `JOIN`, `CONCAT`, оконная функция `SUM(...) OVER`, `PARTITION BY`, `ORDER BY`.

```sql
SELECT
  c.customer_id,
  CONCAT(c.last_name, ' ', c.first_name, ' ', c.second_name) AS full_name,
  o.report_date,
  o.order_id,
  o.price * o.count AS sales_amount,
  SUM(o.price * o.count) OVER (
    PARTITION BY c.customer_id
    ORDER BY o.report_date, o.order_id
  ) AS running_sales_by_customer
FROM public.pharma_orders AS o
JOIN public.customers AS c
  ON o.customer_id = c.customer_id
ORDER BY c.customer_id, o.report_date, o.order_id;
```

Бизнесовый ответ: запрос показывает, как накапливалась сумма покупок по каждому клиенту.

---

## SQL_8. Самые частые клиенты аптек Горздрав и Здравсити

Используемые функции и конструкции: `WITH`, `JOIN`, `COUNT`, `ROW_NUMBER() OVER`, `UNION ALL`.

```sql
WITH gorzdrav_clients AS (
  SELECT
    'Горздрав' AS pharmacy_name,
    c.customer_id,
    CONCAT(c.last_name, ' ', c.first_name, ' ', c.second_name) AS full_name,
    COUNT(o.order_id) AS orders_count,
    ROW_NUMBER() OVER (
      ORDER BY COUNT(o.order_id) DESC
    ) AS rn
  FROM public.pharma_orders AS o
  JOIN public.customers AS c
    ON o.customer_id = c.customer_id
  WHERE o.pharmacy_name = 'Горздрав'
  GROUP BY
    c.customer_id,
    c.last_name,
    c.first_name,
    c.second_name
),
zdravcity_clients AS (
  SELECT
    'Здравсити' AS pharmacy_name,
    c.customer_id,
    CONCAT(c.last_name, ' ', c.first_name, ' ', c.second_name) AS full_name,
    COUNT(o.order_id) AS orders_count,
    ROW_NUMBER() OVER (
      ORDER BY COUNT(o.order_id) DESC
    ) AS rn
  FROM public.pharma_orders AS o
  JOIN public.customers AS c
    ON o.customer_id = c.customer_id
  WHERE o.pharmacy_name = 'Здравсити'
  GROUP BY
    c.customer_id,
    c.last_name,
    c.first_name,
    c.second_name
)
SELECT
  pharmacy_name,
  customer_id,
  full_name,
  orders_count
FROM gorzdrav_clients
WHERE rn <= 10

UNION ALL

SELECT
  pharmacy_name,
  customer_id,
  full_name,
  orders_count
FROM zdravcity_clients
WHERE rn <= 10

ORDER BY pharmacy_name, orders_count DESC, full_name;
```

Бизнесовый ответ: запрос выводит топ-10 самых частых клиентов отдельно для Горздрава и Здравсити.
