# Cost-Aware Early Intervention Berbasis Kategori pada Proses Pinjaman

**Predictive Process Monitoring dan Simulasi Orkestrasi RPA untuk Pengurangan Rework (BPI Challenge 2017)**

Project akhir mata kuliah Process Mining / RPA, Kelompok 4 (Topik: Keuangan).

- 🌐 **Website:** https://proses-mining.github.io
- 📓 **Notebook:** [`notebooks/Kelompok_4_Loan_Categorized_Early_Intervention_finalV4.ipynb`](notebooks/Kelompok_4_Loan_Categorized_Early_Intervention_finalV4.ipynb)

## 👥 Anggota Kelompok 4

| Nama | NIM |
| :--- | :--- |
| Rahadian Yusuf Wibisono | 163231058 |
| Habib Al Hafiizh Ramadhan | 163231033 |
| Ardi Putra Ramadhan | 163231070 |

## 📌 Ringkasan Masalah

Proses pengajuan pinjaman sering mengalami pengulangan kerja (*rework*) yang panjang: tindak lanjut dokumen tidak lengkap, pemeriksaan indikasi *fraud*, validasi pengajuan, dan revisi penawaran berulang. Pendekatan *early rejection* konvensional memang mempercepat proses, tetapi berisiko menolak nasabah yang sebenarnya layak.

Project ini mengusulkan **intervensi dini terkategori berbasis biaya**. Pada 10 event awal sebuah kasus, sistem memprediksi kelas risikonya, lalu mengarahkannya ke salah satu dari 7 rute keputusan yang disimulasikan sebagai orkestrasi RPA. Jadi keputusannya tidak hanya terima/tolak.

### Alur proses bisnis (SOP)

`Pengajuan Pinjaman` → `Pemeriksaan Awal & Kelengkapan Data` → `Penerimaan Pengajuan` → `Pembuatan & Pengiriman Penawaran` → `Tindak Lanjut Penawaran` → `Validasi Pengajuan & Dokumen` → `Keputusan Akhir (Disetujui / Ditolak)`

## 📊 Dataset

- **BPI Challenge 2017 Event Log** (4TU Centre for Research Data), diunduh otomatis lewat Kaggle (`kagglehub`) saat notebook dijalankan.
- 1.198.319 event valid, dan **31.411 complete cases** (status akhir `A_Pending`, `A_Cancelled`, `A_Denied`).
- Dataset tidak disimpan di repo ini karena ukurannya besar (sekitar 200 MB).

## ⚙️ Metodologi

**Tahap 1: Process Mining (PM4Py)**
- Pemetaan alur proses dengan Inductive Miner dan Heuristics Miner, dievaluasi memakai *Token-Based Replay* pada 1.000 kasus sampel.
- Analisis *bottleneck*: transisi terlama (Performance DFG), *top variants*, serta waktu tunggu dan waktu proses aktivitas `W_*`.
- Pelabelan 4 kelas risiko: STP, Revisi Dokumen, Revisi Nominal, dan Hard Reject / Eskalasi.

**Tahap 2: Predictive Monitoring**
- Temporal split 64% / 16% / 20% (train / threshold / test). Event yang tumpang tindih dengan periode test dibuang.
- Fitur diambil dari *prefix* `k = 10` event pertama (32 fitur).
- Klasifikasi 4 kelas dengan **Random Forest** dan **XGBoost**.

**Tahap 3: Prescriptive & Simulasi RPA**
- *Cost-aware thresholding* (τ\* dan τ_STP\*), mengikuti kerangka Teinemaa et al. (2018). Nilai parameter biaya ditentukan peneliti.
- Integrasi prediksi ML dengan aturan verifikasi dokumen dan DTI.
- Simulasi 4 skenario: **As-Is**, **Early Rejection**, **Categorized RPA (Random Forest)**, dan **Categorized RPA (XGBoost)**, ditambah *Net-Value Curve* (Dasht Bozorgi et al., 2021).
- Demo interaktif *what-if* nasabah baru dengan Gradio.

### 7 rute keputusan RPA

