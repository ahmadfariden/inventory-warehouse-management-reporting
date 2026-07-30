# 07 — Dashboard Design
## (11_Dashboard)

## Judul

**INVENTORY & WAREHOUSE MANAGEMENT DASHBOARD — JULI 2026**

## KPI Cards (6 card)

| # | Card | Formula | Hasil Aktual |
|---|---|---|---|
| 1 | Total Inventory Value | `=SUM('09_KPI'!Q2:Q2001)` | Rp 252.026.208 |
| 2 | Inventory Turnover (Avg) | `=AVERAGEIFS('09_KPI'!R2:R2001;'09_KPI'!P2:P2001;">0")` | 1,57 |
| 3 | Days On Hand (Avg) | `=AVERAGE('09_KPI'!S2:S2001)` | 63,12 hari |
| 4 | Stockout Rate % | `=COUNTIF('09_KPI'!T2:T2001;"Stockout")/COUNTA('09_KPI'!T2:T2001)` | 23,05% |
| 5 | Dead Stock % | `=COUNTIF('09_KPI'!W2:W2001;"Dead Stock")/COUNTA('09_KPI'!W2:W2001)` | 0,40% |
| 6 | Warehouse Utilization (Avg) | `=AVERAGE('10a_Warehouse_Utilization'!D2:D11)` | 188,74% |

## Charts (8 chart)

| # | Judul Chart | Tipe | Sumber |
|---|---|---|---|
| 1 | Inventory Value Trend (Weekly) | Line Chart (1 series: Grand Total) | Pivot 8 |
| 2 | Inventory Value by Warehouse | Horizontal Bar | Pivot 1 |
| 3 | Inventory Value by Category | Pie/Donut | Pivot 2 |
| 4 | Top 10 Inventory Value Products | Horizontal Bar | Pivot 10 |
| 5 | Dead Stock Analysis | Horizontal Bar | Pivot 5 |
| 6 | Stockout Analysis by Warehouse | Stacked Horizontal Bar (OK vs Stockout) | Pivot 4 |
| 7 | Warehouse Utilization % | Horizontal Bar (axis format Percentage) | 10a_Warehouse_Utilization |
| 8 | Supplier Performance (Top 10 by Value) | Horizontal Bar | Pivot 7 |

## Slicers (3, terhubung ke banyak pivot via Report Connections)

| Slicer | Field | Terhubung ke |
|---|---|---|
| Warehouse_Name | Warehouse | Pivot 1, 4, 6 |
| Category | Category | Pivot 2, 5, 10 |
| Supplier_ID | Supplier | Pivot 7 |

## Layout

```
[JUDUL DASHBOARD]
[Card1] [Card2] [Card3] [Card4] [Card5] [Card6]

[Chart1: Trend Weekly - full width]     [Slicer Warehouse]
                                          [Slicer Supplier]
[Chart2: Value by Warehouse]  [Chart3: Value by Category]  [Chart4: Top 10 Products]  [Slicer Category]
[Chart5: Dead Stock]  [Chart6: Stockout Analysis]  [Chart7: Warehouse Utilization]  [Chart8: Supplier Performance]
```

## Isu yang Diperbaiki Selama Proses

1. **Chart 7 (Warehouse Utilization)** awalnya menampilkan 3 series (Closing_Stock, Capacity, Utilization %) yang membuat axis salah skala (0–200.000 alih-alih persentase) — diperbaiki dengan menyisakan 1 series (Utilization %) saja lewat **Select Data**.
2. **Chart 1 (Trend)** awalnya menampilkan 5 garis tanpa legend, membingungkan — disederhanakan jadi 1 garis (Grand Total).
3. **Card 2 (Turnover Avg)** awalnya negatif (-0,57) karena rata-rata ikut menghitung baris dengan Closing_Stock negatif — diperbaiki pakai `AVERAGEIFS` dengan kriteria Closing_Stock > 0.
