# Proyek Pertama: Menyelesaikan Permasalahan Human Resources Perusahaan Jaya Jaya Maju

## Business Understanding

### Business Background

Jaya Jaya Maju merupakan salah satu perusahaan multinasional yang telah berdiri sejak tahun 2000. Ia memiliki lebih dari 1000 karyawan yang tersebar di seluruh penjuru negeri. Walaupun telah menjadi menjadi perusahaan yang cukup besar, Jaya Jaya Maju masih cukup kesulitan dalam mengelola karyawan. Hal ini berimbas tingginya attrition rate (rasio jumlah karyawan yang keluar dengan total karyawan keseluruhan) hingga lebih dari 10%.

Tingkat attrition yang berada di atas 10% menjadi perhatian manajemen karena dapat memberikan dampak terhadap keberlangsungan operasional perusahaan. Beberapa dampak yang berpotensi muncul antara lain:

- **Increased Recruitment Costs:** Tingginya pergantian karyawan menyebabkan perusahaan perlu mengeluarkan biaya tambahan untuk mencari, menyeleksi, merekrut, dan melatih tenaga kerja baru. Biaya tersebut mencakup pemasangan iklan lowongan, proses seleksi, onboarding, hingga pelatihan karyawan.
- **Reduced Employee Productivity:** Karyawan yang meninggalkan perusahaan dapat menyebabkan hilangnya pengalaman, pengetahuan, serta keterampilan yang sebelumnya mendukung aktivitas operasional. Informasi seperti `YearsAtCompany` dan `YearsWithCurrManager` dapat digunakan untuk memahami karakteristik masa kerja karyawan.
- **Decreased Employee Satisfaction:** Tingkat kepuasan kerja merupakan salah satu aspek yang perlu diperhatikan dalam mempertahankan karyawan. Indikator seperti `JobSatisfaction`, `WorkLifeBalance`, dan `EnvironmentSatisfaction` dapat membantu perusahaan mengidentifikasi kondisi kerja yang perlu dievaluasi.

Melihat kondisi tersebut, departemen Human Resources (HR) membutuhkan pendekatan berbasis data untuk memahami pola attrition, mengidentifikasi faktor-faktor yang berkaitan dengan keputusan karyawan untuk meninggalkan perusahaan, serta merumuskan strategi retensi yang lebih efektif.

### Business Problems

Berdasarkan latar belakang tersebut, terdapat beberapa permasalahan bisnis yang menjadi fokus utama proyek ini:

1. **Identifying Attrition Factors:** Mengidentifikasi karakteristik dan faktor-faktor yang memiliki keterkaitan dengan tingginya tingkat attrition, baik dari aspek demografis, pekerjaan, kepuasan kerja, maupun pendapatan.
2. **Evaluating Employee Satisfaction:** Menganalisis tingkat kepuasan karyawan berdasarkan indikator seperti `JobSatisfaction`, `WorkLifeBalance`, dan `EnvironmentSatisfaction`.
3. **Understanding Employee Attrition Patterns:** Menemukan pola attrition berdasarkan karakteristik karyawan, seperti usia, jarak tempat tinggal, frekuensi lembur, pendapatan bulanan, dan masa kerja.
4. **Developing an HR Monitoring Dashboard:** Menyediakan dashboard interaktif yang memungkinkan departemen HR memantau distribusi attrition dan mengevaluasi berbagai faktor yang berhubungan dengan pergantian karyawan.

Melalui analisis ini, perusahaan diharapkan mampu:

- Menekan tingkat attrition melalui tindakan pencegahan yang tepat.
- Mengembangkan kebijakan retensi karyawan berdasarkan hasil analisis data.
- Meningkatkan kepuasan kerja dan menjaga produktivitas perusahaan.

### Project Scope

Ruang lingkup pengerjaan proyek meliputi beberapa tahapan berikut:

1. **Data Exploration and Understanding**

   Melakukan eksplorasi terhadap dataset `employee_data.csv` untuk memahami struktur data, karakteristik karyawan, serta distribusi status attrition.

2. **Data Preparation**

   Melakukan pemeriksaan dan persiapan data, termasuk penanganan nilai kosong, penyesuaian tipe data, serta pemilihan atribut yang relevan untuk analisis.

3. **Attrition Factor Analysis**

   Menganalisis hubungan antara berbagai karakteristik karyawan dengan attrition, meliputi:
   - Monthly Income
   - Overtime
   - Job Satisfaction
   - Work-Life Balance
   - Age
   - Years at Company
   - Department
   - Job Role
   - Distance From Home

4. **Business Dashboard Development**

   Membangun dashboard menggunakan Metabase untuk menyajikan informasi HR dalam bentuk KPI, grafik, dan visualisasi interaktif sehingga hasil analisis lebih mudah dipahami oleh manajemen.

