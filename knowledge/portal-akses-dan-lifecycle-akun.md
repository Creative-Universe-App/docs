# Fondasi Portal · Izin, sesi, dan lifecycle akun

[Login, Onboarding, dan Home](portal-login-onboarding-home.md) · [Main App](main-app.md) · [Open Decisions](../OPEN_DECISIONS.md)

Aturan dan skenario di sini adalah **usulan FND-01–03** untuk review. Arsitektur yang disetujui mewajibkan pemeriksaan aksi dan objek pada server. Bukti backend development dan fixture berlaku pada profil dan pin masing-masing.

## Keputusan akses per tindakan

Server mengevaluasi sesi, status akun, role aktif, grant tambahan, cakupan objek, tindakan dan state terbaru. Satu panel dapat berisi aksi dengan izin berbeda. Role historis menjelaskan transaksi atau laporan lampau. Untuk akses saat ini, periksa role dan keanggotaan efektif. Penyembunyian tombol hanya memandu pengguna.

| Aktor | Cakupan yang diusulkan | Kasus penolakan dan pemeriksaan |
|---|---|---|
| Admin lokal | Pengelolaan akun umum, keputusan role terbatas, grant tambahan HRD dan eskalasi Creative. Izin audit, pengelolaan dan maintenance dievaluasi per aksi. | Tautan panel atau grant audit tidak menetapkan hak atas semua aksi, file atau komunikasi pribadi. |
| Manajer Creative | Cakupan Creative lintas pekerjaan. Menangani review rutin, pengelolaan anggota dalam hierarki dan koordinasi ulang tugas. | Penetapan role pimpinan yang dicadangkan tetap melalui Admin. Aksi terhadap diri sendiri atau atasan mengikuti matriks yang disahkan. |
| SPV Design | Review onboarding rutin dan pengelolaan yang diizinkan, pengawasan tugas Design, penilaian Designer dan tiket dalam cakupan. | Akses ke objek produksi Foto/Video tidak tersirat oleh role SPV. Grant baca task dan hak mengubahnya terpisah. |
| Creative Agent | Aksi pada penugasan yang sah, khususnya aksi produksi per tahap. Profil sendiri hanya dapat menyunting atribut yang diizinkan. | Role atau spesialisasi yang cocok belum cukup jika akun kehilangan assignment atau objek berada pada state yang menolak aksi. |
| User luar Creative | Akses umum sesudah onboarding, permintaan kerja sendiri dan perpindahan mandiri antar divisi non-Creative yang tersedia. | Opsi Creative hanya melalui jalur berwenang. Izin tambahan HRD membuka bagian Assessment yang diberikan dengan Home User tetap berlaku. |

