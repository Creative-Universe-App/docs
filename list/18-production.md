# Kesiapan rilis dan operasi

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Project Owner, pemilik proses, Operations, frontend dan backend.

**Ketergantungan** — B1–B7, KD-01–11, Master Plan fase 07–08. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Catatan modul** — Ikuti [jalur staging dan produksi](../ARCHITECTURE_BASELINE.md#jalur-staging-dan-produksi). Penerimaan rilis memerlukan bukti pada pasangan revisi kandidat. Operasi staging dan artefak backend tercatat di [indeks](README.md#profil-backend-dan-alat-pengembangan).

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| REL-001 | P0 | Profil produksi Portal | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-002 | P0 | Ekspor statis Next | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-003 | P0 | Routing Laravel dan static | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-004 | P0 | Database target | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-005 | P0 | Audit runtime dan dependency | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-006 | P0 | Pipeline terpadu | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-007 | P0 | Deployment cPanel | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-008 | P0 | Backup dan rollback | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-009 | P0 | Keputusan data lama | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-010 | P0 | Storage privat | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-011 | P1 | Scheduler, queue dan delivery | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-012 | P1 | Monitoring | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-013 | P0 | UAT lintas peran | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-014 | P0 | Keputusan go/no-go | ✅ | ➖ | ➖ | ➖ | ⬜ |
| REL-015 | P1 | Validasi akhir dan arsip legacy | ✅ | ➖ | ➖ | ➖ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Catat hasil aktual dan bukti per ID di bagian akhir.

- **REL-001** — Pastikan entry point resmi, cookie, CSRF, batas origin dan middleware rilis.
- **REL-002** — Uji build kandidat tanpa handler development, gambar dan rute dinamis.
- **REL-003** — Deep link, refresh, aset, 404, API dan file privat terpisah.
- **REL-004** — Pastikan database staging dan produksi terpisah. Pada salinan uji, periksa instalasi bersih, upgrade, indeks, constraint dan transaksi serentak.
- **REL-005** — Verifikasi PHP, ekstensi, cache, lockfile dan advisory kandidat.
- **REL-006** — Kunci dua SHA di GitHub Actions, verifikasi manifest dan checksum Laravel beserta vendor dan ekspor statis. Publikasikan paket yang disetujui ke `production` tanpa build ulang.
- **REL-007** — Bedakan bukti cron `backend-release` dari uji paket gabungan. Periksa revisi, HTTPS, root publik, isolasi sesi dan konfigurasi privat serta akses `/stage`.
- **REL-008** — Latih pemulihan aplikasi, database serta berkas secara konsisten.
- **REL-009** — Petakan ID, duplikat, akses, retensi dan rekonsiliasi bila impor dipilih.
- **REL-010** — Uji batas upload efektif, kuota, akses ulang dan pembersihan file gagal.
- **REL-011** — Tentukan kebutuhan host, retry dan pemantauan kegagalan.
- **REL-012** — Pisahkan health HTTP, koneksi database, error dan latensi end-to-end.
- **REL-013** — Lampirkan bukti UAT kandidat gabungan terisolasi untuk setiap tata letak yang didukung, termasuk ukuran viewport, kasus akses ditolak dan persetujuan pemilik.
- **REL-014** — Daftar pengecualian, penanggung jawab rilis dan bukti restore tersedia.
- **REL-015** — Pertahankan keterlacakan sumber, arsip setelah persetujuan fase 08.

## Sumber dan bukti

[MASTER_PLAN.md](../MASTER_PLAN.md) · [ARCHITECTURE_BASELINE.md](../ARCHITECTURE_BASELINE.md) · [arah-produk-dan-pilot.md](../knowledge/arah-produk-dan-pilot.md) · [kontrak-dan-data-legacy.md](../knowledge/kontrak-dan-data-legacy.md) · [CPANEL_COMPATIBILITY.md](../feasibility/CPANEL_COMPATIBILITY.md) · [FRONTEND_STATIC_EXPORT.md](../feasibility/FRONTEND_STATIC_EXPORT.md) · [BACKEND_PRODUCTION_READINESS.md](../feasibility/BACKEND_PRODUCTION_READINESS.md) · [FRONTEND_BACKEND_INTEGRATION.md](../feasibility/FRONTEND_BACKEND_INTEGRATION.md) · [next.config.ts](../../frontend/next.config.ts) · [debt.md](../../backend/docs/debt.md) · [migrations](../../backend/database/migrations) · [MySql](../../backend/tests/Integration/MySql) · [stage-build.yml](../../backend/.github/workflows/stage-build.yml)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
