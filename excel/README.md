# Workbook Excel (Persiapan Data)

Simpan workbook Excel di folder ini (contoh: `Olist_misi1.xlsx`).

Semua langkah pembersihan data tersimpan di **Power Query** (Data → Queries & Connections → klik kanan query → Edit). Setiap langkah diberi nama supaya prosesnya bisa diikuti dan diulang.

| Sheet | Isi |
|---|---|
| `Orders Analysis` | Ringkasan PivotTable status pengiriman |
| `table structure` | Struktur tabel, kunci, dan relasi (lihat `docs/data_structure.md`) |
| `check for uniqueness` | Pengecekan keunikan kunci |
| `issue_log` | Log masalah kualitas data (lihat `docs/issue_log.md`) |
| Sheet data | Tabel bersih hasil Power Query |

> Kalau ukuran file lebih dari 25 MB, file tidak bisa diunggah lewat tampilan web GitHub. Dalam kasus itu, simpan salinan file dengan query data yang besar diatur menjadi **Only Create Connection**. Langkah-langkah Power Query tetap tersimpan, hanya baris data yang dimuat ke sheet yang dihapus.
