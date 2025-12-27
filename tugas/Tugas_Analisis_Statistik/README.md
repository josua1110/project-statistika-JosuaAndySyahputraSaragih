# Tugas Analisis Statistik: Deskriptif, Korelasi, dan Regresi

## 1. Informasi Penyusun

- **Nama:** `Josua Andy Syahputra Saragih`
- **NIM:** `2515101126`
- **Program Studi:** `Ilmu Komputer B`
- **Mata Kuliah:** Statistika dan Probabilitas

---

## 2. Deskripsi Proyek

Dataset yang digunakan adalah `data_startup_saas.csv` yang berisi informasi tentang startup SaaS, termasuk pendapatan, biaya akuisisi pelanggan, nilai pelanggan, tingkat churn, dan kategori layanan.  

Variabel yang dianalisis meliputi:  
- `Pendapatan_Tahunan_Miliar_IDR` (pendapatan tahunan startup dalam miliar IDR)  
- `Biaya_Akuisisi_Pelanggan_Juta_IDR` (biaya untuk mendapatkan 1 pelanggan dalam juta IDR)  

Tujuan analisis:  
1. Memahami karakteristik data melalui **statistik deskriptif**.  
2. Menguji **normalitas** data.  
3. Menganalisis **korelasi** antara pendapatan dan biaya akuisisi.  
4. Membuat **model regresi linear sederhana** untuk memprediksi biaya akuisisi berdasarkan pendapatan.


---

## 3. Struktur Proyek

Proyek ini diorganisir ke dalam beberapa folder:
- `/data`: Berisi dataset mentah `data_startup_saas.csv`.
- `/scripts`: Berisi semua skrip R (`01_data_preparation.R` sampai `05_analisis_regresi.R`) yang digunakan untuk analisis.
- `/results`: Berisi output dari analisis, seperti plot histogram, boxplot, Q-Q plot, scatter plot, dan plot regresi linear.


---

## 4. Cara Menjalankan Analisis

Untuk mereproduksi hasil analisis ini, ikuti langkah-langkah berikut:

