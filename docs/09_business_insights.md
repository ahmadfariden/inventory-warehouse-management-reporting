# 09 — Business Insights

Ringkasan insight lintas-tahap yang muncul sepanjang proses reporting, dari profiling sampai dashboard.

## Insight Kapasitas Gudang

- Seluruh 10 gudang berada dalam kondisi **over-capacity** (113%–394%), bukan hanya kasus terisolasi. Ini artinya masalah kapasitas bersifat **sistemik**, kemungkinan besar disebabkan oleh perencanaan kapasitas awal yang tidak sinkron dengan volume operasional aktual.
- Jakarta DC (kapasitas terkecil, 25.175 unit) justru menampung stok kelima terbesar (99.297 unit) — kombinasi kapasitas kecil + stok besar membuatnya jadi titik kritis pertama yang perlu ditangani.

## Insight Ketersediaan Stok

- Tingkat stockout 23,05% cukup tinggi untuk skala operasi 2.000 kombinasi Warehouse-Product. Dibandingkan dengan rata-rata Days on Hand yang mencapai 63 hari (terkesan stok "aman" secara rata-rata), ini menunjukkan **distribusi stok yang timpang** — sebagian produk menumpuk sangat banyak sementara sebagian lain benar-benar kosong.
- Insight ini hanya bisa ditemukan dengan melihat data di level granular (per Warehouse-Product di 09_KPI), bukan cuma dari angka rata-rata di dashboard.

## Insight Kategori Produk

- Frozen Food dan Household mendominasi nilai inventory (17% + 15% = 32% dari total), namun kategori ini juga muncul di temuan Dead Stock (Frozen Food ada di Pivot 5). Artinya kontribusi nilai besar tidak selalu berarti perputaran barang yang sehat — perlu breakdown lebih dalam per produk, bukan cuma per kategori.

## Insight Supplier

- Konsentrasi nilai inbound pada SUP044 sebagai kontributor tertinggi, sementara ada 49 supplier lain dengan skala jauh lebih kecil — pola ini umum terjadi tapi berisiko dari sisi kontinuitas pasokan (single point of failure) jika tidak diimbangi diversifikasi.

## Insight Kualitas Data (Data Quality)

- Sebanyak 200 dari 20.100 baris awal (≈1%) adalah duplikat murni, dan total sekitar 245 baris (≈1,2%) memiliki minimal satu masalah kualitas data (missing/invalid). Persentase ini relatif kecil, tapi tetap signifikan secara nilai rupiah karena beberapa baris bermasalah termasuk transaksi bernilai besar (Extreme Transaction_Value >200.000 sebanyak 101 baris ditemukan terpisah dari data quality issues).
- Proses profiling → cleaning → validation berlapis (bukan langsung dibersihkan tanpa jejak) memastikan setiap keputusan data quality bisa ditelusuri kembali — ini praktik penting untuk audit trail di reporting nyata.

## Insight Temporal

- Drop nilai transaksi di minggu terakhir (29 Jul–1 Agu) adalah **artefak periode pelaporan** (hanya 3 hari), bukan sinyal bisnis. Ini adalah pengingat penting: setiap anomali di grafik trend harus dicek dulu konteks periodenya sebelum disimpulkan sebagai insight bisnis.
