# Siapa yang Mau Bayar Spotify Premium?

Final project Data Mining — segmentasi pendengar Spotify dengan K-Means dan prediksi minat upgrade Premium dengan Random Forest dan XGBoost.

Artikel: https://www.linkedin.com/pulse/siapa-yang-mau-bayar-spotify-premium-segmentasi-dan-prediksi-mulyana-foofc

## Isi
- `dataset/spotify_data.csv` — Spotify User Behavior Dataset (Kaggle, meeraajayakumar), 520 responden, 20 kolom
- `notebook/data_mining_spotify.ipynb` — seluruh proses CRISP-DM: data preparation, K-Means, Random Forest, XGBoost, evaluasi
- `Summary-Project-DataMining-Bayu-Mulyana.pdf` — ringkasan project

## Hasil utama
- 3 segmen pendengar (k = 3, silhouette 0.108)
- Segmen Podcast & Multi-Device: 63.8% pengguna gratis mau upgrade, condong ke paket Duo/Family
- XGBoost: ROC-AUC 0.729 ± 0.038 (3 × 5-fold cross-validation)

## Sumber data
https://www.kaggle.com/datasets/meeraajayakumar/spotify-user-behavior-dataset

Bayu Mulyana
