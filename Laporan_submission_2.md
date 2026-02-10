# Laporan Proyek Machine Learning - Afifa Nur Mila

## Project Overview

Pariwisata merupakan salah satu sektor penting dalam perekonomian Indonesia yang memiliki potensi besar untuk dikembangkan. Dengan keindahan alam yang beragam, kekayaan budaya, dan warisan sejarah yang unik, Indonesia memiliki daya tarik tinggi sebagai destinasi wisata. Namun, pada kenyataannya, jumlah kunjungan wisatawan mancanegara ke Indonesia masih tergolong rendah jika dibandingkan dengan negara tetangga seperti Thailand dan Malaysia. Sebagai contoh, meskipun Indonesia berhasil mencapai target 10 juta wisatawan asing pada tahun 2015, angka ini masih jauh di bawah jumlah kunjungan ke Thailand yang mencapai 29,8 juta di tahun yang sama [1].

Salah satu penyebab rendahnya minat wisatawan terhadap destinasi di Indonesia adalah kurangnya sistem informasi dan perencanaan perjalanan yang efisien. Sebelum melakukan perjalanan, seseorang biasanya perlu merencanakan berbagai aspek seperti lokasi yang akan dikunjungi, durasi, biaya, dan jarak tempuh. Tanpa perencanaan yang matang, wisatawan berisiko menghadapi ketidaknyamanan, seperti waktu perjalanan yang lebih lama dari perkiraan atau biaya yang tidak sesuai anggaran.

Proyek ini bertujuan untuk mengatasi permasalahan tersebut melalui pemanfaatan dataset Indonesia Tourism Destination. Dataset ini mencakup data tempat wisata dari lima kota besar di Indonesia (Jakarta, Yogyakarta, Semarang, Bandung, dan Surabaya), data pengguna, rating tempat wisata, dan rekomendasi wisata berdasarkan paket (waktu, biaya, dan rating). Dengan menggunakan pendekatan sistem rekomendasi berbasis data, proyek ini berupaya menyajikan solusi yang dapat membantu pengguna dalam merencanakan perjalanan wisata yang lebih efisien dan menyenangkan.

Sistem yang akan dibangun diharapkan dapat memberikan rekomendasi destinasi berdasarkan preferensi pengguna, serta jalur perjalanan yang cepat dan hemat biaya. Inovasi ini tidak hanya dapat meningkatkan pengalaman wisatawan domestik dan mancanegara, tetapi juga memberikan kontribusi nyata dalam pengembangan sektor pariwisata nasional.

**Referensi**

[1] UNWTO, Tourism Highlights 2016 Edition, World Tourism Organization, 2016.

[2] K. S. Simamora and A. K. Nasution, “The Effect of Tourism Information System on Tourists’ Satisfaction and Revisit Intention in Indonesia,” Journal of Business and Management, vol. 22, no. 6, pp. 1–7, 2020.

[3] M. Gunawan, S. Pratama, and A. Widodo, “Implementation of Recommender System for Tourism Destination using Content-Based Filtering,” International Journal of Computer Applications, vol. 178, no. 44, pp. 1–5, 2019.

## Business Understanding

Dalam era digital saat ini, pengguna membutuhkan platform yang tidak hanya menampilkan informasi wisata, tetapi juga mampu memberikan rekomendasi yang relevan dan bersifat personalisasi. Penggunaan sistem rekomendasi berbasis data dapat menjadi solusi untuk membantu wisatawan dalam merencanakan perjalanan dengan lebih efektif, efisien, dan menyenangkan.

Melalui pemanfaatan dataset Indonesia Tourism Destination, proyek ini bertujuan untuk memahami kebutuhan pengguna, menyusun strategi solusi berbasis data, dan memberikan rekomendasi tempat wisata yang optimal. Pendekatan ini diharapkan dapat meningkatkan pengalaman pengguna dan daya saing sektor pariwisata nasional.

### Problem Statements

1. Pernyataan Masalah 1: Wisatawan kesulitan menemukan destinasi wisata yang sesuai dengan preferensi pribadi seperti kategori tempat, harga tiket, dan kota tujuan.

2. Pernyataan Masalah 2: Tidak adanya sistem rekomendasi yang mampu menyarankan urutan kunjungan wisata yang efisien berdasarkan waktu, biaya, dan jarak tempuh.

3. Pernyataan Masalah 3: Data historis berupa rating pengguna belum dimanfaatkan secara optimal untuk meningkatkan kualitas rekomendasi destinasi wisata.

### Goals

Tujuan utama dari proyek ini adalah mengembangkan sistem berbasis data yang mampu memberikan rekomendasi wisata yang bersifat personal, efisien, dan relevan untuk wisatawan yang ingin menjelajahi kota-kota besar di Indonesia. Berikut adalah rincian tujuan yang dikaitkan langsung dengan pernyataan masalah:

