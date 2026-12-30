# Praktikum Basis Data – Kelompok 03

Repository ini berisi dokumentasi dan hasil pengerjaan praktikum Basis Data menggunakan MySQL 8.4.3.

## Identitas Kelompok

| Keterangan | Detail |
|---|---|
| Kelompok | 03 |
| Driver | Amelinda Natasya Putri |
| NIM Driver | 250702004 |
| NIM Navigator | 250702017 |
| Kota | Tigaraksa |
| Database | `ecommerce_lab` |
| DBMS | MySQL 8.4.3 |

## Deskripsi Praktikum

Praktikum ini menggunakan studi kasus database e-commerce untuk mempelajari pembuatan struktur database, pengisian data, pengolahan data menggunakan SQL, serta analisis transaksi dan performa query.

Database terdiri dari enam tabel:
1. `customers`
2. `categories`
3. `products`
4. `orders`
5. `order_items`
6. `payments`

## Struktur Repository

```text
pbd-ecommerce-lab-kelompok03/
├── README.md
├── sql/
│   ├── 01_schema_ddl.sql
│   ├── 02_seed_data.sql
│   ├── 03_guided_lab.sql
│   └── 04_tantangan_anti_ai.sql
├── screenshots/
│   ├── SC-1.png sampai SC-12.png
│   └── T-1.png sampai T-7.png
└── laporan/
    └── Laporan_Kelompok03.pdf
```

## Isi File SQL

- `01_schema_ddl.sql`: pembuatan database dan tabel.
- `02_seed_data.sql`: pengisian data awal.
- `03_guided_lab.sql`: query praktikum terbimbing.
- `04_tantangan_anti_ai.sql`: query pengerjaan tantangan praktikum.

## Materi Praktikum

- DDL dan pembuatan tabel.
- Pengisian dan pengelolaan data.
- SELECT, WHERE, JOIN, dan GROUP BY.
- Fungsi SQL dan pengelompokan data.
- Analisis transaksi dan pembayaran.
- Penanganan nilai NULL.
- Analisis stok produk.
- EXPLAIN dan penggunaan indeks.

## Cara Menjalankan

1. Buka MySQL melalui CMD atau terminal.
2. Masuk menggunakan akun MySQL.
3. Pilih database:

```sql
USE ecommerce_lab;
```

4. Jalankan file SQL sesuai kebutuhan dan urutan praktikum.

**Catatan:** Beberapa file berisi perintah INSERT atau UPDATE. Jangan menjalankannya ulang pada database yang sudah berisi hasil praktikum tanpa memeriksa dampaknya terlebih dahulu.

## Dokumentasi

Screenshot hasil pengerjaan tersedia di folder `screenshots`, sedangkan laporan praktikum tersedia di folder `laporan`.

---

**Kelompok 03 – Praktikum Basis Data**