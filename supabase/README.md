# Skema dan migrasi database

Folder ini bagian dari kode sumber aplikasi, bukan lampiran yang harus dibaca satu per satu saat menilai presentasi.

- migrations/: perubahan skema dan fungsi transaksi yang diurutkan berdasarkan nama file.
- seed.sql: dataset awal skenario; hanya untuk lingkungan baru/pengujian yang sesuai.
- setup.sql dan apply-*.sql: bundle instalasi/upgrade historis. Jangan menjalankannya ulang pada database bersama yang sudah berisi histori.

Panduan penggunaan: ../docs/panduan/supabase-setup.md. Kode migrasi tetap disertakan agar arsitektur, aturan transaksi dan hasil pengujian dapat diperiksa.
