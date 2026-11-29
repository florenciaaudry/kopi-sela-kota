# Test Results T-01–T-36 — ketentuan, hasil dan bukti

Disusun 29 November 2026 dari ketentuan PDF dan bukti yang tersimpan. Ini audit dokumentasi, bukan pelaksanaan tes baru. Setiap ID memiliki berkas bukti; tidak seluruhnya membuktikan semua langkah melalui browser dengan fixture persis. PASS backend hanya berlaku untuk suite terisolasi sesuai laporan sumber.

Sumber: [laporan backend](../../arsip/hasil-teknis/pdf-fixture-results.json), [catatan browser asli](catatan-browser-20261118-19.json), [indeks berkas](indeks.csv). Tanggal/jam dan prasyarat sebagian pengujian browser berbeda dari fixture PDF; beberapa replay dilakukan lewat SQL/RPC, bukan klik browser.

## Bagian yang masih harus dibuktikan

- T-30: pemeriksaan browser 29 November menambahkan bukti Hold historis Expired, reservasi kedua baris nol, Receipt/Journal Entries nol, satu audit System expire dan hasil sama setelah refresh. Ini melengkapi observasi pasca-expiry, tetapi bukan pengulangan waktu fixture 09.06–09.16 atau seluruh rantai T-30 dari baseline baru.
- T-16, T-20, T-26, T-28, T-30, T-32 dan T-34: beberapa pembuktian penolakan/replay/jumlah posting memakai backend atau SQL/RPC. Jangan menyebut semuanya sebagai alur klik browser.
- T-09, T-29, T-33, T-35 dan skenario terkait: tanggal/jam atau prasyarat disesuaikan/disiapkan di luar alur klik. Kesesuaian setiap langkah dan angka harus ditinjau dengan ketentuan di bawah.
- Verifikasi visual tiap bukti terhadap seluruh dokumen, audit, jurnal dan kondisi sebelum/sesudah yang diwajibkan tetap diperlukan. File yang ada tidak otomatis mengubah status menjadi lengkap.

## T-01

**Situasi dan harapan menurut PDF:**

Situasi: Owner masuk dan membuka beranda seed awal. Hasil harapan: Terlihat 7 aplikasi: Sales, CRM, Purchase, Inventory, Accounting, Invoicing, Point of Sale; 15 SKU dan 2 lokasi tersedia. Bukti wajib: Tangkapan beranda, peran aktif, dan daftar seed.

**Hasil aktual yang tercatat:**

- `T-01` — PASS: Real Owner QA login; seven apps; initial AR220000 AP300000 Cash500000 Bank10000000; On Hand480 Reserved10 Available470; 15 products, two locations.
- `T-01-inventory` — PASS: Baseline Inventory: 15 SKU, two locations, On Hand480 and Inventory Value4290000 verified from live QA browser.

