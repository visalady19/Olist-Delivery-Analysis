# Struktur Data

Gambaran 8 tabel yang dipakai dalam proyek ini. Tabel `olist_geolocation_dataset` (±1 juta baris) tidak dipakai.

## Tabel

| Tabel | Jumlah baris | Grain (1 baris = ...) | Kunci | Terhubung ke |
|---|---:|---|---|---|
| orders | 99.441 | 1 pesanan | `order_id` | customers (`customer_id`); order_items, order_payments, order_reviews (`order_id`) |
| customers | 99.441 | 1 pelanggan **untuk 1 pesanan** | `customer_id` | orders (`customer_id`) |
| order_items | 112.650 | 1 barang dalam 1 pesanan | `order_id` + `order_item_id` | orders (`order_id`); products (`product_id`); sellers (`seller_id`) |
| order_payments | 103.886 | 1 transaksi pembayaran untuk 1 pesanan | `order_id` + `payment_sequential` | orders (`order_id`) |
| order_reviews | 100.000 | 1 ulasan yang terhubung ke 1 pesanan | `review_id` + `order_id` | orders (`order_id`) |
| products | 32.951 | 1 produk | `product_id` | order_items (`product_id`); category (`product_category_name`) |
| sellers | 3.095 | 1 seller | `seller_id` | order_items (`seller_id`) |
| category | 71 | 1 kategori produk beserta nama bahasa Inggrisnya | `product_category_name` | products (`product_category_name`) |

## Catatan untuk tabel yang paling sering salah dipahami

**customers**
- `customer_id` dibuat **untuk setiap pesanan**. Itu sebabnya jumlah baris `customers` sama persis dengan `orders`.
- Identitas orang yang sebenarnya ada di `customer_unique_id`: 96.096 orang, 2.997 di antaranya berbelanja lebih dari sekali.

**order_items**
- Satu pesanan bisa berisi beberapa barang, jadi `order_id` berulang.
- `order_item_id` adalah nomor urut barang di dalam pesanan (1, 2, 3, ...).
- Untuk menghitung jumlah pesanan dari tabel ini, gunakan **distinct count** dari `order_id`.

**order_payments**
- Satu pesanan bisa dibayar dengan beberapa metode, misalnya voucher ditambah kartu kredit.
- Setiap metode menjadi 1 baris, dengan nomor urut di `payment_sequential`.

**order_reviews**
- `review_id` saja **tidak unik**: 802 ulasan terhubung ke lebih dari satu pesanan.
- 555 pesanan memiliki lebih dari satu ulasan.
- Gabungan `review_id + order_id` bersifat unik.
- Untuk analisis, skor ulasan dirata-ratakan per pesanan di query bantu `reviews_by_order`.

**category**
- Tabel ini tidak memiliki kolom ID. Kuncinya adalah nama kategori dalam bahasa Portugis.

## Relasi

```
customers ──1:N── orders ──1:N── order_items ──N:1── products ──N:1── category
                    │                 │
                    ├──1:N── order_payments      └──N:1── sellers
                    └──1:N── order_reviews
```

## Pengecekan keunikan

| Tabel | Kolom | Jumlah baris | Distinct | Unik? | Penjelasan |
|---|---|---:|---:|---|---|
| orders | order_id | 99.441 | 99.441 | Ya | Primary key, unik sesuai harapan |
| customers | customer_id | 99.441 | 99.441 | Ya | Primary key, unik sesuai harapan |
| customers | customer_unique_id | 99.441 | 96.096 | Tidak | Orang yang sama berbelanja lebih dari sekali (2.997 pelanggan berulang) |
| order_items | order_id | 112.650 | 98.666 | Tidak | Satu pesanan bisa berisi beberapa barang |
| order_items | order_id + order_item_id | 112.650 | 112.650 | Ya | Kunci gabungan, unik sesuai harapan |
| order_payments | order_id | 103.886 | 99.440 | Tidak | Satu pesanan bisa memakai beberapa metode pembayaran. 1 pesanan tidak memiliki data pembayaran. |
| order_payments | order_id + payment_sequential | 103.886 | 103.886 | Ya | Kunci gabungan, unik sesuai harapan |
| order_reviews | review_id | 100.000 | 99.173 | Tidak | 802 ulasan terhubung ke lebih dari satu pesanan |
| order_reviews | order_id | 100.000 | 99.441 | Tidak | 555 pesanan memiliki lebih dari satu ulasan. Semua pesanan memiliki minimal satu ulasan. |
| order_reviews | review_id + order_id | 100.000 | 100.000 | Ya | Kunci gabungan, unik |
| products | product_id | 32.951 | 32.951 | Ya | Primary key, unik sesuai harapan |
| sellers | seller_id | 3.095 | 3.095 | Ya | Primary key, unik sesuai harapan |
| category | product_category_name | 71 | 71 | Ya | Primary key, unik sesuai harapan |
