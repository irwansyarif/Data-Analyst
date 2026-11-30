# UMKM E-Commerce Performance Dashboard

## 📊 Project Overview

**UMKM E-Commerce Performance Dashboard** merupakan proyek analisis data menggunakan Microsoft Power BI yang bertujuan untuk menganalisis performa transaksi dan operasional bisnis UMKM berbasis e-commerce di Indonesia.

Proyek ini menggunakan dataset dummy (data simulasi) yang merepresentasikan aktivitas transaksi e-commerce, mulai dari nilai transaksi, kategori produk, demografi pelanggan, marketplace, layanan ekspedisi, hingga performa pengiriman.

Dashboard dibuat untuk membantu memahami kondisi bisnis melalui visualisasi data, Key Performance Indicators (KPI), serta analisis berdasarkan wilayah, kategori produk, dan perilaku pelanggan.

## 🎯 Business Objectives

Tujuan dari proyek ini adalah:

1. Menganalisis performa transaksi dan pendapatan bersih UMKM.
2. Mengidentifikasi kategori produk dengan kontribusi transaksi tertinggi.
3. Menganalisis distribusi transaksi berdasarkan jenis kelamin pelanggan.
4. Mengidentifikasi persebaran transaksi berdasarkan provinsi di Indonesia.
5. Membandingkan kontribusi setiap marketplace terhadap total transaksi.
6. Menganalisis distribusi penggunaan layanan ekspedisi.
7. Mengevaluasi tingkat keberhasilan pengiriman tepat waktu.
8. Mengidentifikasi tren transaksi berdasarkan periode waktu.

## 📌 Key Performance Indicators (KPI)

Dashboard menampilkan empat KPI utama:

| KPI | Nilai | Keterangan |
|---|---:|---|
| Total Transactions | 4.828K | Jumlah keseluruhan transaksi |
| Average Transaction Value | Rp327,05K | Rata-rata nilai transaksi |
| On-Time Delivery Rate | 81,65% | Persentase pengiriman tepat waktu |
| Total Net Revenue | Rp1,58 Miliar | Total nilai transaksi netto |

## 📈 Dashboard Features

### 1. Gender Distribution
Menganalisis distribusi transaksi berdasarkan jenis kelamin pelanggan untuk memahami komposisi pelanggan UMKM.

### 2. Geographical Transaction Analysis
Menggunakan peta Indonesia untuk menampilkan persebaran transaksi berdasarkan provinsi pembeli.

Analisis ini membantu mengidentifikasi wilayah dengan kontribusi transaksi yang berbeda.

### 3. Courier Distribution
Menganalisis persentase penggunaan layanan ekspedisi, seperti J&T Express, JNE, SiCepat, Anteraja, dan layanan lainnya.

### 4. Marketplace Analysis
Menampilkan distribusi jumlah transaksi berdasarkan marketplace untuk mengetahui platform yang memberikan kontribusi transaksi terbesar.

### 5. Product Category Performance
Menganalisis total nilai transaksi netto berdasarkan kategori produk.

Visualisasi ini membantu mengidentifikasi kategori produk dengan kontribusi pendapatan tertinggi.

### 6. Monthly Transaction Trend
Menampilkan perkembangan jumlah transaksi berdasarkan bulan dan tahun untuk mengidentifikasi pola serta fluktuasi aktivitas transaksi.

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** – Pembuatan dashboard dan visualisasi data.
- **Power Query** – Persiapan dan transformasi data.
- **DAX (Data Analysis Expressions)** – Pembuatan measure dan perhitungan KPI.
- **Data Visualization** – Penyajian informasi melalui grafik, tabel, dan peta geografis.

## 📂 Dataset Information

Dataset yang digunakan merupakan data dummy atau simulasi untuk kebutuhan pembelajaran dan pengembangan portfolio.

Beberapa atribut data yang digunakan meliputi:

