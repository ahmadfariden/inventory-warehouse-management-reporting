# 06 — Pivot Analysis
## (10_Pivot_Analysis)

Best practice yang diterapkan: **7 dari 10 pivot dibangun dari `09_KPI`** (bukan raw data), sisanya dari `08_Validation` untuk field yang tidak tersedia di level KPI (Supplier, dimensi waktu harian).

| # | Nama Pivot | Sumber | Rows | Columns | Values | Filter |
|---|---|---|---|---|---|---|
| 1 | Inventory Value by Warehouse | 09_KPI | Warehouse_Name | — | Sum of Inventory_Value | — |
| 2 | Inventory Value by Category | 09_KPI | Category | — | Sum of Inventory_Value | — |
| 3 | Inventory Turnover by Product | 09_KPI | Product_Name | — | **Average** of Inventory_Turnover | — |
| 4 | Stockout Analysis | 09_KPI | Warehouse_Name | Stockout_Flag | Count of Product_ID | — |
| 5 | Dead Stock Analysis | 09_KPI | Category → Product_Name | — | Count of Dead_Stock_Flag, Sum of Inventory_Value | Dead_Stock_Flag = "Dead Stock" |
| 6 | Warehouse Utilization | 09_KPI + lookup manual ke 04_Master_Warehouse | Warehouse_Name | — | Sum of Closing_Stock (+ Capacity & Utilization % dihitung di sheet terpisah) | — |
| 7 | Supplier Performance | 08_Validation | Supplier_ID | — | Sum of Transaction_Value, Sum of Quantity, **Average** of Lead_Time_Days | Transaction_Type="Inbound", Validation_Status="Valid" |
| 8 | Weekly Inventory Trend | 08_Validation | Transaction_Date (grouped by 7 hari) | Transaction_Type | Sum of Transaction_Value | Validation_Status="Valid" |
| 9 | Inventory Value by Region | 09_KPI | Region | — | Sum of Inventory_Value | — |
| 10 | Top Inventory Value Products | 09_KPI | Product_Name | — | Sum of Inventory_Value (Top 10 / sort descending) | — |

## Sheet Tambahan: `10a_Warehouse_Utilization`

Dibuat terpisah dari pivot (bukan ditaruh di sebelah pivot) untuk menghindari overwrite ketika pivot resize otomatis:

| Kolom | Formula |
|---|---|
| Warehouse_Name | manual (10 nama gudang) |
| Closing_Stock | `=SUMIF('09_KPI'!$C:$C;A2;'09_KPI'!$P:$P)` |
| Capacity | `=INDEX('04_Master_Warehouse'!$E:$E;MATCH(A2;'04_Master_Warehouse'!$B:$B;0))` |
| Utilization % | `=B2/C2` (format Percentage) |

## Temuan dari Pivot

- **Pivot 5 (Dead Stock):** 8 produk dead stock, total nilai Rp 2.241.976,98. Nilai tertinggi: Product 053 (Dairy) Rp 582.955,67.
- **Pivot 6 (Utilization):** Seluruh 10 gudang over-capacity, rentang 113% (Makassar) – 394% (Jakarta).
- **Pivot 7 (Supplier):** SUP044 kontribusi Transaction_Value inbound tertinggi.
- **Pivot 8 (Weekly Trend):** Minggu terakhir (29 Jul–1 Agu) nilainya jauh lebih rendah — wajar, karena hanya mencakup 3 hari dari periode pelaporan, bukan indikasi penurunan performa.

## Isu yang Diperbaiki Selama Proses

- Pivot 8 sempat ter-sort sebagai teks (alfabetis), bukan kronologis — diperbaiki lewat **Sort → Sort Oldest to Newest** pada field tanggal.
- Formula Utilization % sempat error `#NAME?` (placeholder belum diganti alamat cell asli) dan `#DIV/0!` (ditaruh nempel di sebelah pivot, ketimpa saat pivot resize) — solusi akhir: pindah ke sheet terpisah `10a_Warehouse_Utilization`.
