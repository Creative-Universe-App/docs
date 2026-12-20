# Fondasi antarmuka

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Semua pengguna, termasuk pengguna keyboard.

**Ketergantungan** — KD-07, B2. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Catatan modul** — Gunakan skenario awal di [Roadmap](ROADMAP.md#qa-dari-awal). Rekam permintaan berulang dan pergeseran konten sebelum mengoptimalkan.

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
