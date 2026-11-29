# Progress

## Verifikasi 18 November 2026

- Production aktif: https://kopi-sela-kota.vercel.app; login Owner browser berhasil. Auth/HTTP/RLS enam role pada URL publik: 180/0, tanpa posting transaksi bisnis.
- QA terpisah telah dibuat, migrasi 001–022 dan baseline PDF terpasang, enam akun QA terpisah aktif. Pemulihan baseline QA mengarsipkan histori privat dan mempertahankan Auth/profiles; database bersama tidak di-reset. Migrasi 022 hanya diterapkan di QA untuk grant service bootstrap pada proyek baru.
- Browser QA: kontrol master, kredit, CRM, Quotation, reservasi, Delivery 8, Invoice Rp264.000, pembayaran Bank Rp100.000 dan Reporting cocok dengan angka PDF. Tanggal transaksi mengikuti 18 November; bukan rekayasa tanggal baseline. Bukti browser T-01–T-36 masih dikumpulkan, belum klaim 36/36.
- Perbaikan sesi: pengunjung baru diarahkan ke login tanpa pesan kedaluwarsa palsu; cookie sesi yang diperbarui/dihapus dipertahankan saat redirect. Regresi proxy, typecheck, lint dan build produksi lulus.


## Audit browser terbaru — 13 November 2026

42 kondisi layar diperiksa langsung melalui Edge pada aplikasi lokal yang terhubung ke Supabase. Tiga temuan UI diperbaiki: tautan Credit Note dari Reporting, duplikasi Return Inspections, dan kontras label role. Lihat [laporan audit](browser-audit-2026-11-13.md). Role Auth/HTTP 180/0, fixture PostgreSQL 36/36, multi-line 7/7, compact UI, typecheck, lint, dan production build lulus. Ini **bukan** bukti 36/36 skenario klik browser. Seluruh state visual dan fixture browser belum lengkap; deployment publik belum diverifikasi.

Catatan lama di bawah adalah snapshot historis. Keterbatasan satu Product serta user management tulis pada snapshot 7 November awal telah digantikan implementasi 019–021 dan bukti multi-line/user-management terpisah. Jangan menafsirkan semua catatan historis sebagai status terbaru. Audit ini tidak menjalankan seed/reset atau migrasi. RFQ00004 disimpan lalu dibatalkan; audit dipertahankan, tanpa PO/stok/jurnal/payment baru.


## Verifikasi terbaru — workflow PDF (7 November 2026)

- Migrasi 014–018 aktif: pengguna menjalankan bundle incremental, lalu kelima tabel baru dan RPC diverifikasi langsung lewat Supabase. Jangan jalankan bundle/seed ulang.
- Quotation → approval Owner berbasis revision → Sales Order; RFQ → Purchase Order; master CRUD; Vendor Pricelist; Log Notes persisten; Warehouse Inspection → Return Move → Finance Credit Note sudah diimplementasikan dengan pemeriksaan role/status di database.
- `test:pdf-fixtures`: **36/36 PASS** pada PostgreSQL terisolasi yang memuat migrasi produksi dan seed PDF. Setiap skenario memakai transaksi rollback. Auth memakai identitas uji; pg_cron hanya adapter registrasi; ini bukan 36 pengujian visual browser/live.
- `test:workflow-controls`: **6/6 PASS**, mencakup CRUD, histori, stale approval, snapshot harga, pembatalan RFQ, Log Notes/replay/RLS/private RPC.
- Supabase aktual: **8/8 kelompok PASS** di `live-workflow-results.json`. Q00002 dan RFQ00002 merupakan draft QA dibatalkan; Log Note/audit dipertahankan. Customer QA sementara dihapus. Jumlah dokumen usaha dan stok sebelum/sesudah identik; tidak ada SO/PO/Invoice/Payment baru dari tes ini.
- Form HTML native ke Server Actions: create Customer COD/Credit Limit 0, edit, delete master belum dipakai **PASS** (`master-form-results.json`). Ini menguji jalur aplikasi, bukan hanya RPC.
- Enam role: **180 PASS / 0 FAIL**, termasuk empat URL workflow baru, login/logout nyata, nama tokoh, RLS, dan penolakan aksi lintas role.
- Regresi Receipt menemukan benturan nama variabel yang menyebabkan replay ambigu: diperbaiki migrasi 018. Clean install menemukan MIXED payment sebelum chart seed: migrasi 003 dibuat bergantung ketersediaan akun dan seed memasukkan MIXED setelah chart; **seed bersama tidak dijalankan**.

**Batas yang masih nyata:** Quotation/RFQ baru masih satu Product per dokumen; editor multi-line Sales/Purchase yang diwajibkan wireframe belum selesai. Fixture backend yang lulus tidak menggantikan pengujian visual semua layar/state, Auth nyata untuk setiap transaksi fixture, pengujian seluruh variasi retur lewat browser, deployment publik, atau paket/video penyerahan. Settings user management tulis tetap perlu diselesaikan/verifikasi terpisah. F-21 ekspor Optional ditunda. Jangan menyebut seluruh PDF/produksi selesai.


### Bukti retur terintegrasi aktual

`workflow-return-live-results.json`: PASS. Sales membuat Quotation Q00003 dengan Discount 6%, Owner menyetujui, lalu Sales mengonfirmasi S00014. Warehouse mem-posting DN00019 (1 CBW-250), Finance membuat INV00032 senilai Rp31.020. Warehouse mencatat RI00001 sealed dan Return Move RM-RI00001; Finance mem-posting CN00001 Rp31.020. Replay posting Credit Note menghasilkan referensi sama. Detail Inspection, Return Move, Credit Note dan relasi SO dibaca dari aplikasi.

Semua kuantitas stok perusahaan, piutang belum lunas, dan saldo setiap akun jurnal terposting cocok persis sebelum/sesudah alur. Dokumen bisnis QA dan audit tetap tersimpan; tidak dihapus/reset. Pemeriksaan ini memakai Auth/RPC nyata serta halaman HTTP, bukan klaim klik/visual browser. Pengujian akses enam role: 180 PASS; detail/link: 204 PASS sebelum contoh retur dibuat, 4 jenis tanpa sample saat itu ditandai NOT_TESTED. Kini retur/Return Move/Credit Note punya bukti aktual terpisah; Internal Transfer live belum ditambahkan hanya untuk mengisi laporan.

## Catatan tahap sebelumnya (historis)

## Landasan proyek

