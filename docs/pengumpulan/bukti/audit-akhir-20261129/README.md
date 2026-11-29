# Pemeriksaan akhir antarmuka — 29 November 2026

Pemeriksaan tambahan dilakukan pada web QA. Bukti yang sudah valid tidak dijalankan ulang sebagai transaksi baru. Tidak ada reset, seed, migrasi, posting transaksi, atau perubahan kode aplikasi dalam sesi ini.

| Pemeriksaan | Hasil | Bukti dan batas |
|---|---|---|
| Invoice lunas | PASS pada dokumen yang diperiksa | INV00001 menampilkan PAID, Total/Paid Rp33.000, Amount Due Rp0, satu Payment CP00002. [Screenshot](Kelompok04_24SI3_CoffeeShop_invoice-paid.png), [catatan](../../../arsip/catatan-bukti/audit-akhir-20261129/invoice-paid.txt). |
| Relasi Invoice ke Sales Order | PASS | INV00001 membuka S00002; tombol kembali menunjuk Customer Invoice INV00001. Ordered/Delivered/Invoiced masing-masing 1 dan Remaining 0. [Screenshot](Kelompok04_24SI3_CoffeeShop_sales-source-navigation.png), [catatan](../../../arsip/catatan-bukti/audit-akhir-20261129/sales-source-navigation.txt). |
| Halaman struk POS | PASS pada struk yang diperiksa | POSR00010 menampilkan Paid, TEH-250 × 1, subtotal Rp6.000, PBJT Rp600, Total/Bank Rp6.600, relasi sesi dan Hold serta tombol Print Receipt / PDF. [Screenshot](Kelompok04_24SI3_CoffeeShop_pos-receipt.png), [catatan](../../../arsip/catatan-bukti/audit-akhir-20261129/pos-receipt.txt). |
| Pembukaan print preview | Dikonfirmasi pengguna | Pengguna menyampaikan “print tadi uda oke ada muncul di tempat ku”. Klik cetak dilakukan saat audit, tetapi pengendali browser timeout ketika dialog terbuka. Tidak ada screenshot dialog atau hasil kertas/PDF; pemeriksaan ini hanya menutup pertanyaan apakah preview muncul, bukan kualitas hasil cetak. |
| Form Validate Delivery | PASS untuk membuka, memilih dokumen dan membatalkan | Memilih S00001 memperlihatkan Ordered 10, Delivered 0, Remaining 10 dan Done Quantity 10. Form dibatalkan tanpa posting. [Screenshot](Kelompok04_24SI3_CoffeeShop_delivery-form.png), [catatan](../../../arsip/catatan-bukti/audit-akhir-20261129/delivery-form.txt). Posting parsial dan penolakan kuantitas memiliki bukti terpisah T-11/T-12, tidak diulang. |
| Form Delivery pada 390 × 844 | PASS pada ukuran yang diperiksa | Tombol tutup, Validate Delivery dan Batal/Kembali terlihat; form tidak terpotong pada screenshot. [Screenshot](Kelompok04_24SI3_CoffeeShop_delivery-form-mobile.png). |
| Editor Quotation dua produk pada 390 × 844 | PASS untuk editor dan preview | CBW-250 × 2 dan TEH-250 × 1; editor menyediakan Save/Discard dan Add Product; produk sama pada baris lain dinonaktifkan. Tabel bergulir di panel. [Screenshot](Kelompok04_24SI3_CoffeeShop_quotation-mobile-two-lines.png), [catatan](../../../arsip/catatan-bukti/audit-akhir-20261129/quotation-mobile-two-lines.txt). Tidak menyimpan draft. |
| Discard Quotation | PASS untuk reset isian | Dua baris kembali menjadi satu baris kosong, Quantity 1 dan Total Rp0. [Catatan](../../../arsip/catatan-bukti/audit-akhir-20261129/quotation-discard-reset.txt). Navigasi kembali mencapai Sales dengan tujuh SO yang sama. [Catatan](../../../arsip/catatan-bukti/audit-akhir-20261129/quotation-return-sales.txt). |
| Lebar halaman mobile | PASS pada halaman yang diperiksa | Pengukuran DOM: viewport 390 px, document scrollWidth 375 px; tidak ada pelebaran dokumen pada saat pemeriksaan. Ukuran browser dikembalikan ke default. |

## Penutupan cakupan

Pemeriksaan tambahan yang tercantum di tabel selesai. Tidak ditemukan kegagalan fungsi aplikasi pada langkah yang berhasil diamati; timeout kontrol browser pada Print bukan bukti tombol gagal, dan pembukaan preview dikonfirmasi pengguna. Tidak ada alasan dari pemeriksaan ini untuk mengulang 36 tes backend yang sudah lulus.

Kesimpulan berlaku pada halaman, data dan ukuran yang dicantumkan. Dokumen ini tidak menyatakan semua kombinasi status, ukuran layar, printer, perangkat atau seluruh skenario klik sudah diperiksa. Audit layar S-01–S-18 terdahulu tetap tersedia pada [laporan audit](../../../arsip/catatan-pengembangan/browser-audit-2026-11-13.md), dengan bukti transaksi yang lebih baru pada [laporan T-01–T-36](../Kelompok04_24SI3_CoffeeShop_TestResults_Bukti_T01-T36.md).

Untuk pengumpulan, gunakan klaim yang sesuai: **36/36 skenario backend PASS, dilengkapi bukti browser dan SQL/RPC serta pemeriksaan antarmuka dalam cakupan yang dicatat.** Jangan mengubahnya menjadi klaim bebas masalah 100%.
