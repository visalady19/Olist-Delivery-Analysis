# Analisis Akar Masalah: Kenapa Keterlambatan Melonjak di Maret 2018?

## Masalah

Tingkat keterlambatan (late rate) mencapai **19,0%** untuk pesanan yang dibeli di Maret 2018. Ini angka tertinggi dibanding bulan lain, dan hampir tiga kali lipat rata-rata nasional (6,8%). Lonjakan ini terlihat di kelima wilayah.

## Metode: pohon hipotesis

Sebuah pesanan dianggap terlambat kalau waktu pengiriman aktual lebih lama dari waktu yang dijanjikan. Jadi, lonjakan late rate hanya bisa berasal dari dua sumber:

```
Late rate naik di Maret 2018
├── A. Pengiriman aktual jadi LEBIH LAMA
│   ├── A1. Lonjakan pesanan (volume)?
│   ├── A2. Produk lebih besar / berat?
│   ├── A3. Seller lebih lambat menyerahkan barang ke kurir?
│   ├── A4. Kurir lebih lambat dalam perjalanan?
│   │     └── Lebih parah di pengiriman jarak jauh (antar negara bagian)?
│   └── A5. Cuaca?
└── B. Janji pengiriman jadi LEBIH PENDEK?
```

Setiap cabang diuji dengan data, lalu dinyatakan terbukti, tidak terbukti, atau tidak dapat diuji.

## Ukuran yang dipakai

| Ukuran | Definisi |
|---|---|
| Waktu di seller (seller handoff days) | Hari dari pembelian sampai `order_delivered_carrier_date` |
| Waktu di kurir (carrier transit days) | Hari dari `order_delivered_carrier_date` sampai `order_delivered_customer_date` |
| Waktu yang dijanjikan (promised days) | Hari dari pembelian sampai `order_estimated_delivery_date` |
| Jarak aman (safety buffer) | Waktu yang dijanjikan dikurangi waktu pengiriman aktual |
| Berat pesanan | Total berat produk dalam satu pesanan (LOD per pesanan) |
| Jenis pengiriman | "Same state" kalau negara bagian seller = negara bagian pelanggan, selain itu "Interstate" |
| Periode | "Mar 2018" vs. semua bulan lain |

Cakupan: 96.470 pesanan terkirim yang memiliki tanggal diterima. Grafik bulanan memakai Jan 2017 – Agu 2018, karena bulan-bulan di 2016 hanya berisi sedikit pesanan.

## Hasil

### Perbandingan: Maret 2018 vs. bulan lain

| Metrik | Mar 2018 | Bulan lain |
|---|---:|---:|
| Late rate | **19,0%** | 5,8% |
| Waktu di kurir (hari) | **13,0** | ±9 |
| Waktu di seller (hari) | 3,3 | ±3,2 |
| Waktu yang dijanjikan (hari) | **22,7** | ±24,5 |

### A1. Volume pesanan: TIDAK TERBUKTI
Maret 2018 memiliki 7.003 pesanan, hampir sama dengan Januari 2018 (7.069 pesanan, 5,7% terlambat) dan lebih sedikit dari November 2017 (7.288 pesanan, 12,4% terlambat). Bulan-bulan dengan volume serupa memiliki late rate yang sangat berbeda.

### A2. Ukuran produk: TIDAK TERBUKTI
Di Maret 2018, late rate berada di 17–20% untuk semua kelompok berat (<0,5 kg sampai >10 kg). Di bulan lain, angkanya 5–9%. Produk berat (>10 kg) memang sedikit lebih sering terlambat secara umum (8,6% vs. ±5,5%), tapi kenaikan di bulan Maret terjadi merata di semua kelompok.

### A3. Waktu di seller: TIDAK TERBUKTI
Seller membutuhkan sekitar 3,3 hari untuk menyerahkan paket ke kurir di Maret 2018, masih dalam rentang normal 2,6–4,0 hari.

