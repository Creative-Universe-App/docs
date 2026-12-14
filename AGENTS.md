# AGENTS · Creative Universe Docs

Repo ini merawat pengetahuan lintas sistem, kebutuhan produk, keputusan, rujukan, serta bukti penerimaan. Project Owner mengesahkan arah, baseline dan gerbang fase. Pemilik proses mengesahkan aturan bidangnya. Maintainer `docs` merawat sumber dan navigasi. Dokumentasi teknis terperinci mengikuti repo pemilik.

## Mulai dari lingkup tugas

Temukan root dengan `git rev-parse --show-toplevel` dan ikuti [Git Synchronization](GOVERNANCE.md#git-synchronization). Periksa `AGENTS.md` yang berlaku pada path yang disentuh. Buka hanya pintu masuk yang dibutuhkan.

| Tugas | Pintu masuk |
|---|---|
| Kebutuhan, aktor, state atau acceptance criteria | [Peta alur produk](README.md#alur-produk), lalu satu note domain dan keputusan yang berlaku. |
| Keputusan terbuka atau konflik klaim | [Open Decisions](OPEN_DECISIONS.md), lalu sumber dan pemilik pada entri terkait. |
| Arsitektur, integrasi atau kesiapan fase | Bagian yang relevan pada [Architecture Baseline](ARCHITECTURE_BASELINE.md) atau [Master Plan](MASTER_PLAN.md). |
| Klaim teknis dan bukti | [Peta repo pemilik](README.md#panduan-teknis-dan-kepemilikan), kemudian README, source atau tes pada revisi yang relevan. |
| Provenance atau akses bahan | [Peta migrasi](KNOWLEDGE_MIGRATION_PLAN.md#provenance-dan-akses-sumber). Periksa bahan terbatas sesuai izin. |

## Sebelum serah terima

- Ikuti [workflow bersama](GOVERNANCE.md) untuk ownership, keputusan, review, Git dan handoff. Untuk scope lintas repo, baca instruksi repo yang akan diubah dan tautkan revisi pasangan.
- Pertahankan status usulan, persetujuan, dan bukti aktual menurut lingkupnya. Perbarui note pemilik, indeks atau rujukan yang terdampak. Simpan keputusan terbuka dalam register dan hormati batas publikasi sumbernya.
- Terapkan [Definition of Done](GOVERNANCE.md#definition-of-done). Validasi diff, rujukan, status dan bukti yang berubah. Laporkan hasil serta path dokumen yang diperbarui atau alasan konkret ketika dampak dokumentasi nihil. Catat syarat yang masih tertahan beserta pemiliknya.
