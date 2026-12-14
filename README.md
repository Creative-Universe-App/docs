# Creative Universe Knowledge Base

Pintu masuk pengetahuan lintas repository Creative Universe. Fase 04 mengonsolidasikan sumber dan bukti. Tahap 04.2 telah mendokumentasikan dua alur di bawah untuk menguji cara pembaca menelusuri produk dan implementasi. Status rilis produksi mengikuti [Architecture Baseline](ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi).

## Mulai dari alur

| Pertanyaan | Catatan |
|---|---|
| Bagaimana pengguna masuk, melengkapi profil, menunggu persetujuan Creative, dan membuka Home? | [Fondasi Portal · Login → Onboarding → Home](knowledge/portal-login-onboarding-home.md) |
| Siapa yang dapat membuat draft, mengirim brief, dan memberi ACC hingga task masuk antrean? | [ODCS Design · Draft → Submit → ACC](knowledge/odcs-design-draft-submit-acc.md) |
| Apa yang berhasil ditelusuri dan apa yang perlu diselesaikan sebelum konsolidasi berikutnya? | [Evaluasi pilot 04.2 dan rekomendasi 04.3](knowledge/evaluasi-pilot-04-2.md) |

## Arah, keputusan, dan bukti

| Cari | Sumber |
|---|---|
| Mandat, progres fase, dan prioritas | [Master Plan](MASTER_PLAN.md) |
| Arsitektur yang disetujui, blocker, dan kriteria Fase 04 | [Architecture Baseline](ARCHITECTURE_BASELINE.md) |
| Cakupan konsolidasi, provenance, pemilik substansi, dan batas akses | [Knowledge Migration Plan](KNOWLEDGE_MIGRATION_PLAN.md) |
| Keputusan yang masih menunggu persetujuan | [Open Decisions](OPEN_DECISIONS.md) |
| Kronologi, konflik sumber, dan inventaris discovery | [Knowledge Discovery & Audit](KNOWLEDGE_AUDIT.md) |
| Eksperimen teknis dan batas hasilnya | [Laporan feasibility](feasibility/) |

## Cara membaca sumber

- **Disetujui** merujuk keputusan dengan bukti persetujuan dan lingkupnya. **Usulan** merujuk PRD, blueprint, atau wireframe yang masih perlu review. [Aturan sumber otoritatif](KNOWLEDGE_MIGRATION_PLAN.md#source-of-truth-per-jenis-klaim)
- **Terimplementasi** berarti perilaku pada snapshot dan profil yang disebutkan. **Bukti historis** merekam hasil uji atau perilaku pada revisi dan lingkungan tertentu. Identitas sintetis, fixture, PoC, dan hasil staging memiliki tingkat bukti yang berbeda. [Provenance dan akses](KNOWLEDGE_MIGRATION_PLAN.md#provenance-dan-akses-sumber)
- **Terbuka** mengikuti ID `KD-xx`. Register memuat penanggung jawab, dampak, dan syarat penutupan. [Open Decisions](OPEN_DECISIONS.md)

Untuk panduan teknis terkini, buka repo pemilik. `frontend` merawat UI dan tipe konsumen, `backend` merawat API, izin server, skema, dan pengujiannya, dan `production` merawat input serta skrip deployment. Tautan terpin dalam catatan pilot menunjukkan revisi yang mendukung klaim. Akses ke repo sumber mengikuti izin pembaca. [Frontend](https://github.com/Creative-Universe-App/frontend) · [Backend](https://github.com/Creative-Universe-App/backend) · [Production](https://github.com/Creative-Universe-App/production)
