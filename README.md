# Machine Learning-Based Anomaly Detection for Industrial Process Safety
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yuanitaarindya/process-safety-anomaly-detection/blob/main/Process_Safety_Anomaly_Detection.ipynb)

Proyek UAS | Python • Google Colab • Supervised Machine Learning

**Nama/NIM:** Yuanita Arindya / 2506564355

## Latar belakang & tujuan

Model klasifikasi membedakan kondisi normal dan anomali menggunakan delapan sinyal sensor dari testbed pompa dan katup. Model merupakan studi akademik condition monitoring, bukan sistem keselamatan yang tervalidasi.

## Dataset

- Kaggle: [SKAB – Skoltech Anomaly Benchmark](https://www.kaggle.com/datasets/yuriykatser/skoltech-anomaly-benchmark-skab)
- DOI: [10.34740/KAGGLE/DSV/1693952](https://doi.org/10.34740/KAGGLE/DSV/1693952)
- Dokumentasi asli: [waico/SKAB](https://github.com/waico/SKAB)
- Label: 0 = normal; 1 = anomaly.
- Data aktual diunduh otomatis dari Kaggle; tidak disalin ke repository.
- Kaggle menampilkan lisensi AGPL-3.0; periksa ketentuan dataset sebelum redistribusi.
- `sample_input.csv` merupakan contoh input buatan untuk memperlihatkan struktur kolom, bukan data pelatihan atau hasil pengukuran.

## Metodologi

Kaggle → pemeriksaan data → pembagian train/test berdasarkan file eksperimen → preprocessing → Logistic Regression & Random Forest → evaluasi → interpretasi.

Fitur: accelerometer 1/2, current, pressure, temperature, thermocouple, voltage, volume flow rate. Label changepoint, nama eksperimen, dan datetime tidak menjadi fitur model. Model menggunakan seed 42. Median imputation dan scaling dipelajari dari train set saja.

## Cara menjalankan

1. Buka [Google Colab](https://colab.research.google.com/).
2. Pilih File > Open notebook > GitHub, lalu masukkan URL repository ini dan pilih `Process_Safety_Anomaly_Detection.ipynb`.
3. Pilih Runtime > Run all. Tidak perlu GPU.
4. Notebook menginstal KaggleHub dan mengambil dataset publik. Jika unduhan gagal, unduh ZIP dari halaman Kaggle, ganti nama menjadi `skab.zip`, unggah ke panel Files Colab, dan jalankan ulang.
5. Grafik dan tabel hasil dibuat otomatis di folder results serta arsip hasil_uas_process_safety.zip.
6. Simpan output notebook ke GitHub setelah menjalankan dan memeriksa hasil aktual.

## Struktur

| File | Fungsi |
|---|---|
| Process_Safety_Anomaly_Detection.ipynb | Notebook utama |
| requirements.txt | Daftar dependensi |
| sample_input.csv | Contoh input sintetis |
| README.md | Dokumentasi proyek |

## Evaluasi

Accuracy, precision, recall, F1, average precision, confusion matrix, permutation importance, dan audit berdasarkan eksperimen test. Metrik dihitung saat notebook berjalan. Tidak ada hasil numerik yang diklaim sebelum eksekusi.

## Keterbatasan

Dataset testbed tidak mewakili seluruh fasilitas industri atau sistem hidrogen. Klasifikasi anomali tidak sama dengan prediksi kebocoran atau tingkat risiko. Model tidak menggantikan inspeksi, alarm atau sistem keselamatan independen; tidak ada validasi lapangan atau lead time.

## Referensi

1. Katser, Y. et al. SKAB. Kaggle, DOI 10.34740/KAGGLE/DSV/1693952.
2. [SKAB documentation](https://github.com/waico/SKAB).
3. [Scikit-learn documentation](https://scikit-learn.org/stable/).
4. [Google Colab FAQ](https://research.google.com/colaboratory/faq.html).
5. IEC 61511, Functional safety – Safety instrumented systems for the process industry sector (rujukan konseptual, bukan klaim kepatuhan).
   

## Results and Visualization

### Model Performance Comparison
![Model Comparison](model_comparison.png)

### Confusion Matrix
![Confusion Matrix](confusion_matrices.png)

### Feature Importance
![Feature Importance](feature_importance.png)

### Anomaly Detection Timeline
![Anomaly Detection Timeline](test_timeline.png)

