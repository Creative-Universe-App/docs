# Progres per modul

[Indeks](README.md) · [Urutan kerja](ROADMAP.md) · [Hambatan](OPEN-ISSUES.md)

Ringkasan ini dihitung dari [checklist modul](README.md#daftar-modul). Catat hasil dan status QA di modul pemilik. Gunakan [Roadmap](ROADMAP.md) untuk menentukan pekerjaan berikutnya.

**Cara membaca** — Pembilang hanya ✅. Penyebut mencakup semua item modul yang relevan untuk kolom itu, termasuk parsial, tertahan dan usulan. ➖ dikeluarkan. Persentase dibulatkan ke satuan terdekat. Satu ID berbobot satu tanpa memperhitungkan besar pekerjaan. Gunakan angka ini untuk melihat cakupan, bukan untuk memperkirakan sisa hari.

| Modul | ID | FE | BE development | Integrasi | QA diterima |
|---|---:|---:|---:|---:|---:|
| [Fondasi antarmuka](01-foundation.md) | 14 | 11/14 (79%) | 3/3 (100%) | 2/3 (67%) | 0/14 (0%) |
| [Login dan sesi](02-authentication.md) | 12 | 8/12 (67%) | 9/11 (82%) | 7/11 (64%) | 0/12 (0%) |
| [Onboarding dan persetujuan](03-onboarding.md) | 11 | 6/11 (55%) | 11/11 (100%) | 6/11 (55%) | 0/11 (0%) |
| [Profil dan pengaturan](04-account.md) | 16 | 15/16 (94%) | 14/15 (93%) | 13/15 (87%) | 0/16 (0%) |
| [Home dan navigasi](05-home-navigation.md) | 14 | 3/14 (21%) | 9/12 (75%) | 1/12 (8%) | 0/14 (0%) |
| [Notifikasi](06-notifications.md) | 13 | 8/13 (62%) | 12/13 (92%) | 8/13 (62%) | 0/13 (0%) |
| [Messages](07-messages.md) | 30 | 13/30 (43%) | 19/29 (66%) | 12/29 (41%) | 0/30 (0%) |
| [Administrasi akun dan operasi](08-administration.md) | 18 | 0/18 (0%) | 17/18 (94%) | 0/18 (0%) | 0/18 (0%) |
| [Dashboard pimpinan](09-management-dashboard.md) | 8 | 0/8 (0%) | 4/8 (50%) | 0/8 (0%) | 0/8 (0%) |
| [ODCS Design](10-odcs-design.md) | 53 | 0/53 (0%) | 51/53 (96%) | 0/53 (0%) | 0/53 (0%) |
| [ODCS Video dan produksi bersama](11-odcs-video.md) | 25 | 0/25 (0%) | 21/25 (84%) | 0/25 (0%) | 0/25 (0%) |
| [ODCS Foto](12-odcs-photo.md) | 7 | 0/7 (0%) | 5/7 (71%) | 0/7 (0%) | 0/7 (0%) |
| [Creative Space](13-creative-space.md) | 15 | 0/15 (0%) | 14/15 (93%) | 0/15 (0%) | 0/15 (0%) |
| [Retail Store](14-retail-store.md) | 25 | 0/25 (0%) | 24/25 (96%) | 0/25 (0%) | 0/25 (0%) |
| [Form](15-form.md) | 20 | 0/20 (0%) | 15/20 (75%) | 0/20 (0%) | 0/20 (0%) |
| [Crea AI](16-crea-ai.md) | 16 | 0/16 (0%) | 0/14 (0%) | 0/14 (0%) | 0/16 (0%) |
| [Help and Support](17-support.md) | 17 | 0/17 (0%) | 16/17 (94%) | 0/17 (0%) | 0/17 (0%) |
| **Produk dan fondasi** | 314 | 64/314 (20%) | 244/296 (82%) | 49/296 (17%) | 0/314 (0%) |
| [Kesiapan rilis dan operasi](18-production.md) | 15 | ➖ | ➖ | ➖ | 0/15 (0%) |

Gerbang rilis dinilai terpisah melalui bukti penerimaan. Playground, API fixture, alat development dan administrasi staging tidak masuk penyebut. Usulan P2 tetap terlihat sampai pemilik menetapkan batas versi. Dokumentasi menunjukkan keterlacakan dan tidak menambah nilai implementasi.

**QA** — [Fondasi](01-foundation.md#sumber-dan-bukti) dan [Autentikasi](02-authentication.md#sumber-dan-bukti) sudah memiliki hasil uji per ID dan uji ulang perbaikan. Kolom QA hanya menghitung ID yang telah diterima pemilik. Nilai nol masih sesuai selama penerimaan belum tercatat. Lihat [posisi saat ini](ROADMAP.md#posisi-saat-ini) untuk melanjutkan QA.

## Pemeliharaan

Setelah mengubah checklist, hitung ulang setiap kolom dengan rumus di atas. Jumlahkan pembilang dan penyebut modul produk secara terpisah. Pertahankan ID ketika memindahkan prioritas. Jika syarat penerimaan berubah, buka kembali QA untuk skenario terdampak dan simpan riwayatnya.
