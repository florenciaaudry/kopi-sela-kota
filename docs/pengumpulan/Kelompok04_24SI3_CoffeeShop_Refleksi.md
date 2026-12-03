# Refleksi Implementasi ERP Kopi Sela Kota

Kelompok 04 — 24SI3

Florencia Audry (03081240032), Roger Taiman (03081240049), Fanny Anggata (03081240045).

Jawaban disusun 3 Desember 2026 berdasarkan pertanyaan refleksi halaman 43, Decision Log, Defect Log dan hasil pengujian yang telah tercatat. Struktur pertanyaan mengikuti PDF; penyajian sebagai dokumen terpisah merupakan penataan kelompok.

## Refleksi 1 — Konflik stakeholder

**Pertanyaan:** Konflik stakeholder mana yang paling sulit Anda selesaikan? Jelaskan nilai bisnis yang dikorbankan, pihak yang dirugikan, pilihan alternatif dan mitigasinya dengan SR, keputusan, serta hasil uji.

Konflik yang paling menuntut pertimbangan dalam rancangan kami adalah permintaan menagih seluruh pesanan saat Sales Order dikonfirmasi (SR-01), sementara Finance meminta Invoice hanya untuk barang yang sudah Delivered (SR-02). Kedua kepentingan masuk akal: Sales ingin mempercepat penagihan, sedangkan Finance perlu memastikan nilai tagihan sesuai barang yang benar-benar dikirim. Keputusan ini juga memengaruhi reservasi, piutang, eksposur kredit dan jurnal, sehingga dampaknya melintasi beberapa modul.

Kami membandingkan dua pilihan. Pilihan pertama menerbitkan Invoice penuh pada saat konfirmasi SO. Penagihan dapat dimulai lebih cepat, tetapi pelanggan dapat ditagih untuk barang yang belum diterima. Pilihan kedua menerbitkan Invoice hanya untuk jumlah Delivered dan belum ditagih. Kami memilih pilihan kedua sebagaimana dicatat pada D-01 dalam Decision Log, diterapkan melalui F-05/F-09 pada S-05/S-10.

Nilai bisnis yang dikorbankan adalah kecepatan penagihan penuh. Sales harus menunggu pengiriman sebelum Finance menerbitkan tagihan terkait; penerimaan kas perusahaan juga dapat lebih lambat. Untuk mengurangi dampaknya, sistem mendukung pengiriman dan Invoice parsial. Sisa barang tetap terlihat sebagai Backorder, sedangkan eksposur kredit tetap menghitung komitmen SO yang belum ditagih tanpa menghitungnya dua kali ketika menjadi Invoice.

Contohnya, pesanan 10 CBW-250 dengan harga Rp30.000 per unit bernilai Rp330.000 termasuk PBJT. Ketika baru 8 unit terkirim, Invoice yang benar adalah Rp240.000 ditambah PBJT Rp24.000, yaitu Rp264.000. Menagih penuh akan memasukkan Rp66.000 untuk dua unit yang belum dikirim. Angka ini adalah risiko dari pilihan alternatif, bukan klaim kerugian yang benar-benar terjadi.

T-19 mencatat Invoice 8 unit senilai Rp264.000; T-20 membuktikan Invoice sebelum Delivery ditolak. Pada fixture tersebut, piutang awal Rp220.000 menjadi Rp484.000 setelah Invoice. Setelah Customer Payment Rp100.000 pada T-23, sisa Invoice Rp164.000 dan total piutang menjadi Rp384.000. Komitmen dua unit yang belum ditagih senilai Rp66.000 tetap diperhitungkan dalam eksposur pelanggan terkait. Hasil ini mendukung keputusan bahwa percepatan penagihan perlu diimbangi dengan ketepatan dokumen dan komitmen kredit.

Pelajaran kami adalah keputusan ERP perlu menyebutkan siapa yang menanggung konsekuensinya. Memilih aturan Finance tidak menghilangkan kebutuhan Sales; kebutuhan tersebut ditangani melalui Invoice parsial, informasi sisa pengiriman dan penelusuran dokumen.

