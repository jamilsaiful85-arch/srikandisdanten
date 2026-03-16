# 🎓 SRIKANDI — Sistem Rekap Informasi Kelas & Administrasi Pendidikan Indonesia

![Version](https://img.shields.io/badge/version-2.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Language](https://img.shields.io/badge/language-HTML%20%2F%20JavaScript-yellow)
![Status](https://img.shields.io/badge/status-stable-brightgreen)

> **Aplikasi administrasi kelas digital lengkap untuk guru SD, SMP, dan SMA di Indonesia. Gratis, open source, dan berjalan di browser tanpa instalasi.**

---

## ✨ Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| 📊 **Dashboard** | Ringkasan statistik kelas, grafik kehadiran & nilai |
| 👨‍🎓 **Data Siswa** | Biodata lengkap siswa: NIK, NISN, data orang tua, alamat |
| 📋 **Absensi** | Rekap kehadiran bulanan (Hadir/Sakit/Izin/Alpa) dengan grid interaktif |
| 📝 **Nilai & Rapor** | Input nilai harian, UTS, UAS; cetak rapor langsung |
| ⭐ **Kepribadian** | Penilaian Kelakuan, Kerajinan, dan Kerapihan siswa |
| 🗓️ **Jadwal** | Grid jadwal pelajaran harian yang dapat diedit |
| 🏆 **Eskul & BK** | Catatan ekstrakurikuler dan bimbingan konseling |
| 📚 **Remedial & Pengayaan** | Catatan program perbaikan dan pengayaan |
| 📦 **Inventaris** | Daftar perlengkapan dan kondisi barang kelas |
| 🪑 **Denah Duduk** | Pengaturan tempat duduk + acak otomatis |
| 📬 **Buku Penghubung** | Komunikasi guru-orang tua tercatat |
| 📈 **Rekap & Visualisasi** | Grafik absensi, nilai, dan demografi kelas |
| 🎖️ **Kenaikan Kelas** | Laporan naik/tidak naik otomatis |
| 🤖 **Asisten AI** | Claude AI untuk bantu analisis data & dokumen |
| ⬆️ **Import CSV/JSON** | Import data siswa dari spreadsheet |
| ⬇️ **Export** | Ekspor ke CSV dan JSON backup |
| 🖼️ **Logo Sekolah** | Upload logo untuk rapor dan dokumen |

---

## 🚀 Cara Menggunakan

### Metode 1: Langsung Buka (Termudah)
1. Download file `index.html`
2. Buka dengan browser (Chrome, Firefox, Edge)
3. Mulai gunakan — tidak perlu instalasi apapun!

### Metode 2: GitHub Pages
1. Fork repository ini
2. Aktifkan GitHub Pages di Settings → Pages
3. Set source ke branch `main`, folder `/` (root)
4. Akses via `https://username.github.io/srikandi`

### Metode 3: Clone & Host Sendiri
```bash
git clone https://github.com/username/srikandi.git
cd srikandi
# Buka index.html di browser, atau host dengan web server
python3 -m http.server 8080
```

---

## 📖 Panduan Cepat

### 1. Setup Awal
- Buka menu **Pengaturan Sekolah** (⚙️)
- Isi nama sekolah, kelas, semester, nama guru
- Upload logo sekolah (opsional)
- Klik **Simpan Pengaturan**

### 2. Input Data Siswa
- Klik **+ Tambah Siswa** di navbar atas atau menu Data Siswa
- Isi biodata lengkap siswa
- Simpan — data otomatis tersimpan di browser

### 3. Import Data Massal
- Buka menu **Import/Export**
- Download template CSV
- Isi template dengan data siswa di Excel/Google Sheets
- Upload file CSV
- Klik **Import Sekarang**

### 4. Mengisi Absensi
- Buka menu **Absensi**
- Pilih bulan
- Klik sel pada tabel untuk mengisi status (H/S/I/A)

### 5. Input Nilai & Rapor
- Buka menu **Nilai & Rapor**
- Klik sel nilai yang ingin diisi
- Klik ikon 📄 di tab Rapor untuk preview dan cetak rapor

### 6. Asisten AI
- Buka menu **Asisten AI** 🤖
- (Opsional) Masukkan API key Anthropic untuk fitur penuh
- Tanpa API key, tersedia mode offline dengan saran cepat
- Tanya apa saja tentang data kelas!

---

## 🔧 Format Import CSV

```csv
nama,nis,nisn,jk,agama,tempatlahir,tanggallahir,ayah,ibu,alamat
Budi Santoso,001,1234567890,L,Islam,Jakarta,2015-08-17,Pak Budi,Bu Sari,Jl. Merdeka No.1
Siti Rahayu,002,0987654321,P,Islam,Bandung,2015-03-22,Pak Rahmat,Bu Dewi,Jl. Pahlawan No.5
```

**Kolom wajib:** `nama`  
**Kolom opsional:** `nis, nisn, jk (L/P), agama, tempatlahir, tanggallahir, ayah, ibu, alamat`

---

## 💾 Penyimpanan Data

- Semua data tersimpan di **localStorage browser**
- Data **tidak dikirim ke server** — privasi terjamin
- **Selalu backup** data penting dengan Export JSON
- Data akan hilang jika browser history dihapus

### Tips Backup:
1. Buka menu **Import/Export**
2. Klik **Export JSON (Backup Lengkap)**
3. Simpan file `.json` di tempat aman
4. Untuk restore: klik Import → upload file JSON

---

## 🤖 Asisten AI (Opsional)

Dapatkan API key gratis/berbayar di [console.anthropic.com](https://console.anthropic.com):
1. Daftar akun Anthropic
2. Buat API key baru
3. Masukkan di menu **Asisten AI** → kolom API Key

**Tanpa API key** → Mode offline dengan respons berbasis aturan  
**Dengan API key** → AI penuh (Claude) untuk analisis mendalam

---

## 📋 Cocok Untuk

- ✅ Sekolah Dasar (SD) — kelas 1-6
- ✅ Sekolah Menengah Pertama (SMP) — kelas 7-9  
- ✅ Sekolah Menengah Atas/Kejuruan (SMA/SMK) — kelas 10-12
- ✅ Dapat dikustomisasi untuk semua jenjang pendidikan

---

## 🛠️ Teknologi

- **HTML5 + CSS3 + JavaScript** — tanpa framework, ringan dan cepat
- **Chart.js** — visualisasi grafik yang cantik
- **PapaParse** — parsing CSV yang akurat
- **Google Fonts** — tipografi elegan (Playfair Display + Plus Jakarta Sans)
- **LocalStorage** — penyimpanan data lokal browser

---

## 🤝 Kontribusi

Kontribusi sangat disambut! Cara berkontribusi:

1. Fork repository ini
2. Buat branch fitur (`git checkout -b fitur/nama-fitur`)
3. Commit perubahan (`git commit -m 'Tambah fitur X'`)
4. Push ke branch (`git push origin fitur/nama-fitur`)
5. Buka Pull Request

### Ide Fitur yang Dibutuhkan:
- [ ] Export ke PDF langsung
- [ ] Sinkronisasi Google Drive
- [ ] Notifikasi siswa sering absen
- [ ] Template rapor kurikulum Merdeka
- [ ] Multi-kelas dalam satu aplikasi
- [ ] Mode gelap

---

## 📜 Lisensi

MIT License — bebas digunakan, dimodifikasi, dan didistribusikan

---

## 🙏 Terima Kasih

Dibuat dengan ❤️ untuk para guru Indonesia yang berdedikasi mencerdaskan bangsa.  
**Merdeka Belajar, Merdeka Mengajar!** 🇮🇩

---

*SRIKANDI = Sistem Rekap Informasi Kelas & Administrasi Pendidikan Indonesia*
