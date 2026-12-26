# Peramalan Zakat BAZNAS RI dengan SVR-PSO dan Two-Stage Dynamic Multiplier

Kode dan data untuk penelitian peramalan penghimpunan zakat bulanan BAZNAS RI. Pola musimannya mengikuti kalender Hijriah, sehingga bulan Ramadan dan Idulfitri ditangani lewat pengali dua tahap (Two-Stage Dynamic Multiplier), lalu dimodelkan dengan Support Vector Regression yang hiperparameternya dioptimasi Particle Swarm Optimization.

Penulis: Kunti Najma Jalia, Hidayatus Sibyan, Muhammad Fuat Asnawi (Teknik Informatika, Universitas Sains Al-Qur'an).

## Publikasi

Sudah terbit di JIPI (Jurnal Ilmiah Penelitian dan Pembelajaran Informatika), terakreditasi SINTA 3, Vol. 11 No. 4 (2026):

Jalia, K. N., Sibyan, H., & Asnawi, M. F. *Zakat Collection Forecasting with Hijri Calendar-Based Temporal Modeling and Event-Driven Representation*.

- Artikel: https://jurnal.stkippgritulungagung.ac.id/index.php/jipi/article/view/10417
- DOI: https://doi.org/10.29100/jipi.v11i4.10417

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