| Kolom | Deskripsi |
|---|---|
| `timestamp_transaksi` | Waktu transaksi dilakukan |
| `gender_pembeli` | Jenis kelamin pelanggan |
| `provinsi_pembeli` | Provinsi lokasi pembeli |
| `kategori_produk` | Kategori produk yang dibeli |
| `marketplace` | Platform tempat transaksi dilakukan |
| `layanan_ekspedisi` | Layanan pengiriman yang digunakan |
| `nilai_transaksi_netto_idr` | Nilai transaksi netto dalam rupiah |
| `status_keterlambatan` | Status ketepatan waktu pengiriman |
| `id_pelanggan` | Identitas pelanggan |
| `status_repeat_order` | Status pembelian berulang |

*Catatan: Nama kolom di atas mengikuti atribut yang digunakan atau dirujuk dalam proyek. Sesuaikan dengan nama aktual pada file dataset.*

## 💡 Key Business Insights

Berdasarkan visualisasi dashboard, beberapa temuan awal yang dapat diamati adalah:

1. **Dominasi Pelanggan Perempuan**  
   Pelanggan perempuan menyumbang sekitar 61,7% dari total transaksi, sedangkan pelanggan laki-laki sekitar 38,3%.

2. **Kategori Produk dengan Kontribusi Tertinggi**  
   Fashion Muslim & Batik menjadi kategori dengan nilai transaksi netto terbesar, diikuti Kriya & Kerajinan Tangan.

3. **Distribusi Marketplace**  
   Transaksi berasal dari beberapa marketplace, dengan kontribusi yang berbeda pada setiap platform.

4. **Performa Pengiriman**  
   On-Time Delivery Rate mencapai 81,65%, sehingga masih terdapat peluang evaluasi untuk meningkatkan ketepatan waktu pengiriman.

5. **Distribusi Wilayah**  
   Peta geografis memperlihatkan persebaran transaksi di berbagai provinsi Indonesia.

Temuan tersebut merupakan observasi awal dari dashboard dan dapat dikembangkan lebih lanjut melalui analisis mendalam serta penggunaan filter interaktif.

## 📁 Repository Structure

Struktur repository yang disarankan:

```text
UMKM-Ecommerce-Performance/
│
├── README.md
│
├── dashboard/
│   └── UMKM_Ecommerce_Performance.pbix
│
├── data/
│   └── dataset_dummy.csv
│
├── images/
│   └── dashboard-overview.png
│
└── documentation/
    └── business-request.md
```

## 🚀 How to Use

1. Clone atau download repository ini.
2. Pastikan Microsoft Power BI Desktop sudah terinstal.
3. Buka file `UMKM_Ecommerce_Performance.pbix`.
4. Jika dataset disimpan secara terpisah, sesuaikan lokasi sumber data melalui Power Query.
5. Refresh data untuk memperbarui dashboard.
6. Gunakan visualisasi dan filter yang tersedia untuk mengeksplorasi performa bisnis.

## 📷 Dashboard Preview

![UMKM E-Commerce Performance Dashboard](images/dashboard-overview.png)

## ⚠️ Disclaimer

Proyek ini dibuat untuk tujuan pembelajaran, pengembangan keterampilan analisis data, dan portfolio pribadi.

Dataset yang digunakan merupakan data dummy atau simulasi, bukan data transaksi aktual dari perusahaan atau UMKM tertentu.

Seluruh insight dan rekomendasi bisnis disusun berdasarkan hasil analisis dataset simulasi tersebut.

## 👨‍💻 Author

**Nama:** [Nama Anda]

**Role:** Aspiring Data Analyst

**Skills:** Microsoft Power BI, DAX, Data Visualization, Data Analysis

**GitHub:** [Link GitHub Anda]

**LinkedIn:** [Link LinkedIn Anda]

---

*Project ini merupakan bagian dari pengembangan portfolio Data Analyst untuk menunjukkan kemampuan pengolahan data, pembuatan dashboard interaktif, analisis KPI, dan penerjemahan data menjadi informasi bisnis.*
