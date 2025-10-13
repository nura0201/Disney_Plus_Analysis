##                                  Disney Plus Analysis 🎬📊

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
- Visualization of trends :
  - Distribution of Disney Content Type (Movie/TV Show)
  - Distribution of Disney Ratings
  - Relation between Type and Rating
- WordCloud for text-based insights

## 🛠️ Tools & Libraries
Project ini menggunakan:
- Python 3.12.10
- Library utama:
    - numpy
    - pandas
    - matplotlib
    - seaborn
    - wordcloud

## 📂 Project Structure
Disney_Plus_Analysis
- data
    - Disney_plus_titles.csv    # Dataset utama
- main.ipynb                    # Notebook analisis utama
- README.md                     # Dokumentasi proyek
- .gitignore                    # File gitignore untuk exclude .venv, output, dll
- output                        # Visualisasi 

## 📊 Dataset

- Sumber: [Disney+ Titles on Kaggle] (https://www.kaggle.com/datasets/shivamb/disney-movies-and-tv-shows)
- Fitur utama:
    - show_id : ID unik untuk setiap tayangan
    - type : Jenis tayangan (Movie / TV Show)
    - title : Judul tayangan
    - director : Nama sutradara (jika ada)
    - cast : Daftar pemeran utama
    - country : Negara produksi
    - date_added : Tanggal tayangan ditambahkan ke Disney+
    - release_year : Tahun rilis
    - rating : Rating tayangan (G, PG, PG-13, TV-14, TV-G, TV-PG, TV-Y, TV-Y7, TV-Y7-FV, nan.)
    - duration : Lama durasi film atau jumlah season (untuk TV Show)
    - listed_in : Genre/kategori konten
    - description : Deskripsi singkat konten

## 📈 Analisis & Visualisasi

Analisis dilakukan melalui beberapa tahap:
1. Eksplorasi Data Awal (EDA)
    - Mengecek missing values
    - Memahami distribusi data
2. Visualisasi Utama
    - Distribusi jenis konten (Movie vs TV Show)
    - Distribusi rating konten
    - Negara dengan jumlah tayangan terbanyak
    - Hubungan antara jenis konten dan rating
    - Negara produksi teratas
    - Distribusi tahun rilis
    - Sutradara & pemeran yang paling sering muncul
    - Genre (Listed_in) paling populer
3. Insight
    - Sebagian besar konten Disney+ didominasi oleh Movie.
    - Rating terbanyak berada di TV-G dan TV-PG → menegaskan target utama Disney adalah keluarga dan anak-anak. Dominasi konten dengan rating ramah anak ini selaras dengan positioning Disney+ sebagai platform hiburan keluarga. Hal ini sekaligus menjadi diferensiasi utama Disney+ dibandingkan kompetitornya (misalnya Netflix atau HBO Max) yang memiliki lebih banyak konten dewasa.
    - Produksi terbesar berasal dari United States dan UK, diikuti, Australia, serta beberapa negara Eropa lainnya.
    - Beberapa aktor dan sutradara sering muncul berulang kali dalam katalog Disney+.
    - Genre yang paling dominan di Disney+ adalah Animation, Adventure, Family, dan Comedy, yang menggambarkan fokus platform terhadap konten ramah keluarga dan bernuansa petualangan, sesuai dengan citra Disney+ sebagai penyedia hiburan keluarga dan anak-anak.

## 📷 Contoh Visualisasi
Beberapa output visualisasi dari analisis ini:

![alt text](image.png)
Gambar 1: Distribusi konten Movie vs TV Show di Disney+ menunjukkan dominasi film dibanding serial.

![alt text](image-1.png)
Gambar 2. Rating TV-G dan TV-PG paling banyak ditemukan, menandakan target utama Disney+ adalah keluarga dan anak-anak.

![alt text](image-2.png)
Gambar 3. Distribusi rating berdasarkan jenis tayangan menunjukkan bahwa sebagian besar Movie di Disney+ berada pada kategori ramah keluarga (G, PG, TV-G), mencerminkan fokus platform terhadap konten anak dan keluarga. Sementara itu, TV Show menampilkan variasi rating lebih luas, terutama pada kategori TV-Y7 dan TV-14, yang menandakan perluasan target audiens ke remaja.


## 📊 Distribusi Rating berdasarkan Type
Beberapa output visualisasi dengan Pie-Chart
![alt text](image-3.png)
Gambar 4. Mayoritas konten di Disney+ merupakan Movie (sekitar 73%), sedangkan TV Show hanya mencakup 27% dari total katalog. Hal ini menegaskan fokus utama Disney+ pada film keluarga dan animasi sebagai identitas platformnya.

![alt text](image-4.png)
Gambar 5. Mayoritas konten di Disney+ memiliki rating TV-G (21,9%), TV-PG (20,8%), dan G (17,4%), yang menunjukkan bahwa platform ini berfokus pada konten ramah keluarga. Sementara rating remaja dan dewasa seperti PG-13 dan TV-14 hanya mencakup sebagian kecil dari katalog.

## 🌍 WordCloud Negara Produksi
![alt text](image-5.png)
Gambar 6. WordCloud negara produksi menunjukkan dominasi konten yang berasal dari United States dan United Kingdom, diikuti oleh Canada, Australia, serta beberapa negara Eropa lainnya.

## WordCloud Cast in the show
![alt text](image-6.png)
Gambar 7. WordCloud pemeran menampilkan nama-nama aktor yang paling sering muncul di katalog Disney+, seperti James, John, Robert, dan Michael, menandakan adanya aktor yang berperan di banyak judul.

## WordCloud Director
![alt text](image-7.png)
Gambar 8. WordCloud sutradara memperlihatkan bahwa beberapa nama seperti David, John, Robert, dan Mark paling dominan, mencerminkan kontribusi besar mereka dalam berbagai produksi Disney+.

## WordCloud Category of the show 
![alt text](image-8.png)
Gambar 9. WordCloud kategori menunjukkan bahwa genre seperti Family, Comedy, Adventure, dan Animation mendominasi, menegaskan karakteristik utama Disney+ sebagai platform hiburan keluarga.

## 🔍 Key Findings
- 72,6% konten Disney+ merupakan film, bukan TV show.
- 86,8% konten memiliki rating ramah anak (TV-G & TV-PG).
- Top 3 negara produksi: US, UK, Canada.
- Dominasi genre: Animation, Adventure, Family, Comedy.

## 🚀 Next Steps
- Menganalisis tren penambahan konten dari tahun ke tahun.
- Membandingkan katalog Disney+ dengan platform lain (Netflix, Amazon Prime).
- Membuat dashboard interaktif menggunakan Streamlit atau Power BI.

Notebook selesai~