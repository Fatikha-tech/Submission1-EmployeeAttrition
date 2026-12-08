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
    -   Menggunakan pengujian statistik (uji chi-square) untuk mengevaluasi hubungan antara fitur kategorikal dan `Attrition`.
4.  **Data preparation dan preprocessing**
    -   Menghapus kolom identitas dan kolom konstan dari fitur model yang tidak relevan.
    -   Membagi data menjadi training set dan testing set secara stratified.
    -   Menangani nilai kosong, melakukan scaling fitur numerik, dan
        encoding fitur kategorikal menggunakan `Pipeline` serta
        `ColumnTransformer`.
    -   Menangani ketidakseimbangan kelas menggunakan SMOTE pada data training saja.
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
python prediction.py data/employee_data_cleaned.csv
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
- Email: root@mail.com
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
│   └── attrition_pipeline.joblib
├── reports/
│   ├── model_evaluation.csv
│   ├── permutation_importance.csv
│   └── test_predictions.csv
├── notebook.ipynb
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

**Akses dashboard**

-   Dashboard hanya berjalan secara lokal, akses melalui Metabase
    lokal, yaitu `http://localhost:3000`.

## Conclusion

Berdasarkan analisis terhadap data karyawan yang memiliki label Attrition, diperoleh gambaran mengenai tingkat attrition dan karakteristik kelompok karyawan yang perlu mendapatkan perhatian dari departemen HR.

Ringkasan hasil analisis EDA:

-   **Jumlah data berlabel**: 1.058 karyawan.
-   **Jumlah data tanpa label**: 412 karyawan.
-   **Jumlah karyawan yang keluar**: 179 karyawan.
-   **Jumlah karyawan yang bertahan**: 879 karyawan.
-   **Attrition rate**: 16,92%.

Beberapa kelompok dengan attrition rate relatif tinggi adalah:

-   `OverTime = Yes`: **31,92%**, sedangkan `OverTime = No`: **10,79%**.
-   `MaritalStatus = Single`: **26,70%**.
-   `JobLevel = 1`: **27,41%**.
-   `BusinessTravel = Frequently`: **24,88%**.
-   `Department = Sales`: **20,69%**.
-   `JobRole = Sales Representative`: **43,10%**.
-   `StockOptionLevel = 0`: **25,69%**.

Uji chi-square menunjukkan hubungan yang signifikan secara statistik
antara `Attrition` dengan `OverTime`, `JobRole`, `JobLevel`,
`StockOptionLevel`, `MaritalStatus`, dan `BusinessTravel` pada tingkat
signifikansi 5%. Hubungan antara `Department` dan `Attrition` tidak
signifikan pada tingkat tersebut. Hasil ini menunjukkan asosiasi pada
dataset, bukan bukti bahwa karakteristik tersebut secara langsung
menyebabkan karyawan keluar.

Hasil evaluasi model:

Pada tahap modeling, Logistic Regression dan Random Forest dibandingkan
menggunakan cross-validation. Logistic Regression memperoleh F1
cross-validation sebesar **0,5412**, lebih tinggi daripada Random Forest
sebesar **0,4757**, sehingga Logistic Regression dipilih sebagai model
terbaik.

Pada data uji sebanyak 212 baris, Logistic Regression dengan threshold
0,50 menghasilkan:

  Metrik                          Hasil
  ---------------------------- --------
  Accuracy                         0,74
  Precision (kelas keluar)       0,3623
  Recall (kelas keluar)          0,6944
  F1-score (kelas keluar)        0,4762
  ROC-AUC                        0,8231
  PR-AUC (Average Precision)     0,5663

Threshold 0,70 menghasilkan F1 sebesar **0,506**, lebih tinggi
dibandingkan F1 sebesar 0,476 pada threshold 0,50. Sementara itu,
threshold 0,30 menghasilkan recall lebih tinggi, yaitu 0,833. Pemilihan
threshold perlu mempertimbangkan prioritas HR: menangkap sebanyak
mungkin karyawan yang berpotensi keluar atau mengurangi prediksi positif
yang keliru.

Berdasarkan permutation importance, fitur dengan kontribusi prediktif
tertinggi pada model adalah `OverTime`, `JobSatisfaction`,
`EnvironmentSatisfaction`, `JobRole`, dan `YearsWithCurrManager`. Hasil
ini menggambarkan kontribusi fitur terhadap performa model, bukan
hubungan sebab-akibat.

Secara keseluruhan, analisis dan model klasifikasi dapat membantu
perusahaan memahami pola attrition dan menentukan prioritas program
retensi. Prediksi model tidak boleh menjadi satu-satunya dasar
pengambilan keputusan terhadap karyawan. Hasilnya perlu dikombinasikan
dengan evaluasi kondisi kerja, komunikasi dengan karyawan, dan
pertimbangan HR.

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
