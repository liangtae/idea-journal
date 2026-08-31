# 縁 Idea Journal

> **Jurnal sederhana untuk mencatat, mengelola, dan mengeksekusi ide proyek.**

**縁 Idea Journal** adalah aplikasi web sederhana untuk mencatat dan mengelola berbagai ide proyek, khususnya **Game, Website, dan proyek lainnya**.

Aplikasi dibuat dalam **satu file HTML** yang sudah mencakup HTML, CSS, dan JavaScript. Data ide disimpan secara otomatis di browser menggunakan **LocalStorage**, sehingga tidak membutuhkan database atau server.

---

## ✨ Fitur

### 📝 Manajemen Ide

* ➕ Menambahkan ide baru
* ✏️ Mengedit ide
* 🗑️ Menghapus ide
* ✅ Menandai ide sebagai selesai
* 🏷️ Menambahkan tag
* 📂 Mengelompokkan ide berdasarkan tipe:

  * Game
  * Website
  * Lainnya
* 📅 Menampilkan tanggal pembuatan ide

### 🔎 Pencarian dan Filter

Tersedia fitur untuk menemukan ide dengan lebih cepat:

* 🔍 Pencarian berdasarkan judul atau deskripsi
* 🎮 Filter berdasarkan tipe proyek
* ✅ Filter berdasarkan status
* 🏷️ Filter berdasarkan tag
* ↕️ Pengurutan berdasarkan:

  * Terbaru
  * Terlama
  * Judul A-Z
  * Judul Z-A
  * Status
* 📄 Pagination untuk menampilkan banyak ide

---

## 📊 Statistik

Dashboard menampilkan ringkasan perkembangan ide:

* 💡 Total ide
* ✅ Jumlah ide yang selesai
* ⏳ Jumlah ide yang belum selesai
* 📈 Persentase ide yang sudah selesai

Dengan begitu, pengguna dapat melihat perkembangan koleksi ide secara cepat.

---

## 💾 Backup dan Restore

### Backup

Data ide dapat dicadangkan ke dalam file **JSON**.

Contoh nama file:

```text
backup-idea-journal-2026-08-31.json
```

Backup berisi data ide, pengaturan tema, dan waktu ekspor.

### Restore

File JSON hasil backup dapat digunakan untuk mengembalikan data ide ke aplikasi.

> ⚠️ Restore akan mengganti data ide yang sedang tersimpan dengan data dari file backup.

---

## 📊 Export Excel

Aplikasi menyediakan fitur **Export Excel** untuk mengubah daftar ide menjadi file `.xlsx`.

Data yang diekspor meliputi:

| Data        | Keterangan                  |
| ----------- | --------------------------- |
| Judul       | Judul ide                   |
| Tipe        | Game, Website, atau Lainnya |
| Status      | Selesai atau Belum Selesai  |
| Tag         | Tag yang digunakan          |
| Deskripsi   | Penjelasan ide              |
| Dibuat Pada | Tanggal pembuatan           |

Fitur Excel menggunakan pustaka **SheetJS** yang dimuat melalui CDN.

---

## 🖨️ Cetak / Simpan sebagai PDF

Fitur **Cetak PDF** menggunakan sistem print bawaan browser.

Pengguna dapat:

1. Klik **Cetak PDF**
2. Membuka dialog cetak browser
3. Memilih **Save as PDF / Simpan sebagai PDF**
4. Menentukan lokasi penyimpanan

Data yang dicetak mengikuti hasil pencarian, filter, dan pengurutan yang sedang digunakan.

---

## 🌙 Mode Tampilan

Tersedia dua pilihan tema:

* ☀️ Mode Terang
* 🌙 Mode Gelap

Pengaturan tema disimpan secara otomatis di browser sehingga pilihan pengguna tetap tersimpan.

---

## 🌸 Animasi

Ketika sebuah ide ditandai sebagai selesai, aplikasi memberikan efek visual:

* 🟥 Stempel Jepang **完**
* 🌸 Animasi kelopak bunga sakura
* 💬 Notifikasi singkat

Efek ini memberikan tanda visual bahwa sebuah ide telah berhasil dieksekusi.

---

## 🔐 Penyimpanan Data

Semua data ide disimpan menggunakan:

```text
LocalStorage
```

Artinya, data tersimpan di browser yang digunakan.

Tidak diperlukan:

* ❌ Database
* ❌ Backend
* ❌ Akun pengguna
* ❌ Server aplikasi

Namun, karena data disimpan secara lokal, disarankan melakukan **Backup** secara berkala.

Menghapus data situs/browser dapat menyebabkan data ide yang tersimpan di LocalStorage ikut terhapus.

---

## 🛠️ Teknologi

Project ini dibuat menggunakan teknologi web dasar:

* HTML5
* CSS3
* JavaScript
* LocalStorage API
* File API
* Blob API
* Browser Print API
* SheetJS

