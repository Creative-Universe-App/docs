# Urutan kerja sampai rilis

[Checklist](README.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

Urutan ini adalah rekomendasi pengembangan produk. Nomor tahap di sini terpisah dari fase tata kelola dalam [Master Plan](../MASTER_PLAN.md). Cakupan pilot, penerima UAT dan tanggal tetap mengikuti [KD-02](../OPEN_DECISIONS.md#kd-02--cakupan-pilot-dan-uat). Gunakan hasil QA dan kapasitas tim untuk menentukan tanggal setelah cakupan dipilih.

## Pekerjaan terdekat

1. **Tuntaskan QA yang sudah dimulai.** Uji [Messages](07-messages.md) memakai dua akun aktif yang boleh saling berkirim. Bila kontak kosong, periksa jenis identitas dan peran sebelum mengubah UI. Catat kondisi penerima dan respons tanpa identitas pribadi.
2. **Uji satu percakapan dari dua sisi.** Buat thread, kirim teks dan lampiran, buka di akun kedua, balas, muat ulang, unduh, arsipkan lalu kirim lagi. Putuskan koneksi saat mengirim dan pastikan retry menghasilkan satu pesan. Bedakan status baca thread dan [notifikasi](06-notifications.md).
3. **Bila pasangan belum tersedia**, uji FND-001–008 dan ACC-001–007 di mobile. Siapkan event uji yang berizin untuk NTF-001–006. Uji daftar kosong terpisah dari kegagalan jaringan atau mutasi.
4. **Prioritas implementasi berikutnya** adalah ONB-007–010. Pengguna Creative yang pending perlu pemeriksa sebelum bisa bekerja. Verifikasi scope reviewer, izin staging dan audit keputusan terlebih dulu. Bangun antrean minimal tanpa menunggu seluruh dashboard.
5. **Hubungkan Home bertahap.** Pertahankan shell responsif. Pakai proyeksi server untuk modul, tindakan dan pekerjaan yang benar-benar ditampilkan. Periksa link yang dijeda sebelum menampilkan tujuan. Jangan menunggu semua modul selesai untuk menguji satu alur.

## Tahap dan syarat beralih

| Tahap | Kerjakan berurutan | Bukti sebelum menutup tahap |
|---|---|---|
| 01 | [Fondasi](01-foundation.md) → [Login](02-authentication.md) | Login lokal dan Doran pada profil yang diizinkan, refresh, sesi habis, logout dan pergantian pengguna tidak membocorkan cache. |
| 02 | [Onboarding](03-onboarding.md) → [Account](04-account.md) → [Home](05-home-navigation.md) | Non-Creative langsung masuk. Creative pending hanya bisa lanjut setelah keputusan sah. Ubah foto dan preferensi, cek kembali dari sesi baru. |
| 03 | [Notifications](06-notifications.md) → [Messages](07-messages.md) | Event nyata, baca dan arsip per akun, retry dan akses lampiran lulus. Uji percakapan milik modul saat modul pemicu tersedia. |
| 04 | [Administrasi](08-administration.md) → [Pimpinan](09-management-dashboard.md) | Uji suspend, mutasi, perubahan role, reaktivasi dan audit. Jumlah tim mengikuti akses. Lengkapi widget domain saat sumbernya siap. |
| 05 | [Design](10-odcs-design.md) | Satu brief sampai diterima, lalu jalur revisi, penolakan, reassign, SLA, pembatalan dan pekerjaan khusus sesuai cakupan. |
| 06 | [Video dan produksi bersama](11-odcs-video.md) → [Foto](12-odcs-photo.md) | Dua ACC brief Video dan ACC moodboard Foto diuji terpisah. PIC tidak bentrok, hanya versi final yang diterima. |
| 07 | [Creative Space](13-creative-space.md) | Rapor terkunci sesudah terbit, izin HRD terpisah, mutasi anggota dan perubahan task tidak mengubah bukti lama. |
| 08 | [Retail](14-retail-store.md) | Cabang unik → opening → tugas KV → ACC → pengiriman. Verifikasi laporan saat deadline bergeser atau tugas batal. |
| 09 | [Form](15-form.md) | Draft, preview, terbit, isi, revisi, ekspor dan tutup menjaga versi serta hak akses. Aktivasi publik menunggu KD-17. |
| 10 | [Crea AI](16-crea-ai.md) | Putuskan cakupan layanan. Jika diaktifkan, buktikan akses sesuai role, persistensi dan penanganan kegagalan model. |
| 11 | [Support](17-support.md) | Uji tiket login dan reguler, dua petugas berebut klaim, handoff dan penutupan chat. Sambungkan ringkasan ke dashboard. |
| 12 | [Rilis](18-production.md) | Penuhi bukti target, UAT, deployment, rollback dan persetujuan. Validasi migrasi sumber sebelum pengarsipan legacy. |

## Alur bisnis pertama yang disarankan

Pilih Design internal karena terdapat 50 deklarasi route, aturan kerja terperinci dan tes workflow. Ini memungkinkan validasi identitas, peran, file, pesan dan notifikasi dalam satu pekerjaan.

- **Pengorder** membuat draft, melihat estimasi dan mengirim sekali meski jaringan terputus. Gunakan DSG-001–006.
- **Pemeriksa** mengembalikan brief lalu menyetujui versi terbaru setelah perbaikan. Uji dua ACC untuk slot terakhir. Gunakan DSG-011–016.
- **Designer** membuka pekerjaan dari Home, memulai timer dan mengunggah hasil. Verifikasi peserta chat saat assignment berubah. Gunakan DSG-017–023 dan MSG-012.
- **SPV dan pengorder** menguji revisi internal, persetujuan hasil dan penerimaan akhir. Cocokkan histori, notifikasi, durasi dan versi file. Gunakan DSG-024–027 dan DSG-037–039.

Retail dan Form dapat dikerjakan setelah izin yang relevan tersedia meski modul lain masih menunggu keputusan. Pertahankan Support sebagai modul produk terakhir. Pemeriksaan host, hak akses, file privat dan pemulihan berjalan sejak tahap pertama agar risiko rilis terlihat lebih awal.

## Catatan QA per ID

Utamakan perangkat mobile. Ulangi interaksi yang berubah di desktop, termasuk popover, keyboard dan split view. Untuk setiap perubahan data, cek nilai setelah reload dan dari akun tanpa hak. Sertakan kasus data kosong, error sementara, retry dan dua aksi bersamaan jika relevan. Simpan bukti teredaksi pada modul terkait.

| Tanggal dan ID | Revisi FE/BE dan lingkungan | Peran dan data awal | Perangkat dan aksi | Harapan dan hasil aktual | Bukti dan reviewer |
|---|---|---|---|---|---|
| Belum diuji | — | — | — | — | — |
