# Rancangan Layar S-01–S-18

Disusun 3 Desember 2026 berdasarkan wireframe PDF halaman 22–40 dan struktur aplikasi. Rancangan ini mendokumentasikan struktur layar saat penyerahan; bukan klaim tersedianya arsip draf minggu pertama. Tampilan aplikasi dan screenshot tetap menjadi bukti implementasi yang terpisah.

Struktur umum setiap layar menggunakan app switcher, identitas pengguna/role dan company, navigasi dokumen, bidang utama, rincian, serta Log Notes/Audit atau related documents yang relevan. Tindakan hanya tersedia sesuai role dan status.

## S-01 — Dashboard dan app switcher

**Peran:** Owner; tampilan lain mengikuti role. **Fitur:** F-01. **Pengujian:** T-01/T-02.

```text
Apps                         User / Role / Company
Dashboard dan app switcher                  Search / Filters / Group By
--------------------------------------------------
Apps, role aktif, company, Search, Filter by group
--------------------------------------------------
Sales | CRM | Purchase | Inventory | Accounting | Invoicing | POS
--------------------------------------------------
Financial Summary dan Available Stock; aplikasi disaring sesuai role
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-02 — Customer

**Peran:** Sales, Finance, Owner. **Fitur:** F-02/F-10. **Pengujian:** T-03/T-04.

```text
Apps                         User / Role / Company
Customer                  Search / Filters / Group By
--------------------------------------------------
Name, Customer Type, City, Credit Limit, Payment Terms
--------------------------------------------------
Related Sales Orders | Customer Invoices | Journal Entries
--------------------------------------------------
Piutang terbuka, SO belum ditagih, Credit Exposure dan Remaining Credit
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-03 — Product dan varian

**Peran:** Warehouse, Owner. **Fitur:** F-03. **Pengujian:** T-05/T-06.

```text
Apps                         User / Role / Company
Product dan varian                  Search / Filters / Group By
--------------------------------------------------
Internal Reference/SKU, Product, Size, Unit, Sales Price, Standard Cost
--------------------------------------------------
Location | On Hand | Reserved | Available
--------------------------------------------------
CBW-250 dan CBW-500 adalah SKU berbeda; biaya dibatasi sesuai role
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-04 — CRM Pipeline

**Peran:** Sales, Owner. **Fitur:** F-04. **Pengujian:** T-07/T-08.

```text
Apps                         User / Role / Company
CRM Pipeline                  Search / Filters / Group By
--------------------------------------------------
Lead/Opportunity, Customer, Expected Revenue, Probability, Stage
--------------------------------------------------
New | Qualified | Won | Lost
--------------------------------------------------
Alasan Lost wajib; hubungan Customer dan Quotation tersedia
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-05 — Quotation dan Sales Order

**Peran:** Sales, Owner. **Fitur:** F-05/F-06/F-10. **Pengujian:** T-09/T-10.

```text
Apps                         User / Role / Company
Quotation dan Sales Order                  Search / Filters / Group By
--------------------------------------------------
Customer, Source Opportunity, Order Date, Location, Status
--------------------------------------------------
Product | Quantity | Unit Price | Discount | Untaxed Amount | PBJT
--------------------------------------------------
Save/Discard; approval >5–10%; Confirm; Related Delivery/Invoice
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-06 — Delivery dan Backorder

**Peran:** Warehouse, Owner. **Fitur:** F-08. **Pengujian:** T-11/T-12.

```text
Apps                         User / Role / Company
Delivery dan Backorder                  Search / Filters / Group By
--------------------------------------------------
Source Sales Order, Customer, Location, Delivery Date, Status
--------------------------------------------------
Product | Ordered | Delivered | Remaining | Done Quantity
--------------------------------------------------
Validate hanya sisa yang boleh dikirim; Backorder tetap terlihat
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-07 — Inventory dan Transfer

**Peran:** Warehouse, Owner. **Fitur:** F-07/F-19. **Pengujian:** T-13/T-14.

```text
Apps                         User / Role / Company
Inventory dan Transfer                  Search / Filters / Group By
--------------------------------------------------
Source Location, Destination Location, Product, Quantity
--------------------------------------------------
SKU | Location | On Hand | Reserved | Available
--------------------------------------------------
Transfer dua sisi; stok/nilai total perusahaan tetap; sumber hanya Available
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-08 — RFQ dan Purchase Order

**Peran:** Procurement, Owner. **Fitur:** F-11. **Pengujian:** T-15/T-16.

```text
Apps                         User / Role / Company
RFQ dan Purchase Order                  Search / Filters / Group By
--------------------------------------------------
Vendor, Order Date, Status, Source RFQ/PO
--------------------------------------------------
Product | Quantity | Purchase Price | Subtotal
--------------------------------------------------
Save/Discard; Confirm; harga terkunci; related Receipt dan Vendor Bill
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-09 — Receipt dan inspeksi penerimaan

**Peran:** Warehouse, Owner. **Fitur:** F-12. **Pengujian:** T-17/T-18.

