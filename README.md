Categorized Early Intervention pada Proses Kredit Bank (BPI Challenge 2017)
Project akhir mata kuliah Process Mining / Robotic Process Automation – Kelompok 4.
🌐 Website: [isi link github.io]
📓 Notebook: `notebooks/Kelompok_4_Loan_Categorized_Early_Intervention_finalV2.ipynb`
---
📌 Latar Belakang
Proses pengajuan kredit di bank sering memakan waktu lama karena banyak kasus harus melewati rework (dokumen kurang, revisi nominal pinjaman) atau baru ditolak di akhir proses. Pendekatan early rejection memang mempercepat proses, tapi banyak nasabah yang sebenarnya layak ikut tertolak.
Project ini mengusulkan Categorized Early Intervention: setelah beberapa event awal sebuah kasus (prefix k = 10), sistem memprediksi kategori kasus lalu mengarahkannya ke salah satu dari 7 rute keputusan, tidak hanya terima/tolak.
📊 Dataset
BPI Challenge 2017: event log proses aplikasi kredit dari sebuah lembaga keuangan di Belanda.
Sumber: 4TU.ResearchData / Kaggle.
Dataset tidak disertakan di repo ini karena ukurannya besar. Notebook akan mengunduhnya secara otomatis.
⚙️ Metodologi
Process Discovery: Inductive Miner vs Heuristics Miner, serta analisis bottleneck.
Temporal Split: data train/test dibagi berdasarkan waktu, dan event yang tumpang tindih dengan periode test dibuang.
Feature Engineering: fitur dari prefix 10 event pertama tiap kasus.
Modeling: klasifikasi kategori kasus (misalnya Random Forest / XGBoost).
Threshold Optimization: cost model mengikuti kerangka Teinemaa et al. (2018), dengan nilai parameter biaya ditentukan peneliti.
Decision Engine: 7 rute keputusan (Straight-Through Processing, Revisi Dokumen, Revisi Nominal, Revisi Gabungan, Hard Reject, dll.).
Simulasi: perbandingan skenario As-Is, Early Rejection, dan Categorized RPA.
📈 Hasil Utama
Skenario	Cycle Time	Saved Conversion	False Alarm STP
As-Is	[isi]	100%	–
Early Rejection	[isi]	[isi]	[isi]
Categorized RPA	[isi]	[isi]	[isi]
> Isi angka dari output notebook versi terakhir.
⚠️ Keterbatasan
Atribut DTI, pendapatan, dan kelengkapan dokumen tidak ada di BPIC 2017, sehingga merupakan data simulasi.
Faktor pengurangan waktu akibat RPA merupakan asumsi peneliti.
Performa model klasifikasi masih moderat (lihat notebook untuk metrik lengkap).
📁 Struktur Repository
```
├── README.md
├── index.html            # halaman website (GitHub Pages)
├── notebooks/            # notebook analisis
├── images/               # grafik hasil
├── app.py                # demo Gradio (opsional)
└── requirements.txt      # daftar library
```
▶️ Cara Menjalankan
```bash
git clone https://github.com/[owner]/[nama-repo].git
cd [nama-repo]
pip install -r requirements.txt
jupyter notebook notebooks/
```
Atau buka notebook langsung di Google Colab.
👥 Anggota Kelompok 4
Nama	NIM	Peran
[nama]	[NIM]	Repository & README
[nama]	[NIM]	Deploy website
Ryan	[NIM]	Presentasi & submit
[nama]	[NIM]	[peran]
📚 Referensi
Teinemaa, I., Tax, N., de Leoni, M., Dumas, M., & Maggi, F. M. (2018). Alarm-based prescriptive process monitoring. BPM Forum.
Dasht Bozorgi, Z., et al. Prescriptive process monitoring (net-value/causal intervention).
van Dongen, B. (2017). BPI Challenge 2017. 4TU.ResearchData.
