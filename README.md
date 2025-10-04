#                                  Disney Plus Analysis 🎬📊

**Latar Belakang**
Proyek ini dibuat sebagai bagian dari eksplorasi analisis data platform streaming untuk memahami bagaimana perusahaan OTT seperti Disney+ mengelola katalog konten mereka. 

Proyek ini menganalisis dataset Disney+ Titles yang diperoleh dari dataset Kaggle yang berisi informasi mengenai film dan TV show di platform tersebut. Analisis dilakukan menggunakan Python (Jupyter Notebook) dengan fokus pada eksplorasi data (EDA), visualisasi, serta pembuatan insight terkait konten yang tersedia.

Tujuan dari proyek ini adalah:
    - Memahami distribusi film & TV show di Disney+.
    - Menganalisis pola konten berdasarkan rating, genre (category), negara, sutradara, dan pemeran utama.
    - Membuat visualisasi yang mudah dipahami untuk menampilkan insight.

## 📌 Project Overview
- Data cleaning & preprocessing
- Exploratory Data Analysis (EDA)
- Visualization of trends in:
  - Country distribution
  - Content category (Movie/TV Show)
  - Rating
  - Director & Cast
- WordCloud for text-based insights

## 🛠️ Tools & Libraries
Project ini menggunakan:
- Python 3.12
- Library utama:
    - numpy
    - pandas
    - matplotlib
    - seaborn
    - wordcloud

## 📂 Project Structure
Disney_Plus_Analysis/
│── data/
│   └── disney_plus_titles.csv    # Dataset utama
│
├── main.ipynb                    # Notebook analisis utama
├── README.md                     # Dokumentasi proyek
└── .gitignore                    # File gitignore untuk exclude .venv, output, dll

## 📊 Dataset

- Sumber: Dataset berasal dari Disney+ Titles on Kaggle
- Jumlah entri: ~1450 baris
- Fitur utama:
    - show_id : ID unik untuk setiap tayangan
    - type : Jenis tayangan (Movie / TV Show)
    - title : Judul tayangan
    - director : Nama sutradara (jika ada)
    - cast : Daftar pemeran utama
    - country : Negara produksi
    - date_added : Tanggal tayangan ditambahkan ke Disney+
    - release_year : Tahun rilis
    - rating : Rating tayangan (TV-G, PG, TV-14, dll.)
    - duration : Lama durasi film atau jumlah season (untuk TV Show)
    - listed_in : Genre/kategori konten
    - description : Deskripsi singkat konten
    - year_added : tahun konten masuk ke Disney+
    - month_added : bulan konten masuk ke Disney+
    - day_added : tanggal (hari) konten ditambahka

## 📈 Analisis & Visualisasi

Analisis dilakukan melalui beberapa tahap:
1. Eksplorasi Data Awal (EDA)
    - Mengecek missing values
    - Memahami distribusi data
2. Visualisasi Utama
    - Distribusi Movie vs TV Show
    - Jumlah tayangan berdasarkan rating
    - Negara dengan jumlah tayangan terbanyak
    - Sutradara & pemeran yang paling sering muncul
    - WordCloud untuk category dan country
3. Insight
    - Sebagian besar konten Disney+ didominasi oleh Movie.
    - Rating terbanyak berada di TV-G dan TV-PG → menegaskan target utama Disney adalah keluarga dan anak-anak. Dominasi konten dengan rating ramah anak ini selaras dengan positioning Disney+ sebagai platform hiburan keluarga. Hal ini sekaligus menjadi diferensiasi utama Disney+ dibandingkan kompetitornya (misalnya Netflix atau HBO Max) yang memiliki lebih banyak konten dewasa.
    - Produksi terbesar berasal dari United States, diikuti oleh Kanada dan UK.
    - Beberapa aktor dan sutradara sering muncul berulang kali dalam katalog Disney+.

## 📷 Contoh Visualisasi
Beberapa output visualisasi dari analisis ini:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)

## 📊 Distribusi Rating berdasarkan Type
![alt text](image-3.png)
![alt text](image-4.png)

## 🌍 WordCloud Negara Produksi
![alt text](image-5.png)

## WordCloud Cast in the show
![alt text](image-6.png)

## WordCloud Director
![alt text](image-7.png)

## WordCloud Category of the show 
![alt text](image-8.png)

Notebook selesai~