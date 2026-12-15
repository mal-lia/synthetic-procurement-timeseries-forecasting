# Perbandingan Linear Regression dan SARIMA pada Dua Dataset Sintetis Bertema Procurement

Proyek ini membandingkan dua metode peramalan deret waktu, Linear Regression dan SARIMA, terhadap tolok ukur Seasonal Naive (s = 12) pada dua dataset sintetis bulanan. Konteks procurement hanya menjadi inspirasi skenario sintetis, bukan sumber data aktual.

**Pernyataan data dan privasi.** Seluruh dataset dan hasil di repository ini bersifat sintetis. Dataset V2 dibangkitkan dari parameter hipotetis yang tertulis di notebook. Proyek ini tidak memuat, menyalin, mengolah, mengkalibrasi, atau merekonstruksi transaksi, metadata, skema database, profil agregat, maupun data internal organisasi atau perusahaan mana pun. Dataset ini bukan representasi faktual dari perusahaan atau tempat magang tertentu.

## Tujuan

1. Membandingkan performa Linear Regression dan SARIMA terhadap Seasonal Naive pada dua pola deret waktu sintetis.
2. Mengamati perbedaan tren, variasi, pola musiman, dan autokorelasi, serta memeriksa residual SARIMA dengan uji Ljung-Box.
3. Mengevaluasi hasil peramalan dengan MAE, RMSE, MASE, dan MAPE pada periode uji yang sama.
4. Menghasilkan contoh prediksi 12 bulan ke depan dan visualisasi 300 DPI untuk poster ilmiah.

## Dataset

| Dataset | Isi | Cara pembentukan |
|---|---|---|
| V1, Synthetic Independent | 180 observasi bulanan, Januari 2009 sampai Desember 2023 | Baseline sintetis yang sudah ada sebelumnya. Ke-180 angkanya ditulis langsung di notebook dan **tidak** dibangkitkan dengan seed. |
| V2, Procurement-Inspired Synthetic | 180 observasi bulanan, Januari 2009 sampai Desember 2023 | Dibangkitkan dengan seed tetap (`20261110`) dari tren linier, indeks musiman hipotetis, gangguan AR(1), noise, dan perubahan level skenario (+22 unit mulai bulan ke-109). |

Kedua dataset memakai satu variabel hitungan sintetis (`SyntheticEventCount`) dalam satuan unit aktivitas sintetis. Nilainya bukan jumlah transaksi aktual. Pola musiman dan perubahan level pada V2 adalah keputusan desain untuk skenario demonstrasi, bukan klaim tentang pola procurement yang benar-benar terjadi.

## Metode

1. **Prapemrosesan.** Parsing periode bulanan dan statistik deskriptif.
2. **Stasioneritas.** Uji ADF dan KPSS pada level dan first difference.
3. **Pembagian data.** Kronologis tanpa pengacakan: 80% awal untuk latih (144 bulan, Januari 2009 sampai Desember 2020) dan 20% akhir untuk uji (36 bulan, Januari 2021 sampai Desember 2023).
4. **Seasonal Naive (tolok ukur).** Mengulang pola 12 bulan terakhir data latih.
5. **Linear Regression.** Indeks waktu linier dan 11 variabel dummy bulan.
6. **SARIMA.** Memilih satu dari empat kandidat orde dengan AIC terkecil pada data latih saja.
7. **Strategi prediksi.** Semua model memprediksi 36 bulan sekaligus dari akhir data latih, tanpa memakai nilai aktual data uji.
8. **Evaluasi.** MAE, RMSE, MAPE, dan MASE pada periode uji yang sama. Penyebut MASE adalah MAE Seasonal Naive (selisih dengan nilai 12 bulan sebelumnya) pada data latih.
9. **Diagnosis residual.** Uji Ljung-Box pada lag 12 untuk residual SARIMA. Residual awal (`d + D × s` = 13 observasi) berasal dari inisialisasi filter dan dibuang, derajat bebas uji disesuaikan dengan jumlah parameter ARMA.
10. **Prediksi tambahan.** 12 bulan setelah periode data, dengan model yang dilatih ulang pada seluruh observasi.

## Ringkasan hasil

Angka berikut dapat direproduksi dengan menjalankan notebook. Nilai MAE dan RMSE dalam unit aktivitas sintetis.

| Dataset | Model | MAE | RMSE | MASE | MAPE (%) |
|---|---|---|---|---|---|
| V1 | Linear Regression | **20,758** | **25,137** | **0,818** | **5,162** |
| V1 | Seasonal Naive | 23,778 | 28,231 | 0,937 | 5,652 |
| V1 | SARIMA(0,1,1)(0,1,1)[12] | 26,096 | 31,039 | 1,028 | 6,054 |
| V2 | SARIMA(1,1,1)(0,1,1)[12] | **11,334** | **14,310** | **0,607** | **2,741** |
| V2 | Linear Regression | 11,370 | 14,486 | 0,609 | 2,751 |
| V2 | Seasonal Naive | 21,778 | 26,281 | 1,167 | 5,270 |