- Mengembangkan sistem rekomendasi yang mampu menyarankan destinasi wisata berdasarkan atribut seperti kategori tempat wisata (alam, budaya, hiburan), kota tujuan, dan harga tiket agar pengguna mendapatkan saran destinasi yang sesuai dengan preferensi dan keterbatasan mereka.
- Menyusun itinerary atau rute perjalanan optimal yang mempertimbangkan faktor waktu kunjungan, biaya transportasi, dan jarak antar destinasi sehingga pengguna bisa menghemat waktu dan biaya selama liburan.
- Memanfaatkan data rating dari pengguna lain untuk memperkuat sistem rekomendasi melalui pendekatan collaborative filtering, sehingga sistem dapat merekomendasikan tempat yang terbukti disukai oleh pengguna dengan preferensi serupa.

  ### Solution statements

  Untuk mencapai tujuan-tujuan tersebut, pendekatan solusi dilakukan melalui beberapa tahapan sebagai berikut:

  1. Eksplorasi dan Praproses Data

  - Menggabungkan data dari empat file dalam dataset (tourism_with_id.csv, user.csv, tourism_rating.csv).
  - Melakukan pembersihan data, transformasi kolom, serta analisis eksploratif untuk memahami pola dan distribusi.

    2.Pengembangan Sistem Rekomendasi

  - Mengimplementasikan Content-Based Filtering untuk memberikan rekomendasi berdasarkan kesamaan fitur dengan tempat yang pernah disukai pengguna. Menggunakan teknik TF-IDF, cosine similarity, berdasarkan fitur deskriptif dari destinasi wisata.
  - Menggunakan Collaborative Filtering berbasis data rating pengguna untuk menghasilkan saran berdasarkan preferensi pengguna serupa. Model ini menggunakan pendekatan Matrix Factorization berbasis Neural Network untuk collaborative filtering. Tujuannya adalah mempelajari representasi (embedding) dari pengguna dan tempat wisata untuk memprediksi interaksi, seperti rating.

  3. Evaluasi dan Validasi Sistem

  - Menggunakan metrik evaluasi seperti RMSE dan Precision untuk sistem rekomendasi.

## Data Understanding

Dataset yang digunakan dalam proyek ini merupakan kumpulan data wisata Indonesia yang terdiri dari empat bagian utama, yaitu data pengguna, data tempat wisata, data interaksi pengguna, dan data paket wisata. Terdapat sebanyak 10.000 data interaksi pengguna dalam df_rating, yang berisi informasi mengenai rating yang diberikan pengguna terhadap tempat wisata tertentu. Dataset df_tourism mencakup 437 tempat wisata dengan informasi seperti nama tempat, deskripsi, kategori, kota, harga tiket, rating, dan koordinat geografis. Data pengguna pada df_user mencakup 300 entri yang mencakup ID pengguna, lokasi asal, dan usia. Sementara itu, df_package berisi 100 paket wisata yang terdiri dari gabungan beberapa tempat wisata di satu kota, meskipun tidak semua paket memiliki lima tempat wisata lengkap. Dataset ini sangat berguna untuk membangun sistem rekomendasi berbasis konten dan kolaboratif karena memuat informasi lengkap mengenai pengguna, tempat wisata, dan hubungan antar keduanya.

Dataset dapat diakses melalui repository berikut:
https://www.kaggle.com/datasets/aprabowo/indonesia-tourism-destination/data

Variabel-variabel pada Dataset Indonesia Tourism Destination adalah sebagai berikut:

1. Dataset tourism_with_id.csv
   Berisi informasi detail mengenai tempat wisata, dengan variabel sebagai berikut:

   - Place_Id : ID unik tempat wisata (digunakan untuk join dengan data rating).
   - Place_Name : Nama tempat wisata.
   - Description : Deskripsi tempat wisata.
   - Category : Kategori destinasi (alam, sejarah, dll).
   - City : Kota tempat wisata berada.
   - Price : Harga tiket masuk (dalam Rupiah).
   - Rating : Rata-rata rating tempat wisata.
   - Time_Minutes : Estimasi waktu kunjungan (sebagian besar data ini null).
   - Coordinate : Koordinat lokasi dalam bentuk teks.
   - Lat : Koordinat lintang tempat wisata.
   - Long : Koordinat bujur tempat wisata.
   - Unnamed: 11 : Kolom kosong (seluruh nilainya null, dapat dihapus).
   - Unnamed: 12 : Tidak teridentifikasi secara jelas, namun seluruh baris terisi (perlu ditinjau lebih lanjut).

2. user.csv
   Berisi data dummy pengguna, dengan variabel:

   - User_Id : ID unik pengguna.
   - Location : Lokasi/kota asal pengguna.
   - Age : Usia pengguna.

