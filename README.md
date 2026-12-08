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
    -   Memisahkan data berlabel dan tanpa label.
    -   Mengukur distribusi target dan attrition rate berdasarkan data
        berlabel.
2.  **Exploratory Data Analysis (EDA)**
    -   Menganalisis attrition rate berdasarkan `OverTime`,
        `MaritalStatus`, `JobLevel`, `BusinessTravel`, `Department`,
        `JobRole`, dan `StockOptionLevel`.
    -   Membandingkan distribusi fitur numerik berdasarkan status
        attrition.
    -   Menggunakan uji chi-square untuk memeriksa hubungan fitur
        kategorikal dengan `Attrition`.
    -   Menginterpretasikan temuan sebagai asosiasi, bukan bukti
        sebab-akibat.
3.  **Data preparation dan preprocessing**
    -   Mengeluarkan kolom identitas dan kolom konstan dari fitur model.
    -   Membagi data menjadi data latih dan data uji secara stratified.
    -   Menangani nilai kosong, melakukan scaling fitur numerik, dan
        encoding fitur kategorikal menggunakan `Pipeline` serta
        `ColumnTransformer`.
    -   Menyiapkan dataset dashboard secara terpisah dengan nilai
        numerik dalam skala aslinya.
4.  **Modeling**
    -   Membandingkan Logistic Regression dan Random Forest.
    -   Melakukan pencarian parameter menggunakan `GridSearchCV` dan
        `StratifiedKFold`.
    -   Memilih model berdasarkan F1-score cross-validation.
5.  **Evaluation**
    -   Mengevaluasi model terpilih pada data uji yang tidak digunakan
        saat tuning.
    -   Mengukur precision, recall, F1-score, ROC-AUC, dan PR-AUC.
    -   Menganalisis confusion matrix dan trade-off threshold.
    -   Menggunakan permutation importance untuk mengukur kontribusi
        prediktif fitur terhadap model.
6.  **Business dashboard dan artefak**
    -   Menyiapkan data untuk visualisasi.
    -   Menyajikan metrik dan analisis attrition melalui Metabase.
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
berlabel. Data tanpa label tidak dihitung sebagai karyawan bertahan
maupun keluar.

**Setup environment**

Pastikan Python dan Docker Desktop sudah terpasang. Jalankan perintah
berikut dari direktori proyek.

1.  Membuat virtual environment:

``` bash
python -m venv .venv
```

2.  Mengaktifkan virtual environment.

Windows PowerShell:

``` powershell
.venv\Scripts\Activate.ps1
```

Windows Command Prompt:

``` cmd
.venv\Scripts\activate.bat
```

macOS/Linux:

``` bash
source .venv/bin/activate
```

3.  Membuat `requirements.txt` dengan dependensi berikut (atau gunakan
    file yang disertakan pada proyek):

``` text
numpy
pandas
matplotlib
seaborn
scipy
scikit-learn
joblib
jupyter
notebook
```

4.  Menginstal dependensi:

``` bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

5.  Menjalankan Jupyter Notebook:

``` bash
jupyter notebook
```

Buka notebook proyek melalui browser, lalu jalankan seluruh cell dari
awal hingga akhir.

**Struktur file proyek**

``` text
submission/
├── data/
│   ├── employee_data.csv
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

Dataset dapat diunduh dari URL sumber di atas. Notebook juga dapat
mengambil data langsung dari URL tersebut jika file lokal tidak
tersedia.

**Menjalankan Metabase dengan Docker**

Dashboard dibuat menggunakan Metabase yang dijalankan secara lokal
melalui Docker. Pastikan Docker Desktop aktif. Jika proyek memiliki
konfigurasi Docker Compose, jalankan:

``` bash
docker compose up -d
```

Kemudian buka Metabase melalui alamat lokal yang dikonfigurasi, umumnya:

``` text
http://localhost:3000
```

Hubungkan Metabase ke sumber data yang digunakan pada implementasi
proyek, misalnya database Supabase atau dataset yang telah dimuat ke
database. Sesuaikan host, port, nama database, username, dan konfigurasi
koneksi dengan pengaturan aktual. Jangan menyimpan password atau
kredensial database di README maupun repository publik. Gunakan
environment variables atau pengaturan rahasia yang sesuai.

> Catatan: detail koneksi database, konfigurasi Docker Compose, dan URL
> dashboard perlu disesuaikan dengan deployment aktual. Dashboard
> Metabase lokal tidak otomatis dapat diakses melalui internet.

## Business Dashboard

Business dashboard dibuat menggunakan **Metabase** untuk membantu tim HR
memantau kondisi attrition melalui visualisasi yang mudah dipahami.

Dashboard berfokus pada informasi berikut:

-   **Employee overview:** ringkasan jumlah karyawan dan komposisi data
    berdasarkan status `Attrition`.
-   **Attrition rate:** persentase karyawan yang keluar dari keseluruhan
    data yang memiliki label.
-   **Attrition berdasarkan karakteristik karyawan:** perbandingan
    attrition rate berdasarkan `OverTime`, `MaritalStatus`, `JobLevel`,
    `BusinessTravel`, `Department`, `JobRole`, dan `StockOptionLevel`.
-   **Distribusi karakteristik karyawan:** gambaran komposisi karyawan
    berdasarkan atribut yang tersedia.

Attrition rate dihitung dari 1.058 data berlabel. Sebanyak 412 baris
tanpa label tidak dimasukkan ke pembilang maupun penyebut.

**Akses dashboard**

-   URL dashboard:
    `[Tambahkan URL dashboard jika sudah dapat diakses oleh pengguna lain]`
-   Jika dashboard hanya berjalan secara lokal, akses melalui Metabase
    lokal, misalnya `http://localhost:3000`.

Sertakan tangkapan layar dashboard pada repository atau laporan proyek
agar hasil visualisasi tetap dapat ditinjau ketika dashboard lokal tidak
dapat diakses.

## Conclusion

Dari 1.058 data karyawan yang memiliki label `Attrition`, terdapat 179
karyawan yang keluar dan 879 karyawan yang bertahan. Dengan demikian,
attrition rate pada data berlabel adalah **16,92%**. Sebanyak 412 baris
lainnya tidak memiliki label sehingga tidak digunakan untuk menghitung
attrition rate maupun melatih model.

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
