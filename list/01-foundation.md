# Fondasi antarmuka

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Semua pengguna, termasuk pengguna keyboard.

**Ketergantungan** — KD-07, B2. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Catatan modul** — Gunakan skenario awal di [Roadmap](ROADMAP.md#tahap-01). Rekam permintaan berulang dan pergeseran konten sebelum mengoptimalkan.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| FND-001 | P0 | AppShell bersama | ✅ | ✅ | ➖ | ➖ | ⬜ |
| FND-002 | P0 | Logo dan hamburger | ✅ | ✅ | ➖ | ➖ | ⬜ |
| FND-003 | P0 | Drawer dan popover responsif | ✅ | ✅ | ➖ | ➖ | ⬜ |
| FND-004 | P1 | SideNav adaptif | ✅ | ✅ | ➖ | ➖ | ⬜ |
| FND-005 | P0 | Skeleton per data | ✅ | ✅ | ➖ | ➖ | ⬜ |
| FND-006 | P0 | Progress dan tombol Spectrum | ✅ | ✅ | ➖ | ➖ | ⬜ |
| FND-007 | P0 | Bootstrap sesi dan profil | ✅ | ✅ | ✅ | ✅ | ⬜ |
| FND-008 | P0 | Pemisahan cache akun | ✅ | ✅ | ✅ | ✅ | ⬜ |
| FND-009 | P1 | Tema dan viewport | ✅ | ✅ | ➖ | ➖ | ⬜ |
| FND-010 | P1 | Layout halaman | ✅ | ✅ | ➖ | ➖ | ⬜ |
| FND-011 | P1 | Daftar bersama | ✅ | ✅ | ➖ | ➖ | ⬜ |
| FND-012 | P0 | Pemulihan jaringan | 🟡 | 🟡 | ✅ | 🟡 | ⬜ |
| FND-013 | P1 | Aksesibilitas lintas halaman | ✅ | 🟡 | ➖ | ➖ | ⬜ |
| FND-014 | P2 | Performa lintas viewport | ✅ | 🟡 | ➖ | ➖ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **FND-001** — Pindah antarhalaman tanpa memuat ulang dokumen atau me-reset navbar.
- **FND-002** — Logo dan tombol navigasi yang sesuai dengan tata letak tersedia sebelum data profil kembali.
- **FND-003** — Tutup dengan Back atau Escape dan pulihkan fokus.
- **FND-004** — Uji peralihan antara overlay dan panel samping, termasuk pengaturan lebar dan mode ringkas saat tersedia.
- **FND-005** — Label, jarak header dan navigasi tetap saat data lambat.
- **FND-006** — Indikator sejak submit valid sampai selesai, cegah klik ganda.
- **FND-007** — Bandingkan reload dengan navigasi internal, hindari fetch ganda.
- **FND-008** — Logout dan ganti akun tanpa menampilkan profil sebelumnya.
- **FND-009** — Periksa kontras Light, Dark dan Auto (mengikuti sistem) serta safe area.
- **FND-010** — Uji header-only dan header-side. Pastikan area gulir mengikuti tata letak tanpa scroll ganda.
- **FND-011** — Avatar, badge, section dan tindakan tetap konsisten antarpermukaan.
- **FND-012** — Bedakan offline, sesi ditolak, data kosong dan server lambat di semua rute.
- **FND-013** — Audit urutan fokus, pembaca layar, zoom, kontras dan target sentuh.
- **FND-014** — Catat waktu sesi, transfer gambar, JS awal dan respons input per rute dan ukuran viewport.

## Sumber dan bukti

[mobile-performance.md](../../frontend/docs/features/mobile-performance.md) · [COMPONENT_REGISTRY.md](../../frontend/docs/system/COMPONENT_REGISTRY.md) · [LAYOUT_GUIDELINES.md](../../frontend/docs/system/LAYOUT_GUIDELINES.md) · [README.md](../../frontend/docs/decisions/README.md) · [layout.tsx](../../frontend/src/app/%28portal%29/layout.tsx) · [Layout](../../frontend/src/components/Layout) · [Navbar](../../frontend/src/components/Navbar) · [portalBootstrap.ts](../../frontend/src/lib/portalBootstrap.ts) · [providers](../../frontend/src/providers)

[Daftar sumber teknis dan profil](README.md#bukti)

### QA tahap 01, urutan 1 · 20 Desember 2026

Chrome DevTools MCP pada Chromium headless. Frontend `c668c82`, backend `5843bef`, Portal development lokal dengan SQLite terisolasi. Peran awal pengunjung tanpa sesi, dengan data sintetis. Pemeriksa pelaksana Codex. Penerimaan pemilik masih terbuka.

| ID | Skenario dan hasil |
|---|---|
| FND-006 | Lulus untuk `/login`. Pada Slow 3G, indikator tampil dan tombol nonaktif pada pemeriksaan pertama setelah submit. Klik ganda menghasilkan satu `POST /api/portal/login` per percobaan. Diuji pada 390×844, 768×1024, 1280×800, 1440×900, dan 1920×1080 CSS px. |
| FND-013 | Keyboard di kelima ukuran mengikuti Username → Password → Show password → Sign in. Enter memicu validasi. Form tetap muat dan hanya satu tombol submit tampil pada kedua sisi breakpoint 640, 768, 1024, 1280, dan 1536 px. Audit pembaca layar dan cakupan lintas halaman masih terbuka. |

Lihat hasil validasi input dan temuan P0 submit sebelum hidrasi di [Login dan sesi](02-authentication.md#qa-tahap-01-urutan-1--20-desember-2026).

### QA tahap 01, urutan 3 · 20 Desember 2026

Frontend `bd95db5` dan backend `5843bef`, development lokal dengan SQLite sementara dan satu akun admin sintetis (`root`). Chromium headless melalui Chrome DevTools MCP. Alur Home → My profile → Settings → Home diuji di 390×844, 768×1024, 1280×800, 1440×900, dan 1920×1080 CSS px pada koneksi normal dan Slow 3G.

| ID | Skenario dan hasil |
|---|---|
| FND-001–002 | Kesepuluh putaran tetap pada dokumen yang sama. Pada sampel tiap halaman, navbar tetap setinggi 56 px dan tidak ada overflow horizontal. Posisi logo mengikuti ruang tombol navigasi di Settings lalu kembali saat keluar. Logo membawa pengguna ke Home. Pada pemeriksaan awal setelah login, konten Home sempat terlihat sebelum navbar tersedia. Durasi dan keterulangan belum diukur. |
| FND-003–004 | Menu Account tampil sebagai drawer pada 390 px dan popover pada 1440 px. Escape menutup keduanya dan mengembalikan fokus ke tombol Account. Back dari Settings kembali ke Account di kedua ukuran dan kondisi jaringan. Drawer navigasi Settings dapat dibuka di mobile. Escape mengembalikan fokus ke hamburger. Panel desktop dapat diciutkan dan dibuka kembali. |
| FND-005 | Profil yang sudah dimuat tetap tampil ketika berpindah rute. Tidak ada skeleton profil pada sampel navigasi dengan cache terisi. Pada pembukaan langsung Account di 1440×900 dengan Slow 3G, skeleton tampil sebelum request profil selesai, dengan logo tersedia dan tinggi navbar tetap 56 px. |
| FND-007 | Setelah sesi dan profil dimuat di Home, perpindahan rute tidak menambah `GET /api/portal/session` atau `GET /api/portal/account`. Log Laravel merekam dua request masing-masing ke devices, history, dan preferences pada pembukaan Settings pertama dalam mode development. Dampak pada build produksi belum diverifikasi. |
| FND-006, FND-008 | Uji indikator submit tercatat pada [urutan 1](#qa-tahap-01-urutan-1--20-desember-2026). Isolasi cache lintas akun mengikuti urutan 4. |

Pemeriksa pelaksana Codex. Penerimaan pemilik masih terbuka.

**Uji ulang FND-007 (frontend `17a5d52`, backend `5843bef`).** Uji Chrome DevTools dengan akun sintetis lokal mencatat tepat satu GET `200` untuk masing-masing Devices, History, dan Preferences pada pembukaan pertama Settings di 390×844 dengan koneksi normal serta 1440×900 dengan Slow 3G. Back/Forward pada mobile dan perpindahan ke panel Security serta Preferences pada desktop tidak menambah request tersebut. Lint, pemeriksaan TypeScript dan build produksi frontend lulus.

### Pelengkap QA 01.04 pada viewport lg

Chrome DevTools MCP pada Chromium headless 1152×800 CSS px, frontend `ff27bb1` dan backend `5843bef`. Portal development loopback dengan SQLite sementara dan akun admin lokal sintetis `root`. Pemeriksa pelaksana Codex.

| ID | Skenario dan hasil |
|---|---|
| FND-001–002 | Pada koneksi normal dan Slow 3G, Home, Account, dan Settings berpindah dalam dokumen yang sama. Navbar tetap setinggi 56 px, tombol Account tetap di posisi yang sama, dan tidak ada overflow horizontal pada sampel. Back dari Settings kembali ke Account, lalu logo dari Account membuka Home. |
| FND-002, FND-004 | **Temuan terbuka.** Home → Account → Settings, ciutkan sidebar dengan Hide menu labels, buka kembali dengan Show menu labels, lalu klik logo Creative Universe. Browser tetap di `/account/settings` pada koneksi normal dan Slow 3G. Tautan memiliki tujuan `/` dan dapat dijangkau penunjuk pada inspeksi. Pada uji pembanding tanpa mengubah sidebar, logo membuka Home baik setelah Settings dibuka dari Account maupun dari menu Account di Home. |
| FND-003–004 | Menu Account tampil sebagai popover. Escape menutup menu dan mengembalikan fokus ke tombol Account. Sidebar Settings dapat diciutkan dan dibuka kembali. |
| FND-005 | Pada pembukaan langsung Account di Slow 3G, sampel awal menampilkan skeleton. Skeleton hilang setelah profil siap tanpa perubahan ukuran navbar atau posisi logo. Saat profil sudah ada di cache, skeleton Account tidak tampil. |

### Uji ulang logo Settings pada 01.04

Frontend `ae26947`, backend `5843bef`. Log Chromium sebelum perbaikan menunjukkan klik diarahkan ke elemen HTML saat View Transition pembukaan sidebar aktif. Perbaikan mempertahankan transisi lebar desktop dan menonaktifkan snapshot View Transition pada frame dengan sidebar desktop. Setelah sidebar diciutkan dan dibuka kembali, satu klik logo membuka Home pada 1152×800 di koneksi normal dan Slow 3G. Back kembali ke Settings lalu Account. Dokumen tetap sama, navbar tetap setinggi 56 px, dan sampel halaman tidak mengalami overflow horizontal. Lint, TypeScript, dan build produksi frontend lulus. Pengukuran urutan render navbar tetap dilacak di 01.10.
