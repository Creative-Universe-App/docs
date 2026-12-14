# Creative Universe Master Plan v1.0

**Status baseline** · Resmi

**Fase aktif** · 04 — Knowledge Consolidation

Master Plan ini menetapkan arah pengembangan Creative Universe, tanggung jawab empat repository permanen, dan bukti yang diperlukan untuk menutup setiap fase. Komitmen arsitektur di bawah sudah disepakati. Implementasi dan kesiapan operasionalnya dinilai melalui verifikasi pada fase terkait.

## Fase pengembangan

| Fase | Status | Hasil atau kriteria selesai |
|---|---|---|
| 01 — Workspace Initialization | Completed | Keempat repository organisasi dan sumber legacy tersedia di workspace. Struktur, remote, branch, dan status Git telah diperiksa. |
| 02 — Knowledge Discovery & Audit | Completed | Inventaris, evolusi proyek, kondisi implementasi, konflik, knowledge gaps, dan keputusan terbuka tercatat dalam [Knowledge Discovery & Audit](KNOWLEDGE_AUDIT.md). |
| 03 — Architecture & Feasibility | Completed | Pada 14 Desember 2026, Project Owner menyetujui [Architecture Baseline v1.0](ARCHITECTURE_BASELINE.md) serta penanganan dan pembagian lingkup seluruh blocker. Rilis produksi masih no-go. |
| 04 — Knowledge Consolidation | In Progress | 04.1 dan 04.2 selesai. [README Knowledge Base](README.md) mengindeks pilot Fondasi Portal dan ODCS Design. [Evaluasi 04.2](knowledge/evaluasi-pilot-04-2.md) mencatat batas bukti, gap dan pola yang direkomendasikan untuk 04.3. Berikutnya rekonsiliasi dan review pemilik sebelum promosi per domain. [Execution plan Fase 04](ARCHITECTURE_BASELINE.md#execution-plan-fase-04--knowledge-consolidation) · [Knowledge Migration Plan](KNOWLEDGE_MIGRATION_PLAN.md) · [Open Decisions](OPEN_DECISIONS.md) |
| 05 — Governance & Living Documentation | Planned | Kepemilikan, review, dan cara memperbarui dokumentasi diterapkan. Pemeriksaan dampak dokumentasi menjadi bagian dari Definition of Done. |
| 06 — Environment & Agent Portability | Planned | Setup pengembangan, skills tingkat repository, dan konfigurasi MCP yang diperlukan dapat direproduksi pada lingkungan yang didukung. |
| 07 — Quality & Release Engineering | Planned | Satu pipeline rilis terpadu memvalidasi input, merakit artefak production, dan membuktikan alur deployment serta pemulihan dengan otomasi deterministik. |
| 08 — Validation & Legacy Decommissioning | Planned | Hasil migrasi dan keterlacakan sumber divalidasi. Repository legacy diarsipkan setelah validasi selesai dan pengarsipan disetujui. |

## Komitmen arsitektur yang disepakati

| Area | Keputusan |
|---|---|
| Repository permanen | `docs` adalah centralized knowledge base dan second brain untuk pengetahuan lintas repository. `frontend` memiliki aplikasi Next.js dan dokumentasi teknis frontend. `backend` memiliki aplikasi Laravel, API, serta dokumentasi teknis backend. `production` menangani perakitan artefak dan deployment. |
| Pengetahuan dan dokumentasi | Pusatkan visi, keputusan, konteks lintas sistem, dan rujukan di `docs`. Simpan dokumentasi teknis dekat dengan kode yang dimilikinya dan tautkan dari pusat ketika relevan. Rawat dokumentasi sebagai living documentation. Definition of Done mewajibkan pemeriksaan dampak dokumentasi dan pembaruan rujukan atau dokumen yang terdampak. |
| Kompleksitas dan portabilitas | Utamakan kemampuan native platform atau framework, pilih kompleksitas minimum, dan pertahankan portabilitas agent. Tempatkan skills pada tingkat repository yang memilikinya. Konfigurasi MCP harus dapat direproduksi pada lingkungan yang didukung. |
| Pengembangan dan produksi | Kembangkan frontend dan backend secara terpisah. Satukan keduanya pada rilis production dengan Laravel sebagai struktur aplikasi dan hasil Next.js static export di `public/`. |
| Batas repository production | `production` bersifat deployment-only. Dokumentasi, konfigurasi AI agent (termasuk skills dan MCP), serta GitHub Actions workflows berada di luar repository `production`. |
| Rilis dan otomasi | Gunakan satu pipeline rilis terpadu di luar repository `production` untuk merakit dan merilis frontend serta backend dari revisi sumber yang dapat ditelusuri. Dahulukan otomasi deterministik untuk langkah yang dapat ditentukan dan diulang. |
| Legacy | Pertahankan sumber legacy sebagai referensi baca saja sampai hasil migrasi tervalidasi. Arsipkan setelah validasi dan persetujuan. |

## Fase 03 — Architecture & Feasibility

Audit merekam titik awal fase ini. Architecture Baseline mencatat hasil enam laporan feasibility, termasuk ekspor dan integrasi sintetis yang terbukti lokal, kelayakan bersyarat untuk cPanel dan Cloud, serta gerbang yang masih terbuka untuk rilis. [Knowledge Discovery & Audit](KNOWLEDGE_AUDIT.md) · [Architecture Baseline](ARCHITECTURE_BASELINE.md)

| Area validasi | Bukti yang diperlukan |
|---|---|
| Static export dalam Laravel | Build Next.js yang menghasilkan artefak statis, termasuk rute dinamis yang perlu tersedia saat build. Buktikan pemuatan aset, tautan langsung, dan perilaku halaman error dari `public/` serta pemisahan rute statis dari rute Laravel. |
| Integrasi frontend–backend | Buktikan satu alur representatif dari UI ke Laravel dengan kontrak request dan response, sesi, CSRF, otorisasi, dan penanganan error. Catat dependensi pada kontrak identitas Doran dan bedakan bukti adapter development dari bukti provider resmi. |
| Hosting dan operasi | Verifikasi batas document root, versi dan ekstensi runtime, database, routing, cookie dan origin, kebutuhan worker atau scheduler, serta penyimpanan pada lingkungan target. Catat kebutuhan yang belum dapat dipenuhi atau belum dapat diuji. |
| Pipeline rilis terpadu | Tunjukkan cara memilih revisi sumber, merakit artefak production, memverifikasi isinya, dan memulihkan versi sebelumnya. Periksa batas deployment-only pada tree `production` dan artefak dengan mengecualikan dokumentasi proyek, konfigurasi AI agent, skills, MCP, serta GitHub Actions workflows. |
| Portabilitas lingkungan dan agent | Tentukan lingkungan yang didukung. Buktikan bahwa skills ditemukan dari repository yang tepat dan konfigurasi MCP yang diperlukan dapat direproduksi tanpa menyalin kredensial atau bergantung pada path mesin tertentu. |

Project Owner menutup review Fase 03 pada 14 Desember 2026. Konsolidasi pengetahuan dan pencatatan gap berjalan pada Fase 04. Setiap blocker teknis atau bisnis tetap mengikuti lingkup, penanggung jawab, dan syarat penutupannya sebelum pekerjaan yang bergantung padanya dimulai. [Blocker dan dampaknya](ARCHITECTURE_BASELINE.md#5-blocker-development-integrasi-dan-produksi)

## Prioritas

| Prioritas | Arti |
|---|---|
| **P0 — Essential** | Syarat agar arsitektur, alur inti, atau gerbang fase dapat diterima. Dahulukan bukti kelayakan dan hambatan yang memblokir pekerjaan berikutnya. |
| **P1 — Operational** | Kemampuan untuk menjalankan, merawat, dan merilis sistem secara andal setelah fondasi P0 terpenuhi. |
| **P2 — Optimization** | Penyempurnaan performa, ergonomi, atau efisiensi setelah operasi dasar terbukti. |
