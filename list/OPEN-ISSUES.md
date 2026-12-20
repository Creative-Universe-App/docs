# Hambatan dan keputusan yang memengaruhi timeline

[Checklist](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md)

Daftar ini memetakan dampak keputusan terhadap pekerjaan. Status resmi dan pemberi persetujuan mengikuti [Open Decisions](../OPEN_DECISIONS.md) dan [Architecture Baseline](../ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi).

## Hambatan menurut tahap

Gunakan tabel ini saat alur terkait diperiksa. Catat kegagalan baru beserta ID dan langkah reproduksi.

| Tahap dan dampak | Temuan pada revisi audit | Tindakan dan bukti penutupan |
|---|---|---|
| 01 · FND-001–002 | [Navigasi](01-foundation.md#qa-tahap-01-urutan-3--20-desember-2026) sempat menampilkan Home sebelum navbar. Durasi dan keterulangan belum diketahui. | Frontend dan QA merekam urutan render di 01.10 dan memeriksa rentang lg yang belum terwakili di 01.11. |
| 01–02 · AUT-006 | [Login dua provider](02-authentication.md#qa-tahap-01-urutan-2--20-desember-2026) belum mencakup pending di browser. | QA menyiapkan pemohon Creative di 02.02 dan memeriksa redirect sebelum keputusan reviewer di 02.03. |
| 02 · ONB-007–010, ACC-008 | [Izin staging](../../backend/app/Http/Middleware/RequireLocalDevelopmentProfile.php) mengecualikan password dan tidak memuat creative-approvals. Halaman status pemohon sudah memiliki polling. | Backend dan pemilik Portal meninjau izin per tindakan. Buktikan reviewer sah, penolakan lintas scope dan hasil yang diterima pemohon. Putuskan profil perubahan sandi terpisah. |
| 02 · HOM-001–014 | [HomeWorkspace](../../frontend/src/components/Home/HomeWorkspace.tsx) menggunakan konfigurasi per role. [Proyeksi Laravel](../../backend/app/Services/Portal/PortalHomeProjection.php) mengirim tautan API, pekerjaan Design dan tindakan tiket. Sejumlah tujuan UI masih dijeda. | Frontend memetakan objek ke rute UI aktif. Periksa izin saat membuka ulang, kosongkan tindakan usang dan pastikan pengguna tidak tersesat ke halaman 404. |
| 03 · NTF-003–006 | Daftar kosong tidak menguji perubahan status. [Konsumen](../../frontend/src/components/Notifications/notifications.api.ts) mengembalikan pesan umum untuk mutasi gagal. | QA menyiapkan event milik penerima, merekam status HTTP saat gagal dan memeriksa persistensi badge serta feed setelah reload. |
| 03 · MSG-002–008 | [Kueri akun](../../backend/app/Services/Portal/PortalAccountAccess.php) memeriksa admin lokal dengan subject dev-admin atau Doran sandbox dengan onboarding selesai dan role sah. Akun dev-portal yang dibuat [seeder development](../../backend/app/Services/Development/LocalPortalAccounts.php) tidak cocok sebagai penerima. Member tidak boleh memulai. | Backend dan QA memilih pasangan uji berizin. Pastikan pencarian, pembuatan dan pengiriman lolos pada pasangan sah serta ditolak untuk pihak lain. Bila fixture perlu diperluas, tinjau juga penggunaan kueri bersama di modul lain. |
| 03 · MSG-010–012, NTF-009 | Media, detail pesan, pembukaan referensi dan broadcast-auth tidak tercantum di izin staging. [Validasi referensi](../../backend/app/Http/Controllers/Portal/Messages/MessageController.php) membatasi jenis pada tiket dan aplikasi Creative. | Sepakati jenis tujuan dan otorisasi. Uji penolakan setelah akses dicabut. Jangan menganggap referensi proyek umum sudah tersedia. |
| 03 · MSG-001–002 | [Klien Messages](../../frontend/src/components/Messages/messages.api.ts) mengambil seluruh halaman inbox aktif, arsip dan pencarian kontak. Preview teks kosong dan avatar memakai default. | Ukur waktu, jumlah request dan byte pada akun dengan banyak percakapan. Putuskan pagination bertahap dan data preview berdasarkan hasil pengukuran. |
| 04–11 · ADM sampai SUP | Route Portal untuk sebagian besar domain bisnis belum diizinkan di staging. [Gateway Next](../../frontend/src/app/api/portal/%5B...path%5D/route.ts) hanya berjalan pada mode development yang dikonfigurasi. | Verifikasi satu alur baca dan tulis yang diizinkan serta satu penolakan per modul. Jangan membuka seluruh API hanya agar UI bisa dites. |
| 12–13 · Integrasi dan keamanan | Pengujian development belum membuktikan perilaku lintas role, performa dan isolasi file pada kandidat rilis. | QA dan pemilik teknis membandingkan regresi [integrasi](ROADMAP.md#tahap-12) dan [performa serta keamanan](ROADMAP.md#tahap-13) pada kandidat. |
| 14 · REL-004, REL-008–009 | Keputusan impor dan hasil pemulihan bergantung pada data serta mesin target. | Pemilik data dan operasi mencatat keputusan KD-08, rekonsiliasi, upgrade serta bukti restore di [tahap 14](ROADMAP.md#tahap-14). |
| 15 · REL-001–003, REL-006–007, REL-011–012 | [Workflow staging](../../backend/.github/workflows/stage-build.yml) merakit backend. [Konfigurasi Next](../../frontend/next.config.ts) masih memiliki perilaku khusus development. | Pemilik rilis membuktikan artefak terpadu dengan revisi, routing, akses dan restore di host target. Verifikasi cron `backend-release` terpisah dari uji kandidat `production` sesuai [jalur deployment](../ARCHITECTURE_BASELINE.md#jalur-staging-dan-produksi). |
| 16 · REL-013–015 | Penerimaan pilot, keputusan rilis dan persetujuan arsip memiliki syarat berbeda. | Project Owner meninjau [bukti kandidat](ROADMAP.md#tahap-16) dan B1–B7. Pengarsipan mengikuti persetujuan fase 08. |

## Temuan yang sudah diuji ulang

- [AUT-002](02-authentication.md#qa-tahap-01-urutan-1--20-desember-2026) · P0 kredensial di URL sebelum hidrasi. Uji ulang FE `bd95db5` lulus pada profil development. Periksa kembali saat audit keamanan.
- [FND-007](01-foundation.md#qa-tahap-01-urutan-3--20-desember-2026) · GET ganda Settings. Uji ulang FE `17a5d52` mencatat satu GET per sumber pada dua kondisi. Ulangi pada artefak kandidat.

## Keputusan dan gerbang terkait

Status, penanggung jawab dan syarat penutupan KD-01–17 mengikuti [Open Decisions](../OPEN_DECISIONS.md). Gunakan ID KD pada checklist modul untuk menemukan keputusan yang terkait.

Gerbang B1–B7 mengikuti [Architecture Baseline](../ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi). Catatan kelayakan tetap dibaca sesuai revisi dan lingkungan pengujiannya. Pada audit checklist, klien Portal sudah tersedia untuk development. Bukti ekspor statis, kompatibilitas database dan deployment terpadu perlu diperiksa pada kandidat rilis di [checklist rilis](18-production.md).

Saat ditutup, tambahkan ID fitur, revisi, bukti dan penanggung jawab. Jika keputusan resmi berubah, perbarui juga register pemiliknya.
