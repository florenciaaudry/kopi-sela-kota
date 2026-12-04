# Role Assignment Sheet — Kelompok 04, 24SI3

Pembagian kepemilikan diselaraskan dengan peran M1–M3 pada PDF halaman 3–4, diperbarui 3 Desember 2026. Tabel peran dan RACI merupakan rencana tanggung jawab, bukan laporan pekerjaan aktual. Kontribusi aktual dicatat terpisah pada tabel kontribusi dan histori Git.

| Anggota dan NIM | Peran fungsional | Kepemilikan modul | Tanggung jawab |
|---|---|---|---|
| M1 — Florencia Audry (03081240032) | Product Owner, Project Manager, Business Analyst | Komersial: Sales/CRM, pemilik utama; Keuangan: Accounting/Invoicing, bersama M2 | Kebutuhan, prioritas, risiko, Decision Log; CRM, Quotation/SO, Customer Invoice dan Payment; koordinasi integrasi dan paket penyerahan |
| M2 — Roger Taiman (03081240049) | Lead AI Developer | Rantai pasok: Purchase/Inventory, pemilik utama; Keuangan: Accounting/Invoicing, bersama M1 | Model data, review integrasi; RFQ/PO, Receipt, stok, Transfer, Vendor Bill, jurnal/COGS dan retur |
| M3 — Fanny Anggata (03081240045) | UI/UX, QA dan Deployment Lead | Kasir: POS, pemilik utama; Komersial: Sales/CRM, bersama M1 | Wireframe/navigasi/akses, antarmuka komersial dan diskon; POS, Hold, tender, Closing; koordinasi pengujian, bukti dan deployment |

Tujuh aplikasi dikelompokkan menjadi empat modul fungsional. Setiap anggota memiliki dua modul; review lintas bagian tidak menambah kepemilikan modul. Semua anggota tetap harus memahami keseluruhan alur. Pelaksanaan aktual mengikuti konfirmasi anggota pada tabel kontribusi.

## Pembagian fitur dan uji

| Anggota | Cakupan fitur sesuai tanggung jawab | Skenario terkait |
|---|---|---|
| Florencia | F-02, F-04, F-05, F-09, F-10, F-15 | T-03/04, T-07–T-10, T-19/20, T-23/24 |
| Roger | F-03, F-07, F-08, F-11–F-14, F-18, F-19 | T-05/06, T-11–T-18, T-21/22, T-25/26, T-33/34 |
| Fanny | F-01, F-06, F-16, F-17, F-20; F-21 jika dipilih | T-01/02, T-27–T-32, T-35/36; bersama T-09/10 |

## Matriks RACI

R = pelaksana, A = pemilik keputusan, C = dimintai pertimbangan. Setiap aktivitas memiliki satu A, termasuk A/R. Matriks berikut mengikuti pembagian pada PDF dan bukan klaim semua aktivitas sudah selesai.

| Aktivitas | Florencia (M1) | Roger (M2) | Fanny (M3) |
|---|---|---|---|
| Analisis dan penerimaan kebutuhan | A/R | C | C |
| Model data dan dataset | R | A/R | C |
| Implementasi wireframe | C | R | A/R |
| Pembangunan modul | R | A/R | R |
| Integrasi dan pengujian aturan | R | R | A/R |
| Decision Log | A/R | C | R |
| Deployment | C | R | A/R |
| Video demo dan presentasi | A/R | R | R |

## Bukti kontribusi

Implementasi/integrasi Florencia mengikuti keterangan kelompok dan histori author `florenciaaudry`. Histori juga mencatat perubahan author `Fannyanggata`, termasuk commit 77ca12e; rincian ada pada tabel kontribusi. Roger melakukan pengujian alur CRM hingga Quotation, Master Data, Accounting, dan Audit History sebagai persiapan bagian presentasinya.

Kontribusi pada modul bersama harus menunjukkan pekerjaan berbeda dari kedua pemilik. Penugasan tidak menggantikan bukti implementasi, pengujian dan segmen demo.

Lihat [tabel kontribusi](pengumpulan/Kelompok04_24SI3_CoffeeShop_KontribusiTim.csv), [histori Git](pengumpulan/Kelompok04_24SI3_CoffeeShop_HistoriGit.csv) dan [rencana kerja](pengumpulan/Kelompok04_24SI3_CoffeeShop_PembagianTugas.md).
