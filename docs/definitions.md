# Definisi

Definisi kolom hasil perhitungan, calculated field di Tableau, dan cakupan analisis. Semua definisi ditetapkan di sini supaya setiap metrik dalam proyek ini dihitung dengan cara yang sama.

## Cakupan analisis

- **Disertakan:** pesanan dengan `order_status` = `delivered` **dan** `order_delivered_customer_date` yang tidak kosong. Totalnya **96.470 pesanan**.
- **Dikeluarkan:**
  - Pesanan yang tidak terkirim (shipped, canceled, unavailable, invoiced, processing, created, approved).
  - 8 pesanan berstatus delivered tanpa tanggal diterima (anomali data, lihat Issue Log No. 13).
  - 6 pesanan canceled yang memiliki tanggal diterima (lihat Issue Log No. 14).
- **Grafik bulanan** memakai Jan 2017 – Agu 2018, karena bulan-bulan di 2016 hanya berisi sedikit pesanan.

## Kolom yang dibuat di Power Query (Excel)

| Kolom | Definisi | Catatan |
|---|---|---|
| `delivery_days` | Jumlah hari kalender antara `order_purchase_timestamp` dan `order_delivered_customer_date` | Jam dibuang sebelum dikurangkan. Kosong (null) kalau tidak ada tanggal diterima. |
| `delay_days` | Jumlah hari kalender antara `order_delivered_customer_date` dan `order_estimated_delivery_date` | **Positif = terlambat, 0 = tepat di hari yang dijanjikan, negatif = lebih cepat.** |
| `delivery_status` | **Late** (> 0) · **On Time** (= 0) · **Early** (< 0) · **Not Delivered** (null) | Nilai null dicek lebih dulu. |
| `customer_state` | Negara bagian pelanggan, diambil dari `customers` lewat `customer_id` | 27 nilai |
| `review_score` | Rata-rata skor ulasan per pesanan (query bantu `reviews_by_order`) | Bilangan desimal, karena sebagian pesanan memiliki lebih dari satu ulasan |
| `has_comment` | "Yes" kalau ulasan berisi komentar, selain itu "No" | |
| `category_name_english` | Nama kategori dalam bahasa Inggris dari tabel terjemahan | `Unknown` kalau kategori kosong; nama Portugis kalau tidak ada terjemahannya |

## Calculated field di Tableau

### Cakupan dan metrik utama
| Field | Rumus (Tableau) | Fungsi |
|---|---|---|
| In Scope | `[Order Status] = "delivered" AND NOT ISNULL([Order Delivered Customer Date])` | Filter cakupan analisis, dipakai di semua sheet |
| Analysed Orders | `COUNT([Order Id])` | Jumlah pesanan |
| Late Orders | `SUM(IIF([Delivery Status]="Late",1,0))` | Jumlah pesanan terlambat |
| Late Rate | `[Late Orders] / [Analysed Orders]` | KPI utama |
| Early Rate | `SUM(IIF([Delivery Status]="Early",1,0)) / [Analysed Orders]` | |
| Avg Delay (Late) | `AVG(IIF([Delivery Status]="Late",[Delay Days],NULL))` | Rata-rata keterlambatan, hanya pesanan terlambat |
| Avg Delivery Days | `AVG([Delivery Days])` | |
| Promised Days | `DATEDIFF('day', [Order Purchase Timestamp], [Order Estimated Delivery Date])` | Per baris pesanan |
| Avg Promised Days | `AVG([Promised Days])` | |
| Orders > 30 Days | `SUM(IIF([Delivery Days]>30,1,0))` | |

### Pembanding (LOD expression)
| Field | Rumus (Tableau) | Fungsi |
|---|---|---|
| National Late Rate | `{FIXED : SUM(IIF([In Scope] AND [Delivery Status]="Late",1,0))} / {FIXED : SUM(IIF([In Scope],1,0))}` | Pembanding nasional yang tidak berubah saat filter dipakai. Diagregasi sebagai AVG. |
| Above National | `[Late Rate] > AVG([National Late Rate])` | Menandai negara bagian di atas rata-rata nasional |
| LR Above / LR Below / LR At | Late Rate yang hanya tampil kalau di atas, di bawah, atau sama dengan rata-rata nasional | Warna KPI kondisional |

### Pengelompokan
| Field | Definisi |
|---|---|
| Region | Pengelompokan `Customer State` ke dalam lima wilayah besar Brasil: Norte, Nordeste, Centro-Oeste, Sudeste, Sul |
| Delay Bucket | Terlambat 1–3, 4–7, 8–14, 15–30, >30 hari |

### Analisis akar masalah
| Field | Rumus (Tableau) | Fungsi |
|---|---|---|
| Seller Handoff Days | `DATEDIFF('day', [Order Purchase Timestamp], [Order Delivered Carrier Date])` | Waktu barang di seller |
| Carrier Transit Days | `DATEDIFF('day', [Order Delivered Carrier Date], [Order Delivered Customer Date])` | Waktu barang di kurir |
| Order Weight (kg) | `{FIXED [Order Id] : SUM([Product Weight G])} / 1000` | Total berat per pesanan (LOD lintas tabel) |
| Weight Group | <0,5 kg · 0,5–2 kg · 2–10 kg · >10 kg | |
| Seller State (Order) | `{FIXED [Order Id] : MIN([Seller State])}` | Satu negara bagian seller per pesanan (asumsi untuk pesanan dengan beberapa seller) |
| Shipping Type | `IF [Seller State (Order)] = [Customer State] THEN "Same state" ELSE "Interstate" END` | Jenis pengiriman |
| Period | `IF DATETRUNC('month',[Order Purchase Timestamp]) = #2018-03-01# THEN "Mar 2018" ELSE "Other months" END` | Kelompok pembanding |

## Aturan metrik
- **Late rate** = Late ÷ (Early + On Time + Late). Dari sudut pandang pelanggan, Early dan On Time sama-sama "tidak terlambat".
- **Rata-rata keterlambatan** hanya dihitung untuk **pesanan yang terlambat**. Kalau dirata-ratakan dari semua pesanan, nilai negatif (pesanan yang lebih cepat) akan menutupi nilai positif (pesanan yang terlambat).
- **Acuan normal waktu di kurir (8,5 hari)** = rata-rata waktu di kurir pada Sep–Okt 2017 dan Apr–Mei 2018.
- **Jarak aman (safety buffer)** = rata-rata waktu yang dijanjikan dikurangi rata-rata waktu pengiriman aktual.
