# 📦 Inventory & Warehouse Management Reporting

**End-to-end Excel reporting project** — dari 20.000+ baris raw transaction data mentah sampai executive dashboard siap presentasi, dibangun 100% pakai Excel (Power Query, formula, PivotTable, Dashboard) tanpa database atau tools eksternal.

![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-F2C811?style=for-the-badge&logo=powerquery&logoColor=black)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

---

## 📖 Daftar Isi

- [Tentang Project](#-tentang-project)
- [Struktur Repo](#-struktur-repo)
- [Alur Kerja (Workflow)](#-alur-kerja-workflow)
- [Dataset](#-dataset)
- [Preview Dashboard](#-preview-dashboard)
- [Ringkasan Tiap Tahap](#-ringkasan-tiap-tahap)
- [Key Findings](#-key-findings)
- [Tech & Skills](#-tech--skills)
- [Dokumentasi Lengkap](#-dokumentasi-lengkap)
- [Cara Menggunakan](#-cara-menggunakan)

---

## 🎯 Tentang Project

Project ini adalah **simulasi penuh peran reporting/data analyst** di industri retail/supply chain — mulai dari generate data mentah, profiling, cleaning, validasi, membangun KPI, analisis pivot, dashboard interaktif, sampai executive report siap dibawa ke meeting manajemen.

Semua data yang dipakai adalah **data sintetis** (bukan data perusahaan nyata), di-generate lewat script Python agar realistis — lengkap dengan "kotoran data" yang sengaja disisipkan (missing value, duplikat, invalid cost/quantity) supaya proses cleaning & validasi benar-benar teruji, bukan cuma demo di atas data yang sudah bersih.

> 💡 **Kenapa project ini dibuat?** Untuk mendemonstrasikan kemampuan end-to-end reporting analyst: dari data mentah yang "kotor" sampai insight bisnis yang bisa langsung dieksekusi manajemen — semuanya di dalam satu file Excel.

---

## 🗂 Struktur Repo

```
📁 03_Inventory & Warehouse Management Reporting/
├── 📄 README.md
├── 📁 workbook/
│   └── inventory_and_warehouse_management_reporting.xlsx   ← file kerja utama (12 sheet)
├── 📁 docs/
│   ├── 01_business_understanding.md
│   ├── 02_dataset_overview.md
│   ├── 03_data_cleaning.md
│   ├── 04_data_validation.md
│   ├── 05_kpi_framework.md
│   ├── 06_pivot_analysis.md
│   ├── 07_dashboard_design.md
│   ├── 08_executive_reporting.md
│   ├── 09_business_insights.md
│   └── 10_recommendations.md
└── 📁 screenshots/
    ├── 01_dashboard.png
    ├── 02_kpi_sheet1.png
    ├── 03_kpi_sheet2.png
    └── 04_data_profiling.png
```

---

## 🔄 Alur Kerja (Workflow)

Workbook `inventory_and_warehouse_management_reporting.xlsx` berisi **12 sheet berurutan**, masing-masing merepresentasikan satu tahap dalam pipeline reporting:

```mermaid
flowchart TD
    A[01 Raw Inventory Transactions] --> F[06 Data Profiling]
    B[02 Raw Stock Snapshot] --> F
    C[03 Master Product] --> F
    D[04 Master Warehouse] --> F
    E[05 Master Supplier] --> F
    F --> G[07 Cleaning<br/>Power Query]
    G --> H[08 Validation]
    H --> I[09 KPI]
    I --> J[10 Pivot Analysis]
    J --> K[11 Dashboard]
    K --> L[12 Executive Report]
```

| # | Sheet | Fungsi |
|---|---|---|
| 01 | Raw_Inventory_Transactions | 20.100 baris transaksi mentah (Inbound/Outbound/Transfer/Adjustment) |
| 02 | Raw_Stock_Snapshot | 2.000 baris snapshot stok awal (200 produk × 10 gudang) |
| 03 | Master_Product | 200 produk, 8 kategori, 20 brand |
| 04 | Master_Warehouse | 10 gudang, 5 region |
| 05 | Master_Supplier | 50 supplier, lead time & status |
| 06 | Data_Profiling | Audit kualitas data sebelum dibersihkan |
| 07 | Cleaning | Merge & standardisasi via Power Query |
| 08 | Validation | Tagging status tiap baris (Valid/Error) |
| 09 | KPI | 25 metrik per Warehouse × Product |
| 10 | Pivot_Analysis | 10 pivot table analisis bisnis |
| 11 | Dashboard | 6 KPI card + 8 chart + 3 slicer interaktif |
| 12 | Executive_Report | Ringkasan siap presentasi ke manajemen |

---

## 📊 Dataset

| Entitas | Jumlah | Keterangan |
|---|---:|---|
| Warehouse | 10 | 5 region di Indonesia |
| Product | 200 | 8 kategori, 20 brand |
| Supplier | 50 | 90% Active, 10% Inactive |
| Inventory Transactions | 20.000 *(bersih)* | dari 20.100 baris mentah, periode Juli 2026 |
| Stock Snapshot | 2.000 | 200 produk × 10 gudang |

**Data quality issues yang sengaja disisipkan** (untuk menguji proses cleaning & validation):

| Issue | Jumlah |
|---|---:|
| Duplicate Transaction | 100 → 200 baris fisik |
| Missing Product_ID | 50 |
| Missing Supplier_ID (Inbound) | 50 |
| Invalid Quantity (≤0) | 50 |
| Invalid Unit_Cost (=0) | 50 |

---

## 🖥 Preview Dashboard

### Executive Dashboard
![Dashboard](screenshots/01_dashboard.png)

### Data Profiling
![Data Profiling](screenshots/04_data_profiling.png)

### KPI Sheet
![KPI Sheet 1](screenshots/02_kpi_sheet1.png)
![KPI Sheet 2](screenshots/03_kpi_sheet2.png)

---

## 📌 Ringkasan Tiap Tahap

### 1. Business Understanding
Simulasi 5 peran (Inventory Analyst, Warehouse Admin, Supply Chain Analyst, dll) dengan 8 objective bisnis utama: monitoring ketersediaan stok, akurasi stok, performa gudang & supplier, hingga mengurangi stockout dan dead stock.
📄 [Baca detail →](docs/01_business_understanding.md)

### 2. Dataset Generation
Seluruh data digenerate lewat script Python (`generate_synthetic_data.py`, seed tetap = reproducible), lengkap dengan distribusi realistis (misal stok Low/Medium/High 10/20/70%, tipe transaksi Inbound 25% - Outbound 55% - dst).
📄 [Baca detail →](docs/02_dataset_overview.md)

### 3. Data Profiling & Cleaning
Audit kualitas data (duplikat, missing value, tipe data salah) di sheet **06_Data_Profiling**, dilanjutkan proses cleaning via **Power Query** — merge 3 master table, standardisasi teks, fix data type, remove duplicates.
📄 [Baca detail →](docs/03_data_cleaning.md)

### 4. Data Validation
Setiap baris ditandai (bukan dihapus) dengan status: Valid, Missing Product, Missing Supplier, Quantity Error, Cost Error, dll — menjaga audit trail dan transparansi keputusan data.
📄 [Baca detail →](docs/04_data_validation.md)

### 5. KPI Framework
25 metrik dihitung per kombinasi Warehouse × Product: Closing Stock, Inventory Value, Turnover, Days on Hand, Stockout Flag, Reorder Flag, Dead Stock Flag, dan Warehouse Ranking.
📄 [Baca detail →](docs/05_kpi_framework.md)

### 6. Pivot Analysis
10 PivotTable dibangun (mayoritas dari sheet KPI, sebagian dari Validation untuk data supplier & tren mingguan) mencakup analisis Value by Warehouse/Category/Region, Stockout, Dead Stock, Supplier Performance, dan Weekly Trend.
📄 [Baca detail →](docs/06_pivot_analysis.md)

### 7. Dashboard Design
6 KPI card, 8 chart interaktif, dan 3 slicer (Warehouse, Category, Supplier) yang saling terhubung — dirancang agar manajemen bisa eksplorasi data tanpa perlu buka sheet mentah.
📄 [Baca detail →](docs/07_dashboard_design.md)

### 8. Executive Reporting
Ringkasan siap presentasi: Executive Summary, Key Findings, Root Cause Analysis, Business Impact, dan Recommended Actions.
📄 [Baca detail →](docs/08_executive_reporting.md)

### 9. Business Insights
Insight lintas-tahap yang baru terlihat setelah menggabungkan temuan dari profiling, KPI, dan pivot — bukan sekadar angka permukaan.
📄 [Baca detail →](docs/09_business_insights.md)

### 10. Recommendations
Rekomendasi terstruktur dalam 3 horizon: Immediate, Short-Term, dan Structural/Process Improvement.
📄 [Baca detail →](docs/10_recommendations.md)

---

## 🔑 Key Findings

| Metrik | Nilai |
|---|---:|
| Total Inventory Value | Rp 252.026.208 |
| Inventory Turnover (Avg) | 1,57x |
| Days On Hand (Avg) | 63 hari |
| Stockout Rate | 23,05% |
| Dead Stock | 0,40% (8 produk, Rp 2.241.976,98) |
| Warehouse Utilization (Avg) | 188,74% *(seluruh gudang over-capacity)* |
| Gudang Paling Kritis | Jakarta DC — 394% utilisasi |
| Supplier Kontribusi Tertinggi | SUP044 |

> ⚠️ **Temuan utama:** Seluruh 10 gudang berada dalam kondisi over-capacity (113%–394%) — ini masalah sistemik, bukan kasus satu gudang. Kombinasi dengan tingkat stockout 23% menunjukkan **distribusi stok yang timpang**: menumpuk di sebagian gudang/produk, kosong di sisi lain.

---

## 🛠 Tech & Skills

`Power Query` · `XLOOKUP / INDEX-MATCH` · `SUMIFS` · `COUNTIFS` · `SUMPRODUCT` · `PivotTable` · `Slicer` · `Data Validation` · `KPI Development` · `Dashboard Design` · `Executive Reporting` · `Python (data generation)`

---

## 📚 Dokumentasi Lengkap

Seluruh proses, formula, temuan, dan keputusan desain didokumentasikan detail di folder [`docs/`](docs/) — termasuk isu nyata yang muncul dan cara memperbaikinya selama proses (tipe data tanggal, locale formula Excel Indonesia, sorting pivot, referensi sheet), bukan hanya hasil akhir yang sudah mulus.

---

## 🚀 Cara Menggunakan

1. Download `workbook/inventory_and_warehouse_management_reporting.xlsx`
2. Buka di Excel 2019 ke atas (formula menggunakan INDEX/MATCH, bukan XLOOKUP, agar kompatibel)
3. Klik **Data → Refresh All** untuk memastikan semua Power Query & Pivot ter-update
4. Mulai eksplorasi dari sheet `11_Dashboard` untuk overview, atau telusuri sheet 01–12 secara berurutan untuk melihat keseluruhan proses

---

<p align="center">
Dibuat sebagai portfolio project reporting & data analysis — Juli 2026
</p>
