# ODCS Foto

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Pengorder, PIC moodboard, fotografer, manajer.

**Ketergantungan** — VID-011–016, KD-14. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Gunakan intake, agenda VID-001–004 dan output VID-005–009 yang sama. Uji khusus Foto agar keputusan moodboard tidak mengikuti aturan dua ACC Video.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| PHT-001 | P0 | Riwayat moodboard | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| PHT-002 | P0 | Kirim moodboard | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| PHT-003 | P0 | Tugaskan PIC | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| PHT-004 | P0 | ACC atau revisi moodboard | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| PHT-005 | P0 | Kesiapan sesi Foto | 🟡 | ⬜ | ✅ | ⬜ | ⬜ |
| PHT-006 | P1 | Selesai sesi dan hasil Foto | ✅ | ⬜ | 🟡 | ⬜ | ⬜ |
| PHT-007 | P1 | Delegasi dan perubahan kru | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **PHT-001** — Kembalikan versi tiap request Foto.
- **PHT-002** — Simpan versi baru saat ada koreksi.
- **PHT-003** — Pastikan PIC aktif sebelum menyiapkan materi.
- **PHT-004** — Pengorder hanya memutuskan versi terkini.
- **PHT-005** — Tolak agenda tanpa moodboard aktif yang disetujui.
- **PHT-006** — Konfirmasi alur Portal dari sesi sampai hasil diterima, jangan tutup task saat sesi berakhir.
- **PHT-007** — Sahkan kewenangan, konflik jadwal dan riwayat penggantian.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[photo.php](../../backend/routes/portal/odcs/photo.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| PHT-001 | `GET /odcs/production/requests/{production}/moodboards` | 🔒 |
| PHT-002 | `POST /odcs/production/requests/{production}/moodboards` | 🔒 |
| PHT-003 | `PUT /odcs/production/requests/{production}/moodboards/assignment` | 🔒 |
| PHT-004 | `POST /odcs/production/requests/{production}/moodboards/{version}/decision` | 🔒 |

## Sumber dan bukti

[odcs-video-foto.md](../knowledge/odcs-video-foto.md) · [Photo](../../backend/app/Http/Controllers/Portal/ODCS/Photo) · [Production](../../backend/app/Services/Production) · [Production](../../backend/tests/Feature/Portal/ODCS/Production) · [ODCS](../../backend/tests/Feature/Fixtures/ODCS)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
