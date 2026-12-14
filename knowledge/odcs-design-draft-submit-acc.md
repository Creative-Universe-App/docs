# ODCS Design · Draft → Submit → ACC

[Knowledge Base](../README.md) · [Evaluasi 04.2](evaluasi-pilot-04-2.md)

Irisan ini mengikuti pengajuan Design internal reguler, dari draft milik Pengorder hingga **ACC brief** oleh Designer yang ditugaskan dan masuk antrean. ACC brief mengunci versi yang diterima dan mengalokasikan kapasitas. Review internal atas hasil dan persetujuan hasil oleh Pengorder adalah keputusan pada tahap berikutnya. Sesi dan akses akun mengikuti [Fondasi Portal](portal-login-onboarding-home.md#aktor-dan-izin).

## Kebutuhan dan status persetujuan

| Status | Kebutuhan dan kriteria |
|---|---|
| **Disetujui · arsitektur** | Server memeriksa izin per aksi/objek. Frontend dan backend mengunci serta menguji kontrak Design baca/tulis sebelum integrasi rilis. [Architecture Baseline](../ARCHITECTURE_BASELINE.md#komunikasi-akses-dan-kontrak) |
| **Usulan · draft dan DES-01** | Simpan draft privat yang boleh belum lengkap dan bisa dipulihkan setelah login ulang tanpa membuat task. Tinjau ulang kategori, kecocokan Designer, brief, referensi, serta target otomatis atau tanggal manual. Submit yang diulang menghasilkan satu task, dengan status Menunggu Pemeriksaan Brief. [PRD 0.1][prd-design] · [Blueprint draft][notes-draft] · [Blueprint submit][notes-submit] |
| **Usulan · DES-01 dan DES-02** | Estimasi kedua mode memperhitungkan brief yang sedang diperiksa. Saat brief dikembalikan, Pengorder memperbaiki task yang sama. ACC memakai versi brief terkini dan revalidasi target, lalu mengalokasikan kuota, membuka grup task, dan memasukkan pekerjaan ke antrean. Kuadran, kalender, SLA kategori, dan jatah revisi perlu dikonfirmasi untuk penggunaan resmi. [PRD 0.1][prd-design] · [Alur Design][notes-design] · [Matriks kuadran][notes-quadrant] |
| **Usulan · batas DES-03 dan MAIN-02** | Simpan durasi SLA kategori saat ACC. Jam SLA resmi dimulai ketika Designer mulai bekerja. Grup diskusi terbentuk sekali saat brief di-ACC dan akses mengikuti peserta serta izin pengawasan. [PRD 0.1][prd-design] · [PRD Fondasi dan Main App][prd-main] · [Alur Design][notes-design] |

Pengesahan aturan produk Design dan pemetaan ke SOP yang dirujuk blueprint memerlukan pemeriksaan pemilik proses terhadap salinan yang berwenang. [Alur Design][notes-design] · [KD-13](../OPEN_DECISIONS.md#keputusan-modul)

## Aktor dan izin

| Aktor | Perilaku backend development pada snapshot |
|---|---|
| Pengorder | Relasi pemilik ditentukan dari `design_request_drafts.user_id`. Principal `completed` dengan role `member`, `admin`, `manager`, atau `spv` dapat membuat draft, mengedit draft sendiri, memperkirakan target, submit, dan memperbaiki brief sendiri saat `returned`. Draft dan request akun lain tidak muncul pada jalur pemilik. [Akses akun][be-accounts] · [Draft controller][be-draft] · [Request controller][be-request] |
| Designer yang ditugaskan | Role aktif `creative_designer` atau `spv` dapat dipilih jika cocok dengan konfigurasi kategori. Pemilihan diri sendiri ditolak. Hanya Designer yang ditugaskan dengan sesi selesai onboarding dapat mengembalikan brief atau memberi ACC. [Layanan brief][be-briefs] · [Perencanaan][be-plan] · [Request controller][be-request] |
| Manajer, SPV, dan Admin | Jalur daftar/detail peserta tetap terikat pada kepemilikan dan penugasan. Manajer/SPV punya jalur pengawasan terpisah yang bersifat baca. Admin tanpa relasi peserta ditolak pada riwayat brief peserta. SPV dapat bertindak sebagai Designer jika memang ditugaskan. [Akses objek][be-access] · [Tes pengawasan][be-supervision-test] · [Tes versi brief dan akses][be-return-test] |

Home development menawarkan tujuan API Design berdasarkan role. Resume, detail objek, dan aksi tetap diuji dengan izin terkini. Dalam tes, perpindahan Designer keluar dari Creative mencabut akses detail dan dapat memicu tinjauan penugasan. Matriks izin resmi, termasuk pengawasan dan delegasi, mengikuti [KD-04](../OPEN_DECISIONS.md#kd-04--matriks-otorisasi-dan-hierarki). [Home controller][be-home] · [Tes akses setelah perpindahan][be-return-test]

## Alur, state UI, dan API development

FE-08 memetakan daftar request dan wizard usulan `/odcs/request/new/design`, mulai dari kategori, kandidat Designer, brief, pilihan target, hingga review. FE-09 memetakan workspace dan detail usulan `/odcs/tasks/design/{taskId}` untuk brief diperiksa, dikembalikan dan masuk antrean. Keduanya wireframe offline. App Router saat `frontend@c8254a4` belum memiliki rute ODCS Design. Tautan API dari Home atau notifikasi belum memiliki pemetaan layar Design yang teruji di checkout aktif. [Wireframe FE-08][fe-08] · [Wireframe FE-09][fe-09] · [App Router][fe-routes] · [KD-07](../OPEN_DECISIONS.md#kd-07--url-produk-dan-kontrak-uiapi)

Path relatif di bawah berawalan `/api/portal/odcs/design` pada `backend@138ab9e`. Jalur ini memakai sesi Portal dan gerbang loopback development. [Route development][be-routes] · [Gerbang development][be-gate]

| Langkah | State layar yang diusulkan | Kontrak pada snapshot development |
|---|---|---|
| **Draft** | Lanjutkan isian yang belum lengkap pada tahap brief/review. Beri tanda bila kategori belum tersedia atau Designer perlu dipilih ulang. | `GET /drafts` dan `GET /drafts/{draft}` membaca draft sendiri yang belum dikirim. `POST /drafts` menerima UUID `key` dan isian opsional → 201 atau 200 untuk create yang diulang dengan payload sama. `PATCH /drafts/{draft}` menerima `revision` dan perubahan → 200 dengan revisi baru. Key yang dipakai dengan payload berbeda atau revisi basi → 409. Respons memuat `state: "draft"`, `stage`, `revision` dan `selection_status`. [Draft controller][be-draft] |
| **DES-01/02 · Estimasi** | Tampilkan mode otomatis atau manual, kandidat kosong/tidak sesuai, tanggal layak, dan perubahan kapasitas. | `GET /drafts/{draft}/estimate` → `earliest_date` dan `manual_feasible` (nullable bila tanggal belum dipilih). Perencanaan mempertimbangkan kuadran/urutan, antrean, brief `pending` yang relevan, ketersediaan, dan libur. 503 bila konfigurasi kalender yang diperlukan belum tersedia. [Request controller][be-request] · [Perencanaan][be-plan] |
| **DES-01 · Submit** | Review dan kirim, tampilkan validasi atau hambatan rating, lalu konfirmasi task sedang diperiksa. | `POST /drafts/{draft}/submit` dengan `revision` terkini → 201, `status: "pending"`, `brief_version: 1`, ID request dan tanggal target. Retry dengan revisi yang sama mengembalikan request yang sudah ada. 422 misalnya target tidak layak, dengan `earliest_date` untuk koreksi. 409 antara lain konflik revisi atau rating tertunda dari tugas yang sudah diserahterimakan. Submit mencatat versi/event dan notifikasi siap review. Alokasi dan grup belum dibuat. [Request controller][be-request] · [Layanan brief][be-briefs] |
| **DES-01 · Kembalikan dan kirim ulang** | Designer memberi alasan. Pengorder mengoreksi task yang sama. Versi lama tetap dapat ditelusuri. | `POST /requests/{design}/return` dengan `brief_version` dan `reason` → `returned`. Brief keluar dari estimasi sementara. `POST /requests/{design}/resubmit` oleh pemilik membawa versi, judul/brief dan perubahan referensi atau tanggal sesuai mode. Versi bertambah dan state kembali `pending`. `GET /requests/{design}/briefs` dan `GET .../history` membaca versi dan event bagi peserta. [Request controller][be-request] |
| **DES-01/02 · ACC brief** | Designer memeriksa versi yang diterima dan tanggal terkini. Saat berhasil, task muncul di antrean dengan grup diskusi. | `POST /requests/{design}/acc` memeriksa `brief_version` (default snapshot 1), assignment, status, akun Pengorder aktif, dan kelayakan terbaru. Versi basi → 409. Target manual yang tak layak → 422 dan task tetap `pending`. Berhasil → 200 `queued` dengan `conversation_id`. Retry versi yang sama oleh Designer yang berhak mengembalikan hasil tersimpan. [Request controller][be-acc] · [Tes target dan retry][be-capacity-test] |

Saat ACC berhasil, transaksi mencatat versi/event dan membekukan parameter kategori, alokasi per tanggal, serta grup Pengorder dan Designer. Waktu mulai kerja berada pada aksi berikutnya. Pada snapshot, draft menerima referensi HTTP(S). Format file, persistence lampiran, akses dan retensi menunggu keputusan. [Request controller][be-acc] · [Draft controller][be-draft] · [KD-10](../OPEN_DECISIONS.md#kd-10--kebijakan-data-storage-dan-delivery)

FE-08 menggambarkan tanggal manual libur/tidak layak. API development memakai libur dan ketidaktersediaan untuk menghitung alokasi, lalu menilai target manual terhadap `earliest_date`. Apakah tanggal target itu sendiri harus hari kerja masih perlu dipastikan pada aturan kalender dan kontrak date picker. [Wireframe FE-08][fe-08] · [Perencanaan][be-plan] · [Layanan brief][be-briefs] · [KD-13](../OPEN_DECISIONS.md#keputusan-modul)

## Data dan implementasi

| Data | Tanggung jawab dan hubungan |
|---|---|
| Draft privat | `design_request_drafts` mengikat draft ke Pengorder. Key unik per pemilik dan fingerprint mengendalikan pengulangan create. `revision` melindungi edit bersamaan. [Migrasi draft][be-schema-draft] |
| Request dan histori brief | `design_requests.draft_id` unik. Request menyimpan Designer, kategori, target, status dan hasil ACC. `design_request_briefs` menyimpan versi per request. `design_request_events` mencatat aksi, pelaku, dan versi. [Migrasi request][be-schema-request] · [Migrasi versi dan event][be-schema-brief] |
| Kapasitas dan grup | Hanya ACC mengisi `design_request_allocations` per request dan tanggal pada irisan ini. `design_requests` menyimpan snapshot kuadran, menit dan jatah revisi serta referensi unik ke grup. Kategori, kalender, ketersediaan, dan daftar Designer untuk perencanaan development berasal dari `app.development_design_calendar` melalui `CU_DEVELOPMENT_DESIGN_CALENDAR`. [Migrasi request][be-schema-request] · [Konfigurasi][be-config] · [Perencanaan][be-plan] |
| Jalur fixture | `POST /api/odcs/design/requests` membuat request sintetis langsung. ACC fixture memakai `POST /api/odcs/design/requests/{design}/acc` dan tabel `fixture_design_requests`/`fixture_design_allocations`. Jalur ini memerlukan opt-in di environment `testing`. [Route fixture][be-fixture-routes] · [Gerbang testing][be-fixture-gate] · [Migrasi fixture][be-schema-fixture] |

## Bukti pengujian dan tingkat penerimaan

| Tingkat | Temuan dan batas |
|---|---|
| **Usulan UX · wireframe** | FE-08/09 menyediakan state draft, validasi, review, brief kembali dan antrean. Kontrolnya mock, sehingga hasil review viewport mendukung layout saja. [FE-08][fe-08] · [FE-09][fe-09] |
| **Terimplementasi · tes API Portal development** | Tes draft mencakup privasi, pemulihan setelah login ulang dan konflik revisi. Tes request membuktikan estimasi memakai brief pending, belum ada alokasi sebelum ACC, target manual diperiksa ulang, retry menyisakan satu hasil, dan Home Designer mencantumkan task berizin. Tes return/resubmit membuktikan histori dan penolakan ACC versi basi. [Tes draft][be-draft-test] · [Tes estimasi dan ACC][be-capacity-test] · [Tes return dan versi][be-return-test] |
| **Terimplementasi · tes API fixture** | Fixture Design membuktikan estimasi, revalidasi manual, serta ACC SQLite yang bertumpang tindih menghasilkan satu alokasi/grup. Tes eksekusi fixture memberi bukti batas setelah ACC, termasuk start dan review internal sebelum penyerahan pertama. Hasil berlaku pada jalur fixture dan tabel yang terpisah. [Fixture Design Request][be-fixture-test] · [Fixture Design Execution][be-execution-test] |
| **Bukti historis · M1-ACCEPT** | Receipt G03 dan regresi suite melaporkan penerimaan lokal SQLite untuk alur Design development. Bukti browser terintegrasi, parameter resmi dan verifikasi operasi Design pada target belum tersedia pada sumber pilot. [Receipt lokal][receipt] · [Gerbang backend](../feasibility/BACKEND_PRODUCTION_READINESS.md#p0--gerbang-rilis) |

## Setelah ACC · eksekusi, review, dan serah terima

**Usulan · DES-03–06.** Alur pasca-ACC memisahkan pekerjaan Designer, review internal, review Pengorder, revisi dan serah terima. Usulan membedakan revisi pada tugas yang sama dari pengganti yang memerlukan keputusan baru. Aturan prioritas, interupsi, reassign, eksternal, Big Project dan milestone memerlukan pengesahan pemilik Design. [PRD 0.1][prd-design] · [Blueprint pasca-ACC][notes-detail] · [KD-13](../OPEN_DECISIONS.md#keputusan-modul)

**Bukti implementasi.** Route development mencakup waktu kerja, review, reassign, pengganti, jeda, pembatalan dan pekerjaan khusus. Tes fixture memeriksa SLA berakhir setelah review internal dan penyerahan pertama, revisi minor, rating ketika pengganti menutup tugas asal, dan histori kapasitas saat reassign. Gunakan tests sesuai profilnya. UI eksekusi dan kontrak rilis mengikuti KD-07. [Route eksekusi][execution-routes] · [Skema waktu kerja][work-schema] · [Tes eksekusi][be-execution-test]

## Keputusan terbuka dan bukti yang dibutuhkan

- **Aturan Design.** Pemilik proses mengesahkan kategori, kualifikasi Designer, mapping kuadran, SLA dan revisi, kalender/libur, kapasitas serta wewenang ACC/pengawasan. Verifikasi skenario target otomatis/manual dan perubahan kapasitas sebelum ACC dengan data yang disetujui. [KD-04](../OPEN_DECISIONS.md#kd-04--matriks-otorisasi-dan-hierarki) · [KD-13](../OPEN_DECISIONS.md#keputusan-modul)
- **Persistence dan data.** Pemilik proses/data serta IT Security menetapkan umur draft, lampiran, izin akses, dan retensi yang dibutuhkan. Penggunaan data legacy, jika dipilih, memerlukan keputusan dan rekonsiliasi per domain. [Blueprint draft][notes-draft] · [KD-08](../OPEN_DECISIONS.md#kd-08--data-legacy) · [KD-10](../OPEN_DECISIONS.md#kd-10--kebijakan-data-storage-dan-delivery)
- **Integrasi dan penerimaan.** Tetapkan cakupan UAT, URL runtime, state layar, dan kontrak backend yang membekukan role, error, versi, serta retry. Buktikan Design baca/tulis lewat browser dengan sesi Portal, CSRF, penolakan lintas akun, dan engine target. [KD-02](../OPEN_DECISIONS.md#kd-02--cakupan-pilot-dan-uat) · [KD-07](../OPEN_DECISIONS.md#kd-07--url-produk-dan-kontrak-uiapi) · [KD-09](../OPEN_DECISIONS.md#kd-09--target-hosting-pipeline-dan-pemulihan)

## Detail draft, kategori, dan konfirmasi pengajuan

**Usulan DES-01.** Pengorder memilih Design dari New Request, memilih kategori dan kandidat, mengisi judul, brief, referensi, dan mode target. Pemilihan kandidat mengikuti kecocokan kategori dan ketersediaan. Satu pilihan valid dapat langsung ditawarkan. Beberapa kandidat diberikan sebagai pilihan. Tanpa kandidat atau mapping yang sah, tampilkan kondisi yang dapat ditindaklanjuti dan pertahankan isi brief. Checklist brief untuk rehearsal media sosial memuat tujuan, deliverable dan format, posisi/media, status copy, materi sumber dan tanggal publikasi bila relevan. Ketidaksesuaian kategori dapat dikembalikan dengan alasan atau dieskalasikan, dengan kandidat dan target diperiksa ulang sesudah koreksi. Katalog kategori, nilai SLA, kuadran dan kebijakan revisi resmi tetap dibatasi. Struktur untuk development mencakup ID kategori stabil, status aktif, spesialisasi terkait, kuadran, durasi, referensi yang disyaratkan dan jatah revisi. Akun yang memesan, Designer aktif dan pemilik brief dipertahankan sebagai relasi berbeda.

Draft dapat dipulihkan setelah login ulang pada tahap terakhir dan belum memiliki nomor task. Kandidat yang kehilangan kecocokan dipilih ulang tanpa menghapus judul, brief dan referensi yang masih valid. Jika file lokal tidak tersimpan lagi, minta pemilihan ulang dengan pesan yang jelas. Kebijakan aplikasi untuk penyimpanan sementara dan retensi draft masih menunggu persetujuan.

Sebelum konfirmasi kirim, tampilkan isi brief, kategori, Designer, prioritas, tanggal atau mode, serta target yang tersedia. Backend memeriksa ulang izin, referensi, konfigurasi dan kapasitas. Jika gagal, jangan mengganti nomor atau state dari versi yang sudah ada. Rating tertunda yang memenuhi syarat bisa menolak pengajuan baru dan UI mengarahkan ke aksi rating. Submit yang tersimpan membuat satu nomor serta satu pembaruan untuk Designer. Jika dikembalikan sebelum ACC, perbaikan tetap pada nomor task yang sama. Setelah ACC, brief yang diterima terkunci bagi Pengorder. Perubahan target melalui jalur keputusan tersendiri. [Eksekusi, perubahan target dan revisi](odcs-design-eksekusi-dan-revisi.md#prioritas-dan-kapasitas)

**Skenario tambahan.** Uji draft akun lain, reload/login ulang, calon Designer cuti/sakit atau berubah kategori, kalender belum tersedia, referensi tidak valid, konflik revisi draf, target tidak layak saat ACC, rating tertunda, kembali dari layar review, dan retry submit/ACC dengan versi yang sama. Periksa bahwa pengulangan tidak menggandakan task, alokasi atau grup. Provenance berasal dari DES-01 dan blueprint Pengajuan Request Design, termasuk Draft, Pemilihan Creative Designer, Brief dan Referensi, serta Review dan Pengiriman pada pin sumber.

[prd-design]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#odcs-design
[prd-main]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#fondasi-portal-dan-main-app
[notes-design]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Design/Alur%20Design%20ODCS.md
[notes-draft]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Design/Pengajuan%20Request%20Design/Draft%20Request%20Design.md
[notes-submit]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Design/Pengajuan%20Request%20Design/Review%20dan%20Pengiriman%20Request%20Design.md
[notes-quadrant]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Design/Pengajuan%20Request%20Design/Matriks%20Kuadran%20Design.md
[fe-08]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/frontend-wireframes/wireframes/FE-08/NOTES.md
[fe-09]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/frontend-wireframes/wireframes/FE-09/NOTES.md
[receipt]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/docs/planning/backend/BACKEND_EXECUTION_PROGRESS.md#audit-penerimaan-lokal-m1-accept
[fe-routes]: https://github.com/Creative-Universe-App/frontend/tree/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/src/app
[be-routes]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L201-L224
[be-fixture-routes]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L497-L504
[be-gate]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Http/Middleware/RequireDevelopmentAdmin.php
[be-fixture-gate]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Http/Middleware/RequireLocalPortalFixture.php
[be-accounts]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Portal/PortalAccountAccess.php#L25-L28
[be-access]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Design/PortalDesignRequestAccess.php
[be-home]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Http/Controllers/Auth/PortalSessionController.php#L128-L236
[be-draft]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Http/Controllers/PortalDesignDraftController.php
[be-request]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Http/Controllers/PortalDesignRequestController.php
[be-acc]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Http/Controllers/PortalDesignRequestController.php#L239-L272
[be-briefs]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Design/PortalDesignBriefs.php
[be-plan]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Design/PortalDesignPlanning.php
[be-config]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/config/app.php
[be-schema-draft]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_05_092400_create_design_request_drafts.php
[be-schema-request]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_093000_create_portal_design_requests.php
[be-schema-brief]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_093100_version_portal_design_briefs.php
[be-schema-fixture]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_05_090800_create_fixture_design_schema.php
[be-supervision-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/DevelopmentPortalOnboardingTest.php#L30-L77
[be-draft-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/DevelopmentPortalOnboardingTest.php#L1004-L1037
[be-capacity-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/DevelopmentPortalOnboardingTest.php#L1156-L1236
[be-return-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/DevelopmentPortalOnboardingTest.php#L1237-L1316
[be-fixture-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureDesignRequestTest.php
[be-execution-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureDesignExecutionTest.php

[notes-detail]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Design/Detail%20Task%20Design
[execution-routes]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L226-L286
[work-schema]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_093200_create_portal_design_work_tracking.php