3. tourism_rating.csv
   Berisi interaksi pengguna dengan tempat wisata, dengan variabel:

   - User_Id : ID unik pengguna.
   - Place_Id : ID unik tempat wisata.
   - Place_Ratings : Nilai rating dari pengguna terhadap tempat wisata (skala 1–5).

4. package_tourism.csv
   Berisi rekomendasi kombinasi tempat wisata dalam satu paket, dengan variabel:
   - Package : ID unik untuk tiap paket.
   - City : Nama kota dari paket wisata.
   - Place_Tourism1–Place_Tourism5 : Nama-nama tempat wisata dalam satu paket (jumlah bisa berbeda antar baris, tergantung kelengkapan data).

Berdasarkan variabel yang dimiliki dari keempat dataset tersebut, selanjutnya hanya dipilih 3 dataset yang memiliki fitur-fitur relevan dengan analisis yang akan dilakukan, yaitu data tourism, user, dan rating.

### **Kondisi Data**

Berdasarkan eksplorasi data, dapat diketahui bahwa data memiliki missing value dan data duplikat, yang selanjutnya akan dibahas pada bagian data preparation.

### **Analisis Data Eksploratif**

Exploratory Data Analysis (EDA) adalah tahap awal dalam proses analisis data yang bertujuan untuk memahami struktur, pola, dan hubungan dalam data sebelum melakukan pemodelan.

#### **Eksplorasi Data pada Dataset Tourism**

**Visualisasi Perbandingan Jumlah Kategori Wisata**

![Kategori Wisata](image.png)

Berdasarkan grafik "Distribusi Kategori Destinasi Wisata", dapat diperoleh bahwa:

- Kategori Taman Hiburan merupakan destinasi wisata yang paling banyak ditemukan, dengan jumlah hampir mencapai 135 lokasi. Ini menunjukkan bahwa wisatawan atau pengelola cenderung lebih banyak memilih atau menyediakan taman hiburan dibanding jenis destinasi lainnya.

- Budaya dan Cagar Alam juga termasuk dalam kategori populer, masing-masing memiliki sekitar 115 dan 105 lokasi. Hal ini menunjukkan minat yang tinggi terhadap wisata berbasis budaya dan alam.

- Bahari memiliki jumlah yang lebih sedikit, sekitar 45 lokasi. Meskipun Indonesia dikenal sebagai negara maritim, destinasi wisata bahari tampaknya belum sebanyak jenis lainnya.

- Pusat Perbelanjaan dan Tempat Ibadah merupakan kategori dengan jumlah destinasi paling sedikit, masing-masing sekitar 20 lokasi. Ini mungkin disebabkan karena dua kategori ini tidak selalu diklasifikasikan sebagai tujuan wisata utama, atau lebih bersifat fungsional.

#### **Eksplorasi Data pada Dataset User**

**Visualisasi Distribusi Usia Pengunjung Wisata**

![Distribusi Usia User](image-1.png)

Berdasarkan grafik "Distribusi Usia Pengunjung Wisata", dapat dikeathui bahwa:

- Median Usia: Mayoritas pengguna memiliki usia di sekitar 25 tahun.
- Sebaran Utama: Setengah dari pengguna (50%) berusia antara 20 hingga 30 tahun.
- Mayoritas Rentang Usia: Sebagian besar pengguna (tidak termasuk outlier) berusia antara sekitar 18 hingga 40 tahun.
- Outliers: Terdapat beberapa pengguna yang usianya sangat tua (di atas 60 tahun), yang merupakan data outlier dibandingkan mayoritas pengguna.

#### **Eksplorasi Data pada Dataset Rating**

**Visualisasi Distribusi Tempat Wisata dengan jumlah Rating Terbanyak**

![Distribusi Rating](image-2.png)

Berdasarkan grafik "Distribusi Tempat Wisata dengan jumlah Rating Terbanyak", dapat diketahui bahwa:

- Grafik disusun secara menurun berdasarkan jumlah rating.

- Pantai Parangtritis berada di posisi teratas, menandakan bahwa tempat ini mendapatkan jumlah rating terbanyak di antara semua destinasi yang ditampilkan.

- Tempat-tempat lain seperti Gunung Lalakon, Gereja Perawan Maria Tak Berdosa Surabaya, dan Pantai Kesirat juga mendapatkan banyak rating, menunjukkan popularitas tinggi atau banyak dikunjungi dan direview oleh wisatawan.

## Data Preparation

Data preparation adalah proses mengubah data mentah menjadi format yang bersih dan siap digunakan untuk analisis atau pemodelan. Proses ini sangat penting karena kualitas data sangat memengaruhi hasil akhir.

### Cek Data Duplikat

