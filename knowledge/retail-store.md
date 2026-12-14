# Retail Store · Cabang, pembukaan, dan KV

[Knowledge Base](../README.md) · [Open Decisions](../OPEN_DECISIONS.md#keputusan-modul)

**Usulan · RTL-01–04.** Cabang beridentitas stabil dapat terkait dengan beberapa pembukaan dan tugas KV. Alur mengaitkan vendor, pelaksana, CC, keputusan atas versi desain dan waktu pengiriman. Timeline pembukaan dan deadline KV mempunyai histori masing-masing. Pemilik proses/data Retail menetapkan kode master, otoritas pencatatan ACC eksternal, audiens event, periode pembanding dan ambang performa. [PRD terpin][prd] · [Blueprint Retail][blueprint] · [KD-16](../OPEN_DECISIONS.md#keputusan-modul)

| Jejak | Bukti implementasi pada snapshot |
|---|---|
| Cabang dan vendor → pembukaan → timeline Branding | Portal development menyediakan katalog, histori cabang dan timeline. Fixture menguji penggunaan ulang kecocokan cabang persis dan akses Branding yang terbatas pada progres terkait. [Route Portal][portal] · [Skema katalog][catalog] · [Skema pembukaan][opening] · [Tes Retail][test] |
| Tugas KV → ACC eksternal dicatat → pengiriman atau batal | Route development memisahkan peserta, file, status dan deadline. Fixture memeriksa akses baca CC dan pencabutan akses file, serta perekaman keputusan versi yang berlaku dan waktu kirim aktual. [Route Portal][portal] · [Skema tugas][task] · [Tes Retail][test] |
| Jadwal berubah → laporan performa | Fixture menguji perubahan jadwal opening yang mempertahankan deadline KV dan pemisahan status batal dari hitungan ketepatan. Grant laporan diperiksa terpisah dari Branding. [Route fixture][fixture] · [Tes Retail][test] |

**Penerimaan.** Tes fixture memberi contoh penolakan akses dan histori dengan data sintetis. Pembaca UI perlu kontrak development atau rilis yang ditinjau backend dan pemilik proses. Pemetaan data lama membutuhkan keputusan pemilik sebelum menyamakan identitas cabang atau membawa histori. [KD-08](../OPEN_DECISIONS.md#kd-08--data-legacy) · [Kriteria pilot](arah-produk-dan-pilot.md#jejak-penerimaan)

## Store Branding · identitas, jadwal, dan progres

Aturan di bawah adalah **usulan RTL-01–04**. Identitas cabang dan vendor nyata, izin pencatatan eksternal dan ambang operasional memerlukan review KD-08 dan KD-16.

- Cari kode cabang resmi terlebih dahulu. Jika tidak ada, pakai nama dan lokasi ternormalisasi dengan informasi pembeda yang memadai. Kecocokan persis dapat memakai ID yang ada. Nama serupa atau lokasi ambigu memberi kandidat review, tanpa auto-merge. Pembuatan cabang baru dari tugas KV bersifat atomik dengan task. Dua pengajuan berbeda untuk cabang yang sama dapat menghasilkan dua task sah dengan satu ID cabang. Koreksi nama/lokasi/kode mempertahankan ID dan histori.
- Manajer mengelola agenda dan tahap. SPV dan akun dengan grant Branding lihat memiliki akses baca. Tugas KV yang ditampilkan dari toko recheck izin per tugas. Cabang tanpa tanggal muncul sebagai Belum Terjadwal. Pergeseran bulan untuk agenda yang sama mengubah kelompok timeline memakai tanggal rencana terbaru dan menyimpan alasan, waktu, aktor dan tanggal lama. Pembukaan baru yang terpisah membuat agenda baru pada ID cabang yang sama.
- Tahap awal mencakup desain/produksi Branding, instalasi, serah terima, dan publikasi opening. Tahap dapat berjalan paralel. PIC dan tenggat disimpan bila tersedia. Tandai tahap tidak berlaku dengan alasan. **Progres = tahap wajib yang berlaku dan selesai ÷ semua tahap wajib yang berlaku × 100%.** Jika penyebut nol, tampilkan belum tersedia. Agenda selesai ketika seluruh tahap wajib yang berlaku selesai dan Manajer menutupnya. Tanggal buka aktual terpisah dari penutupan agenda. Pembatalan tetap di histori dan dikeluarkan dari jadwal aktif.
- Ringkasan tahun menghitung ID cabang unik yang memiliki agenda aktif di tahun itu. Bulan menggunakan tanggal rencana terbaru. On Progress berarti tahap sudah berjalan dan belum semua wajib selesai. Terlambat adalah penanda bila tahap terbuka melewati tenggat atau tanggal rencana buka lewat tanpa tanggal aktual. Terlambat dapat beririsan dengan On Progress. Menyelesaikan satu KV atau mengubah opening tidak menyelesaikan tahap Branding atau mengubah deadline KV otomatis.

## KV · tugas, versi, dan metrik

| Langkah | Aktor dan kriteria usulan |
|---|---|
| Buat task | Manajer memilih cabang, vendor wajib, satu atau lebih Designer, CC opsional, PIC vendor jika diperlukan, target dan file terkait. Designer yang ditugaskan mengunggah versi. CC dapat membaca tugas terkait. Hanya grant penugasan membuka upload, dan perubahan status memerlukan Leader berwenang. |
| ACC Draft → Proses Design → Approve Design | Pemeriksaan dilakukan pihak berwenang di luar Portal. Leader mencatat keputusan, versi yang diperiksa, waktu kejadian dan pencatat. Jika hasil perlu koreksi, kembali ke tahap kerja dengan alasan. Keputusan terhadap versi basi ditolak. Versi final pengganti perlu persetujuan yang sesuai. |
| Kirim Email atau Batal | Leader mencatat waktu kirim aktual yang terpisah dari cap waktu pencatatan serta versi yang dikirim. Pengiriman menutup pekerjaan KV. Pembatalan menyimpan waktu dan alasan, dengan bucket terpisah dalam laporan. |
| Perubahan deadline atau peserta | Simpan target awal, nilai lama/baru, waktu dan aktor. Tinjau akses langsung detail/file saat penugasan atau CC berubah. Jika upload gagal, pertahankan versi lama. Ulangi submit dengan identitas yang sama tanpa membuat task baru. |

**Rumus usulan.** Ambil cohort dari tanggal dibuat pada periode yang dipilih dan tampilkan status terkini. Ketepatan memakai deadline terbaru. Dikirim pada hari deadline masih tepat waktu, dikirim sesudahnya terlambat, dan task terbuka setelah tanggal deadline menjadi overdue. Task tanpa deadline dan task batal adalah bucket sendiri. Keluarkan batal dari hitungan ketepatan beserta penyebut persentasenya. Rasio progres adalah jumlah selesai dibanding total cohort dengan status lain ditampilkan terpisah. Rata-rata durasi memakai selisih buat → kirim aktual pada task selesai yang datanya lengkap. Tanpa sampel, tampilkan belum tersedia. Bottleneck memakai ukuran antrean aktif atau waktu tunggu tahap dari histori, dengan penanda data kurang lengkap. Perbandingan bulan/tahun menampilkan rentang setara atau menyatakan rentang parsial. Ambang prioritas masih terbuka.

**Penerimaan.** Uji perubahan bulan, buka ulang agenda, tahap tanpa penyebut, dua pengajuan untuk cabang yang sama, kasus cabang ambigu, ACC basi, revoke CC/file, finish tepat pada tanggal deadline dan waktu pengiriman berbeda dari pencatatan. Grant lihat Branding, laporan performa, dan detail/file task diperiksa terpisah. Histori lama mencatat label *Progress Design* dan *Approval Design* sebagai padanan *Proses Design* dan *Approve Design*. Label lama saja belum membuktikan versi yang di-ACC atau waktu kirim aktual. [Pemetaan data](kontrak-dan-data-legacy.md#rekonsiliasi-per-keluarga-data)

[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#retail-store
[blueprint]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Retail%20Store
[portal]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L390-L432
[fixture]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/retail.php
[catalog]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_094000_create_portal_retail_catalogs.php
[opening]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_094100_create_portal_retail_openings.php
[task]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_094200_create_retail_kv_tasks.php
[test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureRetailTest.php
