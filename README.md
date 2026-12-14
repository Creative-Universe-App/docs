# Creative Universe Knowledge Base

Mulai dari catatan alur untuk kebutuhan, izin, state, edge case, dan acceptance criteria. Lanjutkan ke source dan tes di repo aktif untuk perilaku pada revisi tertentu. Rujukan legacy dipakai untuk provenance, verifikasi historis, atau materi yang aksesnya terbatas. Status produksi mengikuti [gerbang Architecture Baseline](ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi).

Untuk mengerjakan perubahan, mulai dari instruksi agent pada root repo pemilik. Gunakan workflow bersama untuk Definition of Done, dokumentasi, keputusan dan koordinasi. [Instruksi repo docs](AGENTS.md) · [Governance & Living Documentation](GOVERNANCE.md)

## Alur produk

| Pertanyaan | Catatan |
|---|---|
| Bagaimana menentukan cakupan pilot, kriteria UAT dan penerimaan? | [Arah produk dan pilot](knowledge/arah-produk-dan-pilot.md) |
| Siapa dapat masuk, menyetujui onboarding, atau membuka Home? | [Login → Onboarding → Home](knowledge/portal-login-onboarding-home.md) · [Izin, sesi, dan lifecycle akun](knowledge/portal-akses-dan-lifecycle-akun.md) |
| Bagaimana Home, dashboard, Messages, Notifications dan Support berhubungan? | [Home dan dashboard](knowledge/main-app.md) · [Percakapan, notifikasi, dan tiket](knowledge/main-app-komunikasi-dan-dukungan.md) |
| Kapan brief Design masuk antrean, kapan SLA berjalan, dan bagaimana pekerjaan diserahterimakan? | [Draft → Submit → ACC](knowledge/odcs-design-draft-submit-acc.md) · [Antrean, SLA, dan revisi](knowledge/odcs-design-eksekusi-dan-revisi.md) |
| Siapa meninjau brief atau moodboard dan menerima hasil produksi? | [ODCS Video dan Foto](knowledge/odcs-video-foto.md) |
| Bagaimana histori profil dan bukti pekerjaan masuk ke rapor? | [Creative Space](knowledge/creative-space.md) |
| Bagaimana cabang, timeline pembukaan, tugas KV dan performa terhubung? | [Retail Store](knowledge/retail-store.md) |
| Bagaimana versi Form, respons dan izin ekspor dibedakan? | [Form](knowledge/form.md) |
| Di mana kontrak, skema dan keputusan membawa data lama diperiksa? | [Kontrak, skema, dan data legacy](knowledge/kontrak-dan-data-legacy.md) |

## Panduan teknis dan kepemilikan

| Pekerjaan | Pintu masuk dan pemilik |
|---|---|
| UI, sistem desain, komponen, tipe konsumen, dan preview | Maintainer frontend. Mulai dari indeks lokal dan ikuti hanya konteks fitur atau komponen yang diperlukan. [Instruksi frontend](https://github.com/Creative-Universe-App/frontend/blob/main/AGENTS.md) · [README frontend](https://github.com/Creative-Universe-App/frontend/blob/main/README.md#documentation) |
| API, sesi, otorisasi, skema, dan feature tests | Maintainer backend. Mulai dari route yang terdaftar dan profil yang sesuai. [Instruksi backend](https://github.com/Creative-Universe-App/backend/blob/main/AGENTS.md) · [README backend](https://github.com/Creative-Universe-App/backend/blob/main/README.md#pintu-masuk-api-dan-tes) |
| Development lintas repo atau onboarding agent | Mulai di root Git repo yang mengerjakan tugas. Untuk pekerjaan integrasi, ikuti pemetaan UI/API dan profil environment yang relevan. [Discovery sesuai tugas](GOVERNANCE.md#discovery-sesuai-tugas) · [Pemetaan integrasi](feasibility/FRONTEND_BACKEND_INTEGRATION.md#pemetaan-login--onboarding--home) · [Cloud Environment](feasibility/CLOUD_ENVIRONMENT.md#setup-minimum-dan-penerimaan-pilot) |
| Go/no-go dan penerimaan rilis | Release Owner/Operations merawat input, skrip dan manifest deployment. `docs` merawat runbook dan bukti penerimaan rilis pada Fase 07. [Blocker rilis](ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi) · [Target cPanel](feasibility/CPANEL_COMPATIBILITY.md) · [Repo production](https://github.com/Creative-Universe-App/production) |

## Keputusan, bukti, dan histori

- **Disetujui** mengikuti lingkup persetujuan pada Master Plan, Architecture Baseline, atau decision record repo pemilik. **Usulan** mengikuti PRD, blueprint, dan wireframe. **Terbuka** mengikuti ID KD dan syarat penutupan. [Master Plan](MASTER_PLAN.md) · [Architecture Baseline](ARCHITECTURE_BASELINE.md) · [Open Decisions](OPEN_DECISIONS.md)
- **Implementasi** mengikuti kode dan tes pada pin. **Bukti historis** seperti receipt atau PoC berlaku pada revisi serta lingkungan yang disebut. Peta migrasi memuat cakupan per sumber, disposition, dan daftar materi yang ditahan dari repo public. [Knowledge Migration Plan](KNOWLEDGE_MIGRATION_PLAN.md) · [Knowledge Audit](KNOWLEDGE_AUDIT.md) · [Laporan feasibility](feasibility/)
- Untuk bukti per fase, ikuti status dan catatan penerimaan dari [Master Plan](MASTER_PLAN.md#fase-pengembangan).
