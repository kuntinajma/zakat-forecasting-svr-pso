# Peramalan Zakat BAZNAS RI dengan SVR-PSO dan Two-Stage Dynamic Multiplier

Kode dan data untuk penelitian peramalan penghimpunan zakat bulanan BAZNAS RI. Lonjakan zakat terjadi di sekitar Ramadan dan Idulfitri, yang tanggalnya bergeser setiap tahun dalam kalender Masehi. Penelitian ini menangani pergeseran itu dengan pengali berbasis kalender Hijriah, lalu memodelkan sisanya dengan Support Vector Regression (SVR) yang hiperparameternya dioptimasi Particle Swarm Optimization (PSO).

Penulis: Kunti Najma Jalia, Hidayatus Sibyan, Muhammad Fuat Asnawi (Teknik Informatika, Universitas Sains Al-Qur'an).

## Publikasi

Terbit di JIPI (Jurnal Ilmiah Penelitian dan Pembelajaran Informatika), terakreditasi SINTA 3, Vol. 11 No. 4 (2026):
*Zakat Collection Forecasting with Hijri Calendar-Based Temporal Modeling and Event-Driven Representation*.

- Artikel: https://jurnal.stkippgritulungagung.ac.id/index.php/jipi/article/view/10417
- DOI: https://doi.org/10.29100/jipi.v11i4.10417

## Isi repositori

| File | Keterangan |
|---|---|
| `Modelling.ipynb` | EDA, uji stasioneritas, rekayasa fitur, cross-validation, evaluasi holdout, dan peramalan 12 bulan |
| `ablasi.ipynb` | Studi ablasi, pembanding XGBoost, dan uji Wilcoxon |
| `diagnostik.ipynb` | VIF dan diagnostik residual |
| `data_zakat.xlsx` | Data penghimpunan zakat bulanan |

## Data

60 observasi bulanan, Januari 2021 sampai Desember 2025, dengan dua kolom: `date` dan `zakat` (rupiah). Rata-rata Rp42,69 miliar per bulan, terendah Rp15,04 miliar, tertinggi Rp128,71 miliar.

## Metode

1. **Label peristiwa.** Setiap bulan Masehi diberi label `normal`, `ramadan_only`, `eid_only`, atau `ramadan_eid` menurut kalender Hijriah (pustaka `hijridate`).
2. **Fitur.** `zakat_lag_12`, `rolling_min_3`, `rolling_min_6`, `rolling_mean_3`, `rolling_mean_6`, `year`, `month`. Fitur rolling hanya memakai bulan sebelumnya.
3. **Tahap 1, nilai ekspektasi.** Rata-rata 6 bulan normal terakhir dikalikan rasio kategori. Rasio adalah median antartahun dari zakat bulan peristiwa dibagi rata-rata bulan normal, dihitung dari data latih.

   | Kategori | Rasio |
   |---|---|
   | normal | 1,00 |
   | eid_only | 1,23 |
   | ramadan_only | 1,90 |
   | ramadan_eid | 3,04 |

4. **Tahap 2, koreksi.** SVR (kernel RBF) memprediksi rasio aktual terhadap ekspektasi. Prediksi akhir adalah rasio tersebut dikalikan nilai ekspektasi.
5. **Optimasi.** PSO dengan 30 partikel dan 100 iterasi mencari C, ε, dan γ. Fitness dihitung pada 25% bagian akhir data latih. Jika data latih kurang dari 20 baris, dipakai parameter bawaan SVR.

Hasil optimasi pada model akhir: C = 22,6444, ε = 0,4982, γ = 0,3817.

## Skema evaluasi

- Holdout: latih Januari 2022 sampai Februari 2025 (38 baris), uji Maret sampai Desember 2025 (10 baris). Tahun 2021 terpakai untuk lag 12 bulan.
- Cross-validation: 5 fold dengan jendela latih yang membesar.
- Pembanding: SVR kernel linear (C=1,0, ε=0,1) dan ARIMAX (0,1,1)(1,0,0)12 dengan dummy Ramadan dan Idulfitri.

## Hasil

### Holdout

| Model | MAPE | MAE (miliar) | RMSE (miliar) | R² |
|---|---|---|---|---|
| SVR linear | 21,55% | 11,23 | 13,25 | 0,6958 |
| ARIMAX | 12,45% | 8,00 | 12,57 | 0,7264 |
| SVR-PSO + Two-Stage | 10,07% | 5,46 | 6,19 | 0,9337 |

### Cross-validation (5 fold)

| Model | MAPE (rata-rata ± std) | R² (rata-rata) |
|---|---|---|
| SVR linear | 23,17% ± 10,76 | -0,8658 |
| ARIMAX | 21,88% ± 10,97 | 0,1786 |
| SVR-PSO + Two-Stage | 26,40% ± 10,36 | 0,2187 |

Pada cross-validation, MAPE model usulan lebih tinggi daripada kedua pembanding. Dua fold pertama hanya punya 8 dan 16 baris latih sehingga PSO tidak dijalankan.

### Ablasi (holdout)

| Varian | MAPE | R² |
|---|---|---|
| SVR-RBF + Two-Stage (tanpa PSO) | 9,63% | 0,9321 |
| SVR-PSO + Two-Stage | 10,07% | 0,9337 |
| XGBoost + Two-Stage | 18,81% | 0,8008 |
| SVR-PSO tanpa Two-Stage | 19,24% | -0,3448 |
| XGBoost tanpa Two-Stage | 32,25% | -0,1308 |

Perbaikan terbesar datang dari Two-Stage. Selisih dengan dan tanpa PSO kecil dan tidak signifikan (Wilcoxon p = 0,6152). Pada XGBoost, penambahan Two-Stage signifikan (p = 0,0322); pada SVR-PSO p = 0,0967.

### Diagnostik

- VIF ketujuh fitur di bawah 10 (tertinggi 6,78 pada `rolling_mean_3`).
- Residual data uji: Shapiro-Wilk p = 0,619, dan ACF lag 1 sampai 8 berada dalam batas 95%.

## Menjalankan

```bash
git clone https://github.com/kuntinajma/zakat-forecasting-svr-pso.git
cd zakat-forecasting-svr-pso
pip install numpy pandas matplotlib seaborn scipy scikit-learn statsmodels pyswarms xgboost hijridate openpyxl jupyter
jupyter notebook
```

Jalankan `Modelling.ipynb` lebih dulu, lalu `ablasi.ipynb`. `diagnostik.ipynb` berdiri sendiri. `Modelling.ipynb` menghasilkan `cv_summary.csv`, `cv_fold_details.csv`, `holdout_results.csv`, dan `forecast_12months.csv`. `ablasi.ipynb` memakai nilai C, ε, dan γ yang ditulis langsung di sel konfigurasi.

Versi pustaka tidak dikunci, jadi angka hasil bisa berbeda dari output yang tersimpan.

## Keterbatasan

- Data hanya 60 bulan dan data uji 10 bulan, sehingga daya uji statistik terbatas.
- Peramalan 12 bulan dilakukan berantai, sehingga galat dapat menumpuk. MAPE holdout tidak mewakili akurasi ramalan tersebut.

## Sitasi

```
Jalia, K. N., Sibyan, H., & Asnawi, M. F. (2026). Zakat collection forecasting with Hijri
calendar-based temporal modeling and event-driven representation. JIPI (Jurnal Ilmiah
Penelitian dan Pembelajaran Informatika), 11(4). https://doi.org/10.29100/jipi.v11i4.10417
```
