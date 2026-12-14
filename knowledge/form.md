# Form · Penerbitan, pengisian, dan akses respons

[Knowledge Base](../README.md) · [Open Decisions](../OPEN_DECISIONS.md#keputusan-modul)

**Usulan · FRM-01–04.** Pengelola menyusun dan preview draft, menerbitkan versi, memilih mode akses pengisian dan mengelola respons. Blueprint mengusulkan edit jawaban bersyarat, termasuk opsi tautan pribadi untuk mode tanpa login. Pemilik proses/data dan IT Security menetapkan cakupan publik, transfer owner, field, akses edit dan ekspor, serta retensi. [PRD terpin][prd] · [Blueprint][blueprint] · [KD-17](../OPEN_DECISIONS.md#keputusan-modul)

| Langkah | Aktor, state dan bukti |
|---|---|
| Editor → preview → terbit atau tutup | Tes fixture memeriksa izin editor, preview tanpa pencatatan respons, versi terbit immutable dan penolakan pengisian setelah close. Portal development mempunyai route draft dan versi sendiri. [Route Portal][portal] · [Route fixture][fixture] · [Skema versi][version] · [Tes Form][test] |
| Pengisi → kirim → edit | Fixture memeriksa keunikan respons login lintas versi dan edit menurut definisi asal. Portal development mendaftarkan akses pengisian publik di dalam gerbang development. Rancangan tautan edit dan semantik mode publik memerlukan keputusan serta pengujian tersendiri. [Route Portal][portal] · [Skema respons][response] · [Tes Form][test] |
| Pengelola → baca, histori definisi → ekspor atau hapus | Fixture menguji izin baca dan CSV secara terpisah dan pencarian definisi sesuai versi respons. Route development memuat aksi masing-masing dan pencatatan lifecycle retensi. [Route Portal][portal] · [Skema akses][access] · [Skema retensi][retention] · [Tes Form][test] |

**Penerimaan.** Review perlu membuktikan isolasi versi dan izin, penutupan akses, serta kebijakan pengumpulan, ekspor, penghapusan dan delivery yang disetujui. Backend merawat aturan server. Frontend mereview pengalaman editor dan pengisi pada slice terpilih. [KD-10](../OPEN_DECISIONS.md#kd-10--kebijakan-data-storage-dan-delivery) · [KD-17](../OPEN_DECISIONS.md#keputusan-modul)

[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#form
[blueprint]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Form
[portal]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L313-L341
[fixture]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/fixture-forms.php
[version]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_100000_create_portal_form_versions.php
[response]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140000_create_portal_form_responses.php
[access]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140200_create_portal_form_response_access.php
[retention]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140100_create_portal_form_retention_events.php
[test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureFormTest.php
