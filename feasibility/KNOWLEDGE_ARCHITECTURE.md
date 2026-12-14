# Knowledge Architecture & Documentation Ownership

- **Status** · Proposal untuk review · 14 Desember 2026 (Asia/Bangkok)
- **Cakupan** · Rancangan konsolidasi Fase 04 dan masukan untuk Fase 05–08
- **Baseline** · `docs@95760fb`, `frontend@c8254a4`, `backend@138ab9e`. `production/main` lokal belum memiliki commit.

Jadikan `docs` pintu masuk pengetahuan lintas repository Creative Universe. Pusatkan kebutuhan produk yang disahkan, alasan keputusan lintas sistem, pertanyaan yang menahan pekerjaan, serta rujukan ke bukti. Pemilik frontend dan backend merawat panduan teknis, kontrak, dan bukti implementasi bersama source yang berubah. Tim rilis memiliki perakitan dan deployment di `production`. Runbook dan catatan penerimaan berada di `docs`. Pembagian ini mengikuti batas resmi proyek dan memungkinkan setiap klaim diperbarui di tempat yang bertanggung jawab atas klaim tersebut. [Master Plan](../MASTER_PLAN.md#komitmen-arsitektur-yang-disepakati)

## Baseline dan batas bukti

| Sumber | Temuan yang menentukan rancangan |
| --- | --- |
| [Master Plan](../MASTER_PLAN.md) dan [Knowledge Audit](../KNOWLEDGE_AUDIT.md) | Master Plan menetapkan empat repo permanen dan gerbang tiap fase. Audit merekam kondisi pada saat discovery, termasuk `docs` yang saat itu kosong. Untuk lokasi repo saat ini gunakan remote organisasi dan baseline laporan ini. Untuk konflik legacy mulai dari audit. |
| [Frontend Static Export](FRONTEND_STATIC_EXPORT.md) | Simulasi lokal melayani 53 URL aplikasi, termasuk 25 ID fixture, setelah pengaturan ekspor/gambar dan pemetaan HTML di salinan. Konfigurasi itu masih berupa bukti kelayakan. Penanganan URL dan namespace host target perlu bukti tersendiri. |
| [Backend Production Readiness](BACKEND_PRODUCTION_READINESS.md) | Bukti SQLite mencakup 68 migrasi dan 150 tes. Pada snapshot yang sama mode production menutup Portal, MySQL 8.4.3 berhenti pada migrasi ke-55, cache view gagal, dan audit lockfile mencatat tujuh advisory. Status penutupan masing-masing memerlukan bukti dari kandidat rilis. |
| [cPanel Compatibility](CPANEL_COMPATIBILITY.md) | Satu origin HTTPS, satu root publik Laravel dan satu artefak dari runner merupakan rekomendasi. Runtime web/CLI, routing, versi database, aktivasi, dan restore pada host target masih belum terverifikasi. |
| [Frontend–Backend Integration](FRONTEND_BACKEND_INTEGRATION.md) | Login → Onboarding → Home dan rewrite dev terbukti secara lokal dengan perubahan frontend terisolasi, sesi/CSRF, serta adapter sintetis. Batas kontrak, provider resmi, dan penerimaan staging tetap dicatat terpisah. |
| [Cloud Environment](CLOUD_ENVIRONMENT.md) | Pilot tiga repo privat direkomendasikan dan baseline Windows terbukti. Checkout baru, akses, Linux/Cloud, preview, dan discovery aktual masih membutuhkan verifikasi Fase 06. Panduan Cloud frontend memuat detail environment lama. |

Di frontend aktif, [Project Context][frontend-context] menetapkan mandat prototipe dan memetakan System serta Feature. [Component Registry][frontend-registry] menunjuk source komponen, decision records menjelaskan perubahan desain, dan [Component Notes][frontend-notes] menyimpan draft. Di backend aktif, [README][backend-readme] adalah pintu setup, sedangkan [registrasi route][backend-routes], controller, layanan akses, migrations, dan feature tests menunjukkan perilaku pada SHA tersebut. `routes/api.php` masih placeholder. Pemeriksaan ulang menemukan tree backend aktif sama dengan subtree backend legacy (`ddf01f09b015ddd5832bd0d9f7618cc6dafeeed8`). Kesamaan ini menghubungkan bukti historis ke kode yang identik pada snapshot tersebut. [Receipt M1-ACCEPT][legacy-progress]

Penelaahan meliputi lima laporan feasibility dan dokumentasi yang relevan dari seluruh repo aktif serta keenam repo legacy. File yang diperiksa dipilih berdasarkan domain dan konflik audit. Klaim eksekusi mengikuti revisi dan lingkungan laporan asal. Simulasi di bawah adalah penelusuran konteks dari file dan source yang tersedia.

## Struktur repository yang diusulkan

Path di bawah dihitung dari root repository `docs`. Nama file baru adalah tujuan migrasi. Buat dokumen saat ada isi yang siap direview.

```text
docs/
├── README.md                          # peta berdasarkan tugas, owner dan pintu repo
├── MASTER_PLAN.md                     # arah resmi, batas repo dan gerbang fase
├── OPEN_DECISIONS.md                  # antrean keputusan lintas peran/repo
├── product/
│   ├── portal-foundation.md           # FND, lifecycle dan aturan akses
│   ├── main-app.md                    # MAIN
│   ├── odcs-design.md                 # DES
│   ├── odcs-photo-video.md             # PRO
│   ├── creative-space.md              # CSP
│   ├── retail-store.md                # RTL
│   └── forms.md                       # FRM
├── architecture/
│   ├── integration.md                 # peta batas UI, API, identitas dan host
│   └── decisions/
│       └── <subject>.md               # satu keputusan lintas repo per file
├── operations/
│   ├── release.md                     # runbook lintas repo dan gerbang target
│   └── releases/
│       └── <release-id>.md            # mulai saat ada bukti kandidat rilis
├── feasibility/                       # laporan Fase 03 pada snapshot asal
│   └── KNOWLEDGE_ARCHITECTURE.md
├── KNOWLEDGE_AUDIT.md                 # audit discovery pada path yang sudah dirujuk
└── history/
    └── legacy-sources.md              # hasil disposition dan provenance Fase 04
```

- `README.md` menjadi indeks pusat tunggal. Kelompokkan link dengan pertanyaan pembaca, seperti “aturan produk apa yang berlaku?”, “di mana kontrak API?”, dan “bukti apa yang dibutuhkan untuk rilis?”. Tautkan langsung ke halaman domain, `MASTER_PLAN.md`, `OPEN_DECISIONS.md`, serta pintu teknis pemilik. Folder keputusan dan catatan rilis dapat ditemukan melalui daftar file Git, nama semantik, dan link dari halaman yang memakainya.
- Satu halaman produk per domain cukup untuk memulai. Visi dan prioritas fase tetap di Master Plan. Ambil kebutuhan dan ID yang relevan dari [PRD v0.1][prd], setelah review, lalu gunakan ID tersebut pada heading atau subbagian penerimaan. Pecah halaman hanya ketika bagian memiliki owner, ritme perubahan, atau pembaca yang berbeda. Halaman lama menjadi pintu link ke bagian yang dipisah.
- [pemetaan integrasi](FRONTEND_BACKEND_INTEGRATION.md#pemetaan-login--onboarding--home) menjelaskan siapa yang memiliki URL, sesi, kontrak, dan penyajian, serta menautkan keputusan. Record arsitektur menyimpan tanggal, owner, keputusan, alasan, konsekuensi, dan hubungan penggantian. Gunakan heading dan nama seperti `browser-api-origin.md` bila keputusan itu disahkan.
- Pertahankan indeks yang sudah bekerja di `frontend`, termasuk Component Registry dan indeks keputusan desain. Backend dapat menambah Markdown kontrak berlingkup alur di `backend/docs/api/` bila kontraknya direview, dengan link dari README ke halaman, serta dari halaman ke route dan test terkait. Simpan panduan setup, contoh konfigurasi, detail build, dan troubleshooting di repo teknis terkait.
- Repository `production` berisi skrip, konfigurasi, input/manifest yang dibaca pipeline, dan artefak yang dibutuhkan untuk deployment. Simpan runbook, keputusan, dan bukti penerimaan di `docs`. Seluruh dokumentasi, `AGENTS.md`, skills, dan konfigurasi MCP berada di luar tree dan paket `production`. Manifest yang dipakai deployment berisi data mesin seperti revisi input dan checksum. Catatan penerimaan cukup menunjuk manifest serta hasil pemeriksaan. [Master Plan](../MASTER_PLAN.md#komitmen-arsitektur-yang-disepakati) · [cPanel Compatibility](CPANEL_COMPATIBILITY.md#rekomendasi-deployment-dengan-kompleksitas-minimum)

## Source of truth dan ownership

Tabel ini mengusulkan peran. Project Owner menunjuk orang atau tim dan pengganti sebelum hasil konsolidasi diterima. Owner domain menyetujui substansi. Maintainer `docs` memelihara peta, jejak sumber, dan antrean keputusan serta meminta review dari owner. Project Context menamai Anjas Kurniawan sebagai Project Owner untuk konteks frontend tersebut. Penunjukan domain lainnya perlu konfirmasi. [Project Context][frontend-context]

| Domain | Source of truth dan lokasi | Owner dan review terkait |
| --- | --- | --- |
| Visi, prioritas, gerbang fase dan batas repo | `docs/MASTER_PLAN.md` untuk arah yang berlaku. | Project Owner. Lead frontend, backend, dan rilis meninjau perubahan batas. |
| Fondasi Portal, Main App, akses bisnis dan lifecycle akun | `docs/product/portal-foundation.md` dan `main-app.md` setelah disahkan. PRD, Guidebook, dan catatan modul menjadi input pada Fase 04. Aturan aktor, tindakan, cakupan, dan status objek ditulis di halaman domain yang memiliki kebijakan. | Product Owner, dengan review Admin/IT Security dan pimpinan Creative untuk akses serta Helpdesk untuk Support. |
| ODCS Design, Foto/Video, Creative Space, Retail, dan Form | Halaman `docs/product/` yang bersangkutan untuk workflow, SOP rujukan, parameter bisnis dan penerimaan. | Product Owner dengan review pemilik proses. Manajer Creative Production dan SPV/PIC untuk ODCS, HRD untuk Assessment, pemilik data Retail atau Form untuk domain masing-masing. |
| Identitas Doran dan data referensi | Provider Doran/pemilik data memiliki kontrak resmi dan sumber katalog. `docs` mencatat keputusan kebijakan dan rujukan yang boleh diakses. `backend` memiliki mapping, adapter, dan tesnya. | Pemilik Doran/IT Security dan HR untuk sumber terkait. Backend memelihara integrasi. Product Owner menyetujui lifecycle pengguna. |
| Arsitektur dan pembagian lintas repo | Master Plan untuk komitmen tingkat proyek. `docs/architecture/decisions/` untuk keputusan teknis yang disahkan. Peta integrasi menautkan rekaman tersebut dan kontrak yang dirujuk. | Lead Engineering sebagai pemilik keputusan teknis yang diusulkan. Pemilik repo terdampak ikut review, bersama Project Owner jika batas proyek berubah. |
| UI, URL layar, design system, komponen dan prototipe | `frontend/docs/{system,features,decisions}/` untuk standar dan keputusan lokal. App Router, exports, types, CSS, dan pengujian pada SHA untuk implementasi UI. `component-notes/` untuk eksplorasi berlabel draft. | Pemilik frontend/desain. Product Owner meninjau dampak ke alur dan persyaratan URL produk. |
| API, otorisasi runtime, skema database, persistensi dan tes backend | `backend` memiliki kontrak API yang disetujui serta route, controller, middleware, layanan akses, migrations, dan tests pada SHA. Untuk skema yang sedang berjalan gunakan bukti deployment dari target yang berwenang. | Pemilik backend. Frontend mereview perubahan yang terlihat klien dan memiliki tipe konsumen serta smoke browser. Review Security/pemilik data untuk perubahan terkait. |
| Build, setup dan discovery agent | README, manifest/lockfile, dan konfigurasi terlacak repo pemilik untuk cara kerja teknis. Gunakan panduan agent lokal melalui `AGENTS.md` bila ada. Skills/MCP dimiliki repo terkait bila dibutuhkan dan terbukti pada Fase 06. `docs/README.md` mengarahkan task lintas repo. | Pemilik tiap repo. Maintainer environment meninjau resep lintas platform dan akses. |
| Pipeline, host, status rilis dan recovery | `production` memiliki skrip dan manifest yang dijalankan. `docs/operations/release.md` memiliki prosedur operator. Status rilis mengikuti catatan penerimaan yang menunjuk manifest, smoke target, serta bukti aktivasi atau restore. | Release Owner/Operations. Pemilik host membuktikan kapabilitas target, maintainer frontend/backend mereview bukti mereka, dan Product Owner memiliki penerimaan produk. |
| Audit, feasibility, data legacy dan keputusan terbuka | Laporan yang dipin untuk bukti saat itu, sumber legacy untuk klaim historis, dan `history/legacy-sources.md` untuk hasil konsolidasi. `OPEN_DECISIONS.md` menunjuk approver, dampak, dan syarat penutupan. | Maintainer `docs` menjaga keterlacakan, pemilik domain memutuskan substansi, pemilik data menyetujui penggunaan data dan pengecualian. |

### Jenis klaim dan hubungan pengetahuan

| Pertanyaan | Rekaman yang dipakai | Tautan lanjutan |
| --- | --- | --- |
| Apa yang harus dilakukan produk? | Requirement yang disahkan di halaman domain, dengan ID, kondisi bisnis dan kriteria penerimaan. Keputusan bisnis memperbarui aturan di halaman tersebut dengan alasan ringkas dan link persetujuan. | SOP/PRD asal, keputusan terkait, kontrak atau tes representatif. |
| Mengapa pendekatan ini dipilih? | Record arsitektur lintas repo, atau DD frontend untuk keputusan lokal. Saat diganti, tambahkan link dua arah antara record lama dan pengganti serta tanggal efektif. | Requirement yang mendorong keputusan, kontrak teknis, bukti validasi yang mendasari. |
| Apa yang berjalan pada revisi atau lingkungan tertentu? | Source, manifest dan tests untuk perilaku checkout. Catatan run untuk hasil yang benar-benar dijalankan. Catatan rilis untuk perilaku pada target setelah verifikasi. | Repo/SHA/path, profil fixture/dev/staging/production, cakupan uji dan hasil. |
| Dari mana klaim ini berasal? | Laporan audit/feasibility, Guidebook, wireframe, tracker, receipt atau Git history dengan pin. | Keputusan yang memakai bukti itu atau halaman tujuan migrasi. |
| Apa yang menunggu jawaban dan pekerjaan mana yang tertahan? | Satu entri `OPEN_DECISIONS.md` untuk pertanyaan bermakna lintas peran/repo. Draft lokal tetap dekat kode. | Opsi, sumber yang berbeda, approver, lingkup yang tertahan, bukti penutupan. Setelah disetujui, ditolak, atau ditunda resmi, tautkan hasil dan keluarkan dari antrean aktif dalam perubahan yang sama. Penundaan menyebut perilaku yang ditahan dan kapan pertanyaan dibuka kembali. |

Hubungkan **kebutuhan → perilaku pengguna → kontrak → implementasi → bukti** hanya pada batas yang membantu pembaca melanjutkan tugas. Contoh pilot menggunakan `FND-02` → alur onboarding → kontrak backend → route, layanan akses dan tes → PoC browser. Blueprint meminta Home terbuka setelah persetujuan tanpa refresh manual. PoC membuktikan tampilan pending di browser dan transisi persetujuan melalui probe HTTP. Penerimaan UI otomatis perlu bukti tersendiri. PR frontend/backend menautkan kembali requirement jika perubahan mengubah penerimaannya. Backlink permanen berguna saat arah balik sulit ditemukan, misalnya dari keputusan pengganti ke record lama. [PRD v0.1][prd] · [PoC integrasi](FRONTEND_BACKEND_INTEGRATION.md#pemetaan-login--onboarding--home)

### Link, provenance dan cara mencari

- Pakai link Markdown relatif untuk file dan heading di repo yang sama. Lintas repo, link ke branch aktif untuk **pintu navigasi**, dan pakai permalink GitHub dengan SHA penuh untuk **bukti atau baseline**. Tulis judul dan identitas sumber sebagai teks `org/repo@SHA:path` beserta bagian yang dirujuk. Salin path repository-relative bila sebuah halaman harus tetap bisa dibaca offline atau oleh pembaca dengan akses berbeda.
- Pada materi yang diangkat dari legacy, catat asal per bagian material, alasan memilihnya, siapa yang menyetujui, tanggal/PR, dan tujuan untuk versi yang diganti. Untuk bukti eksekusi, cantumkan konfigurasi atau lingkungan, hasil, dan batas uji. Satu baris sumber dapat melayani beberapa paragraf yang bergantung pada bukti yang sama.
- Gunakan `git grep -n` berdasarkan ID requirement atau istilah domain dengan path terbatas, `git log --follow -- <path>` untuk riwayat satu file, dan `git show <SHA>:<path>` untuk snapshot. Navigasi tetap bisa dilakukan di GitHub atau pembaca Markdown. Ubah wikilink Obsidian pada konten yang dipromosikan menjadi link Markdown. Jika nama ganda, pastikan link menunjuk target aslinya.
- Jika sumber terbatas aksesnya, simpan rujukan dan ringkasan yang diizinkan, atau tautkan ke bukti privat yang dimiliki tim terkait. Nilai rahasia dan data pengguna tetap pada sistem asal yang berwenang. Jika pin hanya tersedia di clone lama, uji keterjangkauan dari checkout bersih. Maintainer dan pemilik sumber perlu menyediakan ref arsip dengan akses yang tepat sebelum sumber tersebut diandalkan untuk penutupan Fase 04.

## Rekonsiliasi legacy

| Sumber legacy | Perlakuan pada Fase 04 |
| --- | --- |
| [project-notes][legacy-notes] | Ekstrak bagian PRD/Guidebook yang diperlukan untuk halaman domain. Pin `011b0c7` untuk PRD yang ditinjau, `ff29bb1` untuk checkpoint penerimaan backend, dan `45a4c75` untuk salinan yang diaudit. Pemetaan DB lama adalah masukan keputusan data. Workflow FigToCode dan profil Hermes memiliki nilai historis dan perlu review terpisah sebelum diadopsi. |
| [creative-universe-guidebook][legacy-guidebook] | Bandingkan path di root dengan subtree `Creative Universe/` di `project-notes`. Pertahankan rujukan versi dan putuskan isi per kebijakan. Merge `358bfe8` menunjukkan hubungan riwayat, tanpa menetapkan isi mana yang disahkan. [Riwayat merge][legacy-merge] |
| [creative-universe-app][legacy-wireframes] | Pertahankan wireframe sebagai usulan UX dan receipt/checkpoint sebagai bukti dev terpin. Telusuri status `OD-xx` terhadap keputusan yang lebih baru dan catat lingkupnya. Gunakan kode aktif untuk kontrak implementasi. [Backend Open Decisions][legacy-open] · [Receipt M1-ACCEPT][legacy-progress] |
| [Creative-Universe][legacy-restructure] | Simpan rujukan ke restrukturisasi frontend, domain lama dan log deployment sebagai konteks historis. Verifikasi ulang istilah dan rute seperti `/api/v1/health` sebelum dipakai pada alur aktif. |
| [creativeuniverse-platform][legacy-platform] | Simpan jejak split runtime, target static export dan workflow lama sebagai konteks. Evaluasi kembali topologi dua origin dan otomatisasi commit/push terhadap batas resmi sekarang sebelum adopsi. |
| Aplikasi Laravel awal · akses privat | Rujuk schema katalog/varian/pricetag dan konfigurasi deploy lama saat menilai data historis. Pemetaan data, kesinambungan ID, dan kelayakan impor memerlukan keputusan pemilik data. |

1. **Inventaris dan deduplikasi berdasarkan cakupan.** Catat pin sumber, normalisasi prefiks path untuk perbandingan dan gunakan ID blob untuk kesamaan persis. Audit menemukan 165 pasangan Markdown Guidebook, dengan 40 identik dan 125 berbeda, serta 17 tambahan di `project-notes`. Untuk pasangan identik cukup satu rujukan primer dan jejak alias. Pada versi berbeda periksa diff, heading, status, SOP, cakupan, dan keputusan yang berlaku. Kelompokkan arsip, salinan vendor, dan template dengan disposition bersama. [Knowledge Audit](../KNOWLEDGE_AUDIT.md#6-information-conflicts-dan-redundancies)
2. **Bandingkan klaim sejenis.** Pada “Peran dan Hak Akses”, Guidebook lama menyebut Admin, Manajer, dan SPV sebagai peninjau semua permohonan. `project-notes` membedakan review rutin oleh Manajer/SPV dan wewenang sistem Admin. Review implikasinya per aksi bersama Product Owner/IT, cek layanan akses dan tes untuk baseline dev, lalu catat hasil persetujuan di Fondasi Portal. Pilihan perilaku bisnis ini memerlukan keputusan eksplisit. [Guidebook][guidebook-access] · [Project Notes][notes-access] · [Layanan akses Portal][backend-access]
3. **Perbaiki di tempat klaim dimiliki.** README backend yang mengarahkan Portal ke `routes/api.php` dikoreksi di backend dengan bukti `routes/web.php` dan grup `web`. Di frontend, Project Context perlu menunjuk empat repo aktual. Catatan Home perlu menempatkan komposisi 5:7 saat review bersama bukti yang tepat dan menyimpan 4:8 sebagai desain terdahulu. URL `/` versus `/home` diputuskan secara terpisah sebagai kontrak produk. [README backend][backend-readme] · [App Router frontend][frontend-routes] · [Knowledge Audit](../KNOWLEDGE_AUDIT.md#6-information-conflicts-dan-redundancies)
4. **Catat hasil sekali.** Untuk materi yang ditinjau, simpan sumber/pin, tujuan dan disposition **dipromosikan**, **ekuivalen**, **historis**, atau **menunggu keputusan** di `history/legacy-sources.md`. Rujuk satu entri antrean jika banyak sumber membahas pertanyaan yang sama. Pertahankan histori Git legacy. Pengarsipan repo menunggu validasi dan persetujuan Fase 08. [Master Plan](../MASTER_PLAN.md#fase-pengembangan)

## Living documentation dengan overhead minimum

- Gunakan review perubahan yang sudah ada. Tulis satu baris di PR atau catatan handoff yang menyebut halaman yang diperbarui, atau alasan singkat bahwa perilaku dan rujukan yang terdokumentasi tetap sama. Perubahan yang memengaruhi kontrak, izin, konfigurasi, URL, path dokumen, dan penerimaan rilis memicu pemeriksaan terhadap sumber serta link masuk terdekat.
- Perbarui dokumentasi teknis di PR kode yang sama. Untuk perubahan lintas repo, tautkan PR pasangan dan sebutkan revisi yang kompatibel. Perubahan kontrak yang memutus klien menunggu pasangan yang tervalidasi dan rencana rollout/pemulihan sebelum diaktifkan. PR kode, halaman persetujuan, dan catatan deployment mencatat hasil untuk tanggung jawab masing-masing.
- Tinjau hanya halaman yang terdampak ketika kode/kebijakan berubah, konflik ditemukan, atau saat gerbang fase/rilis. Pakai review PR, Git diff, dan pemeriksaan link dari halaman yang diubah. Satu maintainer pusat dapat meminta review spesifik, tanpa rapat rutin atau pembaruan tanggal massal. Penegakan Definition of Done dan evaluasi kebutuhan `CODEOWNERS` masuk Fase 05. Tambahkan pemeriksaan otomatis hanya setelah jenis kegagalan berulang dan pemeriksaan yang dibutuhkan jelas.
- Gunakan Git sebagai histori perubahan dan PR sebagai bukti persetujuan. Konten Markdown cukup dengan judul, cakupan, owner jika menyimpang dari ownership domain, dan link yang relevan. Metadata tambahan diperlukan pada keputusan, klaim historis, atau bukti eksekusi. Pendekatan ini dapat dijalankan pada Git/Markdown biasa tanpa layanan indeks, vector database, atau sistem pengetahuan khusus.

## Context discovery untuk AI agent

1. **Mulai dari repo pemilik dan tugas.** Temukan root dengan `git rev-parse --show-toplevel`, catat SHA dan cakupan file yang memang akan disentuh, lalu baca `AGENTS.md` yang berlaku jika tersedia serta README repo. Patuhi instruksi lokal seperti Project Context frontend. Untuk tugas lintas repo, mulai dari `docs/README.md` dan baca instruksi yang berlaku pada setiap repo yang akan disentuh secara eksplisit. Discovery otomatis pada sibling checkout belum terbukti. [Cloud Environment](CLOUD_ENVIRONMENT.md#workspace-akses-dan-discovery)
2. **Ambil irisan terkecil.** Baca satu bagian relevan atau satu halaman domain, lalu ikuti link ke keputusan, kontrak, source, dan tes yang mengatur perubahan tersebut. Scope visual memakai System/Feature frontend. Scope kontrak masuk backend dan hanya membuka bagian konsumen yang bergantung padanya. Master Plan, feasibility, dan audit dibuka pada bagian yang menjawab pertanyaan tugas.
3. **Perluas berdasarkan pemicu.** Buka keputusan terbuka jika kerja menyentuh perilaku belum disahkan, feasibility jika perlu memahami batas teknologi/lingkungan, dan arsip jika provenance atau konflik harus diuji. Jika link gagal, coba repo/path yang tertulis dan `git grep` terbatas. Jika repo privat tidak tersedia, catat sumber serta klaim yang belum bisa diperiksa. Lanjutkan pekerjaan independen pada scope yang memiliki bukti.
4. **Hentikan discovery saat syarat tugas terpenuhi.** Agent dapat menyebutkan aturan yang berlaku, owner yang harus mereview, source yang akan berubah, dan bukti penerimaan yang diperlukan. Handoff mencatat pin serta gap yang relevan. Gunakan working directory dan identitas repo yang sebenarnya pada checkout lokal maupun Cloud, termasuk saat struktur folder berbeda.

## Simulasi penggunaan

Simulasi berikut memakai file baseline yang tersedia dan tujuan Markdown yang diusulkan. “Buka saat perlu” menunjukkan kapan pembaca menambah konteks. Contoh perubahan dan hasil review di bagian ini adalah histori rancangan. Penelusuran aktual dicatat dalam penerimaan Fase 04.

| Tugas | Jejak baca dan pemicu perluasan | Keluaran atau batas yang ditemukan |
| --- | --- | --- |
| Pengembangan komponen frontend, ubah komposisi Navbar | `frontend/AGENTS.md` → README/Project Context → Component Guidelines dan baris Navbar di Registry → DD-051/DD-052 dan public entry point. Buka catatan draft Navbar bila perlu memahami eksplorasi. Buka kebutuhan produk hanya jika perubahan menyentuh kebijakan navigasi atau akses. | Frontend mereview komposisi dan exports. Perbarui Registry jika public API/ownership berubah. Uji build dan QA desktop/mobile serta aksesibilitas sesuai scope. Status prototype/QA tetap jelas. [AGENTS][frontend-agents] · [DD-051][navbar-decision] · [Public export][navbar-source] |
| Perubahan API backend, ubah payload onboarding | Mulai di backend README → route/controller dan `DevelopmentPortalOnboardingTest` → bagian `FND-02` dan kontrak onboarding. Ikuti link dari kontrak ke konsumen bila field atau error berubah. | Backend menulis perubahan kontrak dan tes di repo sendiri. Frontend mereview tipe/semantik dan memperbarui pemetaan UI serta smoke. Tautkan PR pasangan. Bila menyentuh katalog resmi atau role, buka keputusan akses terkait. Bukti development dan rollout production memiliki gerbang sendiri. [Route][backend-routes] · [Tes onboarding][backend-onboarding-test] · [Pemetaan integrasi](FRONTEND_BACKEND_INTEGRATION.md#pemetaan-login--onboarding--home) |
| Keputusan bisnis, tetapkan SLA kategori Design | `docs/README.md` → [catatan ODCS Design](../knowledge/odcs-design-draft-submit-acc.md) pada DES-02/DES-03 → entri terkait OD-10 → SOP/aturan legacy dan batas fixture. | Product Owner meminta persetujuan Manajer Creative Production/SPV Design atas kalender, nilai SLA, dan perlakuan kategori tanpa mapping. Hasil, alasan, tanggal efektif dan kriteria penerimaan masuk halaman Design. Backend menentukan konfigurasi dan tes setelah disahkan. [Alur Design][legacy-design] · [OD-10][legacy-open] |
| Pembaruan dokumentasi, perbaiki petunjuk route yang usang | README backend → registrasi `web.php` dan placeholder `api.php`. Buka peta pusat hanya jika target link berubah. | Pemilik backend membetulkan lokasi Portal serta batas dev di README. Tunjukkan diff dan cek link terkait. Audit tetap menyimpan bukti konflik pada saat ditemukan. [README][backend-readme] · [Registrasi route][backend-routes] |
| Onboarding AI agent baru, task di repo dengan layout berbeda | Temukan root Git → instruksi/README pemilik → halaman sesuai scope. Dengan task integrasi, lanjut dari peta pusat ke [pemetaan integrasi](FRONTEND_BACKEND_INTEGRATION.md#pemetaan-login--onboarding--home) serta panduan repo lain yang benar-benar disentuh. | Agent dapat mengulang penelusuran tanpa chat lama atau path workstation. Jika akses ke repo lain kurang, laporkan scope yang tertahan beserta pin yang diperlukan. Verifikasi Cloud asli dijadwalkan di Fase 06. [Cloud Environment](CLOUD_ENVIRONMENT.md#setup-minimum-dan-penerimaan-pilot) |
| Release production, siapkan go/no-go kandidat | Index `docs` → runbook rilis → keputusan integrasi, blocker target dan bukti kandidat → manifest dan skrip `production` ketika tersedia. Buka README teknis hanya untuk langkah spesifik toolchain/setup. | Release Owner menautkan SHA frontend/backend dan revisi pipeline, checksum, lingkungan, smoke, backup/restore dan persetujuan dalam catatan rilis di `docs`. Baseline simulasi tetap **no-go** karena Portal resmi, migrasi MySQL/lockfile, host dan artefak terpadu belum memenuhi gerbang yang dilaporkan. [Backend Readiness](BACKEND_PRODUCTION_READINESS.md#p0--gerbang-rilis) · [cPanel Blockers](CPANEL_COMPATIBILITY.md#production-blockers) |

## Evaluasi rancangan

Evaluasi pertama memakai inventaris sumber dan struktur awal. Evaluasi kedua menguji revisinya dengan keenam simulasi, lalu menambah kondisi pertumbuhan, kehilangan akses, dan perubahan lintas repo. Hasil adalah evaluasi desain. Uji penerimaan dengan pembaca baru sesudah peta Fase 04 tersedia.

| Dimensi | Putaran 1 · review struktur dan failure mode | Putaran 2 · stress test desain revisi |
| --- | --- | --- |
| Scalability | Guidebook mencapai 165 pasangan path. Indeks datar yang mencantumkan tiap note akan bertambah setiap kali detail domain berubah. Batasi README pada titik masuk tugas dan halaman domain. | Dengan banyak release, link runbook ke folder berbasis ID dan cari ID rilis di Git. Saat Design terlalu panjang, pecah bagian yang dimiliki reviewer berbeda dan ubah link pada halaman domain terkait saja. |
| Maintainability | Menyimpan payload, tipe klien dan status deployment di pusat akan membuat beberapa salinan cepat tertinggal. Letakkan kontrak di backend, tipe di konsumen, dan status target pada bukti rilis. | Dalam perubahan payload onboarding, perbarui kontrak/tes backend dan mapping/smoke frontend. Peta pusat baru perlu diedit bila batas, keputusan, atau link berubah. Konflik README diperbaiki di satu repo. |
| Discoverability | Judul yang sama pada dua Guidebook dapat membuat pencarian melompat ke versi salah. Gunakan satu pintu aktif per domain, pin versi lama, dan beri link dari requirement ke kontrak atau bukti utama. | Dalam simulasi SLA, judul domain dan ID mempertemukan aturan yang disahkan dengan pertanyaan OD-10. Dalam simulasi Navbar, Registry dan decision index lokal langsung menunjuk source serta DD. |
| Portability | Wikilink dan path absolut environment lama menghambat pembacaan di GitHub atau checkout lain. Gunakan Markdown, nama semantik, dan repo/SHA/path yang bisa diambil dengan Git. | Agent dengan hanya checkout frontend masih dapat mengerjakan Navbar. Jika tugas lintas repo kehilangan akses, status klaim tercatat sebagai belum terverifikasi sampai checkout atau permalink privat bisa diakses. |
| Context efficiency | Start packet berisi Master Plan, audit dan semua feasibility memperbesar konteks untuk perubahan kecil. Jadikan perluasan bergantung pada dampak tugas. | Navbar dan koreksi README tidak perlu memuat arsip. Perubahan SLA membaca aturan domain, OD terkait dan satu sumber utama. Pekerjaan release membaca blocker dan bukti kandidat tanpa membuka catatan komponen atau Guidebook. |
| Risiko overengineering | Indeks per folder, taxonomy bertingkat dan registri paralel akan memaksa perawatan ganda. Pertahankan indeks pusat tunggal dan jalur lokal yang sudah dipakai. | Banyak release tetap dapat ditelusuri dari ID, folder dan manifest. Selama review perubahan dan search Git cukup, tidak ada alasan operasional menambah generator, graph store, vector database atau bot sinkronisasi. |

## Keputusan yang masih terbuka

Saat Fase 04 dimulai, pindahkan pertanyaan yang relevan ke antrean kanonis dengan pertanyaan singkat, opsi yang masih layak, owner/approver bernama, bukti, pekerjaan yang tertahan, dan kriteria penutupan. Pakai ID historis sebagai rujukan. Status awal `OPEN` berlaku pada catatan zamannya. Misalnya `OD-01` perlu dievaluasi terhadap workspace empat repo saat ini dan `OD-16` terhadap mandat yang benar-benar diberikan. Keduanya tidak otomatis menjadi gerbang baru. [Backend Open Decisions][legacy-open] · [Master Plan](../MASTER_PLAN.md#fase-pengembangan)

| Pertanyaan | Approver yang diusulkan | Dampak dan bukti penutupan |
| --- | --- | --- |
| Siapa owner bernama, pengganti, dan pemilik review untuk domain lintas repo? | Project Owner dan pemilik repo | Gerbang Fase 04. Catat penunjukan serta cakupan persetujuan di satu peta pusat. |
| Apa cakupan/urutan pilot, UAT, dan keputusan data lama per domain (OD-02/15)? | Product Owner, IT dan pemilik data/modul | Tahan keputusan aktivasi rilis/impor terkait. Tutup dengan cakupan per alur dan rencana clean start, arsip, atau impor dengan kriteria rekonsiliasi. |
| Apa kontrak resmi Doran, provisioning, katalog divisi, recovery dan kebijakan perangkat/sesi (OD-03/05/06)? | Pemilik Doran, HR dan IT Security, dengan Product Owner dan backend | Tahan klaim identitas produksi. Butuh persetujuan kontrak dan bukti staging untuk alur resmi dan kegagalan/revokasi. |
| Apa matriks akses final, URL Home/login, serta pemetaan status dan error UI/API (OD-04/09 dan konflik URL)? | Product Owner, Admin/Creative, lead frontend/backend | Tahan perubahan yang mengunci URL/izin rilis. Tutup dengan keputusan yang menautkan matriks aktor × aksi × objek/status, kontrak API dan penerimaan UI. |
| Apa host/engine, retensi, quota storage, event/worker, dan pemulihan target (OD-07/08)? | Release Owner, IT/infrastruktur, IT Security/pemilik data | Tahan rilis yang bergantung pada kapabilitas terkait. Tutup dengan hasil target untuk PHP web/CLI, routing/HTTPS, migrasi dan cache, audit lockfile, serta restore dan batas operasi yang disepakati. |
| Apa parameter modul yang masuk pilot (OD-10–14)? | Pemilik modul dan Product Owner, dengan HRD/Retail/pemilik Form bila relevan | Tahan hanya slice terkait. Isi kebutuhan yang disahkan dengan SLA/kuota, formula/sumber presensi, ambang pembanding, atau aturan retensi/edit/notifikasi sesuai fitur. |
| Bagaimana akses dan penemuan konteks diverifikasi di Cloud (serta skills/MCP jika perlu)? | Maintainer environment dan pemilik repo | Fase 06. Buktikan pada task baru dengan akses repo yang sah, root yang benar, checkout terpin, dan satu lookup/test relevan jika dibutuhkan. |

## Urutan migrasi Fase 04

1. **Sepakati gerbang dan owner.** Review proposal, pin revisi sumber, dan tetapkan lingkup konsolidasi. Catat hasil Fase 03 serta keputusan eksplisit untuk P0 yang masih terbuka sebelum memulai pekerjaan yang bergantung padanya. Pilih maintainer pusat, approver domain, dan akses sumber. Tautkan Master Plan serta audit tanpa memindahkan path keduanya.
2. **Bangun pintu masuk dan coba dua irisan.** Susun README pusat dan antrean awal. Uji Fondasi Portal (Login → Onboarding → Home) dan satu alur ODCS Design (draft → submit → ACC). Petakan requirement → aktor/izin → layar atau status layar → route/kontrak → data dan tes → tingkat penerimaan. Tandai layar Design atau kontrak aktif yang belum tersedia. Gunakan `FixtureDesignRequestTest` sebagai bukti fixture sesuai cakupan. [Pemetaan onboarding](FRONTEND_BACKEND_INTEGRATION.md#pemetaan-login--onboarding--home) · [Route Design][backend-routes] · [Tes fixture Design][backend-design-test]
3. **Rekonsiliasi domain menurut risiko.** Dahulukan hak akses, lifecycle akun, URL dan kontrak rilis. Lanjutkan ke aturan tugas, data, serta domain lain dalam cakupan. Tentukan disposition setiap kelompok legacy. Pertahankan pertanyaan yang belum bisa ditutup bersama perbedaan sumber dan dampak. Tambahkan keputusan arsitektur saat approver mengesahkannya.
4. **Sinkronkan pintu teknis dan periksa ulang.** Usulkan PR terpisah pada repo pemilik untuk petunjuk yang memang perlu koreksi dan tautan silang. Uji link dari checkout bersih/GitHub oleh pembaca yang memiliki akses yang tepat. Jalankan enam skenario terhadap peta hasil migrasi dan rekam file yang dibuka, gap, serta hasil review. Periksa path pada tree dan paket production ketika tersedia pada fase rilis.
5. **Terima per cakupan dan serahkan ke fase berikutnya.** Catat approval dan daftar gap di PR penerimaan Fase 04. Fase 05 melembagakan review dan Definition of Done, Fase 06 memverifikasi portabilitas, Fase 07 membuktikan perakitan/deployment/pemulihan, dan Fase 08 memvalidasi konsolidasi serta mengarsipkan legacy setelah disetujui. [Master Plan](../MASTER_PLAN.md#fase-pengembangan)

### Acceptance criteria Fase 04

| Kriteria | Bukti lulus |
| --- | --- |
| Peta pusat dapat digunakan | Mulai dari README pusat, pembaca dapat menemukan Master Plan, halaman domain yang disahkan, owner bernama, antrean keputusan, bukti historis, dan pintu teknis repo terkait. Link yang dirujuk dalam cakupan migrasi dapat dibuka atau punya rujukan offline/privat yang sudah diuji oleh reviewer berwenang. |
| Klaim punya satu sumber untuk tiap fungsi | Untuk setiap domain dalam cakupan, reviewer dapat menunjuk satu sumber otoritatif untuk setiap klaim tentang kebutuhan, keputusan, implementasi, bukti historis, atau status lingkungan. Kebutuhan yang dipromosikan memiliki approver, tanggal/revisi, dan provenance. |
| Konflik dan duplikasi tercatat | Materi dari enam repo legacy dalam cakupan memiliki disposition individual atau per kelompok yang dapat ditelusuri. Konflik terbuka menyertakan pin sumber, owner, dampak, dan syarat penutupan. Materi yang disalin atau disarikan dapat ditelusuri ke sumbernya melalui pin. |
| Dua irisan memenuhi traceability | Pembaca menelusuri Fondasi Portal dan ODCS Design dari requirement dan izin sampai source serta tes atau gap yang eksplisit. Review membedakan blueprint, fixture, dev, PoC terisolasi, dan penerimaan target pada masing-masing klaim. |
| Enam simulasi lolos dengan pembaca baru | Reviewer memulai dari entry point yang sesuai, menemukan sumber dan owner yang tepat untuk keenam kasus, serta mencatat konteks yang perlu dibuka. Tugas lokal berjalan tanpa memuat legacy/semua feasibility. Sumber yang belum bisa diakses atau perilaku yang belum sah terlihat sebagai gap. Simulasi release dapat berakhir no-go dengan alasan yang dapat ditelusuri. |
| Batas deployment terjaga | Panduan operator dan bukti penerimaan punya lokasi di `docs`, panduan teknis tetap di repo pemilik. Periksa tracked tree `production` jika sudah berisi file, atau catat kondisi kosong. Dokumentasi proyek dan konfigurasi AI agent absen dari tree. Verifikasi isi artefak nyata dicatat sebagai gerbang Fase 07 bila artefak belum tersedia. |

[frontend-context]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/PROJECT_CONTEXT.md
[frontend-registry]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/system/COMPONENT_REGISTRY.md
[frontend-notes]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/component-notes/README.md
[frontend-agents]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/AGENTS.md
[frontend-routes]: https://github.com/Creative-Universe-App/frontend/tree/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/src/app
[navbar-decision]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/decisions/DD-051-navbar-naming-and-colocation.md
[navbar-source]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/src/components/Navbar/index.ts
[backend-readme]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/README.md
[backend-routes]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php
[backend-access]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Portal/PortalAccountAccess.php
[backend-onboarding-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/DevelopmentPortalOnboardingTest.php
[backend-design-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureDesignRequestTest.php
[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md
[legacy-notes]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe
[legacy-guidebook]: https://github.com/anjskurniawan/creative-universe-guidebook/blob/4a4ea09d1107e49d1cbc495714c9dcfe67d59840/README.md
[legacy-merge]: https://github.com/anjskurniawan/project-notes/commit/358bfe8b4e2da45976dd81649c56fb706dcdc488
[legacy-wireframes]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/frontend-wireframes/ROUTE-TREE.md
[legacy-open]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/docs/planning/backend/BACKEND_OPEN_DECISIONS.md
[legacy-progress]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/docs/planning/backend/BACKEND_EXECUTION_PROGRESS.md
[legacy-restructure]: https://github.com/anjskurniawan/Creative-Universe/blob/6d18fc0c3a61e844755a4b5e15c03002f1323a82/docs/frontend/component-tree-migration.md
[legacy-platform]: https://github.com/anjskurniawan/creativeuniverse-platform/blob/e1e4fbace53f03cdd7d67c9325fd5acd55772ccb/docs/architecture/overview.md
[guidebook-access]: https://github.com/anjskurniawan/creative-universe-guidebook/blob/4a4ea09d1107e49d1cbc495714c9dcfe67d59840/Fondasi%20Portal/Peran%20dan%20Hak%20Akses.md
[notes-access]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Fondasi%20Portal/Peran%20dan%20Hak%20Akses.md
[legacy-design]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/ODCS/Design/Alur%20Design%20ODCS.md
