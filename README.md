# Peramalan Zakat BAZNAS RI dengan SVR-PSO dan Two-Stage Dynamic Multiplier

Kode dan data untuk penelitian peramalan penghimpunan zakat bulanan BAZNAS RI. Pola musimannya mengikuti kalender Hijriah, sehingga bulan Ramadan dan Idulfitri ditangani lewat pengali dua tahap (Two-Stage Dynamic Multiplier), lalu dimodelkan dengan Support Vector Regression yang hiperparameternya dioptimasi Particle Swarm Optimization.

Penulis: Kunti Najma Jalia, Hidayatus Sibyan, Muhammad Fuat Asnawi (Teknik Informatika, Universitas Sains Al-Qur'an).

## Isi

| File | Keterangan |
|---|---|
| `Modelling.ipynb` | Model utama dan perbandingan dengan ARIMAX dan SVR |
| `ablasi.ipynb` | Studi ablasi komponen model |
| `data_zakat.xlsx` | Penghimpunan zakat bulanan, Januari 2021 sampai Desember 2025 (kolom `date`, `zakat` dalam rupiah) |

## Menjalankan

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn statsmodels pyswarms xgboost hijridate openpyxl jupyter
jupyter notebook
```

Jalankan notebook dari folder ini agar `data_zakat.xlsx` terbaca. Versi pustaka tidak dikunci, jadi angka hasil bisa berbeda dari output yang tersimpan.
