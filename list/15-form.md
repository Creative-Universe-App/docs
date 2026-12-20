# Form

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Pemilik, editor, responden, pembaca, eksportir dan admin.

**Ketergantungan** — AUT-004, KD-10, KD-17. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Mulai dengan pengisian internal. Verifikasi akses definisi terbit untuk responden login, karena route public, draft dan endpoint fixture fill memiliki fungsi berbeda. Tahan publikasi eksternal sampai keputusan keamanan.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| FRM-001 | P0 | Daftar draft | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-002 | P0 | Buat form | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-003 | P0 | Buka definisi | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-004 | P0 | Builder dan revisi | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-005 | P0 | Preview dan cabang | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-006 | P0 | Publish versi | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-007 | P0 | Tutup form | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-008 | P0 | Daftar respons | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-009 | P1 | Ekspor | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-010 | P0 | Kelola akses respons | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-011 | P0 | Kirim sebagai akun | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-012 | P1 | Edit jawaban | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-013 | P1 | Hapus respons | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-014 | P1 | Buka form publik | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-015 | P1 | Submit publik | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| FRM-016 | P0 | Akses halaman pengisian login | ✅ | ⬜ | 🟡 | ⬜ | ⬜ |
| FRM-017 | P2 | Edit anonim | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| FRM-018 | P1 | Transfer owner | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| FRM-019 | P2 | Upload dan notifikasi Form | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| FRM-020 | P1 | Baca definisi historis | ✅ | ⬜ | 🟡 | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **FRM-001** — Isolasi editor dan owner.
- **FRM-002** — Simpan identitas pemilik dan mode pengisian.
- **FRM-003** — Pastikan hanya pihak berwenang mengakses draft.
- **FRM-004** — Uji teks pendek, paragraf, pilihan tunggal, ganda dan dropdown.
- **FRM-005** — Abaikan jawaban tersembunyi, preview tidak merekam respons.
- **FRM-006** — Definisi terbit tidak berubah saat draft baru diedit.
- **FRM-007** — Tolak submit dari tab lama setelah ditutup.
- **FRM-008** — Batas akses baca terpisah dari ekspor.
- **FRM-009** — Uji izin, versi data, PII dan keamanan CSV.
- **FRM-010** — Cabut izin dan ulangi unduhan.
- **FRM-011** — Periksa versi terkini dan keunikan respons lintas versi.
- **FRM-012** — Gunakan definisi asal, ID dan waktu kirim tetap.
- **FRM-013** — Tolak pengguna biasa dan periksa bukti tindakan.
- **FRM-014** — Hanya versi terbuka yang boleh dibaca.
- **FRM-015** — Tolak versi lama dan uji pembatasan trafik.
- **FRM-016** — Uji kembali ke form setelah autentikasi dan cek padanan route fill di Portal.
- **FRM-017** — Sahkan masa berlaku dan pencabutan tautan sebelum aktivasi.
- **FRM-018** — Putuskan dampak pada editor, respons dan ekspor.
- **FRM-019** — Tentukan batas file, penerima dan retensi.
- **FRM-020** — Uji akses pembaca atas definisi versi asal, endpoint versions hanya ada pada fixture.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[forms.php](../../backend/routes/portal/forms.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| FRM-001 | `GET /forms/drafts` | 🔒 |
| FRM-002 | `POST /forms/drafts` | 🔒 |
| FRM-003 | `GET /forms/drafts/{form}` | 🔒 |
| FRM-004 | `PUT /forms/drafts/{form}` | 🔒 |
| FRM-005 | `POST /forms/drafts/{form}/preview` | 🔒 |
| FRM-006 | `POST /forms/drafts/{form}/publish` | 🔒 |
| FRM-007 | `POST /forms/drafts/{form}/close` | 🔒 |
| FRM-008 | `GET /forms/{form}/responses` | 🔒 |
| FRM-009 | `GET /forms/{form}/responses/export` | 🔒 |
| FRM-010 | `PUT /forms/{form}/responses/access/{account}` | 🔒 |
| FRM-011 | `POST /forms/{form}/responses` | 🔒 |
| FRM-012 | `PUT /forms/{form}/responses/{response}` | 🔒 |
| FRM-013 | `DELETE /forms/{form}/responses/{response}` | 🔒 |
| FRM-014 | `GET /forms/{form}/public` | 🔒 |
| FRM-015 | `POST /forms/{form}/public` | 🔒 |

## Sumber dan bukti

[form.md](../knowledge/form.md) · [Forms](../../backend/app/Services/Forms) · [Forms](../../backend/app/Http/Controllers/Portal/Forms) · [Forms](../../backend/tests/Feature/Portal/Forms) · [fixture-parity.md](../../backend/docs/fixture-parity.md)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
