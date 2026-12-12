<p align="center">
  <img src="assets/cover.png" alt="Siapa yang Mau Bayar Spotify Premium?" width="100%">
</p>

<h1 align="center">Siapa yang Mau Bayar Spotify Premium?</h1>

<p align="center">
  Segmentasi pendengar dengan <b>K-Means</b> dan prediksi minat upgrade Premium dengan <b>Random Forest</b> dan <b>XGBoost</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Clustering-K--Means-1DB954" alt="K-Means">
  <img src="https://img.shields.io/badge/Klasifikasi-Random%20Forest-2E7D32" alt="Random Forest">
  <img src="https://img.shields.io/badge/Klasifikasi-XGBoost-EB5E28" alt="XGBoost">
  <a href="https://www.kaggle.com/datasets/meeraajayakumar/spotify-user-behavior-dataset"><img src="https://img.shields.io/badge/Dataset-Kaggle-20BEFF?logo=kaggle&logoColor=white" alt="Dataset Kaggle"></a>
</p>

<p align="center">
  📄 <a href="https://www.linkedin.com/pulse/siapa-yang-mau-bayar-spotify-premium-segmentasi-dan-prediksi-mulyana-foofc"><b>Baca artikelnya di LinkedIn</b></a>
</p>

---

## Ringkasan

Layanan musik freemium perlu tahu pengguna gratis mana yang paling mungkin beralih ke Premium, supaya promosi tidak disebar rata ke semua orang. Project ini menjawab dua pertanyaan:

1. **Tipe pendengar apa saja** yang ada di Spotify? → segmentasi dengan K-Means
2. **Siapa pengguna gratis yang berminat Premium?** → klasifikasi dengan Random Forest dan XGBoost

Hasil keduanya digabung menjadi rekomendasi: segmen mana yang diprioritaskan dan paket apa yang ditawarkan.

> **Temuan utama:** segmen **Podcast & Multi-Device** paling siap upgrade, dengan **63,8%** pengguna gratisnya berminat dan condong ke paket **Duo/Family**. Model XGBoost mencapai **ROC-AUC 0,729 ± 0,038**.

## Dataset

| | |
|---|---|
| Sumber | [Spotify User Behavior Dataset](https://www.kaggle.com/datasets/meeraajayakumar/spotify-user-behavior-dataset) (Kaggle, meeraajayakumar) |
| Ukuran | 520 responden survei, 20 atribut (519 setelah 1 duplikat dihapus) |
| Target | Minat berlangganan Premium: 186 berminat, 334 tidak |
| Atribut | usia, gender, lama pemakaian, paket, perangkat, genre, waktu dan suasana hati saat mendengarkan, cara menemukan musik, rating rekomendasi, kebiasaan podcast |

## Metode (CRISP-DM)

| Fase | Yang dikerjakan |
|---|---|
| 1. Business Understanding | Merumuskan masalah dan ukuran sukses: segmen yang bisa ditindaklanjuti, model yang mengalahkan baseline menurut ROC-AUC dan recall |
| 2. Data Understanding | Eksplorasi data: menemukan duplikat, usia timpang ke 20–35 tahun, dan kebocoran target pada atribut paket yang diminati |
| 3. Data Preparation | Hapus duplikat, buang atribut bocor, gabung kategori langka, multi-hot, ordinal dan one-hot encoding hingga 58 fitur |
| 4. Modeling | K-Means (k-means++, k = 2–10) pada 31 fitur perilaku; Random Forest dan XGBoost untuk 423 pengguna gratis (split berstrata 75:25, grid search 5-fold CV) |
| 5. Evaluation | Accuracy, precision, recall, F1, ROC-AUC pada data uji, diperkuat 5-fold CV diulang 3 kali |
| 6. Deployment | Skor peluang upgrade digabung dengan segmen menjadi daftar prioritas promosi |

## Hasil

### Segmentasi pendengar (k = 3, silhouette 0,108)

| Segmen | Jumlah | Minat Premium (semua) | Minat (pengguna gratis) | Paket yang disukai |
|---|---:|---:|---:|---|
| S0 · Santai Malam | 244 | 22,1% | 17,7% | Student, Individual |
| S1 · Aktif Serba-Aktivitas | 144 | 34,0% | 19,7% | Student, Individual |
| S2 · Podcast & Multi-Device | 131 | **63,4%** | **63,8%** | Duo (53%), Family |

Silhouette yang rendah berarti segmen sebaiknya dibaca sebagai kecenderungan perilaku, bukan kelompok yang terpisah tegas.

### Prediksi minat upgrade (data uji: 107 pengguna gratis, 29 berminat)

| Model | Accuracy | Recall | ROC-AUC (uji) | ROC-AUC (CV 3×5) |
|---|---:|---:|---:|---:|
| Tebakan mayoritas | 0,729 | 0,000 | 0,500 | – |
| Regresi logistik | 0,682 | 0,586 | 0,681 | 0,657 ± 0,058 |
| Random Forest | 0,794 | 0,345 | 0,725 | 0,711 ± 0,046 |
| **XGBoost (terpilih)** | 0,720 | 0,517 | **0,729** | **0,729 ± 0,038** |

XGBoost dipilih karena ROC-AUC-nya tertinggi dan paling stabil. Model ini menemukan 15 dari 29 pengguna berminat, sedangkan Random Forest hanya 10. Faktor paling berpengaruh: pemakaian smartphone (pengguna smartphone justru kurang berminat), mendengarkan saat sedih, dan lama memakai Spotify. Hubungan ini korelasional, bukan sebab-akibat.

### Rekomendasi

| Segmen | Pengguna gratis dengan skor ≥ 0,5 | Strategi |
|---|---:|---|
| S2 · Podcast & Multi-Device | 74 dari 80 | Sasaran utama promosi, uji coba paket Duo/Family |
| S1 · Aktif Serba-Aktivitas | 20 dari 117 | Promosi selektif ke pengguna berskor tinggi |
| S0 · Santai Malam | 33 dari 226 | Promosi selektif ke pengguna berskor tinggi |

## Struktur repo

```
spotify-data-mining/
├── assets/
│   └── cover.png
├── dataset/
│   └── spotify_data.csv                      # data survei 520 responden
├── notebook/
│   └── data_mining_spotify.ipynb             # analisis lengkap CRISP-DM
├── Summary-Project-DataMining-Bayu-Mulyana.pdf   # ringkasan project
└── README.md
```

## Cara menjalankan

```bash
git clone https://github.com/deranalabs/spotify-data-mining.git
cd spotify-data-mining
pip install numpy pandas pillow jupyter
jupyter notebook notebook/data_mining_spotify.ipynb
```

Notebook hanya memakai NumPy, pandas, dan Pillow. K-Means, silhouette, Decision Tree, Random Forest, dan XGBoost diimplementasikan langsung dengan NumPy di dalam notebook, jadi bisa juga dibuka di Google Colab atau Kaggle tanpa instalasi tambahan.

## Keterbatasan

- Sampel kecil (520 responden), usia timpang ke 20–35 tahun, dan responden kemungkinan besar dari India.
- Target berupa minat yang dinyatakan di survei, bukan perilaku berlangganan yang sebenarnya.
- Model ditulis sendiri dengan NumPy, sehingga hasilnya bisa sedikit berbeda dari library standar seperti scikit-learn atau xgboost.

## Author

**Bayu Mulyana** · Sistem Informasi, Universitas Pamulang
Final Project Data Mining, Semester Ganjil 2026/2027
