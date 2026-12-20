# Onboarding dan persetujuan

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Pemohon Creative dan non-Creative, pemeriksa sesuai hierarki.

**Ketergantungan** — AUT-004, KD-04, KD-05. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Utamakan jalur pending hingga keputusan. API pemeriksa belum diizinkan pada staging. Dashboard Admin memakai antrean yang sama.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| ONB-001 | P0 | Status dan katalog divisi | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ONB-002 | P0 | Kirim profil awal | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ONB-003 | P0 | Jalur non-Creative | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ONB-004 | P0 | Jalur Creative | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ONB-005 | P0 | Pemantauan keputusan | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ONB-006 | P0 | Kembali ke login | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ONB-007 | P0 | Antrean pemohon | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| ONB-008 | P0 | Detail kandidat | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ONB-009 | P0 | Setujui role dan slot | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ONB-010 | P0 | Tolak permohonan | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ONB-011 | P1 | Koreksi nama acuan | ✅ | 🟡 | ✅ | 🟡 | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **ONB-001** — Hanya divisi aktif dan nama acuan muncul.
- **ONB-002** — Validasi nama, divisi, WhatsApp dan arahkan ke langkah yang salah.
- **ONB-003** — Kirim ulang tidak menggandakan akun dan Home terbuka.
- **ONB-004** — Tahan akses Home selama pending termasuk setelah reload.
- **ONB-005** — Periksa interval 15 detik, penolakan, persetujuan dan sesi habis.
- **ONB-006** — Cabut sesi menunggu sebelum navigasi, tampilkan retry bila gagal.
- **ONB-007** — Pemeriksa hanya melihat kandidat dalam cakupan.
- **ONB-008** — Akses langsung dari pemeriksa di luar cakupan ditolak.
- **ONB-009** — Dua pemeriksa bersamaan hanya menghasilkan satu keanggotaan.
- **ONB-010** — Tidak ada hak aktif dan hasil terikat sesi pemohon.
- **ONB-011** — Perbedaan format diterima, nama yang tidak berkaitan ditolak.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[auth.php](../../backend/routes/portal/auth.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| ONB-001 | `GET /onboarding` | Diizinkan |
| ONB-002 | `POST /onboarding` | Diizinkan |
| ONB-007 | `GET /creative-approvals` | 🔒 |
| ONB-008 | `GET /creative-approvals/{candidate}` | 🔒 |
| ONB-009 | `POST /creative-approvals/{candidate}/decision` | 🔒 |

## Sumber dan bukti

[portal-login-onboarding-home.md](../knowledge/portal-login-onboarding-home.md) · [onboarding.md](../../frontend/docs/features/onboarding.md) · [Onboarding](../../frontend/src/components/Onboarding) · [Auth](../../backend/app/Http/Controllers/Portal/Auth) · [OnboardingTest.php](../../backend/tests/Feature/Portal/Auth/OnboardingTest.php)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
