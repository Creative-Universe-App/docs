# Creative Universe — Open Decisions

**Register aktif · Diperiksa pada Fase 04.5, 14 Desember 2026**

Entri di bawah mencatat keputusan yang masih terbuka untuk cakupan sekarang. Prioritas berlaku pada pekerjaan yang disebut di bagian dampak. Peran approver mengikuti tanggung jawab substansi. Penunjukan orang atau tim dilacak lewat KD-01. Persetujuan Architecture Baseline v1.0 membuka Fase 04 dan menetapkan penanganan B1–B7. Status gerbang teknis dirawat pada [Architecture Baseline §5](ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi). [Cakupan dan provenance](KNOWLEDGE_MIGRATION_PLAN.md)

Saat memutuskan entri, catat aturan atau pilihan yang disetujui, approver, tanggal/revisi, sumber terpin dan bukti yang diperlukan. Tautkan dokumen pemilik serta kerja yang dibuka. Untuk keputusan bersyarat atau ditunda, catat lingkup yang berlaku, kondisi pemicu dan pekerjaan yang masih tertahan. Perbarui aturan yang disahkan di dokumen domain atau repo pemilik. Gunakan ID `OD-xx` sebagai rujukan ke [antrean historis backend][legacy-od].

Review Fase 04 memetakan bukti dan jalur keputusan pada KD-01–17. Akses penelusuran public terverifikasi dari checkout bersih. Materi internal dan sumber privat memerlukan review berizin. Keputusan bidang dan gerbang rilis tetap mengikuti bukti penutupan masing-masing. [Penerimaan Fase 04](knowledge/penerimaan-fase-04.md)

## Fondasi dan integrasi

### KD-01 — Penanggung jawab review

**Terbuka · P0 untuk penerimaan domain · B1**

