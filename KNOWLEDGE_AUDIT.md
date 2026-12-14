# Knowledge Discovery & Audit Creative Universe

**Snapshot lokal · 14 Desember 2026**

## 1. Executive summary

Creative Universe dirancang sebagai portal internal PT Doran Sukses Indonesia untuk menyatukan permintaan pekerjaan Creative, pelacakan progres, review, dan penyerahan hasil. Cakupannya juga mencakup penilaian tim, pekerjaan Retail, dan pengumpulan respons Form. PRD menetapkan keberhasilan melalui keterlacakan pekerjaan, keputusan yang tercatat, dan kesesuaian laporan dengan kejadian sumber. Target adopsi dan performa kuantitatif masih menunggu baseline operasional. Bukti · `legacy/project-notes@011b0c7`, `Creative Universe/PRD Creative Universe.md`.

- **Frontend aktif adalah prototipe fungsional.** Navigasi, Home berbasis persona, akun, Messages, Notifications, dashboard, dan Crea AI memiliki implementasi UI. Role dan akun menggunakan state prototipe. Penelusuran `frontend/src` tidak menemukan client yang menghubungkan UI tersebut ke `/api/portal`. Bukti · `frontend@c8254a4`, `docs/PROJECT_CONTEXT.md`, `src/app/provider.tsx`, `src/providers/`, `src/components/CreaAI/useCreaAI.ts`.
- **Backend aktif memuat checkpoint development yang konkret.** Seluruh tree Git `backend@138ab9e` identik dengan subtree `backend/` di `legacy/creative-universe-app@1ccbc48`. Checkpoint legacy melaporkan penerimaan lokal. Kode aktif masih membatasi kelompok endpoint Portal ke lingkungan development tertentu. Bukti · tree `ddf01f09b015ddd5832bd0d9f7618cc6dafeeed8`, `app/Http/Middleware/RequireDevelopmentAdmin.php`, dan `docs/planning/backend/BACKEND_EXECUTION_PROGRESS.md` di repository legacy tersebut.
- **Batas rilis masih terbuka.** Pada snapshot audit, `docs` dan `production` belum memiliki commit. Static export dan cPanel terdokumentasi sebagai target, sedangkan checkout frontend aktif belum menetapkan `output: "export"`. Audit belum memverifikasi deployment, integrasi frontend–backend, atau kontrak resmi identitas Doran. Bukti · `frontend@c8254a4`, `next.config.ts`, `docs/PROJECT_CONTEXT.md`, dan `backend@138ab9e`, `README.md`.

## 2. Repository inventory

Pada snapshot audit, semua repository berada pada branch lokal `main` dan tidak memiliki perubahan lokal terdeteksi. Kolom file menghitung path terlacak pada snapshot. SHA pendek di bawah menjadi rujukan snapshot untuk temuan yang tidak mencantumkan revisi lain.

| Repository lokal | `origin` di GitHub | HEAD | File terlacak |
|---|---|---|---:|
| `docs` | `Creative-Universe-App/docs` | Belum ada commit | 0 |
| `frontend` | `Creative-Universe-App/frontend` | `c8254a4` | 561 |
| `backend` | `Creative-Universe-App/backend` | `138ab9e` | 222 |
| `production` | `Creative-Universe-App/production` | Belum ada commit | 0 |
| `legacy/Creative-Universe` | `anjskurniawan/Creative-Universe` | `6d18fc0` | 2.606 |
| `legacy/creative-universe-app` | `anjskurniawan/creative-universe-app` | `1ccbc48` | 480 |
| `legacy/creative-universe-guidebook` | `anjskurniawan/creative-universe-guidebook` | `4a4ea09` | 165 |
| `legacy/CreativeUniverse-APP` | `anjskurniawan/CreativeUniverse-APP` | `833ae19` | 83 |
| `legacy/creativeuniverse-platform` | `anjskurniawan/creativeuniverse-platform` | `e1e4fba` | 96 |
| `legacy/project-notes` | `anjskurniawan/project-notes` | `45a4c75` | 2.874 |

