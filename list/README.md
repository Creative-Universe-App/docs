# Checklist pengembangan Creative Universe

[Urutan kerja](ROADMAP.md) · [Progres per modul](PROGRESS.md) · [Hambatan dan keputusan](OPEN-ISSUES.md) · [Knowledge Base](../README.md)

**Mulai dari tahap 01** — Ikuti [langkah QA dari awal](ROADMAP.md#qa-dari-awal) untuk memeriksa [fondasi](01-foundation.md), lalu [login dan sesi](02-authentication.md). Lanjutkan ke Onboarding, Account dan Home pada tahap 02. Notifications dan Messages masuk tahap 03.

Inventaris ini memuat **314 kemampuan produk dan fondasi** serta **15 pemeriksaan rilis**. Urutan dan kriteria merupakan usulan kerja. Master Plan dan keputusan pemilik tetap menjadi acuan persetujuan. Setiap kemampuan memiliki satu ID utama. Controller, tombol dan endpoint pendukung tidak dihitung sebagai fitur terpisah bila melayani tindakan yang sama.

**Cakupan QA** — Semua alur UI mencakup seluruh viewport yang didukung. Ikuti [panduan pengujian per ID](ROADMAP.md#catatan-qa-per-id).

## Daftar modul

| Modul | ID | Langkah awal |
|---|---:|---|
| [Fondasi antarmuka](01-foundation.md) | 14 | Buka `/login` tanpa sesi aktif. Periksa tampilan awal, indikator loading dan respons tombol. |
| [Login dan sesi](02-authentication.md) | 12 | Uji dua jalur login dengan identitas uji berizin dan pastikan akun lokal tidak dialihkan ke provider saat password salah. |
| [Onboarding dan persetujuan](03-onboarding.md) | 11 | Utamakan jalur pending hingga keputusan. |
| [Profil dan pengaturan](04-account.md) | 16 | Uji /account dan /account/settings dengan role berbeda. |
| [Home dan navigasi](05-home-navigation.md) | 14 | Hubungkan proyeksi Home per bagian. |
| [Notifikasi](06-notifications.md) | 13 | Siapkan dua penerima dan lebih dari satu halaman event. |
| [Messages](07-messages.md) | 30 | Mulai dengan dua akun yang lolos activeAccounts(). |
| [Administrasi akun dan operasi](08-administration.md) | 18 | Aktifkan pembacaan daftar dan audit lebih dahulu. |
| [Dashboard pimpinan](09-management-dashboard.md) | 8 | Pulihkan halaman management setelah scope server tersedia. |
| [ODCS Design](10-odcs-design.md) | 53 | Pilot usulan dimulai dari draft internal sampai hasil diterima. |
| [ODCS Video dan produksi bersama](11-odcs-video.md) | 25 | Mulai dari VID-011–017 lalu VID-021, 018–020. |
| [ODCS Foto](12-odcs-photo.md) | 7 | Gunakan intake, agenda VID-001–004 dan output VID-005–009 yang sama. |
| [Creative Space](13-creative-space.md) | 15 | Mulai dengan direktori dan profil kerja. |
| [Retail Store](14-retail-store.md) | 25 | Mulai dari master cabang dan histori opening, lalu tugas KV. |
| [Form](15-form.md) | 20 | Mulai dengan pengisian internal. |
| [Crea AI](16-crea-ai.md) | 16 | Halaman dijeda. |
| [Help and Support](17-support.md) | 17 | Fitur produk terakhir. |
| [Kesiapan rilis dan operasi](18-production.md) | 15 | Mulai verifikasi target sejak awal. |

## Legenda

- **Docs** menunjukkan fitur atau kebutuhan yang dapat ditelusuri ke bahan rujukan modul. 🟡 menandai uraian yang perlu dilengkapi terutama dari kode. ✅ tidak menyatakan persetujuan bisnis.
- **FE** mencatat UI yang dapat dicapai dari rute produk. **BE** mencatat kemampuan Laravel Portal pada profil development. **Int** mencatat jalur UI ke API yang digunakan kode. **QA** memerlukan bukti hasil uji dan penerimaan.
- ✅ tersedia pada lapisan tersebut. 🟡 parsial, prototype, hasil fixture, atau halaman dijeda. ⬜ belum ditemukan pada lapisan terkait atau belum diverifikasi untuk QA. 🔒 tertahan. ➖ tidak berlaku. Tabel API di tiap modul menunjukkan izin staging tersendiri.
- **P0** membuka alur inti atau syarat penerimaan. **P1** menuntaskan operasi harian. **P2** penyempurnaan atau opsi yang perlu keputusan. Nomor ID stabil dan tidak menentukan urutan pengerjaan.
- Untuk tiap ID, kerjakan lapisan yang kosong, validasi hasil pada bagian kriteria, lalu catat bukti. Tandai selesai bila semua lapisan yang diperlukan tersedia, keputusan terkait terpenuhi dan QA diterima. Simpan pengecualian yang disetujui bersama alasannya.

## Halaman Next.js

**8 halaman produk aktif** — [`/account`](../../frontend/src/app/%28portal%29/account/page.tsx) · [`/account/settings`](../../frontend/src/app/%28portal%29/account/settings/page.tsx) · [`/messages`](../../frontend/src/app/%28portal%29/messages/page.tsx) · [`/notifications`](../../frontend/src/app/%28portal%29/notifications/page.tsx) · [`/`](../../frontend/src/app/%28portal%29/page.tsx) · [`/login`](../../frontend/src/app/login/page.tsx) · [`/onboarding`](../../frontend/src/app/onboarding/page.tsx) · [`/onboarding/status`](../../frontend/src/app/onboarding/status/page.tsx)

**7 halaman dijeda** — [`/attention/[id]`](../../frontend/src/app/%28portal%29/attention/[id]/paused-page.tsx) · [`/dashboard/admin`](../../frontend/src/app/%28portal%29/dashboard/admin/paused-page.tsx) · [`/dashboard/management`](../../frontend/src/app/%28portal%29/dashboard/management/paused-page.tsx) · [`/explorer`](../../frontend/src/app/%28portal%29/explorer/paused-page.tsx) · [`/support`](../../frontend/src/app/%28portal%29/support/paused-page.tsx) · [`/crea-ai`](../../frontend/src/app/crea-ai/paused-page.tsx) · [`/operational-attention/[id]`](../../frontend/src/app/operational-attention/[id]/paused-page.tsx)

File `paused-page.tsx` menyimpan implementasi yang belum terdaftar sebagai halaman App Router. Periksa kembali navigasi ke sana. Home menggunakan role sesi, sedangkan sejumlah daftar dan shortcut masih berasal dari konfigurasi frontend.

**16 halaman playground** — [`/playground/action-menu`](../../frontend/src/app/playground/action-menu/page.tsx) · [`/playground/components`](../../frontend/src/app/playground/components/page.tsx) · [`/playground/layout/header-side`](../../frontend/src/app/playground/layout/header-side/page.tsx) · [`/playground/layout`](../../frontend/src/app/playground/layout/page.tsx) · [`/playground/navbar`](../../frontend/src/app/playground/navbar/page.tsx) · [`/playground/operational-attention`](../../frontend/src/app/playground/operational-attention/page.tsx) · [`/playground`](../../frontend/src/app/playground/page.tsx) · [`/playground/picker`](../../frontend/src/app/playground/picker/page.tsx) · [`/playground/quick-actions`](../../frontend/src/app/playground/quick-actions/page.tsx) · [`/playground/shared-ui-patterns`](../../frontend/src/app/playground/shared-ui-patterns/page.tsx) · [`/playground/showcase-card`](../../frontend/src/app/playground/showcase-card/page.tsx) · [`/playground/sidebar-item/mobile-action`](../../frontend/src/app/playground/sidebar-item/mobile-action/page.tsx) · [`/playground/sidebar-item/mobile-navigation`](../../frontend/src/app/playground/sidebar-item/mobile-navigation/page.tsx) · [`/playground/sidebar-item`](../../frontend/src/app/playground/sidebar-item/page.tsx) · [`/playground/sidenav`](../../frontend/src/app/playground/sidenav/page.tsx) · [`/playground/typography`](../../frontend/src/app/playground/typography/page.tsx)

## Bukti

Revisi sumber sebelum inventaris ini ditambahkan. Gunakan tiga checkout berdampingan untuk tautan lintas repo.

| Repository | Revisi | Markdown dipindai | Peran |
|---|---|---:|---|
| docs | `84ba76c8c496cabac5fa3008abd9768c5d9ad078` | 29 | Kebutuhan, penerimaan, risiko dan keputusan |
| frontend | `c668c82ee93ea718eaf8958d9abe4dc98b75db73` | 151 | Fitur, komponen, keputusan desain dan navigasi |
| backend | `5843befd43cf93baffcd113dff8ec2268ca058cf` | 9 | Kontrak, peta domain, fixture dan utang teknis |

Audit statis atas dokumen terlacak, kode rute, konsumen, layanan dan contoh tes. Pembacaan isi Markdown dilakukan dengan pemindaian seluruh berkas dan penelusuran terarah per modul. Sumber lampau, catatan komponen, prototipe dan PoC bisa berbeda dari checkout. Periksa implementasi pada revisi di atas untuk status sekarang. Tidak ada pengujian runtime baru dalam audit ini.

[README.md](../../frontend/docs/features/README.md) · [README.md](../../frontend/component-notes/README.md) · [README.md](../../frontend/docs/decisions/README.md) · [COMPONENT_REGISTRY.md](../../frontend/docs/system/COMPONENT_REGISTRY.md) · [README.md](../../backend/README.md) · [domains.md](../../backend/docs/domains.md) · [fixture-parity.md](../../backend/docs/fixture-parity.md) · [debt.md](../../backend/docs/debt.md) · [migrations](../../backend/database/migrations) · [Feature](../../backend/tests/Feature)

## Profil backend dan alat pengembangan

- **200 deklarasi Portal** dipetakan ke ID utama di tabel API modul. Dua deklarasi menerima lebih dari satu metode. Perhitungan mengikuti deklarasi PHP, termasuk jalur kosong dalam grup. Ada **33 deklarasi** yang diizinkan secara statis oleh middleware staging. Ketersediaan runtime bergantung pada konfigurasi, gateway, sesi dan izin. [Registrasi](../../backend/routes/web.php) · [Middleware](../../backend/app/Http/Middleware/RequireLocalDevelopmentProfile.php) · [Gateway Next](../../frontend/src/app/api/portal/%5B...path%5D/route.ts)
- **87 deklarasi fixture** mencakup Auth 20, komunikasi 4, Creative Space 10, Form 12, Design 4, Foto 3, agenda 3, Video 3, Retail 16 dan Support 12. Periksa [perbandingan per endpoint](../../backend/docs/fixture-parity.md) untuk perilaku yang belum setara, termasuk penyelesaian agenda, kuota, histori versi dan pengisian Form. Pertahankan isolasi [rute fixture](../../backend/routes/fixtures/).
- **11 deklarasi admin development** mencakup CSRF, login, Home, baca dan ubah profil, password, histori, daftar perangkat, cabut perangkat, logout serta logout semua. [Admin development](../../backend/routes/development/admin.php)
- **3 operasi staging** tersedia melalui [route API](../../backend/routes/api.php) untuk pemeriksaan migrasi dan jumlah akun, migrasi terisolasi serta provisioning akun. Jalur ini tidak termasuk fitur pengguna. [Workflow staging](../../backend/.github/workflows/stage-build.yml) menerbitkan backend dari main. Verifikasi deployment target terpisah dari build.

## Cara memperbarui

Gunakan ID saat mencatat pekerjaan, misalnya MSG-004. Perbarui status, bukti, [progres](PROGRESS.md), [hambatan](OPEN-ISSUES.md) dan urutan bila dependensi berubah. Tautkan kontrak atau tes baru pada modul pemilik. Pertahankan ID lama dan tambahkan ID baru di akhir. Ikuti [tata kelola](../GOVERNANCE.md).
