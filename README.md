# ⛪ Website Resmi Pemuda GKSBS GPJ (`YOUTH-GKSBS-GPJ`)

Platform web resmi komunitas **Pemuda (Youth) GKSBS GPJ** yang dirancang sebagai pusat informasi digital, publikasi agenda pelayanan, profil komunitas, dan dokumentasi kegiatan kepemudaan gereja. Website ini dikembangkan menggunakan arsitektur **Next.js (TypeScript)** yang modern, responsif, dan terintegrasi dengan layanan API serta *deployment* otomatis.

🌐 **Live Demo:** [youth-gksbs-gpj.vercel.app](https://youth-gksbs-gpj.vercel.app)

## 🏗️ Arsitektur & Stack Teknologi
* **Frontend Framework:** Next.js (App Router) & React dengan TypeScript (`next.config.ts`, `tsconfig.json`)
* **Styling & UI:** Tailwind CSS & PostCSS (`postcss.config.mjs`) dengan komponen modular (`components/`)
* **Backend & Database:** REST API (`api/`) & Prisma ORM (`prisma/`, `prisma.config.ts`)
* **Deployment & Hosting:** Vercel Production (`youth-gksbs-gpj.vercel.app`) & dukungan Static Export / PHP API integration

## ✨ Fitur & Kemampuan Utama
* **Profil & Informasi Komunitas:** Menyajikan identitas, visi-misi, dan informasi pelayanan Pemuda GKSBS GPJ secara terstruktur dan mudah diakses.
* **Agenda & Informasi Kegiatan:** Publikasi jadwal ibadah pemuda, persekutuan, dan program kerja terbaru.
* **Antarmuka Responsif & Modern:** Tampilan yang dioptimalkan untuk berbagai ukuran layar (*mobile-first* & desktop) dengan performa muat halaman yang cepat.
* **Arsitektur Modular:** Pemisahan logika halaman (`app/`), komponen antarmuka (`components/`), pustaka utilitas (`lib/`), dan skema data (`prisma/`).

## 📂 Struktur Direktori Proyek
```text
YOUTH-GKSBS-GPJ/
├── app/                # Halaman utama & routing aplikasi (Next.js App Router)
├── api/                # Endpoint layanan backend & integrasi API
├── components/         # Komponen UI modular yang dapat digunakan kembali
├── lib/                # Utilitas, konfigurasi klien, dan helper fungsi
├── prisma/             # Skema dan konfigurasi manajemen database (Prisma)
├── public/             # Aset statis (gambar, ikon, dan media publik)
├── next.config.ts      # Konfigurasi framework Next.js
├── prisma.config.ts    # Konfigurasi Prisma ORM
└── package.json        # Daftar dependensi dan skrip build proyek
