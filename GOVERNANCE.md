# Governance & Living Documentation

Gunakan panduan ini untuk menilai perubahan, menentukan pemilik review, dan merawat dokumen di repo pemilik. Pembagian tanggung jawab mengikuti [Architecture Baseline](ARCHITECTURE_BASELINE.md#1-keputusan-arsitektur-yang-disetujui).

## Rujukan kerja

| Yang dicari | Rujukan utama |
|---|---|
| Urutan implementasi dan QA produk | [Roadmap](list/ROADMAP.md). Baca bersama [checklist modul](list/README.md) untuk ID, kriteria penerimaan dan bukti. |
| Ringkasan status dan hambatan | [Progres](list/PROGRESS.md) merangkum checklist. [Hambatan](list/OPEN-ISSUES.md) mencatat temuan yang memengaruhi pelaksanaan. |
| Fase proyek, gerbang rilis dan keputusan resmi | [Master Plan](MASTER_PLAN.md), [Architecture Baseline](ARCHITECTURE_BASELINE.md) dan [Open Decisions](OPEN_DECISIONS.md). |
| Kebutuhan, aturan bisnis dan izin | [Catatan domain](README.md#alur-produk) dan keputusan yang dirujuk di dalamnya. |
| Standar frontend | [Pedoman frontend](../frontend/AGENTS.md) mengarahkan ke standar komponen, layout, breakpoint dan keputusan desain di repo pemilik. |
| Standar backend | [Pedoman backend](../backend/AGENTS.md) mengarahkan ke arsitektur, penamaan dan kontrak di repo pemilik. |

Perbarui aturan di dokumen pemiliknya dan pakai tautan saat aturan itu dirujuk dari tempat lain. Catatan feasibility, audit dan penerimaan lama menyimpan hasil pada revisi serta lingkungan yang tercatat.

## Discovery sesuai tugas

1. Temukan root lokal dengan `git rev-parse --show-toplevel` bila perlu. Baca `AGENTS.md` root jika belum dimuat dan ikuti instruksi pada path terkait.
2. Ikuti peta `AGENTS.md` ke indeks, aturan, source, dan tes yang relevan. Pakai `git ls-files` atau `git grep -n` dengan path terbatas bila perlu. Discovery cukup saat perilaku, pemilik review, target perubahan, dan bukti penerimaan sudah jelas.
3. Buka [Knowledge Base](README.md) untuk satu alur bisnis terdampak, [Open Decisions](OPEN_DECISIONS.md) untuk klaim yang belum disahkan atau bertentangan, dan [Architecture Baseline](ARCHITECTURE_BASELINE.md) untuk batas integrasi, lingkungan, atau rilis. Buka audit, feasibility, dan legacy hanya jika bukti atau provenance diperlukan dan akses tersedia.
4. Gunakan checkout repo terkait yang tersedia di folder proyek, termasuk perubahan lokalnya. Untuk rujukan branch GitHub di dokumen lama, buka path yang sama pada checkout lokal. Jika sumber lokal tak bisa dibuka, catat repo/path atau pin, klaim yang belum terbukti, dan pekerjaan yang tertahan. Lanjutkan bagian independen.

## Ownership dan keputusan

| Substansi | Pemilik dan review |
|---|---|
| Arah produk, gerbang fase, dan perubahan Architecture Baseline | Project Owner memutuskan. Maintainer `docs` merawat baseline, status fase, dan bukti persetujuan, serta melibatkan maintainer atau pemilik operasi terdampak. |
| Aturan bisnis, izin produk, state, dan kriteria penerimaan | Pemilik proses (orang atau tim yang menjalankannya) menyetujui substansi. `docs` memperbarui catatan domain. Frontend dan backend memeriksa dampak pada UI dan kontrol server. Untuk pemilik yang belum dikonfirmasi, ikuti [peta domain](KNOWLEDGE_MIGRATION_PLAN.md#cakupan-dan-sumber-acuan) dan [KD-01](OPEN_DECISIONS.md#kd-01--penanggung-jawab-review). |
| UI/UX, komponen, design system, dan semantik konsumen | Maintainer `frontend` merawat source, dokumen, dan tes. Project Owner menyetujui perubahan standar atau keputusan desain signifikan. |
| Kontrak API, sesi, otorisasi server, data, dan migrasi | Maintainer `backend` merawat kontrak, skema, dan tes. Maintainer frontend mereview dampak konsumen, pemilik proses mereview dampak bisnis, dan pemilik Doran menyetujui perubahan kontrak identitas resmi. |
| Integrasi rilis, operasi, dan host | Release Owner/Operations mereview dampak deployment bersama pemilik host dan maintainer terkait. `production` bersifat deployment-only. `docs` merawat runbook dan bukti lintas repo pada fase terkait. |

Jika kewenangan atau akses belum jelas, catat kendalanya dan tahan pekerjaan yang memerlukan persetujuan. Ikuti batas publikasi bukti di [peta provenance dan akses](KNOWLEDGE_MIGRATION_PLAN.md#provenance-dan-akses-sumber).

- Gunakan aturan sesuai lingkup persetujuannya, source dan tes pada revisi terkait untuk perilaku aktual, serta pin dan profil lingkungan untuk bukti historis. Bedakan prototipe, fixture, development, PoC, dan produksi. Catat konflik sumber beserta dampaknya pada dokumen pemilik klaim. [Sumber otoritatif per jenis klaim](KNOWLEDGE_MIGRATION_PLAN.md#source-of-truth-per-jenis-klaim)
- Untuk keputusan bisnis atau lintas repo yang terbuka, gunakan entri KD yang relevan. Buat entri hanya untuk keputusan baru yang perlu dilacak. Catat pilihan, dampak, pemberi persetujuan yang berwenang, dan syarat penutupan. Tandai usulan sesuai statusnya dan tahan perilaku yang bergantung pada keputusan sampai syaratnya terpenuhi.
- Catat keputusan yang disetujui beserta alasan, lingkup, pemberi persetujuan, tanggal berlaku, dan bukti atau revisi. Gunakan catatan domain untuk perilaku bisnis, Architecture Baseline untuk komitmen arsitektur lintas repo, dan decision record repo untuk keputusan teknis lokal. Perbarui indeks atau KD terdampak. Pertahankan riwayat dan tautan pengganti saat keputusan berubah.

## Pemeliharaan dokumentasi

Perbarui dokumen bersama kode atau keputusan. Buat halaman hanya jika belum ada tempat yang sesuai. Perbarui indeks saat navigasi atau lokasi dokumen berubah. Pakai tautan relatif untuk navigasi, termasuk ke checkout repo tetangga. Pakai `org/repo@SHA:path` dan permalink untuk bukti yang perlu ditelusuri.

| Perubahan | Lokasi pemutakhiran dan bukti |
|---|---|
| Fitur, rute, atau alur UI | Perbarui dokumen fitur dan indeks frontend terkait. Catat state, akses yang terlihat, error, dan validasi. Perbarui catatan domain jika kebutuhan, kriteria penerimaan, atau rujukan lintas repo berubah. |
| Komponen | Perbarui Registry dan panduan frontend jika public API, nama, lokasi, tanggung jawab, atau cara pakai berubah. Perbarui note terdampak dan tautkan keputusan desain signifikan yang disetujui. |
| API | Backend memperbarui kontrak dan tes. Catat metode/path, profil, akses, payload/status/error, dan kompatibilitas sesuai dampak. Frontend memperbarui tipe dan pemetaan state konsumen. `docs` memperbarui rujukan lintas repo dan dampak produk. |
| Database | Backend memperbarui petunjuk skema dan migrasi terdampak, termasuk data lama, invariant, backfill, dan pemulihan yang relevan. Tautkan migrasi dan tes. Perbarui `docs` jika keputusan data, retensi, izin, impor, atau gerbang lintas sistem berubah. |
| Kebutuhan bisnis | `docs` mencatat aturan, aktor, kondisi positif/negatif, kriteria penerimaan, dan tautan keputusan di catatan domain. Repo teknis menerapkan dan membuktikan aturan sesuai lingkup persetujuan. |
| Keputusan arsitektur | Perbarui baseline atau keputusan di repo pemilik, serta petunjuk teknis dan rujukan di repo pelaksana. Tautkan bukti kelayakan ke revisi dan profil yang diuji. |

## Definition of Done

- **Validasi.** Periksa diff dan jalankan pemeriksaan sesuai dampak. Untuk Markdown, jalankan `git diff --check` sebelum staging dan `git diff --cached --check` sebelum commit. Verifikasi target dan anchor tautan yang disentuh serta klaim dan status terhadap sumber. Untuk kode atau kontrak, ikuti validasi repo pemilik dan buktikan jalur utama serta kondisi gagal terdampak. Catat perintah atau prosedur, hasil, dan profil yang relevan.
- **Dampak dokumentasi.** Periksa dampak diff pada perilaku, state, akses, kontrak, data, URL, konfigurasi, dan rujukan. Perbarui dokumen terdampak dalam lingkup yang diizinkan. Di PR atau handoff, sebutkan path yang diperbarui atau alasan konkret berdasarkan diff jika pembaruan tidak diperlukan. Jika pembaruan wajib di repo lain tertahan, tautkan pekerjaan pasangan dan catat ketergantungannya.
- **Review dan bukti.** Tinjau lingkup, keputusan yang mengikat, dan bukti validasi. Dapatkan review yang diperlukan dari pemilik. Catat pemeriksaan yang gagal, belum dijalankan, atau menunggu akses, beserta dampaknya. Gunakan status checkpoint atau tertahan jika validasi wajib, pembaruan dokumen, atau persetujuan masih kurang.

## Koordinasi dan Git

1. Buat commit satu tujuan di repo pemilik dengan subjek tindakan yang jelas. Sertakan dokumentasi teknis bersama kode terkait. Gunakan diff dan Git sebagai checkpoint. Simpan konteks untuk sesi berikutnya di PR atau dokumen pemilik bila perlu.
2. Untuk satu perubahan lintas repo, tautkan PR atau commit setiap repo terdampak. Catat revisi yang diuji bersama, perubahan konsumen, serta urutan integrasi, aktivasi, dan pemulihan yang relevan. Jika perubahan memutus kompatibilitas, jaga perilaku kompatibel atau tahan aktivasi sampai pasangan, rollout, dan pemulihan siap. Pekerjaan independen dapat selesai lebih dulu.
3. Gunakan branch dan PR untuk review sesuai alur. Minta tanggapan maintainer repo lain atau pemilik proses bila review memerlukannya. Push langsung ke `main` hanya jika diotorisasi, pemeriksaan dan review yang diperlukan selesai, serta remote dan kebijakan branch mengizinkannya. Periksa status remote sebelum push fast-forward biasa, lalu verifikasi ref remote.
4. Catat di PR atau handoff ringkasan perubahan, repo dan revisi atau PR pasangan, hasil Definition of Done, keputusan dan batas akses yang masih berlaku, serta tindak lanjut dan pemiliknya jika ada. Satu catatan cukup untuk tugas satu repo.

Pakai Git, Markdown, dan pemeriksaan repo yang tersedia. Tambahkan pemeriksaan otomatis hanya untuk kesalahan berulang dengan aturan deterministik dan biaya pemeliharaan yang sepadan. Tentukan reviewer dari perubahan dan tanggung jawab aktual sampai kepemilikan path stabil untuk `CODEOWNERS`.

### Git Synchronization

Jalankan cek dan sinkronisasi sekali untuk repo terkait pada permintaan pertama di chat baru. Pada permintaan berikutnya, gunakan checkout lokal dan jalankan cek atau sync hanya jika diminta, termasuk saat repo lain baru masuk lingkup. Di Desktop dan Cloud, gunakan perintah Git standar tanpa automasi latar belakang atau skrip khusus.

Sertakan status branch dan keselarasan dengan remote dalam jawaban hanya jika pengguna meminta status atau operasi Git, atau jika ada kendala Git yang berdampak pada tugas.

1. Periksa branch dan working tree dengan `git status --short --branch`, lalu catat `HEAD`. Gunakan `git remote -v` jika perlu mengenali remote. Jalankan `git fetch` dan bandingkan `HEAD` dengan ref remote terbaru yang menjadi acuan. Laporkan fetch yang gagal atau ref yang belum jelas sebelum mencoba sinkronisasi. Untuk permintaan cek update, berhenti di langkah ini.
2. Sinkronkan hanya jika branch aktif bisa fast-forward ke ref acuan dengan perubahan lokal tetap utuh. Gunakan `git merge --ff-only --no-autostash --no-overwrite-ignore <ref-remote>`. Jangan otomatis pindah branch, stash, reset, rebase, atau menimpa perubahan lokal. Jika perubahan lokal menghalangi fast-forward, pertahankan working tree dan laporkan penghalangnya.
3. Jika ada konflik atau divergensi, hentikan pekerjaan di repo terdampak dan laporkan repo, branch, revisi lokal dan remote, serta masalahnya kepada Project Owner. Pekerjaan independen di repo lain dapat dilanjutkan.
4. Selesaikan validasi dan dokumentasi sesuai [Definition of Done](#definition-of-done). Commit dan push mengikuti otorisasi, kebijakan branch, dan [Koordinasi dan Git](#koordinasi-dan-git).
