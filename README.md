# Data Visualization: Power BI, Tableau, and Looker Studio

**[Bahasa Indonesia](#bahasa-indonesia) | [English](#english)**

---

## Bahasa Indonesia

Proyek dari **Bootcamp Data Visualization** Karirnex (29-31 Oktober 2026; 8 jam pembelajaran dan 4 jam mini project). Tujuannya adalah mengubah data mentah menjadi dashboard interaktif yang mudah dipahami oleh pemangku kepentingan bisnis.

### Dataset

Data fiktif (dummy) penjualan **KarirNex Mart 2025** dari bootcamp. Dataset mentah tidak disertakan dalam repositori ini. Dashboard Power BI dan Tableau menggunakan dataset yang sama (hanya order sukses), sedangkan dashboard Looker Studio menggunakan dataset terpisah berisi 20.000 order.

### 1. Power BI: Sales KPI Dashboard 2025

Fokus: Power Query, pemodelan data, DAX dan KPI, serta dashboard interaktif dengan filter channel, bulan, dan kategori.

- Berkas: [`power-bi/dashboard-power-bi.pdf`](power-bi/dashboard-power-bi.pdf)

**Temuan dari dashboard**

- Revenue sebesar **Rp773,03 juta**, mencapai **99,9%** dari target. *Success rate* 85,5% dan rating rata-rata 4,03.
- Pada grafik revenue terhadap target bulanan, revenue tertinggi terjadi pada **Maret** dan **Desember**.
- Produk dengan revenue terbesar: Pembersih Wajah 100g (Rp124 juta), Minyak Goreng 1L (Rp120 juta), dan Kopi Bubuk 200g (Rp109 juta). Revenue terendah: Sabun Mandi 85g (Rp28 juta).
- *Success rate* per channel: **Offline 97,2%**, Toko Oren 78,6%, dan Toko Hijau 76,3%.

### 2. Tableau: Dashboard dan Story

Fokus: *calculated field*, dashboard, dan *story* dengan alur Konteks, Konflik, dan Resolusi.

- Berkas: [`tableau/dashboard-story-tableau.twb`](tableau/dashboard-story-tableau.twb) · [`tableau/dashboard-story-tableau.pdf`](tableau/dashboard-story-tableau.pdf)

**Temuan dari dashboard dan story**

- Revenue **Rp773,03 juta**, profit **Rp237,95 juta** (*profit ratio* 30,8%), dan *success rate* 85,5%.
- **Jakarta** menjadi kota dengan revenue terbesar (Rp124,86 juta), disusul Surabaya (Rp86,46 juta).
- Channel **Offline** mendominasi revenue bulanan, dengan lonjakan pada periode Ramadan.
- Konflik: Pembersih Wajah 100g memiliki revenue terbesar (Rp124,26 juta), tetapi juga rating terendah (3,46) dan tingkat retur tertinggi (8,1%). Margin Minyak Goreng 1L hanya 17,1%.
- Resolusi: melakukan audit mutu dan memperbaiki deskripsi produk Pembersih Wajah, serta mengevaluasi strategi harga Minyak Goreng.

### 3. Looker Studio: Dashboard Penjualan FMCG 2025

Fokus: dashboard dua halaman dengan filter tanggal, channel, kategori, produk, kota, dan status.

- Dashboard: [Buka dashboard](https://datastudio.google.com/reporting/917e1b8b-b1f8-4d25-92bc-40af6ff5363c)
- Berkas: [`looker-studio/dashboard-looker-studio.pdf`](looker-studio/dashboard-looker-studio.pdf)

**Temuan dari dashboard** (20.000 order, 1 Januari - 31 Desember 2025)

- Total penjualan **Rp875,6 juta**, dengan penjualan sukses Rp222,0 juta. Rata-rata nilai order Rp43,8 ribu dan 39,9 ribu unit terjual.
- Kontribusi tiga channel hampir setara: Offline Rp293,8 juta, Toko Hijau Rp291,4 juta, dan Toko Oren Rp290,4 juta. Tidak ada channel yang secara konsisten memimpin setiap bulan.
- Komposisi kategori: Makanan 38,2%, Perawatan 32,8%, dan Pembersih 29%.
- Produk dengan penjualan terbesar adalah Kopi (Rp134,08 juta), sedangkan produk dengan jumlah order terbanyak adalah Sabun Mandi (2.076 order).
- Kategori dengan unit terjual terbanyak: Pembersih (15.904 unit).
- Status order tersebar relatif merata: Failed 25,4%, Success 25,2%, Returned 25%, dan Pending 24,3%. Rating pelanggan juga tersebar merata pada bintang 1 hingga 5.

### Keahlian yang Dipraktikkan

Power BI Fundamentals · Power Query · Data Modeling · DAX dan KPI · Interactive Dashboard · Data Storytelling · Tableau Fundamentals · Calculated Fields · Looker Studio · Marketing Performance Analysis

### Struktur Repositori

```
data-visualization-portfolio/
├── power-bi/
│   └── dashboard-power-bi.pdf
├── tableau/
│   ├── dashboard-story-tableau.twb
│   └── dashboard-story-tableau.pdf
└── looker-studio/
    └── dashboard-looker-studio.pdf
```

---

## English

A project from the Karirnex **Data Visualization Bootcamp** (October 29-31, 2026; 8 hours of instruction and a 4-hour mini project). The goal was to turn raw data into interactive dashboards that business stakeholders can easily understand.

### Dataset

Fictional (dummy) **KarirNex Mart 2025** sales data from the bootcamp. The raw dataset is not included in this repository. The Power BI and Tableau dashboards use the same dataset (successful orders only), while the Looker Studio dashboard uses a separate dataset of 20,000 orders.

### 1. Power BI: Sales KPI Dashboard 2025

Focus: Power Query, data modeling, DAX and KPIs, and an interactive dashboard with channel, month, and category filters.

- File: [`power-bi/dashboard-power-bi.pdf`](power-bi/dashboard-power-bi.pdf)

**Findings from the dashboard**

- Revenue of **IDR 773.03 million**, reaching **99.9%** of target. Success rate of 85.5% and an average rating of 4.03.
- In the monthly revenue-versus-target chart, revenue peaks in **March** and **December**.
- Top products by revenue: Face Cleanser 100g (IDR 124 million), Cooking Oil 1L (IDR 120 million), and Ground Coffee 200g (IDR 109 million). Lowest: Bath Soap 85g (IDR 28 million).
- Success rate by channel: **Offline 97.2%**, Toko Oren 78.6%, and Toko Hijau 76.3%.

### 2. Tableau: Dashboard and Story

Focus: calculated fields, a dashboard, and a story following a Context, Conflict, Resolution structure.

- Files: [`tableau/dashboard-story-tableau.twb`](tableau/dashboard-story-tableau.twb) · [`tableau/dashboard-story-tableau.pdf`](tableau/dashboard-story-tableau.pdf)

**Findings from the dashboard and story**

- Revenue of **IDR 773.03 million**, profit of **IDR 237.95 million** (profit ratio 30.8%), and a success rate of 85.5%.
- **Jakarta** has the highest revenue by city (IDR 124.86 million), followed by Surabaya (IDR 86.46 million).
- The **Offline** channel dominates monthly revenue, with a spike around the Ramadan period.
- Conflict: Face Cleanser 100g has the highest revenue (IDR 124.26 million) but also the lowest rating (3.46) and the highest return rate (8.1%). Cooking Oil 1L has a margin of only 17.1%.
- Resolution: conduct a quality audit and improve the product description for Face Cleanser, and re-evaluate the pricing strategy for Cooking Oil.

### 3. Looker Studio: FMCG Sales Dashboard 2025

Focus: a two-page dashboard with filters for date, channel, category, product, city, and status.

- Dashboard: [Open dashboard](https://datastudio.google.com/reporting/917e1b8b-b1f8-4d25-92bc-40af6ff5363c)
- File: [`looker-studio/dashboard-looker-studio.pdf`](looker-studio/dashboard-looker-studio.pdf)

**Findings from the dashboard** (20,000 orders, January 1 - December 31, 2025)

- Total sales of **IDR 875.6 million**, of which successful sales are IDR 222.0 million. Average order value is IDR 43.8 thousand, with 39.9 thousand units sold.
- The three channels contribute almost equally: Offline IDR 293.8 million, Toko Hijau IDR 291.4 million, and Toko Oren IDR 290.4 million. No channel consistently leads every month.
- Category composition: Food 38.2%, Personal Care 32.8%, and Cleaning 29%.
- The product with the highest sales is Coffee (IDR 134.08 million), while the product with the most orders is Bath Soap (2,076 orders).
- The category with the most units sold is Cleaning (15,904 units).
- Order statuses are spread fairly evenly: Failed 25.4%, Success 25.2%, Returned 25%, and Pending 24.3%. Customer ratings are also evenly distributed across 1 to 5 stars.

### Skills Practiced

Power BI Fundamentals · Power Query · Data Modeling · DAX and KPIs · Interactive Dashboards · Data Storytelling · Tableau Fundamentals · Calculated Fields · Looker Studio · Marketing Performance Analysis

### Repository Structure

```
data-visualization-portfolio/
├── power-bi/
│   └── dashboard-power-bi.pdf
├── tableau/
│   ├── dashboard-story-tableau.twb
│   └── dashboard-story-tableau.pdf
└── looker-studio/
    └── dashboard-looker-studio.pdf
```
