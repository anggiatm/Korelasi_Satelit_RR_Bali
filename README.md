# 🛰️ Analisis Korelasi TBB Satelit Himawari-9 terhadap Curah Hujan Aktual

## **Studi Kasus:** Stasiun Meteorologi Kelas I I Gusti Ngurah Rai, Bali.

## 📌 Deskripsi Proyek

Proyek ini bertujuan untuk menganalisis hubungan statistik antara **Suhu Kecerahan Puncak Awan (Brightness Temperature/TBB)** dari citra satelit **Himawari-9** dengan intensitas curah hujan yang tercatat di permukaan. Penelitian ini juga menggunakan **Indeks Labilitas Atmosfer** sebagai parameter pendukung untuk menentukan ambang batas fisis (_threshold_) kejadian hujan konvektif.

---

## 🛠️ Metodologi & Fitur Utama

### 1. Quality Control & Data Cleaning

Tahap awal melibatkan pembersihan data dari nilai anomali (_outliers_) yang tidak masuk akal secara fisis akibat kegagalan sensor atau kesalahan input.

- **Filter Batas Fisis:**
  - CAPE: $\le 5000 \text{ J/Kg}$
  - K-Index: $\le 60$
  - Lifted Index: $-15 \text{ s/d } 15$
  - SWEAT Index: $0 \text{ s/d } 600$
  - TPW: $\le 10 \text{ cm}$

### 2. Analisis Ambang Batas (KDE Intersection)

Menentukan nilai ambang batas objektif menggunakan metode **H. Huntrieser (1996)** dengan mencari titik perpotongan antara kurva distribusi kejadian hujan ($RR > 0$) dan tidak hujan ($RR = 0$).
![Grafik Distribusi KDE](threshold_analysis_final.png)

### 3. Korelasi Satelit (TBB vs RR)

Melakukan ekstraksi nilai TBB pada koordinat Bandara Ngurah Rai dan mengorelasikannya dengan data curah hujan aktual menggunakan metode korelasi Pearson.

---

## 📊 Hasil Analisis Ambang Batas (Final)

Berikut adalah nilai _threshold_ ($x_G$) yang berhasil dihitung dan akan digunakan sebagai acuan analisis fisis:

| Parameter        | Threshold       | Interpretasi Meteorologi                         |
| :--------------- | :-------------- | :----------------------------------------------- |
| **CAPE**         | **881.32 J/kg** | Energi konvektif minimal untuk pertumbuhan awan. |
| **K-Index**      | **29.39**       | Kelembapan lapisan menengah yang memicu hujan.   |
| **Lifted Index** | **-2.27**       | Batas awal ketidakstabilan atmosfer.             |
| **TPW**          | **5.12 cm**     | Kecukupan kandungan uap air di kolom udara.      |
| **SWEAT**        | **202.04**      | Potensi terjadinya cuaca signifikan.             |

---

## 📂 Struktur Data

- `df_indeks`: Data parameter labilitas atmosfer (Radiosonde).
- `df_rr`: Data curah hujan aktual (Automatic Rain Gauge).
- `df_final`: Dataset terintegrasi yang sudah melalui tahap _Quality Control_.

---

## 🚀 Cuplikan Kode Utama

```python
# Pembersihan Data Berdasarkan Batas Fisis
df_final = df_final[
    (df_final['CAPE (J/Kg)'] <= 5000) &
    (df_final['KI'] <= 60) &
    (df_final['LI'] >= -15) & (df_final['LI'] <= 15) &
    (df_final['TPW / Water (cm)'] <= 10)
].copy()

# Visualisasi Distribusi KDE
sns.kdeplot(data=df_final, x='KI', hue='Kategori_Hujan', cut=0)
```