- [x] Menelaah PDF spesifikasi 43 halaman, termasuk SR-01–SR-20, F-01–F-21, wireframe, dataset, dan T-01–T-36.
- [x] Mencatat konflik kebutuhan dan keputusan baseline di [Decision Log](../../Kelompok04_24SI3_CoffeeShop_DecisionLog.md).
- [x] Menyusun dokumentasi arsitektur, matriks keterlacakan, pemetaan dataset, test results, defect log, pengungkapan AI, serta dokumen tim draf.
- [x] Menyiapkan migrasi pondasi, seed baseline, autentikasi Supabase, RLS baca, role Owner/staf, dan halaman login.
- [x] Mempertahankan mode demo lokal berlabel jelas hanya jika Supabase sama sekali belum dikonfigurasi; error konfigurasi/database tidak dialihkan ke demo.

## Integrasi transaksi

- [x] Membuat migrasi transaksi bertahap `202611050002_transactions.sql` dengan RPC untuk Sales Order, Delivery, Invoice, pembayaran, PO, Receipt, Vendor Bill, transfer, sesi/penjualan POS sederhana, Credit Note, CRM, audit, serta ringkasan Owner/Finance.
- [x] Menambahkan workflow POS multi-item: hold, reservasi, pembatalan, expiry, penyelesaian, split tender, detail struk, dan jurnal.
- [x] Menghitung expiry hold di database; UI/server action menetapkan tepat 10 menit dan tidak menerima durasi dari browser. Pengguna mengonfirmasi migrasi 004 sudah diterapkan; belum ada transaksi hold live untuk menguji enforcement end-to-end.
- [x] Menambahkan kontrol role di server action dan database; mutasi tabel tetap ditutup untuk browser dan dilakukan melalui RPC `SECURITY DEFINER`.
- [x] Mengunci idempotency key untuk operasi penting, memeriksa replay dengan payload berbeda, menjaga konsistensi stok dan jurnal dalam satu transaksi, serta memperbaiki urutan lock transfer dan penanganan baris jurnal nol.
- [x] Menghubungkan halaman Sales, CRM, Purchase, Inventory, Accounting, Invoicing, POS, dan Returns ke query Supabase dan RPC; tidak memakai localStorage/fixture saat konfigurasi Supabase aktif.
- [x] Menambahkan pilihan pelanggan opsional pada penjualan POS langsung lunas, penyimpanan customer pada struk, dan pemeriksaan konsistensi customer saat replay idempotency; jalur ini tidak membuat piutang atau melonggarkan limit kredit.
- [x] Mengubah generator SQL agar membuat bundle fresh-project [`setup.sql`](../../../supabase/setup.sql) dan bundle migrasi incremental [`apply-transactions.sql`](../../../supabase/apply-transactions.sql).
- [x] Menjalankan TypeScript, ESLint, production build, dan parse semua migrasi/bundle setelah audit navigasi, batas hold, dan customer-link POS; hasil aktual dicatat di [Test Results](../../Kelompok04_24SI3_CoffeeShop_RiwayatTestResults.md).

## Audit spesifikasi dan penyempurnaan

- [x] Memeriksa PDF sumber asli yang terbaca lengkap 43 halaman, termasuk dataset, catatan fixture, wireframe, SR-01–SR-20, F-01–F-21, T-01–T-36, ketentuan penyerahan, rubrik, dan refleksi.
- [x] Mengganti matriks stale dengan keterlacakan yang mencatat halaman PDF, file, tes, status bukti, dan gap untuk SR/F/S/T serta paket penyerahan.
- [x] Memperbaiki jumlah navigasi dari 8 app menjadi 7 dan mengelompokkan kartu Home menjadi 4 modul fungsional. Reporting ditempatkan di Home; Retur ditempatkan sebagai kemampuan lintas Inventory/Invoicing, bukan app tambahan.
- [x] Menyelaraskan akses layar/aksi Retur ke peran Warehouse, Finance, dan Owner sesuai wireframe S-17.
- [x] Memperbaiki masa hold POS pada UI/action agar server menentukan 10 menit; menyiapkan migrasi incremental untuk menolak hold baru di atas 10 menit pada database.
- [x] Menambahkan pelanggan opsional untuk penjualan POS langsung lunas, dengan tautan idempoten pada struk. Pengguna mengonfirmasi migrasi 005 sudah diterapkan; query POS terautentikasi berhasil membaca kolom customer_id dan daftar customer.
- [x] Mengulang pemeriksaan visual desktop dan viewport 390px pada dashboard serta seluruh route ERP. Setelah menemukan navigasi aplikasi/workspace terpotong di layar sempit, CSS diubah agar tautan membungkus beberapa baris; pemeriksaan ulang POS menunjukkan seluruh tautan terlihat dan tidak ada overflow horizontal. Typecheck, lint, dan production build kembali lulus.

## Status Supabase dan Owner

