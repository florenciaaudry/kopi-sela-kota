# Checklist persyaratan wajib penyerahan

Diperbarui 3 Desember 2026 terhadap Paket Penyerahan, checkpoint mingguan, presentasi dan pertanyaan refleksi pada PDF. Ada berkas tidak selalu berarti isinya sudah lengkap atau disetujui.

| Persyaratan | Berkas / akses | Hasil pemeriksaan |
|---|---|---|
| Tautan deployment publik | https://kopi-sela-kota.vercel.app | Tersedia; bukti verifikasi rilis tercatat November 2026, bukan pemeriksaan uptime terus-menerus |
| Akun uji semua role | Halaman Login: Owner, Sales, Warehouse, Procurement, Finance, Cashier | Enam role dikonfigurasi; [bukti akses publik](../arsip/hasil-teknis/public-role-test-results.json). Jangan taruh password di Git |
| Data tetap setelah refresh | [catatan browser](../arsip/catatan-bukti/catatan-browser-20261118-19.json), [T-02](bukti/T-01_T-02) | Bukti terbatas pada langkah yang tercatat; bukan pengujian ulang seluruh transaksi |
| README menjalankan | [README proyek](../../README.md), [handoff](../panduan/handoff.md) | Ada |
| Diagram arsitektur/data | [Architecture](../Kelompok04_24SI3_CoffeeShop_Arsitektur_Data.md) | Ada diagram aplikasi dan relasi konseptual dokumen |
| Decision Log seluruh konflik | [Decision Log](../Kelompok04_24SI3_CoffeeShop_DecisionLog.md) | Tiga konflik utama dan keputusan lingkup tersedia; tabel Decision Defense SR-01–SR-20 serta F-21 ada pada PPT slide 10–15 |
| Test Results T-01–T-36 | [Test Results](../Kelompok04_24SI3_CoffeeShop_RiwayatTestResults.md), [fixture backend](../arsip/hasil-teknis/pdf-fixture-results.json), [indeks bukti](bukti/Kelompok04_24SI3_CoffeeShop_IndeksScreenshot.csv) | 36 ID backend tersedia; hasil harapan/aktual/bukti lengkap per langkah browser belum seluruhnya dibuktikan |
| Defect log | [Defect Log](../Kelompok04_24SI3_CoffeeShop_DefectLog.md) | Ada; status mengikuti bukti/tanggal masing-masing |
| Pengungkapan alat AI | [AI disclosure](../Kelompok04_24SI3_CoffeeShop_PengungkapanAI.md) | Keterangan alat bantu tersedia; perumusan umum mengikuti arahan terbaru yang disampaikan kelompok |
| Role Assignment Sheet | [Pembagian peran](../Kelompok04_24SI3_CoffeeShop_RoleAssignment.md) | Identitas, dua modul per anggota dan RACI sesuai PDF tersedia; kontribusi aktual mengikuti bukti |
| Team Agreement | [Kesepakatan](../Kelompok04_24SI3_CoffeeShop_TeamAgreement.md) | Disetujui seluruh anggota pada 29 November 2026 |
| Kontribusi: anggota, peran, modul, F-xx, T-xx, perubahan utama | [Kontribusi](Kelompok04_24SI3_CoffeeShop_KontribusiTim.csv) | Struktur tersedia; pemetaan aktual belum lengkap |
| Histori setiap anggota | [Histori Git](Kelompok04_24SI3_CoffeeShop_HistoriGit.csv) | Ekspor 48 commit hingga sebelum pembaruan ini tersedia; author Florencia dan Fanny tercatat; pemetaan Roger dan bukti non-kode belum lengkap |

**Kesimpulan:** berkas pokok tersedia, tetapi syarat penyerahan belum sepenuhnya lengkap. Lengkapi bagian bertanda draf/belum lengkap sebelum menyebut paket final. Tidak ada data bisnis atau hasil tes baru dibuat saat pemeriksaan dokumen ini.

## Pemeriksaan tambahan seluruh instruksi

| Instruksi | Bukti / status |
|---|---|
| Prioritas F-01–F-21 (checkpoint minggu 1) | [Prioritas fitur](Kelompok04_24SI3_CoffeeShop_PrioritasFitur.md); pencatatan penyerahan 3 Desember, bukan bukti unggah minggu 1 |
| 18 draf/rancangan layar | [S-01–S-18](Kelompok04_24SI3_CoffeeShop_RancanganLayar.md); disusun 3 Desember, arsip draf minggu 1 tidak diklaim tersedia |
| Model data dan baseline | Arsitektur, Dataset Mapping dan T-01 tersedia |
| Refleksi stakeholder | [Refleksi 1](Kelompok04_24SI3_CoffeeShop_Refleksi.md#refleksi-1--konflik-stakeholder); SR, alternatif, pihak terdampak, mitigasi dan hasil uji |
| Refleksi hasil AI | [Refleksi 2](Kelompok04_24SI3_CoffeeShop_Refleksi.md#refleksi-2--hasil-ai-dan-aturan-bisnis); DEF-004, dampak stok dan bukti T-29/T-30 |
| Presentasi 15 menit, Decision Defense 5 menit, empat aspek rekomendasi | PPT dan Notes tersedia; pembelaan utama slide 9–15 |
| Video maksimal 10 menit, kedua alur sampai Payment dan kontrol SR | Link final belum diterima; belum dapat ditandai selesai |
| Kontribusi setiap anggota, termasuk histori pembangunan | Kontribusi kode Florencia/Fanny tercatat; pemetaan pekerjaan Roger serta tes/demo per anggota belum lengkap |
| Ritme pertemuan dan kanal koordinasi | WhatsApp; review mengikuti capaian mingguan, sesuai konfirmasi kelompok 3 Desember 2026 |

Tidak ada klaim dokumen baru telah tersedia pada checkpoint lampau. Tidak ada tes transaksi yang diulang saat menyiapkan dokumen ini.
