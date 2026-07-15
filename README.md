# 📦 Analisis Penjualan E-Commerce Indonesia (2023–2025)
### Dari Data Mentah ke Insight Bisnis dan Dashboard Interaktif

Project ini menganalisis data transaksi e-commerce Indonesia selama periode 2023–2025 untuk memahami tren revenue, performa kategori produk, distribusi geografis, perilaku pembayaran, dan pola pembatalan order. Hasil analisis dirangkum menjadi rekomendasi bisnis yang actionable dan divisualisasikan dalam dashboard interaktif.

---

## 🎯 Latar Belakang & Business Questions

Sebagai seorang analyst, saya diminta untuk memahami performa penjualan platform e-commerce dan memberikan rekomendasi berbasis data. Pertanyaan bisnis yang ingin dijawab:

1. Bagaimana trend revenue bulanan selama periode data, dan apa pendorong perubahannya?
2. Kategori produk apa yang paling berkontribusi terhadap revenue?
3. Bagaimana distribusi performa penjualan antar provinsi?
4. Metode pembayaran apa yang paling banyak digunakan, dan apakah memengaruhi nilai transaksi?
5. Berapa besar cancellation rate, dan apa penyebab utamanya?
6. Bagaimana karakteristik segmen pembeli grosir dibanding retail?

---

## 🗂️ Tentang Dataset

Dataset berupa data transaksi e-commerce Indonesia periode April 2024 – November 2025, terdiri dari 24 file bulanan (format Excel) yang mencakup informasi order, produk, pengiriman, dan pembayaran. Setelah proses cleaning dan penggabungan, dataset final memiliki **18.868 baris** dan **29 kolom**.

**Sumber:** Data publik dari Kaggle (Indonesia E-Commerce Sales & Shipping 2023–2025).

---

## 🛠️ Tools yang Digunakan

| Tahap | Tools |
|---|---|
| Data Cleaning & EDA | Python (pandas, numpy, matplotlib, seaborn) di Jupyter Notebook (VS Code) |
| Dashboard Interaktif | Tableau Public |
| Version Control | Git & GitHub |

---

## 🧹 Proses Data Cleaning

Proses cleaning dilakukan secara menyeluruh dengan pendekatan kontekstual (bukan asal hapus/isi), meliputi:

- **Missing values:** Diperiksa per kolom dan ditangani sesuai konteks bisnis. Contoh: kolom `Alasan Pembatalan` yang 86% kosong diisi label `"Tidak Dibatalkan"` karena memang hanya relevan untuk order yang batal — bukan data yang hilang.
- **Duplikat:** Dicek di level baris dan `order_id`, hasil akhir 0 duplikat.
- **Outlier:** Dianalisis secara kontekstual, bukan dihapus otomatis dengan IQR. Ditemukan bahwa nilai qty tinggi (hingga 256 unit) merepresentasikan transaksi grosir yang valid, bukan anomali.
- **Data quality flag:** Ditemukan 43 order berstatus "Selesai" dengan `Total Pembayaran = 0` menggunakan metode pembayaran normal — teridentifikasi sebagai anomali data dan diberi flag khusus (`data_quality_flag`) agar tidak mengganggu perhitungan revenue, namun tetap disimpan untuk transparansi.
- **Standarisasi teks:** Status pesanan yang mengandung teks dinamis (tanggal retur) disederhanakan menjadi kategori yang konsisten.

Seluruh proses dan reasoning cleaning terdokumentasi lengkap di [`notebooks/01_eda_analysis.ipynb`](notebooks/01_eda_analysis.ipynb).

---

## 📊 Insight Utama

### 1. Revenue sempat naik tajam, lalu melandai
Revenue bulanan naik signifikan hingga puncaknya di Q3 2024 (~Rp710 juta per kuartal), namun sejak akhir 2024 cenderung menurun dan berfluktuasi. Perlu investigasi lebih lanjut terkait faktor pendorong lonjakan tersebut agar dapat direplikasi.

