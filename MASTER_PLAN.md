# Creative Universe Master Plan v1.0

**Status baseline** · Resmi

**Fase terakhir diselesaikan** · 06 — Environment & Agent Portability · Diterima bersyarat dengan keterbatasan terdokumentasi

Master Plan ini menetapkan arah pengembangan Creative Universe, tanggung jawab empat repository permanen, dan bukti yang diperlukan untuk menutup setiap fase. Komitmen arsitektur di bawah sudah disepakati. Implementasi dan kesiapan operasionalnya dinilai melalui verifikasi pada fase terkait.

## Fase pengembangan

Fase di bawah melacak penerimaan proyek dan tata kelola. Urutan pekerjaan fitur dan QA mengikuti [Roadmap produk](list/ROADMAP.md).

| Fase | Status | Hasil atau kriteria selesai |
|---|---|---|
| 01 — Workspace Initialization | Completed | Keempat repository organisasi dan sumber legacy tersedia di workspace. Struktur, remote, branch, dan status Git telah diperiksa. |
| 02 — Knowledge Discovery & Audit | Completed | Inventaris, evolusi proyek, kondisi implementasi, konflik, knowledge gaps, dan keputusan terbuka tercatat dalam [Knowledge Discovery & Audit](KNOWLEDGE_AUDIT.md). |
| 03 — Architecture & Feasibility | Completed | Pada 14 Desember 2026, Project Owner menyetujui [Architecture Baseline v1.0](ARCHITECTURE_BASELINE.md) serta penanganan dan pembagian lingkup seluruh blocker. Rilis produksi masih no-go. |
| 04 — Knowledge Consolidation | Completed | Pada 14 Desember 2026 Project Owner menerima cakupan 04.1–04.5 yang telah divalidasi. Seluruh keputusan terbuka dan batas akses tetap mengikuti syaratnya. [Penerimaan Fase 04](knowledge/penerimaan-fase-04.md) · [Open Decisions](OPEN_DECISIONS.md) |
| 05 — Governance & Living Documentation | Completed | Project Owner menerima hasil Fase 05 pada 14 Desember 2026. Instruksi pada tiga repo, Definition of Done, workflow lintas repo, lima skenario dan cross-validation telah divalidasi. [Penerimaan Fase 05](knowledge/penerimaan-fase-05.md) |
| 06 — Environment & Agent Portability | Completed | Project Owner menerima Fase 06 secara bersyarat pada 14 Desember 2026 berdasarkan bukti Windows dan Codex Cloud Linux. Development aplikasi dapat dilanjutkan dengan environment yang tervalidasi. Verifikasi Cloud yang terbuka dilacak sebagai tindak lanjut operasional. [Penerimaan Fase 06](feasibility/CLOUD_ENVIRONMENT.md#penerimaan-project-owner) |
| 07 — Quality & Release Engineering | Planned | Satu pipeline rilis terpadu memvalidasi input, merakit artefak production, dan membuktikan alur deployment serta pemulihan dengan otomasi deterministik. |
| 08 — Validation & Legacy Decommissioning | Planned | Hasil migrasi dan keterlacakan sumber divalidasi. Repository legacy diarsipkan setelah validasi selesai dan pengarsipan disetujui. |

## Komitmen arsitektur yang disepakati

| Area | Keputusan |
|---|---|
| Repository permanen | `docs` adalah centralized knowledge base dan second brain untuk pengetahuan lintas repository. `frontend` memiliki aplikasi Next.js dan dokumentasi teknis frontend. `backend` memiliki aplikasi Laravel, API, serta dokumentasi teknis backend. cPanel mengambil hasil build dari `backend-release` untuk staging dan `production` untuk produksi. Lihat [jalur staging dan produksi](ARCHITECTURE_BASELINE.md#jalur-staging-dan-produksi). |
| Pengetahuan dan dokumentasi | Pusatkan visi, keputusan, konteks lintas sistem, dan rujukan di `docs`. Simpan dokumentasi teknis dekat dengan kode yang dimilikinya dan tautkan dari pusat ketika relevan. Rawat dokumentasi sebagai living documentation. Definition of Done mewajibkan pemeriksaan dampak dokumentasi dan pembaruan rujukan atau dokumen yang terdampak. |
| Kompleksitas dan portabilitas | Utamakan kemampuan native platform atau framework, pilih kompleksitas minimum, dan pertahankan portabilitas agent. Tempatkan skills pada tingkat repository yang memilikinya. Konfigurasi MCP harus dapat direproduksi pada lingkungan yang didukung. |
| Pengembangan dan produksi | Kembangkan frontend dan backend secara terpisah. Satukan keduanya pada rilis production dengan Laravel sebagai struktur aplikasi dan hasil Next.js static export di `public/`. |
| Batas repository production | `production` bersifat deployment-only. Dokumentasi, konfigurasi AI agent (termasuk skills dan MCP), serta GitHub Actions workflows berada di luar repository `production`. |
| Rilis dan otomasi | Gunakan satu pipeline GitHub Actions khusus produksi di luar repository `production` untuk merakit dan merilis frontend serta backend dari revisi sumber yang dapat ditelusuri. Dahulukan otomasi deterministik untuk langkah yang dapat ditentukan dan diulang. |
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

## Fase 05 — Governance & Living Documentation

- `docs`, `frontend`, dan `backend` memiliki `AGENTS.md` di root. Agent dapat memperoleh aturan, pemilik, dokumen, source, dan tes yang relevan dari checkout repo yang tersedia.
- Definition of Done mensyaratkan validasi, penilaian dampak dokumentasi, dan pembaruan sumber yang terdampak. Workflow menjangkau fitur, komponen, API, database, kebutuhan bisnis, dan keputusan arsitektur.
- Review mengikuti tanggung jawab aktual. Perubahan lintas repo membawa pasangan revisi, urutan integrasi, dan bukti yang dapat dilanjutkan dari Git atau PR.
- Simulasi mencakup perubahan komponen, fitur baru, perubahan API, perubahan keputusan bisnis, dan onboarding agent baru. Cross-validation akhir memeriksa konsistensi, efisiensi konteks, portabilitas discovery, dan beban pemeliharaan.

Hasil eksekusi, bukti setiap skenario serta pekerjaan yang mengikuti fase pemilik dicatat dalam [Penerimaan Fase 05](knowledge/penerimaan-fase-05.md). Panduan yang dipakai untuk perubahan berikutnya tersedia di [Governance & Living Documentation](GOVERNANCE.md).

## Fase 06 — Environment & Agent Portability

- Frontend memiliki baseline Node/npm, instalasi dari lockfile dan panduan preview. Backend memiliki baseline PHP/Composer, profil SQLite per checkout dan langkah recovery yang mempertahankan state lokal.
- Discovery `spectrum-audit` dari root frontend terbukti melalui Codex CLI di Linux dan Windows. Server Adobe mengembalikan halaman `Button` lewat stdio dengan binding proxy dari Cloud. Katalog native task yang mulai dari `/workspace` belum memunculkan skill Adobe atau MCP proyek. Jalur yang tersedia mencakup baca skill dari checkout, lookup stdio, serta dokumentasi resmi Adobe dan tipe dari paket terkunci. [Bukti dan fallback](feasibility/CLOUD_ENVIRONMENT.md#pemeriksaan-akhir-fase-06)
- Verifikasi operasional masih terbuka untuk discovery native Cloud atas skill dan MCP, aktivasi runtime otomatis, Private HTTP Preview dari perangkat pemilik, privasi environment, dan resume task Cloud pertama. Development aplikasi dapat memakai aktivasi eksplisit, lookup stdio atau referensi Adobe, serta preview loopback sesuai bukti yang tersedia. [Checklist pilot Codex Cloud](feasibility/CLOUD_ENVIRONMENT.md#checklist-pilot-codex-cloud)

## Prioritas

| Prioritas | Arti |
|---|---|
| **P0 — Essential** | Syarat agar arsitektur, alur inti, atau gerbang fase dapat diterima. Dahulukan bukti kelayakan dan hambatan yang memblokir pekerjaan berikutnya. |
| **P1 — Operational** | Kemampuan untuk menjalankan, merawat, dan merilis sistem secara andal setelah fondasi P0 terpenuhi. |
| **P2 — Optimization** | Penyempurnaan performa, ergonomi, atau efisiensi setelah operasi dasar terbukti. |
