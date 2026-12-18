# Tugas 2 - Understanding Intrusion Detection

Implementasi ulang notebook Kaggle [Understanding Intrusion detection](https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection) 

Nama: Muhammad Luthfi Arrafi Ramadhani (103112430043)

## Dataset
Download `Train_data.csv` dan `test_data.csv` dari [Kaggle](https://www.kaggle.com/nidhirastogi/intrusion-detection/data), lalu simpan di folder `data/`.

Menggunankan dataset sampel **10.000 baris** dari `Train_data.csv` (`random_state=42`).

## Cara Running
```bash
pip install -r requirements.txt
jupyter notebook understanding_intrusion_detection_reimpl.ipynb
```

## Catatan Perubahan dari Kode Asli
Karena versi `scikit-learn` sekarang lebih baru, ada beberapa parameter lama yang diganti supaya kode tidak error:
- `base_estimator` -> `estimator` pada `AdaBoostClassifier`
- `max_features='auto'` -> `max_features='sqrt'` pada `RandomForest` dan `ExtraTrees`
- `loss='deviance'` -> `loss='log_loss'` pada `GradientBoostingClassifier`
- Baris `lb.fit_transform(...)` yang hasilnya tidak disimpan dihapus, lalu ditambah `random_state=42`.

