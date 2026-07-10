# Adhyaksa & Mitra — Website Law Firm

Website resmi dibangun dengan **Astro JS**, mengikuti *design system* "Corporate
Trust": Deep Indigo & Violet, font Plus Jakarta Sans, sudut melengkung halus,
dan bayangan berwarna (colored shadows).

Proyek ini disusun mengikuti struktur pada *Panduan Lengkap Pembuatan Website
Law Firm*: file-based routing, komponen reusable, dan Main Layout. Tahap
publikasi (Vercel) dan domain kustom (Cloudflare) sengaja **tidak**
disertakan di sini — itu bagian yang akan Anda kerjakan sendiri sesuai Tahap
7 & 8 pada panduan.

## Menjalankan di Komputer Anda

```bash
npm install
npm run dev
```

Buka `http://localhost:4321` di browser.

Untuk build produksi (dijalankan otomatis oleh Vercel saat deploy, atau bisa
Anda coba sendiri secara lokal untuk memastikan tidak ada error):

```bash
npm run build
npm run preview
```

## Struktur Folder

```
src/
├─ components/
│  ├─ Header.astro        Navigasi + logo, termasuk menu mobile
│  ├─ Footer.astro        Footer dengan navigasi, kontak, sosial media
│  ├─ Button.astro        Tombol CTA reusable (primary/ghost/dark)
│  ├─ LawyerCard.astro    Kartu profil pengacara (dipakai di /team)
│  └─ PracticeCard.astro  Kartu bidang hukum (dipakai di Beranda & /practice-areas)
├─ layouts/
│  └─ MainLayout.astro    Kerangka <html>, memasang Header + Footer + global.css
├─ pages/
│  ├─ index.astro          Beranda — hero, 3 nilai inti, preview bidang hukum
│  ├─ about.astro          Tentang — sejarah, visi-misi, statistik
│  ├─ practice-areas.astro Bidang Hukum — grid 6 layanan
│  ├─ team.astro           Tim — kartu profil pengacara
│  └─ contact.astro        Kontak — formulir, info kantor, placeholder peta
├─ data/
│  └─ content.ts           Data bidang hukum, nilai inti, dan statistik (satu sumber kebenaran)
├─ assets/images/          Gambar yang dioptimasi lewat komponen <Image />
│  ├─ logo.svg
│  └─ team/*.svg           Placeholder foto pengacara (lihat bagian di bawah)
└─ styles/
   └─ global.css            Design tokens (warna, radius, shadow) & style dasar

public/
├─ images/logo.svg          Salinan logo untuk kebutuhan statis/favicon
├─ favicon.svg / favicon.ico
```

## Mengganti Aset Placeholder

**Foto tim** — empat foto pengacara saat ini adalah placeholder bergradasi
indigo/violet berisi inisial nama. Untuk menggantinya:

1. Simpan foto asli (format `.jpg`/`.png`, idealnya potret rasio 4:5) ke
   `src/assets/images/team/`.
2. Buka `src/pages/team.astro`, ganti baris `import ... from
   '../assets/images/team/xxx.svg'` agar menunjuk ke file foto baru.
3. Astro otomatis mengompresi foto tersebut ke format modern (WebP/AVIF)
   lewat komponen `<Image />` — tidak perlu langkah tambahan.

**Alamat kantor & peta** — data alamat, telepon, dan email masih contoh.
Perbarui langsung di `src/pages/contact.astro` (dan `Footer.astro` untuk
info yang tampil di footer). Tautan Google Maps di halaman kontak saat ini
hanya placeholder; ganti `href="#"` pada elemen `#mapLink` dengan tautan
Google Maps asli setelah alamat final tersedia.

**Nama firma, tim, dan copy lain** — sebagian besar teks bidang hukum, nilai
inti, dan statistik berada di `src/data/content.ts` agar mudah diedit dari
satu tempat. Nama pengacara dan bio ada langsung di `src/pages/team.astro`.

## Catatan Teknis

- Formulir kontak di `/contact` saat ini hanya demo (menampilkan notifikasi
  sukses di browser) — belum terhubung ke backend/email. Sambungkan ke
  layanan form (mis. Formspree) atau API route Astro saat siap.
- Ikon di setiap kartu bidang hukum adalah SVG inline agar konsisten dan
  ringan, tanpa dependensi ikon eksternal.
- Publikasi ke Vercel dan penyambungan domain kustom mengikuti Tahap 7 & 8
  pada panduan — silakan lanjutkan sendiri dari sini menggunakan
  `vercel login` lalu `vercel` di root folder proyek ini.