```text
Apps                         User / Role / Company
Receipt dan inspeksi penerimaan                  Search / Filters / Group By
--------------------------------------------------
Source PO, Vendor, Location, Date, Status
--------------------------------------------------
Product | Ordered | Arrived | Accepted | Rejected | Remaining
--------------------------------------------------
Validate: Arrived = Accepted + Rejected; stok hanya Accepted
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-10 — Customer Invoice

**Peran:** Finance, Owner. **Fitur:** F-09. **Pengujian:** T-19/T-20.

```text
Apps                         User / Role / Company
Customer Invoice                  Search / Filters / Group By
--------------------------------------------------
Customer, Source Sales Order/Delivery, Invoice Date, Due Date, Status
--------------------------------------------------
Product | Delivered/To Invoice | Unit Price | Discount | PBJT | Total
--------------------------------------------------
Amount Due, Paid, Credit Notes; Related Payment; register sesuai saldo
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-11 — Vendor Bill

**Peran:** Finance, Owner. **Fitur:** F-13. **Pengujian:** T-21/T-22.

```text
Apps                         User / Role / Company
Vendor Bill                  Search / Filters / Group By
--------------------------------------------------
Vendor, Source PO/Receipt, Bill Date, Due Date, Status
--------------------------------------------------
Product | Accepted/To Bill | Purchase Price | Total
--------------------------------------------------
Three-way match; akun 2103; Payment dan Amount Due
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-12 — Register Payment

**Peran:** Finance, Owner. **Fitur:** F-15. **Pengujian:** T-23/T-24.

```text
Apps                         User / Role / Company
Register Payment                  Search / Filters / Group By
--------------------------------------------------
Customer Invoice atau Vendor Bill, Amount Due, Payment Journal, Amount
--------------------------------------------------
Nomor pembayaran | Dokumen asal | Amount | Cash/Bank | Waktu
--------------------------------------------------
Pembayaran positif sampai Amount Due; sisa ditampilkan; overpayment ditolak
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-13 — Journal dan General Ledger

**Peran:** Finance, Owner. **Fitur:** F-14. **Pengujian:** T-25/T-26.

```text
Apps                         User / Role / Company
Journal dan General Ledger                  Search / Filters / Group By
--------------------------------------------------
Reference, Date, Source Type, Source Document, Memo
--------------------------------------------------
Account | Debit | Credit
--------------------------------------------------
Total Debit = Credit; source links; pengulangan identitas tidak menambah posting
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-14 — POS Session dan Closing Control

**Peran:** Cashier; Owner untuk approval. **Fitur:** F-16. **Pengujian:** T-27/T-28.

```text
Apps                         User / Role / Company
POS Session dan Closing Control                  Search / Filters / Group By
--------------------------------------------------
Cashier, Session, Opened/Closed On, Opening Cash, Status
--------------------------------------------------
Expected Cash | Counted Cash | Difference | Reason | Approval
--------------------------------------------------
Open/Close Session; selisih nonnol Pending Approval sampai Owner menyetujui
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-15 — POS Hold

**Peran:** Cashier, Owner. **Fitur:** F-07/F-16. **Pengujian:** T-29/T-30.

```text
Apps                         User / Role / Company
POS Hold                  Search / Filters / Group By
--------------------------------------------------
Session, Customer, Reference, Created On, Hold Until, Status
--------------------------------------------------
Product | Quantity | Unit Price | PBJT | Reserved Quantity
--------------------------------------------------
Hold maksimal 10 menit; Cancel/Expiry melepas reservasi satu kali
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-16 — POS Tender dan Receipt

**Peran:** Cashier, Owner. **Fitur:** F-17. **Pengujian:** T-31/T-32.

```text
Apps                         User / Role / Company
POS Tender dan Receipt                  Search / Filters / Group By
--------------------------------------------------
Session, Customer, Order/Hold, Reference, Date, Paid
--------------------------------------------------
Product | Quantity | Unit Price | Subtotal | PBJT; Cash dan Bank
--------------------------------------------------
Tender harus penuh sebelum satu Receipt/stock move/journal; Print Receipt / PDF
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-17 — Return Inspection dan Credit Note

**Peran:** Warehouse untuk inspeksi; Finance untuk Credit Note; Owner. **Fitur:** F-18. **Pengujian:** T-33/T-34.

```text
Apps                         User / Role / Company
Return Inspection dan Credit Note                  Search / Filters / Group By
--------------------------------------------------
Original Invoice/Delivery, Product, Return Quantity, Condition, Reason
--------------------------------------------------
Restocked | Rejected | Stock Value | Credit Value | Credit Note
--------------------------------------------------
Sealed yang lolos dapat restock; damaged tidak; kredit mengikuti harga/pajak asal
Related Documents / Log Notes / Audit (sesuai layar)
```

## S-18 — Reporting dan Audit

**Peran:** Finance, Owner; data dibatasi role. **Fitur:** F-20/F-21. **Pengujian:** T-35/T-36.

```text
Apps                         User / Role / Company
Reporting dan Audit                  Search / Filters / Group By
--------------------------------------------------
Date Filter, Dashboard/Report, Source Documents, Role
--------------------------------------------------
Net Sales | PBJT | COGS | Margin | AR | AP | Cash | Bank | Inventory
--------------------------------------------------
Drilldown dokumen; Audit pelaku/waktu/aksi/referensi; ekspor F-21 ditunda
Related Documents / Log Notes / Audit (sesuai layar)
```

Rujukan implementasi dan bukti: [Arsitektur](../Kelompok04_24SI3_CoffeeShop_Arsitektur_Data.md), [Requirements Traceability](../Kelompok04_24SI3_CoffeeShop_RequirementsTraceability.md) dan [Test Results](bukti/Kelompok04_24SI3_CoffeeShop_TestResults_Bukti_T01-T36.md).
