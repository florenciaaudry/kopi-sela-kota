# Pembagian pekerjaan dan bukti per anggota

Tabel pertama adalah rencana penugasan awal. F/T menunjukkan lingkup rencana, bukan laporan bahwa setiap anggota telah melaksanakan seluruh cakupan tersebut. Pengujian persiapan dan pembagian presentasi dijelaskan terpisah di bawah.

| Anggota | Fitur yang ditinjau | Skenario utama | Langkah dan keluaran |
|---|---|---|---|
| Florencia | F-02, F-04–F-06, F-09–F-10; F-14–F-15 untuk Sales | T-03–T-04, T-07–T-10, T-19–T-20, T-23–T-26 untuk Sales | Periksa Customer/CRM; jalankan Quotation, approval, SO, Invoice dan Customer Payment; cocokkan eksposur, sisa tagihan dan jurnal. Catat dokumen, harapan, aktual, hasil dan tautan bukti. |
| Roger | F-03, F-07–F-08, F-11–F-14, F-18–F-19 | T-05–T-06, T-11–T-18, T-21–T-22, T-25–T-26, T-33–T-34 | Periksa SKU/harga; uji Delivery/Backorder, Transfer, RFQ/PO, Receipt, Bill, Vendor Payment dan retur. Buktikan kuantitas accepted/rejected, stok, GRNI, utang dan penolakan berlebih. |
| Fanny | F-01, F-06, F-16–F-17, F-20 | T-01–T-02, T-09–T-10 bersama Florencia, T-27–T-32, T-35–T-36 | Periksa akses role, antarmuka komersial/diskon, POS/Hold, expiry, tender, selisih kas, Reporting/drilldown dan tampilan. Catat stok/saldo/jurnal sebelum-sesudah serta penolakan. Bedakan bukti backend dan klik browser. |

## Pengujian persiapan dan pembagian presentasi

| Pelaksana | Alur yang ditangani |
|---|---|
| Florencia Audry | Sales dari Quotation sampai Customer Payment; Purchase dari RFQ sampai Vendor Payment; Inventory dan Internal Transfer |
| Fanny Anggata | POS Session, penjualan, Receipt dan Close Session; Hold Order; Return Inspection, Return Move dan Credit Note; Discount Approval |
| Roger Taiman | Menguji CRM hingga Quotation, Master Data, Accounting dan Audit History sebagai persiapan bagian presentasinya |
