# Urutan kerja sampai rilis

[Checklist](README.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

Roadmap ini menjadi rujukan urutan implementasi dan QA produk. Fase tata kelola dan gerbang penerimaan proyek mengikuti [Master Plan](../MASTER_PLAN.md). Cakupan pilot, penerima UAT dan tanggal tetap mengikuti [KD-02](../OPEN_DECISIONS.md#kd-02--cakupan-pilot-dan-uat). Gunakan hasil QA dan kapasitas tim untuk menentukan tanggal setelah cakupan dipilih.

## QA dari awal

Mulai ulang pemeriksaan dari tahap 01, termasuk fitur yang sudah pernah dicoba. Pertahankan status implementasi dan catat hasil pengujian baru per ID.

### Tahap 01 — Fondasi, login dan sesi

1. **Buka `/login` tanpa sesi aktif.** Periksa tata letak, fokus input, keyboard, tampilkan sandi dan validasi. Pada koneksi lambat, indikator harus muncul segera setelah submit valid dan klik kedua tidak boleh mengirim ulang. Gunakan FND-006, FND-013 dan AUT-001–002 serta AUT-007.
2. **Coba kedua jalur login.** Uji akun lokal dan Doran secara terpisah. Cek sandi salah, login berhasil dan tujuan sesuai status akun. Gunakan AUT-002–006. Untuk pemeriksaan navigasi, pilih akun yang sudah selesai onboarding.
3. **Periksa fondasi setelah masuk.** Buka Home → Account → Settings → Home. Amati logo, navbar, menu profil dan kontrol navigasi sesuai tata letak, skeleton dan tombol Back. Ulangi saat jaringan lambat. Catat kedipan, pergeseran konten dan permintaan berulang pada FND-001–008.
4. **Periksa batas sesi.** Reload, simulasikan koneksi terputus, uji sesi kedaluwarsa, lalu logout dan tekan Back. Masuk dengan akun lain dan pastikan profil sebelumnya tidak muncul. Gunakan AUT-004–005, AUT-010, FND-008 dan FND-012.
5. **Catat temuan sebelum melanjutkan.** Tinjau sisa ID pada kedua checklist. Pisahkan kegagalan yang bisa diulang dari skenario yang tertahan oleh akun, izin atau keputusan. Prioritaskan perbaikan P0 dan uji ulang kasus yang gagal.

## Tahap dan syarat beralih

| Tahap | Kerjakan berurutan | Bukti sebelum menutup tahap |
|---|---|---|
| 01 | [Fondasi](01-foundation.md) → [Login](02-authentication.md) | Login lokal dan Doran pada profil yang diizinkan, refresh, sesi habis, logout dan pergantian pengguna tidak membocorkan cache. |
| 02 | [Onboarding](03-onboarding.md) → [Account](04-account.md) → [Home](05-home-navigation.md) | Uji jalur non-Creative dan Creative. Selesaikan approval minimum ONB-007–010, termasuk akses pemeriksa, penolakan dan histori. Account dan Home diuji sesuai role. Dashboard Admin lengkap mengikuti tahap 04. |
| 03 | [Notifications](06-notifications.md) → [Messages](07-messages.md) | Uji event nyata dan perubahan status di halaman serta navbar. Uji pesan langsung dengan dua akun yang memenuhi izin. QA percakapan Design (MSG-012) mengikuti tahap 05 dan chat tiket (MSG-029) mengikuti tahap 11. |
| 04 | [Administrasi](08-administration.md) → [Pimpinan](09-management-dashboard.md) | Uji suspend, mutasi, perubahan role, reaktivasi dan audit. Jumlah tim mengikuti akses. Uji tautan ke antrean Creative yang sudah tersedia sejak tahap 02. Hubungkan widget domain saat sumbernya siap. |
| 05 | [Design](10-odcs-design.md) | Satu brief sampai diterima, lalu jalur revisi, penolakan, reassign, SLA, pembatalan dan pekerjaan khusus sesuai cakupan. |
| 06 | [Video dan produksi bersama](11-odcs-video.md) → [Foto](12-odcs-photo.md) | Mulai dari intake dan dua ACC brief Video (VID-011–017), lalu assignment dan pra-produksi (VID-021, VID-018–020). Uji ACC moodboard Foto secara terpisah. Buktikan agenda bebas bentrok dan penerimaan versi final. |
| 07 | [Creative Space](13-creative-space.md) | Rapor terkunci sesudah terbit, izin HRD terpisah, mutasi anggota dan perubahan task tidak mengubah bukti lama. |
| 08 | [Retail](14-retail-store.md) | Cabang unik → opening → tugas KV → ACC → pengiriman. Verifikasi laporan saat deadline bergeser atau tugas batal. |
| 09 | [Form](15-form.md) | Draft, preview, terbit, isi, revisi, ekspor dan tutup menjaga versi serta hak akses. Aktivasi publik menunggu KD-17. |
| 10 | [Crea AI](16-crea-ai.md) | Putuskan cakupan layanan. Jika diaktifkan, buktikan akses sesuai role, persistensi dan penanganan kegagalan model. |
| 11 | [Support](17-support.md) | Uji tiket login dan reguler, dua petugas berebut klaim, handoff dan penutupan chat. Uji akses thread di Messages saat petugas berganti, lalu sambungkan ringkasan ke dashboard. |
| 12 | [Rilis](18-production.md) | Penuhi bukti target, UAT, deployment, rollback dan persetujuan. Validasi migrasi sumber sebelum pengarsipan legacy. |

## Alur bisnis pertama yang disarankan

Pilih Design internal karena terdapat 50 deklarasi route, aturan kerja terperinci dan tes workflow. Ini memungkinkan validasi identitas, peran, file, pesan dan notifikasi dalam satu pekerjaan.

- **Pengorder** membuat draft, melihat estimasi dan mengirim sekali meski jaringan terputus. Gunakan DSG-001–006.
- **Pemeriksa** mengembalikan brief lalu menyetujui versi terbaru setelah perbaikan. Uji dua ACC untuk slot terakhir. Gunakan DSG-011–016.
- **Designer** membuka pekerjaan dari Home, memulai timer dan mengunggah hasil. Verifikasi peserta chat saat assignment berubah. Gunakan DSG-017–023 dan MSG-012.
- **SPV dan pengorder** menguji revisi internal, persetujuan hasil dan penerimaan akhir. Cocokkan histori, notifikasi, durasi dan versi file. Gunakan DSG-024–027 dan DSG-037–039.

Retail dan Form dapat dikerjakan setelah izin yang relevan tersedia meski modul lain masih menunggu keputusan. Pertahankan Support sebagai modul produk terakhir. Pemeriksaan host, hak akses, file privat dan pemulihan berjalan sejak tahap pertama agar risiko rilis terlihat lebih awal.

## Catatan QA per ID

Uji setiap alur UI di kelima rentang viewport yang didukung. Gunakan batas yang ditetapkan di [Responsive Grid frontend](../../frontend/docs/system/LAYOUT_GUIDELINES.md#3-responsive-grid). Pilih ukuran yang mewakili setiap tata letak dan periksa kedua sisi breakpoint. Ubah ukuran jendela atau orientasi saat alur berlangsung. Pastikan konten tetap terbaca, tindakan tetap terjangkau dan input pengguna tidak hilang.

Periksa interaksi sesuai tampilan yang muncul, termasuk drawer, popover, navigasi satu panel dan split view. Gunakan sentuhan, mouse dan keyboard sesuai dukungan perangkat. Catat lebar × tinggi viewport dalam piksel CSS bersama hasil uji.

Untuk setiap perubahan data, cek nilai setelah reload dan dari akun tanpa hak. Sertakan kasus data kosong, error sementara, retry dan dua aksi bersamaan jika relevan. Simpan bukti teredaksi pada modul terkait.

| Tanggal dan ID | Revisi FE/BE dan lingkungan | Peran dan data awal | Viewport, perangkat dan aksi | Harapan dan hasil aktual | Bukti dan reviewer |
|---|---|---|---|---|---|
| Belum diuji | — | — | — | — | — |