Delapan repository berisi commit selaras dengan ref `origin/main` yang tersimpan lokal. Pada `docs` dan `production`, `main` belum memiliki commit dan `origin/main` belum tersedia secara lokal. Folder induk dan `legacy/` tidak memiliki `.git` sendiri.

## 3. Project evolution

| Periode | Evolusi yang dapat dibuktikan |
|---|---|
| Juni–September 2026 | `CreativeUniverse-APP@833ae19` memuat aplikasi Laravel awal dengan skema produk, varian, dan generator pricetag. `creativeuniverse-platform@e1e4fba` mendokumentasikan pemisahan frontend Next.js dan API Laravel serta target static export. `Creative-Universe@6d18fc0` menyimpan jejak restrukturisasi frontend dan domain seperti KV Retail, ODDS, dan Creative Report. Urutan tanggal ini belum membuktikan alih kode langsung di antara tiga repository. Bukti · `database/migrations/`, `docs/architecture/overview.md`, dan `docs/frontend/component-tree-migration.md` pada repository masing-masing. |
| 30 November–5 Desember | Commit `942bbc8` ada dalam riwayat guidebook dan `project-notes`. Merge `358bfe8` merekam penggabungan riwayat guidebook ke `project-notes`. Commit `ff29bb1` kemudian mencatat reset stack dan menjadi pin Guidebook untuk penerimaan backend. Pin ini tersedia dalam riwayat lokal `project-notes`, sementara clone `creative-universe-guidebook` berhenti di snapshot lain. Bukti · `legacy/project-notes@358bfe8`, `@ff29bb1`, dan catatan `M1-ACCEPT` di `legacy/creative-universe-app@1ccbc48`. |
| 7–14 Desember | `creative-universe-app@1ccbc48` memublikasikan checkpoint backend development. Tree backend yang sama muncul di commit awal `backend@138ab9e`. Frontend aktif mempunyai riwayat sendiri sejak `41d1068`, mendokumentasikan konteks prototipe yang disetujui pada `89d4f6f`, lalu memperbarui Home pada `c8254a4`. Kesamaan tree membuktikan kesamaan isi backend pada kedua snapshot. Riwayat eksekusi dan penerimaan tetap berada di repository legacy. |

## 4. Knowledge inventory dan source mapping

| Topik | Sumber utama untuk dibaca dan dibandingkan |
|---|---|
| Visi, objektif, kebutuhan bisnis | `legacy/project-notes@011b0c7`, `Creative Universe/PRD Creative Universe.md` untuk tujuan dan kebutuhan produk. `frontend@c8254a4`, `docs/PROJECT_CONTEXT.md` untuk mandat dan batas prototipe UI. |
| Proses, modul, peran, izin | `legacy/project-notes@45a4c75`, `Creative Universe/Fondasi Portal/`, `Main App/`, `ODCS/`, `Creative Space/`, `Retail Store/`, dan `Form/` sebagai spesifikasi produk. Bandingkan matriks peran dengan `backend@138ab9e`, `app/Services/Portal/PortalAccountAccess.php`, `app/Services/Messages/PortalMessageAccess.php`, dan `app/Services/Design/PortalDesignRequestAccess.php` untuk aturan pada kode. |
| Arsitektur, stack, operasi | `frontend@c8254a4`, `package.json` dan `next.config.ts`, `backend@138ab9e`, `composer.json`, `bootstrap/app.php` dan `README.md`, serta target di `legacy/project-notes@45a4c75`, `Creative Universe/Teknis dan Pengujian/Spesifikasi Teknis dan Deployment.md`. |
| Database, kontrak API, migrasi | `legacy/project-notes@45a4c75`, `Creative Universe/Skema Database/` dan `Teknis dan Pengujian/Pemetaan Database Lama Creative Universe.md` untuk katalog dan konteks migrasi. `backend@138ab9e`, `routes/`, controller, migration, dan test untuk kontrak yang terlihat di kode. |
| Desain, UI/UX, komponen | `frontend@c8254a4`, `docs/system/`, `docs/decisions/`, `docs/features/`, `component-notes/`, dan `src/components/`. `legacy/creative-universe-app@1ccbc48`, `frontend-wireframes/ROUTE-TREE.md` untuk rancangan perjalanan pengguna. `legacy/Creative-Universe@6d18fc0`, `docs/frontend/` untuk alasan dan riwayat restrukturisasi. |
| Workflow, governance, pengetahuan, agent | `frontend@c8254a4`, `AGENTS.md` dan `docs/PROJECT_CONTEXT.md` mencatat aturan kontribusi dan cara membaca dokumentasi frontend. Master plan, task registry, progress tracker, dan receipt di `legacy/creative-universe-app@1ccbc48`, `docs/planning/backend/` merekam eksekusi historis. `legacy/project-notes@45a4c75`, `Workflow/FigToCode/` dan `Setup Agent/Hermes Agent/00. Index/Profile Registry.md` menyimpan proses dan profil historis. |

