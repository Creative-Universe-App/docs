# Roadmap Creative Universe sampai persiapan produksi

[Checklist](README.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md) · [Keputusan KD](../OPEN_DECISIONS.md) · [Gerbang B1–B7](../ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi)

## Cara menjalankan roadmap

- Nomor langkah menunjukkan urutan kerja produk. Delapan fase resmi mengikuti [Master Plan](../MASTER_PLAN.md#fase-pengembangan). KD-02 menentukan pilot, penerima UAT dan pengecualian. Tentukan jadwal setelah cakupan dan kapasitas diketahui.
- Buka checklist modul untuk kriteria per ID. Bandingkan UI, API, integrasi dan izin staging pada revisi aktif. Kerjakan lapisan yang kurang sesuai prioritas P0 → P1 → P2. Setiap ID memiliki satu langkah utama. Tanda — di kolom ID berarti uji ulang atau pemeriksaan gabungan.
- Kolom prasyarat menunjukkan kebutuhan spesifik. Periksa keputusan KD bersama pemiliknya sebelum mengaktifkan perilaku terkait. Jika tertahan, catat alasan, pemilik dan syarat pembukaan di [Hambatan](OPEN-ISSUES.md). Lanjutkan pekerjaan independen, termasuk Retail dan Form ketika izinnya siap.
- **Tahap 01–12** mengikuti [jalur staging dan produksi](../ARCHITECTURE_BASELINE.md#jalur-staging-dan-produksi). Periksa kompatibilitas ekspor statis saat menambah fitur. Pastikan rute dinamis, gambar dan akses data dapat berjalan tanpa server Next.js. Gunakan API Laravel saat runtime dan batasi gateway Next.js untuk development.
- Untuk rute dijeda, periksa kontrak dan role, izinkan hanya operasi staging yang diperlukan, uji akses sah dan penolakan, lalu aktifkan halaman serta navigasinya sesuai cakupan. Uji kembali tautan langsung. Nomor tahap tidak otomatis membuka akses.
- **Terjadwal** berarti belum ada hasil langkah yang dicatat di sini. **Parsial** berarti masih ada skenario terbuka. **Uji ulang lulus** terbatas pada kasus dan lingkungan yang disebut. Gunakan **Tertahan** untuk hambatan terkonfirmasi dan **Diterima** setelah persetujuan pemilik. Tautkan bukti ke modul, lalu perbarui status pada baris terkait.
- Sebelum menutup tiap tahap, cocokkan hasil dengan [catatan QA](#catatan-qa-per-id), uji ulang kegagalan dan minta penerimaan untuk cakupan terpilih. Simpan pengecualian dan tindak lanjut lintas tahap secara eksplisit. Hitungan QA di Progres mengikuti checklist modul.

## Navigasi tahap

[01 Fondasi, login dan sesi](#tahap-01) · [02 Onboarding, Account dan Home](#tahap-02) · [03 Notifications dan Messages](#tahap-03) · [04 Administrasi dan pimpinan](#tahap-04)

[05 ODCS Design](#tahap-05) · [06 ODCS Video dan Foto](#tahap-06) · [07 Creative Space](#tahap-07) · [08 Retail Store](#tahap-08)

[09 Form](#tahap-09) · [10 Crea AI](#tahap-10) · [11 Support](#tahap-11) · [12 Integrasi lintas modul](#tahap-12)

[13 Performa dan keamanan](#tahap-13) · [14 Database dan pemulihan](#tahap-14) · [15 Paket produksi dan deployment cPanel](#tahap-15) · [16 Persiapan produksi dan keputusan rilis](#tahap-16)


## Tahap 01

**Fondasi, login dan sesi** · [Fondasi](01-foundation.md) · [Autentikasi](02-authentication.md)

Gunakan akun uji terpisah. Konfirmasi profil di KD-11, kebijakan sesi di KD-03 dan identitas resmi di KD-06. Catat sejak awal kendala host, akses file, pemulihan dan performa.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 01.01 | FND-006, AUT-001, AUT-007 | Pengunjung | Buka login, coba input kosong, tampilkan sandi, submit lambat dan ulangi setelah 419. | Validasi lokal tanpa request. CSRF diperbarui, indikator langsung terlihat dan submit tunggal. | Uji ulang lulus · [QA awal](02-authentication.md#qa-tahap-01-urutan-1--20-desember-2026) dan [pelengkap lg](02-authentication.md#pelengkap-qa-0101-pada-viewport-lg) · 1152×800, validasi lokal, satu submit pada Slow 3G, 419 lalu pulih. |
| 01.02 | — | 01.01 | Ulangi Enter sebelum dan sesudah hidrasi dengan data sintetis. | Sebelum hidrasi tidak ada kiriman. Sesudahnya login lewat body POST tanpa kredensial di URL. | Uji ulang lulus · [e1c62d5](02-authentication.md#qa-tahap-01-urutan-1--20-desember-2026) · P0 URL diperbaiki di FE `bd95db5`. |
| 01.03 | AUT-002, AUT-003, AUT-006 | 01.02 | Coba sandi salah dan benar untuk lokal dan Doran. Cocokkan sesi dan tujuan browser. | 401 untuk sandi salah. Lokal completed menuju Home, Doran onboarding_required menuju /onboarding. Lengkapi pending di 02.03. | Parsial · [1f774ac](02-authentication.md#qa-tahap-01-urutan-2--20-desember-2026) · dua jalur berhasil, pending belum diuji di browser. |
| 01.04 | FND-001, FND-002, FND-003, FND-004, FND-005 | 01.03 completed | Buka Home → Account → Settings → Home, Back dan akses langsung dengan cache kosong dan terisi. | Dokumen tetap saat navigasi internal. Logo, kontrol dan fokus stabil. Skeleton terbatas pada data yang ditunggu. | Uji ulang lulus · [QA awal](01-foundation.md#qa-tahap-01-urutan-3--20-desember-2026), [pelengkap lg](01-foundation.md#pelengkap-qa-0104-pada-viewport-lg) dan [uji ulang logo](01-foundation.md#uji-ulang-logo-settings-pada-0104) · Logo kembali berfungsi setelah sidebar dibuka kembali. Urutan render navbar mengikuti 01.10. |
| 01.05 | FND-007 | 01.04 | Hitung request saat masuk Settings, berganti panel dan Back/Forward. | Satu GET per devices, history dan preferences saat pertama dibuka. Tidak ada duplikasi sesi atau profil. | Uji ulang lulus · [77e3cd2](01-foundation.md#qa-tahap-01-urutan-3--20-desember-2026) · FE `17a5d52`, 390 normal dan 1440 Slow 3G di development. |
| 01.06 | AUT-004, AUT-005 | 01.03, sesi aktif | Reload Home dan halaman privat. Biarkan sesi habis lalu akses ulang. Login kembali, logout dari UI, tekan Back dan reload. | Identitas tetap saat sesi valid. Sesi habis ditangani tanpa loop. Logout membatalkan sesi di server dan Back tidak menampilkan data privat. | Terjadwal |
| 01.07 | FND-008 | 01.06 | Isi cache profil A, logout, masuk B di tab yang sama. Ulangi dengan request A yang terlambat dan tab kedua. | Nama, foto, menu, data dan respons A tidak muncul pada B. Catat urutan request dan hasil Back. | Terjadwal |
| 01.08 | AUT-008, AUT-009, AUT-012 | KD-03 | Uji ambang percobaan, jeda, perangkat tambahan dan jalur pemulihan yang disetujui. | Catat 429, kapan dapat mencoba lagi, sesi mana yang bertahan dan bukti verifikasi pemilik akun. | Terjadwal |
| 01.09 | FND-012, AUT-010 | 01.06 | Putus jaringan saat bootstrap Home dan saat sesi aktif. Sambungkan lagi dan pilih retry. | Gangguan sementara dibedakan dari sesi invalid. Sesi sah pulih tanpa login ulang atau request berulang tanpa batas. | Terjadwal |
| 01.10 | — | 01.04 | Rekam urutan render Home sesudah login pada cache dingin dan hangat, jaringan normal dan lambat. | Laporkan frekuensi serta selisih waktu konten dan navbar. Uji ulang perbaikan atau catat kondisi jika tidak terulang. | Terjadwal |
| 01.11 | FND-010, FND-011 | 01.04 | Periksa AppShell, grid, daftar bersama, jarak skeleton dan batas scroll di kelima rentang. | Lampirkan matriks ukuran termasuk lg, perubahan orientasi dan batas panel tanpa overflow atau kehilangan input. | Terjadwal |
| 01.12 | FND-009, FND-013 | 01.11 | Ubah light, dark dan system. Telusuri login, drawer, popover dan dialog dengan keyboard serta pembaca layar. | Tema bertahan sesuai preferensi. Label, kontras, fokus kembali dan pengumuman error dapat diperiksa. | Terjadwal |
| 01.13 | FND-014 | 01.05, 01.10 | Ukur login sampai Home bisa digunakan, perpindahan rute dan reload Account. Pisahkan waktu JS, API dan gambar. | Catat revisi, jaringan, cache, ukuran transfer, waterfall dan metrik awal sebagai pembanding tahap 13. | Terjadwal |
| 01.14 | AUT-011 | 01.06–01.13, KD-06 | Ulangi kasus gagal. Tinjau matriks login, sesi, pemetaan identitas resmi dan kegagalan provider bersama pemilik. | Catat penerimaan per ID dan reviewer. Biarkan pending di 02.03 serta verifikasi profil resmi di 15.01 terbuka sampai terbukti. | Terjadwal |

## Tahap 02

**Onboarding, Account dan Home** · [Onboarding](03-onboarding.md) · [Account](04-account.md) · [Home](05-home-navigation.md)

Mulai dengan sesi tahap 01. Siapkan pemohon baru, pemeriksa berizin dan akun di luar lingkup. Selesaikan alur approval minimum sebelum dashboard lengkap.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 02.01 | ONB-001, ONB-002, ONB-003, ONB-011 | KD-05 | Muat status dan katalog divisi, periksa nama, kirim pilihan non-Creative. Coba data invalid dan submit ulang. | Divisi tersimpan sekali, tujuan sesudah reload sesuai status dan tidak muncul antrean Creative palsu. | Terjadwal |
| 02.02 | ONB-004, ONB-005, ONB-006 | 02.01 | Kirim permohonan Creative, buka status, tunggu polling lalu tekan Back to login. | Satu permohonan pending. Polling berhenti ketika keluar dan sesi server berakhir. | Terjadwal |
| 02.03 | ONB-007, ONB-008, ONB-009, ONB-010 | 02.02, KD-04 | Login ulang sebagai pending untuk AUT-006. Verifikasi izin staging creative-approvals. Buka antrean dan detail, tolak satu permohonan dan setujui lainnya. | Browser menuju status yang tepat. Pemohon menerima hasil, alasan dan histori sesuai izin. Pemeriksa di luar lingkup ditolak. | Terjadwal |
| 02.04 | ACC-001, ACC-002, ACC-003, ACC-004 | Akun completed | Baca dan ubah profil serta divisi melalui jalur yang diizinkan. Bandingkan dengan navbar dan sesi baru. | Nilai valid bertahan, perubahan terlarang ditolak dan identitas diperbarui tanpa memuat ulang shell. | Terjadwal |
| 02.05 | ACC-005, ACC-006, ACC-007 | 02.04, KD-10 | Tambah, ganti dan hapus foto. Coba file invalid dan periksa avatar setelah reload. | Foto terbaru tampil di profil dan navbar. File lama tidak muncul kembali dari cache. | Terjadwal |
| 02.06 | ACC-008, ACC-011, ACC-012, ACC-013, ACC-014 | KD-03, izin sandi | Uji ganti sandi sesuai provider, histori, cabut satu perangkat lalu logout semua. | Sesi sasaran kehilangan akses, histori sesuai tindakan. Catat blokir sandi staging terpisah dari pemeriksaan perangkat. | Terjadwal |
| 02.07 | ACC-009, ACC-010, ACC-015, ACC-016 | 02.04 | Periksa panel Settings, aksi foto, ruang bawah Security, tema dan bahasa bila masuk cakupan. | Preferensi konsisten setelah login ulang. Perubahan panel dan viewport menjaga posisi serta akses tombol. | Terjadwal |
| 02.08 | HOM-001, HOM-002, HOM-003, HOM-012 | KD-04, KD-12 | Bandingkan proyeksi API dengan salam, role dan aksi lanjut pada Home untuk tiap akun. | Pekerjaan sesuai pengguna. Data kosong dan perubahan role tidak meninggalkan aksi lama. | Terjadwal |
| 02.09 | HOM-004, HOM-005, HOM-011, HOM-013, HOM-014 | 02.08 | Petakan launcher, shortcut, Explorer, dashboard dan AI ke rute UI aktif. Uji akses langsung ke tujuan dijeda. | Tujuan aktif dapat dibuka sesuai hak. Tujuan tertunda tidak mengarah ke 404 atau URL API. | Terjadwal |
| 02.10 | HOM-006, HOM-007, HOM-008, HOM-009, HOM-010 | 02.08 | Uji pekerjaan, Attention dan detailnya, agenda serta showcase dengan data tersedia dan kosong. | Cocokkan setiap kartu dengan sumber dan pemiliknya. Ulangi kartu yang menunggu data domain di tahap 12. | Terjadwal |

## Tahap 03

**Notifications dan Messages** · [Notifications](06-notifications.md) · [Messages](07-messages.md)

Gunakan event nyata untuk penerima uji dan dua akun yang lolos activeAccounts. Fixture dev-portal tidak memenuhi filter pada revisi audit. Sertakan Member yang tidak boleh memulai chat.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 03.01 | NTF-001, NTF-002, NTF-003, NTF-011 | KD-12 | Picu event onboarding, cocokkan jenis, penerima, feed bertahap dan badge navbar. | Jumlah dan urutan konsisten antarhalaman. Nonpenerima tidak melihat event. | Terjadwal |
| 03.02 | NTF-004, NTF-005, NTF-006, NTF-007, NTF-013 | 03.01 | Tandai baca, belum baca, baca semua dan dismiss. Ulangi saat API gagal. | Status bertahan setelah reload. Catat HTTP dan pemulihan tampilan untuk mutasi gagal. | Terjadwal |
| 03.03 | NTF-008, NTF-009, NTF-010, NTF-012 | Izin channel privat | Buka tujuan dan preview, cabut akses, putus lalu sambungkan channel kembali. | Otorisasi diperiksa ulang, event tidak ganda dan preview privat hilang jika akses berubah. | Terjadwal |
| 03.04 | MSG-001, MSG-002, MSG-003, MSG-014, MSG-017 | Pasangan berizin | Cari kontak, mulai thread, cari inbox dan berpindah antara satu panel dan split view. | Thread tidak ganda, Member ditolak dan pilihan tetap benar. Ukur jumlah halaman yang diambil. | Terjadwal |
| 03.05 | MSG-004, MSG-007, MSG-008, MSG-009, MSG-015, MSG-016, MSG-020 | 03.04 | Kirim dan balas, putus koneksi, retry, muat riwayat, baca, arsipkan dan pulihkan. | Dua akun melihat urutan, posisi baca, menu unread dan badge yang konsisten tanpa duplikasi. | Terjadwal |
| 03.06 | MSG-005, MSG-006, MSG-010, MSG-019, MSG-026 | 03.05, KD-10 | Preview, kirim satu file, buka galeri dan pesan tunggal lalu unduh sebagai peserta dan pihak luar. | File terikat ke pesan, izin staging terverifikasi dan pihak luar ditolak. | Terjadwal |
| 03.07 | MSG-011, MSG-030 | KD-12 | Uji referensi aplikasi Creative. Ulangi tiket di tahap 11. Tentukan dukungan proyek umum secara terpisah. | Jenis, objek dan hak tujuan divalidasi. Referensi tidak didukung tidak membuka data. | Terjadwal |
| 03.08 | MSG-013, MSG-018, MSG-021, MSG-022, MSG-023 | 03.05 | Uji edit, mute, pin, hapus dan kutip sesuai cakupan yang disetujui. | Bandingkan dampak pada kedua peserta, histori dan notifikasi setelah reload. | Terjadwal |
| 03.09 | MSG-024, MSG-025, MSG-027, MSG-028 | KD-02, KD-10 | Putuskan grup, mention, suara, preview web, reaksi dan indikator aktivitas. Uji fitur terpilih. | Bukti izin peserta dan privasi untuk fitur aktif. Catat keputusan penundaan lainnya. | Terjadwal |

## Tahap 04

**Administrasi dan pimpinan** · [Administrasi](08-administration.md) · [Pimpinan](09-management-dashboard.md)

Tinjau akses /dashboard/admin dan dashboard pimpinan yang dijeda. Siapkan admin, pimpinan, HRD dan anggota lintas tim sesuai KD-04.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 04.01 | ADM-001, ADM-002, ADM-003, ADM-004, ADM-005 | 02.03 | Cari akun, buka detail dan histori, kelola admin lokal dan uji reset sandi admin lain. | Aksi sensitif dibatasi dan tercatat. Detail serta riwayat sesuai akun. | Terjadwal |
| 04.02 | ADM-006, ADM-007, ADM-008, ADM-009, ADM-010, ADM-013 | 04.01 | Uji suspend, resume, mutasi, resign, reaktivasi dan pencabutan sesi saat akun masih login. | Bandingkan sesi, keanggotaan aktif dan histori sebelum serta sesudah setiap transisi. | Terjadwal |
| 04.03 | ADM-011, ADM-012, ADM-018 | 04.02 | Ubah role Creative, koreksi nama dan berikan lalu cabut grant Assessment HRD. | Hak efektif berubah pada API dan UI. Grant HRD terpisah dari role umum. | Terjadwal |
| 04.04 | ADM-014, ADM-015, ADM-016, ADM-017 | 04.01–04.03 | Hubungkan dashboard admin ke antrean Creative, audit, kesehatan database dan layanan yang tersedia. | Angka dan jejak aktor cocok dengan tindakan. Kegagalan layanan ditampilkan tanpa rahasia. | Terjadwal |
| 04.05 | MGT-001, MGT-003, MGT-005 | 04.03 | Filter tim aktif dan antrean keputusan menurut anggota serta periode. | Jumlah cocok dengan direktori dan approver. Tim lain tidak ikut terhitung. | Terjadwal |
| 04.06 | MGT-002, MGT-004, MGT-006, MGT-007, MGT-008 | 04.05 | Petakan widget supervisi, tiket, catatan kerja, assessment dan aktivitas ke sumber masing-masing. | Verifikasi keadaan kosong sekarang. Cocokkan data nyata setelah 05, 07 dan 11 pada 12.02. | Terjadwal |

## Tahap 05

### Alur bisnis pertama yang disarankan

**ODCS Design** · [Design](10-odcs-design.md) · [Messages](07-messages.md)

Mulai dari satu brief internal untuk menguji peran, kapasitas, file, chat dan notifikasi bersama. Simpan parameter simulasi terpisah dari konfigurasi resmi.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 05.01 | DSG-051, DSG-053 | KD-13 | Petakan kategori, kuadran, kapasitas, kalender, SLA, kuota dan pemilihan Designer. | Contoh hari libur, kategori tanpa mapping dan kapasitas penuh punya hasil yang disepakati. | Terjadwal |
| 05.02 | DSG-001, DSG-002, DSG-003, DSG-004, DSG-005, DSG-006 | 05.01 | Buat, cari, buka dan edit draft. Hitung estimasi, submit lalu retry setelah koneksi putus. | Satu request tercipta dengan brief dan estimasi yang dapat ditelusuri. | Terjadwal |
| 05.03 | DSG-007, DSG-008, DSG-009, DSG-010, DSG-011, DSG-012 | 05.02 | Buka daftar, detail, versi dan linimasa. Kembalikan brief lalu perbaiki dan submit ulang. | Alasan dan versi lama tetap terbaca. Pemeriksaan memakai versi terbaru. | Terjadwal |
| 05.04 | DSG-013, DSG-014, DSG-015, DSG-016 | 05.03 | Uji target manual, permintaan perubahan, keputusan dan dua ACC bersamaan untuk slot terakhir. | Target mustahil ditolak. Hanya satu alokasi memakai slot terakhir. | Terjadwal |
| 05.05 | DSG-017, DSG-018, DSG-019, DSG-020, MSG-012 | 05.04 | Mulai dari Home, lanjutkan timer, ajukan urgent dan putuskan. Reassign saat chat aktif. | Timer dan kapasitas sesuai keputusan. Peserta chat mengikuti assignment serta kebijakan histori. | Terjadwal |
| 05.06 | DSG-021, DSG-022, DSG-023, DSG-024, DSG-025, DSG-026, DSG-027, DSG-052 | 05.05 | Unggah versi hasil, unduh, review SPV lalu pengorder. Uji revisi minor, besar dan kuota habis. | Versi yang disetujui, perhitungan SLA, jatah revisi dan event cocok dengan histori. | Terjadwal |
| 05.07 | DSG-037, DSG-038, DSG-039 | 05.06 | Pilih metode serah terima, konfirmasi penerimaan dan beri rating. | Hanya pihak sah menerima hasil final. Pengulangan tidak menggandakan rating. | Terjadwal |
| 05.08 | DSG-040, DSG-041, DSG-042, DSG-043, DSG-044, DSG-045, DSG-046 | 05.05 | Proses antrean penggantian dan jeda. Bandingkan jalur usulan, keputusan dan jeda langsung. | Hak pengambil keputusan, durasi dan alokasi tetap benar setelah dilanjutkan. | Terjadwal |
| 05.09 | DSG-047, DSG-048, DSG-049, DSG-050 | 05.05 | Uji pembatalan langsung, permintaan lewat antrean, penolakan dan persetujuan. | Pekerjaan batal melepas kapasitas satu kali dan menolak aksi lanjutan yang tidak sah. | Terjadwal |
| 05.10 | DSG-028, DSG-029, DSG-030, DSG-031, DSG-032, DSG-033, DSG-034, DSG-035, DSG-036 | KD-13, grant eksternal | Buat proyek khusus, uji detail, koreksi dan konfirmasi milestone, ACC klien, keputusan CEO serta penutupan. | Jejak persetujuan dan estimasi tiap milestone dapat direkonsiliasi dengan status akhir. | Terjadwal |

## Tahap 06

**ODCS Video dan Foto** · [Video](11-odcs-video.md) · [Foto](12-odcs-photo.md)

Gunakan peran dan kuota KD-14. Bedakan persetujuan brief Video dari moodboard Foto. Uji tabrakan pada agenda bersama.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 06.01 | VID-011, VID-012, VID-013, VID-014, VID-015, VID-016, VID-017 | KD-14 | Buat dan edit request Video, cocokkan daftar, detail dan histori. Ajukan versi terakhir ke dua pemeriksa. | Kedua ACC melekat pada versi sah. Catat keputusan titik kembali jika ada revisi. | Terjadwal |
| 06.02 | VID-018, VID-019, VID-020, VID-021, VID-022 | 06.01 | Tugaskan per tahap, alokasikan kuota, susun naskah dan storyboard lalu ubah prioritas. | PIC dan kuota sesuai periode. Pra-produksi belum lengkap tidak lolos ke tahap berikutnya. | Terjadwal |
| 06.03 | PHT-001, PHT-002, PHT-003, PHT-004, PHT-005, PHT-007 | KD-14 | Tugaskan PIC Foto, revisi moodboard hingga ACC, ubah kru dan periksa kesiapan. | Versi yang disetujui, delegasi dan hak kru baru terlihat sebelum sesi. | Terjadwal |
| 06.04 | VID-001, VID-002, VID-003, VID-004 | 06.02 dan 06.03 | Jadwalkan Video dan Foto pada slot bertabrakan. Buka detail, geser dan batalkan salah satunya. | Konflik ditolak, slot dilepas dan agenda peserta konsisten. | Terjadwal |
| 06.05 | VID-023, VID-024, PHT-006 | 06.04 | Catat shooting, footage dan hasil Foto. Gunakan request terpisah untuk tarik atau batal. | Berkas sesuai produksi. Status, agenda dan kuota diperbarui tanpa mengganggu produksi lain. | Terjadwal |
| 06.06 | VID-005, VID-006, VID-007, VID-008, VID-009, VID-010, VID-025 | 06.05 | Serahkan output, review manajer, minta revisi, terima versi final, catat publikasi dan monitoring. | Riwayat output tiap jenis produksi cocok dengan versi diterima dan bukti distribusi yang diizinkan. | Terjadwal |

## Tahap 07

**Creative Space** · [Creative Space](13-creative-space.md)

Siapkan anggota, penilai dan HRD dengan histori lintas periode. Gunakan keputusan KD-15 untuk sumber dan rubrik.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 07.01 | CSP-007, CSP-008, CSP-009, CSP-010, CSP-011, CSP-012 | 04.03 | Periksa direktori, showcase, foto, nama, work profile dan histori sesudah mutasi. | Profil aktif sesuai tim. Riwayat lama tetap terikat pada periode asal. | Terjadwal |
| 07.02 | CSP-013, CSP-014, CSP-015 | 05–06, KD-15 | Rekonsiliasi presensi, skor HRD serta bukti Design, Video dan Foto lintas bulan. | Hitungan contoh cocok dengan rubrik dan tidak menghitung pekerjaan dua kali. | Terjadwal |
| 07.03 | CSP-004, CSP-005, CSP-006 | 07.02 | Susun draft bulanan, terbitkan, ubah task sumber lalu proses koreksi resmi. | Snapshot terbit terkunci. Koreksi memiliki alasan dan versi yang bisa dilacak. | Terjadwal |
| 07.04 | CSP-001, CSP-002, CSP-003 | 07.03 | Bandingkan detail, ringkasan, PDF dan preview pimpinan dengan akun berbeda. | Angka sama pada versi yang sama. Unduhan dan data HRD dibatasi sesuai grant. | Terjadwal |

## Tahap 08

**Retail Store** · [Retail](14-retail-store.md)

Mulai setelah izin Branding tersedia. Cabang dan data pembanding mengikuti KD-16.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 08.01 | RTL-001, RTL-002, RTL-003, RTL-004, RTL-005, RTL-006, RTL-007 | 04.03, KD-16 | Atur grant dan vendor, cari lalu daftarkan cabang. Uji kode ambigu, koreksi dan histori. | Cabang unik termasuk saat dibuat bersamaan. Koreksi terlacak. | Terjadwal |
| 08.02 | RTL-008, RTL-009, RTL-010, RTL-011, RTL-012 | 08.01 | Buat opening, jadwalkan ulang dan ubah progres di timeline Branding. | Jadwal terbaru konsisten di daftar dan histori tanpa menghapus tanggal awal. | Terjadwal |
| 08.03 | RTL-013, RTL-014, RTL-015, RTL-016, RTL-022, RTL-024 | 08.02 | Buat tugas KV per cabang, pilih Designer, ubah peserta lalu cek detail. | Tugas terkait cabang yang benar. Akses peserta lama dievaluasi ulang. | Terjadwal |
| 08.04 | RTL-017, RTL-018, RTL-019, RTL-020 | 08.03 | Unggah dan unduh versi, geser deadline, catat ACC dan pengiriman. Uji tugas batal. | File final, otoritas ACC, tanggal dan penerima event sesuai histori. | Terjadwal |
| 08.05 | RTL-021, RTL-023, RTL-025 | 08.04 | Bandingkan laporan dengan perhitungan manual untuk dua periode dan ambang yang disepakati. | Perubahan deadline dan pembatalan dihitung sesuai aturan. Akses laporan dibatasi. | Terjadwal |

## Tahap 09

**Form** · [Form](15-form.md)

Siapkan owner, pengisi dan pembaca respons. Terapkan KD-17 per kemampuan, termasuk keputusan khusus akses publik.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 09.01 | FRM-001, FRM-002, FRM-003, FRM-004, FRM-005 | KD-17 | Buat dan buka draft, revisi tipe pertanyaan dan uji percabangan lewat preview. | Validasi mengikuti cabang aktif dan preview tidak membuat respons nyata. | Terjadwal |
| 09.02 | FRM-006, FRM-016, FRM-020 | 09.01 | Terbitkan dua versi, buka halaman pengisian dengan login dan baca definisi historis. | Jawaban lama tetap dapat dibaca dengan skema aslinya. | Terjadwal |
| 09.03 | FRM-011, FRM-012, FRM-013, FRM-019 | 09.02 | Kirim, edit dan hapus respons. Periksa file serta notifikasi jika diaktifkan. | Hak pengisi, status respons, akses file dan penerima event sesuai versi. | Terjadwal |
| 09.04 | FRM-008, FRM-009, FRM-010, FRM-018 | 09.03 | Delegasikan akses, transfer owner dan bandingkan daftar dengan ekspor CSV. | Grant lama diperiksa ulang. Data pribadi dan formula CSV ditangani sesuai kebijakan. | Terjadwal |
| 09.05 | FRM-014, FRM-015, FRM-017 | Persetujuan publik KD-17 | Uji buka dan submit anonim, batas penyalahgunaan serta link edit kedaluwarsa atau dicabut. | Link tidak dapat dipakai untuk respons lain. Jika ditunda, akses publik tetap tertutup. | Terjadwal |
| 09.06 | FRM-007 | 09.03–09.05 sesuai scope | Tutup form saat halaman pengisian masih terbuka. Coba kirim dari tab lama. | Server menolak kiriman baru dan histori tetap tersedia bagi pihak sah. | Terjadwal |

## Tahap 10

**Crea AI** · [Crea AI](16-crea-ai.md)

Tentukan kelayakan layanan sebelum membuka rute. Jika dikeluarkan dari pilot, simpan keputusan dan verifikasi akses tetap tertutup.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 10.01 | AI-015 | KD-02, KD-10 | Tentukan model, izin, data yang boleh dikirim, retensi dan perilaku saat layanan gagal. | Pemilik menyetujui batas penggunaan. Uji penolakan akses dan kegagalan provider. | Terjadwal |
| 10.02 | AI-001, AI-002, AI-003, AI-004, AI-005 | 10.01 aktif | Buka shell AI, buat, cari, ganti nama, pin dan hapus percakapan. | Histori bertahan setelah reload dan terisolasi antar pengguna. | Terjadwal |
| 10.03 | AI-006, AI-007, AI-008, AI-009, AI-010, AI-011 | 10.02 | Kirim prompt, hentikan streaming, edit, regenerate, salin dan beri feedback. Putus koneksi. | Jawaban dan feedback terkait versi benar. Streaming berhenti tanpa balasan ganda. | Terjadwal |
| 10.04 | AI-012, AI-013, AI-014, AI-016 | 10.03 | Uji konteks @, saran role, perintah, skills, lampiran dan opsi yang dipilih. | Konteks dan preview mengikuti izin sumber termasuk setelah akses dicabut. | Terjadwal |

## Tahap 11

**Support** · [Support](17-support.md) · [Messages](07-messages.md)

Modul produk terakhir. Siapkan pelapor tanpa sesi, pemilik tiket, dua petugas dan pihak luar. Ikuti KD-12 untuk handoff, reopen dan histori.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 11.01 | SUP-001, SUP-002, SUP-003, SUP-004, SUP-016 | KD-03, KD-12 | Laporkan masalah login, cari referensi di antrean, buka detail, tugaskan dan tindak lanjuti. | Referensi dapat ditelusuri tanpa membocorkan akun atau isi tiket kepada pengunjung lain. | Terjadwal |
| 11.02 | SUP-005, SUP-006, SUP-009, SUP-010, SUP-015 | Sesi aktif | Cari panduan, kirim laporan reguler dengan lampiran, buka Tiket Saya dan detail. | Pemilik dapat mengunduh file. Pengguna lain ditolak termasuk melalui tautan langsung. | Terjadwal |
| 11.03 | SUP-007, SUP-008, SUP-011, MSG-029 | 03.05, 11.02 | Cocokkan antrean dan ringkasan, klaim tiket bersamaan dari dua petugas lalu buka chat di Messages. | Satu klaim menang dan satu thread privat aktif. Uji ulang referensi tiket dan badge. | Terjadwal |
| 11.04 | SUP-013, SUP-014 | 11.03 | Ajukan handoff dan alihkan petugas saat chat terbuka. Coba akses dari sesi petugas lama. | Peserta, histori, lampiran dan event mengikuti keputusan alih tugas. | Terjadwal |
| 11.05 | SUP-012, SUP-017 | 11.04 | Ubah status, tutup chat lalu coba reopen. Bandingkan Home, dashboard dan tiket. | Transisi tidak sah ditolak. Antrean dan kemampuan membalas sesuai status terakhir. | Terjadwal |

## Tahap 12

**Integrasi lintas modul** · [Fondasi](01-foundation.md) · [Home](05-home-navigation.md) · [Rilis](18-production.md)

Gunakan cakupan pilot KD-02 dan bukti tahap 01–11. Untuk langkah lintas modul, catat regresi pada ID asal tanpa menambah hitungan fitur.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 12.01 | — | Daftar role KD-04 | Jalankan alur pemohon → anggota → pekerja → pemeriksa dengan akun terpisah. Mutasi, cabut role dan suspend saat tab masih aktif. | Matriks peran × aksi menunjukkan penolakan server, pembaruan UI dan tidak ada sisa data lintas akun. | Terjadwal |
| 12.02 | — | 02.10, 04.06, domain aktif | Lacak satu pekerjaan Design dan satu tiket dari Home, dashboard, notifikasi dan Messages sampai selesai. | ID, status, jumlah, penerima dan tujuan sama setelah reload. Aksi usang hilang dan Back menjaga AppShell. | Terjadwal |
| 12.03 | — | 12.01 | Buka tautan langsung dan tautan lama sebelum login, setelah login, setelah akses dicabut dan dari viewport berbeda. | Tujuan awal dipulihkan hanya jika sah. File, thread dan rute yang dijeda tidak bocor. | Terjadwal |
| 12.04 | — | 12.02 | Picu event bersamaan, ulangi pengiriman saat offline lalu pulihkan koneksi dan buka tab kedua. | Rekonsiliasi sumber dengan feed, badge, pesan, audit dan histori. Tidak ada efek bisnis ganda. | Terjadwal |
| 12.05 | — | 12.01–12.04 | Inventarisasi rute dijeda, fixture, mock, aksi tanpa API dan izin staging. Jalankan regresi alur pilot dari akun baru. | Setiap kekurangan punya perbaikan dan uji ulang atau keputusan pengecualian. Tidak ada data simulasi tersamar sebagai data nyata. | Terjadwal |

## Tahap 13

**Performa dan keamanan** · [Fondasi](01-foundation.md) · [Autentikasi](02-authentication.md) · [Rilis](18-production.md)

Ukur hasil ekspor statis yang dilayani bersama Laravel tanpa server Next.js. Bandingkan dengan 01.13 pada perangkat, profil jaringan dan data yang sebanding. Ulangi pengukuran pada artefak tahap 15 sebelum keputusan rilis.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 13.01 | — | 12.05 | Ukur JS dan CSS per rute, font, logo, foto dan waktu interaktif pada cache kosong dan hangat. Pisahkan waktu gateway development. | Bandingkan p75 LCP ≤ 2,5 s, INP ≤ 200 ms dan CLS ≤ 0,1 per kelompok perangkat. Catat volume sampel. Jika data lapangan belum cukup, tandai hasil lab sementara. | Terjadwal |
| 13.02 | — | 13.01 | Telusuri waterfall login, Settings, inbox dan daftar besar sampai kueri. Periksa N+1, pagination, indeks, cache dan retry. | Bandingkan latensi, jumlah kueri, byte dan request sebelum/sesudah. Ulangi kasus GET ganda dan pergantian akun. | Terjadwal |
| 13.03 | — | 12.01, KD-03 | Verifikasi sesi, logout, CSRF, origin, batas laju dan otorisasi objek per peran. Periksa URL, log dan artefak. | Sertakan hasil penolakan teredaksi, uji pra-hidrasi dan bukti tidak ada rahasia atau akses development terbuka. | Terjadwal |
| 13.04 | REL-010 | KD-10 | Uji upload di batas ukuran dan kuota, kegagalan parsial, unduhan privat dan pencabutan hak. | Batas aplikasi dan host cocok. File sisa dibersihkan sesuai retensi dan URL lama tidak melewati izin. | Terjadwal |
| 13.05 | REL-005 | Versi kandidat | Audit PHP, ekstensi, konfigurasi cache, lockfile FE/BE dan advisory. Triase temuan keamanan dan performa. | Catat versi, dampak, pemilik dan uji ulang temuan prioritas tinggi. Bawa risiko terbuka ke keputusan rilis. | Terjadwal |

## Tahap 14

**Database dan pemulihan** · [Rilis](18-production.md)

Pisahkan database dan kredensial staging dari produksi. Verifikasi koneksi efektif sebelum migrasi. Gunakan salinan uji terisolasi pada mesin dan versi database target. Jangan melakukan migrasi atau latihan pemulihan pada data produksi aktif.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 14.01 | REL-009 | KD-08 | Putuskan mulai bersih atau impor. Jika impor, petakan ID, duplikat, akses dan retensi lalu lakukan simulasi. | Pemilik data menyetujui hasil rekonsiliasi jumlah, relasi dan sampel atau keputusan tanpa impor. | Terjadwal |
| 14.02 | REL-004 | 14.01 | Uji instalasi bersih dan upgrade salinan versi sebelumnya. Verifikasi migrasi, indeks, constraint dan transaksi serentak. | Catat versi mesin, skema, durasi dan hasil perebutan slot, approval serta klaim tanpa duplikasi. | Terjadwal |
| 14.03 | — | 14.02 | Muat data master yang disetujui, cocokkan divisi, role, katalog, kalender dan parameter domain. | Tidak ada fixture, akun uji, grant development atau konfigurasi sintetis di paket data rilis. | Terjadwal |
| 14.04 | REL-008 | KD-09, KD-10 | Cadangkan aplikasi, database dan file privat pada titik konsisten. Pulihkan ke lingkungan terpisah dan coba kembali ke versi sebelumnya. | Ukur durasi dan selisih data terhadap target pemulihan. Cocokkan login, histori, jumlah record dan sampel berkas setelah restore. | Terjadwal |

## Tahap 15

**Paket produksi dan deployment cPanel** · [Rilis](18-production.md)

Pertahankan jalur staging `backend-release` untuk Laravel dan Next.js development di Cloud. Siapkan paket produksi terpisah dari pasangan revisi frontend dan backend yang dapat direproduksi. Konfirmasi KD-07 dan KD-09. Pertahankan .env privat server di luar artefak.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 15.01 | REL-001 | 13.03, KD-06 | Validasi profil Laravel, entry point resmi, middleware, cookie, CSRF dan origin untuk URL tujuan. | Login resmi dan logout bekerja. Debug, seeder, endpoint pemeliharaan development dan gateway khusus Next tidak tersedia di profil rilis. | Terjadwal |
| 15.02 | REL-002 | 15.01 | Ekspor statis Next tanpa handler development. Inventarisasi rute dinamis, gambar dan pemanggilan API. | Artefak dapat dijalankan tanpa server Next. Catat setiap rute atau fitur yang gagal diekspor. | Terjadwal |
| 15.03 | REL-003 | 15.02 | Atur routing halaman, aset dan API melalui `public/` Laravel. Simpan file privat di luar root publik. Uji deep link, refresh, path dasar dan 404. | Respons sesuai jenis dan status. API tidak mendapat fallback HTML, direktori privat tidak disajikan. | Terjadwal |
| 15.04 | REL-006 | 15.03 | Kunci kedua SHA di GitHub Actions. Rakit Laravel dengan `vendor/`, periksa benturan path lalu salin isi `out/` ke `public/`. Simpan kandidat sebelum publikasi. | Manifest dan checksum mengikat paket ke dua SHA. Tidak ada rahasia, workflow atau dependensi server Next.js. | Terjadwal |
| 15.05 | REL-007 | 15.04, 14.04 | Cocokkan SHA staging setelah cron dengan `backend-release`. Secara terpisah, pasang kandidat di instalasi uji setara cPanel. Periksa HTTPS, root publik, izin tulis, cookie, CSRF dan database. | Catat SHA staging serta checksum kandidat secara terpisah. Buktikan login, API dan aset berjalan tanpa mengganggu `/stage`. Health HTTP saja tidak membuktikan koneksi database. | Terjadwal |
| 15.06 | REL-011 | 15.05 | Uji scheduler, queue dan delivery yang diperlukan di host. Simulasikan job gagal lalu retry. | Jadwal dan eksekusi terbukti di log. Tidak ada pengiriman ganda. Catat mekanisme jika host tidak menyediakan worker. | Terjadwal |
| 15.07 | REL-012 | 15.05 | Pisahkan health HTTP, koneksi database, error aplikasi dan latensi pengguna. Uji peringatan. | Ada bukti sinyal diterima penanggung jawab, log teredaksi dan prosedur respons insiden. | Terjadwal |

## Tahap 16

**Persiapan produksi dan keputusan rilis** · [Rilis](18-production.md)

Kunci checksum kandidat gabungan dari 15.04 dan daftar skenario pilot. Tahap ini berakhir pada rekomendasi serta keputusan pemilik. Deployment produksi memerlukan instruksi terpisah.

| Langkah | ID utama | Prasyarat | Kerja dan pengujian | Bukti yang dicari | Status dan bukti aktual |
|---|---|---|---|---|---|
| 16.01 | — | 14–15 | Latih urutan backup, pemasangan, migrasi, verifikasi dan rollback di instalasi kandidat terisolasi tanpa menyentuh staging atau produksi aktif. | Runbook mencatat pelaksana, waktu, pemicu rollback, cara memulihkan data dan hasil pemeriksaan sesudahnya. | Terjadwal |
| 16.02 | — | 16.01 | Ulangi smoke test login, sesi, navigasi, satu pekerjaan penuh, file, notifikasi dan Support sesuai pilot. Ulangi tahap 13 pada kandidat. | Lampirkan matriks viewport dan peran, selisih performa serta hasil regresi. Bila SHA berubah, periksa ulang dampaknya. | Terjadwal |
| 16.03 | REL-013 | 16.02, KD-01–02 | Jalankan UAT pada paket gabungan terisolasi bersama penerima tiap proses termasuk kasus akses ditolak. Tinjau temuan, perbaiki dan uji ulang. | Setiap alur pilot memiliki revisi, bukti, hasil, reviewer dan keputusan penerimaan atau penolakan. | Terjadwal |
| 16.04 | REL-014 | 16.03 | Tinjau B1–B7, keputusan relevan, risiko terbuka, bukti restore, monitoring, penanggung jawab dan jalur eskalasi. | Project Owner mencatat go/no-go untuk checksum tertentu. Jika tertahan, catat syarat, pemilik dan langkah yang harus diulang. | Terjadwal |
| 16.05 | REL-015 | Persetujuan fase 08 Master Plan | Siapkan daftar asal sumber legacy dan validasi keterlacakan. Pisahkan tindakan pengarsipan dari persiapan rilis. | Simpan bukti validasi dan izin resmi sebelum pengarsipan. Jangan mengubah legacy dalam tahap persiapan. | Terjadwal |

**Setelah go dan instruksi deployment**, GitHub Actions menerbitkan paket yang telah diuji ke `production` tanpa build ulang. cPanel mengambil revisi tersebut. Cocokkan SHA repo hasil build dan checksum paket di host, lalu verifikasi halaman, API, sesi dan database produksi serta akses staging. Gunakan prosedur rollback yang diuji di 16.01 jika kriteria kegagalan terpenuhi.

## Catatan QA per ID

Uji setiap alur UI pada Base (<768 px), md (768–1023 px), lg (1024–1279 px), xl (1280–1535 px) dan 2xl (≥1536 px). Gunakan batas yang ditetapkan di [Responsive Grid frontend](../../frontend/docs/system/LAYOUT_GUIDELINES.md#3-responsive-grid). Pilih ukuran yang mewakili setiap tata letak dan periksa kedua sisi breakpoint. Ubah ukuran jendela atau orientasi saat alur berlangsung. Pastikan konten tetap terbaca, tindakan tetap terjangkau dan input pengguna tidak hilang.

Periksa interaksi sesuai tampilan yang muncul, termasuk drawer, popover, navigasi satu panel dan split view. Gunakan sentuhan, mouse dan keyboard sesuai dukungan perangkat. Catat lebar × tinggi viewport dalam piksel CSS bersama hasil uji.

Untuk setiap perubahan data, cek nilai setelah reload dan dari akun tanpa hak. Sertakan kasus data kosong, error sementara, retry dan dua aksi bersamaan jika relevan. Simpan bukti teredaksi pada modul terkait.

| Tanggal dan ID | Revisi FE/BE dan lingkungan | Peran dan data awal | Viewport, perangkat dan aksi | Harapan dan hasil aktual | Bukti dan reviewer |
|---|---|---|---|---|---|
| Contoh format kosong | — | — | — | — | — |
