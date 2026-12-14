# Arah produk dan penerimaan pilot

[Knowledge Base](../README.md) · [Open Decisions](../OPEN_DECISIONS.md)

## Mandat dan cakupan

**Disetujui.** Master Plan membagi tanggung jawab empat repository. Architecture Baseline v1.0, disetujui 14 Desember 2026, menetapkan development terpisah, rilis terpadu, dan gerbang penerimaan. Perubahan mandat perlu keputusan Project Owner yang dapat dirujuk. [Master Plan](../MASTER_PLAN.md#komitmen-arsitektur-yang-disepakati) · [Architecture Baseline](../ARCHITECTURE_BASELINE.md)

**Usulan produk.** PRD mengaitkan identitas dan akses Portal, pekerjaan ODCS, bukti Creative Space, alur Retail, serta Form. Alur Portal menyediakan fondasi identitas untuk modul lain. PRD mengusulkan penerimaan bertahap, dengan satu alur ujung ke ujung setelah fondasi. Hasil 04.2 membuktikan penelusuran dua irisan; cakupan pengguna, modul, data, dan approver UAT masih mengikuti KD-02. [PRD terpin][prd] · [Evaluasi 04.2](evaluasi-pilot-04-2.md) · [KD-02](../OPEN_DECISIONS.md#kd-02--cakupan-pilot-dan-uat)

## Jejak penerimaan

| Lapisan | Bukti yang dapat digunakan | Tanggung jawab |
|---|---|---|
| Kebutuhan dan akses | Pemilik proses meninjau kriteria dari PRD dan keputusan domain, termasuk akses objek, retry, histori dan pemulihan. Daftar promosi memerlukan persetujuan per klaim. | Project Owner menetapkan cakupan. Pemilik proses dan data menerima kriteria bidangnya. |
| Alur UI/API | Pilot pengetahuan menunjukkan alur, state, route, data dan tes. PoC sintetis dan receipt SQLite mencatat hasil lokal pada revisinya. | Frontend dan backend memelihara bukti implementasi dan menyepakati kontrak pada revisi yang kompatibel. [PoC](../feasibility/FRONTEND_BACKEND_INTEGRATION.md#bukti-poc-terisolasi) |
| UAT dan go/no-go | Setelah pilot ditetapkan, mintakan hasil layar, data, dan penolakan akses dari lingkungan sasaran. Tentukan keputusan data legacy sebelum menilai hasil impor. | Pemilik proses menerima UAT. Project Owner dan penanggung jawab rilis memakai gerbang target, artefak dan restore. [KD-08](../OPEN_DECISIONS.md#kd-08--data-legacy) · [Gerbang B1–B7](../ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi) |

## Handoff pengujian lintas modul

Jalankan pemeriksaan per slice yang dipilih KD-02. Untuk development normal, gunakan akun dan data sintetis. Untuk UAT, simpan versi sumber, lingkungan, aktor/peran, kondisi data awal, aksi UI/API, hasil dan izin, serta reviewer yang menerima. Satu artefak gagal harus dapat ditelusuri ke keputusan atau pemilik implementasi yang menangani.

| Skenario | Hasil yang harus bisa dijelaskan |
|---|---|
| Login → role → tujuan awal | Non-Creative selesai langsung ke Home. Creative pending melihat status yang sama setelah reload dan ditolak dari Home terbatas. Approval sah membuka Home. Penolakan, revokasi atau perubahan role mencegah akses lama. [Portal dan status](portal-login-onboarding-home.md) |
| Home → tujuan task → notifikasi | Direct link melewati login/onboarding dan cek objek yang sama seperti menu. Perubahan role, reassign atau pencabutan CC memengaruhi daftar, detail, file dan pembukaan dari notifikasi. [Navigasi](main-app.md#home-navigasi-dan-dashboard) · [Notifikasi](main-app-komunikasi-dan-dukungan.md#pusat-notifikasi) |
| Transisi bersamaan dan jaringan putus | Draft submit, ACC/slot, klaim tiket, penerbitan Assessment, dan submit Form diuji dua permintaan yang berimpit dan retry setelah putus. Pastikan satu efek bisnis, histori dan sinyal sesuai. [Design](odcs-design-draft-submit-acc.md) · [Tiket](main-app-komunikasi-dan-dukungan.md#help-and-support) · [Form](form.md) |
| Versi dan statistik | Review hanya menerima versi yang boleh diperiksa. Bukti pekerjaan setelah terbit tidak mengubah rapor. KV yang batal atau tanpa deadline ditempatkan sesuai definisi, dan respons lama Form tetap mengikuti definisi asal. [Creative Space](creative-space.md) · [Retail](retail-store.md) · [Form](form.md) |
| Kondisi nyata target | Lacak keputusan data, kontrol file, waktu/kalender dan operasi yang diperlukan slice. Catat hasil negatif, kemampuan restore dan pengecualian sebagai bagian penerimaan. [Data legacy](kontrak-dan-data-legacy.md) · [Gerbang rilis](../ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi) |

**Provenance.** PRD §Aturan lintas produk serta Skenario Uji Akun dan Akses dan Skenario Uji Lintas Modul. Ketentuan produk yang sudah mempunyai bukti pengesahan dirujuk sesuai lingkupnya. Skenario sintetis memberi desain uji dan tidak mengaktifkan slice atau konfigurasi resmi.

[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#migrasi-dan-penerimaan