5. **Conclusion and Business Recommendations**

   Merangkum hasil analisis dan menyusun rekomendasi yang dapat digunakan perusahaan sebagai dasar pengambilan keputusan terkait peningkatan retensi karyawan.

---

## Data Preparation

### Dataset Source

Dataset yang digunakan dalam proyek ini berasal dari Dicoding Academy.

- **Dataset:** Employee Data
- **File:** `employee_data.csv`
- **Source:** [Dicoding Employee Dataset](https://github.com/dicodingacademy/dicoding_dataset/tree/main/employee)
- **Direct CSV:** [Download Employee Dataset](https://raw.githubusercontent.com/dicodingacademy/dicoding_dataset/refs/heads/main/employee/employee_data.csv)

Dataset berisi informasi karyawan, termasuk karakteristik demografis, pekerjaan, pendapatan, kepuasan kerja, dan status attrition.

### Data Processing

Tahapan persiapan data meliputi:

1. Memeriksa struktur dan kelengkapan dataset.
2. Mengidentifikasi nilai kosong dan data yang tidak sesuai.
3. Memastikan tipe data setiap atribut sesuai dengan kebutuhan analisis.
4. Memisahkan data berdasarkan status attrition yang diketahui.
5. Menyiapkan atribut yang relevan untuk analisis HR.
6. Membuat SQL Views di Supabase untuk mempermudah pengolahan dan penyajian data melalui Metabase.

### Database and Data Modeling

Proyek ini menggunakan Supabase sebagai penyimpanan data berbasis PostgreSQL.

Beberapa SQL Views yang disiapkan untuk mendukung analisis antara lain:

- `vw_hr_employee_analysis`
- `vw_hr_attrition_overview`
- `vw_hr_attrition_department`
- `vw_hr_attrition_overtime`
- `vw_hr_job_satisfaction`
- `vw_hr_worklife_balance`
- `vw_hr_age_group`
- `vw_hr_job_role`
- `vw_hr_tenure`

View tersebut digunakan untuk menyediakan sumber data yang lebih terstruktur dan konsisten bagi kebutuhan visualisasi dashboard.

---

## Tools and Technologies

Teknologi yang digunakan dalam proyek ini meliputi:

| Technology | Purpose |
|---|---|
| Python | Data exploration and analysis |
| Pandas | Data processing and manipulation |
| Scikit-learn | Machine learning preparation and evaluation |
| XGBoost | Predictive modeling |
| Supabase | PostgreSQL database management |
| SQL | Data transformation and analytical queries |
| Metabase | Business intelligence and dashboard visualization |
| Docker | Running Metabase locally |
| Jupyter Notebook / Google Colab | Data analysis environment |

---

## Business Dashboard

### Dashboard Overview

Dashboard HR Attrition Analysis dikembangkan menggunakan Metabase untuk membantu departemen HR memahami kondisi tenaga kerja serta memonitor faktor-faktor yang berkaitan dengan tingginya tingkat attrition di Jaya Jaya Maju.

Dashboard menyajikan informasi dalam bentuk KPI Cards, Bar Charts, Donut Charts, dan berbagai visualisasi lainnya agar informasi lebih mudah dipahami dan digunakan dalam proses pengambilan keputusan.

### Dashboard Components

Beberapa informasi utama yang disajikan dalam dashboard meliputi:

**1. HR Overview**

Menampilkan indikator utama kondisi karyawan, seperti:

- Total Employees
- Employees Left
- Employees Stayed
- Attrition Rate

**2. Attrition Distribution**

Menyajikan distribusi attrition berdasarkan karakteristik pekerjaan, antara lain:

- Attrition by Department
- Attrition by Overtime
- Employee Attrition Distribution

**3. Employee Risk Factors**

Menganalisis faktor-faktor yang berkaitan dengan attrition, seperti:

- Attrition by Job Satisfaction
- Attrition by Work-Life Balance
- Attrition Rate by Age Group
- Attrition Rate by Job Role
- Attrition Rate by Years at Company

**4. Workforce Analysis**

Memberikan gambaran tambahan mengenai karakteristik tenaga kerja berdasarkan:

- Monthly Income
- Business Travel
- Years at Company

**5. Employee Insights**

Menyajikan ringkasan analisis untuk membantu HR mengidentifikasi departemen dan kelompok karyawan yang membutuhkan perhatian lebih lanjut.

### Dashboard Access Tutorial

Dashboard dapat diakses melalui aplikasi Metabase yang dijalankan menggunakan Docker.

**Access Information:**

- Application: Metabase
- URL: `http://localhost:3000`
- Username: `root@mail.com`
- Password: `root123`

**How to Access:**

1. Pastikan Docker Desktop sudah berjalan.
2. Pastikan container Metabase dalam status Running.
3. Buka browser dan akses `http://localhost:3000`.
4. Masukkan username dan password yang telah dikonfigurasi.
5. Buka Collection **HR Attrition Analysis**.
6. Pilih dashboard **HR Attrition Analysis Dashboard**.

### Dashboard Backup

Untuk keperluan submission, database instance Metabase diekspor menggunakan Docker.

Perintah export:

```bash
docker cp metabase:/metabase.db/metabase.db.mv.db ./
```

File yang dihasilkan:

`metabase.db.mv.db`

File tersebut berisi konfigurasi aplikasi Metabase, termasuk dashboard, saved questions, dan collections.

---

## Conclusion

Berdasarkan proses analisis yang dilakukan, proyek ini bertujuan membantu Jaya Jaya Maju memahami permasalahan attrition melalui pendekatan berbasis data.

Beberapa poin utama yang menjadi perhatian dalam analisis adalah:

1. **Identifying Key Attrition Factors**

   Faktor seperti overtime, monthly income, dan masa kerja karyawan menjadi aspek penting untuk dievaluasi dalam memahami pola pergantian karyawan.

2. **Employee Satisfaction Analysis**

   Indikator kepuasan kerja dan keseimbangan kehidupan kerja dapat digunakan untuk mengidentifikasi kelompok karyawan yang memerlukan perhatian lebih dari departemen HR.

3. **Predictive Model Development**

   Model XGBoost digunakan dalam pengembangan pendekatan prediktif untuk memperkirakan kemungkinan attrition berdasarkan karakteristik karyawan. Berdasarkan hasil evaluasi model yang dilaporkan, diperoleh accuracy sebesar 84.94%.

4. **Business Dashboard Implementation**

   Dashboard Metabase menyediakan tampilan analisis yang terstruktur sehingga departemen HR dapat memantau berbagai indikator attrition dan memperoleh informasi yang mendukung pengambilan keputusan.

Secara keseluruhan, hasil proyek ini diharapkan dapat menjadi landasan bagi perusahaan dalam menyusun kebijakan pengelolaan sumber daya manusia yang lebih efektif.

---

## Business Recommendations

Berdasarkan ruang lingkup dan faktor-faktor yang dianalisis, berikut beberapa rekomendasi yang dapat dipertimbangkan oleh manajemen Jaya Jaya Maju:

### 1. Optimize Overtime Management

Perusahaan perlu mengevaluasi kebijakan lembur agar beban kerja karyawan tetap terkendali.

Langkah yang dapat dilakukan:

- Mengevaluasi distribusi beban kerja antarpegawai.
- Mengoptimalkan pengaturan jadwal kerja.
- Mempertimbangkan fleksibilitas waktu kerja.
- Melakukan pemantauan terhadap karyawan dengan frekuensi lembur tinggi.

### 2. Review Employee Compensation

Perusahaan dapat melakukan evaluasi terhadap struktur kompensasi untuk memastikan kesesuaiannya dengan tanggung jawab pekerjaan dan kondisi pasar tenaga kerja.

Langkah yang dapat dilakukan:

- Meninjau struktur gaji berdasarkan posisi dan level pekerjaan.
- Mengevaluasi kesesuaian kompensasi dengan pengalaman kerja.
- Mempertimbangkan program insentif dan penghargaan karyawan.

### 3. Strengthen New Employee Retention

Karyawan dengan masa kerja relatif singkat perlu mendapatkan dukungan yang memadai agar proses adaptasi dan pengembangan karier berjalan dengan baik.

Langkah yang dapat dilakukan:

- Mengembangkan program onboarding yang terstruktur.
- Menyediakan program mentoring.
- Melakukan evaluasi kepuasan kerja secara berkala.
- Memberikan kesempatan pengembangan keterampilan dan karier.

### 4. Improve Employee Satisfaction and Work-Life Balance

Perusahaan perlu menciptakan lingkungan kerja yang mendukung kesejahteraan karyawan.

Langkah yang dapat dilakukan:

- Melakukan survei kepuasan karyawan secara berkala.
- Mengevaluasi lingkungan kerja.
- Meningkatkan komunikasi antara karyawan dan manajemen.
- Mengembangkan program keseimbangan kehidupan kerja.

### 5. Utilize Data-Driven HR Monitoring

Perusahaan dapat memanfaatkan dashboard HR sebagai sarana pemantauan kondisi karyawan secara berkala.

Langkah yang dapat dilakukan:

- Memantau perubahan attrition rate.
- Mengidentifikasi departemen dengan tingkat attrition relatif tinggi.
- Mengevaluasi faktor-faktor yang berkaitan dengan keputusan karyawan untuk keluar.
- Menggunakan hasil model prediktif sebagai informasi pendukung dalam menentukan prioritas intervensi HR.

Dengan penerapan rekomendasi tersebut, Jaya Jaya Maju diharapkan dapat meningkatkan efektivitas pengelolaan karyawan, memperkuat strategi retensi, dan mengurangi tingkat attrition secara berkelanjutan.