## 5. Current implementation state

**Frontend.** Manifest menyatakan Next.js 16.5.0, React 19.3.1, Spectrum 2, Spectrum AI, dan React Aria. Keputusan `DD-001`, `DD-002`, dan `DD-003` menjelaskan pemilihan Spectrum, styling hibrida, dan grid adaptif. `Layout.tsx` memperlihatkan tiga varian frame yang dirujuk oleh `DD-065` dan `DD-068`. `PrototypeRoleProvider.tsx` menyimpan persona di `sessionStorage`. `useCreaAI.ts` menyimulasikan respons dengan timer. Itu membuktikan perilaku yang dinyatakan di source. QA visual, browser, dan aksesibilitas masih belum diverifikasi dalam audit ini. Bukti · `frontend@c8254a4`, `package.json`, `src/components/Layout/Layout.tsx`, `src/providers/PrototypeRoleProvider.tsx`, `src/components/CreaAI/useCreaAI.ts`.

**Backend.** Manifest menyatakan PHP 8.5, Laravel 13, dan Sanctum. Bootstrap mendaftarkan `/up` sebagai health endpoint. Kelompok `/api/portal` terdaftar terutama di `routes/web.php` dan melewati gerbang development yang mensyaratkan lingkungan lokal, SQLite, dan sesi database. Kelompok fixture terpisah disyaratkan berjalan di lingkungan testing dengan opt-in. Container mendaftarkan adapter Doran sintetis/development. Kode dan test menunjukkan pemeriksaan akses server berdasarkan akun, peran, cakupan objek, dan tindakan. Empat persona UI belum dapat dipakai sebagai matriks izin backend. Bukti · `backend@138ab9e`, `bootstrap/app.php`, `routes/web.php`, `app/Http/Middleware/`, `app/Providers/AppServiceProvider.php`, dan `app/Services/Portal/PortalAccountAccess.php`.

| Area | Bukti yang dicocokkan pada `backend@138ab9e` |
|---|---|
| Fondasi Portal | Route akun, onboarding, dan sesi ↔ migration `2026_12_05_090100_create_account_identity_schema.php` (`users`, `auth_identities`) ↔ `LocalPortalSessionTest.php`, yang memuat skenario rotasi sesi, pergantian perangkat, dan penegakan role terkini. |
| Main App | Route Messages, Notifications, Support, dan dashboard ↔ controller Portal serta migration percakapan ↔ `FixtureConversationTest.php`, yang memuat skenario isolasi lampiran, retry, dan pesan yang tetap terbaca setelah kegagalan sinyal. Ini sejalan dengan pemisahan akses percakapan yang dijelaskan dalam `project-notes`, `Main App/Percakapan Langsung dan Grup Task.md`. |
| ODCS Design | Route draft hingga review, revisi, dan handoff ↔ `PortalDesignRequestAccess.php`, `design_requests`, dan `design_request_allocations` ↔ `FixtureDesignExecutionTest.php` untuk SLA, pengalihan, dan rating. Cocok dengan tahapan yang dicatat pada `project-notes`, `ODCS/Design/Alur Design ODCS.md` pada tingkat alur. |
| ODCS Foto dan Video | Route agenda, intake, output, dan moodboard ↔ controller Portal dan `production_outputs` ↔ `FixtureVideoTest.php` dan `FixturePhotoTest.php` untuk persetujuan brief, review, dan penerimaan hasil. Cakupan endpoint fixture dan Portal perlu dipetakan terpisah sebelum dipakai sebagai kontrak UI. |
| Creative Space | Route assessment dan report ↔ `creative_assessments` dan `creative_assessment_reports` ↔ `FixtureAssessmentTest.php` untuk akses penerbitan dan pembekuan versi bukti. Aturan penilaian operasional masih memerlukan konfirmasi bisnis. |
| Retail Store | Route katalog, pembukaan, dan tugas KV ↔ `retail_kv_tasks` dan `retail_kv_events` ↔ `FixtureRetailTest.php` untuk vendor, akses Content Creator, pencabutan akses berkas, dan pembatalan. |
| Form | Route draft, respons, dan akses publik ↔ `portal_form_versions` dan `portal_form_responses` ↔ `FixtureFormTest.php` untuk versi immutable, keunikan respons, dan pemisahan izin baca dengan ekspor. Ini menguatkan sebagian aturan pada `project-notes`, `Form/Respons dan Akses Form.md`. |

