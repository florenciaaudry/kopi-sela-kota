# Pengumpulan Kelompok 04 — 24SI3 — Coffee Shop

Tanggal penataan: 26 November 2026. Dokumen ini menjadi indeks pengumpulan; dokumen audit bertanggal lebih lama tetap merupakan catatan historis, bukan bukti pengujian ulang hari ini.

## Tautan utama

- Aplikasi presentasi: https://kopi-sela-kota.vercel.app
- Kode sumber: https://github.com/florenciaaudry/kopi-sela-kota
- Akses uji: buka halaman Login dan pilih Owner, Sales, Warehouse, Procurement, Finance atau Cashier. Konfigurasi akun disimpan di server; password tidak diterbitkan di repositori atau video. Transaksi memakai data bersama dan tersimpan.
- Video final: **belum diterima untuk dicatat**. Wajib maksimal 10 menit, memperlihatkan Sales dan Purchase sampai pembayaran serta kontrol SR.

## Peta berkas

| Persyaratan halaman 40–41 PDF | Lokasi | Status |
|---|---|---|
| Cara menjalankan | [README](../../README.md), [handoff](../panduan/handoff.md) | Tersedia |
| Diagram arsitektur dan data | [Architecture](../Kelompok04_24SI3_CoffeeShop_Arsitektur_Data.md) | Diperbarui sesuai struktur aplikasi |
| Keputusan konflik | [Decision Log](../Kelompok04_24SI3_CoffeeShop_DecisionLog.md) | Tersedia; lengkapi pembelaan seluruh SR di presentasi |
| T-01–T-36: harapan, aktual, hasil dan bukti | [Test Results](../Kelompok04_24SI3_CoffeeShop_RiwayatTestResults.md), [traceability](../Kelompok04_24SI3_CoffeeShop_RequirementsTraceability.md), [indeks bukti](./bukti/README.md) | Bukti browser lengkap belum terpenuhi |
| Defect log | [Defect Log](../Kelompok04_24SI3_CoffeeShop_DefectLog.md) | Tersedia, dibaca sesuai tanggal pengujian |
| Pengungkapan AI | [AI disclosure](../Kelompok04_24SI3_CoffeeShop_PengungkapanAI.md) | Diperbarui; alat anggota lain perlu konfirmasi |
| Role Assignment Sheet | [Pembagian peran](../Kelompok04_24SI3_CoffeeShop_RoleAssignment.md) | Nama lengkap/NIM dan tanggung jawab tersedia; kesepakatan tim disetujui 29 November 2026 |
| Team Agreement | [Kesepakatan](../Kelompok04_24SI3_CoffeeShop_TeamAgreement.md) | Disetujui seluruh anggota pada 29 November 2026 |
| Kontribusi dan histori | [Kontribusi](Kelompok04_24SI3_CoffeeShop_KontribusiTim.csv), [histori Git](Kelompok04_24SI3_CoffeeShop_HistoriGit.csv) | Pemetaan individu perlu konfirmasi; author Git bukan seluruh bukti kontribusi |
| Slide dan Decision Defense | [Presentasi](./presentasi/) | PPT penyerahan 29 November tersedia, dengan identitas dan susunan 15 menit sesuai panduan |
| Video | Belum ada tautan final yang diterima | Belum lengkap |

## Pembagian tanggung jawab

Lihat [tugas per anggota](Kelompok04_24SI3_CoffeeShop_PembagianTugas.md). Pembagian sudah disusun; hasil aktual dan persetujuan tim tetap dicatat setelah dilaksanakan.

## Rekap pengujian yang tidak perlu diulang

[Rekap tetap](bukti/Kelompok04_24SI3_CoffeeShop_RekapPengujian.md) merangkum hasil yang sudah valid. [Test Results T-01–T-36](bukti/Kelompok04_24SI3_CoffeeShop_TestResults_T01-T36.csv) memuat harapan, aktual, hasil, metode dan bukti. Backend tercatat 36 PASS/0 FAIL; pengecualian browser tetap dijelaskan. Tes dibuka kembali hanya bila ada perubahan terkait, kegagalan atau bukti bertentangan.

## Batas bukti

Hasil backend/RPC, pemeriksaan akses HTTP/RLS, screenshot visual dan pengujian klik browser merupakan jenis bukti berbeda. Angka PASS pada satu jenis tidak membuktikan seluruh alur T-01–T-36 melalui browser. File bukti disalin sebagaimana tercatat pada 18–19 November; tidak dinyatakan sebagai pengujian ulang 26 November. Pengulangan baseline dilakukan hanya pada QA, bukan database bersama.

## Yang harus dilengkapi sebelum diserahkan

1. Catat kontribusi yang benar-benar diselesaikan. Nama/NIM sudah dilengkapi; Team Agreement disetujui seluruh anggota pada 29 November 2026.
2. Tambahkan link video final; PPT penyerahan 29 November sudah disiapkan.
3. Bukti setiap langkah T-01–T-36 dengan fixture PDF yang tepat, termasuk stok/saldo sebelum dan sesudah, pesan penolakan serta jurnal. Gunakan indeks bukti untuk melihat yang sudah tersedia; keberadaan gambar tidak otomatis berarti satu skenario lengkap.
4. Periksa ulang tautan aplikasi dan akses role menjelang penyerahan. Verifikasi rilis terakhir yang tercatat bukan jaminan layanan selalu tersedia.

Pola nama tugas: `Kelompok04_24SI3_CoffeeShop_NamaItem`. Kredensial diserahkan privat bersama tautan bila diminta penguji; jangan upload file environment, key admin, atau password ke GitHub.

## Penamaan berkas

Berkas penyerahan memakai awalan `Kelompok04_24SI3_CoffeeShop_`, termasuk dokumen, tabel kontribusi, presentasi dan screenshot. README.md tetap menjadi indeks yang ditampilkan GitHub. Nama folder kode, package.json dan konfigurasi aplikasi mengikuti kebutuhan proyek.