1. Pastikan Anda memiliki R dan RStudio terinstal.
2. Buka proyek R ini di RStudio.
3. Instal paket yang diperlukan dengan menjalankan perintah berikut di konsol R:
   ```R
   install.packages(c("tidyverse", "ggplot2", "corrplot"))
Jalankan skrip di dalam folder /scripts secara berurutan:

01_data_preparation.R → persiapan dan pembersihan data

02_analisis_deskriptif.R → statistik deskriptif

03_uji_asumsi.R → uji normalitas

04_analisis_korelasi.R → analisis korelasi

05_analisis_regresi.R → analisis regresi linear.

---

## 5. Hasil dan Interpretasi

Di bagian ini, mahasiswa diharapkan untuk menyajikan dan menginterpretasikan hasil dari setiap tahap analisis.

### 5.1. Statistik Deskriptif
- **Ukuran Pemusatan (Mean, Median, Modus):**
  - Mean = 31.88
  - Median = 31.30
  - Modus = 31.30
  - *Interpretasi:* Rata-rata pendapatan tahunan startup adalah sekitar 31.88 miliar IDR. Median dan modus cukup dekat dengan mean, menunjukkan distribusi data tidak terlalu miring.


- **Ukuran Sebaran (Standar Deviasi, Range, Kuartil):**
  - Standar Deviasi = 19.79
  - Range = 1.00 – 66.89
  - Kuartil / Ringkasan 5 Angka: Min = 1.00, Q1 = 14.31, Median = 31.30, Q3 = 49.04, Max = 66.89
  - *Interpretasi:* Data menunjukkan variasi yang cukup besar (SD 19.79). Jarak antara kuartil menunjukkan distribusi data menyebar, dengan beberapa nilai ekstrem dekat Max.


- **Visualisasi (Histogram/Boxplot):**
  - Histogram:
    ![Histogram](results/histogram_Pendapatan_Tahunan_Miliar_IDR.png)
    *Interpretasi:* Bentuk distribusi agak miring ke kanan, menunjukkan beberapa nilai tinggi (outlier) memengaruhi distribusi. Garis merah menunjukkan mean = 31.88.
  - Boxplot:
    ![Boxplot](results/boxplot_Pendapatan_Tahunan_Miliar_IDR.png)
    *Interpretasi:* Boxplot menegaskan ada beberapa outlier di atas kuartil ketiga. Sebagian besar data terpusat di bawah Q3 (49.04).


### 5.2. Uji Normalitas
- **Hasil Uji Shapiro-Wilk:**
  - W = 0.94664, p-value = 1.497e-14  
  - *Interpretasi:* Karena p-value ≤ 0.05, **data Pendapatan_Tahunan_Miliar_IDR kemungkinan besar tidak terdistribusi normal**.
- **Plot Q-Q:**
  - ![Q-Q Plot](results/qqplot_Pendapatan_Tahunan_Miliar_IDR.png)  
  - *Interpretasi:* Titik-titik pada Q-Q Plot menyimpang dari garis lurus, mendukung hasil Shapiro-Wilk bahwa data tidak normal.


### 5.3. Analisis Korelasi
- **Nilai Koefisien Korelasi:**
  - r = 0.996, p-value = 0  
  - *Interpretasi:* Korelasi antara **Pendapatan_Tahunan_Miliar_IDR** dan **Biaya_Akuisisi_Pelanggan_Juta_IDR** **positif kuat** dan signifikan secara statistik.
- **Visualisasi (Scatter Plot):**
  - ![Scatter Plot](results/scatterplot_Pendapatan_Tahunan_Miliar_IDR_vs_Biaya_Akuisisi_Pelanggan_Juta_IDR.png)
  - *Interpretasi:* Pola titik menunjukkan tren naik yang jelas; garis merah menunjukkan hubungan linear yang kuat.


### 5.4. Analisis Regresi
- **Persamaan Model:**
  - Biaya_Akuisisi_Pelanggan_Juta_IDR = 1.37 + 1.01 * Pendapatan_Tahunan_Miliar_IDR
  - *Interpretasi:*
    - Intercept (b0) = 1.37 → Nilai prediksi Biaya_Akuisisi_Pelanggan_Juta_IDR ketika Pendapatan_Tahunan_Miliar_IDR = 0.
    - Slope (b1) = 1.01 → Setiap kenaikan 1 miliar pada Pendapatan_Tahunan_Miliar_IDR, Biaya_Akuisisi_Pelanggan diprediksi naik sebesar 1.01 juta.
- **Evaluasi Model:**
  - Adjusted R-squared = 0.991 (99.1%)
  - *Interpretasi:* 99.1% variasi pada Biaya_Akuisisi_Pelanggan_Juta_IDR dapat dijelaskan oleh Pendapatan_Tahunan_Miliar_IDR melalui model ini.
- **Visualisasi Garis Regresi:**
  - ![Plot Regresi](results/plot_regresi_Pendapatan_Tahunan_Miliar_IDR_vs_Biaya_Akuisisi_Pelanggan_Juta_IDR.png)
  - *Interpretasi:* Garis regresi menunjukkan tren positif antara Pendapatan_Tahunan_Miliar_IDR dan Biaya_Akuisisi_Pelanggan_Juta_IDR. Data mengikuti pola linear yang kuat.

---


## 6. Kesimpulan

1. **Statistik Deskriptif:**  
   - Pendapatan_Tahunan_Miliar_IDR memiliki rata-rata 31.88 miliar, median 31.30 miliar, dan modus 15 miliar.  
   - Standar deviasi 19.79 miliar dan rentang 1 – 66.89 miliar.  
   - Histogram dan boxplot menunjukkan distribusi data miring (skewed) dan terdapat beberapa pencilan (outliers).

2. **Uji Normalitas:**  
   - Hasil Shapiro-Wilk (p-value = 1.497e-14) menunjukkan bahwa data Pendapatan_Tahunan_Miliar_IDR **tidak terdistribusi normal**.  
   - Q-Q Plot mendukung kesimpulan ini karena titik-titik menyimpang dari garis lurus.

3. **Analisis Korelasi:**  
   - Terdapat korelasi positif kuat antara Pendapatan_Tahunan_Miliar_IDR dan Biaya_Akuisisi_Pelanggan_Juta_IDR (r = 0.996, p-value = 0).  
   - Artinya, semakin tinggi pendapatan tahunan, semakin besar biaya akuisisi pelanggan, dan hubungan ini signifikan secara statistik.

4. **Analisis Regresi:**  
   - Persamaan regresi: Biaya_Akuisisi_Pelanggan_Juta_IDR = 1.37 + 1.01 * Pendapatan_Tahunan_Miliar_IDR  
   - Adjusted R-squared = 0.991 → 99.1% variasi Biaya_Akuisisi_Pelanggan_Juta_IDR dapat dijelaskan oleh Pendapatan_Tahunan_Miliar_IDR.  
   - Garis regresi mengikuti pola data dengan baik, mendukung kekuatan dan arah hubungan yang teridentifikasi pada analisis korelasi.

**Kesimpulan Utama:**  
Pendapatan tahunan startup SaaS sangat memengaruhi biaya akuisisi pelanggan. Model regresi sederhana ini dapat digunakan untuk memprediksi biaya akuisisi berdasarkan pendapatan tahunan, meskipun data tidak terdistribusi normal.