Tracker legacy mencatat **150 tes, 3.826 asersi, dan 68 migrasi** lulus pada penerimaan lokal dengan SQLite. Kesamaan tree membuat hasil historis tersebut relevan untuk snapshot kode aktif. Audit ini membaca receipt dan source test tanpa menjalankan ulang tes. Bukti · `legacy/creative-universe-app@1ccbc48`, `docs/planning/backend/BACKEND_EXECUTION_PROGRESS.md`, bagian `M1-ACCEPT`.

## 6. Information conflicts dan redundancies

| Temuan | Bukti dan implikasi |
|---|---|
| **Duplikasi guidebook dengan versi yang menyimpang.** | Setelah prefiks `Creative Universe/` disetarakan, **165 path Markdown** berpasangan. **40** blob identik, **125** berbeda, dan **17** Markdown tambahan berada di `project-notes`. Contoh versi berbeda mencakup `Fondasi Portal/Peran dan Hak Akses.md`. PRD dan `Main App/Pemicu Notifikasi Lintas Modul.md` termasuk tambahan. Perbedaan blob dapat berupa perubahan format maupun substansi. Status otoritas perlu diperiksa per topik. Bukti · `legacy/creative-universe-guidebook@4a4ea09` dan `legacy/project-notes@45a4c75`. |
| **Referensi repository frontend tertinggal dari workspace.** | `frontend/docs/PROJECT_CONTEXT.md` masih mencantumkan repository pendukung dan nama target lama. Remote lokal menunjukkan empat repository organisasi, dan backend aktif sudah berisi implementasi. Pembagian otoritas antara dokumen produk legacy, catatan desain frontend, dan repository organisasi perlu dikonfirmasi. Bukti · `frontend@c8254a4`, `docs/PROJECT_CONTEXT.md`, dan inventory Git pada bagian 2. |
| **README backend berbeda dengan registrasi route aktual.** | `backend@138ab9e`, `README.md` mengarahkan pembaca ke `routes/api.php` untuk route aplikasi. File itu hanya memuat komentar placeholder. Route Portal terdaftar di `routes/web.php` dan file yang dimuatnya. README tersebut belum dapat dijadikan peta kontrak API. |
| **Kontrak URL dan Home berbeda menurut konteks sumber.** | Wireframe mengusulkan `/` untuk tamu dan `/home` untuk akun aktif, serta menandai slug sebagai usulan UX. Prototipe memakai `/` untuk Home dan `/login` untuk simulasi login. Dalam dokumen Home frontend yang sama, komposisi desktop review **5:7** muncul bersama deskripsi **4:8** dari desain sebelumnya. Kode saat audit memakai **5:7**. Bukti · `legacy/creative-universe-app@1ccbc48`, `frontend-wireframes/ROUTE-TREE.md`, serta `frontend@c8254a4`, `docs/features/prototype-navigation.md`, `docs/features/home-role-personalization.md`, dan `src/components/Home/Home.tsx`. |
| **Kontrak deployment lama berbeda dengan baseline aktif.** | `legacy/Creative-Universe@6d18fc0`, `docs/architecture/overview.md` menyebut `/api/v1/health`. Backend aktif memakai `/up` dan `/api/portal`. Dokumen cPanel legacy menjelaskan static export, sementara frontend aktif belum menetapkan mode ekspor pada `next.config.ts`, meski dua rute attention sudah mendeklarasikan `generateStaticParams`. Alur build dan kontrak URL produksi masih memerlukan verifikasi. |
| **Tracker backend memuat beberapa status dalam satu file.** | Bagian penerimaan terbaru mencatat hasil `M1-ACCEPT`, sedangkan tabel di bawahnya masih memuat baris `IN PROGRESS`. Gunakan bagian, tanggal, dan snapshot sebagai konteks setiap klaim status. Bukti · `legacy/creative-universe-app@1ccbc48`, `docs/planning/backend/BACKEND_EXECUTION_PROGRESS.md`. |