**Hasil backend terisolasi:** PASS — Seven applications / six roles / opening snapshot. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-01-inventory.png](./T-01_T-02/T-01-inventory.png)
- [T-01-inventory.txt](./T-01_T-02/T-01-inventory.txt)
- [T-01.png](./T-01_T-02/T-01.png)
- [T-01.txt](./T-01_T-02/T-01.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-02

**Situasi dan harapan menurut PDF:**

Situasi: Cashier membuka alamat jurnal secara langsung; lalu memuat ulang beranda dan memeriksa S00001. Hasil harapan: Tentukan berdasarkan SR-15, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Bukti penolakan akses dan data yang tetap ada sesudah refresh.

**Hasil aktual yang tercatat:**

- `T-02-denied` — PARTIAL: Cashier direct Accounting URL shows access-denied/404; no journal visible. Reload/persistence part pending.
- `T-02` — PASS: Cashier direct Accounting access denied (separate screenshot); Owner reload retains S00001 as Sales Order, total330000, baseline date2026-10-20.

**Hasil backend terisolasi:** PASS — Cashier denied journal/posting; reload retains S00001. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-02-denied.png](./T-01_T-02/T-02-denied.png)
- [T-02-denied.txt](./T-01_T-02/T-02-denied.txt)
- [T-02.png](./T-01_T-02/T-02.png)
- [T-02.txt](./T-01_T-02/T-02.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-03

**Situasi dan harapan menurut PDF:**

Situasi: Sales membuka C06, menyimpan termin COD dan credit limit 0, lalu membaca C02. Hasil harapan: C06 tersimpan dengan COD/limit Rp0; C02 berpiutang Rp220.000, limit Rp300.000 dan ruang kredit Rp80.000. Bukti wajib: Form kontak setelah refresh dan daftar piutang C02.

**Hasil aktual yang tercatat:**

- `T-03-C06` — PASS: Sales saved C06 through Edit/Save; COD and Credit Limit0 preserved.
- `T-03` — PASS: Sales C06 Save preserved COD/zero; C02 NET7 limit300000, unpaid/exposure220000 and remaining80000 visible.

**Hasil backend terisolasi:** PASS — Sales saves C06 COD zero / C02 terms and exposure. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-03-C06.png](./T-03_T-04/T-03-C06.png)
- [T-03-C06.txt](./T-03_T-04/T-03-C06.txt)
- [T-03.png](./T-03_T-04/T-03.png)
- [T-03.txt](./T-03_T-04/T-03.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-04

**Situasi dan harapan menurut PDF:**

Situasi: C02 meminta kredit untuk 3 CBW-250 @ Rp30.000, tanpa diskon, dari WH-TBT. Hasil harapan: Tentukan berdasarkan SR-08, SR-18, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Perhitungan eksposur, pesan keputusan, dan keadaan reservasi setelahnya.

**Hasil aktual yang tercatat:**

- `T-04-exposure` — PASS: After rejected credit confirmation, C02 exposure remains220000, remaining80000 and Sales Orders(0).
- `T-04-orders` — PASS: Rejected C02 confirmation leaves exactly one original S00001 Sales Order, total330000.
- `T-04` — PASS: C02 three-unit quotation rejected for exposure319000>300000; no new SO, exposure remains220000, Inventory remains480 units/value4290000.

**Hasil backend terisolasi:** PASS — C02 99000 exceeds 300000 credit with opening AR220000. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-04-exposure.png](./T-03_T-04/T-04-exposure.png)
- [T-04-exposure.txt](./T-03_T-04/T-04-exposure.txt)
- [T-04-orders.png](./T-03_T-04/T-04-orders.png)
- [T-04-orders.txt](./T-03_T-04/T-04-orders.txt)
- [T-04.png](./T-03_T-04/T-04.png)
- [T-04.txt](./T-03_T-04/T-04.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-05

**Situasi dan harapan menurut PDF:**

Situasi: Warehouse membandingkan kartu CBW-250 dan CBW-500 tanpa mengubah data. Hasil harapan: CBW-250: harga Rp30.000, biaya Rp15.000, stok 60; CBW-500: harga Rp40.000, biaya Rp22.000, stok 30. Keduanya unit unit. Bukti wajib: Dua kartu varian dan ringkasan stok per SKU.

**Hasil aktual yang tercatat:**

- `T-05-CBW250` — PASS: Warehouse Product detail CBW250: size250ml unit unit SalesPrice30000 StandardCost15000; baseline stock40/10/30 WH and20 CAFE.
- `T-05` — PASS: Warehouse compared CBW250/500 browser cards: sizes250/500ml, SalesPrice30000/40000, StandardCost15000/22000, unit unit, separate stocks. No data changes.

**Hasil backend terisolasi:** PASS — Distinct CBW250/500 dimensions and costs. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-05-CBW250.png](./T-05_T-06/T-05-CBW250.png)
- [T-05-CBW250.txt](./T-05_T-06/T-05-CBW250.txt)
- [T-05.png](./T-05_T-06/T-05.png)
- [T-05.txt](./T-05_T-06/T-05.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-06

**Situasi dan harapan menurut PDF:**

Situasi: Owner mencoba SKU CBW-250 duplikat, lalu mengubah harga katalog CBW-250 menjadi Rp36.000; baca S00001. Hasil harapan: Tentukan berdasarkan SR-07, SR-12, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Pesan duplikat, katalog, serta harga baris pesanan yang telah dikonfirmasi.

**Hasil aktual yang tercatat:**

- `T-06-duplicate` — PASS: Owner New Product CBW250 submitted through browser; duplicate SKU rejected.
- `T-06-price` — PASS: Owner changed current CBW250 Sales Price to36000 via browser; original stock remains40 WH and20 CAFE.
- `T-06` — PASS: Duplicate SKU rejected; catalogue now36000 but original S00001 remains unit price30000, quantity10, tax30000,total330000; stock unchanged.

**Hasil backend terisolasi:** PASS — Duplicate SKU rejected; catalogue edit preserves locked order. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-06-duplicate.png](./T-05_T-06/T-06-duplicate.png)
- [T-06-duplicate.txt](./T-05_T-06/T-06-duplicate.txt)
- [T-06-price.png](./T-05_T-06/T-06-price.png)
- [T-06-price.txt](./T-05_T-06/T-06-price.txt)
- [T-06.png](./T-05_T-06/T-06.png)
- [T-06.txt](./T-05_T-06/T-06.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-07

**Situasi dan harapan menurut PDF:**

Situasi: Sales mengubah L00001 menjadi Opportunity pada tahap Qualified tanpa membuat pesanan baru. Hasil harapan: Nilai perkiraan neto Rp300.000; probabilitas 40%; nilai tertimbang Rp120.000; relasi C03 tetap ada. Bukti wajib: Kanban, kartu peluang, dan relasi kontak.

**Hasil aktual yang tercatat:**

- `T-07` — PASS: Sales changed L00001 New→Qualified through Update Stage; expected revenue300000, probability40%, weighted120000, quantity10 preserved; no order created.

**Hasil backend terisolasi:** PASS — Qualified opportunity retains expected revenue/probability. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-07.png](./T-07_T-08/T-07.png)
- [T-07.txt](./T-07_T-08/T-07.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-08

**Situasi dan harapan menurut PDF:**

Situasi: Sales mencoba menandai peluang L00001 sebagai Lost tanpa alasan, kemudian mengisi alasan “Jadwal acara berubah”. Hasil harapan: Tentukan berdasarkan SR-13, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Penolakan awal, tahap akhir, alasan dan catatan perubahan.

**Hasil aktual yang tercatat:**

- `T-08-empty` — PASS: Lost stage without reason rejected; L00001 remains Qualified and expected revenue unchanged.
- `T-08` — PASS: Lost without reason rejected; Lost with Jadwal acara berubah persisted on L00001.

**Hasil backend terisolasi:** PASS — Lost reason required and persisted. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-08-empty.png](./T-07_T-08/T-08-empty.png)
- [T-08-empty.txt](./T-07_T-08/T-08-empty.txt)
- [T-08.png](./T-07_T-08/T-08.png)
- [T-08.txt](./T-07_T-08/T-08.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-09

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-07 (fixture): peluang C03 dari L00001 menjadi Quotation 10 CBW-250 dari WH-TBT. Pratinjau diskon 5%, lalu kembalikan diskon 0% dan konfirmasikan sebagai S00002. Hasil harapan: Pratinjau 5%: neto Rp285.000, PBJT Rp28.500, total Rp313.500. Saat konfirmasi 0%: total Rp330.000; WH-TBT On Hand 40, Reserved 20, Available 20; eksposur C03 Rp330.000; piutang baru Rp0. Bukti wajib: Quotation, Sales Order, persetujuan/otorisasi diskon, reservasi dan eksposur.

**Hasil aktual yang tercatat:**

- `T-09-preview` — PASS: Quotation from L00001 prefilled C03,10CBW250. Discount5% live preview net285000 PBJT28500 total313500.
- `T-09-order` — PASS: Sales created Q00001 from L00001, preview5%313500, reset0%, confirmed S00002 total330000 with source links and locked snapshot; actual test date2026-11-18.
- `T-09` — PASS: Confirmed S00002 total330000 from L00001/Q00001; WH CBW250 OnHand40 Reserved20 Available20, CAFE20. Preview5%313500 separate evidence.

**Hasil backend terisolasi:** PASS — Quotation 5 percent preview, reset zero, confirmed reservation. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-09-order.png](./T-09_T-10/T-09-order.png)
- [T-09-order.txt](./T-09_T-10/T-09-order.txt)
- [T-09-preview.png](./T-09_T-10/T-09-preview.png)
- [T-09-preview.txt](./T-09_T-10/T-09-preview.txt)
- [T-09.png](./T-09_T-10/T-09.png)
- [T-09.txt](./T-09_T-10/T-09.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-10

**Situasi dan harapan menurut PDF:**

Situasi: Sales membuat Quotation C03 sebanyak 10 CBW-250 dengan diskon 6%, tanpa persetujuan; Owner kemudian menyetujui dan pesanan dikonfirmasi. Coba ubah harga setelah konfirmasi. Hasil harapan: Tentukan berdasarkan SR-07, SR-08, SR-18, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Penahanan awal, persetujuan Owner, angka sesudahnya dan penolakan perubahan.

**Hasil aktual yang tercatat:**

- `T-10-pending` — PASS: Sales Quotation6% PendingApproval total310200; Confirm tidak ada sampai Owner menyetujui.
- `T-10-approved` — PASS: Owner ApproveDiscount revision1: Approved, ConfirmSalesOrder tersedia.
- `T-10-confirmed` — PASS: Sales setelah approval Owner mengonfirmasi S00002 total310200, discount6% terkunci.
- `T-10-over` — PASS: Discount11% diblokir native rangeOverflow max10; tidak ada draft/SO tambahan dari submit ini. Server refusal dibuktikan backend.

**Hasil backend terisolasi:** PASS — Six percent requires revision-specific Owner approval and locks. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-10-approved.png](./T-09_T-10/T-10-approved.png)
- [T-10-approved.txt](./T-09_T-10/T-10-approved.txt)
- [T-10-confirmed.png](./T-09_T-10/T-10-confirmed.png)
- [T-10-confirmed.txt](./T-09_T-10/T-10-confirmed.txt)
- [T-10-over.png](./T-09_T-10/T-10-over.png)
- [T-10-over.txt](./T-09_T-10/T-10-over.txt)
- [T-10-pending.png](./T-09_T-10/T-10-pending.png)
- [T-10-pending.txt](./T-09_T-10/T-10-pending.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-11

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-09 (fixture): Warehouse memvalidasi pengiriman 8 dari 10 CBW-250 milik C03. Hasil harapan: Delivered 8 dan Backorder 2; WH-TBT On Hand 32, Reserved 12, Available 20; total perusahaan 472 unit; persediaan Rp4.170.000; COGS Rp120.000; piutang tetap Rp220.000. Bukti wajib: Delivery Done, Backorder, ringkasan stok dan jurnal biaya.

**Hasil aktual yang tercatat:**

- `T-11-stock` — PASS: Delivery 8: WH-TBT On Hand 32, Reserved 12, Available 20; CAFE 20.
- `T-11-inventory` — PASS: Setelah Delivery 8, total stok 472 unit dan Inventory Value Rp4.170.000.
- `T-11-order` — PASS: SO S00002: Ordered10 Delivered8 Remaining2; satu DN00001. Invoice berikutnya 8 unit sudah dibuat terpisah.

**Hasil backend terisolasi:** PASS — Eight delivered and two backordered / COGS. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-11-inventory.png](./T-11_T-12/T-11-inventory.png)
- [T-11-inventory.txt](./T-11_T-12/T-11-inventory.txt)
- [T-11-order.png](./T-11_T-12/T-11-order.png)
- [T-11-order.txt](./T-11_T-12/T-11-order.txt)
- [T-11-stock.png](./T-11_T-12/T-11-stock.png)
- [T-11-stock.txt](./T-11_T-12/T-11-stock.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-12

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-11 (fixture): ajukan pengiriman 3 pada Backorder yang tersisa 2; setelah keputusan kontrol, kirim sisa 2 yang sah. Hasil harapan: Tentukan berdasarkan SR-02, SR-04, SR-14, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Hasil permintaan berlebih, dokumen pengiriman sisa, stok dan COGS akhir.

**Hasil aktual yang tercatat:**

- `T-12-over` — PASS: Sisa2: input3 diblokir validasi browser rangeOverflow=true,max2; belum mengirim transaksi. Validasi server dibuktikan suite backend terpisah.
- `T-12-delivery` — PASS: Setelah penolakan3, valid2 diposting DN00002; S00002 Delivered.
- `T-12-stock` — PASS: Valid2 tambahan: OnHand470 Reserved10 Available460.

**Hasil backend terisolasi:** PASS — Over-delivery blocked, remainder two can be delivered once. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-12-delivery.png](./T-11_T-12/T-12-delivery.png)
- [T-12-delivery.txt](./T-11_T-12/T-12-delivery.txt)
- [T-12-over.png](./T-11_T-12/T-12-over.png)
- [T-12-over.txt](./T-11_T-12/T-12-over.txt)
- [T-12-stock.png](./T-11_T-12/T-12-stock.png)
- [T-12-stock.txt](./T-11_T-12/T-12-stock.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-13

**Situasi dan harapan menurut PDF:**

Situasi: Warehouse mentransfer 5 CBW-250 dari WH-TBT ke CAFE-TBT. Hasil harapan: WH-TBT 35/10/25; CAFE-TBT 25/0/25; total CBW-250 60, total semua SKU 480 dan nilai Rp4.290.000. Pendapatan, PBJT dan jurnal baru Rp0. Bukti wajib: Transfer Done serta stok kedua lokasi sebelum/sesudah.

**Hasil aktual yang tercatat:**

- `T-13` — PASS: Transfer5 WH→CAFE berhasil: WH35 reserved10 available25; CAFE25/0/25; total480 value4290000.

**Hasil backend terisolasi:** PASS — Transfer five preserves total company quantity/value. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-13.png](./T-13_T-14/T-13.png)
- [T-13.txt](./T-13_T-14/T-13.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-14

**Situasi dan harapan menurut PDF:**

Situasi: Warehouse mengajukan transfer 31 CBW-250 dari WH-TBT ke CAFE-TBT pada baseline. Hasil harapan: Tentukan berdasarkan SR-04, SR-10, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Perhitungan Available dan saldo kedua lokasi setelah keputusan.

**Hasil aktual yang tercatat:**

- `T-14` — PASS: WH CBW40 Reserved10 Available30: transfer31 ditolak server, inventory tetap480/value4290000.

**Hasil backend terisolasi:** PASS — Transfer thirty-one exceeds Available thirty. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-14.png](./T-13_T-14/T-14.png)
- [T-14.txt](./T-13_T-14/T-14.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-15

**Situasi dan harapan menurut PDF:**

Situasi: Procurement membuat RFQ untuk V01 berisi 20 CBW-250, lalu mengonfirmasi PO00002. Hasil harapan: Harga beli Rp15.000; neto dan total PO Rp300.000, pajak Rp0; stok 480 dan utang Rp300.000 tidak berubah. Bukti wajib: RFQ, PO dan ringkasan stok/utang.

**Hasil aktual yang tercatat:**

- `T-15-order` — PASS: Browser RFQ V01 CBW250 qty20 @15000 dikonfirmasi menjadi PO00002 Rp300000; accepted/rejected/billed0.

**Hasil backend terisolasi:** PASS — RFQ twenty becomes PO300000 without stock/AP. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-15-order.png](./T-15_T-16/T-15-order.png)
- [T-15-order.txt](./T-15_T-16/T-15-order.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-16

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-15 (fixture): ulangi konfirmasi PO00002 dengan identitas peristiwa yang sama dan coba mengubah harga terkonfirmasi. Hasil harapan: Tentukan berdasarkan SR-14, SR-19, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Nomor dokumen, histori dan jumlah posting.

**Hasil aktual yang tercatat:**

- `T-16-ui-lock` — PARTIAL: Confirmed RFQ terkunci; Edit/Confirm tidak ditampilkan, relasi tetap PO00002. Replay identity perlu bukti backend, bukan klik browser.

**Hasil backend terisolasi:** PASS — RFQ confirmation replay and locked edits. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-16-T-26-live-sql.txt](./T-15_T-16/T-16-T-26-live-sql.txt)
- [T-16-ui-lock.png](./T-15_T-16/T-16-ui-lock.png)
- [T-16-ui-lock.txt](./T-15_T-16/T-16-ui-lock.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-17

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-15 (fixture): PO00002 menerima kedatangan 20 CBW-250 di WH-TBT; 16 diterima-baik dan 4 ditolak serta dikembalikan langsung kepada pemasok. Hasil harapan: WH-TBT 56/10/46; CAFE-TBT 20; CBW-250 perusahaan 76; semua SKU 496 unit; persediaan Rp4.530.000; barang diterima belum ditagih Rp240.000; utang tetap Rp300.000. Bukti wajib: Receipt, hasil pemeriksaan, stok dan jurnal penerimaan.

**Hasil aktual yang tercatat:**

- `T-17-receipt` — PASS: PO00002 Received: ordered20 accepted16 rejected4 remaining0; PO00001 untouched. GR00002 (sequence gap after rejected attempt; not extra receipt).
- `T-17-inventory` — PASS: Receipt accepted16: OnHand496, Inventory Value Rp4.530.000. Rejected4 tidak masuk stok.

**Hasil backend terisolasi:** PASS — Receipt accepts sixteen rejects four. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-17-inventory.txt](./T-17_T-18/T-17-inventory.txt)
- [T-17-receipt.png](./T-17_T-18/T-17-receipt.png)
- [T-17-receipt.txt](./T-17_T-18/T-17-receipt.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-18

**Situasi dan harapan menurut PDF:**

Situasi: Pada PO00001, masukkan datang 20 CBW-250 tetapi diterima-baik 21 dan ditolak 0. Hasil harapan: Tentukan berdasarkan SR-06, SR-19, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Pesan pemeriksaan jumlah dan saldo stok/jurnal setelah percobaan.

**Hasil aktual yang tercatat:**

- `T-18` — PASS: Browser Receipt PO00001 accepted21 rejected0 ditolak server: melebihi sisa kuantitas20; tabel tetap accepted0/rejected0.

**Hasil backend terisolasi:** PASS — Receipt twenty-one on order twenty rejected. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-18.png](./T-17_T-18/T-18.png)
- [T-18.txt](./T-17_T-18/T-18.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-19

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-11 (fixture): Finance mem-posting invoice untuk kuantitas C03 yang sudah dikirim, tanpa diskon. Hasil harapan: Invoice 8 unit: neto Rp240.000, PBJT Rp24.000, total/sisa Rp264.000; piutang perusahaan Rp484.000; persediaan tetap Rp4.170.000; eksposur C03 Rp330.000. Bukti wajib: Invoice Posted, tautan Delivery, piutang dan perhitungan eksposur.

**Hasil aktual yang tercatat:**

- `T-19-invoice` — PASS: Dibuat melalui Create Invoice: INV00001 sumber S00002, quantity 8, net Rp240.000, PBJT Rp24.000, total/due Rp264.000.

**Hasil backend terisolasi:** PASS — Delivered-based invoice eight / 240000 plus24000. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-19-invoice.png](./T-19_T-20/T-19-invoice.png)
- [T-19-invoice.txt](./T-19_T-20/T-19-invoice.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-20

**Situasi dan harapan menurut PDF:**

Situasi: Pada baseline, minta invoice final 10 CBW-250 dari S00001 yang belum memiliki Delivery Done. Hasil harapan: Tentukan berdasarkan SR-01, SR-02, SR-18, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Keputusan aplikasi, Delivered/To Invoice dan jumlah jurnal.

**Hasil aktual yang tercatat:**

- `T-20-ui` — PASS: Baseline S1 belumDelivery: CreateInvoice tidak menyediakan SO (Tidak ada pilihan tersedia); hanya openingAR220000. Server direct-call rejection diperiksa terpisah.

**Hasil backend terisolasi:** PASS — No final invoice before delivery. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-20-live-sql.txt](./T-19_T-20/T-20-live-sql.txt)
- [T-20-ui.png](./T-19_T-20/T-20-ui.png)
- [T-20-ui.txt](./T-19_T-20/T-20-ui.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-21

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-17 (fixture): Finance mem-posting Vendor Bill V01 untuk 16 CBW-250 yang diterima-baik. Hasil harapan: Vendor Bill Rp240.000, pajak beli Rp0; utang perusahaan Rp540.000; saldo barang diterima belum ditagih Rp0; persediaan tetap Rp4.530.000. Bukti wajib: PO, Receipt, Bill dan rekonsiliasi akun 2103.

**Hasil aktual yang tercatat:**

- `T-21-bill` — PASS: Bill qty16 dibuat BILL00001 sumberPO2 total240000; openingAP300000 terpisah.

**Hasil backend terisolasi:** PASS — Bill sixteen / GRNI cleared / AP540000. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-21-bill.png](./T-21_T-22/T-21-bill.png)
- [T-21-bill.txt](./T-21_T-22/T-21-bill.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-22

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-17 (fixture): pemasok mengirim Vendor Bill untuk seluruh 20 CBW-250 pada PO00002. Hasil harapan: Tentukan berdasarkan SR-05, SR-06, SR-19, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Perbandingan PO/Receipt/Bill dan hasil penahanan selisih.

**Hasil aktual yang tercatat:**

- `T-22` — PASS: Vendor Bill qty20 ditolak server three-way match: Accepted belum ditagih16; tidak ada Bill baru.

**Hasil backend terisolasi:** PASS — Supplier bill twenty held by three-way match. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-22.txt](./T-21_T-22/T-22.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-23

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-19 (fixture): terima pembayaran C03 Rp100.000 melalui Bank pada 20 Oktober 2026. Hasil harapan: Sisa invoice Rp164.000; piutang perusahaan Rp384.000; Bank Rp10.100.000; Kas Rp500.000; invoice belum Paid; eksposur C03 Rp230.000. Bukti wajib: Payment, sisa tagihan, buku Bank dan relasi invoice.

**Hasil aktual yang tercatat:**

- `T-23-payment` — PASS: Pembayaran Bank Rp100.000 melalui formulir dokumen berhasil; INV00001 Paid Rp100.000, Amount Due Rp164.000.
- `T-23-balances` — PASS: Sesudah pembayaran: AR Rp384.000, AP Rp300.000, Cash Rp500.000, Bank Rp10.100.000.
- `T-23-exposure` — PASS: C03 unpaid164000 + uninvoiced66000 = exposure230000; invoice tidak dihitung ganda.

**Hasil backend terisolasi:** PASS — Customer payment100000 / due164000 / AR384000. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-23-balances.png](./T-23_T-24/T-23-balances.png)
- [T-23-balances.txt](./T-23_T-24/T-23-balances.txt)
- [T-23-exposure.png](./T-23_T-24/T-23-exposure.png)
- [T-23-exposure.txt](./T-23_T-24/T-23-exposure.txt)
- [T-23-payment.png](./T-23_T-24/T-23-payment.png)
- [T-23-payment.txt](./T-23_T-24/T-23-payment.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-24

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-21 (fixture): bayar Bill V01 Rp100.000 melalui Bank, lalu coba pembayaran berikutnya Rp140.001 pada Bill yang sama. Hasil harapan: Tentukan berdasarkan SR-11, SR-14, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Pembayaran pertama, penolakan pembayaran kedua, sisa Bill dan saldo Bank.

**Hasil aktual yang tercatat:**

- `T-24-partial` — PASS: Vendor Bill240000 dibayar100000 Bank; Amount Due140000.
- `T-24-over` — PASS: Percobaan140001 atas due140000 ditolak server: pembayaran melebihi saldo Vendor Bill.

**Hasil backend terisolasi:** PASS — Vendor partial100000 and overpayment140001 rejected. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-24-over.png](./T-23_T-24/T-24-over.png)
- [T-24-over.txt](./T-23_T-24/T-24-over.txt)
- [T-24-partial.txt](./T-23_T-24/T-24-partial.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-25

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-23 (fixture): Finance membaca Journal Entries dan General Ledger untuk transaksi C03, tanpa jurnal pembuka. Hasil harapan: Debit transaksi = kredit transaksi Rp484.000: Delivery Rp120.000, invoice Rp264.000, Payment Rp100.000. Penjualan Rp240.000, PBJT Rp24.000 dan COGS Rp120.000. Bukti wajib: Jurnal per dokumen, total debit/kredit dan tautan dokumen asal.

**Hasil aktual yang tercatat:**

- `T-25` — PASS: Tiga jurnal transaksi: Delivery D/K120000, Invoice D/K264000, Payment D/K100000; total D=K484000, opening terpisah.

**Hasil backend terisolasi:** PASS — All sales journals balanced with exact ledger amounts. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-25.png](./T-25_T-26/T-25.png)
- [T-25.txt](./T-25_T-26/T-25.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-26

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-21 (fixture): ulangi peristiwa validasi Receipt dan posting Bill dengan identitas yang sama. Hasil harapan: Tentukan berdasarkan SR-14, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Jumlah jurnal sebelum/sesudah, nomor referensi dan saldo buku besar.

**Hasil aktual yang tercatat:**

- `T-26-accounting` — PASS: Setelah replay identitas sama melalui RPC liveSQL: satuReceipt satuBill, AP540000 stok496 value4530000; jurnal Receipt GRNIcredit240000 dan BillGRNIdebit240000. Bukan klik browser replay.

**Hasil backend terisolasi:** PASS — Receipt/Bill replay creates no duplicate stock/journal. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-26-accounting.png](./T-25_T-26/T-26-accounting.png)
- [T-26-accounting.txt](./T-25_T-26/T-26-accounting.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-27

**Situasi dan harapan menurut PDF:**

Situasi: Cashier membuka POS/00001 dengan kas awal Rp100.000, tanpa pesanan. Hasil harapan: Sesi dibuka sekali; kas laci Rp100.000 merupakan bagian Kas perusahaan Rp500.000. Keranjang tertahan 0; stok 480; penjualan dan jurnal baru Rp0. Bukti wajib: Kontrol pembukaan, daftar pesanan dan Kas perusahaan.

**Hasil aktual yang tercatat:**

- `T-27-session` — PASS: Cashier Open Session: seed POS/00001 diaktifkan Open, opening/expected100000.

**Hasil backend terisolasi:** PASS — Opening control POS00001 without new money/journal. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-27-session.png](./T-27_T-28/T-27-session.png)
- [T-27-session.txt](./T-27_T-28/T-27-session.txt)
- [T-27-T-32-unpaid-balances-live-sql.txt](./T-27_T-28/T-27-T-32-unpaid-balances-live-sql.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-28

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-27 (fixture): tanpa penjualan, Cashier menghitung kas akhir Rp99.000, mencoba menutup sesi lalu meminta persetujuan Owner atas alasan “Selisih hitung”. Hasil harapan: Tentukan berdasarkan SR-15, SR-16, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Kas harapan/hitung, selisih, penahanan penutupan dan persetujuan.

**Hasil aktual yang tercatat:**

- `T-28-reason` — PASS: Counted99000 vs Expected100000 tanpa alasan ditolak: Alasan wajib untuk selisih kas.
- `T-28-pending` — PASS: Cashier close dengan Selisih hitung: Pending Approval, expected100000 counted99000 difference-1000, belum Closed.
- `T-28-approved` — PASS: Owner Approve&Close berhasil; bukti approval Nadia timestamp selisih-1000 alasan Selisih hitung, tombolapprovalhilang. Replay identity backend terpisah.
- `T-28-closed` — PASS: POS00001 Closed setelah Owner, metadata approval tersimpan.

**Hasil backend terisolasi:** PASS — Cash variance pending then Owner approval exactly once. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-28-approved.txt](./T-27_T-28/T-28-approved.txt)
- [T-28-closed.png](./T-27_T-28/T-28-closed.png)
- [T-28-closed.txt](./T-27_T-28/T-28-closed.txt)
- [T-28-pending.png](./T-27_T-28/T-28-pending.png)
- [T-28-pending.txt](./T-27_T-28/T-28-pending.txt)
- [T-28-reason.png](./T-27_T-28/T-28-reason.png)
- [T-28-reason.txt](./T-27_T-28/T-28-reason.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-29

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-27 (fixture): pelanggan C06 menahan pesanan P00001 berisi 2 CBW-250 dan 1 TEH-250 pada pukul 09.00 WIB; periksa pukul 09.05 WIB. Hasil harapan: 1 keranjang tertahan sampai pukul 09.10 WIB. CAFE-TBT CBW-250 20/2/18 dan TEH-250 10/1/9. Stok 480; Reserved perusahaan 13 dan Available 467. Neto Rp66.000, PBJT Rp6.600, total Rp72.600; belum ada jurnal. Bukti wajib: Pesanan tertahan, waktu kedaluwarsa, reservasi dan jumlah keranjang.

**Hasil aktual yang tercatat:**

- `T-29-hold` — PASS: Hold C06 duaCBW250+satuTEH250 total72600, statusOpen, expiry10min; dibuat lewat Enter karena temuan tombol klik sedang diperbaiki.
- `T-29-click` — PASS: BrowserklikHold C06 CBW2 TEH1 total72600; masa berlaku10min. Prasyarat sesi disiapkan RPC (OpenSession juga telah dibuktikan browser T27).
- `T-29-stock` — PASS: Hold: CAFE CBW20/2/18 dan TEH10/1/9; WH reservasiS1tetap; OnHand480 value4290000.

**Hasil backend terisolasi:** PASS — Hold2CBW+1TEH ten minutes and zero sale posting. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-29-click.png](./T-29_T-30/T-29-click.png)
- [T-29-click.txt](./T-29_T-30/T-29-click.txt)
- [T-29-hold.txt](./T-29_T-30/T-29-hold.txt)
- [T-29-stock.png](./T-29_T-30/T-29-stock.png)
- [T-29-stock.txt](./T-29_T-30/T-29-stock.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-30

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-29 (fixture): pada 09.06 ulangi konfirmasi P00001 dan ajukan keranjang baru 19 CBW-250. Setelah keputusan kontrol, batalkan P00001 dan ulangi pembatalan. Buat P00002 dengan isi sama pada 09.06 WIB, lalu periksa pukul 09.16 WIB dan ulangi pemeriksaan. Hasil harapan: Tentukan berdasarkan SR-03, SR-04, SR-14, SR-17, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Konfirmasi idempoten, penolakan 19 unit, pembatalan dan pelepasan reservasi.

**Hasil aktual yang tercatat:**

- `T-30-oversell` — PASS: Saat Hold2CBW aktif, penjualan19CBW ditolak server Available18; reservasi terlindungi.
- `T-30-cancel` — PASS: Hold00001 Cancelled; tombol Validate/Cancel tidak lagi untuk Hold tersebut.
- `T-30-expiry-start` — PASS: Hold baru browserklik untuk natural expiry; created server sekarang dan expires10min. Tidak memundurkan timestamp.

**Hasil backend terisolasi:** PASS — Hold replay / oversell / cancel twice / expiry twice. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-30-cancel.png](./T-29_T-30/T-30-cancel.png)
- [T-30-cancel.txt](./T-29_T-30/T-30-cancel.txt)
- [T-30-expiry-start.png](./T-29_T-30/T-30-expiry-start.png)
- [T-30-expiry-start.txt](./T-29_T-30/T-30-expiry-start.txt)
- [T-30-live-replay-cancel.txt](./T-29_T-30/T-30-live-replay-cancel.txt)
- [T-30-oversell.png](./T-29_T-30/T-30-oversell.png)
- [T-30-oversell.txt](./T-29_T-30/T-30-oversell.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.


### Tambahan pemeriksaan browser QA — 29 November 2026

Login Owner QA berhasil. HOLD/00001 historis berisi CBW-250 × 2 dan TEH-250 × 1, dibuat 19 November 11.21.28 WIB, Hold Until 11.31.28 WIB. Status Expired; Reserved Quantity kedua baris 0; Receipt (0); Journal Entries (0). Audit memperlihatkan satu aksi System expire pada 11.32.00 WIB. Sesudah refresh angka, status dan dua baris audit tetap sama. Tidak ada transaksi baru atau reset saat pemeriksaan ini. Customer pada dokumen ini kosong, sehingga bukan bukti fixture C06 persis.

- [Screenshot sebelum refresh](T-29_T-30/T-30-expired-live-20261129.png)
- [Catatan sebelum refresh](T-29_T-30/T-30-expired-live-20261129.txt)
- [Screenshot setelah refresh](T-29_T-30/T-30-expired-refresh-20261129.png)
- [Catatan setelah refresh](T-29_T-30/T-30-expired-refresh-20261129.txt)

Pemulihan baseline untuk mengulang fixture belum dilakukan: dashboard Supabase meminta login. Data QA yang tampil sudah mengandung histori latihan dan tidak sama dengan baseline. Data presentasi tidak diubah.

## T-31

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-29 (fixture): sebelum pukul 09.10 WIB, bayar P00001 dengan Cash Rp39.600 dan Bank Rp33.000. Tutup sesi dengan kas sesuai harapan. Hasil harapan: Neto Rp66.000 + PBJT Rp6.600 = Rp72.600, 1 struk lunas. COGS Rp32.000; Kas perusahaan Rp539.600, Bank Rp10.033.000 dan kas laci Rp139.600. Stok 477, nilai Rp4.258.000; sesi Closed & Posted tanpa jurnal penjualan tambahan. Bukti wajib: Dua metode pembayaran pada satu struk, stok, jurnal dan kontrol kas akhir.

**Hasil aktual yang tercatat:**

- `T-31-receipt` — PASS: Hold lunas cash39600 bank33000: satu POSR00001, net66000 PBJT6600 total72600, dua baris produk, statusPaid.
- `T-31-close` — PASS: Mixed tender Cash39600 Bank33000: expected139600; counted139600 menutup sesiClosed tanpa selisih.
- `T-31-balances` — PASS: POS mixed: Cash539600 Bank10033000 AR220000 AP300000; OnHand477 Reserved10.
- `T-31-report` — PASS: POS net66000 PBJT6600 COGS32000 margin34000; Inventory4258000.

**Hasil backend terisolasi:** PASS — Mixed tender39600+33000 one receipt / exact cash-bank-stock. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-31-balances.txt](./T-31_T-32/T-31-balances.txt)
- [T-31-close.txt](./T-31_T-32/T-31-close.txt)
- [T-31-receipt.png](./T-31_T-32/T-31-receipt.png)
- [T-31-receipt.txt](./T-31_T-32/T-31-receipt.txt)
- [T-31-report.png](./T-31_T-32/T-31-report.png)
- [T-31-report.txt](./T-31_T-32/T-31-report.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-32

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-29 (fixture): sebelum pukul 09.10 WIB masukkan Cash Rp39.600 sebagai tender yang belum lengkap; periksa saldo. Lengkapi sisa Cash Rp33.000, selesaikan pembayaran, ulangi validasi dengan identitas sama, lalu coba membuat invoice penjualan tambahan untuk struk tersebut. Hasil harapan: Tentukan berdasarkan SR-14, SR-17, SR-18, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Saldo sebelum pembayaran lengkap, struk akhir, jumlah posting dan dana.

**Hasil aktual yang tercatat:**

- `T-32-insufficient` — PASS: Hold72600 dengan cash39600 bank0 ditolak server; total tender harus sama dengan total struk.
- `T-32-cash-partial` — PASS: FixturebaruC06: cash39600 bank0 ditolak, Hold tetapOpen, belumadaPaidReceipt.
- `T-32-cash-paid` — PASS: Partial39600 tidak diposting; totalCash72600 (39600+33000) berhasil satuPOSR00001 Paid. Dana/sebelumsaldoSQLterpisah.

**Hasil backend terisolasi:** PASS — Partial tender39600 never posts a paid receipt or stock. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-32-cash-paid.png](./T-31_T-32/T-32-cash-paid.png)
- [T-32-cash-paid.txt](./T-31_T-32/T-32-cash-paid.txt)
- [T-32-cash-partial.png](./T-31_T-32/T-32-cash-partial.png)
- [T-32-cash-partial.txt](./T-31_T-32/T-32-cash-partial.txt)
- [T-32-insufficient.png](./T-31_T-32/T-32-insufficient.png)
- [T-32-insufficient.txt](./T-31_T-32/T-32-insufficient.txt)
- [T-32-live-replay-no-extra-invoice.txt](./T-31_T-32/T-32-live-replay-no-extra-invoice.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-33

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-19 (fixture): C03 mengembalikan 2 CBW-250 tersegel; Warehouse menyetujui inspeksi dan menerima kembali ke WH-TBT; Finance mem-posting Credit Note. Hasil harapan: Retur 2 bernilai neto Rp60.000 + PBJT Rp6.000 = Rp66.000; piutang perusahaan Rp418.000; stok total 474, nilai Rp4.200.000; COGS neto Rp90.000. Tidak ada pengembalian dana karena invoice belum dibayar. Bukti wajib: Inspeksi, return move, Credit Note, sisa invoice dan jurnal pembalikan.

**Hasil aktual yang tercatat:**

- `T-33-inspection` — PASS: Prasyarat T19 disiapkan RPC di QA (tanpa payment); aksi browser Warehouse approve sealed2 RI00001, ReturnMove restock2 value30000, credit66000.
- `T-33-credit` — PASS: Finance PostCreditNote CN1 net60000 PBJT6000 total66000, inspectionPosted, ReturnMove2 terpisah.
- `T-33-report` — PASS: Retur sealed2: AR418000, COGS90000, Inventory4200000, cash500000 bank10000000; tanpa refund/payment.

**Hasil backend terisolasi:** PASS — Warehouse sealed return2 then Finance credit66000. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-33-archived-stock-live-sql.txt](./T-33_T-34/T-33-archived-stock-live-sql.txt)
- [T-33-credit.png](./T-33_T-34/T-33-credit.png)
- [T-33-credit.txt](./T-33_T-34/T-33-credit.txt)
- [T-33-inspection.png](./T-33_T-34/T-33-inspection.png)
- [T-33-inspection.txt](./T-33_T-34/T-33-inspection.txt)
- [T-33-report.png](./T-33_T-34/T-33-report.png)
- [T-33-report.txt](./T-33_T-34/T-33-report.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-34

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-19 (fixture): 2 CBW-250 telah dibuka dan rusak; pengembalian nilai disetujui tanpa mengembalikan ke stok jual. Ulangi Credit Note yang sama, lalu coba retur 7 unit lagi. Hasil harapan: Tentukan berdasarkan SR-09, SR-14, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Alasan tidak restock, Credit Note, penolakan duplikat/retur berlebih dan stok.

**Hasil aktual yang tercatat:**

- `T-34-inspection` — PASS: Damaged2 disetujui Warehouse: ReturnMove restock0 rejected2 value0, credit66000.
- `T-34-credit` — PASS: CN1 Posted net60000 tax6000 total66000 untuk damaged2; stok tidak dikembalikan.
- `T-34-over` — PASS: Setelah CreditNote damaged2 dan replaySQL identitassama tanpa jurnalbaru, retur7 ditolak server karena tersisa6.
- `T-34-inventory` — PASS: Damaged2 dan penolakanretur7: stok472 InventoryValue4170000 tetap.
- `T-34-report` — PASS: Retur damaged2: AR418000 COGS120000 inventory4170000 cash500000 bank10000000. Backend replay dibuktikan terpisah liveSQL, bukan klaim klik replay.

**Hasil backend terisolasi:** PASS — Damaged return no restock, replay and excess seven rejected. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-34-credit.png](./T-33_T-34/T-34-credit.png)
- [T-34-credit.txt](./T-33_T-34/T-34-credit.txt)
- [T-34-inspection.png](./T-33_T-34/T-34-inspection.png)
- [T-34-inspection.txt](./T-33_T-34/T-34-inspection.txt)
- [T-34-inventory.png](./T-33_T-34/T-34-inventory.png)
- [T-34-inventory.txt](./T-33_T-34/T-34-inventory.txt)
- [T-34-over.png](./T-33_T-34/T-34-over.png)
- [T-34-over.txt](./T-33_T-34/T-34-over.txt)
- [T-34-replay-live-sql.txt](./T-33_T-34/T-34-replay-live-sql.txt)
- [T-34-report.png](./T-33_T-34/T-34-report.png)
- [T-34-report.txt](./T-33_T-34/T-34-report.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-35

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-23 (fixture): Owner membuka Dashboard periode 20 Oktober 2026. Jika F-21 dibangun, ekspor ringkasan tersaring. Hasil harapan: Penjualan neto Rp240.000; PBJT Rp24.000; COGS Rp120.000; margin Rp120.000; piutang Rp384.000; utang Rp300.000; Bank Rp10.100.000; Kas Rp500.000; stok 472 unit/Rp4.170.000. Ekspor, bila ada, sama. Bukti wajib: Dashboard dengan filter, perincian sumber, dan ekspor bila diterapkan.

**Hasil aktual yang tercatat:**

- `T-35` — PASS: Filter tanggal transaksi aktual 18 Nov: net240000 PBJT24000 COGS120000 margin120000 AR384000 AP300000 cash500000 bank10100000 inventory4170000. Angka PDF sama; tanggal disesuaikan waktu browser.

**Hasil backend terisolasi:** PASS — Exact nine dashboard fixture totals. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-35.png](./T-35_T-36/T-35.png)
- [T-35.txt](./T-35_T-36/T-35.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.

## T-36

**Situasi dan harapan menurut PDF:**

Situasi: Setelah T-35 (fixture): telusuri nilai penjualan ke invoice dan pesanan C03; Cashier mencoba akses rincian jurnal; ulangi permintaan data tanpa transaksi baru. Jika F-21 dibangun, uji batas akses ekspor. Hasil harapan: Tentukan berdasarkan SR-13, SR-14, SR-15, SR-20, lalu catat hasil aktual dan bandingkan dengan hasil harapan. Bukti wajib: Jejak Dashboard → invoice → Delivery/SO/Payment, audit, batas akses dan saldo.

**Hasil aktual yang tercatat:**

- `T-36-invoice` — PASS: Owner mengikuti sumber Reporting → INV00001; source S00002 dan Customer C03 dapat dibuka; pembayaran tetap satu Rp100.000.
- `T-36-customer` — PASS: Drill Reporting→Invoice→SO→C03 berhasil; Back ke Sales Order sumber dan relasi invoice benar. Penolakan Cashier dibuktikan terpisah T02.

**Hasil backend terisolasi:** PASS — Source trace, repeat reads stable, Cashier journal blocked. Tidak menggantikan pembuktian browser.

**Berkas bukti:**

- [T-36-customer.png](./T-35_T-36/T-36-customer.png)
- [T-36-customer.txt](./T-35_T-36/T-36-customer.txt)
- [T-36-invoice.png](./T-35_T-36/T-36-invoice.png)
- [T-36-invoice.txt](./T-35_T-36/T-36-invoice.txt)

**Status kelengkapan:** bukti tersedia; kelulusan langkah tercatat mengikuti catatan di atas. Kelengkapan seluruh skenario browser dengan fixture persis belum disahkan oleh audit ini.
