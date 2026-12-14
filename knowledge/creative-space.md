# Creative Space · Profil, Assessment, dan rapor

[Knowledge Base](../README.md) · [Fondasi Portal](portal-login-onboarding-home.md#data-dan-implementasi)

**Usulan · CSP-01–03.** Direktori dan showcase menampilkan profil sesuai cakupan. Assessment mengikuti periode, bagian penilaian dan izin publikasi. Rapor terbit menyimpan versi dan bukti pekerjaan ODCS dari saat publikasi. Pemilik proses Creative serta pemilik data HRD perlu mengesahkan rubrik, presensi, formula, izin per bagian dan cakupan PDF. [PRD terpin][prd] · [Blueprint][blueprint] · [KD-15](../OPEN_DECISIONS.md#keputusan-modul)

| Jejak pembaca | Sumber dan batas |
|---|---|
| Direktori atau showcase → profil terbatas → histori keanggotaan | Route development memisahkan direktori, profil, foto, dan histori. Tes fixture menunjukkan periode keanggotaan terpisah pada identitas yang sama dan pemeriksaan akses foto untuk viewer dan subjek. [Registrasi Portal][portal] · [Skema profil kerja][profile] · [Tes direktori][profile-test] |
| Assessment draft → terbit → koreksi → laporan | Route development memisahkan simpan, publish, correct, ringkasan, detail dan PDF. Tes fixture memeriksa syarat role publikasi, versi bagian penilaian, snapshot bukti saat terbit dan izin pembaca. [Registrasi Portal][portal] · [Skema Assessment][assessment] · [Tes Assessment][assessment-test] |
| Perubahan task setelah terbit | Rapor menautkan bukti versi terbit. ODCS memelihara histori task hidup. Periksa kebijakan koreksi dan versi laporan sebelum memakai hasil sebagai penilaian nyata. [Tes snapshot bukti][assessment-test] · [Layanan bukti produksi][evidence] · [KD-15](../OPEN_DECISIONS.md#keputusan-modul) |

**Penerimaan.** Fixture dan receipt lokal menunjukkan perilaku pada data sintetis. Pemilik proses dan data menerima kebenaran formula serta pemilihan bukti berizin. Frontend/backend membuktikan layar, kontrak, isolasi izin antarbagian dan koreksi pada slice pilot jika diaktifkan. [Cakupan pilot](arah-produk-dan-pilot.md#jejak-penerimaan)

[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#creative-space
[blueprint]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Creative%20Space
[portal]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L287-L312
[profile]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140800_create_creative_work_profiles.php
[assessment]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140900_create_creative_assessments.php
[profile-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureCreativeSpaceTest.php
[assessment-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureAssessmentTest.php
[evidence]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Portal/ProductionAssessmentEvidence.php
