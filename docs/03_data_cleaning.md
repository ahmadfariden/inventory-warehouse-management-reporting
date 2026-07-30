# 03 — Data Cleaning
## (Mencakup 06_Data_Profiling dan 07_Cleaning)

## 06_Data_Profiling — Temuan Utama

Sebelum cleaning, seluruh 20.100 baris `01_Raw_Inventory_Transactions` diperiksa lewat formula (SUMPRODUCT, COUNTIF, COUNTIFS, MIN/MAX/AVERAGE) untuk memetakan kualitas data:

| Check | Hasil |
|---|---|
| Total Rows | 20.100 |
| Total Columns | 9 |
| Earliest / Latest Date | 01/07/2026 – 31/07/2026 |
| Duplicate Transaction_ID | 200 baris |
| Duplicate Full Rows | 196 baris |
| Duplicate Product Transactions (Warehouse+Product+Date sama) | 5.675 baris — wajar karena kombinasi ini bukan primary key |
| Missing Product_ID | 50 |
| Missing Supplier_ID (Inbound) | 50 |
| Missing Transaction_Value / Quantity / Warehouse_ID | 0 |
| Quantity = 0 | 45 |
| Unit_Cost = 0 | 50 |
| Unique Warehouse_ID / Product_ID / Supplier_ID (Active) | 10 / 200 / 41 — cocok dengan Master |
| Future Dates | 0 |
| Invalid Dates | 0 |
| Extreme Quantity (>500) | 0 |
| Extreme Transaction_Value (>200.000) | 101 |

**Catatan penting yang ditemukan selama profiling:** kolom `Transaction_Date` awalnya tersimpan sebagai **teks**, bukan Date asli (ditandai rata-kiri di Excel). Ini menyebabkan formula `DATEVALUE`/`MIN`/`MAX` sempat error `#VALUE!` sebelum dikonversi lewat **Text to Columns (Delimited → Date: YMD)**.

## 07_Cleaning — Proses di Power Query

Query utama: **`01_Raw_Inventory_Transactions`**

### Applied Steps
1. **Changed Type** — pastikan semua kolom bertipe benar:
   - Transaction_Date → Date
   - Quantity → Whole Number
   - Unit_Cost, Transaction_Value → Decimal Number
   - ID fields & Transaction_Type → Text
2. **Trimmed Text** — hapus spasi berlebih
3. **Cleaned Text** — hapus karakter tersembunyi
4. **Removed Duplicates** — berdasarkan Transaction_ID → menghapus 100 baris duplikat (200 baris fisik)
5. **Merge Queries** (Left Outer Join, "all from first, matching from second" agar baris dengan Product_ID/Supplier_ID kosong tetap ada):
   - Merge dengan `03_Master_Product` by `Product_ID` → expand Product_Name, Category, Brand, Reorder_Point, Safety_Stock
   - Merge dengan `04_Master_Warehouse` by `Warehouse_ID` → expand Warehouse_Name, Region, Province
   - Merge dengan `05_Master_Supplier` by `Supplier_ID` → expand Supplier_Status, Lead_Time_Days
6. Kolom di-reorder: ID → Waktu/Tipe → Lokasi (Warehouse) → Produk → Supplier → Angka

### Prinsip Penting
- **Null pada Supplier_ID untuk transaksi non-Inbound itu normal**, bukan data quality issue — dibiarkan apa adanya.
- **Null pada Product_ID (50 baris) sengaja TIDAK dihapus/diperbaiki di tahap ini** — keputusan exclude/flag baru diambil di tahap Validation, bukan Cleaning. Cleaning hanya membereskan struktur & tipe data, bukan memutuskan nasib baris data.

### Hasil Akhir
- **20.000 baris bersih**, 19 kolom (gabungan raw + hasil merge 3 master)
- Disimpan di sheet `07_Cleaning`, menjadi sumber untuk tahap `08_Validation`
