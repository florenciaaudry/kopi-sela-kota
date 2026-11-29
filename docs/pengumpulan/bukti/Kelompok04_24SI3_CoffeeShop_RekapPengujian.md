# Rekap tetap hasil uji dan aturan pemeriksaan lanjutan

Disusun 29 November 2026. Hasil tes tidak dijalankan ulang pada penyusunan dokumen ini.

## Hasil yang sudah ada — tidak perlu diulang tanpa alasan

| Cakupan | Hasil tercatat | Bukti |
|---|---|---|
| T-01–T-36 backend dengan seed PDF per transaksi | 36 PASS, 0 FAIL; database bersama tidak berubah | [Laporan asli](../../arsip/hasil-teknis/pdf-fixture-results.json), [tabel penyerahan](Kelompok04_24SI3_CoffeeShop_TestResults_T01-T36.csv) |
| Langkah browser QA T-01–T-36 | Setiap ID memiliki bukti; hasil per langkah tercatat dengan batas metode | [Laporan per skenario](Kelompok04_24SI3_CoffeeShop_TestResults_Bukti_T01-T36.md) |
| Replay RFQ/Receipt/Bill | PASS SQL/RPC: referensi sama, tidak menambah posting/stok/utang | [T-16/T-26](../../arsip/catatan-bukti/T-15_T-16/T-16-T-26-live-sql.txt) |
| Replay Hold dan cancel berulang | PASS SQL/RPC: tidak menggandakan reservasi/posting | [T-30](../../arsip/catatan-bukti/T-29_T-30/T-30-live-replay-cancel.txt) |
| Replay pembayaran POS | PASS SQL/RPC: Cash Rp72.600 tidak tercatat dua kali; receipt tidak menjadi invoice Sales | [T-32](../../arsip/catatan-bukti/T-31_T-32/T-32-live-replay-no-extra-invoice.txt) |
| Replay Credit Note | PASS SQL/RPC: satu Credit Note dan jumlah jurnal tetap | [T-34](../../arsip/catatan-bukti/T-33_T-34/T-34-replay-live-sql.txt) |
| Hold setelah expiry dan refresh | Status Expired, reservasi nol, Receipt/Journal Entries nol, satu audit expire tetap | [Bukti 29 November](T-29_T-30/Kelompok04_24SI3_CoffeeShop_T-30-expired-refresh-20261129.png) |

## Arti lengkap pada paket hasil uji

Tabel penyerahan memuat semua 36 ID, harapan dari PDF, aktual backend dan browser yang tercatat, hasil, tanggal, metode dan rujukan bukti. Hasil backend dan browser sengaja dipisahkan. Keterangan PASS backend tidak boleh diubah menjadi klaim semua skenario sudah dijalankan penuh melalui klik browser.

Pengujian replay tepat dilakukan melalui permintaan identitas yang sama di SQL/RPC; tombol yang terkunci setelah konfirmasi tidak menjadi bukti replay dengan identitas sama. Bukti SQL/RPC tersebut tetap sah untuk cakupannya, tanpa diberi label klik browser.

## Pengecualian yang tetap terbuka

- Pembuktian 36 skenario seluruhnya melalui klik browser dengan tanggal/jam, customer dan prasyarat persis PDF belum lengkap. Tanggal browser mengikuti waktu pengujian; sebagian prasyarat retur/session disiapkan RPC.
- Bukti expiry 29 November adalah observasi Hold historis, bukan pengukuran baru 10 menit dari baseline. Customer dokumen kosong, bukan C06. Suite backend terpisah tidak membuktikan scheduler live.
- Pemeriksaan tambahan Invoice Paid, navigasi sumber, struk, form Delivery dan Quotation mobile sudah selesai dalam cakupannya; pembukaan print preview dikonfirmasi pengguna. Lihat [audit akhir 29 November](pemeriksaan-tampilan/README.md). Seluruh kombinasi state/ukuran dan kualitas hasil cetak tidak diklaim telah diperiksa.

## Kapan pengujian dibuka kembali

Ulangi hanya jika kode/migrasi terkait berubah, ditemukan kegagalan, atau ada bukti yang bertentangan. Catat ID, alasan, hasil lama dan hasil baru. Perubahan dokumen atau pengelompokan screenshot tidak memerlukan pengulangan transaksi. Pemulihan baseline QA tidak diperlukan hanya untuk menyalin hasil yang sudah valid.

Dokumen ini tidak menyatakan persetujuan dosen atau kelulusan produksi. Persetujuan tim, kontribusi aktual dan video tetap diperiksa terpisah dari hasil tes.
