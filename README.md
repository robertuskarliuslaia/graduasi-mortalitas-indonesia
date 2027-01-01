<img width="1650" height="999" alt="grafik grad L" src="https://github.com/user-attachments/assets/7aa4242f-4e59-4649-b37d-990602b4527e" />
# graduasi-mortalitas-indonesia
In the context of mortality, graduation aims to smooth out the probability-of-death values ​​derived from the processing of observational data. The Heligman-Pollard model is a parametric model capable of graduating mortality probabilities by representing human mortality through three primary components.
# Pemodelan Mortalitas Indonesia (2015–2019) & Simulasi Premi Asuransi Jiwa Berjangka

![Status](https://img.shields.io/badge/Status-Completed-success)
![Tools](https://img.shields.io/badge/Tools-Excel%20%7C%20Python%20%7C%20R-blue)

## 📌 Ringkasan Eksekutif (Business Problem)
Penetapan harga (*pricing*) produk asuransi jiwa membutuhkan estimasi probabilitas kematian ($q_x$) yang halus dan akurat. Data mortalitas mentah dari lapangan sering kali mengandung fluktuasi acak (*noise*) pada usia-usia tertentu. 

Proyek ini menganalisis data kependudukan dan kematian Indonesia periode **2015–2019** (usia 0–100 tahun) untuk menghasilkan kurva mortalitas yang halus menggunakan model parametrik **Heligman-Pollard**, serta mensimulasikan **premi bersih tahunan asuransi jiwa berjangka 10 tahun** untuk berbagai profil usia masuk dan jenis kelamin.

## 📊 Sumber Data
- **Dataset:** *World Population Prospects (WPP) 2024* — Perserikatan Bangsa-Bangsa (PBB).
- **Cakupan:** Jumlah kematian ($D_x$) dan populasi pertengahan tahun ($P_x$) Indonesia periode **2015–2019**, usia tunggal **0–100 tahun**, dipisahkan berdasarkan jenis kelamin (**Laki-laki** dan **Perempuan**).

## 🛠️ Metodologi & Alur Analisis
1. **Statistika Deskriptif & Eksplorasi Demografi:** Analisis pola kematian bayi, lonjakan kematian usia dewasa muda (*accident hump*), dan peningkatan kematian usia lanjut.
2. **Perhitungan Laju & Konversi Probabilitas:** Menghitung laju kematian sentral ($m_x$) dan mengonversinya menjadi probabilitas kematian kasar ($q_x$) menggunakan asumsi *Uniform Distribution of Deaths* (UDD).
3. **Estimasi Parameter & Graduasi Model:**
   - Inisialisasi parameter model Heligman-Pollard menggunakan *Ordinary Least Squares* (OLS).
   - Optimasi non-linear menggunakan algoritma **Levenberg-Marquardt** hingga mencapai konvergensi.
   - Evaluasi kehalusan kurva (*smoothness test*) menggunakan *sum of squared second differences* dan analisis komponen mortalitas.
4. **Valuasi & Simulasi Premi Asuransi:** Menghitung peluang bertahan hidup (${}_k p_x$), anuitas hidup, *Actuarial Present Value* (APV), dan premi bersih tahunan untuk asuransi jiwa berjangka 10 tahun dengan uang pertanggungan **Rp100.000.000**.

## 💡 Temuan Utama (Key Insights)
- **Pola Mortalitas Berdasarkan Usia:** Kurva $q_x$ graduasi berhasil menangkap tiga fase utama mortalitas (tinggi saat bayi, *accident hump* di usia dewasa muda, dan meningkat eksponensial di usia lanjut) sekaligus meredam fluktuasi acak data observasi.
- **Perbedaan Risiko Gender:** Tingkat mortalitas dan estimasi premi bersih tahunan untuk **perempuan secara konsisten lebih rendah dibandingkan laki-laki** pada seluruh skenario usia masuk.
- **Sensitivitas Usia Masuk:** Kenaikan usia masuk dari **25 tahun → 40 tahun → 55 tahun** meningkatkan beban premi tahunan secara signifikan seiring naiknya risiko kematian dalam rentang 10 tahun polis.

*(Tips: Sisipkan 2–3 gambar grafik terbaik di sini, misalnya: kurva $q_x$ observasi vs. graduasi skala logaritmik, grafik komponen Heligman-Pollard, dan diagram batang perbandingan premi bersih tahunan.)*

## 📂 Struktur Repositori
```text
├── data/               # Dataset WPP 2024 mentah & hasil olahan
├── notebooks/          # Skrip Python/R atau workbook Excel pemodelan
├── visualizations/     # Grafik perbandingan mx, qx, & simulasi premi
└── README.md           # Dokumentasi proyek