Versi Guidebook mencantumkan Admin bersama Manajer dan SPV untuk review Creative. Blueprint project-notes memisahkan Manajer/SPV sebagai reviewer rutin dan Admin sebagai eskalasi/sistem. Review domain perlu memilih wewenang per aksi, termasuk reviewer rutin, delegasi, role yang boleh ditetapkan dan konflik slot. Uji development pada alur Portal memberi bukti scope, slot dan atomicity. [KD-04](../OPEN_DECISIONS.md#kd-04--matriks-otorisasi-dan-hierarki) · [Approval dan akses development](portal-login-onboarding-home.md#aktor-dan-izin)

## Sumber identitas, sesi, dan atribut

- Doran menangani bukti identitas eksternal. Registry Portal menyimpan ID internal stabil dan relasi ke identitas sumber. Pengguna lokal dan eksternal bisa mempunyai nama atau kontak serupa. Penautan hanya boleh mengikuti identitas stabil yang disahkan. Kegagalan, timeout dan respons tidak lengkap dari provider perlu dibedakan dari kredensial ditolak. Pertahankan jalur bantuan saat login belum tersedia.
- Login mengawali sesi terbatas ketika onboarding belum selesai. Setelah profil non-Creative lengkap atau permohonan disetujui, request berikut yang berhak mempromosikan sesi dan merotasi identitas sesi terbatas. Saat pemohon pertama ditolak, rancangan menghapus data permohonan awal. Hasil penolakan harus dibatasi ke sesi pemohon dan umur yang ditetapkan. Login kembali memulai onboarding baru sesuai kebijakan retensi. Persetujuan profile mencakup role, slot dan keanggotaan dalam transaksi yang sama.
- Kebijakan perangkat menggunakan sesi per perangkat dan limit yang dapat dikonfigurasi. Saat batas tercapai, pengguna memilih perangkat yang akan diakhiri sebelum sesi baru mendapat akses. Tampilkan perangkat saat ini dan waktu aktivitas terakhir yang tersedia. Keluar satu perangkat memutus sesi itu. Keluar semua perangkat mencakup sesi saat ini. Status sukses baru ditampilkan setelah revokasi berhasil. Perubahan kredensial lokal memerlukan verifikasi saat ini dan kebijakan rotasi atau pencabutan sesi. Audit login dibatasi oleh viewer dan retensi yang disahkan.
- Atribut identitas dan kontak berbeda dari keanggotaan. Nama resmi yang tersedia dapat mengisi onboarding, sementara profil yang telah disimpan tidak tertimpa setiap login. Bila nama tidak tersedia, minta pengisian sebelum langkah divisi. Koreksi sumber dan perubahan nama resmi memakai jalur yang berwenang. Username provider tampil baca-saja. Akun non-Creative dan anggota Creative memiliki batas edit nama sendiri yang berbeda. Kontak boleh dibaca pemilik dan pengelola yang berwenang. Perubahan foto sendiri mempertahankan foto lama sampai referensi baru tersimpan. Hapus foto mengembalikan avatar inisial. Akses foto mengikuti konteks saat file dibuka.

## Status akun dan peralihan

| Peristiwa | Usulan data dan akibat | Kasus penerimaan |
|---|---|---|
| Pindah sesama divisi non-Creative | Validasi divisi aktif, catat divisi awal dan tujuan, pertahankan role User. | Permintaan langsung memilih Creative pada jalur mandiri ditolak. |
| User aktif masuk Creative melalui pengelola | Periksa kewenangan dan role tujuan, tulis keanggotaan dan izin efektif bersama. | Role pimpinan tidak teralokasi dua kali. Pilihan role tidak sah meninggalkan kondisi semula. |
| Anggota pindah ke luar Creative | Tutup rentang aktif Creative dan terapkan hak User saat efektif. Tinjau tugas dan akses, termasuk grup dan file. | Tautan pekerjaan lama dengan akses yang dicabut ditolak pada request berikutnya. Histori tetap tersedia bagi pihak berwenang. |
| Suspend dan resume | Simpan alasan, aktor, waktu efektif dan opsi berakhir bila disetujui. Hentikan akses dan sesi saat efektif. Pengakhiran penangguhan tidak menghidupkan sesi yang telah dicabut. | Status aktif, dijadwalkan dan berlaku dibedakan. Jika scheduler diperlukan, buktikan kondisi sebelum dan sesudah waktu efektif memakai clock yang dikendalikan. |
| Resign dan reaktivasi | Batasi berdasarkan hierarki, akhiri akses dan pisahkan histori keanggotaan dari kredensial. Jika orang yang sama kembali, hubungkan ke ID stabil dan pilih ulang divisi/role sesuai izin dan slot. | Admin untuk mantan Manajer, Manajer/Admin untuk mantan SPV, pimpinan sesuai cakupan untuk mantan Creative Agent tetap usulan. Riwayat dipertahankan dan sesi lama tetap berakhir. |
| Pemulihan Admin terakhir | Jalur pemulihan berwenang dengan audit dan pencegahan kehilangan seluruh akses pengelola. | Uji pemulihan sah dan penolakan pemohon yang tak berhak dalam sandbox. Rincian prosedur operasional berada pada kanal berizin. |

**QA minimum.** Uji sesi terbatas, kedaluwarsa dan dicabut dari beberapa perangkat, penolakan mutasi read-only lewat API, perubahan role ketika halaman masih terbuka, konflik dua reviewer, perpindahan yang mengubah tugas aktif, rollback jika penulisan gagal, link lama setelah pencabutan, dan pemulihan akun legitim. Lihat bukti, metode dan kontrak snapshot pada [alur Portal](portal-login-onboarding-home.md#bukti-pengujian-dan-tingkat-penerimaan). Parameter resmi sesi, katalog, data provider dan matriks final menunggu [KD-03–06](../OPEN_DECISIONS.md#kd-03--sesi-dan-pemulihan-akun).

**Provenance.** FND-01–03 serta blueprint Autentikasi dan Sesi, Pengelolaan Akun, Peran dan Hak Akses, Profil Anggota Divisi Creative, dan Onboarding. Versi lama dan tes integrasi langsung tersimpan sebagai histori. [Pin Fondasi Portal dan pembanding](../KNOWLEDGE_MIGRATION_PLAN.md#provenance-dan-akses-sumber)
