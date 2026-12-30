# Smart Meeting Analyzer

**Sistem Ringkasan dan Analisis Topik Rekaman Rapat Berbasis Speech-to-Text**

## Deskripsi Proyek

Smart Meeting Analyzer merupakan aplikasi berbasis web yang dikembangkan untuk membantu proses pengolahan rekaman rapat menjadi informasi yang lebih terstruktur.

Sistem ini memanfaatkan teknologi Speech-to-Text untuk mengubah rekaman suara menjadi teks, kemudian melakukan preprocessing, ekstraksi fitur, analisis topik, dan peringkasan teks.

Hasil pengolahan disimpan menggunakan MongoDB dan ditampilkan melalui dashboard interaktif sehingga pengguna dapat melihat ringkasan rapat, topik pembahasan, serta melakukan pencarian arsip berdasarkan kata kunci.

## Tujuan

1. Mengubah rekaman rapat menjadi teks menggunakan Speech-to-Text.
2. Membersihkan teks hasil transkripsi melalui preprocessing.
3. Mengidentifikasi topik pembahasan menggunakan Topic Modeling.
4. Menghasilkan ringkasan otomatis dari hasil transkripsi.
5. Menyimpan hasil analisis ke dalam database NoSQL.
6. Menampilkan informasi melalui dashboard berbasis web.

## Fitur Utama

- Speech-to-Text menggunakan Whisper.
- Text preprocessing bahasa Indonesia.
- Ekstraksi fitur menggunakan TF-IDF.
- Topic Modeling menggunakan Latent Dirichlet Allocation (LDA).
- Extractive Text Summarization.
- Evaluasi transkripsi menggunakan Word Error Rate (WER).
- Penyimpanan data menggunakan MongoDB.
- REST API menggunakan Flask.
- Dashboard visualisasi hasil analisis.
- Pencarian arsip rapat berdasarkan kata kunci.

## Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| Python | Bahasa pemrograman |
| Google Colab | Lingkungan pengolahan data |
| Whisper | Speech-to-Text |
| NLTK | Text preprocessing |
| Sastrawi | Stemming bahasa Indonesia |
| Scikit-learn | TF-IDF dan LDA |
| MongoDB Atlas | Database NoSQL |
| Flask | Backend dan REST API |
| HTML, CSS, JavaScript | Antarmuka dashboard |
| Chart.js | Visualisasi data |

## Alur Sistem

1. Pengumpulan rekaman rapat.
2. Pemotongan audio menjadi beberapa bagian.
3. Transkripsi audio menggunakan Whisper.
4. Preprocessing teks.
5. Ekstraksi fitur menggunakan TF-IDF.
6. Analisis topik menggunakan LDA.
7. Pembuatan ringkasan teks.
8. Evaluasi hasil transkripsi menggunakan WER.
9. Penyimpanan hasil ke MongoDB.
10. Penyajian hasil melalui API dan dashboard.

## Struktur Repository

```text
smart-meeting-analyzer/
│
├── app.py
├── requirements.txt
├── README.md
├── .env.example
├── .gitignore
│
├── Smart_Meeting_Analyzer.ipynb
├── Audio_Processing_Whisper.ipynb
└── Text_Analysis_Modeling.ipynb
```

## Instalasi dan Penggunaan

### 1. Clone Repository

```bash
git clone https://github.com/eandika98-oss/smart-meeting-analyzer.git
```

### 2. Masuk ke Folder Proyek

```bash
cd smart-meeting-analyzer
```

### 3. Instalasi Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Konfigurasi MongoDB

Buat file `.env` pada folder utama proyek.

Isi dengan konfigurasi berikut:

```text
MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/?retryWrites=true&w=majority
```

Sesuaikan konfigurasi dengan akun MongoDB Atlas yang digunakan.

### 5. Jalankan Aplikasi

```bash
python app.py
```

### 6. Buka Dashboard

Akses melalui browser:

```text
http://127.0.0.1:5001
```

## API Endpoint

| Endpoint | Method | Fungsi |
|---|---|---|
| `/` | GET | Menampilkan dashboard |
| `/api/hasil-rapat` | GET | Mengambil hasil analisis rapat |
| `/api/pencarian?q=keyword` | GET | Mencari arsip rapat |

## Database

Sistem menggunakan MongoDB Atlas sebagai database NoSQL.

Nama database: `SmartMeetingAnalyzer`

Nama collection: `hasil_rapat`

Data yang disimpan meliputi:
- Judul rapat.
- Sumber rekaman.
- Jumlah bagian audio.
- Transkrip.
- Teks hasil preprocessing.
- Ringkasan rapat.
- Hasil analisis topik.
- Nilai Word Error Rate.
- Tanggal pemrosesan.

## Tim Pengembang

Proyek ini dikembangkan oleh kelompok mahasiswa sebagai bagian dari mata kuliah Pengolahan Data Tidak Terstruktur.

| Anggota | Tanggung Jawab |
|---|---|
| I Made Gede Adi Bawa | Pengolahan audio, Whisper, dan evaluasi WER |
| Ni Kadek Gita Ulandari | Text preprocessing, TF-IDF, LDA, dan summarization |
| I Kadek Edi Andika | MongoDB, Flask API, dashboard, dan integrasi sistem |

## Catatan

Hasil transkripsi dan ringkasan otomatis masih memerlukan pemeriksaan manusia, terutama untuk istilah khusus, nama, dan angka. Evaluasi WER dilakukan pada sampel transkripsi dan tidak mewakili seluruh rekaman.

---

**Smart Meeting Analyzer – Pengolahan Rekaman Rapat Menjadi Informasi Terstruktur.**
