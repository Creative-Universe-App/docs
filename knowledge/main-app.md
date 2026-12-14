# Main App · Home, komunikasi, dan bantuan

[Knowledge Base](../README.md) · [Fondasi Portal](portal-login-onboarding-home.md)

**Usulan · MAIN-01–03.** Home dan dashboard mengarahkan pemakai ke pekerjaan dalam cakupannya. Messages, Notifications, dan Support menghubungkan aksi yang tersimpan dengan tujuan yang aksesnya diperiksa kembali. Blueprint memisahkan tiket biasa dan intake masalah login. Pemilik proses Portal/Helpdesk memutuskan katalog, audiens, pengalihan dan buka ulang tiket. [PRD terpin][prd] · [Blueprint Main App][main] · [Pemicu lintas modul][events] · [KD-12](../OPEN_DECISIONS.md#keputusan-modul)

**Disetujui · arsitektur.** Otorisasi aksi dan objek berada di server. Persona frontend menjelaskan presentasi pada snapshot. [Architecture Baseline](../ARCHITECTURE_BASELINE.md#komunikasi-akses-dan-kontrak) · [Navigasi prototipe][ui]

| Pertanyaan | Aktor, layar, dan bukti pada snapshot |
|---|---|
| Siapa melihat tujuan Home dan dashboard? | Pemakai prototipe memilih persona. Akun portal development memakai sesi serta scope tujuan yang dihitung server. Tes development memeriksa cakupan dashboard dan akses ulang saat resume tiket. Pilihan URL produk masih di KD-07. [UI][ui] · [Route akun dan sesi][portal] · [Tes onboarding/dashboard][dash-test] |
| Apa yang terjadi jika pesan dikirim ulang atau delivery gagal? | Layar Messages memberi daftar/thread. Pada jalur fixture, tes memeriksa satu hasil untuk retry, lampiran terisolasi per percakapan, dan pesan yang tetap dapat dibaca setelah sinyal gagal. Jalur Portal memiliki registrasi dan layanan aksesnya sendiri. [Route Messages dan Notifications][communication] · [Akses pesan][access] · [Tes percakapan][message-test] · [Skema pesan][message-schema] |
| Bagaimana notifikasi menuju objek yang aksesnya berubah? | Pisahkan event, penerima tersimpan, dan izin saat tujuan dibuka. Fixture menguji penerima saat retry dan penolakan setelah izin tujuan berubah. Aturan audiens dan pilihan realtime atau polling masih mengikuti KD-12/KD-10. [Tes percakapan][message-test] · [Skema notifikasi][notify-schema] · [KD-10](../OPEN_DECISIONS.md#kd-10--kebijakan-data-storage-dan-delivery) |
| Siapa menindaklanjuti bantuan? | Tiket biasa memiliki pemilik dan histori aksi. Fixture menguji satu klaim dan percakapan privat, intake login submit-only, serta operasi yang membaca audit tersanitasi. Registrasi development untuk dukungan portal terpisah. [Route Support][support] · [Skema tiket][support-schema] · [Tes fixture][support-test] |

Backend merawat perilaku route, akses dan tes. Frontend merawat layar konsumen dan perpindahan state. Bukti ini membedakan UI prototipe, Portal development, dan fixture; review UAT mengikuti [cakupan pilot](arah-produk-dan-pilot.md#jejak-penerimaan).

## Home, navigasi, dan dashboard

**Usulan MAIN-01.** User non-Creative mendapat pintasan dan tindakan yang menunggu. Creative Agent memprioritaskan pekerjaan aktif berdasarkan penugasan, lalu tindakan lain tanpa menduplikasi aksi yang sama. Manajer dan SPV memakai pintasan dashboard dan indikator approval bila antreannya berisi item. Admin memperoleh pintasan status layanan. Grant HRD tidak mengubah persona Home User. Modul belum rilis atau tanpa izin disembunyikan. Modul yang biasanya berizin tetapi sedang dinonaktifkan dapat tampil dengan alasan dan tanpa tautan aktif. Home tetap dapat terbuka ketika tidak ada Sub App dan menawarkan bantuan jika berhak.

Saat membuka deep link, periksa sesi dan onboarding, lalu modul, objek, dan aksi. Sesudah login, lanjutkan ke tujuan hanya jika status dan izin masih memenuhi syarat. Jika hilang, tampilkan keadaan tidak tersedia dan jalur Home atau bantuan. Bila role utama berganti saat halaman terbuka, usulan mengarahkan ke Home yang relevan tanpa refresh manual, sementara request berikutnya segera tunduk pada izin baru. Jelaskan keadaan belum tersedia, kosong, gagal dimuat, dan hasil lama secara berbeda. Kriteria transisi browser ini memerlukan uji integrasi. [KD-07](../OPEN_DECISIONS.md#kd-07--url-produk-dan-kontrak-uiapi)

| Titik masuk | Perilaku dan scope |
|---|---|
| Dashboard Pimpinan | Antrean keputusan membuka objek asal dan memeriksa ulang status ketika aksi disimpan. Manajer melihat scope Creative dan SPV melihat pekerjaan Design. Tiket mengikuti antrean dan assignment Help and Support. Rekam kerja memakai filter anggota/periode serta metrik dengan definisi yang jelas. Spesialisasi, kalender dan SLA Design, batch Assessment, serta operasi Video mengikuti wewenang modul pemilik. |
| Dashboard Admin | Akses Admin terpisah dari grant baca kesehatan, audit, kelola akun/akses, dan aksi maintenance. Tampilkan status layanan, sumber, waktu pemeriksaan terakhir, backup dan hasil uji restore yang tersedia. Filter audit memakai jenis, aktor, target, waktu dan hasil, dengan minimisasi data. Aksi yang bisa menutup akses admin atau mengubah keadaan layanan memerlukan jalur pemulihan dan konfirmasi. Migrasi, reset dan restore mengikuti prosedur operasi berizin. |
| Profil dan Settings | **Keputusan UX tercatat 10 Desember 2026.** My Profile adalah tampilan baca-saja. Settings mengelola atribut yang boleh diubah, foto, divisi, keamanan, perangkat, riwayat login, tema dan bahasa. Divisi tidak memiliki halaman mandiri. Hak edit mengikuti sumber akun. Tema Terang, Gelap dan Auto merupakan pilihan rancangan. Auto mengikuti perangkat. Preferensi tersimpan per akun. Gagal menyimpan mempertahankan nilai server terakhir. [Lifecycle akun](portal-akses-dan-lifecycle-akun.md#sumber-identitas-sesi-dan-atribut) · [Navigasi prototipe][ui] |

**QA minimum.** Uji pengguna dengan hanya izin umum, Home untuk setiap jenis persona, antrean kosong versus gagal muat, deep link ke objek diarsipkan atau dicabut, role berubah ketika halaman tetap terbuka, tindakan ganda pada antrean keputusan, dan akses dashboard/aksi menggunakan kredensial yang hanya diberi izin baca. Pemeriksaan dokumentasi tidak menggantikan QA prototipe maupun UAT rilis.

Panduan kerja untuk komunikasi, event, dan siklus dukungan tersedia pada [Percakapan, notifikasi, dan siklus tiket](main-app-komunikasi-dan-dukungan.md). **Provenance** untuk bagian ini mencakup blueprint Home, Pengaturan Akun, kedua dashboard dan skenario Main App pada pin sumber. Ketetapan UX berlaku pada pembagian view. Kontrak rute produksi menunggu KD-07. [Keputusan UX Settings pada pin blueprint][settings-decision]

[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#fondasi-portal-dan-main-app
[main]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Main%20App
[events]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Main%20App/Pemicu%20Notifikasi%20Lintas%20Modul.md
[ui]: https://github.com/Creative-Universe-App/frontend/blob/c8254a431e1d0ae5466b367ac9b3993cb30cdbc4/docs/features/prototype-navigation.md
[portal]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L67-L83
[communication]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L175-L199
[support]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L133-L174
[access]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/app/Services/Messages/PortalMessageAccess.php
[dash-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/DevelopmentPortalOnboardingTest.php
[message-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureConversationTest.php
[support-test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureSupportTest.php
[message-schema]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_05_092300_create_portal_direct_messages.php
[notify-schema]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_05_092100_create_portal_notifications.php
[support-schema]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_094500_create_portal_support_tickets.php
[settings-decision]: https://github.com/anjskurniawan/project-notes/blob/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Main%20App/Pengaturan%20Akun.md#pembagian-view-akun-disetujui-10-desember-2026
