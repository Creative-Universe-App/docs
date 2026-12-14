# ODCS Video dan Foto · Dari brief sampai hasil

[Knowledge Base](../README.md) · [Fondasi Portal](portal-login-onboarding-home.md)

**Usulan · PRO-01–03.** Model produk menghubungkan brief berversi, penugasan per tahap, agenda, keputusan hasil dan catatan publikasi. Video memerlukan jejak keputusan brief dan otorisasi produksi. Foto memakai versi moodboard dan feedback. Timeline kerja dan publikasi dapat berubah independen dari status serah terima. [PRD terpin][prd] · [Blueprint produksi][blueprint]

| Langkah | Aktor, state dan data | Bukti |
|---|---|---|
| Brief Video → pra-produksi | Fixture menunggu dua persetujuan atas brief terkini. PIC berwenang menangani tahap berikutnya. Jalur development memuat route intake, versi brief, pra-produksi, prioritas dan penugasan. | [Route Portal][portal] · [Tes Video][video] · [Skema pra-produksi][video-data] |
| Brief Foto → moodboard → agenda | Fixture menguji review versi moodboard oleh pemilik, histori versi, dan sesi bersama yang tidak menutup task. Portal development mempunyai tindakan moodboard dan agenda tersendiri. | [Route Portal][portal] · [Tes Foto][photo] · [Skema moodboard][photo-data] · [Skema agenda][agenda-data] |
| Otorisasi → review → hasil | Fixture Video menguji alokasi kuota sekali ketika diotorisasi dan publikasi setelah handoff. Fixture Foto memisahkan produksi, penyerahan hasil dan penerimaan oleh Pengorder. Portal development menyediakan aksi review, revisi, penerimaan dan publikasi output. | [Route fixture][fixture] · [Tes Video][video] · [Tes Foto][photo] · [Skema output][output-data] |

