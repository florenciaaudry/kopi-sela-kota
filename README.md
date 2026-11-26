# ERP Coffee Shop — Kopi Sela Kota

Pondasi aplikasi ERP pembelajaran untuk Sales/CRM, Purchase/Inventory, Accounting/Invoicing, dan Point of Sale. Spesifikasi utama adalah PDF tugas yang diberikan.

## Pengumpulan dan bukti

Mulai dari [indeks pengumpulan](./docs/pengumpulan/README.md): persyaratan PDF, slide, bukti screenshot, kontribusi, serta bagian yang masih perlu dilengkapi.

## Status

Aplikasi Next.js terhubung ke Supabase Auth dan PostgreSQL. **Web publik: https://kopi-sela-kota.vercel.app**. Deployment dan login Owner melalui browser terverifikasi 18 November 2026; pengujian Auth/HTTP/RLS enam role di URL publik: **180 PASS / 0 FAIL**. Pengujian browser dengan baseline PDF dilanjutkan pada Supabase QA terpisah. Aplikasi **belum dinyatakan lengkap atau siap produksi**: seluruh T-01–T-36 dan state visual belum selesai dibuktikan melalui browser. Lihat [progres](./docs/PROGRESS.md), [hasil akses publik](./docs/public-role-test-results.json), dan [deployment](./docs/deployment.md).

## Stack sasaran

- Next.js App Router + TypeScript strict
- Tailwind CSS
- Supabase Auth + PostgreSQL/RLS
- npm; deployment Vercel

## Menjalankan aplikasi di laptop baru

Gunakan Node.js `>=20.9` dan npm. Clone branch `main`, jalankan `npm ci`, salin `.env.example` menjadi `.env.local`, lalu isi Project URL dan publishable/anon key. Sesudah itu jalankan `npm run dev` dan buka `http://localhost:3000/login`. Panduan langkah demi langkah, termasuk peringatan agar tidak menjalankan ulang seed pada database bersama, ada di [docs/handoff.md](./docs/handoff.md).

Mode demo hanya untuk lingkungan lokal tanpa konfigurasi Supabase dan selalu diberi label. Jika Supabase telah dikonfigurasi, error database tidak dialihkan diam-diam ke demo.

## Environment

Lihat [.env.example](./.env.example). Aplikasi hanya memerlukan Project URL dan publishable/anon key; akses data dibatasi oleh RLS. Key admin opsional untuk Owner New User hanya boleh dipakai server melalui `SUPABASE_SECRET_KEY`/`SUPABASE_SERVICE_ROLE_KEY`; jangan memakai prefix `NEXT_PUBLIC`, menaruhnya di browser, atau memasukkannya ke Git.

## Dokumentasi

- [Architecture](./docs/architecture.md)
- [Decision Log](./docs/decision-log.md)
- [Requirements traceability](./docs/requirements-traceability.md)
- [Dataset mapping](./docs/dataset-mapping.md)
- [Test Results](./docs/test-results.md)
- [Defect Log](./docs/defect-log.md)
- [AI disclosure (draft)](./docs/ai-disclosure.md)
- [Progress](./docs/PROGRESS.md)
- [Panduan Penggunaan dan Hasil Verifikasi (PDF)](./docs/Panduan-Penggunaan-dan-Verifikasi-Kopi-Sela-Kota.pdf)
- [Supabase setup checklist](./docs/supabase-setup.md)
- [Panduan handoff dan laptop baru](./docs/handoff.md)
- [Role Assignment Sheet (draft)](./docs/role-assignment.md)
- [Team Agreement (draft)](./docs/team-agreement.md)

## Seed safety

`supabase/seed.sql` memuat nama dan saldo fiktif dari dataset tugas. Jalankan hanya pada database development/test baru. Jangan gunakan untuk menghapus atau menimpa data produksi.

### Catatan runtime terbaru

Script dev/build menggunakan Webpack untuk menghindari crash child-process Turbopack pada mesin pengembangan saat ini. Cache preview berada di `.next-preview`. Build verifikasi terpisah dapat dijalankan pada PowerShell dengan `$env:ERP_VERIFY_BUILD="1"` lalu `npm run build`; hasilnya berada di `.next-check`. Hapus variabel tersebut dari sesi terminal (`Remove-Item Env:ERP_VERIFY_BUILD`) sebelum kembali menjalankan preview normal. Jangan jalankan build default bersamaan dengan dev pada folder output yang sama.

Validasi keranjang: `npm run test:pos-cart`. Halaman CRM memiliki Kanban, dan nomor struk pada POS membuka detail yang bisa dicetak melalui browser. Pengujian transaksi live penuh masih harus mengikuti fixture terisolasi dalam PDF.


## Masuk cepat untuk pengujian lokal

Buka http://127.0.0.1:3000/login pada development preview. Bagian **Demo Login Accounts** menyediakan Owner, Sales, Warehouse, Procurement, Finance dan Cashier apabila `.env.role-accounts.local` tersedia dan cocok dengan proyek. Klik role untuk masuk memakai QA account yang sudah disiapkan. Akun ini membaca/menulis database bersama; transaksi uji tidak dibuang otomatis.

Password tetap di file lokal yang diabaikan Git. File itu tidak disertakan saat clone; laptop teman dapat memakai login biasa atau menyiapkan akun lokal secara privat. Pada web publik presentasi, shortcut enam role juga tersedia apabila konfigurasi akun server dan hostname yang diizinkan cocok. File lokal tidak ikut saat clone. Pengaturan ini khusus akun demonstrasi, bukan pola akses produksi umum. `npm run test:quick-login` menguji sign-in keenam kartu melalui Server Actions pada server development port 3000.
