# Tugas 3 – Klasifikasi Sentimen Ulasan E-Commerce Berbahasa Indonesia

**Nama:** Tajrian Khairan
**NIM:** 24146018

## Deskripsi
Perbandingan tiga model klasifikasi sentimen (positif/negatif) pada ulasan e-commerce berbahasa Indonesia
dengan ekstraksi fitur **TF-IDF**:

1. Naive Bayes (`MultinomialNB`)
2. Logistic Regression
3. Support Vector Machine (SVM, kernel linear)

Data dibagi 80% training dan 20% testing. Evaluasi memakai Accuracy, Precision, Recall, F1-Score,
Confusion Matrix, dan validasi silang 5-fold.

## Isi Repository
| File / Folder | Keterangan |
|---|---|
| `Tugas3_Klasifikasi_Sentimen.ipynb` | Notebook utama (preprocessing, training, evaluasi, perbandingan) |
| `dataset_ulasan_ecommerce.csv` | Dataset ulasan (kolom: id, ulasan, rating, sentimen) |
| `hasil_evaluasi.csv`, `hasil_cv.csv` | Ringkasan hasil evaluasi |
| `gambar/` | Grafik dan confusion matrix hasil notebook |
| `buat_dataset.py` | Skrip pembuat dataset sintetis (jika dataset dibuat ulang) |

## Cara Menjalankan
```bash
pip install pandas scikit-learn matplotlib seaborn Sastrawi jupyter
jupyter notebook Tugas3_Klasifikasi_Sentimen.ipynb
```
Letakkan `dataset_ulasan_ecommerce.csv` di folder yang sama dengan notebook, lalu pilih **Run All**.

## Hasil Ringkas (data testing 20%)
| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Naive Bayes | 0.9597 | 0.9598 | 0.9597 | 0.9597 |
| Logistic Regression | 0.9622 | 0.9622 | 0.9622 | 0.9622 |
| SVM | 0.9622 | 0.9622 | 0.9622 | 0.9622 |

Pada data testing, Logistic Regression dan SVM seri. Dengan 5-fold cross validation, SVM memiliki rata-rata
F1 tertinggi (0.9641), tetapi selisih antar model sangat kecil (di dalam rentang simpangan baku).

## Catatan Dataset
Dataset pada repository ini adalah **data sintetis** yang dibuat dengan skrip `buat_dataset.py`
(pola kalimat ulasan e-commerce dengan variasi bahasa gaul, typo, ulasan campuran, dan sedikit label noise).
Dataset ini bukan data asli dari marketplace.
