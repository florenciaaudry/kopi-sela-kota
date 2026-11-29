# Kopi Sela Kota — ERP Coffee Shop

Aplikasi ERP pembelajaran Kelompok 04, kelas 24SI3, untuk menghubungkan Sales/CRM, Purchase, Inventory, Invoicing, Accounting dan Point of Sale sesuai skenario tugas.

## Akses aplikasi

**[Buka aplikasi](https://kopi-sela-kota.vercel.app)** · **[Paket pengumpulan](docs/pengumpulan/README.md)** · **[Dokumentasi utama](docs/README.md)**

Pada halaman Login tersedia akun demonstrasi Owner, Sales, Warehouse, Procurement, Finance dan Cashier sesuai konfigurasi server. Akun memakai data bersama; transaksi tersimpan. Password dan key admin tidak disertakan di repositori atau video.

## Dokumen penyerahan

| Bagian | Tautan |
|---|---|
| Arsitektur dan relasi data | [Architecture](docs/Kelompok04_24SI3_CoffeeShop_Arsitektur_Data.md) |
| Keputusan bisnis | [Decision Log](docs/Kelompok04_24SI3_CoffeeShop_DecisionLog.md) |
| Hasil pengujian | [Rekap tetap](docs/pengumpulan/bukti/Kelompok04_24SI3_CoffeeShop_RekapPengujian.md), [Test Results T-01–T-36](docs/pengumpulan/bukti/Kelompok04_24SI3_CoffeeShop_TestResults_T01-T36.csv) |
| Bukti antarmuka | [Indeks screenshot](docs/pengumpulan/bukti/README.md), [pemeriksaan 29 November](docs/pengumpulan/bukti/audit-akhir-20261129/README.md) |
| Temuan dan perbaikan | [Defect Log](docs/Kelompok04_24SI3_CoffeeShop_DefectLog.md) |
| Dokumen kelompok | [Role Assignment](docs/Kelompok04_24SI3_CoffeeShop_RoleAssignment.md), [Team Agreement](docs/Kelompok04_24SI3_CoffeeShop_TeamAgreement.md), [kontribusi](docs/pengumpulan/Kelompok04_24SI3_CoffeeShop_KontribusiTim.csv), [histori Git](docs/pengumpulan/Kelompok04_24SI3_CoffeeShop_HistoriGit.csv) |
| Penggunaan AI | [AI Disclosure](docs/Kelompok04_24SI3_CoffeeShop_PengungkapanAI.md) |
| Presentasi dan video | [Presentasi](docs/pengumpulan/presentasi/), status video pada [indeks pengumpulan](docs/pengumpulan/README.md) |

**Status bukti:** 36/36 skenario backend tercatat PASS, dilengkapi pemeriksaan browser dan SQL/RPC dalam cakupan masing-masing. Ini bukan klaim seluruh skenario klik browser atau semua kombinasi layar telah diuji. Identitas/NIM, persetujuan tim, kontribusi aktual dan video yang belum final tercantum pada [checklist penyerahan](docs/pengumpulan/Kelompok04_24SI3_CoffeeShop_ChecklistPenyerahan.md).

## Menjalankan aplikasi

Gunakan Node.js >=20.9 dan npm.

```sh
git clone https://github.com/florenciaaudry/kopi-sela-kota.git
cd kopi-sela-kota
npm ci
```

Salin `.env.example` menjadi `.env.local`, isi Project URL dan publishable/anon key Supabase, lalu jalankan:

```sh
npm run dev
```

Buka `http://localhost:3000/login`. Ikuti [panduan laptop baru](docs/panduan/handoff.md) untuk konfigurasi lengkap. File akun lokal tidak ikut clone. Jangan menjalankan seed/setup ulang pada database bersama yang sudah berisi histori.

## Teknologi dan konfigurasi

Next.js App Router, TypeScript, React, Tailwind CSS, Supabase Auth/PostgreSQL/RLS dan Vercel. Tanpa konfigurasi Supabase, development dapat memakai mode demo lokal berlabel; data localStorage tersebut berbeda dari database bersama.

Key admin opsional untuk Owner New User hanya dipakai server melalui `SUPABASE_SECRET_KEY`/`SUPABASE_SERVICE_ROLE_KEY`; tidak boleh memakai prefix `NEXT_PUBLIC` atau masuk Git. Login role publik memakai konfigurasi akun server dengan pemeriksaan hostname/proyek. Lihat [deployment](docs/panduan/deployment.md).

<details>
<summary>Panduan teknis dan arsip pengembangan</summary>

- [Peta folder kode dan dokumen](docs/pengumpulan/Kelompok04_24SI3_CoffeeShop_StrukturRepositori.md)
- [Panduan pendukung](docs/panduan/README.md)
- [Arsip hasil teknis dan catatan lama](docs/arsip/README.md)
- Build: `npm run build`; pemeriksaan kode: `npm run typecheck`, `npm run lint`.
- Jalankan tes transaksi hanya sesuai cakupan dan lingkungan yang dijelaskan skrip; jangan mengulang tes persisten di data bersama tanpa koordinasi.
- Dev/build memakai Webpack. Jangan menjalankan build dan dev pada folder output yang sama; lihat panduan untuk `ERP_VERIFY_BUILD`.

</details>
