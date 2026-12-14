# ODCS Video dan Foto · Dari brief sampai hasil

[Knowledge Base](../README.md) · [Fondasi Portal](portal-login-onboarding-home.md)

**Usulan · PRO-01–03.** Model produk menghubungkan brief berversi, penugasan per tahap, agenda, keputusan hasil dan catatan publikasi. Video memerlukan jejak keputusan brief dan otorisasi produksi. Foto memakai versi moodboard dan feedback. Timeline kerja dan publikasi dapat berubah independen dari status serah terima. [PRD terpin][prd] · [Blueprint produksi][blueprint]

| Langkah | Aktor, state dan data | Bukti |
|---|---|---|
| Brief Video → pra-produksi | Fixture menunggu dua persetujuan atas brief terkini. PIC berwenang menangani tahap berikutnya. Jalur development memuat route intake, versi brief, pra-produksi, prioritas dan penugasan. | [Route Portal][portal] · [Tes Video][video] · [Skema pra-produksi][video-data] |
| Brief Foto → moodboard → agenda | Fixture menguji review versi moodboard oleh pemilik, histori versi, dan sesi bersama yang tidak menutup task. Portal development mempunyai tindakan moodboard dan agenda tersendiri. | [Route Portal][portal] · [Tes Foto][photo] · [Skema moodboard][photo-data] · [Skema agenda][agenda-data] |
| Otorisasi → review → hasil | Fixture Video menguji alokasi kuota sekali ketika diotorisasi dan publikasi setelah handoff. Fixture Foto memisahkan produksi, penyerahan hasil dan penerimaan oleh Pengorder. Portal development menyediakan aksi review, revisi, penerimaan dan publikasi output. | [Route fixture][fixture] · [Tes Video][video] · [Tes Foto][photo] · [Skema output][output-data] |

**Batas bukti.** Route Portal dan fixture berjalan pada profil yang berbeda. App Router pada pin frontend memberi titik masuk prototipe Home, dengan UI workflow produksi terintegrasi masih membutuhkan verifikasi. Pemilik produksi menetapkan wewenang PIC, delegasi, aturan kuota aktif atau nonaktif, dan distribusi. Pemilik data/IT Security mereview batas file serta izin. Uji penerimaan perlu mencakup versi basi, penolakan akses, agenda bersama dan pengulangan otorisasi. [App Router][ui] · [KD-14](../OPEN_DECISIONS.md#keputusan-modul) · [KD-10](../OPEN_DECISIONS.md#kd-10--kebijakan-data-storage-dan-delivery)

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
