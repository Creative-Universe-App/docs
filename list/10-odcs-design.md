# ODCS Design

[Indeks dan legenda](README.md) · [Roadmap](ROADMAP.md) · [Progres](PROGRESS.md) · [Hambatan](OPEN-ISSUES.md)

**Aktor** — Pengorder, Designer, SPV, Manajer dan pencatat keputusan eksternal.

**Ketergantungan** — ADM-018, MSG-012 untuk chat, KD-13. Lihat [keputusan terbuka](../OPEN_DECISIONS.md).

**Catatan modul** — Gunakan kategori dan kalender sintetis selama parameter resmi menunggu persetujuan. Alur draft sampai serah terima mengikuti [Roadmap](ROADMAP.md#alur-bisnis-pertama-yang-disarankan).

## Checklist

| ID | P | Fitur | Docs | FE | BE | Int | QA |
|---|---|---|---|---|---|---|---|
| DSG-001 | P0 | Daftar draft | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-002 | P0 | Buat brief | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-003 | P0 | Buka draft | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-004 | P0 | Edit draft | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-005 | P0 | Estimasi dan kapasitas | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-006 | P0 | Submit | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-007 | P0 | Daftar request | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-008 | P0 | Detail request | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-009 | P1 | Versi brief | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-010 | P1 | Linimasa aksi | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-011 | P0 | Kembalikan brief | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-012 | P0 | Submit ulang | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-013 | P1 | Target manual | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-014 | P1 | Ajukan perubahan target | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-015 | P1 | Putuskan target | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-016 | P0 | ACC dan alokasi | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-017 | P0 | Mulai atau lanjut kerja | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-018 | P1 | Reassign | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-019 | P1 | Permintaan urgent | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-020 | P1 | Keputusan urgent | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-021 | P0 | Riwayat hasil | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-022 | P0 | Unduh hasil | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-023 | P0 | Unggah hasil | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-024 | P0 | Review internal SPV | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-025 | P0 | Review pengorder | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-026 | P1 | Estimasi revisi minor | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-027 | P0 | Waktu dan SLA | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-028 | P1 | Buat pekerjaan khusus | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-029 | P1 | Grant kategori eksternal | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-030 | P1 | Detail pekerjaan khusus | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-031 | P1 | Catat ACC klien | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-032 | P1 | Catat keputusan CEO | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-033 | P1 | Tutup proyek khusus | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-034 | P1 | Buat milestone | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-035 | P1 | Koreksi milestone | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-036 | P1 | Estimasi, konfirmasi dan selesai milestone | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-037 | P0 | Pilih serah terima | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-038 | P0 | Konfirmasi penerimaan | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-039 | P1 | Rating | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-040 | P1 | Antrean penggantian | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-041 | P1 | Usulkan pengganti | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-042 | P1 | Keputusan penggantian | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-043 | P1 | Antrean jeda | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-044 | P1 | Ajukan jeda | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-045 | P1 | Jeda langsung | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-046 | P1 | Putuskan jeda | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-047 | P1 | Antrean pembatalan | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-048 | P1 | Ajukan pembatalan | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-049 | P1 | Batal langsung | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-050 | P1 | Putuskan pembatalan | ✅ | ⬜ | ✅ | ⬜ | ⬜ |
| DSG-051 | P0 | Parameter bisnis resmi | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| DSG-052 | P1 | Revisi besar dan kuota habis | ✅ | ⬜ | 🟡 | ⬜ | ⬜ |
| DSG-053 | P0 | Pemilihan Designer | ✅ | ⬜ | ✅ | ⬜ | ⬜ |

## Pekerjaan dan kriteria penerimaan

Selesaikan kolom yang masih terbuka, lalu buktikan hasil berikut. Catat hasil aktual dan bukti per ID di bagian akhir.

- **DSG-001** — Privat per pengorder.
- **DSG-002** — Simpan kategori dan rincian pekerjaan.
- **DSG-003** — Pengguna lain tidak dapat menebak ID.
- **DSG-004** — Tolak versi lama dan pertahankan pilihan belum terkonfigurasi.
- **DSG-005** — Hitung antrean pending, kuadran, kalender dan target layak.
- **DSG-006** — Konfirmasi versi terbaru, dua submit tidak menggandakan request.
- **DSG-007** — Filter status mengikuti akses pengorder dan tim.
- **DSG-008** — Cek pemilik, assignment dan status saat ini.
- **DSG-009** — Bandingkan versi setelah koreksi.
- **DSG-010** — Rekonstruksi aktor dan waktu per transisi.
- **DSG-011** — Alasan terlihat dan kapasitas simulasi dilepas.
- **DSG-012** — Review hanya melihat versi aktif.
- **DSG-013** — Tolak target mustahil dan konfirmasi aturan hari libur.
- **DSG-014** — Target lama berlaku sampai keputusan.
- **DSG-015** — Simpan keputusan sekali beserta alasan.
- **DSG-016** — Validasi ulang versi dan slot, bekukan SLA dan periksa thread Design.
- **DSG-017** — Satu sesi kerja aktif per Designer.
- **DSG-018** — Pertahankan brief dan histori, cabut akses lama.
- **DSG-019** — Antrean tidak bergerak sebelum keputusan.
- **DSG-020** — Urutan bergeser hanya di kuadran terkait.
- **DSG-021** — Tampilkan versi sesuai akses internal dan pengorder.
- **DSG-022** — Periksa peserta dan versi sebelum akses file.
- **DSG-023** — Versi baru menghentikan timer kerja.
- **DSG-024** — Revisi internal tidak mengurangi jatah pengorder.
- **DSG-025** — Hanya hasil lolos internal dapat diperiksa.
- **DSG-026** — Pisahkan waktu revisi dari SLA penyerahan pertama.
- **DSG-027** — Bedakan kerja aktif, jeda, tunggu dan penyerahan pertama.
- **DSG-028** — Batasi kategori eksternal dan Big Project.
- **DSG-029** — Uji beri dan cabut terhadap Designer.
- **DSG-030** — Tampilkan PIC, target dan milestone terkini.
- **DSG-031** — Tautkan keputusan eksternal dengan versi hasil.
- **DSG-032** — Simpan keputusan berwenang sebelum penutupan.
- **DSG-033** — Tolak bila bukti ACC wajib belum lengkap.
- **DSG-034** — Hubungkan target dan PIC ke proyek.
- **DSG-035** — Pertahankan histori perubahan.
- **DSG-036** — Hanya konfirmasi menyerap kapasitas bersama.
- **DSG-037** — Bedakan softfile dan cetak beserta bukti.
- **DSG-038** — Kunci versi yang diterima dan waktu aktual.
- **DSG-039** — Terikat hasil final dan pemilik request.
- **DSG-040** — Batasi proposal ke pemeriksa berwenang.
- **DSG-041** — Pertahankan hubungan dengan request awal.
- **DSG-042** — Operasi atomik dan rekam penyerahan awal.
- **DSG-043** — Tampilkan sesi kerja yang masih relevan.
- **DSG-044** — Timer tetap berjalan selama pending.
- **DSG-045** — Hanya pengawas sah dapat memutus timer aktif.
- **DSG-046** — Tolak keputusan untuk sesi yang sudah berganti.
- **DSG-047** — Pisahkan permohonan dari pembatalan efektif.
- **DSG-048** — Kerja tetap aktif saat keputusan ditunggu.
- **DSG-049** — Periksa aktor dan tahap sebelum melepas kapasitas.
- **DSG-050** — Hanya pembatalan efektif melepaskan slot.
- **DSG-051** — Sahkan kategori, spesialisasi, cuti, hari libur, kuadran dan jatah revisi.
- **DSG-052** — Uji kapan brief pengganti diperlukan serta histori yang diwarisi.
- **DSG-053** — Uji mode otomatis dan manual, kategori tanpa kandidat, Designer tidak aktif dan pemilihan diri sendiri.

## API Portal

Tambahkan awalan `/api/portal`. Kolom staging mengikuti izin middleware pada revisi audit. Sesi, CSRF, peran dan akses objek tetap diperiksa. Satu aksi dapat melayani beberapa ID.

[design.php](../../backend/routes/portal/odcs/design.php)

| ID utama | Metode dan jalur | Staging |
|---|---|---|
| DSG-001 | `GET /odcs/design/drafts` | 🔒 |
| DSG-002 | `POST /odcs/design/drafts` | 🔒 |
| DSG-003 | `GET /odcs/design/drafts/{draft}` | 🔒 |
| DSG-004 | `PATCH /odcs/design/drafts/{draft}` | 🔒 |
| DSG-005 | `GET /odcs/design/drafts/{draft}/estimate` | 🔒 |
| DSG-006 | `POST /odcs/design/drafts/{draft}/submit` | 🔒 |
| DSG-007 | `GET /odcs/design/requests` | 🔒 |
| DSG-008 | `GET /odcs/design/requests/{design}` | 🔒 |
| DSG-009 | `GET /odcs/design/requests/{design}/briefs` | 🔒 |
| DSG-010 | `GET /odcs/design/requests/{design}/history` | 🔒 |
| DSG-011 | `POST /odcs/design/requests/{design}/return` | 🔒 |
| DSG-012 | `POST /odcs/design/requests/{design}/resubmit` | 🔒 |
| DSG-013 | `PATCH /odcs/design/requests/{design}/target` | 🔒 |
| DSG-014 | `POST /odcs/design/requests/{design}/target-changes` | 🔒 |
| DSG-015 | `POST /odcs/design/requests/{design}/target-changes/{change}/decision` | 🔒 |
| DSG-016 | `POST /odcs/design/requests/{design}/acc` | 🔒 |
| DSG-017 | `POST /odcs/design/requests/{design}/start` | 🔒 |
| DSG-018 | `POST /odcs/design/requests/{design}/reassign` | 🔒 |
| DSG-019 | `POST /odcs/design/requests/{design}/urgent` | 🔒 |
| DSG-020 | `POST /odcs/design/requests/{design}/urgent/decision` | 🔒 |
| DSG-021 | `GET /odcs/design/requests/{design}/outputs` | 🔒 |
| DSG-022 | `GET /odcs/design/requests/{design}/outputs/{version}/file` | 🔒 |
| DSG-023 | `POST /odcs/design/requests/{design}/outputs` | 🔒 |
| DSG-024 | `POST /odcs/design/requests/{design}/review-spv` | 🔒 |
| DSG-025 | `POST /odcs/design/requests/{design}/review-orderer` | 🔒 |
| DSG-026 | `POST /odcs/design/requests/{design}/estimate-minor` | 🔒 |
| DSG-027 | `GET /odcs/design/requests/{design}/timing` | 🔒 |
| DSG-028 | `POST /odcs/design/special` | 🔒 |
| DSG-029 | `PUT/DELETE /odcs/design/special/external-categories/{category}/{account}` | 🔒 |
| DSG-030 | `GET /odcs/design/special/{project}` | 🔒 |
| DSG-031 | `POST /odcs/design/special/{project}/client-acc` | 🔒 |
| DSG-032 | `POST /odcs/design/special/{project}/ceo-decision` | 🔒 |
| DSG-033 | `POST /odcs/design/special/{project}/close` | 🔒 |
| DSG-034 | `POST /odcs/design/special/{project}/milestones` | 🔒 |
| DSG-035 | `PUT /odcs/design/special/{project}/milestones/{milestone}` | 🔒 |
| DSG-036 | `POST /odcs/design/special/{project}/milestones/{milestone}/{action}` | 🔒 |
| DSG-037 | `POST /odcs/design/requests/{design}/handoff` | 🔒 |
| DSG-038 | `POST /odcs/design/requests/{design}/handoff/confirm` | 🔒 |
| DSG-039 | `POST /odcs/design/requests/{design}/rating` | 🔒 |
| DSG-040 | `GET /odcs/design/replacements` | 🔒 |
| DSG-041 | `POST /odcs/design/requests/{design}/replacements` | 🔒 |
| DSG-042 | `POST /odcs/design/requests/{design}/replacements/{proposal}/decision` | 🔒 |
| DSG-043 | `GET /odcs/design/pause-requests` | 🔒 |
| DSG-044 | `POST /odcs/design/requests/{design}/pause-requests` | 🔒 |
| DSG-045 | `POST /odcs/design/requests/{design}/pause` | 🔒 |
| DSG-046 | `POST /odcs/design/requests/{design}/pause-requests/{pause}/decision` | 🔒 |
| DSG-047 | `GET /odcs/design/cancellations` | 🔒 |
| DSG-048 | `POST /odcs/design/requests/{design}/cancellations` | 🔒 |
| DSG-049 | `POST /odcs/design/requests/{design}/cancel` | 🔒 |
| DSG-050 | `POST /odcs/design/requests/{design}/cancellations/{cancellation}/decision` | 🔒 |

## Sumber dan bukti

[odcs-design-draft-submit-acc.md](../knowledge/odcs-design-draft-submit-acc.md) · [odcs-design-eksekusi-dan-revisi.md](../knowledge/odcs-design-eksekusi-dan-revisi.md) · [Design](../../backend/app/Services/Design) · [DesignPlanning.php](../../backend/app/Services/Design/DesignPlanning.php) · [Design](../../backend/app/Http/Controllers/Portal/ODCS/Design) · [Design](../../backend/tests/Feature/Portal/ODCS/Design)

[Daftar sumber teknis dan profil](README.md#bukti)

Belum ada penerimaan QA per ID yang dicatat pada snapshot ini. Tambahkan tanggal, ID, revisi, lingkungan, peran, perangkat, tindakan, hasil aktual, bukti aman dan pemeriksa saat uji dilakukan.