Berdasarkan cek data duplikat yang sudah dilakukan pada setiap dataset, dapat diketahui bahwa:

- Dataset rating memiliki 79 data duplikat pada .
- Dataset tourism tidak memiliki data duplikat.
- Dataset user tidak memiliki data duplikat.

**Penanganan Data Duplikat**

Penanganan yang dilakukan untuk data duplikat dalam dataset rating yaitu, menghapus baris data duplikat tersebut, sehingga setelah dilakukan penanganan jumlah baris yang tersisa untuk dataset rating yaitu 9921 baris.

### Cek Missing Value

Berdasarkan pengecekan _missing value_ tersebut diperoleh bahwa terdapat _missning value_ pada dataset tourism yaitu variabel time_minutes sejumlah 232 dan variabel Unnamed: 11 sejumlah 437, pada dataset tourism.

**Penanganan Data Missing Value**

Penanganan data missing value yaitu dengan menghapus variabel tersebut, karena dalam analisis lebih lanjut variabel tersebut tidak digunakan, sehingga variabel time_minutes dan Unnamed: 11 dihapus dari dataframe.

Tahapan selanjutnya adalah data preparation untuk setiap model.

**Tahapan Data Preparation untuk Model Content Based Filtering**

Pada tahap ini dataset yang digunakan adalah dataset tourism untuk mengetahui destinasi wisata yang ada, dan dataset rating untuk mendapatkan rata-rata rating dari setiap destinasi wisata.

- Feature Selection
  Pemilihan fitur-fitur relevan dengan analisis, pada tahapan ini dilakukan penghapusan fitur-fitur yang kurang relevan dengan analisis, seperti fitur `Rating`,`Coordinate`,`Lat`,`Long`,`Unnamed: 12`, sehingga tersisa variabel `Place_Id`, `Place_Name`, `Description`, `Category`, `City`, dan `Price`
- Merge dataset
  Gabungkan dataset rating dengan dataset tourism, guna memperoleh informasi rata-rata rating dari setiap nama tempat wisata.

Sehingga, diperoleh data rekomendasi dengan variabel-variabelnya yaitu `Place_Id`, `Place_Ratings`, `Place_Name`, `Description`, `Category`, `City`, dan `Price`.

**Tahapan Data Preparation untuk Model Collaborative Filtering**

Dataset yang akan digunakan untuk pemodelan collborative Filtering yaitu dataset rating. Perlu dibuat dataset baru yang berisi variabel `User_ID`, `Place_ID`, dan `Place Ratings`, yang perlu dilakukan persiapan diantaranya:

1. Melakukan encoding variabel `User_ID`
2. Melakukan encoding variabel `Place_ID`
3. Melakukan mapping variabel `User_ID` dan `Place_ID` yang sudah dilakukan encoding ke dalam dataframe
4. Train test split data dengan proporsi 80% data train dan 20% data validation.

## Modeling

Tahap pengembangan model sistem rekomendasi ini bertujuan untuk menciptakan model yang mampu menyarankan destinasi wisata terbaik kepada pengguna. Rekomendasi didasarkan pada rating atau penilaian yang diberikan pengguna terhadap destinasi wisata yang sudah mereka kunjungi. Ada dua metode utama yang kami gunakan dalam pembangunan model ini:

1. **Content-based filtering**
   Sistem rekomendasi dengan pendekatan content-based filtering dengan memanfaatkan tags yang berisi deskripsi dan kategori sebagai representasi konten dari setiap destinasi wisata.
   - **Kelebihan** pendekatan ini berupa kemudahan implementasi dan personalisasi berdasarkan karakteristik tempat wisata tanpa bergantung pada data interaksi pengguna lain, sehingga cocok untuk pengguna baru.
   - **Kekurangannya** adalah hasil rekomendasi sangat bergantung pada kualitas dan kelengkapan tags yang tersedia, serta cenderung memberikan rekomendasi yang kurang bervariasi karena hanya fokus pada kemiripan konten, tanpa mempertimbangkan perilaku atau preferensi pengguna lain.
2. **Collaborative filtering**
   Sistem rekomendasi dengan pendekatan collaborative filtering bekerja berdasarkan pola interaksi dan preferensi pengguna lain yang memiliki kesamaan minat dengan pengguna target. Sistem mengumpulkan data rating atau penilaian yang diberikan pengguna terhadap destinasi wisata yang telah mereka kunjungi, lalu membangun sebuah matriks pengguna-item yang merepresentasikan hubungan ini. Dengan menggunakan teknik seperti user-based atau item-based collaborative filtering, sistem menghitung kesamaan antar pengguna atau antar destinasi berdasarkan pola rating tersebut. Rekomendasi diberikan dengan cara menyarankan destinasi yang disukai oleh pengguna lain yang memiliki pola preferensi mirip, namun belum dikunjungi oleh pengguna target.
   - **Kelebihan** pendekatan ini yaitu dalam menemukan rekomendasi yang mungkin tidak secara langsung terkait dengan konten destinasi, sehingga bisa memberikan variasi dan penemuan baru yang relevan.
   - **Kekurangan** pendekatan ini seperti kesulitan pada masalah cold-start untuk pengguna atau destinasi baru yang minim data rating, serta kebutuhan data yang cukup banyak agar sistem dapat bekerja secara optimal. Selain itu, collaborative filtering juga bisa mengalami masalah skalabilitas ketika jumlah pengguna dan destinasi sangat besar.

