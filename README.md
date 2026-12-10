# Proyek Akhir: Menyelesaikan Permasalahan Human Resource Perusahaan Jaya Jaya Maju

## Business Understanding

Jaya Jaya Maju menghadapi permasalahan *employee attrition*, yaitu
kondisi ketika karyawan meninggalkan perusahaan. Attrition yang tinggi
berpotensi mengganggu operasional, meningkatkan biaya rekrutmen dan
pelatihan, serta menyebabkan hilangnya pengalaman dan pengetahuan
karyawan.

Proyek ini menganalisis data karyawan untuk mengukur attrition rate,
menemukan kelompok dengan tingkat attrition relatif tinggi, serta
membangun model klasifikasi yang dapat membantu tim Human Resources (HR)
memprioritaskan upaya retensi.

Analisis attrition dan pemodelan hanya menggunakan baris yang memiliki
label `Attrition`. Baris tanpa label tidak diasumsikan sebagai karyawan
yang bertahan.

### Permasalahan Bisnis

1.  Perusahaan membutuhkan gambaran terukur mengenai proporsi karyawan
    yang meninggalkan perusahaan.
2.  Perusahaan perlu mengetahui kelompok karyawan dengan attrition rate
    relatif tinggi berdasarkan karakteristik pekerjaan dan demografi
    yang tersedia.
3.  Tim HR membutuhkan informasi mengenai karakteristik yang berkaitan
    dengan attrition sebagai bahan evaluasi kondisi kerja dan program
    retensi.
4.  Perusahaan membutuhkan pendekatan berbasis data untuk membantu
    mengidentifikasi dan memprioritaskan karyawan yang berpotensi keluar
    agar tindak lanjut HR lebih terarah.

### Cakupan Proyek

1.  **Data understanding**
    -   Memahami struktur dataset dan memeriksa tipe data, nilai kosong,
        duplikasi, serta kolom konstan.
    -   Memisahkan data berlabel dan tanpa label pada fitur Attrition.
2.  **Exploratory Data Analysis (EDA)**
    -   Mengukur distribusi target dan attrition rate berdasarkan data
        berlabel.
    -   Menganalisis attrition rate berdasarkan `OverTime`,
        `MaritalStatus`, `JobLevel`, `BusinessTravel`, `Department`,
        `JobRole`, dan `StockOptionLevel`.
    -   Membandingkan distribusi fitur numerik berdasarkan status
        attrition.
4.  **Data preparation dan preprocessing**
    -   Menghapus kolom identitas dan kolom konstan dari fitur model yang tidak relevan.
    -   Membagi data menjadi training set dan testing set secara stratified.
    -   Menangani nilai kosong, melakukan scaling fitur numerik, dan
        encoding fitur kategorikal menggunakan `Pipeline` serta
        `ColumnTransformer`.
    -   Menangani ketidakseimbangan kelas.
    -   Menyiapkan dataset dashboard secara terpisah dengan nilai
        numerik dalam skala aslinya.
5.  **Modeling**
    -   Membandingkan algoritma Logistic Regression dan Random Forest.
    -   Menggunakan cross-validation dan hyperparameter tuning.
    -   Memilih model terbaik berdasarkan metrik evaluasi yang ditentukan.
6.  **Evaluation**
    -   Mengevaluasi performa model menggunakan data testing yang tidak terlibat dalam proses training.
    -   Mengukur precision, recall, F1-score, ROC-AUC, dan PR-AUC.
    -   Menganalisis confusion matrix dan trade-off threshold.
    -   Mengidentifikasi kontribusi prediktif fitur terhadap model.
7.  **Business dashboard dan artefak**
    -   Menyiapkan dataset untuk visualisasi.
    -   Membuat dashboard menggunakan Metabase.
    -   Menampilkan metrik dan karakteristik attrition yang relevan untuk departemen HR.
    -   Menyimpan model pipeline dan hasil evaluasi.

### Persiapan

**Sumber data**

Dataset *Employee Data* dari Dicoding:

-   URL:
    https://raw.githubusercontent.com/dicodingacademy/dicoding_dataset/refs/heads/main/employee/employee_data.csv
-   Total dataset: 1.470 baris.
-   Data dengan label `Attrition`: 1.058 baris.
-   Data tanpa label `Attrition`: 412 baris.

Perhitungan attrition rate dan pemodelan hanya menggunakan 1.058 baris
berlabel. Data tanpa label tidak digunakan untuk menghitung attrition rate maupun melatih model klasifikasi.

**Setup environment**