## Refleksi 2 — Hasil AI dan aturan bisnis

**Pertanyaan:** Di bagian mana alat AI menghasilkan tampilan yang tampak benar tetapi melanggar aturan bisnis? Jelaskan cara menemukan kesalahan, akibat terhadap stok/keuangan, serta bukti pengujian sesudah perbaikan.

Contoh yang tercatat dalam proses pengembangan berbantuan AI adalah formulir Hold pada POS. Form versi awal tampak dapat digunakan dan menyediakan masa berlaku pesanan, tetapi menerima durasi hingga 1.440 menit. Padahal SR-17 membatasi reservasi Hold maksimal 10 menit. Masalahnya bukan sekadar tampilan: nilai yang diterima form tidak sesuai batas proses bisnis. Temuan ini dicatat sebagai DEF-004.

Kesalahan ditemukan dengan mencocokkan nilai yang dapat dimasukkan pada form dengan aturan SR-17 dan kebutuhan F-16. Pemeriksaan seperti ini penting karena keberadaan tombol dan kolom yang berfungsi belum membuktikan aturan transaksinya benar.

Dampak yang mungkin terjadi adalah stok tertahan terlalu lama. Pada contoh T-29, Hold berisi 2 CBW-250 dan 1 TEH-250. Di CAFE-TBT, CBW-250 berubah dari On Hand 20/Reserved 0/Available 20 menjadi 20/2/18, sedangkan TEH-250 menjadi 10/1/9. Jika masa tahan mengikuti 1.440 menit, barang tersebut berpotensi tidak tersedia bagi pesanan lain jauh melebihi batas yang diizinkan. On Hand belum berkurang dan penjualan belum boleh masuk jurnal sebelum pembayaran lengkap. Kami tidak mengklaim bahwa kehilangan penjualan atau kerugian kas akibat durasi tersebut sudah benar-benar terjadi.

Perbaikannya menetapkan batas Hold 10 menit pada jalur aplikasi dan fungsi transaksi, disertai pelepasan reservasi ketika dibatalkan atau kedaluwarsa. T-29 pada backend memeriksa durasi sekitar 600 detik, jumlah reservasi, stok dan ketiadaan posting penjualan baru. T-30 memeriksa replay Hold, penolakan permintaan 19 unit saat Available 18, pembatalan berulang serta expiry berulang tanpa menggandakan perubahan stok atau jurnal.

Bukti browser tambahan pada 29 November menunjukkan HOLD/00001 historis berstatus Expired, Reserved Quantity kedua baris nol, Receipt dan Journal Entries nol, serta satu aksi System expire. Hasil tetap sama setelah refresh. Bukti ini merupakan observasi dokumen historis; bukan pengulangan seluruh fixture waktu T-30 atau bukti bahwa setiap eksekusi scheduler selalu tepat pada detik yang sama.

Pelajaran kami adalah hasil AI perlu ditinjau sampai ke batas input dan dampak stok/keuangan. Pemeriksaan setelah perbaikan harus membedakan hasil backend, pengamatan browser dan pengujian scheduler, sehingga kesimpulan tidak melampaui bukti yang tersedia.

## Rujukan bukti

- [Decision Log: D-01](../Kelompok04_24SI3_CoffeeShop_DecisionLog.md)
- [Defect Log: DEF-004](../Kelompok04_24SI3_CoffeeShop_DefectLog.md)
- [Test Results T-01–T-36](bukti/Kelompok04_24SI3_CoffeeShop_TestResults_T01-T36.csv)
- [Bukti per skenario T-19/T-20, T-23 dan T-29/T-30](bukti/Kelompok04_24SI3_CoffeeShop_TestResults_Bukti_T01-T36.md)
- [Hold Expired setelah refresh](bukti/T-29_T-30/Kelompok04_24SI3_CoffeeShop_T-30-expired-refresh-20261129.png)