### Modelling dengan Content Based Filtering

Tahapan yang dilakukan untuk membuat sistem rekomendasi dengan pendekatan content based filtering yaitu:

1. Memilih fitur yang akan digunakan
   - Mengambil fitur penting: `Place_ID`, `Place_Name`, `Category`,
   - Menggabungkan `Description` dan `Category` menjadi satu kolom `Tags` untuk mewakili konten tiap tempat wisata.
2. Preprocessing Data
   Tujuan: Membersihkan teks agar representasi vektornya lebih akurat.

   Langkah yang dilakukan:

   - `.lower()`: Mengubah semua teks menjadi huruf kecil agar konsisten.

   - `stem.stem()`: Stemming mengubah kata ke bentuk dasarnya (contoh: “bermain” → “main”).

   - `stopword.remove()`: Menghapus kata-kata umum yang tidak memiliki makna penting (seperti “yang”, “di”, “dan”).

3. Vectorization dengan TF-IDF
   TF-IDF adalah teknik untuk mengubah teks menjadi representasi numerik yang bisa diproses oleh mesin.

   - TF (Term Frequency): Seberapa sering suatu kata muncul dalam dokumen.

   - IDF (Inverse Document Frequency): Seberapa unik kata tersebut dalam seluruh kumpulan dokumen.

   Intinya: TF-IDF memberikan bobot lebih tinggi pada kata-kata yang sering muncul dalam satu dokumen, tetapi jarang muncul di dokumen lain. Ini membantu fokus pada kata-kata penting yang membedakan antar item.

4. Menghitung Kemiripan: Cosine Similarity
   Cosine Similarity mengukur kemiripan antara dua vektor (dalam hal ini: dua tempat wisata) dengan menghitung sudut di antara mereka. Karena data hasil TF-IDF berupa vektor, cosine similarity sangat cocok digunakan untuk mengukur kemiripan antar teks.

5. Fungsi Rekomendasi
   Tujuan: Memberikan daftar tempat wisata yang paling mirip dengan tempat yang diberikan.

   Proses:

   - Mencari indeks tempat berdasarkan Place_Name.

   - Mengambil nilai cosine similarity untuk tempat tersebut.

   - Mengurutkan hasil berdasarkan skor kemiripan tertinggi.

   - Menampilkan 10 tempat teratas yang paling mirip.

**Kesimpulan**

Sistem rekomendasi dengan pendekatan content based filtering ini bekerja dengan cara:

- Membaca konten tiap tempat wisata (deskripsi dan kategori).

- Membersihkan dan mengubahnya menjadi angka menggunakan TF-IDF.

- Mengukur kemiripan antar tempat menggunakan cosine similarity.

- Mengembalikan daftar tempat yang paling mirip berdasarkan konten.

**Hasil Top 10 Rekomendasi untuk 'Kota Tua':**

### Top 10 Rekomendasi untuk 'Kota Tua'

| No. | Nama Tempat                        | Kategori | Similarity |
| --- | ---------------------------------- | -------- | ---------- |
| 1   | Museum Seni Rupa dan Kramik        | Budaya   | 0.2209     |
| 2   | Museum Bahari Jakarta              | Budaya   | 0.2205     |
| 3   | Museum Sonobudoyo Unit I           | Budaya   | 0.2101     |
| 4   | Museum Wayang                      | Budaya   | 0.1752     |
| 5   | Taman Ismail Marzuki               | Budaya   | 0.1732     |
| 6   | Museum Fatahillah                  | Budaya   | 0.1716     |
| 7   | Museum Taman Prasasti              | Budaya   | 0.1700     |
| 8   | Alun-alun Utara Keraton Yogyakarta | Budaya   | 0.1695     |
| 9   | De Mata Museum Jogja               | Budaya   | 0.1608     |
| 10  | Museum Nasional                    | Budaya   | 0.1544     |

