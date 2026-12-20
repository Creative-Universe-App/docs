# Hambatan dan keputusan yang memengaruhi timeline

[Checklist](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md)

Daftar ini memetakan dampak keputusan terhadap pekerjaan. Status resmi dan pemberi persetujuan mengikuti [Open Decisions](../OPEN_DECISIONS.md) dan [Architecture Baseline](../ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi).

## Hambatan menurut tahap

Mulai dengan [QA tahap 01](ROADMAP.md#qa-dari-awal). Gunakan tabel ini saat alur terkait diperiksa. Catat kegagalan baru beserta ID dan langkah reproduksi.

| Tahap dan dampak | Temuan pada revisi audit | Tindakan dan bukti penutupan |
|---|---|---|
| 01 · AUT-002–005 | Login lokal dan Doran memakai jalur identitas berbeda dalam [satu controller](../../backend/app/Http/Controllers/Portal/Auth/SessionController.php). | Uji kedua jalur, kegagalan sandi lokal, reload, logout dan pergantian akun. Jangan simpan kredensial dalam bukti. |
| 02 · ONB-007–010, ACC-008 | [Izin staging](../../backend/app/Http/Middleware/RequireLocalDevelopmentProfile.php) mengecualikan password dan tidak memuat creative-approvals. Halaman status pemohon sudah memiliki polling. | Backend dan pemilik Portal meninjau izin per tindakan. Buktikan reviewer sah, penolakan lintas scope dan hasil yang diterima pemohon. Putuskan profil perubahan sandi terpisah. |
| 02 · HOM-001–014 | [HomeWorkspace](../../frontend/src/components/Home/HomeWorkspace.tsx) menggunakan konfigurasi per role. [Proyeksi Laravel](../../backend/app/Services/Portal/PortalHomeProjection.php) mengirim tautan API, pekerjaan Design dan tindakan tiket. Sejumlah tujuan UI masih dijeda. | Frontend memetakan objek ke rute UI aktif. Periksa izin saat membuka ulang, kosongkan tindakan usang dan pastikan pengguna tidak tersesat ke halaman 404. |
| 03 · NTF-003–006 | Daftar kosong tidak menguji perubahan status. [Konsumen](../../frontend/src/components/Notifications/notifications.api.ts) mengembalikan pesan umum untuk mutasi gagal. | QA menyiapkan event milik penerima, merekam status HTTP saat gagal dan memeriksa persistensi badge serta feed setelah reload. |
| 03 · MSG-002–008 | [Kueri akun](../../backend/app/Services/Portal/PortalAccountAccess.php) memeriksa admin lokal dengan subject dev-admin atau Doran sandbox dengan onboarding selesai dan role sah. Akun dev-portal yang dibuat [seeder development](../../backend/app/Services/Development/LocalPortalAccounts.php) tidak cocok sebagai penerima. Member tidak boleh memulai. | Backend dan QA memilih pasangan uji berizin. Pastikan pencarian, pembuatan dan pengiriman lolos pada pasangan sah serta ditolak untuk pihak lain. Bila fixture perlu diperluas, tinjau juga penggunaan kueri bersama di modul lain. |
| 03 · MSG-010–012, NTF-009 | Media, detail pesan, pembukaan referensi dan broadcast-auth tidak tercantum di izin staging. [Validasi referensi](../../backend/app/Http/Controllers/Portal/Messages/MessageController.php) membatasi jenis pada tiket dan aplikasi Creative. | Sepakati jenis tujuan dan otorisasi. Uji penolakan setelah akses dicabut. Jangan menganggap referensi proyek umum sudah tersedia. |
| 03 · MSG-001–002 | [Klien Messages](../../frontend/src/components/Messages/messages.api.ts) mengambil seluruh halaman inbox aktif, arsip dan pencarian kontak. Preview teks kosong dan avatar memakai default. | Ukur waktu, jumlah request dan byte pada akun dengan banyak percakapan. Putuskan pagination bertahap dan data preview berdasarkan hasil pengukuran. |
| 04–11 · ADM sampai SUP | Route Portal untuk sebagian besar domain bisnis belum diizinkan di staging. [Gateway Next](../../frontend/src/app/api/portal/%5B...path%5D/route.ts) hanya berjalan pada mode development yang dikonfigurasi. | Verifikasi satu alur baca dan tulis yang diizinkan serta satu penolakan per modul. Jangan membuka seluruh API hanya agar UI bisa dites. |
| 12 · REL-001–008 | [Workflow staging](../../backend/.github/workflows/stage-build.yml) merakit backend. [Konfigurasi Next](../../frontend/next.config.ts) masih memiliki perilaku khusus development. | Pemilik rilis membuktikan artefak terpadu dengan revisi, routing, akses dan restore di host target. Verifikasi cron menggunakan revisi terpasang. |

## Keputusan yang menentukan pekerjaan berikutnya

| ID | Pemilik keputusan | Bukti yang membuka pekerjaan |
|---|---|---|
| KD-01 | Project Owner dan pemilik repo | Reviewer domain dan izin akses sumber terkonfirmasi sebelum penerimaan. |
| KD-02 | Project Owner, proses dan rilis | Pengguna pilot, cakupan UAT, kriteria lulus dan pengecualian dipilih. |
| KD-03 | Pemilik aplikasi dan IT Security | Batas perangkat, masa sesi, revokasi dan pemulihan akun disetujui. |
| KD-04 | Pemilik proses dan admin | Matriks peran, tindakan, objek, delegasi dan pencabutan diuji. |
| KD-05 | Pemilik keanggotaan dan Portal | Katalog divisi, nama, kontak dan penolakan onboarding disahkan. |
| KD-06 | Doran dan IT Security | Identitas stabil, provisioning, timeout dan pencabutan dibuktikan. |
| KD-07 | Produk, frontend dan backend | Sepakati URL, kontrak data, error, deep link dan perilaku sesi. |
| KD-08 | Pemilik data dan proses | Tentukan data lama yang dibawa, rekonsiliasi ID dan pemulihan. |
| KD-09 | Operations dan pemilik host | Uji paket, deployment, pencadangan dan restore di target. |
| KD-10 | Pemilik data, keamanan dan operasi | Batas file, penyimpanan privat, retensi dan delivery ditetapkan. |
| KD-11 | Pemilik Cloud dan Project Owner | Verifikasi preview perangkat, resume dan alat yang dibutuhkan. |
| KD-12 | Portal, Helpdesk dan layanan | Putuskan katalog Home, akses histori, handoff dan audiens event. |
| KD-13 | Pemilik Design | Tetapkan kuadran, kalender kerja, kapasitas, SLA, revisi dan proyek khusus. |
| KD-14 | Pemilik Foto dan Video | Sahkan PIC, agenda, kuota dan distribusi hasil. |
| KD-15 | Creative Space dan HRD | Validasi rubrik, presensi, periode, PDF dan sumber bukti. |
| KD-16 | Proses dan data Retail | Sepakati identitas cabang, pencatat ACC, audiens dan rumus performa. |
| KD-17 | Form, pemilik data dan IT Security | Sahkan mode publik, izin, versi, edit, ekspor dan kontrol penyalahgunaan. |

## Membaca kembali risiko historis

- **B1** — Konfirmasi reviewer dan akses sesuai materi. Lihat [peta sumber](../KNOWLEDGE_MIGRATION_PLAN.md).
- **B2** — Checkout kini memiliki klien Portal dan delapan halaman produk aktif. Buktikan kembali ekspor statis dan pemisahan fixture pada kandidat rilis.
- **B3** — Gerbang development dan staging tetap membatasi API. Login development belum membuktikan kontrak produksi.
- **B4** — Laporan lama tentang indeks MySQL, cache dan advisory berlaku pada snapshot pengujian saat itu. Cocokkan [kajian backend](../../backend/docs/debt.md) dengan instalasi bersih, upgrade dan audit kandidat pada engine target.
- **B5** — Bedakan publikasi artefak staging dari penerapan host dan pemulihan terpadu. Periksa [cPanel](../feasibility/CPANEL_COMPATIBILITY.md).
- **B6** — Pertahankan batas profil Cloud dan catat verifikasi yang masih diperlukan untuk [lingkungan](../feasibility/CLOUD_ENVIRONMENT.md).
- **B7** — Selesaikan kebijakan per modul, data, file, scheduler dan delivery sesuai alur yang diaktifkan. Tahan perilaku yang bergantung pada keputusan terbuka.

Saat ditutup, tambahkan ID fitur, revisi, bukti dan penanggung jawab. Jika keputusan resmi berubah, perbarui juga register pemiliknya.
