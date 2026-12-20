# Retail Store

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Manajer, SPV, Designer, pemegang grant, CC dan pencatat ACC.

**Ketergantungan** — ADM-018, KD-16. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Mulai dari master cabang dan histori opening, lalu tugas KV. Pakai cabang duplikat, perubahan PIC dan revisi deadline sebagai kasus penerimaan.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| RTL-001 | P0 | Izin Branding | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-002 | P0 | Vendor | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-003 | P0 | Cari cabang | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-004 | P0 | Daftarkan cabang | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-005 | P0 | Detail cabang | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-006 | P1 | Koreksi cabang | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-007 | P1 | Histori cabang | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-008 | P0 | Timeline Branding | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-009 | P0 | Daftar opening | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-010 | P0 | Jadwalkan opening | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-011 | P0 | Reschedule dan progres | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-012 | P1 | Histori opening | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-013 | P0 | Daftar tugas KV | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-014 | P0 | Buat tugas KV | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-015 | P0 | Detail tugas | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-016 | P0 | Ganti peserta | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-017 | P0 | Unggah versi file | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-018 | P0 | Unduh file | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-019 | P0 | Status KV | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-020 | P1 | Perubahan deadline | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-021 | P1 | Laporan performa | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-022 | P1 | Pilihan Designer | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-023 | P1 | Izin performa | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-024 | P1 | Tugas per cabang | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| RTL-025 | P1 | Periode pembanding dan ambang | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **RTL-001** — Cabut akses tanpa membuka detail tugas lain.
- **RTL-002** — Vendor wajib valid saat membuat tugas.
- **RTL-003** — Cocokkan kode lalu nama dan lokasi ternormalisasi.
- **RTL-004** — Jangan menggandakan kecocokan pasti, tinjau kasus ambigu.
- **RTL-005** — Cabang tanpa tugas tetap terbaca sesuai scope.
- **RTL-006** — ID tetap saat nama atau lokasi berganti.
- **RTL-007** — Tampilkan nilai lama dan baru.
- **RTL-008** — Hitung cabang unik per periode dengan tanggal terbaru.
- **RTL-009** — Pisahkan beberapa agenda cabang yang sama.
- **RTL-010** — Pastikan cabang dan tahapan valid.
- **RTL-011** — Tahap paralel didukung, deadline KV tidak ikut berubah.
- **RTL-012** — Tampilkan aktor, alasan dan perubahan tahap.
- **RTL-013** — Filter hanya partisipasi aktif.
- **RTL-014** — Cek cabang, vendor, Designer dan CC opsional.
- **RTL-015** — CC hanya membaca sesuai izin.
- **RTL-016** — Akses file dan notifikasi mengikuti assignment terbaru.
- **RTL-017** — Gagal unggah tidak merusak versi sebelumnya.
- **RTL-018** — Cabut akses pengguna yang sudah dikeluarkan.
- **RTL-019** — Uji ACC draft, proses, approval eksternal, email dan batal.
- **RTL-020** — Pertahankan target awal, alasan dan waktu.
- **RTL-021** — Pisahkan tugas batal, tanpa deadline dan terlambat.
- **RTL-022** — Hanya kandidat aktif muncul.
- **RTL-023** — Laporan ditolak setelah grant dicabut.
- **RTL-024** — Periksa ulang izin per item dari detail toko.
- **RTL-025** — Validasi rumus laporan dengan pemilik proses.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[retail.php](../../backend/routes/portal/retail.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| RTL-001 | `PUT /retail/branding-access/{account}` | 🔒 |
| RTL-002 | `GET /retail/vendors` | 🔒 |
| RTL-003 | `GET /retail/stores` | 🔒 |
| RTL-004 | `POST /retail/stores` | 🔒 |
| RTL-005 | `GET /retail/stores/{store}` | 🔒 |
| RTL-006 | `PATCH /retail/stores/{store}` | 🔒 |
| RTL-007 | `GET /retail/stores/{store}/history` | 🔒 |
| RTL-008 | `GET /retail/timeline` | 🔒 |
| RTL-009 | `GET /retail/stores/{store}/openings` | 🔒 |
| RTL-010 | `POST /retail/stores/{store}/openings` | 🔒 |
| RTL-011 | `PATCH /retail/openings/{opening}` | 🔒 |
| RTL-012 | `GET /retail/openings/{opening}/history` | 🔒 |
| RTL-013 | `GET /retail/tasks` | 🔒 |
| RTL-014 | `POST /retail/tasks` | 🔒 |
| RTL-015 | `GET /retail/tasks/{task}` | 🔒 |
| RTL-016 | `PATCH /retail/tasks/{task}/people` | 🔒 |
| RTL-017 | `POST /retail/tasks/{task}/files` | 🔒 |
| RTL-018 | `GET /retail/tasks/{task}/files/{file}` | 🔒 |
| RTL-019 | `POST /retail/tasks/{task}/status` | 🔒 |
| RTL-020 | `PATCH /retail/tasks/{task}/deadline` | 🔒 |
| RTL-021 | `GET /retail/performance` | 🔒 |
| RTL-022 | `GET /retail/designers` | 🔒 |
| RTL-023 | `PUT /retail/performance-access/{account}` | 🔒 |
| RTL-024 | `GET /retail/stores/{store}/tasks` | 🔒 |

## Sumber dan bukti

[retail-store.md](../knowledge/retail-store.md) · [Retail](../../backend/app/Services/Retail) · [Retail](../../backend/app/Http/Controllers/Portal/Retail) · [Retail](../../backend/tests/Feature/Portal/Retail)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
