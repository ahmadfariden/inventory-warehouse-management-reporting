# 05 — KPI Framework
## (09_KPI)

## Struktur

2.000 baris (200 produk × 10 gudang), base dari `02_Raw_Stock_Snapshot`. 25 kolom, lookup dari 3 master + agregasi dari `08_Validation` (hanya baris `Valid`).

## Kolom & Formula (INDEX/MATCH version, Excel 2019 compatible)

| Col | Header | Sumber | Formula |
|---|---|---|---|
| A | Warehouse_ID | 02_Raw_Stock_Snapshot | `='02_Raw_Stock_Snapshot'!B2` |
| B | Product_ID | 02_Raw_Stock_Snapshot | `='02_Raw_Stock_Snapshot'!C2` |
| C | Warehouse_Name | 04_Master_Warehouse | `=INDEX('04_Master_Warehouse'!$B:$B;MATCH($A2;'04_Master_Warehouse'!$A:$A;0))` |
| D | Region | 04_Master_Warehouse | INDEX/MATCH pola sama, kolom C |
| E | Product_Name | 03_Master_Product | INDEX/MATCH pola sama, kolom B |
| F | Category | 03_Master_Product | INDEX/MATCH pola sama, kolom C |
| G | Unit_Cost | 03_Master_Product | INDEX/MATCH pola sama, kolom E |
| H | Reorder_Point | 03_Master_Product | INDEX/MATCH pola sama, kolom F |
| I | Safety_Stock | 03_Master_Product | INDEX/MATCH pola sama, kolom G |
| J | Opening_Stock | 02_Raw_Stock_Snapshot | `='02_Raw_Stock_Snapshot'!D2` |
| K | Inbound_Qty | 08_Validation (Valid only) | `SUMIFS(...;Transaction_Type="Inbound";Validation_Status="Valid")` |
| L | Outbound_Qty | 08_Validation (Valid only) | sama pola, "Outbound" |
| M | Transfer_In_Qty | 08_Validation (Valid only) | sama pola, "Transfer In" |
| N | Transfer_Out_Qty | 08_Validation (Valid only) | sama pola, "Transfer Out" |
| O | Adjustment_Qty | 08_Validation (Valid only) | sama pola, "Adjustment" |
| P | Closing_Stock | hitung sendiri | `=J2+K2+M2-L2-N2+O2` |
| Q | Inventory_Value | hitung sendiri | `=P2*G2` |
| R | Inventory_Turnover | hitung sendiri | `=IFERROR(L2/AVERAGE(J2;P2);0)` |
| S | Days_On_Hand | hitung sendiri | `=IFERROR(P2/(L2/31);0)` |
| T | Stockout_Flag | hitung sendiri | `=IF(P2<=0;"Stockout";"OK")` |
| U | Reorder_Flag | hitung sendiri | `=IF(P2<H2;"Reorder";"OK")` |
| V | Safety_Stock_Flag | hitung sendiri | `=IF(P2<I2;"Below Safety Stock";"OK")` |
| W | Dead_Stock_Flag | hitung sendiri | `=IF(L2=0;"Dead Stock";"Active")` |
| X | Warehouse_Total_Value *(helper, di-hide)* | hitung sendiri | `=SUMIF($A$2:$A$2001;A2;$Q$2:$Q$2001)` |
| Y | Warehouse_Rank | hitung sendiri | `=SUMPRODUCT((X$2:X$2001>X2)/COUNTIF(X$2:X$2001;X$2:X$2001))+1` |

## Assumption / Catatan Penting

1. Kolom K–O **hanya menghitung baris dengan `Validation_Status = "Valid"`** — baris bermasalah (Missing Product, Cost Error, dll) dikecualikan dari perhitungan stok.
2. Angka `31` di formula Days_On_Hand adalah **hardcode jumlah hari Juli 2026** — perlu disesuaikan manual jika periode berubah.
3. Div/0 pada Turnover & DOH di-fallback ke 0, interpretasi sebenarnya harus dicek lewat `Dead_Stock_Flag`.
4. `Closing_Stock` bisa bernilai **negatif** — konsekuensi wajar dari data sintetis (Opening Stock dan Transaction di-generate independen, tanpa constraint saling menyesuaikan).
5. Formula Warehouse_Rank versi awal (`RANK` biasa) sempat salah karena me-rank 2.000 baris individual, bukan 10 nilai unik per gudang — diperbaiki pakai `SUMPRODUCT` untuk ranking per grup.