Pastikan Python versi 3.11.x dan Git telah terpasang. Docker Desktop diperlukan apabila ingin menjalankan Metabase secara lokal menggunakan Docker.

1.  Clone repository atau unduh folder proyek.
2.  Masuk ke direktori proyek.
3.  Buat virtual environment:
   
``` bash
python -m venv .venv
```

4.  Aktifkan virtual environment.

Windows:
``` 
.venv\Scripts\Activate
```

macOS/Linux:

``` bash
source .venv/bin/activate
```

5.  Periksa versi Python:

python --version

Pastikan versi yang digunakan adalah Python 3.11.x.

6.  Perbarui pip dan Install seluruh dependensi:

```
python -m pip install --upgrade pip
pip install -r requirements.txt
```

***Menjalankan script prediksi:***
Setelah model berhasil dibuat dan artefak model tersedia, jalankan:

```
python prediction.py data/employee_dashboard_data.csv
```

***Menjalankan Metabase dengan Docker***

Dashboard dibuat menggunakan Metabase yang dijalankan secara lokal
melalui Docker. Pastikan Docker Desktop aktif. Jika proyek memiliki
konfigurasi Docker Compose, jalankan:

```
docker pull metabase/metabase:v0.46.4
docker run -p 3000:3000 --name metabase metabase/metabase:v0.46.4
```

Akses Metabase melalui:
http://localhost:3000 
Akses dengan kredensial berikut:
- Email: root@gmail.com
- Password: root123

Untuk instalasi lokal baru, akun administrator dapat dibuat melalui proses konfigurasi awal Metabase. Gunakan kredensial yang telah dibuat pada saat konfigurasi.
Hubungkan Metabase dengan database yang digunakan dalam proyek. Sesuaikan host, port, database name, username, dan konfigurasi koneksi berdasarkan pengaturan aktual.
Jangan menyimpan password database maupun kredensial sensitif di repository publik.

**Struktur file proyek**

``` text
submission/
├── data/
│   └── employee_dashboard_data.csv
├── model/
│   └── attrition_model_artifact.joblib
├── reports/
│   ├── model_comparison.csv
│   ├── model_evaluation.csv
│   ├── permutation_importance.csv
│   ├── threshold_analysis.csv
│   └── test_predictions.csv
├── notebook_hr.ipynb
├── prediction.py
├── requirements.txt
└── README.md
```

## Business Dashboard

Business dashboard dibuat menggunakan **Metabase** untuk membantu departemen HR
mmemahami dan memantau kondisi employee attrition.

Dashboard berfokus pada informasi berikut:

-   **Employee overview:** ringkasan jumlah karyawan dan komposisi data
    berdasarkan status `Attrition`.
-   **Attrition rate:** persentase karyawan yang keluar dari keseluruhan
    data yang memiliki label.
-   **Attrition by Overtime:** perbandingan attrition rate antara karyawan yang melakukan lembur dan tidak.
-   **Attrition by Job Role:** identifikasi posisi pekerjaan dengan attrition rate relatif tinggi.
-   **Attrition by Department:** perbandingan attrition berdasarkan departemen.
-   **Attrition by Marital Status:** analisis attrition berdasarkan status pernikahan.
-   **Attrition by Job Level:** perbandingan attrition berdasarkan tingkat jabatan.
-   **Attrition by Business Travel:** analisis attrition berdasarkan frekuensi perjalanan bisnis.

Attrition rate dihitung dari 1.058 data berlabel. Sebanyak 412 baris
tanpa label tidak dimasukkan ke pembilang maupun penyebut.

## Conclusion

Berdasarkan analisis terhadap data karyawan, proyek ini berhasil mencapai tujuan utama yaitu:

1. Mengidentifikasi gambaran umum data, dimana dari hasil analisis EDA ditemukan:

    - **Jumlah data berlabel**: 1.058 karyawan.
    - **Jumlah data tanpa label**: 412 karyawan.
    - **Jumlah karyawan yang keluar**: 179 karyawan.
    - **Jumlah karyawan yang bertahan**: 879 karyawan.
    - **Attrition rate**: 16,92%.
    Dengan demikian, tingkat attrition pada data berlabel adalah 16,92%. Angka ini menjadi gambaran awal mengenai proporsi karyawan yang meninggalkan perusahaan berdasarkan data yang tersedia.

