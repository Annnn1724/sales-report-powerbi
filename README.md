# 🛒 Sales Report – Power BI

An interactive Power BI report that monitors revenue, gross profit, customers and sales staff performance. It covers a retail chain in the USA, Mexico and Canada **(2018)** and a separate sales team dataset across three regions of Vietnam **(2018 – 2019)**.

## 🎯 Business problem
Management needs one place to answer:
- How much revenue and gross profit does the chain generate, and is it on track against its KPI?
- Which countries, brands and months contribute the most?
- Which managers, employees and regions drive sales, and who needs support?

## 🗂️ Dataset & data model
<!-- TODO: - **Source:** điền nguồn dữ liệu -->
- **Fact table:** `Sale 2018`
- **Dimension tables:** `Calendar`, `Data Khách hàng` (customers), `Data Sản phẩm` (products), `Stores`, `Regions`
- **Standalone table:** `BCDoanhSo` – sales team data, used only on page 3

<img width="957" height="425" alt="image" src="https://github.com/user-attachments/assets/b23702f5-2b63-4f60-ab65-0ecf0cf65b36" />

## 📊 Dashboard

### Page 1 – Overview

<img width="845" height="475" alt="image" src="https://github.com/user-attachments/assets/9a75f5ed-f0ce-47a3-97e3-f63d315b6bb7" />

- KPI cards: total revenue, units sold, customers, gross profit, number of products sold
- Revenue by country and by brand
- Top customers table
- Revenue and gross profit by day of the month
- Filters: date range, product name, month

### Page 2 – Chain Revenue

<img width="845" height="477" alt="image" src="https://github.com/user-attachments/assets/702a909f-ea79-44c2-a3b2-f8bc2acf2d59" />

- KPI cards: revenue, gross profit, products sold, units sold, % of KPI achieved, customers, average revenue per customer
- Monthly revenue and gross profit
- Scatter chart of product groups
- Gross profit share by country, and gross margin
- Filters: country, quarter

### Page 3 – Staff & Branch Performance

<img width="844" height="476" alt="image" src="https://github.com/user-attachments/assets/2da560b5-cb67-40ac-9ce1-9f502cde0fe8" />

- KPI cards: revenue, number of contracts
- Manager ranking by revenue
- Scatter chart of revenue vs. number of contracts per employee
- Revenue share by region, and a daily trend
- Filters: employee, manager, branch

## 🧮 Key measures (DAX)
<!-- TODO: đối chiếu từng công thức với file .pbix, rồi xóa dòng này -->

### 1. Tổng Doanh thu – Revenue
Row-by-row quantity × retail price, summed with `SUMX`.
```DAX
Tổng Doanh thu =
SUMX(
    'Sale 2018',
    'Sale 2018'[quantity] * RELATED('Data Sản phẩm'[product_retail_price])
)
```

### 2. Lợi nhuận Gộp – Gross profit
Revenue minus product cost.
```DAX
Lợi nhuận Gộp =
[Tổng Doanh thu]
    - SUMX(
        'Sale 2018',
        'Sale 2018'[quantity] * RELATED('Data Sản phẩm'[product_cost])
    )
```

### 3. Biên lợi nhuận gộp – Gross margin
```DAX
Biên lợi nhuận gộp = DIVIDE([Lợi nhuận Gộp], [Tổng Doanh thu], 0)
```

### 4. Tổng đơn hàng – Units sold
```DAX
Tổng đơn hàng = SUM('Sale 2018'[quantity])
```

### 5. Số khách hàng – Number of customers
Customers with at least one purchase in the selected period.
```DAX
Số khách hàng = DISTINCTCOUNT('Sale 2018'[customer_id])
```

### 6. Số SP đã bán – Number of products sold
```DAX
Số SP đã bán = DISTINCTCOUNT('Sale 2018'[product_id])
```

### 7. Doanh thu TB 1 KH – Average revenue per customer
```DAX
Doanh thu TB 1 KH = DIVIDE([Tổng Doanh thu], [Số khách hàng], 0)
```

## 💡 Key insights

**Retail chain, full year 2018 (page 2)**
- **Revenue is 1,199,308 with 715,693 gross profit**, a gross margin of **59.68%**. The chain reached **96.8% of its KPI**, just short of target.
- **Two markets carry the business:** the USA (51.1%) and Mexico (39.9%) generate about 91% of gross profit; Canada contributes 9.0%.
- **Sales peak at year end:** November (114K) and December (120K) bring in about 19.5% of annual revenue, while January to October stays between 92K and 101K → **plan stock and staffing ahead of Q4**.
 
**Brands, 1 January – 11 December 2018 (page 1)**
- **Revenue is spread across many brands:** the #1 brand, Hermanos (35,276), holds only 3.1% of revenue and the top 5 hold 14.4% → low dependence on any single brand.
 
**Sales team, 2018 – 2019 (page 3)**
- **Revenue is 2,062,160,000 from 1,951 contracts**, or about 1.06M per contract.
- **QL04 (349M) and QL07 (335M)** lead the seven managers and together bring in about 33% of revenue.
- **Miền Nam (South) is the largest region (39.16%)**, yet the five lowest-revenue employees are also there → **review workload and coaching in this region**.
 
## ⚠️ Limitations
- **Top customers are grouped by first name**, so different customers who share a name are combined. Grouping by `customer_id` would give the true ranking.
- **`BCDoanhSo` is not related to the other tables**, so page 3 cannot be compared directly with pages 1 and 2.

## 🛠️ Tools
Power BI Desktop · Power Query · DAX · Data modeling

## 📁 Files
- `sales-report.pbix` – open with Power BI Desktop
