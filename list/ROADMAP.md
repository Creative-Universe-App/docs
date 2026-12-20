# Urutan kerja sampai rilis

[Checklist](README.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

Urutan ini adalah rekomendasi pengembangan produk. Nomor tahap di sini terpisah dari fase tata kelola dalam [Master Plan](../MASTER_PLAN.md). Cakupan pilot, penerima UAT dan tanggal tetap mengikuti [KD-02](../OPEN_DECISIONS.md#kd-02--cakupan-pilot-dan-uat). Gunakan hasil QA dan kapasitas tim untuk menentukan tanggal setelah cakupan dipilih.

## QA dari awal

Mulai ulang pemeriksaan dari tahap 01, termasuk fitur yang sudah pernah dicoba. Pertahankan status implementasi dan catat hasil pengujian baru per ID.

### Tahap 01 — Fondasi, login dan sesi

1. **Buka `/login` tanpa sesi aktif.** Periksa tata letak, fokus input, keyboard, tampilkan sandi dan validasi. Pada koneksi lambat, indikator harus muncul segera setelah submit valid dan klik kedua tidak boleh mengirim ulang. Gunakan FND-006, FND-013 dan AUT-001–002 serta AUT-007.
2. **Coba kedua jalur login.** Uji akun lokal dan Doran secara terpisah. Cek sandi salah, login berhasil dan tujuan sesuai status akun. Gunakan AUT-002–006. Untuk pemeriksaan navigasi, pilih akun yang sudah selesai onboarding.
3. **Periksa fondasi setelah masuk.** Buka Home → Account → Settings → Home. Amati logo, navbar, menu profil dan kontrol navigasi sesuai tata letak, skeleton dan tombol Back. Ulangi saat jaringan lambat. Catat kedipan, pergeseran konten dan permintaan berulang pada FND-001–008.
4. **Periksa batas sesi.** Reload, simulasikan koneksi terputus, uji sesi kedaluwarsa, lalu logout dan tekan Back. Masuk dengan akun lain dan pastikan profil sebelumnya tidak muncul. Gunakan AUT-004–005, AUT-010, FND-008 dan FND-012.
5. **Catat temuan sebelum melanjutkan.** Tinjau sisa ID pada kedua checklist. Pisahkan kegagalan yang bisa diulang dari skenario yang tertahan oleh akun, izin atau keputusan. Prioritaskan perbaikan P0 dan uji ulang kasus yang gagal.

### Tahap 02 — Onboarding, Account dan Home

- Uji jalur non-Creative dan Creative dari pengisian sampai keputusan. Untuk ONB-007–010, verifikasi izin pemeriksa, akses staging dan riwayat keputusan.
- Uji data profil, foto, divisi, keamanan dan preferensi di Account. Periksa hasil setelah reload dan saat kembali dari Home.
- Cocokkan isi Home dengan role dan izin akun. Periksa tujuan yang dijeda sebelum mengaktifkan shortcut.

### Tahap 03 — Notifications lalu Messages

- Siapkan event uji untuk NTF-001–006. Bedakan daftar kosong dari kegagalan jaringan. Periksa perubahan status di halaman dan navbar.
- Setelah itu, gunakan dua akun yang boleh saling berkirim. Bila kontak kosong, periksa jenis identitas dan peran. Buat percakapan, kirim teks dan lampiran, balas dari akun kedua, muat ulang, unduh, arsipkan lalu kirim lagi. Pastikan retry menghasilkan satu pesan dan status baca thread terpisah dari notifikasi.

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

Uji setiap alur UI di seluruh rentang viewport yang didukung. Pilih ukuran yang mewakili setiap tata letak dan periksa kedua sisi breakpoint. Ubah ukuran jendela atau orientasi saat alur berlangsung. Pastikan konten tetap terbaca, tindakan tetap terjangkau dan input pengguna tidak hilang.

Periksa interaksi sesuai tampilan yang muncul, termasuk drawer, popover, navigasi satu panel dan split view. Gunakan sentuhan, mouse dan keyboard sesuai dukungan perangkat. Catat lebar × tinggi viewport dalam piksel CSS bersama hasil uji.

Untuk setiap perubahan data, cek nilai setelah reload dan dari akun tanpa hak. Sertakan kasus data kosong, error sementara, retry dan dua aksi bersamaan jika relevan. Simpan bukti teredaksi pada modul terkait.

| Tanggal dan ID | Revisi FE/BE dan lingkungan | Peran dan data awal | Viewport, perangkat dan aksi | Harapan dan hasil aktual | Bukti dan reviewer |
|---|---|---|---|---|---|
| Belum diuji | — | — | — | — | — |
