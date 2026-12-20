# Help and Support

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Pelapor tanpa sesi, pelapor login, petugas dan pimpinan.

**Ketergantungan** — MSG-029, NTF-008, KD-10, KD-12. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Fitur produk terakhir. Bedakan bantuan login dari tiket reguler. Komponen pelapor masih berupa prototype dan rute /support dijeda. Klaim dan pengalihan perlu dua petugas untuk pengujian.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| SUP-001 | P0 | Lapor masalah login | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| SUP-002 | P0 | Antrean login | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-003 | P0 | Detail referensi login | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-004 | P1 | Penugasan tiket login | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-005 | P0 | Kirim laporan reguler | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| SUP-006 | P0 | Tiket saya | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| SUP-007 | P0 | Antrean petugas | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-008 | P1 | Ringkasan tiket | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-009 | P0 | Detail tiket | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| SUP-010 | P1 | Unduh lampiran privat | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-011 | P0 | Klaim dan buka chat | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-012 | P0 | Transisi status | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-013 | P1 | Alih petugas | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-014 | P1 | Permintaan handoff | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-015 | P1 | Pencarian panduan | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| SUP-016 | P1 | Follow-up login | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| SUP-017 | P1 | Buka ulang tiket reguler | ✅ | ⬜ | 🟡 | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **SUP-001** — Kirim kontak tanpa password dan tanpa membuka antrean privat.
- **SUP-002** — Batasi pemeriksa dan pisahkan tiket reguler.
- **SUP-003** — Kontak hanya terlihat oleh pihak yang ditugaskan.
- **SUP-004** — Uji assign dan request-handoff sesuai kewenangan.
- **SUP-005** — Validasi fitur, ringkasan, deskripsi, langkah dan satu lampiran.
- **SUP-006** — Tampilkan hanya tiket pelapor, bertahan setelah reload.
- **SUP-007** — Penolakan akses langsung dari pelapor.
- **SUP-008** — Jumlah per status sesuai antrean dan scope.
- **SUP-009** — Periksa akses terkini dan informasi status.
- **SUP-010** — Tolak petugas lama setelah transfer.
- **SUP-011** — Dua klaim bersamaan hanya menghasilkan satu petugas dan satu thread.
- **SUP-012** — Uji open, processing, waiting dan resolved beserta hak tulis.
- **SUP-013** — Gunakan thread yang sama, cabut akses petugas lama.
- **SUP-014** — Lacak alasan dan keputusan penerima.
- **SUP-015** — Tautan benar sesuai fitur, hasil kosong jelas.
- **SUP-016** — Catat tindakan manual, status dan pembukaan ulang.
- **SUP-017** — Sahkan syarat reopen dan kesinambungan chat.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[support.php](../../backend/routes/portal/support.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| SUP-001 | `POST /support/login-tickets` | 🔒 |
| SUP-002 | `GET /support/login-queue` | 🔒 |
| SUP-003 | `GET /support/login-queue/{reference}` | 🔒 |
| SUP-004 | `POST /support/login-queue/{reference}/{action}` | 🔒 |
| SUP-005 | `POST /support/tickets` | 🔒 |
| SUP-006 | `GET /support/tickets` | 🔒 |
| SUP-007 | `GET /support/tickets/queue` | 🔒 |
| SUP-008 | `GET /support/tickets/summary` | 🔒 |
| SUP-009 | `GET /support/tickets/{ticket}` | 🔒 |
| SUP-010 | `GET /support/tickets/{ticket}/attachment` | 🔒 |
| SUP-011 | `POST /support/tickets/{ticket}/claim` | 🔒 |
| SUP-012 | `PATCH /support/tickets/{ticket}/status` | 🔒 |
| SUP-013 | `POST /support/tickets/{ticket}/assignment` | 🔒 |
| SUP-014 | `POST /support/tickets/{ticket}/handoff-request` | 🔒 |
| SUP-015 | `GET /support/guides` | 🔒 |

## Sumber dan bukti

[main-app-komunikasi-dan-dukungan.md](../knowledge/main-app-komunikasi-dan-dukungan.md) · [support.md](../../frontend/docs/features/support.md) · [Support](../../frontend/src/components/Support) · [LoginSupport](../../frontend/src/components/Login/Form/LoginSupport) · [Support](../../backend/app/Services/Support) · [Support](../../backend/tests/Feature/Portal/Support)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
