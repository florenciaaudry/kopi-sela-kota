# Indeks bukti pengujian

**Mulai di sini:** [rekap tetap hasil uji](rekap-tetap.md) dan [Test Results 36 skenario (CSV)](Test-Results-T01-T36.csv). Rekap membedakan tes yang sudah memiliki bukti dari pengecualian yang belum ditutup. [Manifest SHA-256](manifest-bukti.csv) mencatat berkas bukti agar tidak tertukar.

Buka [laporan per skenario T-01–T-36](hasil-uji-T01-T36.md): ketentuan PDF, hasil aktual, hasil backend, tautan bukti dan bagian yang belum lengkap.

Lihat [indeks.csv](./indeks.csv) untuk folder pasangan T-01–T-36. Gambar dan teks disalin dari audit browser QA 18–19 November 2026; catatan aslinya ada pada catatan-browser-20261118-19.json.

Setiap folder hanya memuat berkas berawalan ID skenario terkait. Folder kosong berarti belum ada berkas cocok dalam sumber ini, bukan otomatis tes gagal atau belum pernah dilakukan. Label PASS dalam catatan adalah hasil langkah yang dijelaskan, bukan sertifikat kelulusan seluruh skenario.

Untuk melengkapi: cocokkan Given/When/Then dan angka fixture pada PDF, simpan kondisi sebelum/sesudah, dokumen sumber, penolakan dan jurnal yang diwajibkan. Catat hasil aktual, tanggal, lingkungan dan penguji. Bukti backend ada terpisah pada docs/pdf-fixture-results.json dan tidak menggantikan bukti klik browser.

Nama folder ini untuk memudahkan pemeriksaan; bukan nama wajib yang ditetapkan PDF. Jangan reset database bersama atau mengunggah password/key dalam bukti.
