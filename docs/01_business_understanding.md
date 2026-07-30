# 01 — Business Understanding
## Inventory & Warehouse Management Reporting

### Project Overview

Project ini adalah simulasi end-to-end reporting workflow untuk domain **Inventory & Warehouse Management**, dibangun sepenuhnya di Excel (Power Query, formula, Pivot Table, Dashboard) tanpa database eksternal. Tujuannya mereplikasi proses kerja nyata seorang data/reporting analyst: mulai dari raw data sampai executive report siap presentasi.

### Simulated Roles

- Inventory Analyst
- Inventory Control Staff
- Warehouse Admin
- Warehouse Reporting Analyst
- Supply Chain Analyst

### Business Objectives

- Monitoring ketersediaan inventory (inventory availability)
- Monitoring pergerakan inventory (inventory movement)
- Monitoring akurasi stok (stock accuracy)
- Monitoring performa gudang (warehouse performance)
- Monitoring performa supplier (supplier performance)
- Mengurangi kejadian stockout
- Mengurangi dead stock
- Mendukung keputusan replenishment (pengisian ulang stok)

### Reporting Period

**1 bulan** — Juli 2026 (2026-07-01 s/d 2026-07-31)

### Dataset Scale

| Entitas | Jumlah |
|---|---|
| Warehouse | 10 |
| Product | 200 |
| Supplier | 50 |
| Inventory Transactions | 20.000 (setelah cleaning; 20.100 sebelum dedup) |
| Stock Snapshot | 2.000 (200 produk × 10 gudang) |

### End-to-End Workflow

```
01_Raw_Inventory_Transactions
02_Raw_Stock_Snapshot
03_Master_Product
04_Master_Warehouse
05_Master_Supplier
        ↓
06_Data_Profiling
        ↓
07_Cleaning (Power Query: merge, dedup, fix data type, standardize text)
        ↓
08_Validation (tagging status per baris)
        ↓
09_KPI (25 kolom metrik per Warehouse x Product)
        ↓
10_Pivot_Analysis (10 pivot table)
        ↓
11_Dashboard (6 KPI card, 8 chart, 3 slicer)
        ↓
12_Executive_Report
```

### Skills Demonstrated

Power Query, Data Cleaning, Data Validation, XLOOKUP/INDEX-MATCH, SUMIFS, COUNTIFS, SUMPRODUCT, Pivot Tables, KPI Development, Dashboard Design, Business Analysis, Executive Reporting, Data Quality Management, Supply Chain Reporting, Decision Support Reporting.