### A4. Waktu di kurir: TERBUKTI (penyebab utama)
- Waktu di kurir per bulan naik dari sekitar 8,5 hari di bulan normal menjadi **13,4 hari (Feb 2018)** dan **13,0 hari (Mar 2018)**.
- Berdasarkan minggu paket diserahkan ke kurir, waktu tempuh naik bertahap sejak pertengahan Januari, memuncak di sekitar **15,5 hari untuk paket yang diserahkan antara 26 Februari dan 18 Maret 2018**, lalu kembali normal (±8,5–9 hari) di pertengahan April.
- **Pengiriman antar negara bagian paling terdampak:** 25,1% terlambat di Maret 2018 vs. 6,7% di bulan lain. Pengiriman dalam satu negara bagian naik dari 4,2% menjadi 8,5%. Ini menunjukkan masalah ada di jaringan transportasi jarak jauh.

### B. Janji pengiriman diperpendek: TERBUKTI (faktor pemberat)
Rata-rata waktu yang dijanjikan turun menjadi **22,7 hari** di Maret 2018 (Jan 2018: 26,9; Feb 2018: 25,2), sementara waktu pengiriman aktual naik menjadi 16,2 hari. Jarak aman menyusut dari ±13 hari menjadi **±6,5 hari**, sehingga banyak pesanan yang hanya sedikit lebih lambat dari rata-rata langsung melewati tanggal janji.

Pada pertengahan 2018, janji pengiriman bahkan diperpendek lebih jauh (sampai ±16 hari di bulan Agustus) tanpa lonjakan late rate, karena waktu di kurir saat itu sedang cepat (±5–6 hari). Artinya, memperpendek janji pengiriman aman dilakukan hanya jika kinerja kurir dipantau.

### A5. Cuaca: TIDAK DIUJI
Dataset ini tidak memiliki data cuaca. Lonjakan terjadi di kelima wilayah secara bersamaan, padahal iklimnya berbeda-beda, sehingga cuaca kecil kemungkinannya menjadi penyebab utama.

## Konteks eksternal (bukan penyebab yang terbukti)

- Correios (pos nasional Brasil) menaikkan tarif pengiriman mulai **6 Maret 2018** ([Tecnoblog](https://tecnoblog.net/235327/correios-aumento-frete-2018/)). Di dataset ini, median ongkos kirim per pesanan naik dari 16,25 menjadi 18,23 di Maret 2018.
- Terjadi mogok kerja nasional Correios pada **11–13 Maret 2018** ([CUT](https://www.cut.org.br/noticias/greve-nos-correios-denuncia-desmonte-dos-servicos-publicos-881f/), [Exame](https://exame.com/brasil/trabalhadores-dos-correios-entram-em-greve-nesta-segunda-feira/)).

Perlambatan di data **sudah dimulai sebelum** kedua peristiwa tersebut, dan mogok kerja hanya berlangsung dua hari. Dataset juga tidak mencatat kurir yang mengirim setiap pesanan. Karena itu, peristiwa-peristiwa ini ditampilkan sebagai konteks yang bertepatan dengan perlambatan, bukan sebagai penyebab yang terbukti.

## Kesimpulan

Lonjakan keterlambatan Maret 2018 disebabkan oleh **waktu tempuh kurir yang melambat, terutama untuk rute antar negara bagian, bersamaan dengan janji pengiriman yang diperpendek** sehingga jarak aman hilang. Lonjakan ini tidak disebabkan oleh volume pesanan, ukuran produk, maupun keterlambatan seller.

## Rekomendasi

1. **Pantau waktu di kurir setiap minggu**, dan beri peringatan saat rata-ratanya melebihi ±10 hari (normal ±8,5 hari).
2. **Jaga jarak aman:** jangan memperpendek janji pengiriman saat waktu tempuh kurir sedang naik.
3. **Kurangi ketergantungan pada satu jaringan** dengan menambahkan kurir alternatif untuk rute antar negara bagian.
4. **Langkah berikutnya:** hubungkan kinerja kurir dengan skor ulasan pelanggan untuk mengukur dampaknya terhadap pengalaman pelanggan.
