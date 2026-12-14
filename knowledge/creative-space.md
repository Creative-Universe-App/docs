# Creative Space · Profil, Assessment, dan rapor

[Knowledge Base](../README.md) · [Fondasi Portal](portal-login-onboarding-home.md#data-dan-implementasi)

**Usulan · CSP-01–03.** Direktori dan showcase menampilkan profil sesuai cakupan. Assessment mengikuti periode, bagian penilaian dan izin publikasi. Rapor terbit menyimpan versi dan bukti pekerjaan ODCS dari saat publikasi. Pemilik proses Creative serta pemilik data HRD perlu mengesahkan rubrik, presensi, formula, izin per bagian dan cakupan PDF. [PRD terpin][prd] · [Blueprint][blueprint] · [KD-15](../OPEN_DECISIONS.md#keputusan-modul)

| Jejak pembaca | Sumber dan batas |
|---|---|
| Direktori atau showcase → profil terbatas → histori keanggotaan | Route development memisahkan direktori, profil, foto, dan histori. Tes fixture menunjukkan periode keanggotaan terpisah pada identitas yang sama dan pemeriksaan akses foto untuk viewer dan subjek. [Registrasi Portal][portal] · [Skema profil kerja][profile] · [Tes direktori][profile-test] |
| Assessment draft → terbit → koreksi → laporan | Route development memisahkan simpan, publish, correct, ringkasan, detail dan PDF. Tes fixture memeriksa syarat role publikasi, versi bagian penilaian, snapshot bukti saat terbit dan izin pembaca. [Registrasi Portal][portal] · [Skema Assessment][assessment] · [Tes Assessment][assessment-test] |
| Perubahan task setelah terbit | Rapor menautkan bukti versi terbit. ODCS memelihara histori task hidup. Periksa kebijakan koreksi dan versi laporan sebelum memakai hasil sebagai penilaian nyata. [Tes snapshot bukti][assessment-test] · [Layanan bukti produksi][evidence] · [KD-15](../OPEN_DECISIONS.md#keputusan-modul) |

**Penerimaan.** Fixture dan receipt lokal menunjukkan perilaku pada data sintetis. Pemilik proses dan data menerima kebenaran formula serta pemilihan bukti berizin. Frontend/backend membuktikan layar, kontrak, isolasi izin antarbagian dan koreksi pada slice pilot jika diaktifkan. [Cakupan pilot](arah-produk-dan-pilot.md#jejak-penerimaan)

## Direktori dan Work Profile

**Usulan CSP-01.** Direktori aktif, showcase dan Report memakai ID anggota yang sama. Saat keanggotaan berakhir, keluarkan anggota dari direktori aktif, simpan interval dan arsip berizin. Nama, foto, jabatan, spesialisasi, ketersediaan dan role berasal dari atribut yang berbeda. Anggota tanpa foto tetap muncul dengan fallback. Koreksi profil dan penugasan mengikuti scope pengelola. Jangan samakan spesialisasi dengan role atau akses. [Lifecycle akun](portal-akses-dan-lifecycle-akun.md#status-akun-dan-peralihan)

## Assessment bulanan · penilai, state, dan rumus

**Usulan CSP-02–03.** Satu Assessment per anggota dan bulan. Iris periode dengan interval aktif pada role yang dapat dinilai. Manajer dikecualikan sebagai subjek dalam blueprint. Anggota masuk, pindah, resign, atau kembali pada bulan yang sama memakai interval terpisah dan tidak mendapat presensi di luar interval itu. Simpan role per interval. Bila bagian wajib belum punya bukti cukup, tahan draft dengan alasan Data Belum Cukup. Nilai kosong berbeda dari nol yang diberikan oleh penilai.

| Peran | Wewenang usulan |
|---|---|
| SPV Design | Collaborative dan Performance Designer dalam scope periode. Jika SPV mengerjakan task yang dinilai, Manajer menilai kontribusinya. |
| Manajer | Menilai role lain termasuk SPV, mengisi bagian Designer bila berwenang dan mengoreksinya dengan alasan, menyatukan interval dengan perubahan role, dan menerbitkan saat semua bagian wajib valid. |
| Admin atau pemegang grant Assessment HRD | Hanya pihak yang diberi izin menangani bagian presensi/HRD. Role asal tidak memberi grant sendiri. Admin dapat memulai koreksi sesuai scope. Hak membaca sumber task, bagian lain, atau PDF mengikuti grant tersendiri. |

Draft memvalidasi maksimum tiap aspek dan versi simpan. Batch menampilkan preview per anggota. Simpan baris yang valid dan tampilkan alasan tiap baris yang ditolak, bentrok atau belum siap. Aspek yang tak dipilih tetap. Publish memeriksa ulang kelengkapan, izin dan revisi untuk tiap anggota, lalu membekukan versi nilai/rubrik/rentang/bukti serta mengirim satu hasil per aksi. Ketika draft koreksi dibuka dengan alasan, versi terakhir tetap tampil. Republish berwenang membentuk versi baru dengan histori versi lama.

**Model rumus historis untuk QA sintetis.** Collaborative dan Performance masing-masing menjumlahkan lima aspek sesuai rubrik berversi. HRD mulai dari nilai dasar dan mengurangi absensi serta terlambat sesuai urutan kejadian per periode. Untuk masing-masing seri, dua kejadian pertama memakai tarif awal, sisanya tarif lanjutan. Cuti/izin yang sah hanya tercatat. Blueprint memungkinkan HRD negatif. Nilai akhir adalah jumlah ketiga pilar. Grade memakai ambang bawah inklusif dengan evaluasi dari grade tertinggi. Rating dan jumlah task adalah bukti konteks bagi penilai. Bobot, tarif potongan, dan ambang internal ditahan untuk reviewer berwenang dan belum disahkan untuk rilis. Contoh fiktif memakai skor dasar 10, tarif awal 2 dan tarif lanjutan 3. Empat absensi menghasilkan skor HRD 0 sebelum penalti terlambat. Jika ada satu penalti terlambat fiktif sebesar 1, skor menjadi −1. Kasus ini memeriksa perubahan tarif dan perilaku di bawah nol, tanpa menetapkan parameter produksi.

## Bukti ODCS, akses rapor, dan penerimaan

- Design menyimpan assignment/reassign, tenggat dan aktual penyerahan pertama, kerja aktif, tunggu, jeda, koreksi dan rating. Untuk keterlambatan campuran, tampilkan sebab operasi dan bagian yang terbukti tanggung jawab Designer. Kejadian yang belum pasti diberi penanda belum terverifikasi. Dampak urgent di luar kendali Designer tetap dilaporkan terhadap tenggat semula tanpa mengurangi nilai atas bagian tersebut.
- Video menyimpan kontribusi PIC per tahap, target finalisasi, serah terima dan publikasi terpisah. Foto menyimpan assignment, ACC moodboard, sesi, hasil dan penerimaan. Ukur ketepatan hanya bila tanggal target dan aktual tersedia. Rekap tim menghitung satu task per ID pada bulan selesai walau beberapa PIC atau assignee berubah. Task asal dan pengganti memiliki dua ID pekerjaan dengan satu respons rating yang dihitung sekali.
- Pemilik yang punya akses Creative Space membaca rapor terbitnya. Rekan Creative Agent hanya membaca ringkasan yang diizinkan pada direktori aktif. SPV melihat bagian Design pada periode yang sesuai. Manajer/Admin melihat arsip sesuai cakupan. Grant HRD hanya membuka bagian terkait. URL langsung, PDF, sumber bukti dan file mengecek izin pada saat baca. Setelah keluar, akses berhenti mengikuti role saat ini. Jika orang yang sama kembali dan mendapat akses, rapor lama tetap terkait identitas tersebut. Rubrik dan versi lama tetap berversi.
- Uji nol vs belum ada data, HRD negatif dengan parameter fiktif, hari di luar interval, dua penilai mengedit bagian sama, batch dengan satu baris tak valid, penerbitan sebagian, koreksi tanpa mengganti tampilan sebelum republish, pencabutan akses PDF, dan mutasi sumber bukti setelah terbit. Hasil versi terbit tetap sama hingga koreksi resmi dipublikasikan.

**Provenance.** Blueprint Direktori dan Showcase, Assessment Bulanan, Report Bulanan dan Bukti Pekerjaan ODCS. Rumus versi aplikasi lama menjelaskan metode, sementara pemilik HRD dan Creative menetapkan konfigurasi rilis melalui KD-15.

[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#creative-space
[blueprint]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Creative%20Space
[portal]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L287-L312
[profile]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140800_create_creative_work_profiles.php
[assessment]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140900_create_creative_assessments.php
[profile-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureCreativeSpaceTest.php
[assessment-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureAssessmentTest.php
[evidence]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Portal/ProductionAssessmentEvidence.php