Model memberikan 10 rekomendasi destinasi wisata yang paling mirip dengan 'Kota Tua', berdasarkan deskripsi dan kategori tempat.
Semua tempat yang direkomendasikan memiliki kategori 'Budaya', menunjukkan bahwa model berhasil menangkap konteks kesamaan tematik dengan 'Kota Tua', yaitu wisata budaya dan sejarah.
Nilai similarity (kemiripan) tertinggi adalah 0.2209, menunjukkan tingkat kesamaan konten yang cukup kuat, sementara nilai terendah dalam daftar adalah 0.1544.

### Modelling dengan Collaborative Filtering

Collaborative Filtering dengan RecommenderNet
Model `RecommenderNet` adalah implementasi berbasis neural network dari Collaborative Filtering yang disebut Neural Collaborative Filtering (NCF).
Tahapan yang dilakukan untuk membuat sistem rekomendasi dengan pendekatan collaborative filtering yaitu:

1.  Definisi Arsitektur Model
    Model rekomendasi menggunakan embedding layer, di mana user dan item (tempat wisata) direpresentasikan sebagai vektor berdimensi tetap.
2.  Inisialisasi dan Kompilasi Model

- Loss: BinaryCrossentropy() karena target berupa interaksi (1) atau tidak (0).
- Optimizer: Adam, efisien dalam optimasi bobot neural network.
- Metrik: RootMeanSquaredError bisa digunakan.

3. Pelatihan Model
4. Evaluasi dan Rekomendasi

**Kesimpulan**

Sistem rekomendasi dengan pendekatan collaborative filtering ini bekerja dengan cara:

- Mengidentifikasi tempat wisata yang pernah dikunjungi oleh user.

- Mengidentifikasi tempat wisata yang belum pernah dikunjungi oleh user yang dipilih.

- Melakukan prediksi rating untuk user yang dipilih pada tempat-tempat yang belum dikunjungi.

- Mengurutkan indeks hasil prediksi rating dari tertinggi ke terendah dan mengambil 10 indeks teratas.

Jadi, rekomendasi testing ini menunjukkan bagaimana model collaborative filtering bekerja dengan memberikan saran kepada user tertentu berdasarkan prediksinya terhadap preferensi user pada tempat-tempat yang belum pernah dikunjungi.

**Hasil Top 10 Rekomendasi**

### Top 10 Rekomendasi untuk Users 285

```
Showing recommendations for users: 285
===========================
Place with high ratings from user
--------------------------------
Dunia Fantasi
Hutan Pinus Pengger
Watu Goyang
Masjid Agung Trans Studio Bandung
Watu Gunung Ungaran
--------------------------------
Top 10 place recommendation
--------------------------------
Museum Tekstil
Taman Spathodea
Alive Museum Ancol
Kampung Wisata Taman Sari
Situs Warungboto
Sumur Gumuling
Desa Wisata Sungai Code Jogja Kota
Monumen Yogya Kembali
Bukit Bintang Yogyakarta
Keraton Surabaya
```

Berdasarkan output "Recommendation Testing" untuk user ID 142:

- Place with high ratings from user: Bagian ini menunjukkan 5 tempat wisata teratas yang diberi rating tinggi oleh pengguna dengan ID 142. Tempat-tempat ini adalah: Klenteng Jin De Yuan, Taman Ayodya, Desa Wisata Pulesari, Museum Geologi Bandung, dan Taman Flora Bratang Surabaya. Berdasarkan daftar ini, pengguna ini tampaknya memiliki minat yang bervariasi, mencakup tempat ibadah (Klenteng), taman/ruang hijau (Taman Ayodya, Taman Flora), desa wisata, dan museum.

- Top 10 place recommendation: Bagian ini menampilkan 10 tempat wisata yang direkomendasikan oleh model Collaborative Filtering kepada pengguna dengan ID 142, berdasarkan prediksinya terhadap preferensi pengguna ini pada tempat-tempat yang belum pernah ia kunjungi. Tempat-tempat ini adalah: Atlantis Water Adventure, Trans Studio Bandung, Taman Hutan Raya Ir. H. Djuanda, Dago Dreampark, Alun-Alun Kota Bandung, Stone Garden Citatah, Bukit Moko, Gua Belanda, Lawangwangi Creative Space, dan Curug Tilu Leuwi Opat.

## Evaluation

Evaluasi metrik untuk Content-Based Learning dan Collaborative Learning yaitu:

1. Evaluasi untuk model content based filtering dengan menggunakan Precision@k, yaitu seberapa banyak rekomendasi yang benar-benar relevan dari total k item yang direkomendasikan.
2. Evaluasi model collaborative filtering dengan Root Mean Squared Error (RMSE) digunakan untuk mengukur seberapa jauh prediksi sistem dari nilai aktual (rating yang sebenarnya diberikan oleh pengguna).

### Evaluasi Model Content Based Filtering

Precision@k adalah metrik evaluasi yang mengukur proporsi item relevan dari total k item yang direkomendasikan oleh model. Ini mengukur seberapa “bersih” rekomendasi yang diberikan, fokus pada kualitas rekomendasi di urutan teratas (top-k).