- [x] `.env.local` memakai `NEXT_PUBLIC_SUPABASE_URL` dan `NEXT_PUBLIC_SUPABASE_ANON_KEY`; `.gitignore` mengabaikan `.env.*` kecuali `.env.example`.
- [x] Pengguna melaporkan telah menjalankan setup foundation, membuat user Auth Owner, dan menyiapkan profil sesuai konfirmasi sebelumnya.
- [x] Endpoint Auth project merespons HTTP 200; endpoint REST mengenali project/schema profil dan menolak akses anonim sesuai grant; server lokal membaca `.env.local`; `/login` merespons HTTP 200 dan route ERP mengarahkan sesi anonim ke login.
- [x] Login aktual Owner berhasil; nama profil dan role Owner terbaca, dashboard dan aplikasi sesuai role dimuat, serta sesi bertahan setelah refresh. Password tidak diminta atau disimpan di chat.
- [x] Query terautentikasi untuk produk, lokasi, dan stok berhasil menampilkan 15 SKU, 2 lokasi, dan 480 unit dari Supabase.
- [x] Percobaan awal gagal pada `RAISE` di `create_sales_order`; persen literal dikoreksi menjadi `%%` dan semua `RAISE` di migrasi 001–003 diaudit.
- [x] Dashboard Owner berhasil memanggil `get_owner_dashboard`: AR Rp220.000, AP Rp300.000, Kas Rp500.000, Bank Rp10.000.000; stok 15 SKU, 2 lokasi, 480 unit, 10 reserved/470 available, nilai Rp4.290.000.
- [x] Modul Sales, CRM, Purchase, Inventory, Accounting, Invoicing, POS, dan Returns berhasil dibaca dari Supabase. Data baseline Sales S00001, Lead L00001, PO00001, POS/00001 dan opening journal tampil.
- [x] Migrasi 004–006 dan 008–009 pada project bersama telah diterapkan/dikonfirmasi; migrasi 007 dipensiunkan sebelum deployment agar pembayaran/jurnal historis tidak ditulis ulang. Bundle [`apply-transactions.sql`](../../../supabase/apply-transactions.sql) memuat migrasi lama 002–009 (007 no-op retired); jangan jalankan bundle, seed, atau migrasi lama di DB bersama.
- [x] Verifikasi ulang login Owner dan dashboard; sesi Owner bertahan setelah reload.
- [x] Alur Sales live: S00002 → DN00001 → INV00001 → CP00002, C05, 1 CBW-250, invoice Rp33.000 lunas via Bank. Stok turun 1 saat delivery; jurnal delivery, invoice, dan pembayaran seimbang.
- [x] Alur Purchase live: PO00002 → GR00001 → BILL00001 → VP00002, V01, 1 CBW-250 seharga Rp15.000, lunas via Bank. Receipt menaikkan stok 1; jurnal receipt, bill, dan pembayaran seimbang.
- [x] Sesudah kedua alur, dashboard menunjukkan stok kembali ke baseline 480 unit (10 reserved/470 available), nilai Rp4.290.000; AR Rp220.000, AP Rp300.000, Kas Rp500.000, Bank Rp10.018.000. Opening AR/AP tidak berubah.
- [x] Catatan instalasi laptop baru dan kondisi handoff dibuat di [Panduan Handoff](../../panduan/handoff.md); README yang sebelumnya stale diperbarui.
- [x] Mempertahankan penolakan SO Sales untuk C06 (COD, limit Rp0) saat belum dibayar. Jalur penjualan POS langsung lunas kini dapat mengaitkan pelanggan pada struk, tanpa membuat piutang; schema/selector terverifikasi baca-saja, tetapi transaksi struk belum diposting.
- [ ] T-01–T-36 belum dijalankan penuh. Hasil aktual: T-04 penolakan limit kredit diuji lewat RPC; T-08 Lost tanpa alasan ditolak di server action; T-14 transfer melebihi Available ditolak; T-18 penerimaan melebihi sisa PO ditolak. T-10 belum dapat dipenuhi karena approval diskon >5% belum tersedia.
- [ ] Tes sukses yang tercatat di atas menulis data persisten pada Supabase bersama atas permintaan pengguna. Jangan ulangi seed, reset, atau hapus transaksi; alur sukses lain harus diuji di project/fixture terisolasi atau dengan persetujuan yang sesuai.

## Sisa pekerjaan / batas verifikasi

- POS hold multi-item, split tender, completion, replay, dan direct sale diuji melalui RPC dalam transaksi rollback; stok, jumlah sales, dan jurnal tidak berubah setelah rollback. Uji lengkap T-29–T-32 dengan fixture PDF dan checkout Cashier end-to-end di browser belum selesai. Customer link dapat dibaca di UI; persistence dengan customer terpilih belum diuji terpisah. Expiry 10 menit ditentukan server; pelepasan expired dipicu RPC/UI, tanpa scheduler otomatis.
- UI hold POS mendukung tambah/hapus baris sampai jumlah SKU katalog, estimasi subtotal/PBJT, serta validasi server atas SKU duplikat dan jumlah tidak valid. Tes validasi keranjang lokal lulus; semua perilaku belum diuji dengan fixture PDF bersih.
- Kontak pelanggan tidak memiliki halaman Form untuk termin/limit/eksposur; pengaitan pelanggan pada checkout hold belum dibuat.
- Pengeditan katalog/harga, approval diskon Owner >5–10%, laporan periode/drill-down, smart button/Log Notes, dan fitur ekspor F-21 belum lengkap.
- Tampilan List/Kanban/Form serta Search/Filters/Group By belum konsisten di semua modul; kebanyakan halaman transaksi masih form dan tabel.
- T-01–T-36 belum dijalankan penuh terhadap database. Build dan parse SQL bukan bukti transaksi nyata; beberapa penolakan telah diuji langsung melalui aplikasi/database dan dicatat terpisah.
- Tes tersisa perlu memakai fixture PDF yang bersih dan role/akun yang sesuai. Transaksi sukses mengubah data permanen; jangan menandai tes yang belum dijalankan sebagai lulus atau reset project aktif.

## Langkah manual minimum

1. Migrasi 004–006 dan 008–009 telah diterapkan/dikonfirmasi pada Supabase bersama; 007 retired/no-op. Jangan menjalankan ulang seed, migrasi, atau bundle transaksi.
2. Laptop baru mengikuti [Panduan Handoff](../../panduan/handoff.md). Jangan menjalankan SQL/seed pada project bersama yang sudah dipakai.
3. Login dan akses enam role telah diuji; sisa tes mutasi sebaiknya dilakukan pada project uji terisolasi agar saldo database bersama tidak tercampur.

## Checkpoint sesi — 6 Nov 2026

- Migrasi 004–006 dan 008–009 telah diterapkan/dikonfirmasi pada Supabase bersama; 007 retired/no-op. Tidak menjalankan ulang seed atau bundle SQL.
- UI POS baca-saja menampilkan C01–C06 termasuk C06 ber-limit Rp0, dan query receipt `customer_id` berhasil. Regresi RPC terbaru menguji hold checkout/mixed tender, sesi tertutup, tender tidak lengkap, replay, dan direct BANK sale melalui rollback. Persistence receipt dengan customer terpilih dan alur sukses Cashier di browser belum diuji.
- Visual desktop telah diperiksa pada dashboard dan delapan route ERP. Pemeriksaan 390px menemukan navigasi aplikasi/workspace yang semula memakai strip scroll horizontal; CSS telah diperbaiki agar semua tautan membungkus beberapa baris. Pengukuran POS setelah perbaikan: lebar dokumen 375px pada viewport 390px, semua tautan terlihat. Halaman login dalam keadaan anonim belum diperiksa.
- Setelah perubahan navigasi, `npm run typecheck`, `npm run lint`, dan `npm run build` lulus. Server preview lokal tetap aktif pada `http://127.0.0.1:3000` (PID 32336); itu bukan pekerjaan coding yang berjalan.
- Pengujian T-01–T-36 belum lengkap; gap implementasi pada daftar di atas tetap berlaku. Prioritas lanjutan adalah membuat/menggunakan Supabase uji terisolasi untuk POS dan fixture bersih, kemudian menguji transaksi beserta persistensi stok/jurnal tanpa mengubah project bersama.

## Pengerjaan langsung — 6 November 2026

