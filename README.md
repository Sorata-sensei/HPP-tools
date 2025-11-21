# 🧮 Kalkulator HPP UMKM

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?logo=bootstrap&logoColor=white)
![Anime.js](https://img.shields.io/badge/Anime.js-FF0080?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2ZmZiIgZD0iTTEyIDJMMyA3djEwbDkgNSA5LTVWN2wtOS01em0wIDJsNyAzLjg1djcuM0wxMiAyMGwtNy00Ljg1di03LjNMMTIgNHoiLz48L3N2Zz4=&logoColor=white)
![LocalStorage](https://img.shields.io/badge/LocalStorage-4285F4?logo=google-chrome&logoColor=white)

**Aplikasi web untuk menghitung Harga Pokok Produksi (HPP) dengan mudah, cepat, dan akurat**

[Demo](#-demo) • [Fitur](#-fitur) • [Instalasi](#-instalasi) • [Penggunaan](#-cara-penggunaan) • [Screenshot](#-screenshot) • [Kontribusi](#-kontribusi)

</div>

---

## 📖 Deskripsi

**Kalkulator HPP UMKM** adalah aplikasi web single-page yang dirancang khusus untuk membantu pelaku UMKM (Usaha Mikro, Kecil, dan Menengah) dalam menghitung Harga Pokok Produksi dengan cara yang sistematis dan profesional. 

Aplikasi ini menggunakan metode perhitungan HPP standar akuntansi yang terdiri dari 3 komponen utama:
- 💰 **Bahan Baku** - Semua material langsung yang digunakan dalam produksi
- 👷 **Tenaga Kerja Langsung** - Upah pekerja yang terlibat langsung dalam produksi
- ⚙️ **Biaya Overhead Pabrik** - Biaya tidak langsung seperti listrik, sewa, transportasi, dll

### 🎯 Mengapa Menggunakan Aplikasi Ini?

- ✅ **Gratis & Open Source** - Tidak perlu berlangganan atau membayar
- ✅ **Tidak Perlu Instalasi** - Cukup buka file HTML di browser
- ✅ **Offline-Ready** - Bekerja tanpa koneksi internet setelah pertama kali dimuat
- ✅ **Data Tersimpan** - Menggunakan localStorage untuk menyimpan data perhitungan
- ✅ **Export & Print** - Ekspor hasil ke CSV atau cetak untuk dokumentasi
- ✅ **Mobile Friendly** - Responsif untuk semua ukuran layar
- ✅ **User Friendly** - Interface intuitif dengan animasi smooth

---

## ✨ Fitur

### 🧩 Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| **📝 Input Dinamis** | Tambah/hapus item bahan baku dan overhead sesuai kebutuhan |
| **🔢 Perhitungan Realtime** | Subtotal otomatis terupdate saat input berubah |
| **💡 Validasi Input** | Validasi otomatis untuk mencegah input invalid |
| **💵 Format Rupiah** | Semua angka otomatis diformat ke format mata uang Rupiah |
| **📊 Ringkasan Detail** | Kartu ringkasan dengan breakdown biaya lengkap |
| **💾 Simpan & Muat** | Simpan data ke browser, muat kapan saja |
| **📥 Export CSV** | Export hasil perhitungan ke format CSV (Excel-compatible) |
| **🖨️ Print Ready** | Layout print-friendly untuk dokumentasi |
| **🎨 Animasi Smooth** | Powered by Anime.js untuk pengalaman UI yang menyenangkan |
| **📱 Responsive Design** | Bootstrap 5 dengan mobile-first approach |

### 🔧 Fitur Tambahan

- **🚀 Isi Data Contoh** - Quick start dengan data sample untuk memahami cara kerja
- **❓ Modal Bantuan** - Panduan lengkap tentang HPP dengan contoh perhitungan
- **🔄 Reset Form** - Reset semua input dengan satu klik
- **⚡ Performance Optimized** - Single file HTML, loading cepat
- **♿ Accessibility** - Semantic HTML dengan label dan ARIA attributes

---

## 🚀 Instalasi

### Metode 1: Download Langsung

1. **Download file HTML**
   ```bash
   # Clone repository
   git clone https://github.com/username/kalkulator-hpp-umkm.git
   
   # Atau download file langsung
   wget https://raw.githubusercontent.com/username/kalkulator-hpp-umkm/main/index.html
   ```

2. **Buka di browser**
   - Double-click file `index.html`
   - Atau drag & drop ke browser
   - Atau klik kanan → Open with → Browser pilihan Anda

### Metode 2: Gunakan Secara Online

Cukup buka link berikut di browser:
```
https://username.github.io/kalkulator-hpp-umkm/
```

### 📋 Persyaratan Sistem

- ✅ Browser modern (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- ✅ JavaScript enabled
- ✅ LocalStorage enabled (untuk fitur simpan/muat)
- ✅ Koneksi internet (hanya untuk pertama kali - load CDN)

**Catatan:** Setelah pertama kali dimuat, aplikasi dapat bekerja offline karena asset CDN akan di-cache oleh browser.

---

## 📘 Cara Penggunaan

### 🎬 Quick Start (5 Langkah)

1. **Buka Aplikasi**
   - Buka file HTML di browser

2. **Input Data Bahan Baku**
   - Klik "Tambah Bahan" untuk menambah item
   - Isi nama bahan, quantity, satuan, dan harga satuan
   - Subtotal akan otomatis terhitung

3. **Input Tenaga Kerja**
   - Pilih metode: Per Jam atau Per Item
   - Isi jumlah jam/upah sesuai metode yang dipilih

4. **Input Biaya Overhead**
   - Klik "Tambah Biaya" untuk menambah item overhead
   - Isi jenis biaya (listrik, sewa, dll) dan jumlahnya

5. **Hitung HPP**
   - Isi jumlah unit produksi (opsional)
   - Klik tombol "Hitung HPP"
   - Lihat hasil di kartu ringkasan

### 📊 Contoh Perhitungan

#### Studi Kasus: Produksi Roti

**Scenario:** Usaha roti membuat 100 roti dalam satu batch

**Input:**

| Komponen | Detail | Harga |
|----------|--------|-------|
| **Bahan Baku** |
| Tepung Terigu | 5 kg × Rp 12.000 | Rp 60.000 |
| Telur | 20 butir × Rp 2.500 | Rp 50.000 |
| Gula Pasir | 2 kg × Rp 15.000 | Rp 30.000 |
| **Subtotal Bahan** | | **Rp 140.000** |
| **Tenaga Kerja** |
| Pekerja | 8 jam × Rp 25.000 | Rp 200.000 |
| **Overhead** |
| Listrik | - | Rp 150.000 |
| Gas Elpiji | - | Rp 100.000 |
| Sewa Tempat | - | Rp 500.000 |
| **Subtotal Overhead** | | **Rp 750.000** |

**Output:**
```
HPP Total    : Rp 1.090.000
Jumlah Unit  : 100 roti
HPP per Unit : Rp 10.900
```

**Rekomendasi Harga Jual:**
- Dengan margin 30%: Rp 10.900 × 1.3 = **Rp 14.170**
- Dengan margin 40%: Rp 10.900 × 1.4 = **Rp 15.260**

---

## 🖼️ Screenshot

### 📱 Desktop View
```
┌─────────────────────────────────────────────────────────┐
│  🧮 Kalkulator HPP UMKM                                 │
│  Hitung Harga Pokok Produksi dengan Mudah dan Akurat   │
│                                                         │
│  [Isi Contoh] [Simpan] [Muat] [Reset] [Bantuan]       │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 📦 1. BAHAN BAKU                                │   │
│  │ ┌────────────────────────────────────────────┐ │   │
│  │ │ Tepung Terigu | 5 kg | @ Rp 12.000      │ │   │
│  │ └────────────────────────────────────────────┘ │   │
│  │ [+ Tambah Bahan]                               │   │
│  │ Subtotal: Rp 60.000                            │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ... (Tenaga Kerja & Overhead sections)                │
│                                                         │
│  [🧮 HITUNG HPP]                                        │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 📊 RINGKASAN PERHITUNGAN HPP                    │   │
│  │ ─────────────────────────────────────────────── │   │
│  │ Total Bahan Baku      : Rp 140.000            │   │
│  │ Total Tenaga Kerja    : Rp 200.000            │   │
│  │ Total Overhead        : Rp 750.000            │   │
│  │ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │   │
│  │ HPP TOTAL             : Rp 1.090.000          │   │
│  │ HPP per Unit          : Rp 10.900             │   │
│  │                                                │   │
│  │ [📥 Export CSV] [🖨️ Cetak]                   │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

### 📲 Mobile View
```
┌────────────────────┐
│  🧮 Kalkulator HPP │
│                    │
│  [Isi Contoh]     │
│  [Simpan] [Muat]  │
│                    │
│  ┌──────────────┐  │
│  │ 📦 Bahan Baku│  │
│  │ Tepung       │  │
│  │ 5 kg @ 12000 │  │
│  │ [🗑️]         │  │
│  └──────────────┘  │
│                    │
│  [+ Tambah]       │
│                    │
│  ... (dll)        │
└────────────────────┘
```

---

## 🛠️ Tech Stack

| Teknologi | Versi | Penggunaan |
|-----------|-------|------------|
| **HTML5** | - | Struktur markup aplikasi |
| **CSS3** | - | Styling & responsive design |
| **JavaScript** | ES6+ | Logic & interaksi |
| **Bootstrap** | 5.3.0 | Framework CSS & komponen UI |
| **Anime.js** | 3.2.1 | Animasi & micro-interactions |
| **Bootstrap Icons** | 1.10.0 | Icon set |

### 📦 CDN Dependencies

```html
<!-- Bootstrap 5 CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">

<!-- Bootstrap Icons -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.0/font/bootstrap-icons.css">

<!-- Bootstrap 5 JS Bundle -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>

<!-- Anime.js -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/animejs/3.2.1/anime.min.js"></script>
```

---

## 📁 Struktur Kode

```
kalkulator-hpp-umkm/
│
├── index.html              # File utama aplikasi (self-contained)
│
├── README.md               # Dokumentasi ini
│
├── LICENSE                 # MIT License
│
└── screenshots/            # Folder screenshot (opsional)
    ├── desktop.png
    ├── mobile.png
    └── summary.png
```

### 🏗️ Arsitektur Kode

```javascript
// === STRUKTUR FUNGSI UTAMA ===

// 🔧 Utilities
formatRupiah()           // Format angka ke Rupiah
parseSafeNumber()        // Parse string ke number dengan validasi

// ➕ CRUD Operations
addBahanBaku()           // Tambah item bahan baku
removeBahanBaku(id)      // Hapus item bahan baku
addOverhead()            // Tambah item overhead
removeOverhead(id)       // Hapus item overhead

// 🧮 Calculations
calculateSubtotals()     // Hitung subtotal tiap komponen
calculateHPP()           // Hitung HPP total & per unit

// ✅ Validations
validateInputs()         // Validasi semua input
showAlert()              // Tampilkan notifikasi

// 💾 Data Management
saveData()               // Simpan ke localStorage
loadData()               // Muat dari localStorage
resetForm()              // Reset semua input
fillSampleData()         // Isi data contoh

// 📤 Export
exportCSV()              // Export ke CSV
window.print()           // Print halaman

// 🎨 UI/UX
toggleUpahMethod()       // Toggle metode upah
anime.js animations      // Animasi smooth
```

---

## 🔐 Privasi & Keamanan

### 🛡️ Data Privacy

- ✅ **100% Client-Side** - Semua perhitungan dilakukan di browser Anda
- ✅ **Tidak Ada Server** - Tidak ada data yang dikirim ke server external
- ✅ **LocalStorage Only** - Data disimpan hanya di browser lokal Anda
- ✅ **No Tracking** - Tidak ada analytics atau tracking script
- ✅ **No Cookies** - Aplikasi tidak menggunakan cookies

### 🔒 Keamanan Data

Data Anda tersimpan di `localStorage` browser dan:
- Hanya dapat diakses dari domain yang sama
- Tidak dapat diakses oleh website lain
- Tersimpan secara lokal di perangkat Anda
- Dapat dihapus kapan saja melalui settings browser

**Catatan:** Jika Anda clear browser data/cache, data perhitungan akan hilang. Gunakan fitur Export CSV untuk backup data penting.

---

## 🤝 Kontribusi

Kontribusi sangat diterima! Berikut cara berkontribusi:

### 📝 Cara Berkontribusi

1. **Fork Repository**
   ```bash
   # Fork via GitHub UI atau
   gh repo fork username/kalkulator-hpp-umkm
   ```

2. **Clone Fork Anda**
   ```bash
   git clone https://github.com/your-username/kalkulator-hpp-umkm.git
   cd kalkulator-hpp-umkm
   ```

3. **Buat Branch Baru**
   ```bash
   git checkout -b feature/nama-fitur-anda
   ```

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: menambahkan fitur X"
   ```

5. **Push ke GitHub**
   ```bash
   git push origin feature/nama-fitur-anda
   ```

6. **Buat Pull Request**
   - Buka repository Anda di GitHub
   - Klik "New Pull Request"
   - Isi deskripsi lengkap tentang perubahan Anda

### 💡 Ide Kontribusi

- 🌐 Menambahkan bahasa lain (English, etc)
- 📊 Fitur grafik/chart untuk visualisasi data
- 🎨 Theme dark mode
- 💾 Export ke format lain (PDF, Excel)
- 🔄 Import data dari file
- 📱 Progressive Web App (PWA)
- 🧪 Unit testing
- 📚 Tutorial video

### 📋 Contribution Guidelines

- Ikuti code style yang ada
- Tambahkan komentar untuk kode kompleks
- Test di multiple browser
- Update README jika menambah fitur baru
- Gunakan commit message yang jelas ([Conventional Commits](https://www.conventionalcommits.org/))

---

## 🐛 Bug Report & Feature Request

### 🐞 Melapor Bug

Jika menemukan bug, silakan buat issue dengan informasi:

```markdown
**Deskripsi Bug:**
[Jelaskan bug secara detail]

**Langkah Reproduksi:**
1. Buka aplikasi
2. Klik tombol X
3. Input data Y
4. Lihat error Z

**Expected Behavior:**
[Apa yang seharusnya terjadi]

**Screenshot:**
[Lampirkan screenshot jika ada]

**Environment:**
- Browser: Chrome 120
- OS: Windows 11
- Screen: Desktop 1920x1080
```

### 💡 Request Fitur

Punya ide fitur baru? Buat issue dengan template:

```markdown
**Fitur yang Diinginkan:**
[Jelaskan fitur yang diinginkan]

**Use Case:**
[Kapan fitur ini akan berguna?]

**Solusi yang Diharapkan:**
[Bagaimana implementasi idealnya?]

**Alternatif:**
[Solusi alternatif yang mungkin]
```

---

## 📄 License

Project ini dilisensikan di bawah **MIT License**.

```
MIT License

Copyright (c) 2024 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### 📜 Apa Artinya?

✅ **Boleh:**
- Menggunakan untuk proyek komersial
- Memodifikasi sesuai kebutuhan
- Mendistribusikan ulang
- Menggunakan secara private

❌ **Syarat:**
- Harus include license notice
- Perubahan besar sebaiknya di-fork

---

## 🙏 Acknowledgments

Terima kasih kepada:

- [Bootstrap Team](https://getbootstrap.com/) untuk framework CSS yang luar biasa
- [Julian Garnier](https://animejs.com/) untuk Anime.js
- [Bootstrap Icons](https://icons.getbootstrap.com/) untuk icon set
- Komunitas UMKM Indonesia yang menginspirasi project ini
- Semua contributor yang telah membantu pengembangan

---

## 📞 Kontak & Support

### 💬 Diskusi & Pertanyaan

- **GitHub Issues**: [Issues Page](https://github.com/username/kalkulator-hpp-umkm/issues)
- **GitHub Discussions**: [Discussions Page](https://github.com/username/kalkulator-hpp-umkm/discussions)
- **Email**: your.email@example.com

### 🌟 Support Project

Jika project ini membantu Anda, berikan ⭐ **Star** di GitHub!

[![GitHub stars](https://img.shields.io/github/stars/username/kalkulator-hpp-umkm?style=social)](https://github.com/username/kalkulator-hpp-umkm)

Atau support via:
- ☕ [Buy Me a Coffee](https://buymeacoffee.com/username)
- 💰 [Ko-fi](https://ko-fi.com/username)

---

## 📊 Statistics

![GitHub repo size](https://img.shields.io/github/repo-size/username/kalkulator-hpp-umkm)
![GitHub code size](https://img.shields.io/github/languages/code-size/username/kalkulator-hpp-umkm)
![GitHub last commit](https://img.shields.io/github/last-commit/username/kalkulator-hpp-umkm)
![GitHub issues](https://img.shields.io/github/issues/username/kalkulator-hpp-umkm)
![GitHub pull requests](https://img.shields.io/github/issues-pr/username/kalkulator-hpp-umkm)
![GitHub contributors](https://img.shields.io/github/contributors/username/kalkulator-hpp-umkm)

---

## 🗺️ Roadmap

### Version 1.1 (Planned)
- [ ] Dark mode theme
- [ ] Multi-language support (EN, ID)
- [ ] Export to PDF
- [ ] Import data from CSV/Excel
- [ ] Templates untuk berbagai jenis usaha

### Version 1.2 (Future)
- [ ] PWA support (offline mode)
- [ ] Chart visualization
- [ ] Margin calculator
- [ ] Historical data comparison
- [ ] Backup to cloud (Google Drive, Dropbox)

### Version 2.0 (Vision)
- [ ] Multi-currency support
- [ ] Collaboration features
- [ ] Mobile app (React Native)
- [ ] AI-powered recommendations

---

## 📚 Resources

### 📖 Dokumentasi HPP
- [Panduan HPP untuk UMKM - Kemenkop](https://www.kemenkopukm.go.id)
- [Cara Menghitung HPP - OJK](https://sikapiuangmu.ojk.go.id)
- [Akuntansi Biaya - IAI](https://iaiglobal.or.id)

### 🎓 Tutorial Bootstrap & JavaScript
- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3/)
- [JavaScript MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [Anime.js Documentation](https://animejs.com/documentation/)

### 🛠️ Development Tools
- [VS Code](https://code.visualstudio.com/) - Recommended editor
- [Chrome DevTools](https://developer.chrome.com/docs/devtools/) - Debugging
- [Prettier](https://prettier.io/) - Code formatter

---

## ❓ FAQ

<details>
<summary><strong>Q: Apakah aplikasi ini gratis?</strong></summary>

**A:** Ya, 100% gratis dan open source. Anda bebas menggunakan, memodifikasi, dan mendistribusikan.
</details>

<details>
<summary><strong>Q: Apakah perlu instalasi?</strong></summary>

**A:** Tidak perlu instalasi. Cukup download file HTML dan buka di browser.
</details>

<details>
<summary><strong>Q: Apakah data saya aman?</strong></summary>

**A:** Ya, sangat aman. Semua data disimpan hanya di browser Anda (localStorage), tidak ada yang dikirim ke server.
</details>

<details>
<summary><strong>Q: Bisa digunakan offline?</strong></summary>

**A:** Setelah pertama kali dimuat (untuk load CDN), aplikasi dapat berfungsi offline.
</details>

<details>
<summary><strong>Q: Browser apa yang didukung?</strong></summary>

**A:** Chrome, Firefox, Safari, Edge versi terbaru. Semua browser modern dengan JavaScript support.
</details>

<details>
<summary><strong>Q: Bagaimana cara backup data?</strong></summary>

**A:** Gunakan tombol "Export CSV" untuk export data, atau "Simpan" untuk simpan ke localStorage.
</details>

<details>
<summary><strong>Q: Bisa untuk bisnis besar?</strong></summary>

**A:** Aplikasi ini dirancang untuk UMKM, tapi bisa digunakan untuk bisnis berbagai skala.
</details>

<details>
<summary><strong>Q: Apakah ada versi mobile app?</strong></summary>

**A:** Saat ini belum ada native app, tapi aplikasi ini responsive dan bisa digunakan di mobile browser. PWA planned untuk versi mendatang.
</details>

---

<div align="center">

### 🌟 Jika project ini bermanfaat, jangan lupa kasih ⭐ Star!

**Made with ❤️ for UMKM Indonesia**

[⬆ Back to Top](#-kalkulator-hpp-umkm)

---

![Footer](https://img.shields.io/badge/Happy-Calculating!-success?style=for-the-badge)

</div>