# Creative Universe — Knowledge Migration Plan

**Fase 04 · Pemetaan dan disposition · 14 Desember 2026**

Konsolidasi mencakup arah proyek, aturan produk, keputusan lintas sistem, rujukan implementasi, dan bukti penerimaan. Peta ini memakai [Knowledge Audit](KNOWLEDGE_AUDIT.md) sebagai titik awal dan memilih sumber yang diperlukan untuk penerimaan Fase 04. [Architecture Baseline v1.0](ARCHITECTURE_BASELINE.md) menetapkan batas kerja dan [Open Decisions](OPEN_DECISIONS.md) memuat keputusan yang masih aktif. Konsolidasi 04.3 memetakan materi dan mempertahankan status setiap klaim. Promosi aturan bisnis memerlukan review substansi dan bukti persetujuan. Koreksi substantif menjadikan catatan domain sebagai rujukan kerja mandiri untuk kebutuhan, state, izin dan desain pengujian yang dapat diterbitkan. Pin legacy mendukung provenance dan review histori.

## Cakupan dan sumber acuan

| Domain | Materi dalam cakupan dan sumber | Tanggung jawab substansi |
|---|---|---|
| [Arah proyek, produk dan pilot](knowledge/arah-produk-dan-pilot.md) | [Master Plan](MASTER_PLAN.md) dan [Architecture Baseline](ARCHITECTURE_BASELINE.md) untuk mandat dan batas proyek. [PRD terpin][prd] untuk visi, kebutuhan lintas modul dan kriteria yang diajukan. Rekam pilihan pilot, UAT dan status pengesahan melalui [KD-02](OPEN_DECISIONS.md#kd-02--cakupan-pilot-dan-uat). | Project Owner mengesahkan arah, fase dan cakupan rilis. Pemilik proses menyetujui aturan serta kriteria penerimaan di domain masing-masing. |
| [Fondasi Portal, identitas dan akses](knowledge/portal-login-onboarding-home.md) | [Fondasi Portal][portal-notes] dan [Peran dan Hak Akses][notes-access] untuk blueprint login, onboarding, akun dan izin. Cocokkan dengan [App Router][ui-routes], [onboarding UI][ui-onboarding], [route Laravel][be-routes], [layanan akses akun][be-access], [adapter Doran][be-doran], [migrasi identitas][be-identity], [tes onboarding][be-onboarding], dan [tes sesi][be-session]. Gunakan [laporan PoC](feasibility/FRONTEND_BACKEND_INTEGRATION.md#bukti-poc-terisolasi) untuk bukti integrasi lokal. | Pemilik proses dan IT Security untuk kebijakan akun dan akses. Pemilik Doran dan pemilik katalog untuk kontrak dan data resmi. Frontend/backend merawat bukti implementasi masing-masing. |
| [Main App](knowledge/main-app.md) | [Main App][main-app] untuk Home, preferences, dashboard, Messages, Notifications dan Support. Cocokkan [navigasi prototipe][ui-navigation], [Home aktual][ui-home-source], [akses Messages][be-messages], [route][be-routes] dan [feature tests][be-tests]. | Pemilik proses Portal/Helpdesk untuk workflow. Frontend untuk layar dan backend untuk semantik API, akses dan event. |
| [ODCS Design](knowledge/odcs-design-draft-submit-acc.md) | [Alur Design][notes-design] dan [wireframe][wireframe] untuk blueprint draft → submit → ACC. Cocokkan [route][be-routes], [akses Design][be-design-access], [migrasi Design][be-design-schema], [tes permintaan][be-design-test], [tes eksekusi][be-design-execution] dan [receipt lokal][receipt]. [App Router terpin][ui-routes] belum memuat rute Design. | Pemilik proses Design mengesahkan kategori, kalender, SLA, revisi dan wewenang ACC. Backend merawat kontrak dan bukti, frontend mereview state dan konsumsi API. |
| [ODCS Video dan Foto](knowledge/odcs-video-foto.md) | [Blueprint Produksi][notes-av], [route][be-routes] dan [feature tests][be-tests], khususnya `FixtureVideoTest.php` dan `FixturePhotoTest.php`, untuk penugasan, agenda, review, kuota dan hasil. | Pemilik proses produksi dan PIC aktual menyetujui penugasan, kuota serta distribusi. Backend/frontend merawat implementasi. |
| [Creative Space](knowledge/creative-space.md) | [Blueprint Creative Space][notes-creative] dan `FixtureAssessmentTest.php` pada [feature tests][be-tests]. Cakupan direktori/showcase, Assessment, report dan bukti dari ODCS. | Pemilik proses Creative dan pemilik data HRD menyetujui akses, rubrik, formula, presensi dan penerimaan bukti. |
| [Retail Store](knowledge/retail-store.md) | [Blueprint Retail][notes-retail], [route Retail][be-retail] dan `FixtureRetailTest.php` pada [feature tests][be-tests] untuk pembukaan, Branding, KV, vendor dan laporan. | Pemilik proses dan data Retail untuk master cabang, wewenang ACC dan pembanding performa. |
| [Form](knowledge/form.md) | [Blueprint Form][notes-form], [route Form fixture][be-form] dan `FixtureFormTest.php` pada [feature tests][be-tests] untuk penerbitan, versi, respons, akses publik dan ekspor. Periksa [registrasi route][be-routes] sebelum mengatribusikan perilaku fixture ke Portal. | Pemilik data/proses Form dan IT Security untuk publikasi, akses, privasi dan retensi. |
| UX, design system dan prototipe | [Project Context][ui-context], [Component Registry][ui-registry], [standar UI][ui-system], [keputusan desain][ui-decisions] dan [source UI][ui-routes] menjelaskan mandat, standar dan implementasi frontend. [Component Notes][ui-drafts] memberi konteks draft. | Pemilik frontend/desain merawat standar dan kode. Project Owner mereview dampak pada alur dan URL produk. |
| [Kontrak, skema dan data legacy](knowledge/kontrak-dan-data-legacy.md) | [Route][be-routes], [tes][be-tests] dan [migrasi][be-migrations] untuk perilaku pada SHA. [Katalog skema][notes-schema], [pemetaan data lama][notes-data] dan snapshot skema Laravel awal berakses terbatas membantu menilai asal data, clean start, arsip atau impor. | Backend merawat kontrak dan skema teknis. Frontend mereview kontrak konsumen. Pemilik data memutuskan pemakaian, rekonsiliasi dan pengecualian data. |
| Arsitektur, hosting dan rilis | [Baseline yang disetujui](ARCHITECTURE_BASELINE.md), [konfigurasi Next][ui-config], [bootstrap Laravel][be-bootstrap] dan laporan feasibility. Runbook dan bukti penerimaan rilis nantinya di `docs`. Skrip, konfigurasi dan manifest deployment dimiliki `production`, dengan orkestrasi pipeline eksternal. | Pemilik frontend/backend untuk input dan smoke teknis. Penanggung jawab rilis dan pemilik host untuk target, perakitan, aktivasi dan restore. Project Owner memegang penerimaan produk. |
| Workflow, governance dan portabilitas agent | [Instruksi frontend][ui-agents], README dan konfigurasi repo pemilik untuk development. [Cloud Environment](feasibility/CLOUD_ENVIRONMENT.md), [Knowledge Architecture](feasibility/KNOWLEDGE_ARCHITECTURE.md), [FigToCode][figtocode] dan [Hermes Profile Registry][hermes] memberi usulan dan konteks sesuai revisi. | Maintainer `docs` merawat navigasi, peta dan register. Pemilik repo merawat panduan serta resep lokal. Penanggung jawab environment memverifikasi lintas platform pada Fase 06. |

Artefak dalam cakupan berupa dokumen, referensi source dan test, serta bukti terbit yang relevan dengan klaim di atas. Dump atau data pribadi, kredensial, file terenkripsi, Figma/lampiran yang belum ditelaah, serta generated files berada di luar pemetaan awal. Tautkan bukti privat yang diizinkan bila sebuah klaim membutuhkannya. Pelaksanaan migrasi data, perubahan kode/konfigurasi, setup Cloud, perakitan rilis dan pengarsipan legacy mengikuti lingkup serta fase pemiliknya. [Batas audit](KNOWLEDGE_AUDIT.md#11-audit-coverage-dan-limitations)

## Source of truth per jenis klaim

| Jenis klaim | Sumber otoritatif dan syarat penggunaan |
|---|---|
| Arah, arsitektur dan pembagian repo | Master Plan mengatur komitmen dan status fase. Architecture Baseline mengatur rincian arsitektur serta cakupan blocker. Keputusan pengganti memerlukan catatan persetujuan di `docs`. |
| Kebutuhan, izin bisnis dan parameter operasional | Satu halaman domain di `docs` untuk aturan yang disahkan oleh pemilik proses/data, dengan ID kebutuhan, tanggal/revisi, pin dan bukti persetujuan. Catatan domain menampung usulan yang direkonsiliasi dengan PRD/Guidebook dan menautkan provenance. Gunakan register untuk klaim yang masih perlu diputuskan. |
| UI yang disetujui dan UI aktual | Project Context serta decision record berstatus disetujui untuk mandat atau standar frontend. App Router, source, config dan hasil uji terpin untuk perilaku aktual pada revisi tersebut. URL produk lintas sistem memerlukan persetujuan produk bersama frontend/backend. |
| Kontrak, akses runtime dan skema | Kontrak yang diterima dan dipelihara `backend` berwenang atas antarmuka yang disepakati. Sampai tersedia, route, middleware, controller, layanan akses, migrations dan test terpin menunjukkan perilaku snapshot dalam cakupan fixture/development masing-masing. Frontend memegang tipe konsumen. Doran dan pemilik katalog memegang kontrak serta data referensi resmi. |
| Penerimaan dan kondisi lingkungan | Gunakan bukti yang cocok dengan klaim. Wireframe menunjukkan usulan UX, fixture menunjukkan skenario sintetis, receipt menunjukkan penerimaan lokal, PoC menunjukkan kelayakan terisolasi. Status staging/produksi memerlukan verifikasi aktual, manifest dan record penerimaan di `docs` yang merujuk revisi, lingkungan, waktu dan approver. |
| Panduan teknis dan histori | Setup, kontrak, workflow lokal dan detail pengujian dirawat di repo yang menjalankannya. Git, audit dan receipt terpin berwenang atas kronologi atau hasil pada waktu yang dicatat. `docs` menautkan sumber teknis serta menyimpan konteks lintas sistem. |

## Provenance dan akses sumber

Pada 14 Desember 2026, pemeriksaan Git mencocokkan `origin` lokal dengan GitHub dan membandingkan HEAD dengan `refs/heads/main` yang diiklankan remote. Pengambilan Git dari repositori sementara berhasil untuk 12 commit terpin. Tree remote cocok dengan tree lokal, path permalink ditemukan pada commit yang dituju, dan sampel file pada pin yang memiliki tautan file dapat dibaca dari remote. Pembuktian akses berlaku untuk kredensial pemeriksaan. Gunakan permalink SHA sebagai bukti dan checkout lokal untuk navigasi kerja. Salinan lokal dengan remote dan SHA yang sama dapat dibaca melalui `git show <SHA>:<path>` untuk file, atau `git ls-tree <SHA> -- <path>` untuk direktori.

| Repository dan snapshot | Path terpilih, hubungan dan perlakuan awal | Akses |
|---|---|---|
| [`Creative-Universe-App/docs@64aba4d4821554b5e89964cc6575d185ecb3905c`][docs-pin] | `MASTER_PLAN.md`, `ARCHITECTURE_BASELINE.md`, `KNOWLEDGE_AUDIT.md` dan `feasibility/` ada pada snapshot sebelum pembaruan 04.1. Gunakan [baseline yang berlaku](ARCHITECTURE_BASELINE.md) untuk status persetujuan. | `main` jarak jauh cocok. Path tersedia. |
| [`Creative-Universe-App/frontend@c8254a431e1d0ae5466b367ac9b3993cb30cdbc4`][frontend-pin] | `AGENTS.md`, `docs/PROJECT_CONTEXT.md`, `docs/system/`, `docs/features/`, `docs/decisions/`, `component-notes/`, `src/app/`, `src/components/Home/Home.tsx`, `next.config.ts`. Tautkan dokumen dan source aktif sesuai jenis klaim. | `main` jarak jauh cocok. Path tersedia. |
| [`Creative-Universe-App/backend@138ab9eb030a872b414cf22fce128c2196834b97`][backend-pin] | `README.md`, `bootstrap/app.php`, `routes/`, `app/Services/`, `database/migrations/` dan `tests/Feature/`. Tree setara dengan subtree `backend/` dari checkpoint `creative-universe-app`. Gunakan repo aktif untuk perilaku source dan receipt legacy untuk riwayat uji. | `main` jarak jauh cocok. Path tersedia. |
| [`Creative-Universe-App/production`][production-remote] | Remote merespons dan tidak mengiklankan ref. Lokal `main` belum memiliki commit atau path terlacak. Catat gap manifest dan bukti deployment. | Remote Git dapat dijangkau. Belum ada SHA atau path untuk dipin. |
| [`anjskurniawan/project-notes@45a4c75e7d2504975b339b231a325783196f50b0`][notes-pin] | `Creative Universe/` merupakan snapshot perbandingan blueprint, skema dan deployment. Gunakan [PRD `011b0c728b13b98bea858f3bf149eafaf258fc7b`][prd] untuk kebutuhan yang ditinjau, [Guidebook `ff29bb1d8f90cd954bc4d67c79c2c7d585333560`][m1-guide] untuk konteks receipt, dan [merge `358bfe8b4e2da45976dd81649c56fb706dcdc488`][guide-merge] untuk provenance penggabungan. [FigToCode][figtocode] dan [Hermes][hermes] berstatus historis. | `main` jarak jauh cocok. Tiga revisi tambahan ada dalam leluhur `main`. |
| [`anjskurniawan/creative-universe-guidebook@4a4ea09d1107e49d1cbc495714c9dcfe67d59840`][guide-pin] | `Fondasi Portal/Peran dan Hak Akses.md` dan struktur domain tanpa prefiks `Creative Universe/`. Gunakan sebagai pembanding versi dan riwayat. Pin penerimaan backend diambil dari `project-notes`. | `main` jarak jauh cocok. [Path pembanding][guide-access] tersedia. |
| [`anjskurniawan/creative-universe-app@1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca`][legacy-app-pin] | [Wireframe route tree][wireframe] adalah usulan UX. [Antrean OD legacy][legacy-decisions] memberi ID historis. [Tracker][receipt] memuat receipt `M1-ACCEPT` untuk SQLite/lokal. `backend/` adalah salinan tree yang kini dipelihara di `backend`. | `main` jarak jauh cocok. Path tersedia. |
| [`anjskurniawan/Creative-Universe@6d18fc0c3a61e844755a4b5e15c03002f1323a82`][monorepo-pin] | [Restrukturisasi frontend][monorepo-ui], [arsitektur lama][monorepo-architecture], [deploy lokal/cPanel][monorepo-deploy] dan `AGENTS.md`. Rujukan historis untuk evolusi komponen, routing, operasi dan praktik agent. | `main` jarak jauh cocok. Path tersedia. |
| [`anjskurniawan/creativeuniverse-platform@e1e4fbace53f03cdd7d67c9325fd5acd55772ccb`][platform-pin] | [Pemisahan stack][platform-architecture], [target cPanel][platform-deploy], dan [commit/push lama][platform-workflow]. Pertahankan sebagai riwayat pilihan; kontrak aktif mengikuti baseline dan repo organisasi. | `main` jarak jauh cocok. Path tersedia. |
| Aplikasi Laravel awal · akses privat | Skema awal ditahan di sumber. Rujukan dan disposition per path tersedia dalam bahan review lokal berizin untuk KD-08. | Pembaca membutuhkan akses yang disetujui pemilik sumber. |

Enam laporan dalam [tree feasibility][feasibility-pin] menjadi sumber bukti per konteks. [Static Export](feasibility/FRONTEND_STATIC_EXPORT.md) dan [Integrasi](feasibility/FRONTEND_BACKEND_INTEGRATION.md) mencatat percobaan lokal. [Backend Readiness](feasibility/BACKEND_PRODUCTION_READINESS.md) membedakan bukti SQLite dan gerbang MySQL/rilis. [cPanel](feasibility/CPANEL_COMPATIBILITY.md) mencatat syarat target. [Cloud](feasibility/CLOUD_ENVIRONMENT.md) mencatat batas portabilitas. [Knowledge Architecture](feasibility/KNOWLEDGE_ARCHITECTURE.md) memberi skenario review Fase 04. Status blocker mengikuti baseline v1.0 yang telah disetujui.

### Akses dan pemilik yang masih perlu dikonfirmasi

| Materi yang tertahan | Penanggung jawab dan syarat lanjut |
|---|---|
| Promosi klaim yang membutuhkan pemilik domain atau maintainer repo yang belum ditunjuk | [Project Context yang disetujui][ui-context] menamai Anjas Kurniawan sebagai Project Owner. Nama yang sama tercatat sebagai penulis commit di ketiga repo aktif yang berisi dokumen/kode. Penugasan approver bisnis, provider, operasi dan teknis per domain perlu konfirmasi terpisah. Project Owner bersama pemilik repo menangani [KD-01](OPEN_DECISIONS.md#kd-01--penanggung-jawab-review) dengan mencatat orang atau tim yang sudah menjalankan tanggung jawabnya. Maintainer `docs` meminta review substansi melalui alur kerja yang ada. |
| Promosi dan penerimaan materi oleh pembaca dengan kredensial lain | Maintainer `docs` mengonfirmasi akses pin untuk reviewer sebelum promosi. Uji ulang jalur yang dipakai pembaca berwenang dari checkout baru pada 04.4. Jika akses gagal, pemilik sumber memulihkan akses baca atau menyediakan rujukan terpin dengan akses setara yang diizinkan. Hanya materi terkait yang menunggu. |
| Integrasi Doran resmi, skema/data target dan bukti operasi | Pemilik Doran, pemilik data, penanggung jawab rilis, dan pemilik host memberi kontrak atau bukti yang diizinkan serta memvalidasinya pada jalur terkait. Dokumentasikan gap sampai bukti tersedia. [Blocker B3–B7](ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi) |

## Konflik, duplikasi dan materi historis

| Temuan dari audit/feasibility | Perlakuan dan status |
|---|---|
| Guidebook dan `project-notes` memiliki salinan identik, versi berbeda, serta materi baru. [Perbandingan audit](KNOWLEDGE_AUDIT.md#6-information-conflicts-dan-redundancies) · [Versi akses Guidebook][guide-access] · [Versi akses project-notes][notes-access] | Pakai satu rujukan untuk blob identik dan simpan pasangan pada inventaris. Pertahankan kedua versi yang berbeda untuk review per klaim. PRD dan pemicu notifikasi lintas modul tetap usulan, sementara izin, lifecycle, URL dan data ditelusuri ke keputusan dan evidence di bawah. |
| Guidebook mencantumkan Admin, Manajer dan SPV pada peninjauan semua pengajuan Creative. `project-notes` menetapkan peninjauan rutin oleh Manajer/SPV Design dengan wewenang sistem Admin. [Guidebook][guide-access] · [project-notes][notes-access] | Tentukan pembagian review rutin, penanganan pengecualian dan hak putus per aksi bersama pemilik proses. Cocokkan hasil dengan backend. [KD-04](OPEN_DECISIONS.md#kd-04--matriks-otorisasi-dan-hierarki) |
| Tree backend duplikat dan tracker memuat penerimaan serta status lama. [Snapshot backend][backend-pin] · [Receipt][receipt] | Tree keduanya `ddf01f09b015ddd5832bd0d9f7618cc6dafeeed8`. Tautkan `backend` untuk implementasi dan receipt `M1-ACCEPT` untuk hasil lokal. Baris `IN PROGRESS` tetap dapat dilacak pada checkpoint historisnya. |
| Sumber berbeda untuk batas repo, registrasi API dan endpoint health. [Project Context][ui-context] · [README backend][be-readme] · [Route Portal][be-routes] · [Arsitektur lama][monorepo-architecture] | Master Plan memegang pembagian repo. Registrasi Laravel dan bootstrap menunjukkan `/api/portal` di jalur development dan `/up` sebagai health. Health `/api/v1/health` tetap historis. Panduan aktif dan registrasi Laravel tersedia pada [README backend](../backend/README.md#pintu-masuk-api-dan-tes). |
| Wireframe menempatkan tamu di `/` dan akun aktif di `/home`. Prototipe memakai `/` untuk Home dan `/login` untuk simulasi. Catatan Home memuat layout **4:8** dan **5:7**, sedangkan source terpin memakai **5:7**. [Wireframe][wireframe] · [Navigasi prototipe][ui-navigation] · [Catatan Home][ui-home] · [Source Home][ui-home-source] | Pertahankan **4:8** sebagai jejak desain. Gunakan **5:7** untuk klaim snapshot UI. URL produk, detail runtime dan kontrak antar repo tetap pada [KD-07](OPEN_DECISIONS.md#kd-07--url-produk-dan-kontrak-uiapi). Persona preview tetap bukti presentasi. Matriks izin mengikuti [KD-04](OPEN_DECISIONS.md#kd-04--matriks-otorisasi-dan-hierarki). |
| Static export dan rewrite pada salinan eksperimen, asumsi cPanel legacy, serta rekomendasi pipeline yang berbeda. [Static Export](feasibility/FRONTEND_STATIC_EXPORT.md) · [Integrasi](feasibility/FRONTEND_BACKEND_INTEGRATION.md) · [Cross-validation baseline](ARCHITECTURE_BASELINE.md#cross-validation-keputusan) | Rujuk bukti lokal per lingkungan. Rilis unified dan pipeline eksternal mengikuti keputusan disetujui. Gerbang B2, B4 dan B5 menentukan bukti dari checkout aktif, engine, host dan artefak kandidat. |
| Restrukturisasi lama, skema awal, profil Hermes, workflow FigToCode, agent lama dan commit/push otomatis | Pertahankan sumber historis di repo asal. Gunakan sebagai jejak evolusi atau bahan pilihan bila kebutuhan kembali muncul. Evaluasi workflow yang diperlukan pada Fase 05/06 dan kandidat data pada [KD-08](OPEN_DECISIONS.md#kd-08--data-legacy). |

## Disposition legacy

Disposition berlaku pada kelompok path di pin pada [tabel provenance](#provenance-dan-akses-sumber). Cakupan dan disposition aman berikut disimpan di repo ini agar checkout bersih membawa konteks review. Akses sumber terbatas mengikuti izin pemilik materi.

| Sumber | Materi dalam cakupan dan disposition |
|---|---|
| project-notes | Markdown produk pada tree terpin, termasuk PRD, blueprint, tampilan, katalog skema dan rencana pengujian, dirujuk oleh catatan domain. Dokumen kerja dalam Draft memberi histori. FigToCode dan profil Hermes memberi histori workflow untuk evaluasi Fase 06. Pin PRD, pin konteks receipt dan merge dipertahankan sesuai jenis klaim. |
| Guidebook | Dari 165 pasangan path, 40 blob identik memakai project-notes sebagai rujukan tunggal. Pada 125 pasangan dengan blob berbeda, project-notes dirujuk untuk usulan saat ini dan Guidebook tetap tersedia sebagai pembanding historis. Project-notes mempunyai 17 Markdown tambahan, termasuk PRD dan pemicu notifikasi lintas modul. Kesetaraan diklaim hanya untuk blob identik. Perbedaan materi berdampak mengikuti register, termasuk wewenang reviewer pada KD-04. |
| creative-universe-app | Route tree dan wireframe tetap rancangan UX. Tracker, registry, catatan handover, dan receipt tetap kronologi serta bukti lokal. Keputusan aktif OD-02–15 dirujuk dari entri KD terkait. OD-01 dan OD-16 tetap histori. Tree backend yang identik dirujuk melalui repo aktif. |
| Creative-Universe | Catatan restrukturisasi, ownership, API, storage, deployment serta instruksi kerja lama tetap histori. Health lama dan petunjuk operasi lama digantikan oleh sumber aktif untuk tugas sekarang. |
| creativeuniverse-platform | Catatan pemisahan stack, kontrak lama, cPanel dan workflow commit/push tetap histori. Arsitektur dan batas rilis aktif mengikuti baseline. |
| Aplikasi Laravel awal · privat | Riwayat skema awal dipertahankan pada sumber berizin untuk analisis KD-08. Data pemetaan rinci dan provenance privat ditahan dari output public. |

Sumber legacy dipertahankan di tempat. Peta ini meliputi dokumen, referensi source/test dan bukti yang terpilih pada cakupan di atas. File data mentah, rahasia, lampiran belum ditelaah dan generated files mengikuti [batas audit](KNOWLEDGE_AUDIT.md#11-audit-coverage-dan-limitations). Validasi penggunaan data dan keputusan pengarsipan mengikuti Fase 08.

### Cakupan migrasi substantif per keluarga sumber

Perbandingan tree Markdown terpin menghasilkan 182 path logis project-notes dan Guidebook setelah prefiks disetarakan. Kolom angka masing-masing menunjukkan pasangan identik, pasangan dengan blob berbeda, dan tambahan project-notes. Blob berbeda tetap dipertahankan pada pin asal untuk verifikasi histori. Status usulan, keputusan UX, konflik dan bukti teknis dibawa sesuai jenis klaim.

| Keluarga | Identik / Berbeda / Tambahan | Tujuan kerja dan disposition |
|---|---:|---|
| Root produk, PRD, konsep rehearsal, README | 1 / 1 / 2 | Tujuan, role, ketergantungan, urutan UAT dan kriteria lintas modul dibawa ke [arah produk](knowledge/arah-produk-dan-pilot.md). Scope konsep yang disepakati, aturan antrean dan metrik rehearsal dibawa ke [Design](knowledge/odcs-design-eksekusi-dan-revisi.md#rehearsal-design-yang-disepakati). README lama dan jalur pembacaan lama menjadi histori. |
| Fondasi Portal | 1 / 6 / 0 | Form/status, grant, profil, lifecycle, rotasi, anomali sesi dan penolakan dalam [alur onboarding](knowledge/portal-login-onboarding-home.md) dan [lifecycle akun](knowledge/portal-akses-dan-lifecycle-akun.md). Perbedaan reviewer rutin tetap pada KD-04. Kontrak provider berizin tetap terbatas. |
| Main App | 0 / 8 / 1 | Home/dashboard, Settings, kondisi kosong/gagal, otorisasi, komunikasi, audience event dan dukungan berada di [Main App](knowledge/main-app.md) dan [komunikasi](knowledge/main-app-komunikasi-dan-dukungan.md). Demo, terminal, dan polling lama dipertahankan sebagai histori profil masing-masing. |
| ODCS root | 0 / 1 / 0 | New Request bercabang ke [Design](knowledge/odcs-design-draft-submit-acc.md) dan [Video/Foto](knowledge/odcs-video-foto.md), lalu histori pekerjaan menjadi [bukti Assessment](knowledge/creative-space.md#bukti-odcs-akses-rapor-dan-penerimaan). |
| ODCS Design | 4 / 16 / 0 | Draft, brief, kategori, kandidat, deadline dan versi pada [pengajuan](knowledge/odcs-design-draft-submit-acc.md). Kapasitas, urutan, timer, review, pengecualian, output, revisi, special work, histori dan handoff pada [eksekusi](knowledge/odcs-design-eksekusi-dan-revisi.md). Nilai katalog/SOP resmi tertahan. |
| ODCS Video dan Foto | 0 / 6 / 2 | Penugasan, state, dua ACC, versi, agenda, kuota simbolik, revisi, penyimpanan dan handoff di [Video/Foto](knowledge/odcs-video-foto.md). Label lama dan konflik alur revisi dicatat. Kuota, akun, lead time dan lokasi file nyata tertahan. |
| Creative Space | 0 / 4 / 1 | Cakupan direktori, periode parsial, rubrik simbolik, hitungan bukti, batch, versi rapor, PDF, role dan histori di [Creative Space](knowledge/creative-space.md). Bobot dan presensi terbatas. |
| Retail Store | 0 / 5 / 0 | Identifikasi cabang, agenda/tahap, KV/vendor/CC, rekonsiliasi status, rumus progres/performa dan kasus gagal di [Retail Store](knowledge/retail-store.md). Katalog cabang/vendor dan transaksi nyata terbatas. |
| Form | 0 / 4 / 0 | Tipe, validasi dan logika, preview dan publish, retry/versi basi, edit, retensi, izin respons dan CSV di [Form](knowledge/form.md). Nilai jawaban atau kontak nyata dikecualikan. |
| Skema dan ERD | 12 / 41 / 9 | Invariant skema, versi, relasi dan mapping dijelaskan di [kontrak dan data](knowledge/kontrak-dan-data-legacy.md), dengan detail migration aktif di backend. Definisi historis per tabel tetap verifikasi histori. Dump dan provenance skema privat tertahan. |
| Tampilan | 15 / 28 / 0 | Alur, status layar, perbedaan rute, dan izin yang memengaruhi produk dibawa ke Fondasi/Main App/Design. Tampilan aktif tetap di [frontend][ui-system], feature notes dan keputusan repo pemilik. Asset, inventaris alat dan dashboard lama tetap histori, termasuk rancangan yang belum terverifikasi. |
| Teknis dan Pengujian | 0 / 4 / 2 | Kriteria perilaku dan edge case pada catatan domain serta [UAT lintas modul](knowledge/arah-produk-dan-pilot.md#handoff-pengujian-lintas-modul). Hosting aktif memakai [baseline](ARCHITECTURE_BASELINE.md) dan [gerbang cPanel](feasibility/CPANEL_COMPATIBILITY.md). Hasil terminal/probe lama tetap bukti historis dan data uji nyata tertahan. |
| Draft eksplorasi | 7 / 1 / 0 | Keputusan yang muncul kembali pada blueprint/current owner doc ditelusuri di note terkait. Pertanyaan yang belum selesai mengikuti register. Eksplorasi tampilan dan alternatif lama disimpan di sumber sebagai histori. |

Untuk empat repo legacy lainnya, disposition tetap mengikuti tabel sebelumnya. Route tree, receipt, spec teknis dan riwayat lama mendukung penelusuran histori. Implementasi yang pernah disalin memakai repo organisasi sebagai sumber aktif. Topik arsitektur/rilis dan governance/agent tetap menggunakan baseline, feasibility dan panduan repo pemilik yang telah diterima. Catatan agent/operasi dari legacy hanya pembanding historis. Status Cloud mengikuti KD-11 dan Fase 06.

### Materi yang ditahan dari repo public

| Materi | Apa yang tersedia di docs | Penutupan dan akses |
|---|---|---|
| Kredensial, token, detail endpoint/provider internal, recovery operator, host dan lokasi penyimpanan | Kontrak konseptual, pemeriksaan akses/failure dan bukti sintetis. Rahasia maupun data mentah tidak disalin. | Pemilik provider/IT Security dan Release Owner memberi kontrak atau prosedur pada kanal berizin. KD-03, KD-06, KD-09. |
| Identitas, kontak dan presensi orang, respons Form, dump, lampiran, data vendor/cabang/transaksi dan file mentah | Struktur atribut, aturan otorisasi dan metode rekonsiliasi. Contoh memakai data buatan. | Pemilik data memberi dataset dan skema lama privat hanya bila tugas memerlukannya. KD-05, KD-08, KD-10, KD-15–17. |
| SOP internal, katalog dan mapping kategori operasional, kalender dan parameter SLA/retensi, daftar akun serta kuota produksi, tarif penilaian/presensi dan grade | State, jenis keputusan, relasi, aturan simbolik, dan contoh sintetis. Status aturan resmi tetap di register. | Pemilik domain meninjau sumber berizin sebelum memasang parameter resmi atau memberi persetujuan. KD-03, KD-10, KD-13–16. |
| Bukti privat, file terenkripsi, rancangan/lampiran yang belum ditelaah | Kategori dan alasan disposition. Tidak digunakan sebagai pembuktian atas klaim aktif. | Pemilik sumber memverifikasi isi serta scope akses bila bukti itu diperlukan. KD-01 dan gate domain terkait. |

## Urutan kerja dan dependensi

Urutan ini berlaku untuk konsolidasi pengetahuan Fase 04. Pekerjaan fitur dan QA aplikasi mengikuti [Roadmap produk](list/ROADMAP.md).

Urutan berikut memprioritaskan konsolidasi pengetahuan. Urutan pilot produk dan rilis diputuskan melalui [KD-02](OPEN_DECISIONS.md#kd-02--cakupan-pilot-dan-uat).

| Urutan | Dependensi dan hasil yang diperiksa |
|---|---|
| **04.2 · P0 · Fondasi Portal** | Mulai dari pin blueprint, prototype, backend dan PoC yang tersedia. Buat satu indeks README dan satu note Login → Onboarding → Home. Telusuri requirement → aktor/izin → layar/state → route/kontrak → data → test → tingkat penerimaan. Catat status `pending`, keterbatasan promosi sesi yang dibuktikan lewat HTTP dan gap provider/approval. |
| **04.2 · P0 · ODCS Design** | Pakai pola yang sama setelah batas identitas, izin objek dan state Portal dipetakan. Telusuri draft → submit → ACC hingga skema dan tes. Bedakan wireframe, jalur fixture dan endpoint development. Tautkan keputusan kalender/kategori resmi dan gap frontend. |
| **04.3 · P0 · Rekonsiliasi lintas modul** | Setelah pola dua irisan terbukti, review konflik izin/lifecycle, URL/kontrak dan data sebelum promosi. Terima setiap klaim dengan satu sumber yang sesuai jenisnya, pin dan persetujuan. Konsolidasikan Main App dengan fondasi akun, katalog Home, akses objek dan event sebagai dependensi. |
| **04.3 · P1 · Perluas per domain** | Lanjutkan Design dan Foto/Video sebelum memakai hasil pekerjaannya sebagai bukti Assessment. Retail dan Form dapat ditelusuri paralel setelah fondasi akses/data tersedia. Terapkan hasil [Open Decisions](OPEN_DECISIONS.md) pada aturan yang bergantung padanya. Pertahankan histori dan disposition enam repo legacy di peta. |
| **04.4 · P1 · Validasi pintu masuk** | Review dari checkout baru dan uji enam [skenario penelusuran](feasibility/KNOWLEDGE_ARCHITECTURE.md#simulasi-penggunaan). Owner repo menangani koreksi dokumentasi teknis melalui repo masing-masing. Periksa tree `production` saat tersedia dan rujuk bukti artefak ke Fase 07. |
| **04.5 · P1 · Penerimaan** | Project Owner menerima cakupan bersama pemilik substansi berdasarkan hasil review. Serahkan review/DoD ke Fase 05, Cloud/agent ke Fase 06, perakitan/deployment/restore ke Fase 07, dan validasi serta persetujuan arsip legacy ke Fase 08. |

B1 telah membuka Fase 04. Ketidakpastian review/akses ditangani pada materi terkait. B2–B7 memagari integrasi dev, provider, staging/produksi, Cloud dan slice bisnis sesuai lingkup masing-masing. Catatan domain menghubungkan usulan, implementasi dan bukti tanpa mengubah status gerbang. [Execution plan Fase 04](ARCHITECTURE_BASELINE.md#execution-plan-fase-04--knowledge-consolidation)

[docs-pin]: https://github.com/Creative-Universe-App/docs/tree/64aba4d4821554b5e89964cc6575d185ecb3905c
[feasibility-pin]: https://github.com/Creative-Universe-App/docs/tree/64aba4d4821554b5e89964cc6575d185ecb3905c/feasibility
[frontend-pin]: https://github.com/Creative-Universe-App/frontend/tree/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4
[backend-pin]: https://github.com/Creative-Universe-App/backend/tree/138ab9eb030a872b414cf22fce128c2196834b97
[production-remote]: https://github.com/Creative-Universe-App/production
[notes-pin]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe
[guide-pin]: https://github.com/anjskurniawan/creative-universe-guidebook/tree/4a4ea09d1107e49d1cbc495714c9dcfe67d59840
[legacy-app-pin]: https://github.com/anjskurniawan/creative-universe-app/tree/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca
[monorepo-pin]: https://github.com/anjskurniawan/Creative-Universe/tree/6d18fc0c3a61e844755a4b5e15c03002f1323a82
[platform-pin]: https://github.com/anjskurniawan/creativeuniverse-platform/tree/e1e4fbace53f03cdd7d67c9325fd5acd55772ccb
[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md
[m1-guide]: https://github.com/anjskurniawan/project-notes/tree/ff29bb1d8f90cd954bc4d67c79c2c7d585333560/Creative%20Universe
[guide-merge]: https://github.com/anjskurniawan/project-notes/commit/358bfe8b4e2da45976dd81649c56fb706dcdc488
[portal-notes]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Fondasi%20Portal
[notes-access]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Fondasi%20Portal/Peran%20dan%20Hak%20Akses.md
[main-app]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Main%20App
[notes-design]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Design/Alur%20Design%20ODCS.md
[notes-av]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Produksi%20Video%20dan%20Foto
[notes-creative]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Creative%20Space
[notes-retail]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Retail%20Store
[notes-form]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Form
[notes-schema]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Skema%20Database/Katalog%20Skema%20Database.md
[notes-data]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Teknis%20dan%20Pengujian/Pemetaan%20Database%20Lama%20Creative%20Universe.md
[figtocode]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Workflow/FigToCode
[hermes]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Setup%20Agent/Hermes%20Agent/00.%20Index/Profile%20Registry.md
[guide-access]: https://github.com/anjskurniawan/creative-universe-guidebook/blob/4a4ea09d1107e49d1cbc495714c9dcfe67d59840/Fondasi%20Portal/Peran%20dan%20Hak%20Akses.md
[wireframe]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/frontend-wireframes/ROUTE-TREE.md
[receipt]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/docs/planning/backend/BACKEND_EXECUTION_PROGRESS.md#audit-penerimaan-lokal-m1-accept
[legacy-decisions]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/docs/planning/backend/BACKEND_OPEN_DECISIONS.md
[monorepo-ui]: https://github.com/anjskurniawan/Creative-Universe/blob/6d18fc0c3a61e844755a4b5e15c03002f1323a82/docs/frontend/component-tree-migration.md
[monorepo-architecture]: https://github.com/anjskurniawan/Creative-Universe/blob/6d18fc0c3a61e844755a4b5e15c03002f1323a82/docs/architecture/overview.md
[monorepo-deploy]: https://github.com/anjskurniawan/Creative-Universe/blob/6d18fc0c3a61e844755a4b5e15c03002f1323a82/docs/deployment/local-and-cpanel.md
[platform-architecture]: https://github.com/anjskurniawan/creativeuniverse-platform/blob/e1e4fbace53f03cdd7d67c9325fd5acd55772ccb/docs/architecture/overview.md
[platform-deploy]: https://github.com/anjskurniawan/creativeuniverse-platform/blob/e1e4fbace53f03cdd7d67c9325fd5acd55772ccb/docs/deployment/cpanel.md
[platform-workflow]: https://github.com/anjskurniawan/creativeuniverse-platform/blob/e1e4fbace53f03cdd7d67c9325fd5acd55772ccb/docs/operations/repository-commits.md
[ui-context]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/PROJECT_CONTEXT.md
[ui-registry]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/system/COMPONENT_REGISTRY.md
[ui-system]: https://github.com/Creative-Universe-App/frontend/tree/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/system
[ui-decisions]: https://github.com/Creative-Universe-App/frontend/tree/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/decisions
[ui-drafts]: https://github.com/Creative-Universe-App/frontend/tree/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/component-notes
[ui-navigation]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/features/prototype-navigation.md
[ui-home]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/features/home-role-personalization.md
[ui-home-source]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/src/components/Home/Home.tsx
[ui-onboarding]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/features/onboarding.md
[ui-routes]: https://github.com/Creative-Universe-App/frontend/tree/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/src/app
[ui-config]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/next.config.ts
[ui-agents]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/AGENTS.md
[be-readme]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/README.md
[be-bootstrap]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/bootstrap/app.php
[be-routes]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php
[be-retail]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/retail.php
[be-form]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/fixture-forms.php
[be-access]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Portal/PortalAccountAccess.php
[be-doran]: https://github.com/Creative-Universe-App/backend/tree/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Doran
[be-messages]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Messages/PortalMessageAccess.php
[be-design-access]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Design/PortalDesignRequestAccess.php
[be-migrations]: https://github.com/Creative-Universe-App/backend/tree/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations
[be-identity]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_05_090100_create_account_identity_schema.php
[be-design-schema]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_093000_create_portal_design_requests.php
[be-tests]: https://github.com/Creative-Universe-App/backend/tree/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature
[be-onboarding]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/DevelopmentPortalOnboardingTest.php
[be-session]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/LocalPortalSessionTest.php
[be-design-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureDesignRequestTest.php
[be-design-execution]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureDesignExecutionTest.php
