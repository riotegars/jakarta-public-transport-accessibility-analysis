# Jakarta Public Transport Accessibility Analysis

Analisis kesenjangan akses transportasi publik di DKI Jakarta menggunakan Python dan Power BI untuk mengevaluasi kesesuaian antara kebutuhan mobilitas penduduk dan ketersediaan infrastruktur transportasi publik.

## 📌 Latar Belakang

Transportasi publik merupakan komponen penting dalam mendukung mobilitas masyarakat perkotaan. Namun, distribusi infrastruktur transportasi publik tidak selalu sebanding dengan kebutuhan mobilitas penduduk di setiap wilayah.

Proyek ini bertujuan untuk mengidentifikasi kecamatan yang memiliki tingkat kebutuhan transportasi tinggi namun belum didukung oleh ketersediaan infrastruktur transportasi publik yang memadai.

## 🎯 Pertanyaan Analisis

**Apakah distribusi infrastruktur transportasi publik di Jakarta sudah sebanding dengan kebutuhan mobilitas penduduk?**

## 📊 Dataset

Dataset yang digunakan berasal dari Open Data Jakarta dan sumber data transportasi publik terkait:

- Kepadatan Penduduk DKI Jakarta
- Rasio Panjang Jalan
- Batas Wilayah
- Luas Wilayah DKI Jakarta
- Halte TransJakarta
- Stasiun MRT Jakarta
- Stasiun KRL Commuter Line
- Stasiun LRT
- Batas Administrasi Kecamatan DKI Jakarta (GeoJSON)

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- GeoPandas
- Matplotlib
- Power BI
- Git
- GitHub

## 🔄 Metodologi

### 1. Data Cleaning
- Membersihkan missing values
- Standarisasi nama kecamatan
- Menghapus data duplikat
- Memvalidasi konsistensi data antar dataset

### 2. Data Integration
Menggabungkan data:
- Kepadatan penduduk
- Luas wilayah
- Halte TransJakarta
- MRT
- KRL
- LRT

ke dalam satu master dataset berbasis kecamatan.

### 3. Feature Engineering

Membuat indikator:

#### Demand Score
Menggambarkan tingkat kebutuhan transportasi berdasarkan:
- Jumlah penduduk
- Kepadatan penduduk

#### Supply Score
Menggambarkan tingkat ketersediaan transportasi berdasarkan:
- Jumlah halte TransJakarta
- Jumlah stasiun MRT
- Jumlah stasiun KRL
- Jumlah stasiun LRT

#### Gap Score

Gap Score dihitung sebagai:

Gap Score = Demand Score - Supply Score

Semakin tinggi nilai Gap Score, semakin besar potensi kesenjangan akses transportasi publik.

## 📈 Dashboard

### Dashboard Overview

![Dashboard](dashboard/dashboard.jpg)

Dashboard dibangun menggunakan Power BI untuk memvisualisasikan:

- Sebaran kesenjangan akses transportasi publik
- Kecamatan dengan Gap Score tertinggi
- Kecamatan dengan Supply Score tertinggi
- Hubungan antara kebutuhan dan ketersediaan transportasi publik

## 🗺️ Visualisasi Spasial

Analisis spasial dilakukan menggunakan GeoPandas untuk menampilkan distribusi Gap Score pada 44 kecamatan di DKI Jakarta.

## 🔍 Hasil Analisis

### Temuan Utama

- Johar Baru memiliki Gap Score tertinggi.
- Setiabudi dan Tanah Abang memiliki tingkat ketersediaan transportasi publik tertinggi.
- Beberapa wilayah Jakarta Utara dan Jakarta Timur menunjukkan kebutuhan mobilitas tinggi namun belum diimbangi oleh ketersediaan transportasi publik yang memadai.
- Distribusi transportasi publik di Jakarta belum sepenuhnya sebanding dengan kebutuhan mobilitas penduduk.

## 💡 Rekomendasi

- Memprioritaskan pengembangan transportasi publik pada kecamatan dengan Gap Score tinggi.
- Meningkatkan pemerataan akses transportasi publik antar wilayah.
- Menggunakan pendekatan berbasis data dalam perencanaan pembangunan transportasi.
- Melakukan evaluasi berkala terhadap distribusi infrastruktur transportasi publik.

## 📂 Struktur Repository

```text
jakarta-public-transport-accessibility-analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_analysis.ipynb
│   └── 04_visualization.ipynb
│
├── dashboard/
│   ├── transport_dashboard.pbix
│   └── dashboard.png
│
├── images/
│
├── README.md
│
└── requirements.txt
```

## 👨‍💻 Author

**Rio Tegar Syahutra**
