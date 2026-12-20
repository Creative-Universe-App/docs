# Home dan navigasi

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Member, Creative, SPV, manajer, admin.

**Ketergantungan** — AUT-004, ONB-003, KD-07, KD-12. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Hubungkan proyeksi Home per bagian. Home saat ini memetakan role sesi dan memakai konfigurasi lokal untuk isi workspace. Periksa tautan ke halaman yang dijeda sebelum mengaktifkan shortcut.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| HOM-001 | P0 | Proyeksi Home Portal | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| HOM-002 | P0 | Pemilihan tampilan per role | ✅ | ✅ | ✅ | ✅ | ⬜ |
| HOM-003 | P1 | Sapaan responsif | ✅ | ✅ | ➖ | ➖ | ⬜ |
| HOM-004 | P0 | Launcher aplikasi | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| HOM-005 | P1 | Shortcut dan kartu request | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| HOM-006 | P1 | Daftar pekerjaan atau permintaan | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| HOM-007 | P1 | Operational Attention | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| HOM-008 | P1 | Attention dan detail | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| HOM-009 | P1 | Upcoming | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| HOM-010 | P2 | App Showcase | ✅ | ✅ | ➖ | ➖ | ⬜ |
| HOM-011 | P1 | Explorer | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| HOM-012 | P0 | Lanjutkan tujuan awal | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| HOM-013 | P1 | Shortcut dashboard | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| HOM-014 | P1 | Masuk Crea AI | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **HOM-001** — Pakai daftar modul dan izin terbaru dari server.
- **HOM-002** — Uji seluruh pemetaan role sesi dan penolakan role tidak dikenal.
- **HOM-003** — Pastikan sapaan dengan nama panjang tetap terbaca saat lebar viewport berubah.
- **HOM-004** — Bedakan terlihat, aktif dan diizinkan saat role berganti.
- **HOM-005** — Buka form yang sesuai, hilangkan jalan buntu.
- **HOM-006** — Urutan dan View all mengikuti sumber pengguna.
- **HOM-007** — Tampilkan tindakan wajib dengan tujuan yang sah.
- **HOM-008** — Tinjau dua URL detail yang dijeda, pilih URL kanonis.
- **HOM-009** — Agenda milik pengguna mengikuti periode dan zona waktu.
- **HOM-010** — Tampilkan kartu sesuai role saat ruang mencukupi. Hindari memuat media saat kartu disembunyikan.
- **HOM-011** — Aktifkan hanya tujuan yang dapat diakses.
- **HOM-012** — Cek izin objek lagi setelah login dan hindari aksi otomatis.
- **HOM-013** — Admin dan pimpinan menuju halaman yang benar.
- **HOM-014** — Hindari tautan ke halaman yang masih dijeda.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[auth.php](../../backend/routes/portal/auth.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| HOM-001 | `GET /home` | Diizinkan |

## Sumber dan bukti

[main-app.md](../knowledge/main-app.md) · [home-role-personalization.md](../../frontend/docs/features/home-role-personalization.md) · [app-showcase.md](../../frontend/docs/features/app-showcase.md) · [Home](../../frontend/src/components/Home) · [PrototypeRoleProvider.tsx](../../frontend/src/providers/PrototypeRoleProvider.tsx) · [PortalHomeProjection.php](../../backend/app/Services/Portal/PortalHomeProjection.php) · [Home](../../backend/tests/Feature/Portal/Home)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