- Mempertahankan perubahan lokal sebelumnya pada demo-workspace.tsx dan demo-data.ts.
- Mengganti form hold POS dua baris dengan keranjang dinamis, tombol tambah/hapus produk, estimasi subtotal/PBJT, pending state, dan validasi server atas semua baris (SKU duplikat, jumlah kosong/pecahan/negatif, field tidak seimbang). RPC serta idempotency key tetap dipakai. Tidak ada migrasi atau mutasi database.
- Menambahkan komponen tabel bersama dengan pencarian, filter Status/Tahap, pengelompokan, reset tampilan, jumlah hasil, dan empty state pada tabel live module-page. Pencarian mencakup data yang sudah dimuat, bukan pencarian server atas seluruh database.
- Mengubah waktu transaksi module-page menjadi eksplisit Asia/Jakarta/WIB dan mengganti deskripsi teknis header dengan instruksi pengguna.
- Menambahkan ERP_VERIFY_BUILD=1 untuk folder build terpisah (.next-verify), serta ignore Git/ESLint.
- Verifikasi: TypeScript lulus; ESLint src + test runner + next.config lulus; scripts/test-pos-cart.cjs lulus untuk keranjang 3 produk dan input tidak valid. git diff --check lulus.
- Build BELUM lulus pada sesi ini: build default mengalami EPERM pada folder .next-local; build terpisah mengalami Turbopack child-process failure; percobaan webpack mengalami EPERM pada .next-verify/server. Tidak melakukan penghapusan rekursif untuk memaksa build. OneDrive menampilkan konfirmasi penghapusan file hasil build; pengguna diarahkan memilih Keep karena daftar penuh belum ditinjau.
- Preview pengguna ERR_CONNECTION_RESET. Percobaan start port 3000 ditolak Next karena server lama PID 41716 terdaftar; proses itu tidak terlihat dari lingkungan shell ini. Restart preview perlu diselesaikan dari terminal VS Code pengguna atau sesi dengan akses proses yang sesuai. Jangan menganggap preview baru sudah terverifikasi.
- Tidak melakukan pengujian browser/transaksi live, tidak menjalankan ulang seed/SQL, dan tidak push. Seluruh gap bisnis sebelumnya tetap terbuka.

## Lanjutan langsung — pemulihan preview dan UI

- Preview pulih: GET /login memberi HTTP 200 dan browser menampilkan formulir login Kopi Sela Kota. Tidak meminta/menggunakan password pengguna; halaman terautentikasi baru belum diperiksa visual pada sesi ini.
- Mengganti default script dev/build ke Webpack karena Turbopack gagal membuat child process compiler CSS. Folder preview .next-preview dan build verifikasi .next-check dipisahkan; tidak menghapus folder cache lama. Folder .next-* diabaikan Git/ESLint.
- Build Webpack penuh lulus setelah penambahan Kanban CRM dan route /pos/receipt/[number]. TypeScript dan ESLint juga lulus.
- Kanban CRM menampilkan peluang menurut tahap, pencarian/filter, jumlah dan nilai per tahap, probabilitas, serta alasan Lost. Mutasi tahap tetap memakai form/server action yang ada.
- Detail struk POS ditambahkan: nomor struk pada tabel dapat diklik, data baris/tender/PBJT dibaca dari database, role Cashier/Owner ditegakkan server, tersedia cetak/simpan PDF browser. Belum diverifikasi dengan struk live pada sesi ini.
- Tombol form transaksi menampilkan pending state dan dinonaktifkan selama pengiriman.
- Keranjang POS dinamis dan shared data table dari tahap sebelumnya dipertahankan; script npm run test:pos-cart tersedia.
- Tidak ada migrasi baru, seed/reset, perubahan saldo, atau push GitHub. Semua gap bisnis yang belum ditutup pada matriks tetap berlaku; ini belum penyelesaian seluruh UAS.

## Penyempurnaan UX berbasis Odoo — 6 November 2026

- Mengganti susunan seluruh form/tabel live module-page dengan workspace aksi + tab daftar dokumen. Form dibuka dalam dialog native, ada batal/Escape dan pengembalian fokus. Tab mendukung panah/Home/End, dan konten tetap mounted agar filter tidak hilang.
- Aksi disaring sesuai role pada server; kontrol keamanan action/database tetap dipertahankan. Header memakai judul/deskripsi operasional dan tidak lagi menjelaskan RPC kepada pengguna.
- Menambahkan penanda menu aktif dan aria-current pada app switcher/sidebar.
- Menyatukan Inventory ke pola workspace: ringkasan stok, tab Stok per lokasi/Riwayat, form transfer dialog, pencarian/filter/group by, dan waktu WIB.
- Menyederhanakan toolbar tabel: pencarian utama, disclosure Filter & Group By, reset saat filter aktif; mengurangi panjang toolbar di layar kecil.
- Memperbaiki allowedDevOrigins hanya untuk localhost/127.0.0.1 agar aset pengembangan dan interaksi preview loopback tersedia.
- Menguji komponen dengan halaman contoh sementara terpisah dari Supabase: modal buka/tutup/Escape/return focus, pencarian, tab klik/keyboard, filter status, reset berhasil. Desktop, dialog, dan 390x844 diperiksa. Halaman/launcher sementara dihapus dan server uji ditutup.
- Panduan desain dan bukti uji dicatat di ui-ux-guidelines.md. Tidak menjalankan seed, migrasi, posting transaksi, atau push GitHub pada tahap ini.
- Pemeriksaan visual pada sesi Owner aktual dan pengujian seluruh role/transaksi tetap belum lengkap; jangan menyamakan uji komponen dengan T-01–T-36.

## Audit dan kelengkapan role — 6 November 2026

- Query SQL langsung mengonfirmasi satu profil Owner, satu akun Auth terkait dan terkonfirmasi; lima role staf belum mempunyai profil/akun uji.
- Menambahkan matriks routeAccess terpusat dan menggunakannya untuk otorisasi halaman modul. Tes test:role-policy lulus untuk enam role, konsistensi tujuh menu, dan batas server-action Credit Note.
- Memperbaiki ketidaksesuaian Warehouse pada halaman retur: hanya referensi pengiriman, tanpa query saldo invoice yang tidak diizinkan dan tanpa tombol posting Credit Note. Form inspeksi terpisah tetap gap implementasi.
- Menyamakan server-action posting Credit Note menjadi Finance/Owner. Guard RPC semula masih mengizinkan Sales. Setelah izin eksplisit pengguna, migrasi 006 berhasil diterapkan pada Supabase bersama; query verifikasi finance_owner_guard=true. Tidak ada perubahan saldo, seed, atau posting transaksi.
- Menyiapkan roles:setup untuk membuat enam akun uji melalui Admin API menggunakan secret key yang dimasukkan tersembunyi di terminal. Script tidak mengganti akun/password asli dan menyimpan password acak akun uji di file .env.role-accounts.local yang diabaikan Git. Script belum dijalankan karena key admin belum disediakan secara lokal.
- Menyiapkan test:roles: login password nyata, profil, URL SSR langsung, RLS jurnal/akun/biaya, penolakan UPDATE profil, penolakan RPC lintas-role, logout dan redirect sesudah logout. Laporan hanya hasil aktual tanpa password/token.
- Test runner berhenti dengan pesan akun uji belum tersedia; T-02/tes login staf tidak ditandai lulus.
- Build Webpack, TypeScript, ESLint, tes kebijakan role, dan tes validasi keranjang lulus. Bundle setup/apply-transactions diperbarui untuk instalasi baru; JANGAN jalankan ulang bundle penuh pada database bersama.
- Panduan: docs/role-access-matrix.md. Tindakan berikutnya: jalankan npm run roles:setup di terminal lokal dan masukkan secret/service-role key secara tersembunyi, lalu npm run test:roles. Tanpa akun uji, pengujian login enam role belum selesai.

