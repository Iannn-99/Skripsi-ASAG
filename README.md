# Skripsi-ASAG

Kode skripsi sistem **Automatic Short Answer Grading (ASAG)** jawaban singkat berbahasa Indonesia menggunakan model **Random Forest** dengan memanfaatkan fitur leksikal dan semanting dengan embedding FastText 300 dimensi.

- **Dataset**: 1.351 jawaban siswa, 19 soal esai (IDPSJ), nilai A, B, C, D, dan E
- **Model**: Random Forest Classifier (8 fitur)
- **Evaluasi**: 279 data uji hasil splitting data tiap IDPSJ

---

## Urutan Pipeline

```
preprocessing and extraction.ipynb
    ↓  finalFeatures.csv
training.ipynb
    ↓  Mendapatkan hasil evaluasi model
training withiut SMOTE.ipynb (Opsional)
```

---

## Notebook

| File | Keterangan |
|------|------------|
| `preprocessing.ipynb` | Cleaning teks: lowercase, tokenisasi kalimat, normalisasi simbol, penghapusan tanda baca; Ekstraksi Fitur: Leksikal, Semantik, dan Struktural |
| `training.ipynb` | Splitting dan Augmentasi data; Evaluasi baseline model; Hyperparameter Tuning; Evaluasi tuning model; Validasi Model |
| `training withiut SMOTE.ipynb` | Training dan evaluasi model tanpa menggunakan SMOTE |

---

## Catatan

- Pre-trained FastText (`cc.id.300.bin`, ~6 GB) dapat diunduh dari [fasttext.cc/docs/en/crawl-vectors.html](https://fasttext.cc/docs/en/crawl-vectors.html).
- Semua proses bisa dijalankan di lokal bila RAM memenuhi.
