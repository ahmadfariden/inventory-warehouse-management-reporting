# 10 — Recommendations

Rekomendasi disusun dalam 3 horizon waktu: immediate (langsung dieksekusi), short-term (1-3 bulan), dan structural (perbaikan proses jangka panjang).

## Immediate Actions

1. **Redistribusi stok Jakarta DC** — evaluasi produk dengan Inventory_Value tertinggi di gudang ini untuk dipindahkan ke gudang dengan utilisasi lebih rendah (Makassar DC 113%, Banjarmasin DC).
2. **Clearance dead stock** — mulai dari Product 053 (Dairy, Rp 582.955,67) dan 7 produk dead stock lainnya, lewat promosi/diskon atau transfer ke gudang dengan demand lebih tinggi.
3. **Investigasi baris "Cost Error" dan "Quantity Error"** di 08_Validation — pastikan nilai transaksi asli (bukan 0/negatif) sebelum data ini dipakai untuk keputusan pengadaan lanjutan.

## Short-Term Actions (1–3 bulan)

1. **Bangun alert otomatis berbasis Reorder_Flag & Safety_Stock_Flag** — gunakan kolom U dan V di 09_KPI sebagai basis notifikasi harian/mingguan ke tim procurement, bukan hanya dicek manual saat reporting bulanan.
2. **Review kapasitas gudang secara menyeluruh** — bandingkan Capacity di 04_Master_Warehouse dengan tren Closing_Stock 3 bulan terakhir untuk menentukan gudang mana yang butuh ekspansi fisik vs cukup direalokasi.
3. **Diversifikasi supplier untuk kategori dengan volume inbound tinggi** — mulai dari kategori Frozen Food dan Household yang paling mendominasi nilai inventory.

## Structural / Process Improvements

1. **Perbaiki proses input data di sumbernya** — 200 baris duplikat transaksi dan ~245 baris data tidak valid menunjukkan perlu ada validasi di titik input (misal dropdown/lookup wajib untuk Product_ID dan Warehouse_ID), bukan hanya dibersihkan belakangan di Excel.
2. **Standarkan tipe data sejak sumber** — masalah `Transaction_Date` tersimpan sebagai teks (yang sempat menyebabkan salah hitung Future Date) menunjukkan pentingnya validasi tipe data di titik entri, bukan baru diketahui saat profiling.
3. **Otomasi refresh dashboard** — pastikan seluruh Pivot Table dan chart terhubung ke source data yang sama dan bisa di-refresh 1 klik (Data → Refresh All) setiap ada data baru, agar laporan bulan berikutnya tidak perlu dibangun ulang dari nol.
4. **Dokumentasikan asumsi laporan** — angka hardcode seperti "31 hari" di formula Days_On_Hand dan ambang batas outlier (>500 unit, >200.000 rupiah) perlu dicatat sebagai parameter yang bisa disesuaikan tiap periode, bukan ditanam permanen di formula.

## Penutup

Project ini mendemonstrasikan alur reporting lengkap dari raw data hingga executive report menggunakan Excel murni (Power Query + formula + Pivot + Dashboard), termasuk proses debugging nyata (tipe data, referensi sheet, locale formula Indonesia, sorting pivot, chart series) yang merepresentasikan tantangan riil seorang reporting/data analyst di lapangan.