## Hasil login dan akses role aktual — 6 November 2026

- Akun uji keenam role berhasil dibuat pengguna lewat roles:complete; Owner asli tidak diubah.
- Laporan awal 82 PASS/20 FAIL mengandung false positive parser: string not-found ikut pada template script di halaman yang sah. Diperbaiki dengan pemeriksaan HTML h1 aktual, error data, dan digest penolakan 403/404; regression test lulus.
- Satu pengulangan mengalami timeout Owner dan pengulangan lain timeout Procurement/Inventory. Histori disimpan terpisah; retry hanya untuk exception jaringan, bukan hasil izin yang salah.
- Eksekusi akhir: 114 PASS, 0 FAIL. Login/profil keenam role, 48 akses URL, RLS jurnal/akun/biaya, larangan mengubah profil/biaya langsung, larangan insert jurnal langsung, RPC lintas-role, logout dan redirect diperiksa nyata.
- Laporan utama: docs/role-test-results.json. Histori: role-test-results-before-parser-fix.json, role-test-results-owner-transient.json, role-test-results-network-timeout.json. Tidak ada password/token pada laporan.
- Tidak mem-posting transaksi bisnis. Cakupan ini tidak membuktikan semua workflow transaksi, tombol UI, atau T-01–T-36.

## Review teman dan regresi ulang 6 November 2026

- Versi teman 77ca12e disinkronkan; review awal b117a98 sudah di main. Koreksi angka laporan sintetis dan jalur checkout POS nonatomik dihapus.
- Tes akses keenam role diulang pada versi terkini: 114 PASS, 0 FAIL, termasuk 19 pemeriksaan Sales. Ini bukan penyelesaian seluruh tugas anggota 1.
- Migrasi 007 yang menimpa pembayaran/jurnal historis dinonaktifkan. CP00004 tetap Rp330 sampai nominal yang dimaksud dikonfirmasi.
- Migrasi 008 diperketat dan fungsi complete_pos_hold dipasang pada database aktif. MD5 badan fungsi setelah whitespace diabaikan cocok dengan file lokal: bf051c46b6a0942d294dcda30a913379. Tidak ada perluasan hold 24 jam.
- Regresi CRM, Sales, partial delivery, invoice dan partial payment/overpayment serta mixed-tender POS lulus melalui RPC SQL Editor. Pertama QA Owner, lalu klaim Sales/Warehouse/Finance untuk alur terkait; POS QA Owner. Semua perubahan dokumen uji rollback; jumlah stok, SO dan jurnal tetap. Sequence bisa melompat.
- Percobaan pertama menemukan nama receipt_number ambigu pada guard replay baru; diperbaiki dan pengulangan lulus. Hasil final: docs/review-regression-results.json. Script reproduksi: scripts/verify-review-rollback.sql (cakupan saat ini, bukan baseline PDF).
- Login Sales dan pemilihan dropdown pelanggan di browser berhasil; formulir ditutup tanpa mencatat transaksi. Fitur Quotation, approval diskon >5%, Contacts dan gap PDF lainnya belum lengkap. Status rinci: docs/status-anggota-1.md.
- Tambahan final: migrasi 009 dipasang. Trigger mengisi detail baris/tender penjualan langsung secara atomik; backfill POSR00001 (Rp38.500) dan POSR00002 (Rp35.200) diverifikasi terhadap jurnal posted dan masing-masing menghasilkan satu audit perbaikan. Tidak mengubah saldo, stok, waktu atau jurnal. HOLD/00001 tetap Expired karena struk lama dijual sesudah expiry.
- Regresi setelah 009: empat kelompok uji CRM/Sales/payment/POS termasuk direct BANK sale dan replay lulus; error=null, stock_unchanged=true, sales_count_unchanged=true, journal_count_unchanged=true. T-01–T-36 dan fitur PDF yang belum dibuat tetap belum selesai.

## Tata letak baru berdasarkan referensi pengguna - 6 November 2026

- Sidebar kiri untuk seluruh aplikasi yang diizinkan, identitas usaha, breadcrumb, akun/peran dan tombol keluar. Tujuh aplikasi tetap mengikuti empat kelompok PDF; Retur/laporan bukan aplikasi tambahan.
- Beranda memakai kartu ringkasan dan kartu aplikasi dengan ikon SVG orisinal, nama Indonesia, nama modul serta deskripsi tugas. Pencarian dan filter kelompok tersedia; tidak mengiklankan lifecycle Quotation yang belum dibuat.
- Palet putih/abu lembut dengan cokelat kopi, ruang antarkartu, fokus keyboard, skip link, status teks dan dukungan reduced motion. Pada HP tersedia menu aplikasi yang menutup setelah navigasi; tabel menggulir di dalam wadah.
- Ringkasan keuangan diperbaiki agar muncul untuk Finance meskipun tidak punya akses stok. Tidak mengubah permission atau nilai database.
- Browser Owner live: 7 kartu; pencarian stok menyisakan Inventory, pencarian tidak ditemukan menampilkan reset, reset mengembalikan 7; filter Rantai pasok menampilkan Pembelian/Produk & stok. Beranda dan modal Sales diperiksa pada 390x844; menu mobile menutup saat memilih Sales. Lebar dokumen Sales 375 pada viewport 390, tidak melebar karena tabel.
- Pengujian SSR tambahan: Finance memiliki 2 kartu dan laporan keuangan; Sales memiliki 2 kartu tanpa laporan. test:roles diulang: 114 PASS / 0 FAIL. Build webpack, typecheck, lint dan test:role-policy lulus. Tidak ada transaksi usaha/migrasi/seed/reset dalam pekerjaan UI ini.
- Pemeriksaan browser Edge sempat timeout; pemeriksaan visual selesai melalui browser aplikasi. Viewport dikembalikan ke default. Screenshot final disimpan di outputs pengguna, bukan data fixture atau angka buatan.
- Ini penyelesaian pembaruan layout/beranda, bukan klaim seluruh fitur PDF/T-01-T-36 selesai.