## 7. Historical dan obsolete information

- **Pertahankan sebagai bukti historis.** Skema katalog dan pricetag Juni, dokumen restrukturisasi komponen September, wireframe lintas modul, riwayat penggabungan Guidebook, serta receipt milestone menjelaskan asal kebutuhan dan perubahan implementasi. Kesamaan nama fitur seperti KV atau pricetag belum membuktikan kontinuitas kode atau data.
- **Tandai usang untuk baseline aktif.** `/api/v1/health` pada dokumentasi monorepo lama tidak cocok dengan bootstrap backend aktif. Komposisi Home **4:8** telah tergeser pada snapshot UI yang diaudit. Status awal pekerjaan dalam tracker perlu selalu disertai checkpoint agar tidak terbaca sebagai status sekarang.
- **Simpan konteks governance.** `legacy/creativeuniverse-platform@e1e4fba` mendokumentasikan alur commit/push otomatis. `legacy/Creative-Universe@6d18fc0` mendokumentasikan workflow dan skills agent. `legacy/project-notes@45a4c75` menyimpan profil Hermes dan workflow FigToCode. Ketiganya menunjukkan pendekatan yang pernah dirancang atau digunakan. Penerapan dan persetujuannya untuk workspace organisasi saat ini belum terverifikasi.

## 8. Knowledge gaps

- **Kontrak lintas repository.** Tidak ditemukan spesifikasi OpenAPI/Swagger yang terlacak pada `backend`, atau client Portal pada source frontend yang disaring. Path, payload, error, CSRF, sesi, dan event masih perlu ditelusuri per alur dari route, controller, dan test ke layar yang mengonsumsinya.
- **Matriks izin yang dapat diaudit.** PRD membedakan role utama, relasi ke objek, dan izin tambahan seperti Assessment HRD. UI mengelompokkan persona untuk preview, sementara backend memiliki aturan per domain. Belum ditemukan matriks aktif yang menghubungkan aksi, status objek, cakupan data, dan test penolakan lintas modul.
- **Model data operasional.** Katalog historis dan migration tersedia. Skema database yang benar-benar dijalankan di lingkungan target, hasil rekonsiliasi data lama, dan pengecualian migrasi belum terverifikasi.
- **Bukti rilis dan operasi.** Belum ada artefak terlacak di `production` untuk release assembly, topologi target, rollback, atau persetujuan go/no-go. Bukti penerimaan backend lokal, QA browser frontend, dan penerimaan pengguna perlu dipertahankan sebagai jenis bukti yang berbeda.
- **Kepemilikan dan status sumber.** Belum ada baseline pengetahuan terpusat yang mencatat sumber yang disahkan per topik, pemilik keputusan, serta dokumen yang diganti atau perlu ditinjau.

## 9. Unresolved decisions

