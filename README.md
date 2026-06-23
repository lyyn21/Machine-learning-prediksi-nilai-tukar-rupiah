# Prediksi Pergerakan Nilai Tukar Rupiah (USD/IDR) Menggunakan Machine Learning

## Anggota Kelompok

1. Aditya Dwi Aryanto [103132400027]
2. Khairun Fahmi [103132400035]
3. Fauzi Romadhoni [103132400025]

---

## Deskripsi Permasalahan

Nilai tukar Rupiah terhadap Dolar Amerika Serikat (USD/IDR) merupakan salah satu indikator penting dalam perekonomian Indonesia. Pergerakan kurs dipengaruhi oleh berbagai faktor makroekonomi dan kondisi pasar global, seperti suku bunga Amerika Serikat, harga emas, harga minyak dunia, indeks saham, dan tingkat volatilitas pasar.

Proyek ini bertujuan untuk membangun model Machine Learning yang mampu memprediksi arah pergerakan nilai tukar USD/IDR pada hari perdagangan berikutnya, yaitu:

* **0 = Rupiah Menguat**
* **1 = Rupiah Melemah**

Prediksi dilakukan menggunakan data historis ekonomi dan keuangan serta berbagai teknik feature engineering untuk meningkatkan performa model.

---

## Sumber dan Deskripsi Dataset

## sumber

  *Kaggle : https://www.kaggle.com/datasets/raphaelnazareth/indonesia-financial-time-series-dataset-2010-2026?select=Daily+Multi-Asset+Macroeconomic+and+Financial+Time+Series+Dataset+%28IndonesiaGlobal+Markets%29.csv*

### Dataset

**Daily Multi-Asset Macroeconomic and Financial Time Series Dataset (Indonesia & Global Markets)**

### Periode Data

* 1 Januari 2010 – 29 Mei 2026
* Total sekitar **4.256 hari perdagangan**

### Variabel Utama

| Variabel | Deskripsi                       |
| -------- | ------------------------------- |
| USDIDR   | Nilai tukar USD terhadap Rupiah |
| US_rate  | Suku bunga The Fed              |
| GOLD     | Harga emas                      |
| OIL      | Harga minyak dunia              |
| IHSG     | Indeks Harga Saham Gabungan     |
| VIX      | Indeks volatilitas pasar        |
| SP500    | Indeks S&P 500                  |
| BI_rate  | Suku bunga Bank Indonesia       |
| CPI      | Indeks Harga Konsumen           |

### Target

Target dibentuk berdasarkan perubahan kurs pada hari berikutnya:

* 1 → USD/IDR naik (Rupiah melemah)
* 0 → USD/IDR turun (Rupiah menguat)

---

## Tahapan Preprocessing

### 1. Seleksi Fitur

Mengambil variabel ekonomi dan pasar yang relevan terhadap pergerakan nilai tukar.

### 2. Pembuatan Target

Membandingkan nilai USD/IDR hari ini dengan nilai USD/IDR hari berikutnya untuk menentukan arah pergerakan.

### 3. Feature Engineering

Fitur tambahan yang dibuat meliputi:

#### Lag Features

Menggunakan data historis beberapa hari sebelumnya:

* Lag 1
* Lag 3
* Lag 5

#### Rolling Statistics

Menghitung statistik bergerak:

* Moving Average 5 hari
* Moving Average 20 hari
* Rolling Standard Deviation

#### Persentase Perubahan

Menghitung perubahan harian pada beberapa variabel.

### 4. Penanganan Missing Value

Nilai yang hilang diisi menggunakan **median imputation**.

### 5. Normalisasi Data

Data dinormalisasi menggunakan **StandardScaler** sebelum proses pelatihan model.

### 6. Penyeimbangan Kelas

Menggunakan teknik **SMOTE (Synthetic Minority Oversampling Technique)** untuk mengurangi ketidakseimbangan kelas pada data pelatihan.

---

## Metode yang Digunakan

Penelitian ini membandingkan beberapa algoritma klasifikasi:

1. Logistic Regression
2. Decision Tree
3. K-Nearest Neighbors (KNN)
4. Support Vector Machine (SVM)
5. Random Forest
6. Gradient Boosting
7. AdaBoost
8. XGBoost
9. LightGBM

### Pembagian Data

Menggunakan pendekatan **Time-Series Split**:

* Training : 80%
* Validation : 10%
* Testing : 10%

Pendekatan ini menjaga urutan waktu sehingga tidak terjadi data leakage.

---

## Cara Menjalankan Program

### 1. Install Library

```bash
pip install xgboost lightgbm imbalanced-learn shap optuna plotly
```

### 2. Siapkan Dataset

Letakkan file dataset CSV pada lokasi yang sesuai dan sesuaikan variabel:

```python
CSV_PATH = "dataset.csv"
```

### 3. Jalankan Notebook

Buka dan jalankan notebook:

```bash
Prediksi_Rupiah_USD_IDR.ipynb
```

Atau menggunakan Jupyter Notebook:

```bash
jupyter notebook
```

### 4. Jalankan Sel Secara Berurutan

Urutan proses:

1. Load Dataset
2. Exploratory Data Analysis (EDA)
3. Preprocessing
4. Feature Engineering
5. Training Model
6. Evaluasi Model
7. Prediksi dan Penyimpanan Model

---

## Hasil Eksperimen dan Evaluasi

### Perbandingan Model (Validation Set)

| Model               | Accuracy | F1-Score | AUC-ROC |
| ------------------- | -------- | -------- | ------- |
| Logistic Regression | 0.599    | 0.480    | 0.706   |
| Decision Tree       | 0.582    | 0.503    | 0.633   |
| K-Nearest Neighbors | 0.622    | 0.623    | 0.647   |
| SVM (RBF)           | 0.599    | 0.496    | 0.691   |
| Random Forest       | 0.594    | 0.507    | 0.680   |
| Gradient Boosting   | 0.599    | 0.634    | 0.641   |
| AdaBoost            | 0.613    | 0.589    | 0.673   |
| XGBoost             | 0.610    | 0.551    | 0.687   |
| LightGBM            | 0.582    | 0.464    | 0.657   |

### Model Terbaik

**Gradient Boosting**

### Evaluasi pada Test Set

| Metrik    | Nilai  |
| --------- | ------ |
| Accuracy  | 0.6150 |
| Precision | 0.6398 |
| Recall    | 0.7046 |
| F1-Score  | 0.6707 |
| AUC-ROC   | 0.6176 |

### Interpretasi

Model mampu mengidentifikasi kecenderungan pelemahan Rupiah dengan cukup baik. Nilai Recall yang relatif tinggi menunjukkan model cukup efektif dalam mendeteksi kondisi ketika Rupiah diprediksi melemah pada hari berikutnya.

---

## Kesimpulan

1. Data makroekonomi dan pasar global memiliki hubungan terhadap pergerakan nilai tukar USD/IDR.
2. Feature engineering seperti lag features dan rolling statistics membantu meningkatkan kualitas prediksi.
3. Dari sembilan algoritma yang diuji, **Gradient Boosting** memberikan performa terbaik secara keseluruhan.
4. Model menghasilkan:

   * Accuracy: 61,50%
   * F1-Score: 67,07%
   * AUC-ROC: 61,76%
5. Hasil menunjukkan bahwa Machine Learning dapat digunakan sebagai alat pendukung analisis arah pergerakan nilai tukar Rupiah, meskipun masih terdapat ruang untuk peningkatan performa melalui penambahan fitur dan optimasi model.

---