## Perbaikan regresi sidebar Retur - 6 November 2026

- Penyebab: ModuleNavigation otomatis menyisipkan seluruh aplikasi setelah keluar dari beranda, sehingga menu Retur terdorong ke bawah dan susunan sidebar berbeda antar halaman.
- Diganti pemilih aplikasi yang konsisten pada semua halaman: tertutup secara default, dibuka hanya atas tindakan pengguna, menutup setelah memilih modul/perubahan route. Kartu beranda tetap menjadi pintu masuk utama; daftar aplikasi tidak otomatis diulang.
- Owner browser: Beranda digulir ke bawah lalu Retur, Retur -> pilih Sales -> Retur; konten Retur tampil, scroll halaman 0, judul berada di layar, dan hanya Retur memiliki aria-current=page. Posisi link Retur di Sales/Retur sama sekitar y=343px saat pemilih tertutup.
- Form Catat retur & Credit Note terbuka, batal kembali ke daftar; tab Credit Note menampilkan keadaan kosong yang jelas, kembali Invoice terkait menampilkan 3 invoice. Tidak menekan posting atau membuat transaksi.
- HP 390x844: menu, pemilih aplikasi, link aktif dan isi Retur diperiksa; documentWidth=375 <= viewport 390. Viewport dikembalikan ke default setelah pemeriksaan.
- Typecheck, lint dan production build lulus. test:roles diulang: 114 PASS, 0 FAIL, termasuk Retur untuk Warehouse/Finance/Owner dan penolakan untuk role lain.
- Cakupan perubahan ini navigasi/tampilan. Guard role, transaksi dan database tidak diubah. Uji bisnis lengkap T-01-T-36 dan form inspeksi Warehouse yang belum lengkap tidak dinyatakan selesai.

## Standar istilah Odoo - 6 November 2026

- Nama aplikasi, dokumen, status, field dan aksi memakai Inggris; penjelasan dan pesan operasional tetap Indonesia sesuai PDF. Menggantikan judul aplikasi Indonesia pada desain sebelumnya.
- Istilah tampilan terpusat di src/lib/erp-terminology.ts; klasifikasi aksi/role, FormData, nilai database dan nominal tetap. Nama aplikasi tidak diulang dua kali pada kartu/sidebar.
- Penamaan konsisten pada kartu, sidebar, breadcrumb, halaman modul, table headers, form, tombol, CRM stages dan Receipt, termasuk mode demo. Panduan: docs/language-and-odoo-terms.md.
- Typecheck, lint, build dan kebijakan role lulus; pengujian akses aktual 114 PASS / 0 FAIL. Browser Sales/form diperiksa dengan nama Inggris dan bantuan Indonesia, tanpa membuat transaksi bisnis.


## Identitas tokoh PDF — 6 November 2026

- Seluruh tujuh profil database sudah memakai tokoh usaha sesuai role, bukan nama mahasiswa atau Uji role. Kedua profil Owner memakai Nadia Prameswari. Audit event disimpan tanpa mengubah akun/role atau histori transaksi.
- Sumber nama terpusat dalam scenario-identities.json; pembuat akun dan pengujian role memakai sumber yang sama.
- Login, akses dan nama: 120 PASS / 0 FAIL. Lint dan typecheck lulus. Browser Owner menampilkan Nadia Prameswari.
- Rincian dan batas kesesuaian seluruh PDF: docs/scenario-identities.md. Seluruh Must dan T-01–T-36 belum dinyatakan selesai.

## Panduan pengguna untuk demo/klien — 6 November 2026

- Dibuat satu dokumen gabungan [Panduan Penggunaan dan Hasil Verifikasi (PDF)](../../panduan/Panduan-Penggunaan-dan-Verifikasi-Kopi-Sela-Kota.pdf), berisi navigasi tujuh aplikasi/empat kelompok, batas akses enam role, alur yang tersedia, instruksi aman, hasil uji, status migrasi, dan gap yang tersisa.
- Panduan menandai prototipe belum lengkap/siap produksi; secara eksplisit membedakan 120 pemeriksaan akses role, regresi RPC rollback, smoke/visual browser, dan T-01–T-36 yang belum lulus fixture penuh.
- File PDF diekspor dengan Microsoft Edge dan diperiksa jumlah halaman serta ekstraksi teks; layout cover, isi, dan halaman akhir juga diperiksa visual. Tidak menyertakan kredensial.
- Pemeriksaan teknis lokal pada workspace ini: `npm run typecheck`, `npm run lint`, `npm run test:pos-cart`, `npm run test:rupiah-format`, `npm run test:role-policy`, dan production build Webpack lulus. Build menggunakan `ERP_VERIFY_BUILD=1` sehingga output berada di `.next-check` dan tidak menimpa cache preview.
- Preview Next.js saat penutupan pemeriksaan merespons HTTP 200 di `http://127.0.0.1:3000` (PID 43016); proses tersebut hanya server preview, bukan agent coding.

## Penyelarasan app switcher bergaya ERP — 6 November 2026

- Tindak lanjut atas masukan bahwa tampilan belum cukup terasa seperti Odoo: daftar aplikasi pada sidebar kini langsung terbuka di desktop, tanpa pemilih aplikasi bertingkat.
- Pada viewport kecil, menu hamburger di bawah header diganti app switcher grid di bar atas; pilihan tetap mengikuti role dan ditutup setelah navigasi.
- Build produksi terisolasi, typecheck, lint, serta pemeriksaan visual browser untuk Beranda, menu aplikasi dan list Sales lulus. Sales masih menampilkan tab dokumen, pencarian, Filters & Group By, status, dan tabel.
- Perubahan ini memperjelas pola app switcher/navigasi; bukan penyalinan visual Odoo dan bukan audit visual lengkap semua layar/state. Fitur PDF yang belum lengkap dan T-01–T-36 tetap belum selesai.

## Alur sesuai role, tanggal dokumen, dan bukti pengesahan — 6 November 2026

