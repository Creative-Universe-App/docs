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
