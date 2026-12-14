# Main App · Percakapan, notifikasi, dan siklus tiket

[Main App dan dashboard](main-app.md) · [Izin dan lifecycle akun](portal-akses-dan-lifecycle-akun.md)

Kebutuhan **usulan MAIN-02/03** berikut mendefinisikan perilaku untuk desain dan pengujian. Backend development dan fixture memberi bukti terpisah pada [Main App](main-app.md). Opsi retensi, handoff dan delivery mengikuti [KD-10 dan KD-12](../OPEN_DECISIONS.md#kd-10--kebijakan-data-storage-dan-delivery).

## Messages

| Jenis | Mulai dan tulis | Baca dan histori |
|---|---|---|
| Langsung | Creative atau Admin yang berhak memulai pada pasangan Creative–User, Admin–User, Creative–Creative, atau Admin–Creative. User non-Creative membalas percakapan yang dibuka untuknya. Satu pasangan tak berurutan, satu percakapan. | Peserta aktif membaca histori. Jika pasangan tidak lagi boleh kirim, mode baca-saja hanya tersedia bagi peserta yang masih berhak. |
| Tiket biasa | Klaim membuka satu percakapan privat. Pelapor dan satu petugas aktif menulis. | Alih petugas memakai thread yang sama, menutup akses petugas lama. Selesai menutup penulisan. Buka ulang yang sah mengaktifkan kembali percakapan yang sama. |
| Grup kerja | Modul pemilik menetapkan peserta, state dan saat grup dibuat. Design membuka grup saat ACC brief. Pengorder dan Designer yang ditugaskan mengirim, sementara pengawas sesuai cakupan membaca. | Riwayat mengikuti akses modul setelah selesai atau dialihkan. Akses pengawas grup tidak membuka chat pribadi. Hak peserta lama setelah reassign menunggu keputusan. |

- Inbox mengurutkan aktivitas terbaru, mendukung pencarian, arsip pribadi dan hitungan belum dibaca. Pesan baru yang sah dapat menampilkan kembali chat yang diarsipkan. Senyap menahan popup, sedangkan pesan dan notifikasi tetap tersimpan. Riwayat dimuat bertahap. Posisi baca maju sampai pesan yang berhasil dimuat, terpisah dari status baca notifikasi.
- Pengiriman meliputi Mengirim, Terkirim, dan Gagal. Upaya yang sama memakai ID klien yang sama. Isi identik mengembalikan hasil tersimpan dan isi berbeda dengan ID sama menjadi konflik. Simpan sebelum memberi sinyal. Kegagalan simpan mempertahankan draft. Kegagalan sinyal tetap memungkinkan pembacaan backend dan sinkronisasi cursor ketika tersambung kembali.
- Baseline rancangan mengenal teks dan satu lampiran privat, dengan teks opsional ketika mengirim file. Cek tipe dan batas efektif penyimpanan yang disepakati. Pada panel media, pesan langsung dan unduhan, periksa akses terkini. Referensi objek dengan akses dicabut menampilkan tujuan tak tersedia. Perekaman suara, preview web, read receipt, indikator mengetik, edit/hapus dan reaksi masih pengembangan lanjutan.

## Pusat Notifikasi

Notifikasi portal memakai event sumber yang stabil, satu rekaman per event/penerima, status baca tiap penerima, dan sinyal sesudah commit. Pemulihan delivery memakai ID yang sama. Toast menampilkan hasil aksi pemicu. Tujuan membaca payload bisnis dari sumber setelah pemeriksaan akses terkini. Badge pesan dan notifikasi dihitung terpisah.

| Pemicu | Penerima dan tujuan yang diusulkan |
|---|---|
| Pengajuan dan keputusan onboarding | Reviewer yang memenuhi cakupan menuju antrean. Pemohon mendapat status atau tujuan yang sah. |
| Tiket diambil, butuh informasi, dilanjutkan, atau selesai | Pelapor biasa menuju tiket. Petugas yang diberi tugas menerima pemberitahuan assignee atau alih tugas. Pelapor login menerima tindak lanjut manual pada kanal kontak yang berizin. |
| Brief Design dikirim/revisi/ACC, urgent, output, rating | Assignee atau reviewer tahap membuka versi yang relevan. Saat keputusan atau hasil siap, Pengorder membuka task miliknya. Pihak yang terdampak perubahan assignment atau jadwal diarahkan ke task yang masih boleh dibaca. |
| Produksi, penugasan dan perubahan sesi | PIC atau pemilik keputusan berikutnya membuka task, agenda, moodboard, review, atau hasil. Pembaca jadwal saja tidak memperoleh grant ke semua task pada agenda. |
| Assessment terbit/terbit ulang | Anggota yang berhak membaca versi terbit. Detail nilai dan presensi berasal dari Report. |
| KV Retail dan Branding | Beri tahu assignee/CC baru dan peserta yang masih berhak atas perubahan status/deadline. Perubahan jadwal Branding terlihat di timeline. Audiens notifikasi masih terbuka. |
| Form | Pengelola membagikan tautan. Pengisi mendapat konfirmasi setelah simpan. Event untuk pengelola saat respons baru masih opsi. |

## Help and Support

Pelapor biasa yang selesai onboarding memilih fitur, merangkum kendala, memberikan langkah kejadian dan bukti opsional. Referensi percakapan atau permohonan harus sudah dapat dibuka pelapor. Saat akses berubah, detail hanya menampilkan ketersediaannya. Pelapor login memakai alur tanpa sesi, mengisi ringkasan dan kanal kontak, lalu mendapat nomor referensi. Form sebelum login tidak meminta password atau lampiran. Tiket login tidak terhubung otomatis ke profil melalui kontak yang belum terverifikasi.

| State tiket | Aksi yang diizinkan dan efek |
|---|---|
| Masuk | Admin, Manajer, atau SPV dalam scope antrean mengklaim tiket biasa, kecuali pelapor sendiri. Untuk kendala login, Admin menangani atau menunjuk petugas. Klaim tiket biasa menyimpan satu owner, satu thread, dan histori secara atomik. |
| Diproses | Owner aktif menindaklanjuti, meminta informasi, mengajukan alih tugas atau menyelesaikan dengan ringkasan. Alih tugas yang diputuskan Admin mempertahankan identitas tiket dan histori, mengganti akses chat atau kontak sesuai jenis tiket, dan mencatat alasan. |
| Menunggu Informasi | Tampilkan beda antara menunggu pelapor dan sudah dibalas. Pelapor biasa membalas di thread. Petugas mencatat balasan tiket login secara manual. Petugas aktif melanjutkan penanganan. |
| Selesai | Rangkuman hasil tercatat, percakapan biasa baca-saja. Admin dapat membuka ulang kendala yang sama dengan alasan dan owner aktif. Kendala baru memakai tiket baru. Pembersihan mengikuti retensi yang disahkan, pengecualian penahanan dan pemakaian file bersama. |

**QA minimum.** Uji klaim bersamaan dan rollback saat pembuatan chat gagal, retry pengajuan/handoff/reopen, hilangnya izin petugas, unduhan tak berhak, koneksi putus setelah simpan, notifikasi tujuan yang sudah tak dapat dibuka, dan intake login yang hanya mengonfirmasi penerimaan. Verifikasi daftar, detail, file, dan penerima secara terpisah.

**Provenance.** Blueprint Percakapan Langsung dan Grup Task, Pusat Notifikasi, Pemicu Notifikasi Lintas Modul, Help and Support, serta Skenario Uji Akun dan Akses. Riwayat terminal dan polling lama menjelaskan evolusi delivery. [Pin sumber dan disposition](../KNOWLEDGE_MIGRATION_PLAN.md#disposition-legacy)