- Beranda menambahkan pintasan tugas berbasis role untuk Sales, Warehouse, Procurement, Finance, Cashier, dan Owner. Link tetap hanya menuju modul yang sudah diizinkan; inspeksi retur Warehouse yang belum dibuat tidak ditampilkan sebagai aksi.
- Purchase Order kini menampilkan tanggal order server, jumlah dipesan/diterima/ditolak/sisa. Goods Receipt menampilkan tanggal order asal, waktu diterima WIB dan rincian aktual per baris.
- Owner mendapat Audit Penerimaan dengan pelaku, waktu, PO asal serta jumlah accepted/rejected dari audit_events. Tidak ada input tanggal transaksi manual; receipt time tetap ditetapkan server ketika diposting.
- POS menampilkan waktu sesi, alasan selisih, status persetujuan, pengesah dan waktu bukti audit untuk Owner; panel approval menyertakan alasan serta waktu permintaan kasir. Pembuktian lewat alur browser dan data pada database bersama belum dilakukan; tidak ada transaksi bisnis atau migrasi dijalankan.
- Pekerjaan ini belum membuat workflow approval PO/RFQ, pengunggahan foto/berkas bukti, catatan alasan Owner saat menyetujui, atau workflow inspeksi retur. Jangan menyatakan fitur-fitur tersebut tersedia.
- Preview build terbaru tersedia di `http://127.0.0.1:3001` (PID 15660); route Purchase meminta login karena sesi browser kedaluwarsa. Preview lama port 3000 juga tetap aktif.


## Owner: Users & Permissions dan Audit Log - 6 November 2026

- /settings dan /audit dijaga requireRole([owner]) di server; menu hanya Owner. Jumlah aplikasi tetap tujuh; Settings bukan role baru atau app tambahan.
- Users menampilkan profil aktual dan matriks akses aplikasi. Ini baca-saja: pembuatan akun, undangan dan perubahan role belum tersedia dari UI. Tidak memakai key admin pada server aplikasi dan tidak memperluas permission database.
- Audit Log membaca audit_events dengan RLS yang sudah ada: pelaku historis, waktu WIB, tindakan dan referensi. Filter dokumen/tindakan/rentang WIB di server; pagination 50 baris. Detail JSON mentah tidak ditampilkan. Nama actor historis tetap dipertahankan.
- 132 PASS / 0 FAIL untuk enam role, termasuk dua URL tambahan: hanya Owner diterima; lima role lain ditolak. Ini bukan 36 tes bisnis. Typecheck, lint awal, kebijakan role dan build produksi terisolasi lulus.
- Browser: 7 profil, 6 role pada matriks, 27 audit events aktual; pencarian PO00002 menghasilkan 1 event; tanggal mulai sesudah akhir ditolak dengan panduan koreksi. Lebar halaman Settings 375 pada viewport 390, tidak melebar ke luar.
- Pesan error modul menyimpan rincian di log server dan menampilkan pemulihan ringkas kepada pengguna. Peringatan layanan yang tidak tersedia tetap ditampilkan; bukan menyembunyikan masalah.
- PDF gabungan diperbarui menjadi v1.1, enam halaman, dengan panduan pengguna, cakupan 132 pemeriksaan dan susunan video progres. Layout semua halaman dirender dan diperiksa.
- Seluruh perubahan agent sebelumnya dipertahankan. Tidak ada migrasi, seed, reset atau posting transaksi usaha pada pekerjaan ini. Gap Quotation/RFQ, approval diskon, inspeksi retur, Reporting lengkap dan T-01-T-36 tetap terbuka.


## Kesiapan video dan Reporting - 7 November 2026

- Reporting baru menghitung Net Sales, PBJT, COGS, Margin, AR/AP, Cash, Bank dan Inventory Value dari jurnal posted. KPI periode terpisah dari saldo akhir termasuk opening balance. Sumber jurnal dapat dibuka; invoice mengarah ke detail dan Sales Order tersaring untuk Owner. Finance tetap tidak memperoleh akses baru ke Sales.
- Unit arithmetic memakai angka T-35 dan pembalikan Credit Note; semua kontribusi drill-down cocok total. Ini bukan pengujian seluruh fixture SQL T-35.
- Latihan API lintas role benar-benar diposting: S00007 -> DN00007 -> INV00013 -> CP00014; PO00003 -> GR00002 -> BILL00003 -> VP00004; POS/00004, HOLD/00006, POSR00008 mixed Cash/Bank dan POSR00009 C06. Delapan jurnal seimbang, audit sesuai role, sesi Closed tanpa selisih. Dokumen permanen; before/after dicatat di video-rehearsal-results.json.
- Form browser Owner juga diuji sukses: S00008 -> DN00008 -> INV00015 -> CP00016; PO00004 -> GR00003 -> BILL00005 -> VP00006. Invoice dan bill lunas; enam jurnal seimbang; Bank +18000, Cash/AR/AP/stok/nilai persediaan kembali sama dengan sebelum kedua alur UI. Bukti read-only: video-browser-results.json.
- Migrasi 010 diterapkan di project Supabase yang sama: invoice parsial mempertahankan Partial Delivery saat ada sisa barang. Regresi delivery kedua dan invoice kedua lulus; seluruh transaksi tes rollback. stock_unchanged dan document_counts_unchanged true. Role/ACL dan RLS tetap; bukan seed/reset. Bukti: migration-010-regression.json.
- UI Purchase: salah label Diterima=Receipt Date dan Sisa=Amount Due untuk kuantitas diperbaiki ke Accepted/Remaining Quantity. Vendor/Product memakai Inggris. Form Vendor Bill hanya menawarkan kuantitas diterima yang belum ditagih; PO lunas tidak terus ditawarkan.
- Struk tidak lagi mengarang rincian dari rata-rata subtotal. Printing diblokir bila baris/tender hilang, jumlah/tax/total tidak cocok, atau nilai negatif. Receipt nyata C06 terbaca nama pelanggan/produk dan Bank 6600.
- Uji role terakhir: 156 PASS, 0 FAIL, termasuk 12 URL per role dan RLS detail SO/PO. Test reporting, receipt integrity, kebijakan role, lint, typecheck dan build lulus. Indikator developer disembunyikan untuk preview; error aplikasi tetap terlihat.
- PDF tunggal v1.2, 6 halaman, diperbarui dan seluruh halaman dirender/diperiksa. Panduan memuat lima unsur wajib video, durasi 9:30, YouTube Unlisted dan pengumpulan Moodle sesuai pengumuman.
- Batas: hanya alur di atas telah diverifikasi. Quotation/RFQ, approval diskon, inspeksi retur, pengelolaan master/account dari UI, customer Hold dan expiry fixture/scheduler, Log Notes/relasi penuh, seluruh T-01-T-36 dan deployment publik belum lengkap. Jangan menyatakan seluruh PDF/produksi selesai.


## Penyelesaian POS untuk video - 7 November 2026

