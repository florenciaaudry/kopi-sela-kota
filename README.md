# Kopi Sela Kota — ERP Coffee Shop

Proyek Kelompok 04, kelas 24SI3. Aplikasi menghubungkan Sales/CRM, Purchase, Inventory, Invoicing, Accounting dan Point of Sale berdasarkan skenario Kopi Sela Kota.

| Anggota | NIM |
|---|---|
| Florencia Audry | 03081240032 |
| Roger Taiman | 03081240049 |
| Fanny Anggata | 03081240045 |

## Aplikasi dan akun uji

**[Buka aplikasi ERP](https://kopi-sela-kota.vercel.app)**

Pada halaman Login, pilih akun Owner, Sales, Warehouse, Procurement, Finance atau Cashier. Akun uji menggunakan data bersama dan transaksi tersimpan setelah refresh.

Pembagian kepemilikan diperbarui 3 Desember 2026 mengikuti M1–M3 pada PDF: Florencia menangani Komersial/Keuangan, Roger Rantai pasok/Keuangan, dan Fanny Kasir/Komersial. Rincian tanggung jawab dan RACI tersedia pada Role Assignment di bawah.

## Berkas pengumpulan

| Berkas | Tautan |
|---|---|
| Presentasi dan Decision Defense | [PPT kelompok](docs/pengumpulan/presentasi/Kelompok04_24SI3_CoffeeShop_Presentasi.pptx) |
| Diagram arsitektur dan data | [Arsitektur](docs/Kelompok04_24SI3_CoffeeShop_Arsitektur_Data.md) |
| Keputusan aturan bisnis | [Decision Log](docs/Kelompok04_24SI3_CoffeeShop_DecisionLog.md) |
| Hasil dan bukti pengujian | [Test Results T-01–T-36](docs/pengumpulan/bukti/Kelompok04_24SI3_CoffeeShop_TestResults_T01-T36.csv), [screenshot](docs/pengumpulan/bukti/README.md) |
| Refleksi kelompok | [Jawaban dua pertanyaan refleksi](docs/pengumpulan/Kelompok04_24SI3_CoffeeShop_Refleksi.md) |
| Rancangan dan prioritas | [18 rancangan layar](docs/pengumpulan/Kelompok04_24SI3_CoffeeShop_RancanganLayar.md), [prioritas F-01–F-21](docs/pengumpulan/Kelompok04_24SI3_CoffeeShop_PrioritasFitur.md) |
| Temuan dan perbaikan | [Defect Log](docs/Kelompok04_24SI3_CoffeeShop_DefectLog.md) |
| Pembagian peran dan kesepakatan | [Role Assignment](docs/Kelompok04_24SI3_CoffeeShop_RoleAssignment.md), [Team Agreement](docs/Kelompok04_24SI3_CoffeeShop_TeamAgreement.md) |
| Kontribusi dan histori anggota | [Tabel kontribusi](docs/pengumpulan/Kelompok04_24SI3_CoffeeShop_KontribusiTim.csv), [histori Git](docs/pengumpulan/Kelompok04_24SI3_CoffeeShop_HistoriGit.csv) |
| Penggunaan alat bantu | [Keterangan penggunaan AI](docs/Kelompok04_24SI3_CoffeeShop_PengungkapanAI.md) |

**[Tonton video demo](https://youtu.be/IBhg49SyM5E)**. Berkas pendukung tersedia pada [indeks pengumpulan](docs/pengumpulan/README.md).

Hasil tercatat: **36/36 tes backend PASS**, dengan bukti browser dan SQL/RPC sesuai cakupan pada Test Results. Hasil tersebut tidak menyatakan seluruh skenario sudah diuji penuh melalui klik browser. Kontribusi aktual anggota masih perlu dilengkapi sesuai pekerjaan dan bukti.

## Cara menjalankan

Gunakan Node.js >=20.9. Clone repositori ini, jalankan `npm ci`, lalu salin `.env.example` menjadi `.env.local` dan isi konfigurasi Supabase. Jalankan `npm run dev`, kemudian buka `http://localhost:3000/login`.

Panduan lengkap tersedia pada [petunjuk menjalankan aplikasi](docs/panduan/handoff.md). Gunakan database yang sudah dikonfigurasi; jangan menjalankan seed/setup ulang pada database bersama yang berisi histori.
