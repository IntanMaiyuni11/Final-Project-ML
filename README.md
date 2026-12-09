# Final-Project-ML

# Perbandingan K-Means dan Gaussian Mixture Model untuk Segmentasi Pelanggan E-Commerce Berbasis RFM

## 1. Deskripsi Proyek
Proyek ini bertujuan membandingkan algoritma K-Means dan Gaussian Mixture Model (GMM) dalam melakukan segmentasi pelanggan e-commerce berdasarkan model Recency, Frequency, dan Monetary (RFM).

Dataset yang digunakan adalah Online Retail dari UCI Machine Learning Repository.

## 2. Dataset
- Nama: Online Retail
- Sumber: UCI Machine Learning Repository
- URL: https://archive.ics.uci.edu/dataset/352/online+retail
- Format: Excel (.xlsx)

Unduh dataset dari tautan tersebut dan letakkan file Online Retail.xlsx pada folder data/.

## 3. Metode
- K-Means sebagai algoritma utama.
- Gaussian Mixture Model (GMM) sebagai algoritma pembanding.
- Fitur: Recency, Frequency, dan Monetary.
- Penentuan cluster: Elbow Method dan Silhouette Score.
- Evaluasi: Silhouette Score, Davies-Bouldin Index, dan Calinski-Harabasz Index.

## 4. Instalasi
Pastikan Python 3 telah terinstal.

Jalankan perintah:

```bash
pip install -r requirements.txt
```

## 5. Menjalankan Program
Jalankan program menggunakan:

```bash
python main.py
```

Alternatifnya, buka notebook.ipynb menggunakan Google Colab dan jalankan seluruh cell secara berurutan.

## 6. Reprodusibilitas
Eksperimen menggunakan random seed 42 untuk menjaga konsistensi hasil pengujian.

Parameter dan tahapan preprocessing mengikuti konfigurasi yang tercantum pada source code.

## 7. Anggota Kelompok
Tuliskan nama seluruh anggota kelompok di bagian ini.

## 8. Lisensi Dataset
Dataset berasal dari UCI Machine Learning Repository. Penggunaan dataset mengikuti ketentuan lisensi dan atribusi dari sumber aslinya.
