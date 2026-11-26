# Catatan Progres

## Misi 1: Audit & Persiapan Data (Excel, Power Query)

### Yang saya kerjakan
- Mengimpor 8 tabel CSV Olist ke Excel dengan Power Query.
- Memeriksa tipe data:
  - ID dan kode pos sebagai Text.
  - Tanggal sebagai Date/Time.
  - Harga dan jumlah sebagai angka.
- Memetakan grain tabel (1 baris = apa), kunci, dan relasi antar tabel. Membuat diagram relasi (ERD).
- Mengecek keunikan kunci, nilai kosong, dan nilai yang tidak wajar. Mencatat 25 temuan di Issue Log.
- Membuat kolom analisis:
  - Di `orders`: `delivery_days`, `delay_days`, `delivery_status`, `customer_state`, `review_score`.
  - Di `order_reviews`: `has_comment`.
  - Di `products`: `category_name_english`.

### Yang saya pelajari
- **"Duplikat" tidak selalu berarti "salah".** Sebelum menghapus apa pun, tanyakan dulu: 1 baris di tabel ini mewakili apa?
- **Tipe data ditentukan oleh makna kolom, bukan tampilannya.** Kode pos adalah identitas (identifier), jadi tetap disimpan sebagai teks.
- **Nilai kosong ditangani sesuai alasan kenapa kosong.**
  - Kolom opsional (komentar): biarkan kosong.
  - Data yang hilang (kategori): beri label `Unknown`.
  - Angka: jangan pernah diisi 0.
- **Filter di Power Query adalah langkah transformasi, bukan sekadar tampilan.** Investigasi sebaiknya dilakukan di query Reference.
- **Selalu cek jumlah baris sebelum dan sesudah merge.**
- **Verifikasi angka dengan datanya sendiri** (contoh: 100.000 baris ulasan ternyata perbedaan versi dataset, bukan data rusak).

## Misi 2: Dashboard Kinerja Pengiriman (Tableau)

### Yang saya kerjakan
- Menghubungkan workbook yang sudah bersih ke Tableau dan membangun model relasi dengan `orders` sebagai pusat. Mengatur cardinality dan referential integrity berdasarkan hasil audit Misi 1.
- Membuat calculated field untuk late rate, early rate, rata-rata keterlambatan, dan lama pengiriman, ditambah pembanding nasional dengan LOD expression.
- Mengelompokkan 27 negara bagian ke dalam 5 wilayah dan membuat indikator KPI kondisional (di atas atau di bawah rata-rata nasional).
- Merancang dashboard berisi kartu KPI, tren bulanan, perbandingan wilayah dan negara bagian, tingkat keparahan keterlambatan, serta insight dan rekomendasi.

### Yang saya pelajari
- **Relationships menjaga setiap tabel di level detailnya masing-masing.** Jumlah pesanan tetap 99.441 meskipun `order_items` (112.650 baris) ikut terhubung.
- **Field di Color, Detail, atau Label mengubah level perhitungan.** Menaruh `Delivery Status` di Color membuat late rate terpecah menjadi 100% / 0%.
- **Date part vs. date value.** "MONTH" sebagai date part menggabungkan Maret 2017 dan Maret 2018. Grafik tren harus memakai bulan + tahun.
- **Rata-rata dari persentase ≠ persentase keseluruhan.** Rata-rata nasional harus dihitung berdasarkan jumlah pesanan.
- **Setiap angka acuan harus punya dasar** (contoh: kenapa acuan "normal" adalah 8,5 hari).

## Misi 3: Analisis Akar Masalah Lonjakan Maret 2018 (Tableau)

### Yang saya kerjakan
- Menyusun pohon hipotesis: volume, ukuran produk, waktu di seller, waktu di kurir, janji pengiriman yang diperpendek, dan cuaca.
- Memecah waktu pengiriman menjadi waktu di seller dan waktu di kurir; membandingkan Maret 2018 dengan bulan lain berdasarkan kelompok berat dan jenis pengiriman; memantau waktu di kurir per minggu.
- Menambahkan konteks eksternal (kenaikan tarif dan mogok kerja Correios), dipisahkan dengan jelas dari penyebab yang terbukti.
- Membuat dashboard kedua berisi hypothesis scorecard dan rekomendasi, terhubung ke dashboard pertama dengan tombol navigasi.

### Temuan utama
- Late rate Maret 2018: **19,0%** (bulan lain: 5,8%).
- Waktu di kurir naik dari ±8,5 menjadi ±13 hari; pengiriman antar negara bagian paling terdampak (25,1% terlambat).
- Janji pengiriman diperpendek pada saat yang sama (22,7 hari vs. 26,9 di bulan Januari), sehingga jarak aman tinggal setengahnya.
- Volume, ukuran produk, dan waktu di seller tidak terbukti menjadi penyebab. Cuaca tidak dapat diuji.

### Yang saya pelajari
- **Uji setiap hipotesis, termasuk yang saya kira pasti benar.** Volume tampak seperti jawaban yang jelas, tapi data membuktikan sebaliknya.
- **Korelasi bukan sebab-akibat.** Peristiwa eksternal yang bertepatan dengan masalah adalah konteks, bukan bukti.
- **Action title** (judul grafik yang langsung menyatakan kesimpulan) membuat dashboard lebih mudah dibaca.
- **Perbarui kesimpulan lama saat analisis baru membuktikan sebaliknya.** Dashboard pertama awalnya menganggap semua lonjakan disebabkan musim ramai.

## Langkah berikutnya
Menghubungkan kinerja pengiriman dengan skor ulasan pelanggan untuk mengukur dampak keterlambatan terhadap pengalaman pelanggan.
