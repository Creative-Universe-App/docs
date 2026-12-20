# Profil dan pengaturan

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Pemilik akun sesuai sumber identitas.

**Ketergantungan** — AUT-004, KD-03, KD-04. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Uji /account dan /account/settings dengan role berbeda. Perubahan password memerlukan profil khusus dan dikecualikan oleh middleware staging.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| ACC-001 | P0 | My Profile | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-002 | P1 | Ubah atribut profil | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-003 | P1 | Katalog divisi | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-004 | P1 | Pindah divisi sendiri | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-005 | P1 | Baca foto privat | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-006 | P1 | Tambah atau ganti foto | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-007 | P1 | Hapus foto | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-008 | P0 | Ganti sandi lokal | ✅ | ✅ | ✅ | 🔒 | ⬜ |
| ACC-009 | P1 | Baca preferensi | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-010 | P1 | Simpan tema | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-011 | P0 | Sesi perangkat | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-012 | P0 | Cabut satu perangkat | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-013 | P0 | Akhiri semua sesi | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-014 | P1 | Riwayat login | ✅ | ✅ | ✅ | ✅ | ⬜ |
| ACC-015 | P1 | Tata letak Settings | 🟡 | ✅ | ➖ | ➖ | ⬜ |
| ACC-016 | P2 | Pilihan bahasa | 🟡 | 🟡 | 🟡 | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **ACC-001** — Profil baca saja cocok dengan akun aktif.
- **ACC-002** — Nama atau WhatsApp mengikuti izin, nilai bertahan setelah reload.
- **ACC-003** — Hanya muat pilihan pada tab dan akun yang perlu.
- **ACC-004** — Segarkan akses setelah pindah, tolak transfer ilegal.
- **ACC-005** — Navbar dan profil konsisten sesudah reload.
- **ACC-006** — Validasi berkas, pertahankan foto lama bila gagal.
- **ACC-007** — Avatar cadangan tampil di seluruh shell.
- **ACC-008** — Periksa izin, sandi lama dan pencabutan sesi sesuai profil.
- **ACC-009** — Muat tema akun aktif saat dibutuhkan.
- **ACC-010** — Light, Dark dan Auto (mengikuti sistem) bertahan lintas perangkat.
- **ACC-011** — Bedakan sesi saat ini dari sesi lain.
- **ACC-012** — Perangkat lama kehilangan akses tanpa memutus yang lain.
- **ACC-013** — Konfirmasi lalu pastikan semua perangkat harus login ulang.
- **ACC-014** — Periksa filter sign-in, waktu dan tampilan kosong.
- **ACC-015** — Tombol kanan, ruang bawah dan scroll Security aman saat keyboard muncul.
- **ACC-016** — Tombol bahasa masih nonaktif dan API hanya menerima id, putuskan kebutuhan bahasa tambahan.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[account.php](../../backend/routes/portal/account.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| ACC-004 | `PATCH /account/department` | Diizinkan |
| ACC-005 | `GET /account/photo` | Diizinkan |
| ACC-006 | `POST /account/photo` | Diizinkan |
| ACC-007 | `DELETE /account/photo` | Diizinkan |
| ACC-001 | `GET /account` | Diizinkan |
| ACC-002 | `PATCH /account` | Diizinkan |
| ACC-008 | `POST /account/password` | 🔒 |
| ACC-009 | `GET /account/preferences` | Diizinkan |
| ACC-003 | `GET /account/departments` | Diizinkan |
| ACC-010 | `PUT /account/preferences` | Diizinkan |
| ACC-011 | `GET /account/devices` | Diizinkan |
| ACC-012 | `DELETE /account/devices/{device}` | Diizinkan |
| ACC-013 | `POST /account/logout-all` | Diizinkan |
| ACC-014 | `GET /account/history` | Diizinkan |

## Sumber dan bukti

[account.md](../../frontend/docs/features/account.md) · [AccountData.tsx](../../frontend/src/components/Account/AccountData.tsx) · [Settings](../../frontend/src/components/Account/Settings) · [Preferences.tsx](../../frontend/src/components/Account/Settings/Preferences.tsx) · [Account](../../backend/app/Http/Controllers/Portal/Account) · [Account](../../backend/tests/Feature/Portal/Account)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