| Keputusan untuk review | Bukti dan batas |
|---|---|
| Cakupan pilot, urutan rilis, penanggung jawab penerimaan, dan data lama yang dibawa | PRD bagian *Migrasi dan penerimaan* dan keputusan `OD-02` mengajukan pilot bertahap. Persetujuan rilis aktif belum ditemukan. |
| Kontrak resmi Doran, kebijakan sesi dan pemulihan akun, serta katalog divisi | `OD-03`, `OD-05`, dan `OD-06` mencatat pertanyaan kebijakan dan integrasi. Adapter development dan test sesi membuktikan perilaku lokal pada cakupannya. |
| Hosting, origin/cookie, kapasitas berkas, worker, scheduler, pemulihan, dan penyampaian event | `OD-07`/`OD-08`, spesifikasi deployment, serta README backend mencatat prasyarat. Kapabilitas hosting dan topologi target belum diuji. |
| Parameter bisnis dan data | PRD masih mengangkat SLA, kuota dan kalender, pembanding Retail, serta retensi dan notifikasi Form. Receipt Creative Space juga memisahkan formula resmi dan sumber presensi dari perilaku development. |
| Kontrak integrasi UI–API dan URL produk | Route tree legacy, UI aktif, dan backend memakai konteks route berbeda. Belum ditemukan persetujuan atas pemetaan layar, URL final, dan kontrak sesi yang akan menghubungkan keduanya. |

Sumber keputusan · `legacy/project-notes@011b0c7`, `Creative Universe/PRD Creative Universe.md`, serta `legacy/creative-universe-app@1ccbc48`, `docs/planning/backend/BACKEND_OPEN_DECISIONS.md` dan `BACKEND_EXECUTION_PROGRESS.md`. Status historis `OPEN` perlu diperiksa ulang per keputusan. Beberapa bagian implementasi lokal sudah memiliki bukti yang lebih baru daripada daftar awal.

## 10. Recommendations untuk Knowledge Architecture

1. **Tetapkan otoritas per topik.** Gunakan PRD dan keputusan berpersetujuan untuk intent produk, kode dan test pada commit tertentu untuk kondisi implementasi, serta deployment record untuk kondisi operasional. Pertahankan rujukan sumber saat sebuah klaim berpindah tempat.
2. **Mulai dari alur yang melintasi paling banyak batas.** Untuk Fondasi Portal dan satu alur request ODCS Design, petakan kebutuhan → aktor dan izin → layar → endpoint → data → test → status penerimaan. Gunakan hasilnya untuk menguji apakah bukti cukup sebelum memperluas pemetaan.
3. **Review perbedaan sebelum konsolidasi.** Prioritaskan versi Guidebook yang menyimpang pada akses, lifecycle akun, route, dan data. Tandai salinan identik dengan referensi yang sama dan pertahankan catatan yang menambah keputusan atau konteks.
4. **Pisahkan persetujuan dari status pengerjaan.** Catat pemilik keputusan, cakupan, tanggal, sumber, dan syarat penutupan. Pertahankan pembedaan antara demo UI, penerimaan lokal, integrasi provider, dan penerimaan produksi saat mengutip tracker.

## 11. Audit coverage dan limitations

Audit menginventarisasi **10 repository dan 7.087 path terlacak**. Pemeriksaan isi dilakukan secara terarah pada spesifikasi produk, keputusan dan pedoman frontend, route, controller, otorisasi, migration, test per modul, catatan penerimaan, serta sampel governance dan workflow dari keenam repository legacy. Validasi ulang meliputi kesamaan tree backend, hubungan commit guidebook, perbandingan blob Markdown, penelusuran route, dan pemeriksaan ulang SHA serta status Git.

Inventaris mencakup seluruh repository lokal. Penelaahan isi tidak mencakup setiap file atau commit. Yang belum diperiksa secara menyeluruh mencakup lampiran visual dan referensi Figma, seluruh profil dan skill Hermes, cabang nonaktif di luar penelusuran provenance, serta semua cabang perilaku controller dan test. Sumber eksternal seperti GitHub issues/PR, kontrak provider Doran, data produksi, dan lingkungan cPanel belum diperiksa. File sensitif, dependencies, generated files, build artifacts, dan cache dikecualikan. Build, migrasi, tes, dan deployment tidak dijalankan.

Selama audit, SHA dan status Git kesepuluh repository sama pada pemeriksaan akhir. Tidak ada file yang dibuat, diubah, dipindahkan, atau dihapus selama pengumpulan dan validasi bukti. Tidak ada konfigurasi agent, skill, MCP, atau skrip legacy yang diaktifkan. Laporan ini dipublikasikan setelah audit selesai.
