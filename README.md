# Analisis Kinerja Pengiriman & Akar Masalah Keterlambatan Olist

> **Seberapa sering pesanan Olist tiba melewati tanggal yang dijanjikan, di mana dan kapan keterlambatan terjadi, dan kenapa tingkat keterlambatan melonjak di Maret 2018?**
> Analisis end-to-end menggunakan data e-commerce nyata dari Brasil: pembersihan data di Excel Power Query, pemodelan data dan dashboard di Tableau, sampai rekomendasi bisnis.

**🔗 Dashboard interaktif (Tableau Public):** [Olist Delivery Analysis](https://public.tableau.com/app/profile/visal.ady.yanuar/viz/OlistDeliveryAnalysis_17957110700840/DeliveryPerformance)

**Tools:** Excel · Power Query · Tableau (relationships, calculated fields, LOD expressions) · Markdown

## Ringkasan

- **6,8%** dari 96.470 pesanan terkirim tiba **melewati tanggal yang dijanjikan**, rata-rata terlambat 10,6 hari.
- Keterlambatan **terkonsentrasi** di wilayah Nordeste (12,7%) dan di bulan tertentu, dengan puncak **19,0% di Maret 2018**.
- Analisis akar masalah menunjukkan lonjakan Maret 2018 disebabkan **waktu tempuh kurir yang melambat** (dari ±8,5 menjadi ±13 hari) **bersamaan dengan janji pengiriman yang diperpendek**, bukan karena volume pesanan, ukuran produk, atau keterlambatan seller.

## Keterampilan yang Ditunjukkan

| Area | Yang dikerjakan |
|---|---|
| Data cleaning | Audit 8 tabel, pengecekan tipe data dan keunikan kunci, 25 temuan kualitas data yang terdokumentasi |
| Data modeling | Relasi antar tabel (cardinality & referential integrity) berdasarkan hasil audit |
| Analisis | Perhitungan metrik di Tableau, LOD expression untuk pembanding nasional, pengujian hipotesis |
| Visualisasi | 2 dashboard interaktif dengan filter, navigasi, dan indikator kondisional |
| Komunikasi bisnis | Insight, hypothesis scorecard, dan rekomendasi yang bisa ditindaklanjuti |

---

## 1. Latar Belakang Bisnis

[Olist](https://olist.com/) adalah perusahaan e-commerce asal Brasil yang menghubungkan penjual (seller) kecil dan menengah ke marketplace besar di Brasil. Seller menyimpan stok dan mengirim barangnya sendiri, sedangkan Olist mengelola koneksi ke marketplace.

Karena model bisnis ini, **reputasi Olist di marketplace bergantung pada kinerja pengiriman ribuan seller dan kurir** yang tidak dikendalikan Olist secara langsung.

## 2. Masalah Bisnis

*(Skenario simulasi. Datanya nyata.)*

Head of Operations khawatir dengan ulasan pelanggan dan menduga keterlambatan pengiriman menjadi salah satu penyebabnya. Namun, belum ada bukti dan belum ada gambaran di mana serta kapan keterlambatan terjadi.

### Pertanyaan utama
1. Seberapa sering pesanan tiba melewati tanggal yang dijanjikan?
2. Di mana (wilayah, negara bagian) dan kapan (bulan) keterlambatan terkonsentrasi?
3. Kenapa tingkat keterlambatan mencapai titik tertinggi di Maret 2018?
4. Apa yang sebaiknya dilakukan tim operasional?

## 3. Dataset

| Item | Keterangan |
|---|---|
| Sumber | [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) |
| Periode | Sep 2016 – Agu 2018 |
| Ukuran | ±99 ribu pesanan dalam 8 tabel yang saling terhubung (tabel geolocation tidak dipakai) |
| Cakupan analisis | 96.470 pesanan terkirim yang memiliki tanggal diterima |
| Lisensi | CC BY-NC-SA 4.0 |
| Catatan versi | Tabel `order_reviews` pada file yang diunduh berisi 100.000 baris. Beberapa referensi menyebut 99.224 baris; pengecekan integritas tidak menemukan baris yang rusak, sehingga perbedaan ini kemungkinan karena versi dataset yang berbeda. |

Data mentah **tidak** disimpan di repository ini. Lihat [`data_raw/README.md`](data_raw/README.md).

## 4. Alur Kerja

```
CSV mentah (8 tabel)
   │  1. Audit & pembersihan data ......... Excel Power Query
   │     • tipe data, keunikan kunci, nilai kosong
   │     • 25 temuan kualitas data dicatat beserta keputusannya
   ▼
Tabel bersih + kolom analisis
   │  2. Feature engineering .............. Power Query / Tableau
   │     • delivery_days, delay_days, delivery_status
   │     • waktu yang dijanjikan, waktu di seller, waktu di kurir
   ▼
Model data Tableau
   │  3. Relationships (tabel orders sebagai pusat)
   │     • cardinality & referential integrity berdasarkan hasil audit
   ▼
   4. Perhitungan & dashboard ............... Tableau
      • late rate, pembanding nasional (LOD), pengelompokan wilayah
      • Dashboard 1: Delivery Performance (gambaran umum)
      • Dashboard 2: Akar masalah lonjakan Maret 2018
```

## 5. Model Data

![Diagram Relasi Tabel](image/erd.png)

Detail struktur tabel, kunci, dan relasi: [`docs/data_structure.md`](docs/data_structure.md).

## 6. Dashboard 1: Delivery Performance Review

![Dashboard Delivery Performance](image/Delivery%20Performance.png)

### Temuan utama
| Metrik | Nilai |
|---|---|
| Pesanan terkirim yang dianalisis | 96.470 |
| Tingkat keterlambatan (late rate) | **6,8%** |
| Rata-rata keterlambatan (pesanan terlambat saja) | 10,6 hari |
| Rata-rata lama kirim vs. yang dijanjikan | 12,5 vs. 24,4 hari |
| Tiba sebelum tanggal yang dijanjikan | 91,9% |

- **Keterlambatan terkonsentrasi, tidak merata.** Wilayah Nordeste memiliki late rate 12,7% (±2× rata-rata nasional). Negara bagian RJ sendiri menyumbang 1.495 pesanan terlambat, atau 23% dari seluruh keterlambatan.
- **Janji pengiriman sangat longgar.** Pelanggan dijanjikan waktu kirim sekitar dua kali lipat dari waktu sebenarnya.
- **Dua lonjakan, dua penyebab berbeda.** Lonjakan Nov 2017 (12,4%) terjadi setelah puncak volume Black Friday. Lonjakan Mar 2018 (19,0%) *bukan* karena volume (lihat Dashboard 2).
- **Sebagian besar keterlambatan bersifat ringan.** 56% pesanan terlambat tiba dalam 7 hari setelah tanggal janji; 4.294 pesanan butuh lebih dari 30 hari.

## 7. Dashboard 2: Kenapa Keterlambatan Melonjak di Maret 2018?

![Dashboard Root Cause](image/Why%20did%20late%20deliveries%20spike%20in%20March%202018_.png)

Late rate mencapai **19,0%** di Maret 2018, dibanding 5,8% di bulan-bulan lain. Setiap hipotesis diuji dengan data:

| Status | Hipotesis | Bukti |
|---|---|---|
| **TERBUKTI** | Waktu tempuh kurir melambat | Waktu di kurir naik dari ±8,5 menjadi ±13 hari. Paket yang diserahkan ke kurir antara akhir Februari dan pertengahan Maret butuh ±15,5 hari. Pengiriman antar negara bagian paling terdampak (25,1% terlambat vs. 8,5% dalam satu negara bagian). |
| **TERBUKTI** | Janji pengiriman diperpendek pada saat yang sama | Rata-rata waktu yang dijanjikan turun menjadi 22,7 hari (Jan 2018: 26,9), sehingga jarak aman (safety buffer) menyusut dari ±13 menjadi ±6,5 hari. |
| **TIDAK TERBUKTI** | Volume pesanan | Volume Maret (7.003) hampir sama dengan Januari (7.069), yang late rate-nya normal (5,7%). |
| **TIDAK TERBUKTI** | Ukuran produk | Late rate naik merata di semua kelompok berat (17–20%). |
| **TIDAK TERBUKTI** | Seller terlambat menyerahkan barang | Seller menyerahkan paket ke kurir dalam ±3,3 hari, masih dalam rentang normal. |
| **TIDAK DIUJI** | Cuaca | Tidak ada data cuaca di dataset ini; lonjakan terjadi di kelima wilayah sekaligus. |

**Konteks eksternal (bukan penyebab yang terbukti):** perlambatan ini bertepatan dengan kenaikan tarif pengiriman Correios (pos nasional Brasil) yang berlaku mulai [6 Maret 2018](https://tecnoblog.net/235327/correios-aumento-frete-2018/) dan mogok kerja nasional Correios pada [11–13 Maret 2018](https://www.cut.org.br/noticias/greve-nos-correios-denuncia-desmonte-dos-servicos-publicos-881f/). Namun, perlambatan sudah dimulai sebelum kedua peristiwa itu, dan dataset tidak mencatat kurir yang mengirim setiap pesanan, sehingga hubungan sebab-akibatnya tidak dapat dipastikan.

Analisis lengkap: [`docs/root_cause_analysis.md`](docs/root_cause_analysis.md).

## 8. Rekomendasi

1. **Prioritaskan wilayah bermasalah.** Lakukan evaluasi kurir dan rute untuk RJ serta negara bagian Nordeste AL, MA, dan SE (late rate 15–21%).
2. **Pantau kinerja kurir setiap minggu.** Beri peringatan saat rata-rata waktu di kurir melebihi ±10 hari (normal ±8,5 hari).
3. **Jaga jarak aman (safety buffer).** Jangan memperpendek janji pengiriman saat waktu tempuh kurir sedang naik.
4. **Siapkan kapasitas untuk puncak volume.** Amankan kapasitas kurir tambahan menjelang Black Friday.
5. **Kurangi ketergantungan pada satu jaringan.** Tambahkan kurir alternatif untuk rute antar negara bagian.

## 9. Kualitas Data

Audit data menghasilkan **25 temuan yang terdokumentasi**, masing-masing dengan keputusan dan alasannya. Beberapa di antaranya:
- ID yang berulang tidak selalu berarti kesalahan: `customer_unique_id` berulang karena ada pelanggan yang membeli lebih dari sekali, dan `order_id` berulang di `order_items` karena satu pesanan bisa berisi beberapa barang.
- `review_id` tidak unik (802 ulasan terhubung ke lebih dari satu pesanan), sehingga skor ulasan dirata-ratakan per pesanan.
- 610 produk tidak memiliki kategori (diberi label `Unknown`); atribut angkanya dibiarkan kosong, bukan diisi 0.
- Status dan tanggal kadang saling bertentangan (8 pesanan berstatus delivered tanpa tanggal diterima, 6 pesanan canceled yang punya tanggal diterima); keduanya dikeluarkan dari analisis keterlambatan.

Detail: [`docs/issue_log.md`](docs/issue_log.md) · Definisi metrik: [`docs/definitions.md`](docs/definitions.md)

## 10. Keterbatasan

- Dataset tidak mencatat kurir untuk setiap pesanan, sehingga kesimpulan tentang kurir disimpulkan dari data waktu (timestamp).
- Peristiwa eksternal (kenaikan tarif, mogok kerja) hanya ditampilkan sebagai konteks.
- Sekitar 1% pesanan memiliki lebih dari satu seller; untuk analisis jenis pengiriman, dipakai satu negara bagian seller per pesanan.
- 166 pesanan tercatat diserahkan ke kurir sebelum waktu pembelian (masalah data sumber); jumlahnya sangat kecil sehingga tetap disertakan.

## 11. Struktur Repository

```
Olist-Delivery-Analysis/
├── README.md                    ← halaman ini
├── data_raw/                    ← file CSV mentah (tidak diunggah; lihat data_raw/README.md)
├── excel/                       ← workbook Excel dengan langkah pembersihan Power Query
├── visualisasi/                 ← workbook Tableau dan cara membukanya
├── docs/
│   ├── data_structure.md        ← struktur tabel, kunci, relasi, cek keunikan
│   ├── issue_log.md             ← 25 temuan kualitas data dan keputusannya
│   ├── definitions.md           ← definisi kolom, metrik, dan calculated field
│   ├── root_cause_analysis.md   ← analisis akar masalah Maret 2018
│   └── progress_log.md          ← catatan kerja dan pelajaran
└── image/
    ├── erd.png                  ← diagram relasi tabel
    ├── Delivery Performance.png ← tangkapan layar Dashboard 1
    └── Why did late deliveries spike in March 2018_.png ← tangkapan layar Dashboard 2
```

## 12. Cara Mereproduksi

1. Unduh dataset dari Kaggle, lalu simpan file CSV di folder `data_raw/`.
2. Buka workbook Excel di folder `excel/`, sesuaikan lokasi file di Power Query bila perlu (**Data → Get Data → Data Source Settings**), lalu klik **Refresh All**.
3. Buka workbook Tableau di folder `visualisasi/` dengan Tableau Desktop Public Edition (gratis), atau lihat versi yang sudah dipublikasikan di Tableau Public.

## 13. Atribusi

Dataset disediakan oleh Olist dengan lisensi CC BY-NC-SA 4.0.

---

**Penulis:** Visal Ady Yanuar · https://www.linkedin.com/in/visal-ady-yanuar-a5bb882b5/ · visalady04@gmail.com
