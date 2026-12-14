# Governance & Living Documentation

Gunakan panduan ini untuk menilai perubahan dari Git, menemukan pemilik substansi, dan merawat dokumen pada repo yang memiliki isinya. Dasar pembagian tanggung jawab ada pada [Architecture Baseline](ARCHITECTURE_BASELINE.md#1-keputusan-arsitektur-yang-disetujui).

## Discovery sesuai tugas

1. Temukan root dengan `git rev-parse --show-toplevel` dan pastikan identitas repo melalui `git remote -v`. Baca `AGENTS.md` di root jika klien belum memuatnya dan periksa instruksi yang lebih spesifik pada direktori yang disentuh. Ikuti [Git Synchronization](#git-synchronization) untuk setiap repo yang masuk lingkup kerja.
2. Mulai dari peta di `AGENTS.md`. Buka bagian indeks yang menjawab tugas, lalu ikuti ke aturan, source dan tes yang relevan. Gunakan `git ls-files` atau `git grep -n` dengan path terbatas jika target instruksi atau rujukan perlu ditemukan. Discovery cukup ketika perilaku yang berlaku, pemilik review, target perubahan dan bukti penerimaan dapat disebutkan.
3. Buka [Knowledge Base](README.md) untuk satu alur bisnis yang terdampak, [Open Decisions](OPEN_DECISIONS.md) untuk klaim yang belum disahkan atau bertentangan, dan [Architecture Baseline](ARCHITECTURE_BASELINE.md) untuk batas integrasi, lingkungan atau rilis yang relevan. Buka audit, feasibility, dan legacy hanya ketika bukti atau provenance diperlukan dan akses tersedia.
4. Pakai checkout yang tersedia meski nama dan lokasinya berbeda. Jika repo lain belum tersedia, ikuti URL kanonis dan gunakan mekanisme akses Git yang sudah diizinkan bila checkout diperlukan. Jika sumber tetap tak dapat dibuka, catat repo/path atau pin, klaim yang belum dapat dibuktikan, dan pekerjaan yang tertahan. Lanjutkan bagian yang independen.

## Ownership dan keputusan

| Substansi | Pemilik dan review |
|---|---|
| Arah produk, gerbang fase, dan perubahan Architecture Baseline | Project Owner memutuskan. Maintainer `docs` merawat baseline, status fase dan bukti persetujuan, serta melibatkan maintainer atau pemilik operasi yang terkena dampak. |
| Aturan bisnis, izin produk, state, dan kriteria penerimaan | Orang atau tim yang menjalankan proses terkait menyetujui substansi. Maintainer `docs` memperbarui catatan domain. Frontend/backend memeriksa konsekuensi pada UI dan kontrol server. Untuk pemilik yang belum dikonfirmasi, ikuti [peta domain](KNOWLEDGE_MIGRATION_PLAN.md#cakupan-dan-sumber-acuan) dan [KD-01](OPEN_DECISIONS.md#kd-01--penanggung-jawab-review). |
| UI/UX, komponen, design system dan semantik konsumen | Maintainer `frontend` merawat source, dokumen dan tes terkait. Perubahan standar atau keputusan desain signifikan mengikuti persetujuan Project Owner. |
| Kontrak API, sesi, otorisasi server, data dan migrasi | Maintainer `backend` merawat kontrak, skema dan tes. Maintainer frontend mereview dampak konsumen. Pemilik proses mereview konsekuensi bisnis, dan pemilik Doran menyetujui perubahan pada kontrak identitas resmi. |
| Integrasi rilis, operasi dan host | Release Owner/Operations mereview dampak deployment bersama pemilik host dan maintainer terkait. `production` mengikuti batas deployment-only. Runbook dan bukti lintas repo berada di `docs` pada fase yang memilikinya. |

Gunakan penanggung jawab yang memang berwenang pada perubahan. Jika kewenangan atau akses belum jelas, catat gap dan tahan bagian yang memerlukan persetujuan. Batas publikasi bukti mengikuti [peta provenance dan akses](KNOWLEDGE_MIGRATION_PLAN.md#provenance-dan-akses-sumber).

- Gunakan aturan yang disetujui pada lingkupnya, source dan tes pada revisi untuk perilaku aktual, serta pin dan profil lingkungan untuk bukti historis. Bedakan prototipe, fixture, development, PoC, dan produksi. Saat sumber berbeda, catat perbedaan dan implikasinya di tempat yang memiliki klaim tersebut. [Sumber otoritatif per jenis klaim](KNOWLEDGE_MIGRATION_PLAN.md#source-of-truth-per-jenis-klaim)
- Gunakan entri KD yang relevan untuk keputusan bisnis atau lintas repo yang terbuka. Tambahkan entri hanya jika ada keputusan baru yang memerlukan pelacakan. Catat pilihan, dampak, approver yang berwenang, dan syarat penutupan. Usulan boleh disiapkan dengan statusnya. Perilaku yang mensyaratkan keputusan tetap tertahan sampai syaratnya terpenuhi.
- Saat keputusan disetujui, catat keputusan, alasan, lingkup, approver, tanggal berlaku dan bukti atau revisi pada sumber otoritatif. Perbarui dokumen domain untuk perilaku bisnis, Architecture Baseline untuk komitmen arsitektur lintas repo, dan decision record repo untuk keputusan teknis lokal. Perbarui indeks atau KD yang terdampak. Jika mengganti keputusan, pertahankan riwayat serta tautan ke penggantinya.

## Pemeliharaan dokumentasi

Perbarui bagian yang berubah bersama kode atau keputusan. Buat halaman hanya bila belum ada tempat yang sesuai. Perbarui indeks ketika cakupan navigasi atau lokasi dokumen berubah. Pakai tautan relatif di dalam repo, URL branch aktif untuk navigasi lintas repo, serta `org/repo@SHA:path` dan permalink untuk bukti yang harus tetap dapat ditelusuri.

| Perubahan | Lokasi pemutakhiran dan bukti |
|---|---|
| Fitur, rute atau alur UI | Dokumentasi fitur dan indeks yang relevan di frontend, termasuk state, akses yang terlihat, error, serta cara validasi. Perbarui catatan domain pusat jika kebutuhan, kriteria penerimaan atau rujukan lintas repo berubah. |
| Komponen | Registry dan panduan frontend bila public API, nama, lokasi, tanggung jawab atau cara pakai berubah. Perbarui note yang sudah ada bila isinya terdampak. Tautkan keputusan desain signifikan yang disetujui. |
| API | Backend merawat kontrak pemilik dan tes. Catat metode/path, profil, akses, perubahan payload/status/error dan kompatibilitas sesuai dampak. Frontend merawat tipe dan pemetaan state yang mengonsumsi kontrak. `docs` merawat rujukan lintas repo dan konsekuensi produk yang berubah. |
| Database | Backend merawat petunjuk skema dan migrasi terdampak, termasuk data lama, invariant, backfill, dan pemulihan yang relevan. Tautkan migrasi dan tes. Perbarui `docs` jika keputusan data, retensi, izin, impor atau gerbang lintas sistem berubah. |
| Kebutuhan bisnis | `docs` mencatat aturan, aktor, kondisi positif/negatif dan kriteria penerimaan pada note domain bersama tautan keputusan. Repo teknis menerapkan dan membuktikan aturan sesuai lingkup yang disetujui. |
| Keputusan arsitektur | Perbarui baseline/keputusan pada repo yang memiliki substansi. Perbarui petunjuk teknis dan rujukan yang terdampak pada repo pelaksana. Kaitkan bukti kelayakan dengan revisi dan profil yang diuji. |

## Definition of Done

- **Validasi.** Periksa diff dan jalankan pemeriksaan yang sesuai dengan dampak. Untuk Markdown, jalankan `git diff --check` sebelum staging dan `git diff --cached --check` sebelum commit, buka target dan anchor dari tautan yang disentuh, dan cocokkan klaim/status dengan sumbernya. Untuk kode atau kontrak, ikuti validasi repo pemilik dan buktikan jalur utama serta kondisi gagal yang terdampak. Catat perintah atau prosedur, hasil, dan profil yang relevan.
- **Dampak dokumentasi.** Agent memeriksa perilaku, state, akses, kontrak, data, URL, konfigurasi, dan rujukan yang terkait dengan diff. Agent memperbarui semua dokumen terdampak dalam lingkup yang diizinkan. Sebutkan path yang diperbarui di PR atau handoff. Jika tiada pembaruan diperlukan, tulis satu alasan konkret berdasarkan diff. Jika pembaruan wajib berada di repo lain yang belum bisa diubah, tautkan pekerjaan pasangan dan catat ketergantungannya.
- **Review dan bukti.** Tinjau scope, keputusan yang mengikat, dan bukti validasi. Dapatkan review dari pemilik yang diperlukan. Catat pemeriksaan yang gagal, belum dijalankan, atau menunggu akses beserta dampaknya. Pertahankan status pekerjaan sebagai checkpoint atau tertahan jika validasi wajib, dokumentasi terdampak, atau persetujuan yang diperlukan masih kurang.

## Koordinasi dan Git

1. Buat commit satu tujuan di repo pemilik, gunakan subjek tindakan yang jelas, dan sertakan perubahan dokumentasi teknis bersama perubahan kode terkait. Gunakan diff dan Git sebagai checkpoint. Simpan konteks tambahan di PR atau dokumen pemilik bila diperlukan agar sesi lain dapat melanjutkan.
2. Untuk pekerjaan lintas repo, sebutkan satu perubahan bersama dan tautkan PR atau commit pasangan dari setiap repo terdampak. Catat revisi yang diuji bersama, perubahan konsumen, urutan integrasi/aktivasi dan pemulihan yang relevan. Untuk perubahan yang memutus kompatibilitas, pertahankan perilaku kompatibel atau tahan aktivasi sampai pasangan, rollout, dan pemulihan siap. Pekerjaan yang bisa berdiri sendiri dapat selesai lebih dulu.
3. Gunakan branch dan PR untuk review sesuai alur yang berlaku. Review dapat meminta tanggapan maintainer repo lain atau pemilik proses pada bagian yang menyentuh tanggung jawabnya. Push langsung ke `main` hanya jika diotorisasi, pemeriksaan dan review yang diperlukan selesai, serta remote mengizinkannya. Periksa status remote sebelum push, gunakan fast-forward biasa, lalu verifikasi ref remote. Pertahankan kebijakan branch yang berlaku.
4. Handoff di PR atau catatan kerja menyebut repositori/revisi atau PR pasangan, ringkasan perubahan, bukti validasi, dampak dokumentasi, keputusan atau batas akses yang masih berlaku, serta tindakan lanjutan dan pemiliknya jika ada. Satu catatan cukup untuk tugas satu repo.

Pakai Git, Markdown, dan pemeriksaan repo yang tersedia. Tambahkan pemeriksaan otomatis hanya jika ada kesalahan berulang yang memiliki aturan deterministik dan biaya pemeliharaan yang sepadan. Routing review tetap berdasarkan perubahan dan tanggung jawab aktual sampai kepemilikan path cukup stabil untuk `CODEOWNERS`.

### Git Synchronization

Aturan ini berlaku di Desktop dan Cloud. Jalankan pemeriksaan dan sinkronisasi sebagai bagian dari task dengan perintah Git standar, tanpa automasi latar belakang atau skrip khusus.

1. Sebelum mulai bekerja, periksa branch aktif dan working tree dengan `git status --short --branch`, lalu catat revisi `HEAD`. Jalankan `git fetch` pada remote yang relevan dan bandingkan `HEAD` dengan ref remote terbaru yang menjadi acuan task. Jika fetch gagal atau ref acuan belum jelas, laporkan kendalanya sebelum mencoba sinkronisasi.
2. Sinkronkan repo yang relevan hanya jika branch aktif dapat maju langsung ke ref acuan dan perubahan lokal tetap utuh. Gunakan `git merge --ff-only --no-autostash --no-overwrite-ignore <ref-remote>`. Jangan otomatis berpindah branch, menjalankan stash, reset, atau rebase, maupun menimpa perubahan lokal. Jika fast-forward terhalang perubahan lokal, pertahankan working tree dan laporkan penghalangnya.
3. Jika ada konflik atau riwayat lokal dan remote telah divergen, hentikan pekerjaan di repo terdampak dan laporkan kepada Project Owner. Sertakan repo, branch, revisi lokal dan remote, serta konflik atau divergensi yang ditemukan. Pekerjaan yang independen di repo lain dapat dilanjutkan.
4. Setelah pekerjaan selesai, lakukan validasi dan pembaruan dokumentasi sesuai [Definition of Done](#definition-of-done), lalu commit dan push sesuai [Koordinasi dan Git](#koordinasi-dan-git), otorisasi yang berlaku, dan kebijakan branch.