- Di V1, Linear Regression menghasilkan kesalahan terendah. SARIMA (MASE 1,028) tidak mengungguli Seasonal Naive (0,937) karena memprediksi terlalu rendah: rata-rata selisih aktual dikurangi prediksi naik dari +4,9 (2021) ke +30,1 (2022) dan +40,7 (2023).
- Di V2, SARIMA unggul tipis atas Linear Regression (MAE 11,334 dan 11,370). Keduanya memangkas kesalahan Seasonal Naive hampir separuh.
- **Uji Ljung-Box lag 12.** Setelah residual awal dibuang, residual SARIMA memenuhi syarat white noise (p = 0,902 di V1 dan p = 0,989 di V2). Bila 13 residual awal ikut diuji, p-value tampak sangat kecil (0,0038 di V1 dan 0,0000245 di V2), tetapi itu akibat nilai inisialisasi dan bukan autokorelasi sisa yang sebenarnya. Kedua versi tersimpan di `results/adw_sarima_ljungbox_v1_v2.csv`.
- Hasil ini hanya berlaku untuk dua seri sintetis ini dan tidak dapat digeneralisasi ke seluruh kasus peramalan.

## Struktur repository

```
synthetic-procurement-timeseries-forecasting/
├── README.md
├── .gitignore
├── requirements.txt
├── notebooks/
│   └── 01_perbandingan_linear_regression_sarima.ipynb
├── data/
│   ├── synthetic_v1_independent.csv
│   └── synthetic_v2_procurement_inspired.csv
└── results/
    ├── adw_descriptive_summary_v1_v2.csv
    ├── adw_stationarity_adf_kpss_v1_v2.csv
    ├── adw_model_comparison_complete_v1_v2.csv
    ├── adw_forecast_bias_by_year_v1_v2.csv
    ├── adw_sarima_ljungbox_v1_v2.csv
    ├── adw_forecast_12_months_v1_v2.csv
    └── figures/
        ├── 01_data_aktual_deret_waktu_bulanan.png
        ├── 02_prediksi_v1_300dpi.png
        ├── 03_prediksi_v2_300dpi.png
        └── kotak/   (visual ringkas untuk kotak poster, latar transparan)
```

## Cara menjalankan

**Opsi A: JupyterLite.**
1. Buka JupyterLite yang dipakai untuk perkuliahan.
2. Unggah `notebooks/01_perbandingan_linear_regression_sarima.ipynb`.
3. Jalankan semua sel dari atas ke bawah.
4. File CSV muncul di direktori kerja JupyterLite dan grafik di folder `figures/`. Notebook mencoba memasang `statsmodels` lewat `piplite` bila belum tersedia, dan keberhasilannya bergantung pada konfigurasi deployment.

**Opsi B: Python lokal.**
```
python -m pip install -r requirements.txt
jupyter notebook
```
Buka notebook di folder `notebooks/` lalu jalankan semua sel. File CSV dan folder `figures/` tersimpan di direktori kerja notebook. Salinan hasil yang dipakai pada poster ada di folder `results/`.

## Batasan

- Dataset berupa data sintetis untuk demonstrasi metode, bukan data empiris.
- Parameter V2 dirancang secara hipotetis dan tidak ditaksir dari data organisasi mana pun.
- Evaluasi memakai satu pembagian kronologis (80:20) tanpa validasi bergulir (rolling-origin).
- Linear Regression hanya memakai tren linier dan dummy bulan. Hubungan nonlinier dan peubah eksogen belum dimodelkan.
- Pemilihan SARIMA hanya mempertimbangkan empat kandidat orde.
- Prediksi 12 bulan adalah ilustrasi pada seri sintetis, bukan proyeksi aktivitas organisasi nyata.

## Reproducibility

Seed V2 adalah `20261110`. Dengan versi library dan konfigurasi yang sama, V2 dibangkitkan ulang secara konsisten, sedangkan V1 adalah angka tetap di notebook. Notebook menyimpan dataset, statistik deskriptif, hasil ADF/KPSS, evaluasi model lengkap (MAE, RMSE, MASE, MAPE, termasuk Seasonal Naive), arah kesalahan per tahun, uji Ljung-Box, prediksi 12 bulan, dan grafik 300 DPI.

## Lisensi

Belum ada lisensi open-source yang diberikan. Kode dan materi di repository ini dapat dilihat, tetapi hak penggunaan ulang mengikuti ketentuan hak cipta pemilik repository sampai lisensi ditambahkan.