### 2. Tiga kategori mendominasi hampir 40% revenue
Kategori **Seal/Baut/Roof**, **Celengan**, dan **Mangkok Sambal/Saus** adalah kontributor revenue terbesar, jauh di atas kategori lain.

### 3. Revenue terkonsentrasi di Pulau Jawa
5 provinsi teratas (Jawa Barat, Banten, DKI Jakarta, Jawa Tengah, Jawa Timur) mendominasi revenue. Provinsi luar Jawa masih under-penetrated — berpotensi menjadi target ekspansi.

### 4. COD paling populer, tapi nilai transaksinya justru terendah
55% order menggunakan COD, namun rata-rata nilai transaksinya paling rendah dibanding metode pembayaran digital lainnya — indikasi peluang mendorong migrasi ke metode digital.

### 5. Cancellation rate 13,64%, sebagian karena isu operasional
Dari seluruh order yang dibatalkan, sekitar 15% disebabkan oleh masalah operasional (pengiriman gagal, keterlambatan penjual) yang berpotensi diperbaiki langsung melalui evaluasi SLA logistik.

### 6. Segmen grosir kecil dalam jumlah, besar dalam kontribusi volume
Pembeli grosir (qty > 5 per order) hanya 6,4% dari total order, namun menyumbang 42% dari total unit terjual — segmen strategis untuk program retensi khusus.

---

## 📈 Dashboard Interaktif

Dashboard dibangun menggunakan Tableau Public, menampilkan KPI utama, trend revenue, performa kategori dan provinsi, serta perbandingan metode pembayaran — dilengkapi filter interaktif untuk eksplorasi data lebih lanjut.

**🔗 [Lihat Dashboard Live di Tableau Public](https://public.tableau.com/app/profile/khairan.ansari/viz/AnalisisPenjualanE-CommerceIndonesia23-25/Dashboard1)**

![Dashboard Preview](dashboard/Dashboard.png)

---

## 📁 Struktur Repository

```
├── README.md
├── dataset/                       # Data mentah asli (24 file bulanan)
├── Dataset_Tableau/                # Data hasil cleaning per bulan (sebelum merge)
├── Processed_Dataset/
│   ├── all_months_final.csv       # Data final: merged + flag + kolom turunan
│   └── all_months_final_tableau.csv  # Versi khusus untuk Tableau (delimiter fixed)
├── notebooks/
│   └── 01_eda_analysis.ipynb      # Seluruh proses cleaning, EDA, dan insight
├── dashboard/
│   └── Dashboard.png              # Screenshot dashboard Tableau
├── images/                         # Visualisasi hasil EDA
└── requirements.txt                # Daftar library yang digunakan
```

---

## 🚀 Cara Menjalankan Ulang Project Ini

```bash
# Clone repository
git clone https://github.com/khairandwieza/ecommerce-sales-analysis.git
cd ecommerce-sales-analysis

# Buat virtual environment
python -m venv venv
source venv/bin/activate  # Mac/Linux
# venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Buka notebook
jupyter notebook notebooks/01_eda_analysis.ipynb
```

---

## 📌 Rekomendasi Bisnis Ringkas

1. Investigasi pendorong lonjakan revenue Q3 2024 untuk direplikasi ke periode berikutnya.
2. Prioritaskan stok & promosi pada 3 kategori produk teratas.
3. Pertimbangkan insentif untuk mendorong migrasi pembeli COD ke metode pembayaran digital.
4. Evaluasi SLA logistik untuk mengurangi cancellation akibat faktor operasional.
5. Bangun program retensi khusus untuk segmen pembeli grosir.
6. Eksplorasi peluang ekspansi ke provinsi luar Jawa yang masih under-penetrated.

---

## 👤 Author

**Khairan Dwieza Ansari**
Data Analyst | Business Analyst | Business Intelligence
[LinkedIn](https://www.linkedin.com/in/khairan-dwieza-ansari/) • [Email](mailto:khairandwieza100@gmail.com)
