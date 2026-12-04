# Pembagian pekerjaan dan bukti per anggota

Tabel pertama adalah rencana penugasan awal. F/T menunjukkan lingkup rencana, bukan laporan bahwa setiap anggota telah melaksanakan seluruh cakupan tersebut. Pengujian persiapan dan pembagian presentasi dijelaskan terpisah di bawah.

| Anggota | Fitur yang ditinjau | Skenario utama | Langkah dan keluaran |
|---|---|---|---|
| Florencia | F-02, F-04–F-06, F-09–F-10; F-14–F-15 untuk Sales | T-03–T-04, T-07–T-10, T-19–T-20, T-23–T-26 untuk Sales | Periksa Customer/CRM; jalankan Quotation, approval, SO, Invoice dan Customer Payment; cocokkan eksposur, sisa tagihan dan jurnal. Catat dokumen, harapan, aktual, hasil dan tautan bukti. |
| Roger | F-03, F-07–F-08, F-11–F-14, F-18–F-19 | T-05–T-06, T-11–T-18, T-21–T-22, T-25–T-26, T-33–T-34 | Periksa SKU/harga; uji Delivery/Backorder, Transfer, RFQ/PO, Receipt, Bill, Vendor Payment dan retur. Buktikan kuantitas accepted/rejected, stok, GRNI, utang dan penolakan berlebih. |
| Fanny | F-01, F-06, F-16–F-17, F-20 | T-01–T-02, T-09–T-10 bersama Florencia, T-27–T-32, T-35–T-36 | Periksa akses role, antarmuka komersial/diskon, POS/Hold, expiry, tender, selisih kas, Reporting/drilldown dan tampilan. Catat stok/saldo/jurnal sebelum-sesudah serta penolakan. Bedakan bukti backend dan klik browser. |

## Pengujian persiapan dan pembagian presentasi

Pembagian berikut dicatat berdasarkan konfirmasi kelompok pada 3 Desember 2026 dan judul bagian dalam panduan demo A–J. Ini pembagian pengujian persiapan dan tanggung jawab penyaji; berbeda dari rencana kepemilikan modul pada Role Assignment dan bukan pernyataan bahwa presentasi sudah dilaksanakan.

| Pelaksana | Bagian panduan | Alur yang ditangani |
|---|---|---|
| Florencia Audry | A–D | A: persiapan; B: Sales dari Quotation sampai Customer Payment; C: Purchase dari RFQ sampai Vendor Payment; D: Inventory dan Internal Transfer |
| Fanny Anggata | E–H | E: POS Session, penjualan, Receipt dan Close Session; F: Hold Order; G: Return Inspection, Return Move dan Credit Note; H: Discount Approval |
| Roger Taiman | I–J | Menguji CRM hingga Quotation, Master Data, Accounting dan Audit History sebagai persiapan bagian presentasinya |

Bagian A adalah persiapan, bukan skenario transaksi tersendiri. Pelaksanaan panduan tidak otomatis menyatakan setiap fixture T-01–T-36 dijalankan ulang oleh anggota; hasil dan metode setiap T tetap mengikuti Test Results. Pencatatan ini tidak memindahkan authorship kode antaranggota.

## Cara mencatat pekerjaan

1. Gunakan QA yang terpisah dan pastikan database yang terhubung sebelum transaksi. Jangan reset database bersama.
2. Ikuti fixture dan hasil yang diminta PDF; jangan mengganti langkah dengan contoh yang hanya mirip.
3. Simpan screenshot di folder pasangan skenario yang sesuai, sertakan nomor dokumen dan kondisi sebelum/sesudah.
4. Tambahkan tanggal, nama penguji, hasil aktual, PASS/FAIL/NOT TESTED dan tautan bukti. Jika belum selesai, tulis batasnya.
5. Setelah selesai, perbarui Kelompok04_24SI3_CoffeeShop_KontribusiTim.csv dengan perubahan utama yang benar-benar dibuat, referensi F/T dan bukti review/commit.

## Penyelesaian paket

Florencia menggabungkan dokumen dan tautan final. Roger menguji CRM hingga Quotation, Master Data, Accounting dan Audit History untuk bagian presentasinya. Fanny memeriksa keterbacaan bukti, materi presentasi dan konsistensi navigasi. Ketiganya meninjau keputusan, keterbatasan dan pengungkapan AI sebelum penyerahan.

F-21 ekspor adalah Optional dan tidak diklaim selesai. Tugas bersama tetap dicatat atas pelaksana sebenarnya; tidak perlu membuat commit kosong atau memindahkan identitas commit untuk meratakan histori.