**Formula**

$$
\text{Precision@k} = \frac{\text{Jumlah item relevan di top-k rekomendasi}}{k}
$$

Keterangan:

- **k**: Jumlah item teratas yang direkomendasikan (misalnya 5, 10, atau 20).
- **Jumlah item relevan di top-k**: Banyaknya item yang relevan dengan pengguna di antara k item rekomendasi teratas.

**Cara Kerja Precision@k dalam Content-Based Filtering**

- Content-Based Filtering menghasilkan daftar rekomendasi untuk setiap pengguna berdasarkan kemiripan konten item dengan preferensi pengguna (misalnya, fitur produk, genre film, atribut item).

- Dari daftar rekomendasi, kita ambil top-k item teratas (biasanya yang paling mirip atau yang dinilai paling relevan oleh model).

- Kemudian kita cek berapa banyak dari k item tersebut yang sebenarnya relevan bagi pengguna. Relevansi bisa ditentukan berdasarkan data ground truth, misalnya item yang memang dipilih/dibeli/diberi rating positif oleh pengguna.

- Precision@k dihitung sebagai perbandingan jumlah item relevan di top-k dengan k itu sendiri.

**Hasil Evaluasi**

```
Evaluating recommendations for 'Kota Tua' (Category: 'Budaya') based on relevant items in the same category.
Recommended items (10): ['Museum Seni Rupa dan Kramik', 'Museum Bahari Jakarta', 'Museum Sonobudoyo Unit I', 'Museum Wayang', 'Taman Ismail Marzuki', 'Museum Fatahillah', 'Museum Taman Prasasti', 'Alun-alun Utara Keraton Yogyakarta', 'De Mata Museum Jogja', 'Museum Nasional']
Relevant items in same category (116): ['Monumen Nasional', 'Jembatan Kota Intan', 'Museum Fatahillah', 'Museum Bank Indonesia', 'Museum Taman Prasasti', 'Museum Wayang', 'Museum Nasional', 'Setu Babakan', 'Istana Negara Republik Indonesia', 'Museum Macan (Modern and Contemporary Art in Nusantara)', 'Galeri Nasional Indonesia', 'Museum Bahari Jakarta', 'Museum Seni Rupa dan Kramik', 'Monumen Selamat Datang', 'Taman Ismail Marzuki', 'Galeri Indonesia Kaya', 'Museum Joang 45', 'Kampung Cina', 'Rumah Sipitung', 'Museum Sumpah Pemuda', 'Museum Tekstil', 'Tugu Proklamasi', 'Museum Kebangkitan Nasional', 'Museum Sasmita Loka Ahmad Yani', 'Museum Basoeki Abdullah', 'Museum Layang-layang', 'Freedom Library', 'Perpustakaan Nasional', 'Museum Perangko', 'Museum Tengah Kebun', 'Museum Satria Mandala', 'Keraton Yogyakarta', 'Museum Benteng Vredeburg Yogyakarta', 'De Mata Museum Jogja', 'Monumen Yogya Kembali', 'Kampung Wisata Kadipaten', 'Taman Budaya Yogyakarta', 'Kampung Wisata Sosro Menduran', 'Monumen Batik Yogyakarta', 'Tebing Breksi', 'Candi Donotirto', 'Bangsal Pagelaran', 'Gedung Agung Yogyakarta', 'Monumen Sanapati', 'Museum Sonobudoyo Unit I', 'Lava Bantal', 'Bukit Panguk Kediwung', 'Candi Prambanan', 'Watu Goyang', 'Kampung Wisata Rejowinangun', 'Kauman Pakualaman Yogyakarta', 'Alun-alun Utara Keraton Yogyakarta', 'Bentara Budaya Yogyakarta (BBY)', 'Wisata Kraton Jogja', 'Kampung Wisata Dipowinatan', 'Candi Borobudur', 'Candi Ijo', 'Museum Ullen Sentalu', 'Museum Gunung Merapi', 'Candi Ratu Boko', 'Candi Sewu', 'Jalan Braga', 'Gedung Sate', 'Museum Geologi Bandung', 'Museum Konferensi Asia Afrika', 'Museum Sri Baduga', 'Amazing Art World', 'Kampung Korea Bandung', 'Museum Barli', 'Monumen Bandung Lautan Api', 'Museum Gedung Sate', 'Monumen Perjuangan Rakyat Jawa Barat', 'Museum Pos Indonesia', 'Museum Mandala Wangsit Siliwangi', 'Taman Budaya Jawa Barat', 'Taman Sejarah Bandung', 'Roemah Seni Sarasvati', 'Museum Pendidikan Nasional', 'Taman Film', 'Museum Nike Ardilla', 'Saung Angklung Mang Udjo', 'Bandros City Tour', 'Kyotoku Floating Market', 'Candi Gedong Songo', 'Lawang Sewu', 'Sam Poo Kong Temple', 'Kampoeng Djadhoel Semarang', 'Pura Giri Natha', 'Old City 3D Trick Art Museum', 'Semarang Contemporary Art Gallery', 'Monumen Palagan Ambarawa', 'Benteng Pendem', 'Museum Kereta Ambarawa', 'Kota Lama Semarang', 'Semarang Chinatown', 'Tugu Muda Semarang', 'Kampung Tematik Jawi', 'Kampung Batik Gedong Semarang', 'Monumen Kapal Selam', 'Rumah Batik', 'Museum TNI AL Loka Jala Crana', 'Jembatan Merah', 'Museum De Javasche Bank', 'Keraton Surabaya', 'Klenteng Sanggar Agung', 'Museum Sepuluh Nopember Kota Surabaya', 'Monumen Tugu Pahlawan', 'Surabaya Museum (Gedung Siola)', 'Museum Kesehatan Dr. Adhyatma', 'Monumen Jalesveva Jayamahe', 'Patung Sura dan Buaya', 'Balai Kota Surabaya', 'Patung Buddha Empat Rupa', 'Monumen Bambu Runcing Surabaya', 'House of Sampoerna', 'Museum Mpu Tantular']
--------------------------------
Precision@10: 1.0000
```