| Rute | Aksi RPA |
| :--- | :--- |
| STP (Auto-Approve) | Lewati antrean validasi manual |
| Revisi Dokumen Otomatis | Bot meminta unggah ulang dokumen yang kurang |
| Revisi Nominal Otomatis | Bot mengirim *counter-offer* plafon aman |
| Revisi Gabungan (Hybrid) | Revisi dokumen dan nominal sekaligus |
| Eskalasi Analis (Fraud) | Diteruskan ke analis |
| Hard Reject | Ditolak dini |
| Proses Manual Standar | Diproses seperti biasa |

## 📈 Hasil Utama

**Process discovery**

| Algoritma | Fitness | Precision | F-Score |
| :--- | :---: | :---: | :---: |
| Inductive Miner | 1,000 | 0,222 | 0,364 |
| Heuristics Miner | 0,848 | 0,967 | 0,903 |

Bottleneck terbesar ada di aktivitas `W_Call incomplete files` (sekitar 117 jam) dan `W_Assess potential fraud` (sekitar 85 jam).

**Model klasifikasi (data test)**

| Model | Accuracy | Macro F1 | ROC-AUC (OvR) |
| :--- | :---: | :---: | :---: |
| Random Forest (terpilih) | 0,387 | 0,352 | 0,712 |
| XGBoost | 0,454 | 0,292 | 0,699 |

Random Forest dipilih berdasarkan ROC-AUC dan Macro F1 pada data validasi.

![Perbandingan model](images/perbandingan_model_rf_vs_xgboost.png)

**Simulasi pada data test (6.283 kasus, 4 skenario)**

| Skenario | Avg Cycle Time (jam) | Reduksi Cycle Time | Reduksi Beban Staf | Saved Conversion | False Alarm STP |
| :--- | :---: | :---: | :---: | :---: | :---: |
| As-Is (Manual) | 502,67 | – | – | 100% | 0% |
| Early Rejection (τ_ER\* = 0,78) | 179,62 | 64,3% | 16,6% | 30,5% | 48,8% |
| Categorized RPA (RF + Aturan) | 342,27 | 31,9% | 26,0% | 100%\* | 0%\* |
| Categorized RPA (XGBoost + Aturan) | 352,09 | 30,0% | 25,1% | 100%\* | 0%\* |

\* Lihat bagian Keterbatasan.

![Perbandingan skenario](images/simulasi_4_skenario.png)
![Perbandingan RPA vs non-RPA](images/perbandingan_rpa_vs_non_rpa.png)

## ⚠️ Keterbatasan

- **Atribut dokumen, pendapatan, dan DTI tidak tersedia di BPIC 2017**, sehingga dibangkitkan secara sintetis dan masih dikondisikan pada status akhir kasus. Karena itu, angka Saved Conversion 100% dan False Alarm 0% pada Categorized RPA perlu dibaca sebagai *upper bound*, bukan hasil empiris.
- Fraud flag dihitung dari trace lengkap, bukan hanya dari 10 event awal.
- Performa model klasifikasi masih moderat (Macro F1 sekitar 0,35).
- Presisi STP (56,9% untuk Random Forest) masih di bawah target 72%.
- Faktor pengurangan waktu akibat RPA merupakan asumsi peneliti.
- Threshold optimal τ\* = 0,05 berada di batas bawah grid pencarian.

## 📁 Struktur Repository

```
├── README.md
├── requirements.txt
├── index.html          # halaman website (GitHub Pages)
├── notebooks/          # notebook analisis utama
└── images/             # grafik hasil
```

## ▶️ Cara Menjalankan

Cara paling mudah adalah membuka notebook di **Google Colab**, lalu menjalankan semua sel berurutan (Runtime → Run all). Dataset akan terunduh otomatis.

Untuk menjalankan di komputer sendiri:

```bash
git clone https://github.com/proses-mining/proses-mining.github.io.git
cd proses-mining.github.io
pip install -r requirements.txt
jupyter notebook notebooks/
```

Mengunduh dataset lewat `kagglehub` mungkin membutuhkan login Kaggle.

## 📚 Referensi

1. Dasht Bozorgi, Z., et al. (2021). *Prescriptive process monitoring for cost-aware cycle time reduction.* ICPM 2021. https://doi.org/10.1109/ICPM53251.2021.9576853
2. Teinemaa, I., et al. (2018). *Alarm-based prescriptive process monitoring.* BPM Forum 2018. https://doi.org/10.1007/978-3-319-98651-7_6
3. van Dongen, B. (2017). *BPI Challenge 2017.* 4TU.ResearchData.
