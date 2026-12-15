# 🌡️ Weather Forecasting: Prediksi Suhu 6 Jam ke Depan

Memprediksi suhu udara 6 jam ke depan dari data cuaca per jam menggunakan model linear terregularisasi, dengan strategi validasi kronologis untuk mencegah data leakage.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1X5pMROQwN9vfai6Z8Y2HBPQlwpuDkKe6?usp=sharing)

![Preview]([preview.png](https://github.com/DewansyahPixel/Weather_Forecasting_6h_Temperature/blob/main/preview.png))

## 🎯 Tujuan
Membangun model prediksi suhu `+6 jam` yang akurat dan mudah diinterpretasi, serta mengetahui fitur apa yang paling berpengaruh.

## 📊 Data
- 26.298 baris data cuaca per jam (mulai 1 Januari 2023), 15 kolom
- Fitur: suhu, kelembapan, tekanan, kecepatan dan arah angin, tutupan awan, radiasi matahari, curah hujan, titik embun, jarak pandang, kelembapan tanah, indeks UV
- Target: `target_temperature_6h_c`
- Missing value: sekitar 1–2% per kolom

## 🔎 Metodologi
1. **Preprocessing:** missing value diisi dengan interpolasi berbasis waktu, fitur dinormalisasi dengan `StandardScaler`
2. **Feature engineering:** fitur siklis jam (sin/cos), lag (1, 2, 3, 6, 24 jam) untuk suhu, kelembapan, dan radiasi matahari, serta rolling mean/std 6 jam
3. **Validasi:** pembagian kronologis 80:20 (21.019 data latih, 5.255 data validasi)
4. **Model:** Linear Regression, Ridge, Lasso, ElasticNet

## 📈 Hasil (data validasi)
| Model | RMSE (°C) | MAE (°C) | R² |
|---|---|---|---|
| ElasticNet | 0.8766 | 0.7013 | 0.8571 |
| Lasso | 0.8770 | 0.7016 | 0.8569 |
| Ridge | 0.8790 | 0.7038 | 0.8563 |
| Linear Regression | 0.8793 | 0.7040 | 0.8562 |

## 📌 Temuan Utama
- Suhu 6 jam sebelumnya (`temp_lag_6`) dan `feels_like_c` berkorelasi paling kuat dengan target
- Fitur lag dan siklis jam memberi pengaruh besar pada model linear
- Keempat model berperforma hampir sama, dengan error rata-rata sekitar 0,7 °C
- Error terbesar: prediksi terlalu rendah hingga 4,09 °C dan terlalu tinggi hingga 2,82 °C

## ⚠️ Keterbatasan
- Model linear kurang mampu menangkap perubahan cuaca ekstrem yang non-linear
- Nilai di luar batas wajar pada kelembapan dan kecepatan angin belum dibersihkan
- Performa bergantung pada kelengkapan histori data per jam

## 🛠 Tools
Python · Pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Google Colab
