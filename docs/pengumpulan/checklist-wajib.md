# Checklist persyaratan wajib penyerahan

Diperiksa 26 November 2026 terhadap bagian Paket Penyerahan PDF halaman 40–41. Ada berkas tidak selalu berarti isinya sudah lengkap atau disetujui.

| Persyaratan | Berkas / akses | Hasil pemeriksaan |
|---|---|---|
| Tautan deployment publik | https://kopi-sela-kota.vercel.app | Tersedia; bukti verifikasi rilis tercatat November 2026, bukan pemeriksaan uptime terus-menerus |
| Akun uji semua role | Halaman Login: Owner, Sales, Warehouse, Procurement, Finance, Cashier | Enam role dikonfigurasi; [bukti akses publik](../arsip/hasil-teknis/public-role-test-results.json). Jangan taruh password di Git |
| Data tetap setelah refresh | [catatan browser](../arsip/catatan-bukti/catatan-browser-20261118-19.json), [T-02](bukti/T-01_T-02/) | Bukti terbatas pada langkah yang tercatat; bukan pengujian ulang seluruh transaksi |
| README menjalankan | [README proyek](../../README.md), [handoff](../panduan/handoff.md) | Ada |
| Diagram arsitektur/data | [Architecture](../architecture.md) | Ada diagram aplikasi dan relasi konseptual dokumen |
| Decision Log seluruh konflik | [Decision Log](../decision-log.md) | Konflik utama dicatat; pembahasan lengkap seluruh SR dan format Decision Defense masih perlu pencocokan final |
| Test Results T-01–T-36 | [Test Results](../test-results.md), [fixture backend](../arsip/hasil-teknis/pdf-fixture-results.json), [indeks bukti](bukti/indeks.csv) | 36 ID backend tersedia; hasil harapan/aktual/bukti lengkap per langkah browser belum seluruhnya dibuktikan |
| Defect log | [Defect Log](../defect-log.md) | Ada; status mengikuti bukti/tanggal masing-masing |
| Pengungkapan alat AI | [AI disclosure](../ai-disclosure.md) | Ada; alat dan lingkup seluruh anggota masih perlu konfirmasi |
| Role Assignment Sheet | [Pembagian peran](../role-assignment.md) | Nama lengkap/NIM dan penugasan tersedia; kontribusi aktual tetap mengikuti bukti |
| Team Agreement | [Kesepakatan](../team-agreement.md) | Disetujui 29 November 2026 berdasarkan konfirmasi koordinator |
| Kontribusi: anggota, peran, modul, F-xx, T-xx, perubahan utama | [Kontribusi](kontribusi.csv) | Struktur tersedia; pemetaan aktual belum lengkap |
| Histori setiap anggota | [Histori Git](histori-git.csv) | Ekspor 28 commit sebelum penataan tersedia; pemetaan author dan bukti kontribusi non-kode perlu konfirmasi |

**Kesimpulan:** berkas pokok tersedia, tetapi syarat penyerahan belum sepenuhnya lengkap. Lengkapi bagian bertanda draf/belum lengkap sebelum menyebut paket final. Tidak ada data bisnis atau hasil tes baru dibuat saat pemeriksaan dokumen ini.