**Batas bukti.** Route Portal dan fixture berjalan pada profil yang berbeda. App Router pada pin frontend memberi titik masuk prototipe Home, dengan UI workflow produksi terintegrasi masih membutuhkan verifikasi. Pemilik produksi menetapkan wewenang PIC, delegasi, aturan kuota aktif atau nonaktif, dan distribusi. Pemilik data/IT Security mereview batas file serta izin. Uji penerimaan perlu mencakup versi basi, penolakan akses, agenda bersama dan pengulangan otorisasi. [App Router][ui] · [KD-14](../OPEN_DECISIONS.md#keputusan-modul) · [KD-10](../OPEN_DECISIONS.md#kd-10--kebijakan-data-storage-dan-delivery)

## Video · versi brief sampai publikasi

**Usulan PRO-01–02.** Request menampung tujuan, durasi, konsep, media distribusi, Pengorder, dan PIC pengajuan bila berbeda. Satu task merekam brief berversi, penugasan, timeline, sesi, versi hasil dan keputusan. Penggantian brief yang memerlukan persetujuan ulang memakai versi baru. Sebelum otorisasi produksi, kedua pihak menilai versi terkini yang sama.

| State | Aktor, aksi dan transisi usulan |
|---|---|
| Draft → Menunggu ACC Brief | Pengorder atau PIC yang diberi hak mengirim. Pengorder dan Manajer memberi ACC masing-masing untuk versi yang sama. Keputusan pada versi yang telah diganti tidak memajukan task. |
| Pra-produksi → shooting atau Menunggu Alokasi | Scriptwriter/PIC menyiapkan naskah, storyboard bila relevan, agenda dan target finalisasi. Manajer menentukan prioritas menurut kebutuhan serta beban PIC, menyetujui kesiapan dan mengotorisasi produksi. Kuota yang penuh menahan task dalam status Menunggu Alokasi jika fitur aktif. |
| Shooting → Editing → Menunggu Review Manajer | PIC sesi mencatat hasil sesi dan footage. Editor yang ditugaskan mengirim versi lengkap. Review Manajer menyetujui versi atau mengembalikan ke Editor dengan catatan. |
| Menunggu Tindak Lanjut Pengorder → revisi atau serah terima | Pengorder melihat versi yang disetujui Manajer. Jika revisi Pengorder memerlukan kerja ulang, tabel prosedur lama menunjuk produksi, sementara diagram menunjuk Editing. Blueprint memilih kembali ke tahap shooting/produksi dan melanjutkan editing/review. Amandemen atau pengecualian perlu keputusan KD-14. Simpan jejak tiap versi. |
| Selesai dan publikasi | Pengorder memverifikasi penerimaan versi final. Simpan kapan dan versi yang diserahterimakan. Pengorder/PIC Upload mencatat unggah jika produk dijadwalkan publikasi. Manajer mencatat pemantauan. Status publikasi tetap terpisah dari selesai. |
| Batal atau reassign | Sebelum pengesahan, Pengorder dapat menarik. Sesudah pengesahan, Manajer memutuskan pembatalan. Jadwal atau PIC dapat diganti dengan alasan, dampak, dan akses terbaru. Jangan menghapus sesi atau versi terdahulu. |

### Penugasan, komunikasi, dan indikator

PIC Sosial Media dapat mengirim atas nama Pengorder pada akun yang tercakup. Catat asal, pengirim dan akun terpisah. Creative Video Analyst merupakan kandidat utama Scriptwriter, Content Creator dapat menangani storyboard/naskah atau ikut sesi sesuai penugasan, dan Creative Video dapat menjadi PIC shooting/Editor. PIC Produk, talent dan PIC Upload adalah tanggung jawab terkait task/agenda, dengan role portal tetap. Satu orang dapat memegang beberapa tanggung jawab. Hanya PIC yang diberi tugas aktif dapat menulis tahap tertentu. Manajer tetap memegang decision gate dan prioritas.

Satu task mewakili satu video. Kampanye multi-video dapat menautkan beberapa task pada agenda bersama. Sebelum shooting, periksa script, timeline, penugasan, benturan PIC/talent/lokasi/waktu dan persetujuan brief. Batal satu task pada agenda bersama hanya melepas hubungan task itu. Setelah kedua ACC, rancangan membuka satu diskusi kepada peserta berhak. Aksi persetujuan dan perubahan tetap dicatat pada task dan diskusi menjadi histori setelah penutupan atau pembatalan. Permintaan di luar brief setelah produksi dimulai memerlukan task baru. Masalah setelah handoff dicatat dengan versi asal untuk menentukan apakah perlu pengerjaan baru.

Pisahkan tanggal target script, pengambilan gambar, editing, finalisasi dan unggah. Pengecekan kualitas, versi yang diterbitkan, kelengkapan sumber/hasil, revisi setelah persetujuan dan feedback Pengorder menjadi konteks laporan. Ukur selisih serah terima aktual terhadap target finalisasi, serta unggah aktual terhadap target publikasi. Kelompok prioritas akun untuk kuota berbeda dari urutan prioritas pekerjaan yang diputuskan Manajer. Untuk hasil internal, catat penerima/kanal distribusi. Jika file tak dapat dibuka, tawarkan informasi yang memang diizinkan bagi pengguna dan catat saluran pengiriman yang dipakai.

### Kuota Video sebagai konfigurasi

Bila diaktifkan, alokasikan satu slot untuk satu task video ketika produksi disahkan, menurut bulan target finalisasi. Versi atau revisi untuk brief sama memakai slot yang sama. State slot adalah Dialokasikan lalu Terpakai ketika diterima. Batal sebelum serah terima mengembalikan slot jika periode masih terbuka. Perpindahan target ke bulan lain sebelum mulai mengecek ketersediaan bulan tujuan sebelum melepas bulan asal. Setelah mulai, alokasi tetap pada bulan asal dan target berubah di histori. Usulan tambahan kuota mengikuti keputusan Manajer setelah pekerjaan reguler selesai. Jika tersisa satu slot, transaksi hanya mengizinkan satu pengesahan. Batas, nama akun, distribusi kuota aktual dan tenggat SOP ada pada sumber berizin.

## Foto mandiri dan agenda bersama

**Usulan PRO-03.** Pengorder mengirim kebutuhan foto produk/model, output dan referensi. Tim yang ditugaskan menyiapkan versi moodboard. Pengorder menyetujui versi kini atau meminta perbaikan dengan feedback. Setelah ACC, PIC mengatur tanggal, durasi, lokasi dan penugasan sesi sesuai kebutuhan. Tahap berikutnya adalah pemotretan, seleksi/editing, penyerahan file/tautan dan konfirmasi penerimaan oleh Pengorder. Simpan versi, feedback dan histori sesi pada task yang sama.

Satu agenda dapat memuat beberapa task Foto/Video. Progres sesi, progres masing-masing task, dan target finalisasi berbeda. Jadwal yang bergeser menyimpan nilai lama/baru dan memberi tahu PIC yang berhak. Izin melihat agenda tidak memberi akses ke semua output atau bahan mentah. Ketersediaan link final dan izin unduh diperiksa ulang saat penerimaan, sementara lokasi penyimpanan operasional mengikuti kebijakan KD-10.

**Penerimaan.** Uji kedua ACC atas versi yang sama, pemisahan review Manajer/Pengorder, perubahan PIC dan pencabutan akses versi, full quota serta race slot terakhir, pindah bulan sebelum/sesudah mulai, gagal transfer file, perubahan agenda multi-task, dan Foto tanpa konfirmasi penerimaan. Histori lama menjaga padanan Scripting, Check, Siap Upload, dan Done. Done pada aplikasi lama menandai unggah, sedangkan Selesai pada usulan sekarang menandai penerimaan. Pertahankan kedua arti saat rekonsiliasi.

**Provenance.** Workflow Produksi Video dan Foto, Pengajuan, Operasional Video, Peran dan Penugasan, Kuota, Jadwal dan Timeline, serta Penyerahan Hasil pada pin blueprint di bagian sumber. Konflik diagram dan tabel SOP dipertahankan sebagai keputusan terbuka.

[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#odcs-video-dan-foto
[blueprint]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Produksi%20Video%20dan%20Foto
[portal]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L342-L389
[fixture]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L506-L527
[video]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureVideoTest.php
[photo]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixturePhotoTest.php
[video-data]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_120100_create_video_preproduction.php
[photo-data]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_130100_create_photo_moodboards.php
[agenda-data]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140300_create_production_agendas.php
[output-data]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140400_create_production_outputs.php
[ui]: https://github.com/Creative-Universe-App/frontend/tree/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/src/app
