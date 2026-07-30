# 08 — Executive Reporting
## (12_Executive_Report — Inventory & Warehouse Management, Juli 2026)

## Executive Summary

Selama periode Juli 2026, total nilai inventory tercatat sebesar **Rp 252.026.208** dengan rata-rata inventory turnover **1,57x** dan rata-rata days on hand **63 hari**. Tingkat stockout mencapai **23,05%** dari seluruh kombinasi Warehouse-Product, sementara dead stock tercatat sebesar **0,40%** dari total inventory (8 produk senilai Rp 2.241.976,98). Rata-rata utilisasi kapasitas gudang berada di angka **188,74%**, jauh melebihi kapasitas ideal (100%), menandakan tekanan kapasitas yang signifikan di hampir seluruh jaringan gudang.

## Key Findings

1. Jakarta DC mengalami over-utilization paling ekstrem, mencapai 394% dari kapasitas gudang (kapasitas 25.175 unit, stok tersimpan 99.297 unit).
2. Seluruh 10 gudang tanpa terkecuali berada dalam kondisi over-capacity, dengan rentang 113% (Makassar DC) hingga 394% (Jakarta DC) — mengindikasikan masalah alokasi stok yang bersifat menyeluruh, bukan kasus lokal di satu gudang.
3. 23,05% dari seluruh kombinasi Warehouse-Product mengalami stockout (Closing_Stock ≤ 0), menunjukkan gap signifikan antara ketersediaan stok dan volume transaksi keluar.
4. Kategori Frozen Food (17%) dan Household (15%) mendominasi kontribusi nilai inventory, sementara Baby Care dan Personal Care masing-masing berkontribusi 10%.
5. Produk 187 (kategori Frozen Food) tercatat sebagai produk dengan nilai inventory tertinggi di seluruh jaringan gudang.
6. Dead stock terkonsentrasi di 8 produk lintas kategori, dengan nilai tertinggi pada Product 053 (kategori Dairy) senilai Rp 582.955,67.
7. Supplier SUP044 mencatatkan kontribusi nilai transaksi inbound tertinggi dibanding 49 supplier lainnya.
8. Nilai transaksi pada minggu terakhir periode (29 Juli - 1 Agustus) tercatat jauh lebih rendah dibanding minggu-minggu sebelumnya — hal ini disebabkan minggu tersebut hanya mencakup 3 hari transaksi dalam periode pelaporan, bukan indikasi penurunan performa aktual.
9. Proses data profiling dan validasi menemukan serta menandai data quality issues (50 baris missing product, 50 baris missing supplier pada transaksi Inbound, 50 baris quantity error, 50 baris cost error, 200 baris duplicate transaction) yang telah ditangani pada tahap Cleaning dan Validation sebelum masuk ke perhitungan KPI.

## Root Cause Analysis

1. Over-capacity di seluruh gudang mengindikasikan bahwa kapasitas gudang saat ini tidak sebanding dengan volume inbound yang diterima, atau alokasi stok antar gudang belum mempertimbangkan batas kapasitas fisik masing-masing lokasi.
2. Tingkat stockout yang tinggi (23,05%) kemungkinan disebabkan oleh ketidakseimbangan antara Opening Stock awal periode dengan volume Outbound yang terjadi selama bulan berjalan, tanpa mekanisme replenishment yang responsif terhadap permintaan aktual.
3. Konsentrasi dead stock pada kategori tertentu (Dairy, Beverage, Baby Care) mengindikasikan produk-produk tersebut memiliki permintaan yang lemah atau perencanaan pengadaan yang tidak sesuai dengan pola konsumsi riil.
4. Ketergantungan tinggi pada satu supplier (SUP044) untuk kontribusi nilai inbound terbesar menciptakan risiko konsentrasi pemasok yang dapat mengganggu kontinuitas pasokan bila terjadi gangguan pada supplier tersebut.

## Business Impact

1. Risiko operasional: over-capacity yang meluas berpotensi menyebabkan inefisiensi penyimpanan, kesulitan akses barang, dan peningkatan biaya penanganan gudang.
2. Risiko kehilangan penjualan: tingkat stockout 23,05% berpotensi menyebabkan kehilangan kesempatan penjualan dan menurunkan kepuasan pelanggan/cabang yang bergantung pada ketersediaan produk.
3. Biaya penyimpanan yang tidak produktif: dead stock senilai Rp 2.241.976,98 merepresentasikan modal yang tertahan pada produk yang tidak bergerak, mengurangi efisiensi modal kerja.
4. Risiko rantai pasok: konsentrasi nilai inbound pada satu supplier meningkatkan eksposur risiko terhadap gangguan pasokan tunggal (single point of failure).

## Recommended Actions

1. Lakukan evaluasi dan realokasi kapasitas gudang, khususnya Jakarta DC, dengan mempertimbangkan opsi ekspansi kapasitas atau redistribusi stok ke gudang dengan utilisasi lebih rendah (Makassar DC, Banjarmasin DC).
2. Implementasikan mekanisme replenishment berbasis Reorder_Point dan Safety_Stock secara otomatis untuk menekan tingkat stockout, khususnya pada produk dan gudang dengan flag "Reorder" dan "Below Safety Stock".
3. Lakukan clearance atau promosi khusus untuk 8 produk dengan status dead stock, dimulai dari Product 053 yang memiliki nilai dead stock tertinggi.
4. Diversifikasi basis supplier untuk mengurangi ketergantungan pada SUP044, terutama untuk kategori produk dengan volume inbound tinggi.
5. Tinjau ulang parameter Reorder_Point dan Safety_Stock secara berkala berdasarkan data historis penjualan aktual, bukan hanya asumsi awal, agar lebih responsif terhadap pola permintaan riil per kategori.
