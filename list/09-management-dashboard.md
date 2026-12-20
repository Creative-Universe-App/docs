# Dashboard pimpinan

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Manajer dan SPV sesuai scope.

**Ketergantungan** — ADM-001, ONB-007, KD-04, KD-12. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Pulihkan halaman management setelah scope server tersedia. Tampilkan bagian belum terhubung secara eksplisit. Isi modul yang baru tersedia di tahap berikutnya dijadwalkan ulang bersama modul pemilik.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| MGT-001 | P0 | Ringkasan tim aktif | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| MGT-002 | P0 | Supervisi Design | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| MGT-003 | P1 | Antrean keputusan | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| MGT-004 | P1 | Tautan antrean tiket | ✅ | 🟡 | ✅ | ⬜ | ⬜ |
| MGT-005 | P1 | Filter anggota dan periode | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| MGT-006 | P1 | Catatan kerja lintas aplikasi | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| MGT-007 | P1 | Preview assessment | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| MGT-008 | P1 | Aktivitas sub-aplikasi | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **MGT-001** — Hitung anggota sesuai role, periode dan cakupan aktual.
- **MGT-002** — Baca saja dan jumlah konsisten dengan daftar.
- **MGT-003** — Cek kembali hak dan status saat menuju objek.
- **MGT-004** — Ringkasan sesuai izin, detail mengikuti SUP-007.
- **MGT-005** — Filter memakai data aktual, pergantian persona tidak memberi izin.
- **MGT-006** — Tunjukkan sumber dan waktu data terakhir.
- **MGT-007** — Patuhi batas ringkasan dan detail HRD.
- **MGT-008** — Bedakan sumber gagal, tidak tersedia dan kosong.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[operations.php](../../backend/routes/portal/operations.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| MGT-001 | `GET /dashboard/leadership` | 🔒 |
| MGT-002 | `GET /dashboard/leadership/design` | 🔒 |

## Sumber dan bukti

[main-app.md](../knowledge/main-app.md) · [dashboards.md](../../frontend/docs/features/dashboards.md) · [Dashboard](../../frontend/src/components/Dashboard) · [Operations](../../backend/app/Http/Controllers/Portal/Operations) · [Operations](../../backend/tests/Feature/Portal/Operations)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
