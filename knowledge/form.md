# Form · Penerbitan, pengisian, dan akses respons

[Knowledge Base](../README.md) · [Open Decisions](../OPEN_DECISIONS.md#keputusan-modul)

**Usulan · FRM-01–04.** Pengelola menyusun dan preview draft, menerbitkan versi, memilih mode akses pengisian dan mengelola respons. Blueprint mengusulkan edit jawaban bersyarat, termasuk opsi tautan pribadi untuk mode tanpa login. Pemilik proses/data dan IT Security menetapkan cakupan publik, transfer owner, field, akses edit dan ekspor, serta retensi. [PRD terpin][prd] · [Blueprint][blueprint] · [KD-17](../OPEN_DECISIONS.md#keputusan-modul)

| Langkah | Aktor, state dan bukti |
|---|---|
| Editor → preview → terbit atau tutup | Tes fixture memeriksa izin editor, preview tanpa pencatatan respons, versi terbit immutable dan penolakan pengisian setelah close. Portal development mempunyai route draft dan versi sendiri. [Route Portal][portal] · [Route fixture][fixture] · [Skema versi][version] · [Tes Form][test] |
| Pengisi → kirim → edit | Fixture memeriksa keunikan respons login lintas versi dan edit menurut definisi asal. Portal development mendaftarkan akses pengisian publik di dalam gerbang development. Rancangan tautan edit dan semantik mode publik memerlukan keputusan serta pengujian tersendiri. [Route Portal][portal] · [Skema respons][response] · [Tes Form][test] |
| Pengelola → baca, histori definisi → ekspor atau hapus | Fixture menguji izin baca dan CSV secara terpisah dan pencarian definisi sesuai versi respons. Route development memuat aksi masing-masing dan pencatatan lifecycle retensi. [Route Portal][portal] · [Skema akses][access] · [Skema retensi][retention] · [Tes Form][test] |

**Penerimaan.** Review perlu membuktikan isolasi versi dan izin, penutupan akses, serta kebijakan pengumpulan, ekspor, penghapusan dan delivery yang disetujui. Backend merawat aturan server. Frontend mereview pengalaman editor dan pengisi pada slice terpilih. [KD-10](../OPEN_DECISIONS.md#kd-10--kebijakan-data-storage-dan-delivery) · [KD-17](../OPEN_DECISIONS.md#keputusan-modul)

## Perilaku produk untuk desain dan QA

Aturan dalam bagian ini adalah **usulan FRM-01–04**. Set fitur aktif mengikuti KD-17. Gunakan form dan isian sintetis saat menguji.

### Editor, preview dan versi

Admin, Manajer dan SPV merupakan calon role pembuat. Pemilik draft mengatur editor, mode pengisian, opsi edit, publish, dan close. Editor yang ditunjuk dapat menyunting draft. Grant baca respons dan ekspor ditetapkan secara terpisah. Hak transfer kepemilikan belum final.

1. Draft berisi judul, tujuan, bagian, pesan konfirmasi, urutan pertanyaan, validasi dan logika. Tipe awal yang diusulkan meliputi teks pendek, paragraf, pilihan tunggal/ganda, dropdown dan tanggal. Gunakan ID pertanyaan dan pilihan stabil ketika label atau urutan berubah. Nama dan email hanya diminta jika ditambahkan, serta hanya wajib bila dikonfigurasi.
2. Aturan cabang boleh merujuk jawaban yang sudah bisa diberikan. Cegah siklus, rujukan ke kondisi di masa depan dan pilihan yang dihapus. Preview menjalankan jalur pengisi tanpa membuat respons. Konflik revisi draft meminta editor memuat atau membandingkan versi terbaru sebelum menyimpan.
3. Publish membekukan versi berisi definisi, logika, mode, dan penerbit. Perubahan menghasilkan draft versi berikutnya. Form tertutup tetap memiliki histori versi dan respons bagi viewer yang berizin. Rancangan awal menonaktifkan edit respons sebagai bawaan.

### Mengisi dan mengubah respons

- Mode Wajib login mengembalikan pemakai ke Form seusai autentikasi dan mengecek lagi sesi saat submit. Terapkan satu respons per pasangan akun/Form lintas versi dan pada pengiriman bersamaan. Mode Tanpa login mengizinkan akses pengisi selama publikasi terbuka sesuai kebijakan yang disahkan. Pengulangan upaya yang sama memakai identitas submit yang sama.
- Saat jawaban cabang berubah, pertanyaan yang tersembunyi berhenti menjadi syarat dan jawabannya tidak ikut dikirim. Keputusan pemulihan jawaban tersembunyi saat cabang kembali dipilih masih terbuka. Maju/mundur, fokus saat gagal validasi dan konfirmasi harus berfungsi pada keyboard dan layar kecil.
- Server memvalidasi terhadap versi dan cek ketersediaan saat simpan. Jika form sudah ditutup atau tab submit pertama masih memakai versi lama, tampilkan status dan arahkan ke versi terbaru bila masih dibuka. Jika simpan berhasil tetapi respons jaringan hilang, retry memberi status respons yang sama. Kegagalan menjaga isian sejauh memungkinkan di sesi itu.
- Edit memperbarui ID respons dan definisi versi awal, menyimpan waktu kirim dan edit. Untuk mode login, periksa akun pemilik pada tiap edit. Untuk mode publik, tautan edit pribadi masih usulan dan memerlukan keputusan masa berlaku, revokasi dan proteksi. Saat opsi edit tidak aktif pada versi asal, jangan mengizinkan edit melalui URL langsung. Kebijakan edit setelah penutupan perlu konsisten dengan kontrak yang diterima.

### Respons, ekspor dan penerimaan

Daftar dan ekspor difilter menurut Form, tanggal dan versi sesuai grant. Jawaban lama tetap memakai label/pilihan versi respons, termasuk pertanyaan yang telah dihapus dari versi terbaru. Identitas teknis yang hanya dipakai untuk deduplikasi bukan kolom laporan otomatis. Jawaban identitas yang memang ditanyakan mengikuti izin dan retensi. Upload, notifikasi respons baru, serta retensi operasional belum ditetapkan. Uji edit lintas pemilik, ekspor oleh viewer baca saja, duplicate submit lintas versi, close pada tab terbuka, konfigurasi logika tak valid, preview tanpa rekaman, dan kemampuan melihat definisi historis tanpa membaca respons lain.

**Provenance.** FRM-01–04, Pembuatan dan Penerbitan Form, Pengalaman Pengisian Form, Respons dan Akses Form, Tabel Form, serta skenario uji lintas modul. Pin blueprint pada bagian sumber tetap tersedia untuk verifikasi, sedangkan route dan tes di atas menunjukkan perilaku development/fixture.

[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#form
[blueprint]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Form
[portal]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L313-L341
[fixture]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/fixture-forms.php
[version]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_100000_create_portal_form_versions.php
[response]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140000_create_portal_form_responses.php
[access]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140200_create_portal_form_response_access.php
[retention]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_07_140100_create_portal_form_retention_events.php
[test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureFormTest.php
