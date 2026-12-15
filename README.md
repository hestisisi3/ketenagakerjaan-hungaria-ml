<div align="center">

# Ketenagakerjaan Hungaria 2009–2026
### Clustering wilayah dengan K-Means dan peramalan 5 tahun ke depan

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-K--Means-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![statsmodels](https://img.shields.io/badge/statsmodels-SARIMA%20%7C%20Holt--Winters-4B8BBE)](https://www.statsmodels.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[![Buka di Colab: Clustering](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/analisis-ketenagakerjaan-hungaria/blob/main/notebooks/01_clustering_kmeans_UTS.ipynb)
[![Buka di Colab: Forecasting](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/analisis-ketenagakerjaan-hungaria/blob/main/notebooks/02_forecasting_UAS.ipynb)

</div>

---

## Tentang proyek

Proyek ini dibuat untuk mata kuliah **Analisis Big Data** (Sistem Komputer, Universitas Sriwijaya) dan terdiri dari dua tahap yang saling nyambung:

1. **UTS, Clustering.** Mengelompokkan 20 wilayah setingkat county di Hungaria berdasarkan kondisi pasar tenaga kerjanya.
2. **UAS, Peramalan.** Memprediksi kondisi tiap wilayah sampai kuartal 2 tahun 2031, lalu melihat apakah ada wilayah yang diperkirakan pindah kelompok.

Datanya berasal dari KSH (Hungarian Central Statistical Office), berupa data kuartalan penduduk usia 15–64 tahun dari kuartal 1 2009 sampai kuartal 2 2026 (70 periode × 20 wilayah = 1.400 baris).

## Alur kerja

```
Data mentah KSH (CSV)
      │  rapikan header, Quarter, Year; buang baris agregat
      ▼
Dataset bersih (1.400 × 13)
      │
      ├──► Notebook 01: EDA → pilih K → K-Means → label cluster
      │
      └──► Notebook 02: Holt-Winters vs SARIMA vs Naive → prediksi 20 kuartal → pemetaan ke cluster
```

## Isi repositori

```
├── notebooks/
│   ├── 01_clustering_kmeans_UTS.ipynb    # pembersihan data, EDA, K-Means
│   └── 02_forecasting_UAS.ipynb          # peramalan dan pemetaan ke cluster
├── data/                                 # dataset bersih (lihat data/README.md)
├── assets/                               # gambar untuk README
├── requirements.txt
├── LICENSE
└── README.md
```

## Hasil utama

### 1. Clustering (notebook 01)

Dua skenario fitur dibandingkan. Skenario A memakai 6 fitur dan ternyata hanya memisahkan Budapest dan Pest (wilayah besar) dari county lain, jadi lebih mencerminkan ukuran wilayah daripada kondisi tenaga kerja. Skenario B memakai tiga rasio, yaitu *activity rate*, *unemployment rate*, dan *potential labour reserve rate*, dan hasilnya lebih mudah ditafsirkan.

Silhouette dan Davies-Bouldin menunjuk K = 2, sedangkan Calinski-Harabasz dan metode elbow menunjuk K = 3. K = 3 dipilih karena memberi kelompok menengah yang bermakna.

![Hasil clustering](assets/clustering-scatter.png)

| Cluster | Activity rate | Unemployment rate | Tafsiran |
|---|---|---|---|
| 2 | ± 76,3% (tertinggi) | terendah | Relatif baik |
| 0 | ± 70,0% | ± 7,5% | Menengah |
| 1 | ± 61,5% (terendah) | tertinggi | Relatif kurang baik |

### 2. Peramalan (notebook 02)

Tiga model diuji pada 8 kuartal terakhir untuk setiap wilayah dan fitur: **Holt-Winters**, **SARIMA**, dan **Naive** sebagai pembanding.

| Fitur | Holt-Winters (MAE) | SARIMA (MAE) | Naive (MAE) | Model terpilih |
|---|---|---|---|---|
| Activity rate | 1,605 | 1,456 | 1,442 | SARIMA |
| Unemployment rate | 1,114 | 1,290 | 1,155 | Holt-Winters |
| Potential reserve rate | 1,017 | 1,144 | 1,008 | Holt-Winters |

Model terpilih kemudian dilatih ulang pada seluruh data dan dipakai memprediksi kuartal 3 2026 sampai kuartal 2 2031.

![Contoh prediksi](assets/forecast-contoh.png)

Dari 20 wilayah, hasil prediksi hanya menunjukkan **satu wilayah yang berpindah cluster** (dari "Relatif baik" ke "Menengah").

> **Catatan jujur.** Model Naive ternyata hampir sama akuratnya dengan model yang lebih rumit, dan pada data uji akurasi pemetaan cluster Naive (0,938) malah sedikit lebih tinggi daripada SARIMA (0,906) dan Holt-Winters (0,888). Artinya deret ini cukup fluktuatif dan pendek, sehingga prediksi jangka panjang sebaiknya dibaca sebagai gambaran kecenderungan, bukan angka pasti.

## Cara menjalankan

**Di Google Colab (paling mudah).** Klik tombol *Open in Colab* di bagian atas, lalu unggah berkas data saat diminta.

**Di komputer sendiri.**

```bash
git clone https://github.com/USERNAME/analisis-ketenagakerjaan-hungaria.git
cd analisis-ketenagakerjaan-hungaria

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook
```

Jalankan notebook 01 lebih dulu. Notebook ini menghasilkan `dataset_bersih_ketenagakerjaan_hungaria.csv`, yang kemudian dipakai notebook 02 (simpan di folder `data/`).

## Teknologi

Python, pandas, NumPy, scikit-learn, statsmodels, matplotlib, seaborn.

## Sumber data

Hungarian Central Statistical Office (KSH), [stADAT](https://www.ksh.hu/stadat), tabel 20.2.2.2.

## Penulis

**Hesti Sisila Wati**
Sistem Komputer, Fakultas Ilmu Komputer, Universitas Sriwijaya

Dilisensikan di bawah [MIT License](LICENSE).