Project Owner bersama pemilik repo perlu mengonfirmasi penanggung jawab yang benar-benar memegang substansi untuk domain dalam cakupan. Catat nama orang/tim yang dapat mereview, menyetujui dan memastikan pembaca berwenang memiliki akses. [Pemetaan per domain](KNOWLEDGE_MIGRATION_PLAN.md#cakupan-dan-sumber-acuan) · [Status akses dan pemilik](KNOWLEDGE_MIGRATION_PLAN.md#akses-dan-pemilik-yang-masih-perlu-dikonfirmasi)

**Dampak dan penyelesaian.** Project Owner menerima cakupan konsolidasi yang tervalidasi pada 14 Desember 2026. Penunjukan reviewer domain yang berwenang dan konfirmasi akses bahan privat per reviewer tetap terbuka. Kedua syarat berlaku sebelum menerima klaim yang bergantung padanya. Fase 05 menerapkan penugasan review dan DoD. [Penerimaan Fase 04](knowledge/penerimaan-fase-04.md)

### KD-02 — Cakupan pilot dan UAT

**Terbuka · P0 untuk penetapan pilot/rilis · B7 · OD-02**

Project Owner bersama pemilik proses dan penanggung jawab rilis menetapkan urutan pilot, pengguna dan modul yang diaktifkan, keputusan playground/Form publik, batas data/wilayah, kriteria UAT dan pihak yang menerima hasil. PRD mengajukan pilot bertahap. Data yang dibawa mengikuti KD-08. [PRD terpin, Migrasi dan penerimaan][prd-pilot]

**Dampak dan penyelesaian.** Jadwal, aktivasi dan penerimaan pilot menunggu daftar cakupan serta matriks penerimaan yang disetujui. Irisan 04.2 dipakai untuk memvalidasi penelusuran sumber.

### KD-03 — Sesi dan pemulihan akun

**Terbuka · P0 untuk kebijakan akun pilot · B3 · OD-03**

Pemilik kebijakan aplikasi dan IT Security menetapkan usia sesi, pergantian sesi saat promosi, limit perangkat/percobaan, efek perubahan role/kredensial, revokasi dan jalur pemulihan akun/Admin terakhir, termasuk audit yang disimpan. Backend menguji aturan yang diterima. Receipt merekam rotasi, lifecycle perangkat dan pemulihan pada lingkungan development. [Konteks autentikasi][notes-auth] · [Receipt lokal][legacy-receipt]

**Dampak dan penyelesaian.** Kebijakan akun pilot dan kesiapan sesi resmi menunggu persetujuan aturan serta uji keberhasilan dan penolakan yang sesuai dengan provider/lingkungan pada KD-06 dan KD-09.

### KD-04 — Matriks otorisasi dan hierarki

**Terbuka · P0 untuk penguncian izin · B3 · OD-04**

Pemilik proses dan admin aplikasi meninjau aktor × aksi × objek/status, termasuk hierarki, slot Manajer/SPV, delegasi, HRD sebagai izin tambahan, pencabutan akses dan kewajiban serah tugas saat berpindah atau resign. Bandingkan versi dokumen akses dengan layanan backend dan tes. [Konflik sumber akses](KNOWLEDGE_MIGRATION_PLAN.md#konflik-duplikasi-dan-materi-historis)

**Dampak dan penyelesaian.** Penguncian izin pilot menunggu matriks terverifikasi oleh pemilik proses serta bukti backend untuk grant, penolakan dan akses setelah pencabutan. Review UI mengaitkan layar dengan izin server yang relevan.

### KD-05 — Katalog dan aturan onboarding

**Terbuka · P0 untuk onboarding resmi · B3 · OD-05**

Pemilik data keanggotaan bersama proses Portal dan IT Security menetapkan sumber/kode divisi, pemilik koreksi, nama resmi dan toleransi koreksi, validasi WhatsApp, konflik/penautan identitas, tanggal efektif dan cara melihat hasil penolakan dengan retensi aman. Katalog sintetis serta aturan konservatif development sudah memberi bukti implementasi lokal. [Blueprint onboarding][notes-onboarding] · [Receipt lokal][legacy-receipt]

**Dampak dan penyelesaian.** Kontrak data onboarding dan pemantauan persetujuan resmi menunggu katalog yang diakui pemilik, keputusan validasi dan uji lifecycle, termasuk penolakan serta penghapusan data sesuai kebijakan.

### KD-06 — Kontrak identitas Doran

**Terbuka · P0 untuk integrasi resmi · B3 · OD-06**

Pemilik Doran dan IT Security menyetujui otorisasi sandbox, ID stabil, atribut, provisioning reviewer/admin, kegagalan dan timeout, revokasi dan lifecycle pada perubahan akun. Backend mencocokkan mapping dan pemulihan dengan KD-03 dan KD-05. [Batas bukti integrasi](feasibility/FRONTEND_BACKEND_INTEGRATION.md#dependencies-blockers-dan-bukti-berikutnya)

**Dampak dan penyelesaian.** Integrasi provider dan penerimaan login resmi memerlukan kontrak yang disahkan, akses uji berizin dan bukti staging. PoC hanya mencakup identitas sintetis.

### KD-07 — URL produk dan kontrak UI/API

**Terbuka · P0 untuk integrasi pilot · B2–B3**

Project Owner bersama pemilik frontend/backend memutuskan `/` atau `/home` untuk Home produk, pola detail runtime (path tetap dengan query atau slug yang memerlukan dukungan host), dan state layar untuk Login → Onboarding → Home, logout serta Design baca/tulis. Backend mengusulkan path/metode, schema, status/error, retry/idempotensi, kontrol akses dan alur CSRF. Frontend menguji konsumsi kontrak pada revisi yang kompatibel. [Perbedaan wireframe dan prototipe](KNOWLEDGE_MIGRATION_PLAN.md#konflik-duplikasi-dan-materi-historis) · [Arah komunikasi/kontrak](ARCHITECTURE_BASELINE.md#komunikasi-akses-dan-kontrak)

**Dampak dan penyelesaian.** Penguncian URL, integrasi resmi dan rilis Portal menunggu keputusan atas rute/state, kontrak terpin serta smoke yang membuktikan alur, error dan penolakan akses. Untuk keputusan Home, rekonsiliasi dua opsi dari publikasi baseline, `/` pada prototipe atau `/home` pada wireframe. Pilihan arah URL dan detail runtime memengaruhi tautan langsung, redirect sesi, dan aturan host. Tutup dengan kontrak terpin dan smoke pada pasangan revisi sesuai B2–B3.

## Data, operasi dan environment

### KD-08 — Data legacy

**Terbuka · Sesuai cakupan rilis · B7 · OD-15**

Project Owner dan pemilik data per domain menentukan clean start, arsip atau impor. Putuskan sumber berizin, prioritas kandidat, pemetaan identitas/cabang/kategori/status/file, kasus ambigu dan rollback. Kandidat dari analisis lama meliputi ODDS/Design, KV dan profil/Assessment. [Pemetaan database lama][notes-data]

**Dampak dan penyelesaian.** Uji migrasi dan penerimaan slice yang membawa data menunggu keputusan per domain, rencana rekonsiliasi, pemilik pengecualian dan skenario pemulihan. Rujukan skema lama menggambarkan struktur historis.

### KD-09 — Target hosting, pipeline dan pemulihan

**Terbuka · P0 untuk staging/rilis · B4–B5 · OD-07 dan bagian recovery OD-08**

[Jalur staging dan produksi](ARCHITECTURE_BASELINE.md#jalur-staging-dan-produksi) di cPanel sudah ditetapkan. Staging tetap menggunakan `backend-release`. Paket gabungan untuk produksi diterbitkan ke `production` setelah disetujui.

Penanggung jawab rilis, pemilik host dan backend memverifikasi isolasi kedua deployment serta menentukan operator, runtime web/CLI, engine/patch MySQL, root publik, origin/cookie, lokasi runner/pipeline **di luar `production`**, transfer dan aktivasi, serta RPO/RTO dan retensi backup. Tentukan kemampuan worker/scheduler dan layanan pihak ketiga yang dibutuhkan bersama KD-10. [Persyaratan host](feasibility/CPANEL_COMPATIBILITY.md#mandatory-hosting-requirements-dan-checklist-verifikasi) · [Gerbang backend](feasibility/BACKEND_PRODUCTION_READINESS.md#p0--gerbang-rilis)

**Dampak dan penyelesaian.** Kesiapan rilis masih menunggu bukti B4–B5. Keberhasilan staging backend saja belum membuktikan kesiapan paket gabungan. Bukti meliputi migrasi bersih/upgrade dan operasi domain di engine target, cache dan audit lockfile kandidat, build berulang, batas tree/paket, smoke HTTPS, aktivasi dan restore artefak/data.

### KD-10 — Kebijakan data, storage dan delivery

**Terbuka · Sesuai slice · B7 · Sisa OD-08 dan bagian layanan OD-07**

Pemilik proses/data dan IT Security bersama Operations menentukan tipe/ukuran file, kuota, pemeriksaan file, izin dan retensi, audit, histori, alert dan kapasitas. Tetapkan kebutuhan scheduler/queue, delivery realtime/Pusher atau polling berdasarkan alur pilot dan latensi yang disepakati. KD-09 memegang kebijakan recovery target. [Kebutuhan operasi](feasibility/BACKEND_PRODUCTION_READINESS.md#p1--operasi-dan-penyimpanan) · [Perbaikan ditunda](ARCHITECTURE_BASELINE.md#7-perbaikan-ditunda)

**Dampak dan penyelesaian.** Penyimpanan nyata, cleanup dan delivery pada slice terkait menunggu kebijakan yang diterima dan bukti kapasitas/izin/retensi pada lingkungan target.

### KD-11 — Profil Cloud dan workflow agent

**Terbuka · P0 jika pilot Cloud dipilih · B6**

Penanggung jawab environment dan pemilik repo memilih akses checkout, profil setup/preview, serta workflow yang benar-benar memerlukan skill atau MCP. Buktikan dari task baru, termasuk build Linux dan discovery repo; verifikasi preview terintegrasi bila diperlukan. [Setup minimum dan penerimaan pilot](feasibility/CLOUD_ENVIRONMENT.md#setup-minimum-dan-penerimaan-pilot)

**Dampak dan penyelesaian.** Pengembangan dan integrasi Cloud yang bergantung padanya menunggu hasil uji Fase 06, termasuk verifikasi skill/MCP pada workflow terpilih.

## Keputusan modul

| ID dan status | Keputusan dan approver | Dampak dan syarat penyelesaian |
|---|---|---|
| **KD-12** · Terbuka sesuai slice · B7 · OD-09 | Pemilik proses Portal/Helpdesk dan pemilik layanan menetapkan katalog Home, status aktivasi vs visibilitas, handoff/reopen tiket, histori chat setelah alih tugas, audiens event dan opsi delivery. Pilihan retensi atau layanan mengikuti KD-10. [Blueprint Main App][main-app] | Aktivasi perilaku terkait menunggu ruang lingkup yang sah, aturan akses dan tes penerima/lifecycle pada skenario yang dipilih. |
| **KD-13** · Terbuka sesuai slice · B7 · OD-10 | Pemilik proses Design menetapkan kategori–kuadran–SLA–jatah revisi, kategori tanpa mapping, kalender/libur, kapasitas, reassign dan cakupan pekerjaan eksternal/Big Project. [Blueprint Design][notes-design] · [Receipt lokal][legacy-receipt] | Konfigurasi produksi, estimasi, ACC dan penerimaan parameter Design menunggu aturan resmi dan verifikasi dengan kalender/kategori yang disetujui. Mesin development memiliki konfigurasi sintetis. Tetapkan apakah target manual wajib jatuh pada hari kerja atau cukup layak menurut hasil perencanaan. Pilihan ini menentukan validasi API dan date picker; buktikan libur, target mustahil dan penolakan untuk konfigurasi yang disetujui. |
| **KD-14** · Terbuka sesuai slice · B7 · OD-11 | Pemilik proses Foto/Video menetapkan PIC, delegasi, agenda, keputusan kuota dan periode, serta distribusi file/publikasi. [Blueprint Produksi][notes-av] | Aktivasi tahap, kuota atau distribusi yang bergantung padanya menunggu persetujuan pemilik dan contoh penerimaan pada alur pilot. |
| **KD-15** · Terbuka sesuai slice · B7 · OD-12 | Pemilik proses Creative Space dan pemilik data HRD menetapkan sumber jabatan/availability, cakupan showcase, formula/rubrik, presensi, histori, PDF dan bukti ODCS. [Blueprint Creative Space][notes-creative] · [Receipt lokal][legacy-receipt] | Penilaian, publikasi dan penerimaan bukti nyata menunggu rumus dan data berizin yang diverifikasi. Receipt membuktikan rubrik dan presensi sintetis pada batas development. |
| **KD-16** · Terbuka sesuai slice · B7 · OD-13 | Pemilik proses dan data Retail menetapkan kode cabang, kasus ambigu, otoritas pencatatan ACC, audiens event, periode pembanding dan ambang performa. [Blueprint Retail][notes-retail] · [Receipt lokal][legacy-receipt] | Master cabang, histori, laporan dan event menunggu keputusan data serta uji penerimaan hasil dan izin. |
| **KD-17** · Terbuka sesuai slice · B7 · OD-14 | Pemilik proses/data Form bersama IT Security memutuskan apakah Form publik masuk pilot, peran dan transfer owner, tipe/logika yang aktif, abuse controls, masa berlaku/revokasi link edit, PII/retensi/CSV serta upload/notifikasi. [Blueprint Form][notes-form] | Aktivasi publish, respons publik dan pengelolaan data menunggu persetujuan perilaku, bukti isolasi versi/izin ekspor dan validasi kebijakan yang berlaku. |

Scope konsep rehearsal Design yang disepakati pada 2 Desember 2026 dicatat pada [Rehearsal Design](knowledge/odcs-design-eksekusi-dan-revisi.md#rehearsal-design-yang-disepakati). Ketentuan itu mencakup batas antar-kuadran dan cakupan keputusan percepatan dalam rehearsal. Cohort hidup, takeover, klasifikasi kategori dan rollout tetap mengikuti KD-02/KD-13. Perbedaan titik kembali revisi Video antara diagram dan tabel SOP tercatat pada [alur Video](knowledge/odcs-video-foto.md#video--versi-brief-sampai-publikasi) untuk review KD-14.

## Rekonsiliasi antrean legacy

`OD-01` membahas pilihan worktree terhadap snapshot pra-reset. Simpan sebagai konteks checkpoint karena repo organisasi dan snapshot yang dipakai sekarang sudah terpetakan. `OD-16` membahas otorisasi worker/dispatcher untuk paket kerja legacy tertentu. Simpan sebagai histori dari penugasan itu. Adopsi Cloud atau workflow agent yang benar-benar diperlukan mengikuti KD-11. `OD-02` sampai `OD-15` terhubung ke entri di atas untuk kebijakan yang masih relevan. Receipt terbaru memperbarui klaim implementasi lokal pada sejumlah bagian, dengan kewenangan produksi tetap mengikuti persetujuan dan bukti pada setiap entri. [Antrean historis][legacy-od] · [Receipt `M1-ACCEPT`][legacy-receipt]

[legacy-od]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/docs/planning/backend/BACKEND_OPEN_DECISIONS.md
[legacy-receipt]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/docs/planning/backend/BACKEND_EXECUTION_PROGRESS.md#audit-penerimaan-lokal-m1-accept
[prd-pilot]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#migrasi-dan-penerimaan
[notes-auth]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Fondasi%20Portal/Autentikasi%20dan%20Sesi.md
[notes-onboarding]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Fondasi%20Portal/Onboarding%20dan%20Persetujuan%20Creative.md
[notes-data]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Teknis%20dan%20Pengujian/Pemetaan%20Database%20Lama%20Creative%20Universe.md
[main-app]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Main%20App
[notes-design]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Design/Alur%20Design%20ODCS.md
[notes-av]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Produksi%20Video%20dan%20Foto
[notes-creative]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Creative%20Space
[notes-retail]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Retail%20Store
[notes-form]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Form
