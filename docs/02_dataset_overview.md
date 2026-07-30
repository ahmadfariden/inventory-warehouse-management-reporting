# 02 — Dataset Overview

Semua data pada project ini adalah **data sintetis** yang dibuat lewat script Python (`generate_synthetic_data.py`), lalu diproses lebih lanjut di Excel. Seed random tetap (SEED=42) agar hasilnya reproducible.

## 03_Master_Product — 200 baris

| Kolom | Deskripsi |
|---|---|
| Product_ID | PRD001 – PRD200 |
| Product_Name | Product 001 – Product 200 |
| Category | 8 kategori: Beverage, Snack, Dairy, Personal Care, Household, Frozen Food, Baby Care, Health |
| Brand | 20 brand (Brand A – Brand T) |
| Unit_Cost | Random 5 – 500 |
| Reorder_Point | Random 20 – 100 |
| Safety_Stock | Random 10 – 50 |

## 04_Master_Warehouse — 10 baris

| Kolom | Deskripsi |
|---|---|
| Warehouse_ID | WH001 – WH010 |
| Warehouse_Name | [Kota] DC, misal "Jakarta DC" |
| Region | 5 region: West, Central, East, North, South |
| Province | Provinsi Indonesia sesuai region |
| Capacity | Random 20.000 – 80.000 unit |
| Manager | Manager 01 – Manager 10 |

## 05_Master_Supplier — 50 baris

| Kolom | Deskripsi |
|---|---|
| Supplier_ID | SUP001 – SUP050 |
| Supplier_Name | Supplier 001 – Supplier 050 |
| Region | 5 region (sama seperti warehouse) |
| Lead_Time_Days | Random 2 – 14 hari |
| Supplier_Status | Active 90% / Inactive 10% |

## 02_Raw_Stock_Snapshot — 2.000 baris

200 produk × 10 gudang, snapshot tanggal **2026-07-01**.

| Kolom | Deskripsi |
|---|---|
| Snapshot_Date | 2026-07-01 (fixed) |
| Warehouse_ID | FK ke Master_Warehouse |
| Product_ID | FK ke Master_Product |
| Stock_On_Hand | Distribusi: Low 10% (0–20), Medium 20% (20–100), High 70% (100–1000) |

## 01_Raw_Inventory_Transactions — 20.100 baris (sebelum cleaning)

Periode transaksi: **2026-07-01 s/d 2026-07-31**.

| Kolom | Deskripsi |
|---|---|
| Transaction_ID | TRX000001 – TRX020000 |
| Transaction_Date | Random dalam periode Juli 2026 |
| Warehouse_ID | FK ke Master_Warehouse |
| Product_ID | FK ke Master_Product |
| Supplier_ID | Wajib ada untuk Inbound, kosong untuk tipe lain |
| Transaction_Type | Inbound 25%, Outbound 55%, Transfer In 8%, Transfer Out 8%, Adjustment 4% |
| Quantity | Inbound 10–500, Outbound 1–200, Transfer In/Out 5–150, Adjustment -20 s/d 20 |
| Unit_Cost | Diambil dari Master_Product |
| Transaction_Value | Quantity × Unit_Cost |

### Data Quality Issues yang Sengaja Diinjeksikan (untuk latihan Validation)

| Issue | Jumlah |
|---|---|
| Duplicate Transaction (Transaction_ID sama) | 100 baris → jadi 200 baris fisik setelah duplikasi |
| Missing Product_ID | 50 baris |
| Missing Supplier_ID (khusus baris Inbound) | 50 baris |
| Invalid Quantity (≤0, di luar Adjustment) | 50 baris |
| Invalid Unit_Cost (=0) | 50 baris |

Total baris raw: **20.100** → setelah Remove Duplicates di tahap Cleaning menjadi **20.000** baris bersih.

## Output Files

- `synthetic_data.xlsx` — 1 workbook, 5 sheet
- Folder `csv/` — versi CSV per tabel (opsional untuk Power Query "From Folder")