- Cashier Maya menjalani login browser, membuka POS/00005, menjual TEH-250 C06 via Bank pada POSR00012, kemudian Close dengan Counted Cash 100000 / difference 0. UI hanya memilih sesi milik akun sendiri; Owner yang mempunyai sesi lain tidak menutupi pembukaan Cashier. Verifikasi sumber: video-pos-browser-results.json.
- Migrasi 011 menolak direct MIXED tanpa rincian tender; split Cash/Bank tetap lewat Checkout Hold atomik. Migrasi 012 mengecualikan Hold kedaluwarsa dari Available segera dan menjadwalkan cleanup/audit tiap menit via pg_cron. Fungsi housekeeping tidak dapat dieksekusi langsung oleh authenticated/anon. Migrasi 013 mempertahankan Customer dari Hold sampai Receipt dan memperbaiki benturan variabel pada replay Hold.
- Ketiganya telah diterapkan pada proyek tswkkutgqayvxwzepqfs. Regresi terpadu migration-013-regression.json: 9 kelompok checks PASS, stock_unchanged=true, document_counts_unchanged=true. Skenario uji bisnis rollback; hanya fungsi/kolom/job yang dipertahankan. Ini bukan T-01-T-36 fixture bersih.
- Form browser Owner: HOLD/00017 Customer C06, satu TEH-250, Checkout Cash 3300 + Bank 3300 -> POSR00022. Satu struk/jurnal, PBJT 600, stok berkurang 1, Expected Cash sesi bertambah 3300. Dokumen rehearsal ini permanen; bukan reset baseline.
- CRM menampilkan Weighted Revenue dari Expected Revenue dan Probability. Reporting dan struk tetap memakai data nyata; tampilan tidak beralih diam-diam ke demo.
- Cakupan video: overview, konfigurasi/master terbaca, Sales -> Delivery -> Invoice -> Payment, Purchase -> Receipt -> Bill -> Payment, POS -> stock/journal, Reporting/Audit, serta progres/kendala. Semua transaksi yang disebut di atas memiliki bukti aktual. Rekaman/upload YouTube/Moodle tetap perlu dilakukan kelompok.
- Belum lengkap untuk final seluruh PDF: lifecycle Quotation/RFQ; master CRUD; approval diskon >5%; inspeksi retur terpisah; Log Notes/relasi semua dokumen; user management tulis; seluruh fixture T-01-T-36; deployment publik. Jangan menyebut aplikasi 100% atau siap produksi.


### Verifikasi akhir paket video (7 November 2026)

- Job expiry aktif; 319 eksekusi scheduler berhasil dan 0 gagal saat pemeriksaan. Tidak ada hak EXECUTE langsung untuk anon/authenticated. Bukti expiry-scheduler-results.json.
- Pengujian akses ulang setelah migrasi 012/013: 156 PASS / 0 FAIL. Verifier read-only Sales/Purchase, Cashier dan Hold browser seluruhnya PASS.
- PDF v1.3 enam halaman dirender dan diperiksa seluruhnya; memuat panduan transaksi dan kelima unsur video dosen. Dokumen tidak mengklaim seluruh ERP lengkap.


## Navigasi atas dan Demo Login Accounts — 7 November 2026

- Sidebar dihapus dari shell; satu Apps switcher pada topbar menampilkan menu sesuai role. Area kerja memakai lebar penuh. Breadcrumb, nama, role dan Logout tetap tersedia. Mobile menggunakan menu yang sama, bukan daftar izin terpisah.
- CRM default List, Kanban tetap tersedia. Ringkasan Leads, Open Opportunities, Expected Revenue (tanpa Lost), dan Weighted Revenue peluang terbuka menampilkan nilai dari data aktual. Angka tidak meniru nominal pada foto referensi.
- Halaman /login menampilkan enam kartu role + nama tokoh PDF. Pilih kartu untuk autentikasi Supabase nyata dengan QA account yang sudah ada; profil/id diperiksa setelah sign-in. Tidak membuat akun baru, mengubah password, role, RLS, migrasi, atau transaksi usaha.
- Shortcut hanya development dengan hostname loopback, origin sama untuk action, dan file .env.role-accounts.local yang cocok dengan proyek. Password dibaca hanya di server; tidak dimasukkan ke HTML/props/bundle klien. Production menonaktifkan shortcut dan tetap meminta login biasa. Ini akun uji pada database bersama, bukan simulasi localStorage.
- Uji HTTP native-form Server Actions: keenam role masuk dan identitas benar; enam kartu tampil; password tidak ada dalam HTML; Host eksternal tidak menampilkan shortcut. Production build tidak menampilkan shortcut; /pos anonim tetap redirect login. Bukti: quick-login-results.json. npm run test:quick-login dapat mengulang pengujian di preview development 3000 tanpa transaksi usaha.
- Typecheck, lint, role-policy dan production build lulus. Pemeriksaan visual otomatis belum dapat diselesaikan: Browser Use tidak tersedia, dan Windows Computer Use menghentikan akses karena tidak dapat memverifikasi URL browser. Jangan menganggap seluruh viewport/state sudah diperiksa visual.
- Preview aktif pada http://127.0.0.1:3000/login. Akun lengkap tersedia hanya di laptop yang memiliki file lokal akun uji tersebut; file kredensial tidak ikut Git. Pada laptop lain siapkan file akun secara privat atau gunakan login biasa.


## Dokumen dapat dibuka dan menjalankan aksi — 7 November 2026

- Memperbaiki daftar teks pasif: nomor SO/PO/Delivery/Receipt/Bill/Payment/Credit Note/Transfer/Journal/Hold/Session, Product dan Contact kini memiliki detail berotorisasi. List dan Kanban CRM membuka Opportunity. Accounting KPI menuju Reporting; jurnal dan Audit menuju sumber yang sesuai.
- Detail memakai baris nyata, kuantitas sumber, status, smart buttons, hubungan dokumen dan History Owner. Form tindakan dipasang berdasarkan role/status/sisa kuantitas/tagihan; bukan tombol hias. Detail terposting tetap terkunci. Cashier hanya melihat history Hold/Receipt sendiri pada daftar, dengan detail Session/Hold milik sendiri diperiksa di server; tidak ada klaim RLS baru.
- Customer exposure/terms tampil; C02 NET7, limit 300000 dan exposure 220000 diverifikasi. URL nomor bergaris miring diperbaiki. Opening AR/AP dapat dibuka; vendor payment tidak salah menuju customer invoice.
- 192 pemeriksaan detail/link/role lulus, 0 gagal, 2 jenis tanpa record aktual ditandai NOT_TESTED. Penolakan Lost tanpa alasan dan overpayment melalui form detail lulus tanpa perubahan data. Lihat document-details-results.json, document-actions-results.json dan interaction-audit.md.
- Verifier Sales/Purchase, Cashier dan Hold tetap PASS setelah perubahan. Tidak menjalankan migrasi, seed/reset, atau posting sukses baru. Seluruh PDF/T-01–T-36 belum lengkap; gap terperinci tetap dicatat.
