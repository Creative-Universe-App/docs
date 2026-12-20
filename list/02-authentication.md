# Login dan sesi

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Pengunjung, admin lokal, akun Doran.

**Ketergantungan** — FND-007, KD-03, KD-06, B3. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Catatan modul** — Kontrak identitas resmi mengikuti KD-06. Uji sandi lokal yang salah tanpa beralih ke Doran.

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

### QA tahap 01, urutan 1 · 20 Desember 2026

Chrome DevTools MCP pada Chromium headless. Frontend `c668c82`, backend `5843bef`, Portal development lokal dengan SQLite terisolasi. Peran awal pengunjung tanpa sesi, dengan data sintetis. Pemeriksa pelaksana Codex. Penerimaan pemilik masih terbuka.

| ID | Skenario dan hasil |
|---|---|
| AUT-007 | Setelah hidrasi, input kosong dan username berisi spasi menampilkan validasi tanpa `POST /api/portal/login`. Kontrol Show password dapat diaktifkan dengan keyboard. Diuji pada 390×844, 768×1024, 1280×800, 1440×900, dan 1920×1080 CSS px. |
| AUT-001 | Bootstrap CSRF menghasilkan `204`. Sesi sintetis kedaluwarsa diuji melalui proxy loopback khusus pengujian yang memilih jalur validasi token Laravel. Submit menghasilkan `419` dan pesan sesi habis. Percobaan berikutnya mengambil CSRF baru (`204`), login sukses (`200`), dan membuka Home. |
| AUT-002 | Pada profil lokal, sandi sintetis salah menghasilkan `401` dan pesan koreksi. Kredensial lokal sintetis yang valid menghasilkan `200` dan Home. **Temuan P0.** Submit saat form server sudah tampil dan handler React belum aktif menghasilkan navigasi `GET /login?username=[redacted]&password=[redacted]`. Form HTML yang dikirim server tidak menetapkan metode. Perbaikan dan hasil uji ulang tercatat di bawah. [Form login](../../frontend/src/components/Login/Form/Form.tsx) |

**Uji ulang P0 (frontend `bd95db5fe7f376371f06044d930151b546eed122`).** Form HTML menggunakan `POST` dan kedua tombol submit dinonaktifkan sampai hidrasi. Dengan JavaScript dinonaktifkan pada 390×844 dan 1440×900 CSS px, kedua kolom dapat diisi dengan data sintetis dan Enter tidak mengirim permintaan maupun menambahkan kredensial ke URL. Setelah hidrasi, sandi salah pada 390×844 menghasilkan `401` dan sandi valid pada 1440×900 menghasilkan `200` lalu membuka Home. Keduanya mengirim kredensial melalui body `POST /api/portal/login`.

Lihat [hasil layout, keyboard, dan indikator submit](01-foundation.md#qa-tahap-01-urutan-1--20-desember-2026).

### QA tahap 01, urutan 2 · 20 Desember 2026

Frontend `bd95db5` dan backend `5843bef`, Next.js dan Laravel pada loopback dengan SQLite sementara. Chromium headless 1440×900 CSS px memakai konteks browser terpisah per akun. Pengujian Doran memakai adapter HTTP terkonfigurasi dan akun uji yang diberikan pemilik. Pemeriksa pelaksana Codex.

| ID | Skenario dan hasil |
|---|---|
| AUT-002, AUT-004–006 | Sandi salah pada akun lokal sintetis menghasilkan `401`. Sandi benar menghasilkan `200` dengan status `completed`, sesi `200`, logout `204`, dan navigasi browser ke `/`. |
| AUT-003–006 | Sandi salah pada akun uji Doran menghasilkan `401 doran_rejected`. Sandi benar menghasilkan `200` dengan status `onboarding_required`, sesi `200`, logout `204`, dan navigasi browser ke `/onboarding`. Percobaan browser pertama terkena batas laju `429` setelah rangkaian uji API. Uji ulang setelah jeda berhasil. |
| AUT-006 | Navigasi browser untuk status `pending` masih terbuka. Tes backend onboarding mencakup status menunggu dengan data sintetis. Form onboarding akun Doran tidak dikirim. |

Tes backend terarah `DevelopmentPortalLoginTest|OnboardingTest` selesai dengan 299 asersi, 21 peringatan, dan tanpa asersi gagal setelah konfigurasi kunci aplikasi lokal. Bukti Doran ini berlaku untuk profil development yang diuji. Penerimaan integrasi resmi mengikuti [KD-06](../OPEN_DECISIONS.md#kd-06--kontrak-identitas-doran).

### Pelengkap QA 01.01 pada viewport lg

Chrome DevTools MCP pada Chromium headless 1152×800 CSS px. Frontend `ff27bb1`, backend `5843bef`, Portal development loopback dengan SQLite sementara dan data sintetis. Pemeriksa pelaksana Codex.

| ID | Hasil |
|---|---|
| AUT-007 | Form muat tanpa overflow horizontal. Tab mengikuti Username → Password → Show password → Sign in. Space menampilkan dan menyembunyikan sandi. Enter pada form kosong menampilkan kedua pesan validasi. Username berisi spasi ditolak. Kedua kasus tidak mengirim POST login. |
| FND-006 | Pada Slow 3G, indikator terlihat pada pemeriksaan pertama setelah submit valid dan tombol nonaktif. Klik ganda menghasilkan satu POST login dengan respons `401` untuk sandi sintetis yang salah. |
| AUT-001 | Proxy loopback memilih jalur validasi token Laravel. Setelah sesi sintetis kedaluwarsa, browser menerima dan menampilkan pesan `419`. Percobaan berikutnya mengambil token baru (`204`), login berhasil (`200`), dan membuka Home. |

Uji ulang 01.01 lulus pada profil ini. Penerimaan pemilik masih terbuka.
