# Fondasi Portal · Login → Onboarding → Home

[Knowledge Base](../README.md) · [Evaluasi 04.2](evaluasi-pilot-04-2.md)

Portal menghubungkan identitas pengguna dengan profil, status onboarding, dan izin yang menentukan akses ke Home. Catatan pilot ini mengikuti pengguna Doran sejak Login hingga Home, termasuk pengecualian Admin lokal, review Creative, penolakan, dan logout. Status akun dan izin yang dipetakan di sini menjadi prasyarat untuk [ODCS Design](odcs-design-draft-submit-acc.md#aktor-dan-izin).

## Kebutuhan dan status persetujuan

| Status | Kebutuhan, keputusan, atau bukti |
|---|---|
| **Disetujui · arsitektur** | Provider Doran memverifikasi identitas resmi. Laravel memegang sesi, lifecycle dan otorisasi per aksi/objek. Frontend menyajikan state dan memuat data privat dari API setelah hidrasi. Baseline juga menetapkan arah same-origin dan bootstrap CSRF. [Architecture Baseline](../ARCHITECTURE_BASELINE.md#komunikasi-akses-dan-kontrak) |
| **Disetujui · review UI prototipe** | Navigasi prototipe menetapkan Login di `/login` dan satu Home dengan pemilihan persona di `/`. DD-005 menyetujui basis desain satu Home dengan konfigurasi per role dan grid 4:8. Snapshot source menampilkan workspace dan showcase 5:7 di desktop. Persetujuan UI berlaku sesuai lingkup record desain. [Navigasi prototipe][fe-nav] · [DD-005][fe-dd] · [Source Home][fe-home] |
| **Usulan · FND-01** | Satu pintu login untuk pengguna Doran dan Admin lokal sesuai sumber akun. Pengguna menuju langkah yang sesuai dengan status akun. [PRD 0.1][prd-portal] · [Blueprint autentikasi][auth-notes] |
| **Usulan · FND-02** | Isi profil pada login pertama. Pengguna non-Creative masuk ke Home setelah setup. Pemohon Creative menunggu keputusan, menghubungi Leader, lalu melihat hasil di halaman status tanpa refresh manual. Setelah penolakan awal, login berikutnya memulai formulir baru. [PRD 0.1][prd-portal] · [Blueprint onboarding][onboarding-notes] |
| **Usulan · FND-03 dan MAIN-01** | Untuk irisan ini, kelola sesi perangkat dan arahkan pengguna ke modul/tindakan yang sesuai dengan izin, termasuk saat membuka tautan langsung. Batas awal empat perangkat dan perilaku katalog Home perlu review sesuai cakupan. [PRD 0.1][prd-portal] · [Blueprint Home][home-notes] |

Persetujuan aturan akun, katalog, hak review rutin dan penerimaan produk mengikuti [keputusan terbuka](#keputusan-terbuka-dan-bukti-yang-dibutuhkan).

## Aktor dan izin

| Aktor | Perilaku backend development pada snapshot |
|---|---|
| Tamu dan Admin lokal | Login mengutamakan identitas lokal saat username terdaftar pada sumber lokal. Admin lokal dengan sesi valid masuk dalam state `completed`. Doran memakai adapter development dengan akun sintetis. [Tes login dan prioritas identitas][be-login-test] · [Binding Doran][be-provider] |
| Pemohon Doran | `onboarding_required` membuka formulir sendiri. `pending` membuka status sendiri dan memungkinkan logout. Home biasa dan antrean persetujuan ditolak. Pengajuan yang diulang dengan data sama mengembalikan state terkini. Perubahan isian setelah submit menimbulkan konflik. [Onboarding controller][be-onboarding] · [Tes onboarding dan izin][be-onboarding-test] |
| Reviewer aktif | `admin`, `manager`, dan `spv` dapat meninjau pemohon yang memenuhi syarat. Manajer/SPV dapat menetapkan empat role Agent. Admin juga dapat menetapkan `manager` atau `spv` dengan satu slot masing-masing. Backend memeriksa status permohonan, role pemberi keputusan dan slot secara atomik. [Akses akun][be-access] · [Tes role, slot dan rollback][be-approval-test] |
| Akun selesai onboarding | Akun non-Creative memperoleh `member`. Role Creative memerlukan keanggotaan aktif yang cocok. Home memakai role dan izin terkini, termasuk grant tambahan HRD bila ada. Aksi atau objek tujuan memeriksa aksesnya sendiri. [Sesi Portal][be-session] · [Home controller][be-login] |

Guidebook lama memasukkan Admin, Manajer, dan SPV dalam peninjauan semua pengajuan. Versi project-notes menempatkan review rutin pada Manajer/SPV dengan wewenang sistem pada Admin. Ketiga role memiliki jalur review pada backend development. Pembagian rutin dan pengecualian masih perlu keputusan pemilik proses pada KD-04. [Guidebook][guide-access] · [Project-notes][notes-access] · [KD-04](../OPEN_DECISIONS.md#kd-04--matriks-otorisasi-dan-hierarki)

## Alur, state UI, dan API development

Tabel merangkum transisi produk dan kontrak teramati pada `backend@138ab9e`. Dalam checkout `frontend@c8254a4`, Login dan pilihan persona bersifat simulasi. Onboarding dan Status memakai divisi fixture dengan nama awal kosong. `/onboarding` menampilkan welcome lalu form. Pilihan Creative mengarah ke `/onboarding/status`, yang menampilkan instruksi menghubungi Leader dan jalan kembali ke Login. Wireframe lain mengusulkan Login di `/` dan Home di `/home`. URL produk serta perilaku loading/refresh/error perlu persetujuan. [App Router][fe-routes] · [Onboarding prototipe][fe-onboarding] · [Wireframe][wireframe] · [KD-07](../OPEN_DECISIONS.md#kd-07--url-produk-dan-kontrak-uiapi)

| Transisi | State layar yang perlu ditelusuri | Snapshot API |
|---|---|---|
| **FND-01 · Login** | Tamu mengisi kredensial. Layar perlu memetakan keberhasilan ke form, status tunggu, atau Home. Konflik batas perangkat dapat meminta pilihan perangkat. | `GET /sanctum/csrf-cookie` → 204. `POST /api/portal/login` menerima `username`, `password`, opsi `device_label`/`replace_device_id`. 200 berisi `state`, `device_id`, dan `destination` API. 401 untuk autentikasi ditolak. 409 antara lain untuk `device_limit`. [Session controller][be-login] |
| **FND-02 · Isi profil** | Isi nama awal jika tersedia, pilih divisi aktif, isi WhatsApp, dan perbaiki field yang ditolak. Non-Creative menuju Home. Creative menuju status tunggu. | `GET /api/portal/onboarding` mengembalikan `onboarding_required`, nama nullable, dan katalog `code`/`name`. `POST` menerima `name`, `department_code`, `whatsapp_number` dalam format internasional. Validasi field → 422. Kode `creative` → `pending`. Divisi aktif lainnya → `completed`. [Onboarding controller][be-onboarding] |
| **FND-02 · Tunggu dan review Creative** | Pemohon melihat instruksi menghubungi Leader. Layar reviewer perlu antrean, detail, pilihan role, dan pesan konflik slot. Persetujuan/penolakan otomatis di layar pemohon masih merupakan kriteria usulan. | `GET /api/portal/onboarding` membaca `pending` dengan `next_action: "contact_leader"`, `completed` dengan tujuan Home API, atau `rejected` bila hasil masih tersedia untuk sesi tunggu terkait. Reviewer memakai `GET /api/portal/creative-approvals` dan `GET /api/portal/creative-approvals/{candidate}`. `POST .../{candidate}/decision` dengan `decision` dan `role` saat approved → 200. Penolakan awal → 204. [Route Portal][be-routes] · [Onboarding controller][be-onboarding] |
| **MAIN-01 · Home** | Home PoC memuat principal dan nama setelah hidrasi, lalu menyajikan persona sesuai role. Sesi hilang mengarah ke Login. Sesi terbatas memerlukan pemeriksaan state onboarding. | `GET /api/portal/home` → 200 untuk `completed`, berisi `id`, `name`, `role`, `permissions`, `modules`, `required_actions`, `active_work` dan tujuan API. Tanpa sesi → 401. Home biasa saat onboarding/pending → 403. Opsi `target_type`/`target_id` menjalankan pemeriksaan akses tujuan tambahan. [Session controller][be-login] · [Pemetaan UI/API PoC](../feasibility/FRONTEND_BACKEND_INTEGRATION.md#pemetaan-login--onboarding--home) |
| **FND-03 · Logout** | Kembali ke Login dan buang data privat dari state UI. | `POST /api/portal/logout` mencabut perangkat dan mengakhiri sesi → 204. Permintaan Home berikutnya → 401. [Session controller][be-login] |

Route Portal development memerlukan profil Laravel lokal, loopback, SQLite, sesi database dan opt-in development Admin/Portal. Izin tiap aksi diperiksa controller dan layanan akses. Catatan historis onboarding memuat kontrak awal `/api/auth/onboarding` dengan `department_id`. Jalur `/api/auth/*` pada snapshot backend memakai gerbang fixture khusus testing. Untuk semantik cookie, 419, konflik, dan bentuk error yang harus dibekukan, ikuti laporan integrasi dan kontrak di repo pemilik saat tersedia. [Blueprint dan riwayat onboarding][onboarding-notes] · [Route Portal][be-routes] · [Route fixture autentikasi][be-fixture-routes] · [Gerbang development][be-gate] · [Request, response dan error](../feasibility/FRONTEND_BACKEND_INTEGRATION.md#request-response-dan-error)

## Data dan implementasi

| Data | Tanggung jawab dan hubungan |
|---|---|
| Identitas dan profil | `auth_identities` menautkan identitas provider ke `users`. Akun menyimpan nama dan referensi divisi. `departments` memberi kode yang dipakai untuk keputusan onboarding. Katalog development memakai seeder sintetis. [Migrasi identitas][be-identity] · [Migrasi katalog][be-departments] · [Seeder development][be-seeder] |
| Onboarding, persetujuan dan akses | `onboarding_states`, `creative_approval_requests`, `user_roles`, dan `creative_memberships` membedakan progres, keputusan, role, dan keanggotaan. Penolakan awal menghapus record akun terkait dan menyisakan hasil berumur terbatas di `portal_onboarding_rejections`, dikaitkan lewat hash token sesi tunggu. [Migrasi onboarding][be-schema-onboarding] · [Hasil penolakan][be-rejections] · [Onboarding controller][be-onboarding] |
| Sesi dan audit | `sessions` menyimpan sesi Laravel. `account_device_sessions` melacak perangkat dan `auth_audit_events` mencatat peristiwa autentikasi. Pembacaan status/Home setelah selesai onboarding dapat merotasi sesi terbatas dan token perangkat. [Migrasi sesi Laravel][be-schema-sessions] · [Migrasi perangkat dan role][be-schema-devices] · [PortalSession][be-session] |

## Bukti pengujian dan tingkat penerimaan

| Tingkat | Temuan dan batas |
|---|---|
| **Terimplementasi · prototipe aktif** | App Router mempunyai Login, Onboarding, Status, dan Home. Dokumen dan source frontend menunjukkan state presentasi dan perpindahan lokal. Identitas, data profil, approval, dan otorisasi server belum terhubung pada checkout ini. [Navigasi prototipe][fe-nav] · [App Router][fe-routes] |
| **Terimplementasi · feature tests backend development** | Tes memeriksa prioritas identitas lokal dan stabilitas akun sintetis, validasi nama/divisi, submit idempoten, penolakan Home saat terbatas, izin dan slot review, rollback saat penyimpanan gagal, serta hasil penolakan yang hanya terlihat pada sesi terkait. [Tes login][be-login-test] · [Tes onboarding dan persetujuan][be-onboarding-test] |
| **Bukti historis · PoC browser** | Salinan frontend static export dengan Laravel loopback, SQLite dan identitas sintetis membuktikan Login → Onboarding non-Creative → Home, refresh, CSRF fallback lewat probe, dan logout. Untuk pemohon Creative, browser membuktikan `pending` bertahan setelah reload dan Home tetap 403. [Laporan PoC](../feasibility/FRONTEND_BACKEND_INTEGRATION.md#bukti-poc-terisolasi) |
| **Bukti historis · persetujuan lewat HTTP** | Setelah Admin dev menyetujui pemohon `pending`, sesi pemohon membuka Home sebagai `creative_designer` dan cookie terbatas lama ditolak. Transisi otomatis di browser setelah keputusan belum dibuktikan. Probe pembanding mode production memberi 404 JSON pada endpoint Portal yang diuji. [Laporan PoC](../feasibility/FRONTEND_BACKEND_INTEGRATION.md#bukti-poc-terisolasi) |
| **Bukti historis · M1-ACCEPT** | Receipt melaporkan regresi lokal SQLite 150 tes/3.826 asersi dan 68 migrasi, termasuk G01 dengan provider sintetis dan katalog lokal. Penerimaan penuh M1 masih terbuka. [Receipt lokal][receipt] |

### Checkpoint Login, Home, dan Account

Project Owner menyatakan empat area berikut sudah sesuai harapan pada checkpoint ini. Revisi acuan checkpoint adalah frontend `fce7ea9` dan backend staging `0fc0105`. Pengukuran browser di bawah berasal dari putaran sebelumnya dengan akun fixture Portal. Cakupan checkpoint terbatas pada empat area ini.

| Area | Perilaku yang ditinjau |
|---|---|
| `/login` | Bootstrap CSRF dimulai saat Login dibuka. Login berhasil menuju Home dan memulai verifikasi sesi sambil halaman dimuat. |
| `/` | Home menunggu sesi terverifikasi. Saat koneksi tersendat, spinner tetap tampil dan pemeriksaan diulang otomatis. Sesi yang ditolak mengarah ke Login. |
| `/account` | My Profile menampilkan identitas dan data profil dari Laravel melalui sesi Portal yang sama. |
| `/account/settings` | Profile, Security, dan Preferences berbagi padding bawah 32 px plus safe area bila ada. Membuka Preferences mempertahankan tema aktif. Di desktop mulai 1400 px, logo Crea berada 64 px dari kiri dengan atau tanpa hamburger dan padding kanan Navbar sama-sama 64 px. Hamburger tetap sejajar dengan rail SideNav saat diciutkan. |

Enam putaran Chrome per lingkungan memakai desktop 1440 × 900 dan mobile 390 × 844. POST login memerlukan 231–285 ms di Laravel lokal dengan MariaDB 10.5.29 dan 459–562 ms di Laravel cPanel. Waktu dari submit sampai Home tampil adalah 0,75–0,87 detik secara lokal dan 1,17–16,19 detik lewat cPanel. Uji koneksi langsung ke cPanel juga mengalami timeout sebelum TCP terbentuk. Angka ini adalah sampel development dengan akun fixture.

Frontend development kembali memakai Laravel staging cPanel. Rilis backend dari `main` melewati GitHub Actions dan cron auto-pull. Beri jeda awal 1–2 menit, lalu konfirmasi revisi yang sudah ditarik di Gitweb cPanel sebelum mengukur. Validasi akun Doran asli, hasil static export, dan kesiapan produksi tetap berada pada gerbang pengujian masing-masing. [Panduan gateway staging](../../frontend/CLOUD_PREVIEW.md#api-laravel-staging) · [Detail Account Settings](../../frontend/docs/features/account.md) · [Panduan rilis backend](../../backend/README.md#target-cpanel)

Setelah beralih kembali ke cPanel, uji HTTP melalui Next.js menerima `204` untuk CSRF dan logout serta `200` untuk login, sesi, Home, profil, perangkat, riwayat masuk, dan preferensi. CSRF memakan 17,60 detik dari klien dengan 227 ms di Laravel. POST login memakan 556 ms di Laravel pada sampel ini.

## Setelah onboarding · lifecycle akun

**Usulan · FND-03.** Cakupan profil, perangkat, suspend/resume, perpindahan, resign dan reaktivasi memerlukan izin yang mengikuti status terkini. Review pemilik proses menentukan relasi delegasi, serah tugas, pemulihan dan histori yang dapat dibaca. Tes development memeriksa pencabutan sesi saat suspend, prasyarat resign/reaktivasi dan scope reviewer. [PRD Fondasi][lifecycle-prd] · [Route lifecycle][lifecycle-routes] · [Tes onboarding dan lifecycle][be-onboarding-test] · [KD-03–05](../OPEN_DECISIONS.md#kd-03--sesi-dan-pemulihan-akun)

## Keputusan terbuka dan bukti yang dibutuhkan

- **Identitas dan akun.** Pemilik Doran, IT Security dan pemilik kebijakan perlu mengesahkan ID stabil, atribut termasuk nama, provisioning dan kegagalan provider, serta lifecycle sesi/perangkat dan recovery. Bukti berikutnya adalah kontrak provider dan uji resmi berizin. [KD-03](../OPEN_DECISIONS.md#kd-03--sesi-dan-pemulihan-akun) · [KD-06](../OPEN_DECISIONS.md#kd-06--kontrak-identitas-doran)
- **Onboarding dan izin.** Pemilik proses/data perlu menetapkan katalog, validasi dan koreksi profil, hasil penolakan dan retensinya, reviewer rutin, slot, serta pencabutan akses. Sertakan bukti grant, penolakan dan pencabutan. [KD-04](../OPEN_DECISIONS.md#kd-04--matriks-otorisasi-dan-hierarki) · [KD-05](../OPEN_DECISIONS.md#kd-05--katalog-dan-aturan-onboarding)
- **Home dan integrasi.** Project Owner dan pemilik repo perlu menetapkan URL, state browser termasuk keputusan Creative saat halaman tunggu terbuka, kontrak konsumsi, dan cakupan UAT. Pemilik Portal menetapkan katalog dan perbedaan visibilitas/aktivasi. Uji dari checkout aktif dan staging sesuai gerbang, termasuk 401/403, CSRF dan Home setelah logout. [KD-02](../OPEN_DECISIONS.md#kd-02--cakupan-pilot-dan-uat) · [KD-07](../OPEN_DECISIONS.md#kd-07--url-produk-dan-kontrak-uiapi) · [KD-12](../OPEN_DECISIONS.md#keputusan-modul) · [Gerbang B2–B5](../ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi)

## Detail UX onboarding dan keputusan pemeriksa

**Usulan FND-02.** Jika provider memberi nama, tampilkan untuk koreksi yang diizinkan. Jika nama tidak tersedia, tampilkan langkah nama terlebih dahulu. Validasi divisi aktif dengan ID/kode dari katalog, bukan label tampilan. Kontak wajib mengikuti validasi yang disetujui. Saat gagal validasi, pertahankan input yang aman dan tampilkan field yang harus diperbaiki. Pemohon Creative pending melihat status umum dan arahan menghubungi Leader tanpa rincian kontak personal, serta kembali ke permohonan yang sama saat login ulang. Blueprint tidak membuka aksi tarik ulang atau pindah divisi pada state ini. Pengujian transisi keputusan pada browser perlu mencakup approval otomatis dan layar hasil penolakan tanpa refresh.

**Keputusan UX tercatat 10 Desember 2026.** Antrean, detail, dan aksi Creative Approvals memakai view bersama di dashboard Manajer/SPV dan Admin, dengan izin berbeda. Tautan dari Home dan notifikasi menuju section sesuai role. Tidak ada route frontend persetujuan independen dalam rancangan ini. Ini membahas penempatan view. URL dashboard pada blueprint, URL prototipe, dan kontrak produk perlu dibaca sesuai [KD-07](../OPEN_DECISIONS.md#kd-07--url-produk-dan-kontrak-uiapi). [Blueprint onboarding][onboarding-notes]

Untuk aturan setelah login dan perubahan status, gunakan [Izin, sesi, dan lifecycle akun](portal-akses-dan-lifecycle-akun.md). Skenario acceptance domain mencakup direct link sebelum onboarding selesai, retry setelah respons hilang, tidak ada role/slot yang valid, penolakan yang hanya terlihat pada sesi terkait, dan hilangnya akses segera setelah role dicabut.

[prd-portal]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#fondasi-portal-dan-main-app
[auth-notes]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Fondasi%20Portal/Autentikasi%20dan%20Sesi.md
[onboarding-notes]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Fondasi%20Portal/Onboarding%20dan%20Persetujuan%20Creative.md
[home-notes]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Main%20App/Home%20dan%20Navigasi%20Portal.md
[guide-access]: https://github.com/anjskurniawan/creative-universe-guidebook/blob/4a4ea09d1107e49d1cbc495714c9dcfe67d59840/Fondasi%20Portal/Peran%20dan%20Hak%20Akses.md
[notes-access]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Fondasi%20Portal/Peran%20dan%20Hak%20Akses.md
[wireframe]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/frontend-wireframes/ROUTE-TREE.md
[receipt]: https://github.com/anjskurniawan/creative-universe-app/blob/1ccbc48bc232bd84a708ce2e4e95d908cf3bf7ca/docs/planning/backend/BACKEND_EXECUTION_PROGRESS.md#audit-penerimaan-lokal-m1-accept
[fe-nav]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/features/prototype-navigation.md
[fe-dd]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/decisions/DD-005-role-based-home.md
[fe-home]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/src/components/Home/Home.tsx
[fe-routes]: https://github.com/Creative-Universe-App/frontend/tree/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/src/app
[fe-onboarding]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/features/onboarding.md
[be-routes]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L67-L84
[be-fixture-routes]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L430-L462
[be-gate]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Http/Middleware/RequireDevelopmentAdmin.php
[be-provider]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Providers/AppServiceProvider.php#L16-L22
[be-login]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Http/Controllers/Auth/PortalSessionController.php
[be-onboarding]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Http/Controllers/Auth/PortalOnboardingController.php
[be-session]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Portal/PortalSession.php
[be-access]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Portal/PortalAccountAccess.php
[be-login-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/DevelopmentPortalLoginTest.php
[be-onboarding-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/DevelopmentPortalOnboardingTest.php#L269-L372
[be-approval-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/DevelopmentPortalOnboardingTest.php#L292-L334
[be-identity]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_05_090100_create_account_identity_schema.php
[be-departments]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_05_090000_create_departments_table.php
[be-seeder]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/seeders/DevelopmentDepartmentSeeder.php
[be-schema-onboarding]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_05_090300_create_fixture_onboarding_schema.php
[be-rejections]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_05_091700_extend_portal_onboarding.php
[be-schema-sessions]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/0001_01_01_000000_create_users_table.php
[be-schema-devices]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_05_090200_create_local_portal_session_schema.php

[lifecycle-prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#fondasi-portal-dan-main-app
[lifecycle-routes]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L85-L132
