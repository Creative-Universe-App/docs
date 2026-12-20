# Crea AI

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Pengguna Portal sesuai role dan izin data.

**Ketergantungan** — HOM-014, KD-10, persetujuan ruang lingkup AI. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Urutan kerja** — Halaman dijeda. Interaksi menggunakan state lokal dan jawaban simulasi. Tetapkan sumber data, penyedia, biaya dan kebijakan penyimpanan sebelum mengirim data keluar.

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| AI-001 | P1 | Shell terisolasi | ✅ | 🟡 | ➖ | ➖ | ⬜ |
| AI-002 | P1 | Percakapan baru dan riwayat | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-003 | P1 | Pencarian riwayat | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-004 | P2 | Rename dan pin | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-005 | P1 | Hapus chat | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-006 | P1 | Kirim prompt dan streaming | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-007 | P1 | Stop | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-008 | P2 | Edit prompt | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-009 | P2 | Regenerate | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-010 | P2 | Salin jawaban | ✅ | 🟡 | ➖ | ➖ | ⬜ |
| AI-011 | P2 | Feedback | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-012 | P1 | Konteks @ dan saran role | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-013 | P2 | Perintah dan skills | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-014 | P1 | Lampiran dan lightbox | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| AI-015 | P1 | Layanan model dan akses data | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| AI-016 | P2 | Kemampuan tambahan | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **AI-001** — Sidebar responsif, fokus dan keyboard tanpa navbar global.
- **AI-002** — Uji pemilihan dan persistensi setelah reload.
- **AI-003** — Hasil hanya dari percakapan milik sendiri.
- **AI-004** — Urutan dan nama tersimpan.
- **AI-005** — Konfirmasi dan tetapkan retensi lampiran.
- **AI-006** — Bedakan jawaban simulasi, gagal dan selesai.
- **AI-007** — Pertahankan output parsial.
- **AI-008** — Konfirmasi sebelum mengganti percabangan lanjutan.
- **AI-009** — Hanya respons terakhir dapat dibuat ulang.
- **AI-010** — Periksa clipboard dan tangani kegagalan.
- **AI-011** — Status terikat ke jawaban yang benar.
- **AI-012** — Periksa izin setiap objek saat dikirim.
- **AI-013** — Uji summarize, review, plan dan label contoh tanpa eksekusi palsu.
- **AI-014** — Paste, drop, hapus, preview dan pelepasan URL lokal.
- **AI-015** — Setujui kontrak dan pembatasan data per sumber.
- **AI-016** — Putuskan ruang lingkup pemilihan model, web, gambar dan suara.

## Sumber dan bukti

[crea-ai.md](../../frontend/docs/features/crea-ai.md) · [CreaAI](../../frontend/src/components/CreaAI) · [PromptContext](../../frontend/src/components/PromptContext) · [paused-page.tsx](../../frontend/src/app/crea-ai/paused-page.tsx)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
