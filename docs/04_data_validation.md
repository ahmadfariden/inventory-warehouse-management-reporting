# 04 — Data Validation
## (08_Validation)

## Tujuan

Menandai (tag) status setiap baris hasil cleaning — bukan menghapus data — agar keputusan exclude/include di tahap KPI bisa diambil berbasis status yang jelas dan terlacak.

## Struktur

Sheet `08_Validation` = copy penuh dari `07_Cleaning` (20.000 baris) + 1 kolom tambahan **`Validation_Status`**.

## Formula Validation_Status (Excel Indonesia, pemisah `;`)

```
=IF(TRIM(H2)="";"Missing Product";
  IF(TRIM(D2)="";"Missing Warehouse";
  IF(AND(C2="Inbound";TRIM(N2)="");"Missing Supplier";
  IF(AND(Q2<=0;C2<>"Adjustment");"Quantity Error";
  IF(R2<=0;"Cost Error";
  IF(B2>DATE(2026;7;31);"Future Date";
  "Valid"))))))
```

*(Kolom disesuaikan dengan urutan aktual di sheet: B=Transaction_Date, C=Transaction_Type, D=Warehouse_ID, H=Product_ID, N=Supplier_ID, Q=Quantity, R=Unit_Cost)*

Kondisi dicek **berurutan** (if-else chain) — jika satu baris memenuhi lebih dari satu kondisi error, hanya status pertama yang match yang ditampilkan.

## Validation Summary (Hasil Aktual)

| Validation Rule | Count |
|---|---:|
| Valid | 19.803 |
| Missing Product | 50 |
| Missing Warehouse | 0 |
| Missing Supplier | 48 |
| Quantity Error | 50 |
| Cost Error | 49 |
| Future Date | 0 |
| **Total** | **20.000** |

*(Missing Supplier & Cost Error sedikit di bawah 50 karena beberapa baris overlap dengan kondisi error lain yang dicek lebih dulu di formula berurutan — bukan bug.)*

## Catatan Debugging Penting

Sempat terjadi anomali **Future Date = 19.803** (hampir semua baris ter-tag salah). Root cause: kolom `Transaction_Date` di `07_Cleaning` masih bertipe **Text**, sehingga perbandingan `B2 > DATE(...)` selalu bernilai TRUE (Excel selalu menganggap teks "lebih besar" dari angka). Setelah kolom dikonversi ke Date asli lewat Power Query (`Change Type → Date`), hasil Future Date langsung normal menjadi 0.

## Prinsip

- Baris yang di-tag bukan "Valid" **tidak dihapus** — tetap ada di sheet, hanya diberi label.
- Keputusan apakah baris tersebut ikut dihitung di KPI (09_KPI) ditentukan lewat kriteria `Validation_Status = "Valid"` di formula SUMIFS tahap KPI.