Tidak menggunakan framework frontend seperti React, Vue, atau Angular.

---

## 📦 Struktur Project

```text
idea-journal/
│
├── idea-journal.html
└── README.md
```

Seluruh aplikasi berada di dalam:

```text
idea-journal.html
```

HTML, CSS, dan JavaScript berada dalam satu file sehingga project sangat mudah dipindahkan dan dimodifikasi.

---

## 🚀 Cara Menjalankan

Tidak diperlukan proses instalasi.

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/idea-journal.git
```

### 2. Masuk ke Folder

```bash
cd idea-journal
```

### 3. Buka File

Buka:

```text
idea-journal.html
```

menggunakan browser.

Selesai. 🎯

---

## 💡 Contoh Penggunaan

Idea Journal dapat digunakan untuk mencatat:

* 🎮 Konsep game
* 🌐 Ide website
* 💻 Ide aplikasi
* 📱 Ide mobile app
* 🧠 Ide software
* 💼 Ide bisnis
* 🎨 Ide proyek kreatif
* 📚 Ide penelitian
* 📝 Catatan brainstorming

Contoh:

```text
Judul:
Game Survival di Pulau Terpencil

Tipe:
Game

Tag:
survival, crafting, open-world

Deskripsi:
Game survival dengan sistem crafting,
eksplorasi pulau, dan pengelolaan sumber daya.
```

---

## 🎯 Tujuan Project

Project ini dibuat dengan konsep sederhana:

```text
CATAT
  ↓
ORGANISIR
  ↓
TINJAU
  ↓
EKSEKUSI
```

Ide yang hanya disimpan di kepala mudah hilang.

Dengan mencatatnya, ide dapat dikembangkan menjadi konsep yang lebih jelas dan pada akhirnya menjadi proyek nyata.

---

## ⚡ Mengapa Dibuat dalam Satu File?

Penggunaan satu file HTML membuat aplikasi:

* ✅ Mudah digunakan
* ✅ Mudah dipelajari
* ✅ Mudah dimodifikasi
* ✅ Tidak membutuhkan npm
* ✅ Tidak membutuhkan build system
* ✅ Tidak membutuhkan backend
* ✅ Tidak membutuhkan database
* ✅ Mudah dibagikan
* ✅ Mudah di-host
* ✅ Cocok untuk project kecil dan pribadi

Cukup buka file HTML dan aplikasi langsung dapat digunakan.

---

## 🌐 Kompatibilitas Browser

Aplikasi ditujukan untuk browser modern yang mendukung:

* LocalStorage
* JavaScript ES6
* CSS Grid
* CSS Variables
* File API
* Blob API
* Browser Print API

Browser yang direkomendasikan:

* Google Chrome
* Chromium
* Mozilla Firefox
* Microsoft Edge
* Safari

---

## ⚠️ Keterbatasan

Saat ini aplikasi memiliki beberapa keterbatasan:

* Data hanya tersimpan di browser.
* Belum memiliki sinkronisasi cloud.
* Belum memiliki sistem akun pengguna.
* Data dapat hilang jika data situs/browser dihapus.
* Fitur Export Excel membutuhkan koneksi internet untuk memuat pustaka SheetJS dari CDN.

---

## 🔮 Pengembangan Berikutnya

Beberapa fitur yang dapat ditambahkan pada versi berikutnya:

* ☁️ Sinkronisasi Cloud
* 📱 Progressive Web App (PWA)
* 🔐 Enkripsi data
* ⭐ Sistem prioritas ide
* ❤️ Favorit ide
* 📅 Deadline
* 📂 Folder dan proyek
* 📈 Statistik yang lebih lengkap
* 🧠 Sistem penilaian ide
* 🔗 Relasi antaride
* 📝 Editor Markdown
* 📎 Lampiran gambar/file
* 🔄 Sinkronisasi antarperangkat
* 🌐 Dukungan offline yang lebih lengkap

---

## 📄 Lisensi

Project ini dapat menggunakan:

```text
MIT License
```

Silakan tambahkan file `LICENSE` apabila ingin menggunakan lisensi MIT secara resmi.

---

## 🤝 Kontribusi

Kontribusi, saran, laporan bug, dan pull request dipersilakan.

Jika project ini bermanfaat, jangan lupa memberikan ⭐ pada repository.

---

## 🌸 Tentang Nama 縁

**縁 (En)** adalah karakter Jepang yang berkaitan dengan hubungan, keterhubungan, atau ikatan.

Dalam project ini, 縁 menggambarkan hubungan antara:

```text
Ide
 ↓
Catatan
 ↓
Pengembangan
 ↓
Eksekusi
```

Sebuah ide kecil dapat menjadi sebuah proyek ketika dicatat, dikembangkan, dan akhirnya diwujudkan.
