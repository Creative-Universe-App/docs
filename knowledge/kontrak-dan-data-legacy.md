# Kontrak, skema, dan data legacy

[Knowledge Base](../README.md) · [Peta sumber](../KNOWLEDGE_MIGRATION_PLAN.md#provenance-dan-akses-sumber)

**Disetujui · pembagian tanggung jawab.** Backend memegang kontrak API, izin server dan skema teknis. Frontend memegang tipe konsumen dan bukti state layar. Ketika kontrak rilis diterima, kedua repo merujuk revisi yang kompatibel. [Architecture Baseline](../ARCHITECTURE_BASELINE.md#komunikasi-akses-dan-kontrak)

| Pertanyaan | Penggunaan sumber |
|---|---|
| Apa yang dapat dipanggil sekarang? | Gunakan registrasi route, controller, migration dan tes pada SHA. Pisahkan Portal development, fixture testing, dan host target. Gunakan catatan alur untuk menemukan route dan data yang relevan. [Integrasi Portal](../feasibility/FRONTEND_BACKEND_INTEGRATION.md#pemetaan-login--onboarding--home) · [Kontrak UI/API · KD-07](../OPEN_DECISIONS.md#kd-07--url-produk-dan-kontrak-uiapi) |
| Bagaimana membandingkan skema? | Bandingkan katalog/ERD rancangan dengan migration dan tes pada [peta sumber](../KNOWLEDGE_MIGRATION_PLAN.md#cakupan-dan-sumber-acuan). Rancangan menjelaskan intent. Migration membuktikan bentuk teknis pada snapshot dan masih memerlukan uji di engine target. |
| Apakah data lama dapat dibawa? | Pemilik data memilih clean start, arsip, atau impor per domain. Pemetaan legacy memberi kandidat identitas, kategori, cabang, status dan file. Kesamaan nama atau struktur hanya kandidat rekonsiliasi. Kasus ambigu memerlukan sumber berizin, aturan pengecualian, bukti penerimaan dan rollback. [KD-08](../OPEN_DECISIONS.md#kd-08--data-legacy) · [KD-09](../OPEN_DECISIONS.md#kd-09--target-hosting-pipeline-dan-pemulihan) |

**Historis dan akses.** Snapshot skema awal memberi konteks evolusi. Rincian privat tetap di sumber sesuai hak akses, dengan pemetaan lokal untuk review Project Owner. Pengujian SQLite historis memberi bukti lokal dan gerbang rilis memerlukan hasil MySQL atau engine target yang disahkan. [Disposition](../KNOWLEDGE_MIGRATION_PLAN.md#disposition-legacy) · [Backend Readiness](../feasibility/BACKEND_PRODUCTION_READINESS.md#p0--gerbang-rilis)
