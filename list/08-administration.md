# Administrasi akun dan operasi

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Admin, pimpinan sesuai hierarki, pemegang izin khusus.

**Ketergantungan** — AUT-004, ONB-007, KD-03–05. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Aktifkan pembacaan daftar dan audit lebih dahulu. Setelah itu uji tiap aksi sensitif pada target yang boleh dan tidak boleh dikelola. Antrean persetujuan mengikuti ONB-007–010.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| ADM-001 | P0 | Direktori dan pencarian akun | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| ADM-002 | P1 | Admin lokal | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-003 | P0 | Reset sandi admin lain | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-004 | P0 | Detail akun | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-005 | P1 | Riwayat akses | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-006 | P0 | Suspend | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-007 | P0 | Resume | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-008 | P0 | Resign | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-009 | P0 | Reaktivasi | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-010 | P0 | Mutasi divisi | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-011 | P1 | Grant Assessment HRD | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-012 | P1 | Koreksi nama anggota | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-013 | P0 | Cabut sesi akun lain | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| ADM-014 | P0 | Dashboard admin | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| ADM-015 | P1 | Audit aktivitas | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| ADM-016 | P1 | Kesehatan database | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| ADM-017 | P1 | Monitor layanan lain | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| ADM-018 | P0 | Perubahan role Creative | 🟡 | ⬜ | ✅ | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **ADM-001** — Hanya hasil dalam hierarki yang sah.
- **ADM-002** — Pisahkan sumber akun sebelum menawarkan reset.
- **ADM-003** — Periksa izin, throttle dan sesi terdampak.
- **ADM-004** — Tolak URL target di luar cakupan.
- **ADM-005** — Perubahan memuat aktor, waktu dan alasan.
- **ADM-006** — Putus sesi dan uji jadwal berakhir.
- **ADM-007** — Pulihkan akses sah tanpa menghidupkan sesi lama.
- **ADM-008** — Nonaktifkan akses dan pertahankan histori.
- **ADM-009** — Gunakan identitas lama dan cek ulang keanggotaan.
- **ADM-010** — Tutup izin yang tidak lagi berlaku.
- **ADM-011** — Pemberian dan pencabutan berdampak pada penilaian.
- **ADM-012** — Simpan alasan dan identitas editor.
- **ADM-013** — Aksi tercatat dan sesi target segera ditolak.
- **ADM-014** — Pisahkan sumber akun gagal dari nilai nol persetujuan.
- **ADM-015** — Filter akun, akses, autentikasi, tiket, tanggal dan target.
- **ADM-016** — Bedakan baca hasil terakhir dan probe baru, rahasiakan error internal.
- **ADM-017** — Doran, scheduler, backup dan restore tetap berstatus belum dicek sampai ada bukti.
- **ADM-018** — Pertahankan histori periode dan periksa kewenangan pemberi role.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[account.php](../../backend/routes/portal/account.php) · [operations.php](../../backend/routes/portal/operations.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| ADM-001 | `GET /accounts` | 🔒 |
| ADM-002 | `GET /local-admins` | 🔒 |
| ADM-003 | `POST /accounts/{account}/reset-admin-password` | 🔒 |
| ADM-004 | `GET /accounts/{account}` | 🔒 |
| ADM-005 | `GET /accounts/{account}/history` | 🔒 |
| ADM-006 | `POST /accounts/{account}/suspend` | 🔒 |
| ADM-007 | `POST /accounts/{account}/resume` | 🔒 |
| ADM-008 | `POST /accounts/{account}/resign` | 🔒 |
| ADM-009 | `POST /accounts/{account}/reactivate` | 🔒 |
| ADM-010 | `POST /accounts/{account}/transfer` | 🔒 |
| ADM-011 | `PUT /accounts/{account}/assessment-hrd` | 🔒 |
| ADM-012 | `PATCH /accounts/{account}/name` | 🔒 |
| ADM-013 | `POST /accounts/{account}/revoke-sessions` | 🔒 |
| ADM-014 | `GET /dashboard/admin` | 🔒 |
| ADM-015 | `GET /operations/activity` | 🔒 |
| ADM-016 | `GET/POST /operations/database-health` | 🔒 |

## Sumber dan bukti

[portal-akses-dan-lifecycle-akun.md](../knowledge/portal-akses-dan-lifecycle-akun.md) · [dashboards.md](../../frontend/docs/features/dashboards.md) · [Dashboard](../../frontend/src/components/Dashboard) · [Portal](../../backend/app/Services/Portal) · [Account](../../backend/tests/Feature/Portal/Account) · [Operations](../../backend/tests/Feature/Portal/Operations)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
