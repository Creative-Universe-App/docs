# Notifikasi

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Penerima event dan pemilik objek.

**Ketergantungan** — AUT-004, KD-10, KD-12. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Siapkan dua penerima dan lebih dari satu halaman event. Feed kosong tidak membuktikan tindakan mutasi. Cek perubahan pada halaman dan navbar di sesi yang sama.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| NTF-001 | P0 | Feed penerima | ✅ | ✅ | ✅ | ✅ | ⬜ |
| NTF-002 | P0 | Preview navbar dan badge | ✅ | ✅ | ✅ | ✅ | ⬜ |
| NTF-003 | P1 | Riwayat bertahap | ✅ | ✅ | ✅ | ✅ | ⬜ |
| NTF-004 | P0 | Tandai dibaca | ✅ | ✅ | ✅ | ✅ | ⬜ |
| NTF-005 | P1 | Tandai belum dibaca | ✅ | ✅ | ✅ | ✅ | ⬜ |
| NTF-006 | P1 | Dismiss | ✅ | ✅ | ✅ | ✅ | ⬜ |
| NTF-007 | P1 | Baca semua | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| NTF-008 | P0 | Buka tujuan | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| NTF-009 | P1 | Otorisasi channel privat | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| NTF-010 | P1 | Sinyal dan retry | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| NTF-011 | P1 | Pemetaan jenis event | 🟡 | ✅ | ✅ | ✅ | ⬜ |
| NTF-012 | P2 | Preview proyek | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| NTF-013 | P0 | Penanganan kegagalan | 🟡 | ✅ | ✅ | ✅ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **NTF-001** — Periksa daftar baru, kosong dan isolasi pengguna.
- **NTF-002** — Hanya unread tampil di menu, total mengikuti server.
- **NTF-003** — Load more tidak menduplikasi item ketika menu di-refresh.
- **NTF-004** — Hilangkan dari preview dan simpan setelah reload.
- **NTF-005** — Muncul lagi pada preview pengguna yang sama.
- **NTF-006** — Hilang dari feed pengguna tanpa mengubah penerima lain.
- **NTF-007** — Verifikasi count nol termasuk halaman yang belum dimuat.
- **NTF-008** — Cek akses terkini setelah role atau assignment berubah.
- **NTF-009** — Tolak channel milik akun lain.
- **NTF-010** — Kegagalan delivery tidak menggandakan event tersimpan.
- **NTF-011** — Cek onboarding, pesan, Design, produksi, Retail, Support dan fallback.
- **NTF-012** — Butuh metadata aman dari server sebelum expand di Portal.
- **NTF-013** — Uji retry baca dan mutasi gagal, jangan hilangkan item.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[notifications.php](../../backend/routes/portal/notifications.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| NTF-001 | `GET /notifications` | Diizinkan |
| NTF-007 | `POST /notifications/read-all` | Diizinkan |
| NTF-009 | `POST /notifications/broadcast-auth` | 🔒 |
| NTF-004 | `POST /notifications/{notification}/read` | Diizinkan |
| NTF-006 | `POST /notifications/{notification}/dismiss` | Diizinkan |
| NTF-008 | `POST /notifications/{notification}/open` | Diizinkan |

## Sumber dan bukti

[main-app-komunikasi-dan-dukungan.md](../knowledge/main-app-komunikasi-dan-dukungan.md) · [notifications.md](../../frontend/docs/features/notifications.md) · [notifications.api.ts](../../frontend/src/components/Notifications/notifications.api.ts) · [notifications.state.tsx](../../frontend/src/components/Notifications/notifications.state.tsx) · [Notifications](../../backend/app/Services/Notifications) · [Notifications](../../backend/tests/Feature/Portal/Notifications)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
