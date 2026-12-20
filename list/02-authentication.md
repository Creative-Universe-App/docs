# Login dan sesi

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Pengunjung, admin lokal, akun Doran.

**Ketergantungan** — FND-007, KD-03, KD-06, B3. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Uji dua jalur login dengan identitas uji berizin dan pastikan akun lokal tidak dialihkan ke provider saat password salah. Kontrak identitas resmi tetap terbuka.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| AUT-001 | P0 | Persiapan CSRF | ✅ | ✅ | ✅ | ✅ | ⬜ |
| AUT-002 | P0 | Login lokal | ✅ | ✅ | ✅ | ✅ | ⬜ |
| AUT-003 | P0 | Login melalui adapter Doran | ✅ | ✅ | ✅ | ✅ | ⬜ |
| AUT-004 | P0 | Baca sesi | ✅ | ✅ | ✅ | ✅ | ⬜ |
| AUT-005 | P0 | Logout perangkat | ✅ | ✅ | ✅ | ✅ | ⬜ |
| AUT-006 | P0 | Tujuan setelah login | ✅ | ✅ | ✅ | ✅ | ⬜ |
| AUT-007 | P1 | Input bertahap | ✅ | ✅ | ➖ | ➖ | ⬜ |
| AUT-008 | P0 | Pembatasan percobaan | ✅ | 🟡 | ✅ | 🟡 | ⬜ |
| AUT-009 | P0 | Batas sesi perangkat | 🟡 | 🟡 | ✅ | 🟡 | ⬜ |
| AUT-010 | P0 | Pemulihan sesi Home | ✅ | ✅ | ✅ | ✅ | ⬜ |
| AUT-011 | P0 | Identitas produksi | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| AUT-012 | P1 | Pemulihan akun | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **AUT-001** — Token kedaluwarsa dipulihkan sebelum submit berikutnya.
- **AUT-002** — Sesi valid, kredensial salah ditolak dan identitas lokal didahulukan.
- **AUT-003** — Bedakan kredensial salah, kegagalan provider dan akun baru.
- **AUT-004** — Reload tidak mengubah state maupun role.
- **AUT-005** — Back tidak membuka data privat dan kegagalan logout bisa diulang.
- **AUT-006** — Periksa completed, onboarding_required dan pending.
- **AUT-007** — Uji tampilkan sandi, validasi dan koreksi username.
- **AUT-008** — Uji respons throttle tanpa membocorkan keberadaan akun.
- **AUT-009** — Uji dua login bersamaan pada slot terakhir serta sesi yang dicabut.
- **AUT-010** — Offline menunda retry, sesi ditolak kembali ke login.
- **AUT-011** — Dapatkan persetujuan Doran untuk subject stabil, provisioning dan penghentian akses.
- **AUT-012** — Tetapkan verifikasi pemilik dan jalur pemulihan tanpa membocorkan rahasia.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[auth.php](../../backend/routes/portal/auth.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| AUT-001 | `GET /csrf` | Diizinkan |
| AUT-002 | `POST /login` | Diizinkan |
| AUT-004 | `GET /session` | Diizinkan |
| AUT-005 | `POST /logout` | Diizinkan |

## Sumber dan bukti

[portal-login-onboarding-home.md](../knowledge/portal-login-onboarding-home.md) · [portal-akses-dan-lifecycle-akun.md](../knowledge/portal-akses-dan-lifecycle-akun.md) · [login.md](../../frontend/docs/features/login.md) · [Login](../../frontend/src/components/Login) · [portalSession.ts](../../frontend/src/lib/portalSession.ts) · [Doran](../../backend/app/Services/Doran) · [Development](../../backend/app/Services/Development) · [Auth](../../backend/tests/Feature/Portal/Auth)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
