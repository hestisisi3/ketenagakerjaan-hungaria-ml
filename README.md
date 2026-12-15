<div align="center">

# 📊 Analisis Ketenagakerjaan Hungaria

### Clustering wilayah & peramalan 5 tahun ke depan (2009–2031)

*Proyek mata kuliah **Analisis Big Data** · Sistem Komputer · Fakultas Ilmu Komputer · Universitas Sriwijaya*

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-K--Means-F7931E?logo=scikitlearn&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-SARIMA%20%7C%20Holt--Winters-2E8B57)
![Data](https://img.shields.io/badge/Data-KSH%20Hungary-DC143C)
![Status](https://img.shields.io/badge/status-selesai-brightgreen)

[![Buka UTS di Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hestisisi3/ketenagakerjaan-hungaria-ml/blob/main/UTS%20CLUSTERING.ipynb)
[![Buka UAS di Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hestisisi3/ketenagakerjaan-hungaria-ml/blob/main/UAS%20FORECASTING.ipynb)

</div>

---

## 👥 Tim Penyusun

| Nama | Program Studi |
|---|---|
| **Hesti Sisila Wati** | Sistem Komputer, Fakultas Ilmu Komputer, Universitas Sriwijaya |
| **Nabila Triza** | Sistem Komputer, Fakultas Ilmu Komputer, Universitas Sriwijaya |
| **Maike Haryanti** | Sistem Komputer, Fakultas Ilmu Komputer, Universitas Sriwijaya |

---

## 📌 Tentang Proyek

Proyek ini terdiri dari dua tahap yang saling nyambung:

| Tahap | Pertanyaan yang dijawab | Notebook |
|---|---|---|
| 🔹 **UTS: Clustering** | Wilayah mana saja di Hungaria yang punya kondisi pasar tenaga kerja serupa? | [`UTS CLUSTERING.ipynb`](UTS%20CLUSTERING.ipynb) |
| 🔹 **UAS: Peramalan** | Bagaimana kondisi tiap wilayah sampai kuartal 2 2031, dan adakah yang diperkirakan pindah kelompok? | [`UAS FORECASTING.ipynb`](UAS%20FORECASTING.ipynb) |

**Data:** KSH (Hungarian Central Statistical Office), data kuartalan penduduk usia 15–64 tahun, kuartal 1 2009 sampai kuartal 2 2026.
**Ukuran:** 20 wilayah setingkat county × 70 kuartal = **1.400 baris × 13 kolom**.

---

## 🔄 Alur Kerja

```mermaid
flowchart TD
    A["📥 Data mentah KSH (CSV)"] -->|"rapikan header, Quarter, Year<br/>buang baris agregat"| B["🧹 Dataset bersih<br/>1.400 × 13"]
    B --> C["🔹 UTS<br/>EDA → pilih K → K-Means → label cluster"]
    B --> D["🔹 UAS<br/>Holt-Winters vs SARIMA vs Naive<br/>→ prediksi 20 kuartal"]
    C -->|"pusat cluster"| E["🗺️ Pemetaan prediksi ke cluster<br/>siapa yang pindah kelompok?"]
    D --> E
```

---

## 🏆 Hasil Utama

### 1️⃣ Clustering (UTS)

Dua skenario fitur dibandingkan:

- **Skenario A (6 fitur):** hanya memisahkan Budapest dan Pest (wilayah besar) dari county lain, jadi lebih mencerminkan *ukuran wilayah* daripada kondisi tenaga kerja.
- **Skenario B (3 rasio):** Activity rate, Unemployment rate, dan Potential labour reserve rate. Hasilnya lebih mudah ditafsirkan. ✅

Silhouette dan Davies-Bouldin menunjuk **K = 2**, sedangkan Calinski-Harabasz dan elbow menunjuk **K = 3**. Kami memilih **K = 3** karena memberi kelompok *menengah* yang bermakna.

<div align="center">
  <img src="clustering-scatter.png" alt="Hasil clustering K-Means" width="85%">
</div>

| Cluster | Activity rate | Unemployment rate | Tafsiran |
|:---:|:---:|:---:|---|
| **2** | ± 76,3% (tertinggi) | ± 3,2% (terendah) | 🟢 Relatif baik |
| **0** | ± 70,0% | ± 7,5% | 🟡 Menengah |
| **1** | ± 61,5% (terendah) | ± 12,9% (tertinggi) | 🔴 Relatif kurang baik |

### 2️⃣ Peramalan (UAS)

Tiga model diuji pada **8 kuartal terakhir** untuk setiap wilayah dan fitur: **Holt-Winters**, **SARIMA**, dan **Naive** (pembanding). Orde SARIMA dan konfigurasi Holt-Winters dipilih per deret berdasarkan AIC, hanya memakai data latih.

| Fitur | Holt-Winters (MAE) | SARIMA (MAE) | Naive (MAE) | Model terpilih |
|---|:---:|:---:|:---:|:---:|
| Activity rate | 1,605 | **1,456** | 1,442 | SARIMA |
| Unemployment rate | **1,114** | 1,290 | 1,155 | Holt-Winters |
| Potential reserve rate | **1,017** | 1,144 | 1,008 | Holt-Winters |

Model terpilih dilatih ulang pada seluruh data, lalu memprediksi **kuartal 3 2026 sampai kuartal 2 2031** (20 kuartal).

<div align="center">
  <img src="forecast-contoh.png" alt="Contoh hasil peramalan" width="85%">
</div>

### 3️⃣ Siapa yang pindah cluster?

| | Relatif baik | Menengah | Relatif kurang baik |
|---|:---:|:---:|:---:|
| **Sekarang** | 15 wilayah | 5 wilayah | 0 |
| **Prediksi 2031** | 14 wilayah | 6 wilayah | 0 |

Hanya **satu wilayah** yang diperkirakan berpindah: **Jász-Nagykun-Szolnok** (Relatif baik → Menengah).

<details>
<summary><b>📋 Validasi pemetaan cluster (klik untuk buka)</b></summary>

<br>

Prediksi tiga fitur pada 8 kuartal data uji diubah menjadi cluster, lalu dibandingkan dengan cluster aktual (20 wilayah × 8 kuartal = 160 pengamatan).

| Model | Akurasi | F1 macro |
|---|:---:|:---:|
| Naive (pembanding) | 0,938 | 0,612 |
| SARIMA | 0,906 | 0,593 |
| Holt-Winters | 0,888 | 0,571 |

</details>

> ### ⚠️ Catatan jujur
> Model **Naive** ternyata hampir sama akuratnya dengan model yang lebih rumit. Pada data uji, akurasi pemetaan cluster Naive (0,938) malah sedikit lebih tinggi daripada SARIMA (0,906) dan Holt-Winters (0,888). Artinya deret ini cukup fluktuatif dan pendek, sehingga prediksi jangka panjang sebaiknya dibaca sebagai **gambaran kecenderungan**, bukan angka pasti.

---

## 📁 Isi Repositori

| File | Keterangan |
|---|---|
| `UTS CLUSTERING.ipynb` | Pembersihan data, EDA, dan K-Means |
| `UAS FORECASTING.ipynb` | Peramalan dan pemetaan ke cluster |
| `dataset_bersih_ketenagakerjaan_hungaria (2) (1).csv` | Dataset bersih 1.400 × 13 (dipakai notebook UAS) |
| `evaluasi_model (2).csv` | Tabel evaluasi MAE dan RMSE tiap model |
| `prediksi_20_kuartal.csv` | Hasil prediksi 20 kuartal untuk tiap wilayah |
| `perpindahan_cluster.csv` | Perbandingan cluster sekarang dan prediksi |
| `clustering-scatter.png` | Gambar hasil clustering |
| `forecast-contoh.png` | Gambar contoh peramalan |
| `requirements.txt` | Daftar library Python |

---

## ▶️ Cara Menjalankan

### 🟠 Di Google Colab (paling mudah)

1. Klik tombol **Buka di Colab** di bagian atas halaman ini.
2. Jalankan sel dari atas. Saat diminta, unggah berkas data:
   - **UTS** → data mentah KSH (`stadat-mun0162-20.2.2.2-en.csv`, unduh dari [stADAT](https://www.ksh.hu/stadat), tabel 20.2.2.2)
   - **UAS** → `dataset_bersih_ketenagakerjaan_hungaria (2) (1).csv` dari repo ini

### 💻 Di komputer sendiri

```bash
git clone https://github.com/hestisisi3/ketenagakerjaan-hungaria-ml.git
cd ketenagakerjaan-hungaria-ml

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook
```

Jalankan **UTS** lebih dulu (menghasilkan dataset bersih), lalu **UAS**. Kalau hanya ingin mencoba UAS, dataset bersih di repo ini sudah cukup.

---

## 🛠️ Teknologi

`Python` · `pandas` · `NumPy` · `scikit-learn` · `statsmodels` · `matplotlib` · `seaborn`

## 📚 Sumber Data

Hungarian Central Statistical Office (KSH), [stADAT](https://www.ksh.hu/stadat), tabel *20.2.2.2 Economic activity of population aged 15–64 by counties and regions, quarterly*.

---

<div align="center">

Dibuat oleh **Hesti Sisila Wati**, **Nabila Triza**, dan **Maike Haryanti**
Sistem Komputer · Fakultas Ilmu Komputer · Universitas Sriwijaya

⭐ Kalau repo ini bermanfaat, kasih bintang ya!

</div>
