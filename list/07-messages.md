# Messages

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Creative atau admin memulai, member membalas, peserta sah membaca.

**Ketergantungan** — AUT-004, KD-04, KD-10, KD-12. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Catatan modul** — Siapkan dua akun yang lolos `activeAccounts()` untuk QA pesan langsung. Uji kirim, balas, reload, unduh, arsip, pesan baru dan retry. Provider live mengabaikan `replyToId`, edit, pin, hapus dan pembuatan grup. Lihat [hambatan pengujian](OPEN-ISSUES.md#hambatan-menurut-tahap).

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| MSG-001 | P0 | Inbox aktif | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-002 | P0 | Cari kontak | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-003 | P0 | Mulai percakapan langsung | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-004 | P0 | Kirim dan balas teks | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-005 | P0 | Kirim satu lampiran | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-006 | P0 | Unduh lampiran | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-007 | P0 | Riwayat bertahap | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-008 | P0 | Posisi baca | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-009 | P1 | Arsip dan pulihkan | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-010 | P1 | Galeri media | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| MSG-011 | P1 | Referensi objek | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| MSG-012 | P1 | Percakapan Design | ✅ | 🟡 | ✅ | 🟡 | ⬜ |
| MSG-013 | P2 | Edit pesan | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| MSG-014 | P1 | Pencarian inbox | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-015 | P0 | Retry pengiriman | 🟡 | ✅ | ✅ | ✅ | ⬜ |
| MSG-016 | P1 | Menu unread | ✅ | ✅ | ✅ | ✅ | ⬜ |
| MSG-017 | P1 | Navigasi thread responsif | ✅ | ✅ | ➖ | ➖ | ⬜ |
| MSG-018 | P1 | Senyapkan percakapan | 🟡 | ⬜ | ✅ | ⬜ | ⬜ |
| MSG-019 | P1 | Buka satu pesan | 🟡 | ⬜ | ✅ | ⬜ | ⬜ |
| MSG-020 | P1 | Sinkronisasi pesan baru | 🟡 | ⬜ | ✅ | ⬜ | ⬜ |
| MSG-021 | P2 | Pin percakapan | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| MSG-022 | P2 | Hapus percakapan | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| MSG-023 | P2 | Kutip pesan | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| MSG-024 | P2 | Buat grup bebas | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| MSG-025 | P2 | Mention dan komposisi lanjut | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ |
| MSG-026 | P2 | Preview berkas lokal | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| MSG-027 | P2 | Rekam suara dan preview web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| MSG-028 | P2 | Reaksi, status mengetik dan tanda terima | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| MSG-029 | P1 | Chat tiket privat | ✅ | 🟡 | ✅ | 🟡 | ⬜ |
| MSG-030 | P2 | Referensi proyek umum | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **MSG-001** — Urutan aktivitas terbaru dan keadaan kosong benar.
- **MSG-002** — Periksa hasil lintas halaman dan pembatasan akun.
- **MSG-003** — Pasangan unik, member tidak bisa memulai.
- **MSG-004** — Baca dari akun kedua setelah reload.
- **MSG-005** — Uji dengan dan tanpa caption, tolak lebih dari 20 MiB atau dua file.
- **MSG-006** — Peserta berizin dapat membuka, pihak lain ditolak.
- **MSG-007** — Halaman lama tersambung tanpa kehilangan posisi.
- **MSG-008** — Hanya maju sampai pesan termuat dan independen dari notifikasi.
- **MSG-009** — Per akun, pesan baru mengembalikan thread.
- **MSG-010** — Tampilkan hanya file dengan akses aktif.
- **MSG-011** — Dukung tiket dan aplikasi Creative, cek ulang izin saat dibuka.
- **MSG-012** — Cek peserta saat ACC dan setelah reassign, bedakan dari grup bebas.
- **MSG-013** — Tetapkan batas pengeditan dan histori sebelum menyimpan.
- **MSG-014** — Cari nama dalam daftar termuat, kosongkan filter untuk kembali.
- **MSG-015** — Gunakan ID kirim yang sama, satu pesan tersimpan saat koneksi putus.
- **MSG-016** — Uji batas 15 percakapan dan tautan menuju thread.
- **MSG-017** — Uji Back, keyboard, fokus dan posisi gulir. Pertahankan percakapan aktif saat tampilan beralih antara satu panel dan split view.
- **MSG-018** — Tahan popup tanpa menghapus pesan.
- **MSG-019** — Periksa ID pesan terhadap percakapan dan peserta.
- **MSG-020** — Gunakan cursor setelah putus tanpa menggandakan item.
- **MSG-021** — Urutan bertahan setelah reload bila disetujui.
- **MSG-022** — Tetapkan dampak terhadap peserta lain dan retensi.
- **MSG-023** — Pastikan konteks asal masih boleh dibaca.
- **MSG-024** — Pisahkan izin anggota dari grup otomatis milik modul.
- **MSG-025** — Cek saran, clipboard dan batas format live.
- **MSG-026** — Validasi gambar dan pelepasan URL saat draft dibuang.
- **MSG-027** — Tentukan izin perangkat serta kebijakan media.
- **MSG-028** — Tentukan privasi dan mekanisme delivery terpisah dari posisi baca.
- **MSG-029** — Dari Messages, uji akses thread setelah klaim, alih petugas dan penutupan tiket. Pembentukan thread dilacak di [SUP-011](17-support.md).
- **MSG-030** — Kontrak saat ini hanya menerima dua jenis referensi di MSG-011.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[messages.php](../../backend/routes/portal/messages.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| MSG-002 | `GET /messages/contacts` | Diizinkan |
| MSG-001 | `GET /messages/conversations` | Diizinkan |
| MSG-003 | `POST /messages/conversations` | Diizinkan |
| MSG-007 | `GET /messages/conversations/{conversation}/messages` | Diizinkan |
| MSG-004 | `POST /messages/conversations/{conversation}/messages` | Diizinkan |
| MSG-010 | `GET /messages/conversations/{conversation}/media` | 🔒 |
| MSG-019 | `GET /messages/conversations/{conversation}/messages/{message}` | 🔒 |
| MSG-011 | `GET /messages/conversations/{conversation}/messages/{message}/reference` | 🔒 |
| MSG-006 | `GET /messages/conversations/{conversation}/messages/{message}/attachment` | Diizinkan |
| MSG-008 | `POST /messages/conversations/{conversation}/read` | Diizinkan |
| MSG-009 | `PATCH /messages/conversations/{conversation}/preferences` | Diizinkan |

## Sumber dan bukti

[main-app-komunikasi-dan-dukungan.md](../knowledge/main-app-komunikasi-dan-dukungan.md) · [messages.md](../../frontend/docs/features/messages.md) · [messages.api.ts](../../frontend/src/components/Messages/messages.api.ts) · [PortalMessagesProvider.tsx](../../frontend/src/components/Messages/PortalMessagesProvider.tsx) · [Thread](../../frontend/src/components/Messages/Thread) · [Messages](../../backend/app/Services/Messages) · [PortalAccountAccess.php](../../backend/app/Services/Portal/PortalAccountAccess.php) · [Messages](../../backend/tests/Feature/Portal/Messages)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
