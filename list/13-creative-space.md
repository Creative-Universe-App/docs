# Creative Space

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Anggota Creative, SPV, manajer, admin dan pemegang grant HRD.

**Ketergantungan** — ADM-011, ADM-018, bukti ODCS, KD-15. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Mulai dengan direktori dan profil kerja. Sahkan rubrik serta periode penilai sebelum memakai data nyata. Bandingkan rekaman laporan dengan task yang berubah sesudah terbit.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| CSP-001 | P0 | Detail rapor | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-002 | P1 | Ringkasan rapor | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-003 | P1 | PDF | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-004 | P0 | Draft assessment bulanan | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-005 | P0 | Terbitkan snapshot | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-006 | P1 | Koreksi setelah terbit | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-007 | P0 | Direktori anggota | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-008 | P0 | Showcase anggota | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-009 | P1 | Foto anggota | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-010 | P1 | Koreksi nama Creative | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-011 | P1 | Work profile | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-012 | P0 | Histori membership | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-013 | P0 | Presensi dan skor HRD | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-014 | P0 | Bukti Design, Video dan Foto | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| CSP-015 | P1 | Penilaian lintas periode | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **CSP-001** — Pemilik dan penilai melihat bagian sesuai izin.
- **CSP-002** — Sembunyikan detail HRD dari rekan.
- **CSP-003** — Unduhan memakai versi laporan yang sah.
- **CSP-004** — Uji rubrik, kolaborasi, performa dan hak isi per bagian.
- **CSP-005** — Dua penerbitan bersamaan tidak mengubah hasil terkunci.
- **CSP-006** — Pertahankan versi asal dan alasan.
- **CSP-007** — Tampilkan keanggotaan aktif berdasarkan scope.
- **CSP-008** — Batasi informasi sesuai pembaca.
- **CSP-009** — Tinjau akses foto saat keanggotaan berakhir.
- **CSP-010** — Perubahan diaudit dan konsisten dengan akun.
- **CSP-011** — Sinkronkan jabatan serta availability dari sumber internal.
- **CSP-012** — Periode tidak hilang karena mutasi atau resign.
- **CSP-013** — Periksa grant aktif, nilai negatif, kosong dan nol.
- **CSP-014** — Buktikan kontribusi sesuai periode dan assignment saat penerbitan.
- **CSP-015** — Sahkan kasus mutasi, penilai pengganti dan konflik edit bersamaan.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[creative-space.php](../../backend/routes/portal/creative-space.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| CSP-001 | `GET /creative-space/reports/{member}/{period}` | 🔒 |
| CSP-002 | `GET /creative-space/reports/{member}/{period}/summary` | 🔒 |
| CSP-003 | `GET /creative-space/reports/{member}/{period}/pdf` | 🔒 |
| CSP-004 | `PUT /creative-space/assessments/{member}/{period}` | 🔒 |
| CSP-005 | `POST /creative-space/assessments/{member}/{period}/publish` | 🔒 |
| CSP-006 | `POST /creative-space/assessments/{member}/{period}/correct` | 🔒 |
| CSP-007 | `GET /creative-space/directory` | 🔒 |
| CSP-008 | `GET /creative-space/showcase/{member}` | 🔒 |
| CSP-009 | `GET /creative-space/showcase/{member}/photo` | 🔒 |
| CSP-010 | `PATCH /creative-space/showcase/{member}/name` | 🔒 |
| CSP-011 | `PUT /creative-space/showcase/{member}/work-profile` | 🔒 |
| CSP-012 | `GET /creative-space/membership-history/{member}` | 🔒 |

## Sumber dan bukti

[creative-space.md](../knowledge/creative-space.md) · [CreativeSpace](../../backend/app/Services/CreativeSpace) · [PublishCreativeAssessment.php](../../backend/app/Services/CreativeSpace/PublishCreativeAssessment.php) · [CreativeSpace](../../backend/app/Http/Controllers/Portal/CreativeSpace) · [CreativeSpace](../../backend/tests/Feature/Portal/CreativeSpace)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
