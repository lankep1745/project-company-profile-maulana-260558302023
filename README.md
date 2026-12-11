# M-SPACE CORP. — Company Profile & Digital Systems Studio

Website **Company Profile** resmi untuk **M-SPACE CORP.**, studio rekayasa perangkat lunak dan arsitektur AI lokal yang dipimpin oleh **Maulana Ahmad Khairunnas (Lana)** — Mahasiswa Teknologi Rekayasa Perangkat Lunak (TRPL-1A), Politeknik IDN Bogor (`NIM: 260558302023`).

Dirancang dengan pendekatan *Swiss Editorial & Hardware Console* dalam format single-page application statis yang ringan, responsif, dan interaktif tanpa ketergantungan *build tool* maupun backend server.

---

## Fitur Utama

1. **Dual Theme Switcher (`PAPER` / `OBSIDIAN`) & Jam WIB Real-Time**
   - Pergantian tema terang (*Paper*) dan gelap (*Obsidian*) yang tersimpan otomatis di `localStorage`.
   - Penunjuk waktu real-time zona `Asia/Jakarta` (WIB) di header navigasi.

2. **Tactile Web Audio API Sound Engine**
   - Umpan balik suara klik mekanik sintetis menggunakan Web Audio API (`SOUND: ON/OFF`) pada tombol, fader, dan interaksi panel tanpa file audio eksternal.

3. **Interactive Kinetic Topography Canvas**
   - Visualisasi kontur topografi 2D berbasis `HTML5 Canvas` (60 FPS) yang bereaksi secara real-time terhadap pergerakan kursor/sentuhan lengkap dengan HUD koordinat `X/Y` dan tombol kalibrasi ulang.

4. **M-Space Financial & Ollama Simulator (`UNIT // MS-01`)**
   - Simulasi interaktif kalkulator bisnis & proyeksi *cash flow* 12 bulan (IDR) dengan *hardware fader* untuk modal awal (*capital*) dan pengeluaran bulanan (*OPEX*).
   - Pilihan profil mesin LLM lokal (**Ollama Llama-3.2 3B**, **Qwen-2.5 7B**, **Mistral 7B**) beserta grafik proyeksi SVG dinamis dan indikator KPI (*Runway*, *M12 Balance*, *Feasibility Score*, *Latency*).

5. **Production Ecosystem Ledger & Blueprint Drawer (`SYS-01` – `SYS-07`)**
   - Daftar 7 proyek sistem yang telah dibangun (*M-Space AI Financial Engine*, *RT/RW Community Management Portal*, *Project E-Report Lana v2*, *Taman Ceria 20-in-1 EdTech Platform*, *3D Space Interactive Portfolio*, *Dual-Mode 3D Browser Sandbox*, dan *macOS Python Voice Kernel*).
   - Slide-over *Blueprint Drawer* untuk melihat problem statement, arsitektur sistem, detail eksekusi, tech stack, dan tautan repositori.

6. **Principal Architect Dossier & Collaboration Brief Modal**
   - Profil lengkap pengembang beserta matriks teknologi dan tautan terverifikasi (GitHub, LinkedIn, YouTube, Instagram).
   - Formulir *Collaboration Brief* dalam modal yang otomatis memformat dan menyalin ringkasan brief ke clipboard.

---

## Teknologi yang Digunakan

- **HTML5** — Struktur semantik halaman (`header`, `main`, `section`, `footer`, `dialog`).
- **Tailwind CSS (via CDN)** — Utility-first styling dengan konfigurasi tema kustom (`Space Grotesk`, `Inter`, `JetBrains Mono`).
- **CSS3 Custom Properties** — Manajemen variabel warna tema `Paper` & `Obsidian`, tata letak grid arsitektural, serta transisi drawer/modal.
- **Vanilla JavaScript (ES6+)** — Logika aplikasi modular dalam satu berkas:
  - `HTML5 Canvas 2D API` (Kinetic Topography)
  - `Web Audio API` (Tactile Sound Engine)
  - `SVG DOM Rendering` (Cash Flow Chart)
  - `Intl.DateTimeFormat` (Live WIB Clock)
  - `LocalStorage` & `Clipboard API`
- **Google Fonts** — `Space Grotesk`, `Inter`, dan `JetBrains Mono`.

---

## Struktur Folder Project

```text
project-company-profile-maulana-260558302023/
├── index.html      # Seluruh kode sumber aplikasi (HTML, CSS, dan Vanilla JS)
└── README.md       # Dokumentasi lengkap project
```

---

## Cara Instalasi

Project ini berbasis web statis murni tanpa memerlukan proses instalasi dependensi (`npm install` atau `composer install` tidak dibutuhkan). Cukup clone repositori berikut:

```bash
git clone https://github.com/lankep1745/project-company-profile-maulana-260558302023.git
cd project-company-profile-maulana-260558302023
```

> **Catatan:** Koneksi internet diperlukan saat membuka halaman agar Tailwind CSS CDN dan Google Fonts dapat dimuat.

---

## Cara Menjalankan Project

Pilih salah satu cara berikut untuk menjalankan website secara lokal:

### Opsi 1 — Buka Langsung di Browser
Klik dua kali file `index.html` atau buka langsung melalui browser (Chrome, Safari, Firefox, Edge).

### Opsi 2 — Jalankan dengan Local Web Server (Direkomendasikan)
Menggunakan Python:
```bash
python3 -m http.server 8080
```
Lalu buka `http://localhost:8080` di browser.

Atau menggunakan Node.js (`npx serve`):
```bash
npx serve .
```

---

## Preview Tampilan

Tampilan utama mencakup:
- **Hero & Kinetic Topography Canvas** di bagian atas dengan tema default *Paper* (`#F3F2EE`) dan aksen *Vermilion* (`#E63900`).
- **M-Space Simulator (`MS-01`)** dengan kontrol fader interaktif dan grafik proyeksi SVG.
- **Production Ecosystem Ledger** lengkap dengan *Slide-Over Blueprint Drawer* untuk setiap unit sistem (`SYS-01` s/d `SYS-07`).

*(Opsional: Website ini juga dapat langsung di-host menggunakan **GitHub Pages** dari branch `main` folder root `/`.)*

---

## Identitas Pengembang

- **Nama:** Maulana Ahmad Khairunnas (Lana)
- **NIM:** `260558302023`
- **Program Studi:** Teknologi Rekayasa Perangkat Lunak (TRPL-1A) — Politeknik IDN Bogor
- **GitHub:** [@lankep1745](https://github.com/lankep1745) | [@maulana-ahmad123](https://github.com/maulana-ahmad123)
- **LinkedIn:** [maulana-khairunnas](https://linkedin.com/in/maulana-khairunnas)
