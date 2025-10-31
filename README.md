# 📚 Dataset Putusan Pengadilan Narkotika dan Psikotropika

[![License: Public Domain](https://img.shields.io/badge/License-Public%20Domain-brightgreen.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![Dataset Size](https://img.shields.io/badge/Documents-55-blue.svg)](Dataset/)
[![Court](https://img.shields.io/badge/Pengadilan-Negeri%20Bekasi-orange.svg)](https://putusan3.mahkamahagung.go.id/)

## 👨‍🎓 Informasi Mahasiswa

| Informasi       | Detail                                         |
| --------------- | ---------------------------------------------- |
| **Nama**        | Wempy Aditya Wiryawan                          |
| **NIM**         | 202210370311058                                |
| **Kelas**       | Temu Kembali Informasi B                       |
| **Universitas** | Universitas Muhammadiyah Malang                |
| **Mata Kuliah** | Temu Kembali Informasi (Information Retrieval) |
| **Tugas**       | UTS - Akuisisi Dataset Putusan Pengadilan      |

---

## 📖 Deskripsi Dataset

Dataset ini merupakan kumpulan putusan pengadilan dalam kategori **Pidana Khusus** dengan klasifikasi **Narkotika dan Psikotropika** dari **Pengadilan Negeri Bekasi**. Dataset dikumpulkan dari [Direktori Putusan Mahkamah Agung RI](https://putusan3.mahkamahagung.go.id/direktori.html) sebagai bagian dari tugas mata kuliah Temu Kembali Informasi.

### 🎯 Tujuan Pengumpulan Dataset

Dataset ini dikumpulkan untuk:

- Mendukung penelitian dalam domain **Information Retrieval** (Temu Kembali Informasi)
- Menyediakan sumber data legal yang **terbuka dan tidak terikat HaKI**
- Memfasilitasi analisis pola putusan terkait kasus narkotika
- Menjadi bahan pembelajaran untuk pengolahan dokumen legal

---

## 📊 Statistik Dataset

| Kategori           | Jumlah/Keterangan                          |
| ------------------ | ------------------------------------------ |
| **Total Dokumen**  | 55 putusan                                 |
| **Pengadilan**     | Pengadilan Negeri Bekasi                   |
| **Periode**        | 2024 - 2025                                |
| **Jenis Kasus**    | Pidana Khusus - Narkotika dan Psikotropika |
| **Format File**    | PDF                                        |
| **Status Putusan** | Belum Berkekuatan Hukum Tetap              |

### 📈 Distribusi Tahun Putusan

- **Tahun 2024**: 27 putusan
- **Tahun 2025**: 28 putusan

### ⚖️ Rentang Vonis Pidana

Berdasarkan analisis 55 putusan yang dikumpulkan:

- **Pidana Penjara**: Berkisar antara 2 tahun hingga seumur hidup
- **Denda**: Mayoritas berkisar Rp 800 juta - Rp 1 miliar
- **Pidana Subsidair**: Umumnya 2-6 bulan penjara apabila denda tidak dibayar

### 🔍 Jenis Tindak Pidana yang Tercakup

Dataset mencakup berbagai jenis tindak pidana terkait narkotika:

1. **Kepemilikan/Penguasaan** Narkotika Golongan I
2. **Jual Beli** dan Menjadi Perantara Narkotika
3. **Permufakatan Jahat** dalam Tindak Pidana Narkotika
4. **Penyalahgunaan** Narkotika dan Psikotropika
5. **Impor** Narkotika Golongan I
6. **Peredaran** Obat Keras dan Psikotropika

---

## 📁 Struktur Repository

```
submit-github/
│
├── Dataset/
│   ├── Narkotika.zip                 # Arsip 55 dokumen PDF putusan
│   └── Pdf/                          # Folder berisi 55 file PDF
│       ├── 5_Pid.Sus_2025_PN.pdf
│       ├── 15_Pid.Sus_2025_PN.pdf
│       ├── 22_Pid.Sus_2025_PN.pdf
│       └── ... (52 file lainnya)
│
├── Overview/
│   ├── Overview.xlsx                 # Ringkasan dataset dalam Excel
│   └── Overview.csv           # Ringkasan dataset dalam CSV
│
└── README.md                         # Dokumentasi ini
```

---

## 📋 Struktur Data Overview

File `Overview.xlsx` berisi ringkasan dengan kolom-kolom berikut:

| No  | Kolom                 | Deskripsi                                 |
| --- | --------------------- | ----------------------------------------- |
| 1   | **NO**                | Nomor urut data                           |
| 2   | **NO PUTUSAN**        | Nomor registrasi putusan pengadilan       |
| 3   | **LEMBAGA PERADILAN** | Nama pengadilan yang mengeluarkan putusan |
| 4   | **barang_bukti**      | Daftar barang bukti yang disita           |
| 5   | **amar_putusan**      | Isi putusan hakim (vonis dan hukuman)     |
| 6   | **tahun_putusan**     | Tahun putusan dijatuhkan                  |
| 7   | **terdakwa**          | Nama terdakwa dalam perkara               |
| 8   | **URL**               | Link ke halaman putusan di website MA     |
| 9   | **PDF_URL**           | Link download langsung file PDF           |
| 10  | **FILENAME**          | Nama file PDF yang disimpan               |

---

## 💡 Contoh Penggunaan Dataset

### 1️⃣ Information Retrieval

Dataset ini dapat digunakan untuk:

- Membangun sistem pencarian dokumen legal
- Implementasi algoritma ranking (TF-IDF, BM25)
- Analisis relevansi dokumen
- Query expansion dan relevance feedback

### 2️⃣ Text Mining & NLP

- Named Entity Recognition (NER) untuk ekstraksi informasi terdakwa, barang bukti, dll
- Text classification berdasarkan jenis narkotika
- Sentiment analysis terhadap putusan hakim
- Ekstraksi pola vonis berdasarkan jenis kasus

### 3️⃣ Legal Analytics

- Analisis tren putusan narkotika di Pengadilan Negeri Bekasi
- Korelasi antara berat barang bukti dengan vonis
- Pola putusan berdasarkan jenis narkotika (Ganja, Sabu, Ekstasi, dll)
- Studi komparasi vonis antar tahun

### 4️⃣ Machine Learning

- Training model klasifikasi jenis tindak pidana
- Prediksi vonis berdasarkan barang bukti
- Clustering dokumen putusan serupa
- Feature extraction dari teks legal

---

## 🔬 Contoh Analisis Awal

### Jenis Narkotika yang Paling Banyak Muncul

Berdasarkan analisis barang bukti:

1. **Metamfetamina (Shabu-shabu)** - Kasus terbanyak
2. **Ganja (Cannabis)** - Peringkat kedua
3. **Ekstasi/MDMA** - Beberapa kasus
4. **Tembakau Sintetis** - Muncul dalam beberapa putusan
5. **Psikotropika (Pil)** - Beberapa kasus dengan ribuan butir

### Modus Operandi yang Teridentifikasi

- Jual beli melalui perantara (modus dominan)
- Kepemilikan untuk peredaran
- Permufakatan jahat (sindikat)
- Impor narkotika
- Penguasaan dalam jumlah besar

### Barang Bukti Tambahan yang Sering Disita

- Handphone (hampir semua kasus)
- Timbangan digital
- Tas/wadah penyimpanan
- Uang hasil transaksi
- Kendaraan (sepeda motor)

---

## 📥 Cara Download Dataset

### Option 1: Clone Repository

```bash
git clone https://github.com/wempy-aditya/tugas-mk-information-retrieval-tugas2-uts.git
cd tugas-mk-information-retrieval-tugas2-uts
```

### Option 2: Download ZIP

1. Klik tombol **Code** di halaman repository
2. Pilih **Download ZIP**
3. Ekstrak file yang didownload

### Option 3: Download Dataset Langsung

```bash
# Extract Narkotika.zip
unzip Dataset/Narkotika.zip -d Dataset/Pdf/
```

---

## 🛠️ Tools & Teknologi yang Direkomendasikan

### Untuk Information Retrieval:

- **Python**: NLTK, Gensim, spaCy
- **Apache Lucene/Solr**: Full-text search engine
- **Elasticsearch**: Distributed search and analytics

### Untuk Text Processing:

- **Python**: pandas, numpy, scikit-learn
- **R**: tm package, quanteda
- **Java**: Apache OpenNLP, Stanford NLP

### Untuk PDF Processing:

- **PyPDF2** atau **pdfplumber** (Python)
- **Apache PDFBox** (Java)
- **Tabula** (untuk ekstraksi tabel)

---

## 📚 Referensi & Sumber Data

- **Sumber Utama**: [Direktori Putusan Mahkamah Agung RI](https://putusan3.mahkamahagung.go.id/direktori.html)
- **Undang-Undang**: UU RI No. 35 Tahun 2009 tentang Narkotika
- **Pengadilan**: Pengadilan Negeri Bekasi
- **Periode Pengumpulan**: Oktober 2025

---

## ⚠️ Disclaimer & Ketentuan Penggunaan

### 📜 Status Hukum Dokumen

- Dokumen putusan pengadilan ini bersifat **TERBUKA** dan **TIDAK TERIKAT HAK CIPTA (HaKI)**
- Dataset dikumpulkan dari situs resmi Mahkamah Agung RI
- Seluruh dokumen merupakan domain publik sesuai regulasi keterbukaan informasi publik

### ✅ Diperbolehkan:

- ✓ Menggunakan dataset untuk penelitian akademik
- ✓ Menganalisis dan memproses data untuk keperluan pembelajaran
- ✓ Mendistribusikan ulang dengan mencantumkan sumber
- ✓ Membuat turunan karya (derivative works)

### ❌ Tidak Diperbolehkan:

- ✗ Menggunakan untuk tujuan komersial tanpa izin
- ✗ Memodifikasi konten putusan untuk menyesatkan
- ✗ Menggunakan data pribadi terdakwa untuk tujuan diskriminatif

### 🔒 Perlindungan Data Pribadi

Meskipun dokumen bersifat publik, pengguna dataset diharapkan:

- Menghormati privasi individu yang tersebut dalam dokumen
- Tidak menggunakan informasi pribadi untuk tujuan yang merugikan
- Mematuhi regulasi perlindungan data yang berlaku

---

## 🔄 Update & Maintenance

- **Versi Dataset**: 1.0
- **Terakhir Diupdate**: 31 Oktober 2025
- **Status**: Final untuk keperluan Tugas 2 UTS

---

## 📞 Identitas

**Wempy Aditya Wiryawan**

- NIM: 202210370311058
- Program Studi: Teknik Informatika
- Universitas Muhammadiyah Malang

---

## 📄 Lisensi

Dataset ini menggunakan dokumen domain publik dari Mahkamah Agung RI. Dokumentasi dan struktur dataset ini dilisensikan di bawah **Creative Commons Zero v1.0 Universal (CC0)** untuk memaksimalkan penggunaan dalam konteks akademik dan penelitian.

---

## 🙏 Acknowledgments

Terima kasih kepada:

- **Mahkamah Agung Republik Indonesia** atas penyediaan akses terbuka dokumen putusan
- **Dosen Pengampu** mata kuliah Temu Kembali Informasi
- **Universitas Muhammadiyah Malang** atas fasilitas dan dukungan akademik
- **Pengadilan Negeri Bekasi** atas dokumentasi putusan yang lengkap

---

## 📊 Statistik Repository

![GitHub last commit](https://img.shields.io/github/last-commit/wempy-aditya/tugas-mk-information-retrieval-tugas2-uts)
![GitHub repo size](https://img.shields.io/github/repo-size/wempy-aditya/tugas-mk-information-retrieval-tugas2-uts)
![GitHub](https://img.shields.io/github/license/wempy-aditya/tugas-mk-information-retrieval-tugas2-uts)

---

<div align="center">

_Universitas Muhammadiyah Malang - 2025_

</div>