Sistem rekomendasi memberikan 10 tempat wisata yang disarankan untuk pengguna yang tertarik dengan ‘Kota Tua’ — sebuah tempat dalam kategori Budaya.

Dari 10 rekomendasi yang diberikan, semuanya memang termasuk item yang relevan dalam kategori budaya.

Precision@10 : 1 berarti akurasi rekomendasi sangat tinggi — 100% dari rekomendasi adalah tempat budaya, sesuai minat pengguna pada “Kota Tua”.

### Evaluasi Model Collaborative Filtering

Root Mean Squared Error (RMSE) adalah metrik evaluasi yang digunakan untuk mengukur rata-rata kesalahan kuadrat antara rating yang diprediksi oleh sistem dengan rating aktual dari pengguna.

Metrik ini sering digunakan pada collaborative filtering untuk mengetahui seberapa baik model memprediksi preferensi pengguna berdasarkan interaksi pengguna lain.

**Formula**

$$
RMSE = \sqrt{\frac{1}{N} \sum_{i=1}^{N} (\hat{r}_i - r_i)^2}
$$

**Keterangan:**

```
- N: Jumlah total prediksi yang dibandingkan.
- r̂ᵢ: Rating yang diprediksi oleh model untuk item ke-i.
- rᵢ: Rating aktual yang diberikan oleh pengguna.
- (r̂ᵢ - rᵢ)²: Selisih kuadrat antara prediksi dan aktual.
```

**Cara Kerja RMSE dalam Collaborative Filtering**

- Model collaborative filtering memprediksi rating pengguna untuk item yang belum diberi rating

- Kita bandingkan prediksi rating dari model dengan rating aktual yang ada di data validasi/test.

- Hitung selisih kuadrat antara prediksi dan aktual untuk tiap instance.

- Ambil rata-rata selisih kuadrat, lalu akar kuadratkan hasilnya.

**Hasil Evaluasi**

```
final_val_rmse = history.history['val_root_mean_squared_error'][-1]
print("Final Validation RMSE:", final_val_rmse)

Output:
Final Validation RMSE: 0.37140268087387085
```

Nilai RMSE sebesar 0.37 berarti model rekomendasi memiliki rata-rata kesalahan prediksi rating atau preferensi pengguna sekitar 0.37. Ini menunjukkan tingkat akurasi model dalam memperkirakan preferensi pengguna berdasarkan data validasi. Nilai RMSE yang lebih kecil menandakan rekomendasi yang lebih tepat.

## Kesimpulan

Dengan demikian, dapat disimpulkan bahwa sistem rekomendasi yang dibangun telah mampu memberikan rekomendasi yang relevan baik melalui pendekatan content-based filtering maupun collaborative filtering:

1. Content-Based Filtering memberikan rekomendasi berdasarkan kemiripan konten, seperti kategori tempat wisata. Pendekatan ini tidak memerlukan data rating dari pengguna, sehingga dapat tetap berfungsi meskipun informasi preferensi pengguna terbatas.

2. Collaborative Filtering memanfaatkan interaksi pengguna, seperti rating atau penilaian, untuk menemukan pola preferensi antar pengguna dan memberikan rekomendasi berdasarkan kesamaan tersebut. Pendekatan ini umumnya lebih akurat ketika data pengguna dan rating yang tersedia cukup banyak.