2. Mengidentifikasi kelompok karyawan dengan attrition rate relatif tinggi, yaitu meliputi

    - Karyawan yang melakukan **lembur (OverTime = Yes)** dengan nilai attrition sebesar 31,92%
    - Karyawan dengan status **Single** dengan nilai attrition sebesar 26,70%
    - Karyawan pada **JobLevel 1** dengan nilai attrition sebesar 27,41%
    - Karyawan yang sering melakukan **perjalanan bisnis (Travel_Frequently)** dengan nilai attrition sebesar 24,88%%
    - Karyawan pada departemen **Sales** dengan nilai attrition sebesar 20,69%
    - Karyawan dengan posisi **Sales Representative** dengan nilai attrition sebesar 43,10%
   Kelompok-kelompok tersebut dapat menjadi prioritas dalam evaluasi kebijakan dan program retensi perusahaan.

3. Mengidentifikasi faktor utama penyebab attrition

    Berdasarkan hasil analisis kelompok dan permutation importance, HR perlu memberikan perhatian terhadap aktivitas lembur, kepuasan kerja, kepuasan terhadap lingkungan kerja, posisi pekerjaan, serta hubungan karyawan dengan manajer saat ini. Beberapa fitur dengan nilai permutation importance tertinggi adalah:
   - **OverTime** dengan nilai importance sebesar 0,0670.
   - **JobRole** dengan nilai importance sebesar 0,0463.
   - **EnvironmentSatisfaction** dengan nilai importance sebesar 0,0370.
   - **JobSatisfaction** dengan nilai importance sebesar 0,0370.
   - **MaritalStatus** dengan nilai importance sebesar 0,0349.
   - **TotalWorkingYears** dengan nilai importance sebesar 0,0346.
   - **YearsWithCurrManager** dengan nilai importance sebesar 0,0296.
Hasil tersebut menunjukkan bahwa OverTime merupakan fitur dengan kontribusi tertinggi terhadap performa prediksi model. Selain itu, aspek kepuasan kerja, kepuasan terhadap lingkungan kerja, posisi pekerjaan, serta hubungan dengan manajer.

4. Membangun model prediktif yang akurat

Pada tahap modeling, Logistic Regression dan Random Forest dibandingkan
menggunakan cross-validation. Logistic Regression memperoleh F1-score sebesar **0,524768**, lebih tinggi daripada Random Forest sebesar **0,417071**, sehingga Logistic Regression dipilih sebagai model
terbaik.

Pada data uji sebanyak 212 baris, Logistic Regression dengan threshold
0,50 menghasilkan:

  Metrik                           Hasil
  --------------------------------------
 1. Accuracy                      73,11%
 2. Precision (kelas keluar)         36%
 3. Recall (kelas keluar)            75%
 4. F1-score (kelas keluar)       48,65%
 5. ROC-AUC                       81,94%
 5. PR-AUC (Average Precision)    56,81%

Secara keseluruhan, analisis dan model klasifikasi dapat membantu perusahaan memahami pola attrition dan menentukan prioritas program retensi. Hasilnya perlu dikombinasikan dengan evaluasi kondisi kerja, komunikasi dengan karyawan, dan pertimbangan HR.

### Rekomendasi Action Items (Optional)

-   **Evaluasi kebijakan lembur:** tinjau frekuensi, durasi, distribusi
    beban kerja, dan kompensasi lembur, terutama pada kelompok
    `OverTime = Yes`.
-   **Perkuat program retensi:** lakukan survei kepuasan kerja dan
    lingkungan kerja secara berkala, lalu tindak lanjuti temuan yang
    relevan.
-   **Evaluasi kelompok pekerjaan dengan attrition relatif tinggi:**
    telaah kondisi kerja, dukungan atasan, beban kerja, jalur karier,
    dan kebutuhan pengembangan, terutama pada kelompok seperti Sales
    Representative.
-   **Berikan dukungan bagi karyawan level awal:** evaluasi proses
    onboarding, pendampingan, pelatihan, dan kejelasan jenjang karier
    untuk karyawan `JobLevel = 1`.
-   **Gunakan dashboard untuk pemantauan berkala:** pantau attrition
    rate dan karakteristik kelompok agar perubahan pola dapat diketahui
    lebih awal.
-   **Gunakan model sebagai alat bantu, bukan keputusan otomatis:**
    tinjau prediksi risiko melalui percakapan retensi yang etis dan
    menjaga kerahasiaan data.
-   **Evaluasi model secara berkala:** pantau precision, recall, F1,
    ROC-AUC, dan PR-AUC menggunakan data terbaru. Sesuaikan threshold
    dengan kapasitas tindak lanjut HR dan validasi performa sebelum
    model digunakan secara operasional.
