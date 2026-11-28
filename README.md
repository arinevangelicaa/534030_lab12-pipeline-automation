# Lab 12 — Data Pipeline Automation

- **Nama:** Arin Evangelica Patabang
- **NIM:** 24/534030/TK/59182
- **Mata Kuliah:** Rekayasa Data

## Deskripsi Singkat

Repository ini berisi implementasi pipeline data otomatis (*data pipeline automation*) untuk data penjualan ritel menggunakan **Python**, **DuckDB**, **dbt**, dan **Apache Airflow**. Pipeline ini mengubah proses ETL manual dari praktikum sebelumnya menjadi alur ELT yang terjadwal dan teruji secara otomatis:

```
data/raw/*.csv
     │  1. check_source_files  (Airflow task)
     │  2. extract_load        (Python -> DuckDB raw.*)
     ▼
warehouse/retail.duckdb
  raw.*  ──3. dbt run──►  staging.* (views)  ──►  dw.* (star schema & marts)
     │  4. dbt test            (validasi kualitas data)
     │  5. report              (ringkasan pendapatan bulanan di log)
     │  6. export_monthly_revenue (ekspor ke data/export/monthly_revenue.csv)
     ▼
Airflow UI (jadwal @daily, status, log, retry)
```

## Cara Menjalankan

Jalankan perintah berikut di terminal (Codespaces / Dev Container):

```bash
make el          # Extract + Load CSV ke raw.* di DuckDB
make transform   # Jalankan dbt run (raw -> staging -> dw)
make test        # Jalankan dbt test untuk validasi kualitas data
make pipeline    # Jalankan el + transform + test sekaligus
make airflow     # Jalankan Airflow UI pada port 8080
make run-dag     # Jalankan DAG retail_pipeline satu kali lewat terminal
```

## Implementasi Latihan (Part E)

Selain pipeline utama, beberapa komponen berikut telah ditambahkan:

1. **Model Mart Baru (`dbt/models/marts/`):**
   - `mart_sales_region_month.sql` — total pesanan, unit terjual, dan pendapatan per region per bulan.
   - `mart_top5_products_per_category.sql` — 5 produk terlaris di tiap kategori menggunakan `ROW_NUMBER()` dan `QUALIFY`.
   - `mart_revenue_growth.sql` — pertumbuhan pendapatan bulanan (*month-over-month*) menggunakan `LAG()`.
   - `mart_top_customers.sql` — daftar pelanggan dengan total belanja tertinggi.
2. **Pengujian Data (`dbt/models/marts/schema.yml`):**
   - Menambahkan test `not_null` dan `accepted_values` pada kolom `dim_product.category` (`Electronics`, `Furniture`, `Accessories`).
3. **Task Baru di Airflow (`dags/retail_pipeline.py`):**
   - Menambahkan task `export_monthly_revenue` setelah `report` untuk mengekspor tabel `dw.mart_monthly_revenue` ke `data/export/monthly_revenue.csv`.

## Struktur Folder

- `.devcontainer/` — konfigurasi environment container (Python, dbt, DuckDB, Airflow)
- `data/raw/` — file CSV sumber utama
- `data/incoming/` & `data/bad/` — data simulasi skenario data baru dan data bermasalah
- `scripts/` — `extract_load.py` (Extract + Load) dan `query.py` (cek isi DuckDB)
- `dbt/` — model `staging`, `marts`, dan pengujian kualitas data
- `dags/` — definisi DAG Airflow (`retail_pipeline.py`)
