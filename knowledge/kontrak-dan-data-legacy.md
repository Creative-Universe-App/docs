# Kontrak, skema, dan data legacy

[Knowledge Base](../README.md) · [Peta sumber](../KNOWLEDGE_MIGRATION_PLAN.md#provenance-dan-akses-sumber)

**Disetujui · pembagian tanggung jawab.** Backend memegang kontrak API, izin server dan skema teknis. Frontend memegang tipe konsumen dan bukti state layar. Ketika kontrak rilis diterima, kedua repo merujuk revisi yang kompatibel. [Architecture Baseline](../ARCHITECTURE_BASELINE.md#komunikasi-akses-dan-kontrak)

| Pertanyaan | Penggunaan sumber |
|---|---|
| Apa yang dapat dipanggil sekarang? | Gunakan registrasi route, controller, migration dan tes pada SHA. Pisahkan Portal development, fixture testing, dan host target. Gunakan catatan alur untuk menemukan route dan data yang relevan. [Integrasi Portal](../feasibility/FRONTEND_BACKEND_INTEGRATION.md#pemetaan-login--onboarding--home) · [Kontrak UI/API · KD-07](../OPEN_DECISIONS.md#kd-07--url-produk-dan-kontrak-uiapi) |
| Bagaimana membandingkan skema? | Bandingkan katalog/ERD rancangan dengan migration dan tes pada [peta sumber](../KNOWLEDGE_MIGRATION_PLAN.md#cakupan-dan-sumber-acuan). Rancangan menjelaskan intent. Migration membuktikan bentuk teknis pada snapshot dan masih memerlukan uji di engine target. |
| Apakah data lama dapat dibawa? | Pemilik data memilih clean start, arsip, atau impor per domain. Pemetaan legacy memberi kandidat identitas, kategori, cabang, status dan file. Kesamaan nama atau struktur hanya kandidat rekonsiliasi. Kasus ambigu memerlukan sumber berizin, aturan pengecualian, bukti penerimaan dan rollback. [KD-08](../OPEN_DECISIONS.md#kd-08--data-legacy) · [KD-09](../OPEN_DECISIONS.md#kd-09--target-hosting-pipeline-dan-pemulihan) |

**Historis dan akses.** Snapshot skema awal memberi konteks evolusi. Rincian privat tetap di sumber sesuai hak akses, dengan pemetaan lokal untuk review Project Owner. Pengujian SQLite historis memberi bukti lokal dan gerbang rilis memerlukan hasil MySQL atau engine target yang disahkan. [Disposition](../KNOWLEDGE_MIGRATION_PLAN.md#disposition-legacy) · [Backend Readiness](../feasibility/BACKEND_PRODUCTION_READINESS.md#p0--gerbang-rilis)

## Rekonsiliasi per keluarga data

**Usulan KD-08.** Gunakan rancangan di bawah untuk merencanakan atau menguji data sintetis. Jika impor dipilih, pemilik data menyediakan sumber berizin dan keputusan per domain. Tabel sumber privat, jumlah isi dump, nama atau kontak nyata, dan path berkas internal tetap terbatas.

| Keluarga | Apa yang dibawa atau ditahan dan cara membuktikannya |
|---|---|
| Akun, autentikasi, divisi | Buat crosswalk ID lama → identitas internal stabil setelah validasi sumber. Nama, email atau kecocokan username saja tidak cukup. Role efektif dan grant ditetapkan ulang sesuai keputusan dan audit. Kredensial, sesi aktif dan token tidak menjadi impor normal. Pisahkan atribut profil, keanggotaan rentang waktu, provider identity, role dan permission. |
| ODDS → ODCS Design | Pertahankan ID/nomor sumber, brief dan versi, assignment, audit waktu, status serta lampiran yang dapat dibuktikan. Pemetaan kategori/kuadran perlu sumber resmi. Task terbuka masuk review sebelum dihitung sebagai antrean baru. Jangan menyimpulkan rating, waktu aktif atau ACC bila versi/kejadiannya tidak tersedia. |
| Retail KV dan Branding | Mapping label historis dan catatan penugasan diletakkan pada crosswalk. Bukti tahap Email dari sistem lama dapat dipertahankan sebagai waktu yang tercatat. Versi ACC dan kirim aktual memerlukan bukti. Nilai kolom kontak vendor harus direkonsiliasi dengan vendor terverifikasi. Tugas lama bisa tidak punya relasi cabang. Gunakan kode resmi atau review nama/lokasi. Histori opening memerlukan sumber tersendiri. |
| Creative Space dan Assessment | Hubungkan anggota yang cocok dan periode historis ke ID baru setelah validasi. Simpan versi skala dan rubrik asli untuk arsip/import. Batasi akses hasil lama. Data yang tak dapat dipetakan tetap arsip berizin. |
| Form, Video, Foto | Pemeriksaan lama belum memberi sumber database bisnis yang setara bagi alur baru. Clean start merupakan opsi. Histori dari kanal kerja lain memerlukan sumber serta mapping yang disetujui tersendiri. |
| File dan operasi | Crosswalk file per objek dan versi, periksa keberadaan, checksum bila tersedia dan akses baca sebelum memasang referensi. Attachment yatim masuk daftar pengecualian. Cache, jobs, perangkat, serta notifikasi aktif dimulai dari struktur baru. Histori log/chat hanya dibawa bila perlu dan diizinkan. |

### Bukti uji yang harus disimpan bila impor dipilih

1. Catat cutoff, revision, identitas sumber, izin, daftar bidang dan tujuan. Pisahkan data siap, ambigu, atau arsip dengan pemilik pengecualian. Jangan menebak data wajib yang tak tersedia.
2. Uji salinan terisolasi. Proses identitas dan katalog terlebih dahulu, lalu task, penugasan, versi, histori dan file. Pertahankan kunci impor idempoten untuk menjalankan ulang tanpa duplikasi atau perubahan relasi yang telah terverifikasi.
3. Rekonsiliasi hasil per cohort, termasuk orphan, duplikat, data hilang, total, jumlah pengecualian dan sampel detail historis. Verifikasi bahwa akses objek dan file tetap benar. Catat batas hasil bila data pendukung tidak lengkap.
4. Uji rollback pada data dan referensi. Revisi kontrak skema pada backend, serta catatan dan penerimaan lintas sistem pada docs. Fase 08 memutuskan penggunaan data dan pengarsipan berdasarkan bukti aktual. Fase 07 menangani kemampuan engine target dan pemulihan artefak.

**Provenance.** Katalog Skema Database, ERD, Pemetaan Database Lama dan catatan skema historis. Skema blueprint membawa intent. Gunakan migration/route/tes backend untuk kontrak development aktual. [Pin dan batas sumber](../KNOWLEDGE_MIGRATION_PLAN.md#provenance-dan-akses-sumber)

## Hubungan data yang perlu dijaga

Cakupan konseptual ini mengikuti ERD dan katalog blueprint. Nama fisik dan implementasi berubah menurut migration dan kontrak backend.

| Hubungan | Invariant desain dan contoh pemeriksaan |
|---|---|
| Akun ↔ identitas, perangkat, divisi/keanggotaan, role/permission | ID internal stabil, provider identity unik menurut sumbernya. Perangkat dan hasil onboarding terbatas ke pemilik. Role, keanggotaan historis dan izin tambahan tersimpan terpisah. Perpindahan dan pergantian sesi tidak meninggalkan grant lama. |
| Tiket ↔ event ↔ percakapan dan lampiran | Tiket biasa punya paling banyak satu thread dan satu owner aktif. Penggantian owner menutup membership sebelumnya. File dikaitkan ke objek dan izin baca. Note internal dipisah dari update untuk pelapor. |
| Percakapan ↔ peserta ↔ pesan dan posisi baca | Kunci pasangan untuk direct chat, kunci pengiriman untuk pesan, dan posisi baca per peserta. Event notifikasi punya penerima dan status baca sendiri. Relasi lintas task menyimpan referensi yang diperiksa aksesnya saat dibuka. |
| Task ODCS ↔ brief, assignment, versi, agenda, review, audit, alokasi | Urutan versi unik pada parent. Keputusan menunjuk versi, session time tercatat terpisah dari state, serta status agenda terpisah dari status task. Alokasi dan perubahan state yang mengikat kuota dibuat atomik. |
| Anggota ↔ interval ↔ periode Assessment ↔ Report | Satu Assessment per anggota/bulan. Bagian rubrik dan presensi berversi. Report terbit membekukan interval, role saat periode, rubrik, nilai dan ringkasan sumber. PDF memakai versi serta izin yang sama. |
| Cabang ↔ opening/tahap dan KV ↔ versi/file/event | ID cabang stabil. Opening yang sama mempertahankan identitas saat digeser. KV memiliki status dan deadline sendiri. Perubahan status menunjuk versi yang terverifikasi. |
| Form ↔ versi dan pertanyaan ↔ respons | ID Form stabil, versi terbit tetap, respons menunjuk definisi asal. Mode login mempunyai keunikan per Form/akun lintas versi. Grant editor, pembaca dan ekspor terpisah. |
