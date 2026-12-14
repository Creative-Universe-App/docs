# Creative Universe Master Plan v1.0

**Status baseline** · Resmi

**Fase berikutnya** · 03 — Architecture & Feasibility

Master Plan ini menetapkan arah pengembangan Creative Universe, tanggung jawab empat repository permanen, dan bukti yang diperlukan untuk menutup setiap fase. Komitmen arsitektur di bawah sudah disepakati. Implementasi dan kesiapan operasionalnya dinilai melalui verifikasi pada fase terkait.

## Fase pengembangan

| Fase | Status | Hasil atau kriteria selesai |
|---|---|---|
| 01 — Workspace Initialization | Completed | Keempat repository organisasi dan sumber legacy tersedia di workspace. Struktur, remote, branch, dan status Git telah diperiksa. |
| 02 — Knowledge Discovery & Audit | Completed | Inventaris, evolusi proyek, kondisi implementasi, konflik, knowledge gaps, dan keputusan terbuka tercatat dalam [Knowledge Discovery & Audit](KNOWLEDGE_AUDIT.md). |
| 03 — Architecture & Feasibility | Next | Bukti kelayakan mendukung batas antarrepositori, static export dalam Laravel, kontrak frontend–backend, dan model rilis terpadu. Hambatan serta keputusan terbuka tercatat dengan dampak dan syarat penyelesaiannya. |
| 04 — Knowledge Consolidation | Planned | Pengetahuan yang disetujui memiliki rujukan yang dapat ditelusuri. Konflik yang belum diputuskan tetap terlihat bersama sumber dan konteksnya. |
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
| Batas repository production | `production` bersifat deployment-only. Dokumentasi proyek dan konfigurasi AI agent berada di repository pemiliknya. Batas ini mencakup skills dan konfigurasi MCP. |
| Rilis dan otomasi | Gunakan satu pipeline rilis terpadu untuk merakit dan merilis frontend serta backend dari revisi sumber yang dapat ditelusuri. Dahulukan otomasi deterministik untuk langkah yang dapat ditentukan dan diulang. |
| Legacy | Pertahankan sumber legacy sebagai referensi baca saja sampai hasil migrasi tervalidasi. Arsipkan setelah validasi dan persetujuan. |

## Fase 03 — Architecture & Feasibility

[Knowledge Discovery & Audit](KNOWLEDGE_AUDIT.md) menetapkan baseline bukti fase ini. Pada snapshot audit, frontend masih berupa prototipe, backend memiliki bukti penerimaan development lokal, dan static export, integrasi lintas repository, serta deployment target belum diverifikasi.

| Area validasi | Bukti yang diperlukan |
|---|---|
| Static export dalam Laravel | Build Next.js yang menghasilkan artefak statis, termasuk rute dinamis yang perlu tersedia saat build. Buktikan pemuatan aset, tautan langsung, dan perilaku halaman error dari `public/` serta pemisahan rute statis dari rute Laravel. |
| Integrasi frontend–backend | Buktikan satu alur representatif dari UI ke Laravel dengan kontrak request dan response, sesi, CSRF, otorisasi, dan penanganan error. Catat dependensi pada kontrak identitas Doran dan bedakan bukti adapter development dari bukti provider resmi. |
| Hosting dan operasi | Verifikasi batas document root, versi dan ekstensi runtime, database, routing, cookie dan origin, kebutuhan worker atau scheduler, serta penyimpanan pada lingkungan target. Catat kebutuhan yang belum dapat dipenuhi atau belum dapat diuji. |
| Pipeline rilis terpadu | Tunjukkan cara memilih revisi sumber, merakit artefak production, memverifikasi isinya, dan memulihkan versi sebelumnya. Periksa bahwa artefak deployment tidak membawa dokumentasi proyek, skills, atau konfigurasi AI agent dan MCP. |
| Portabilitas lingkungan dan agent | Tentukan lingkungan yang didukung. Buktikan bahwa skills ditemukan dari repository yang tepat dan konfigurasi MCP yang diperlukan dapat direproduksi tanpa menyalin kredensial atau bergantung pada path mesin tertentu. |

Catat hasil tiap area sebagai **terbukti**, **gagal**, atau **belum terverifikasi**, disertai bukti dan tindakan lanjutan. Jika bukti bertentangan dengan komitmen yang disepakati, catat hambatan dan ajukan keputusan untuk review. Fase 03 selesai setelah hasil kelayakan terdokumentasi dan hambatan P0 diselesaikan atau memiliki keputusan eksplisit sebelum pekerjaan yang bergantung padanya dimulai.

## Prioritas

| Prioritas | Arti |
|---|---|
| **P0 — Essential** | Syarat agar arsitektur, alur inti, atau gerbang fase dapat diterima. Dahulukan bukti kelayakan dan hambatan yang memblokir pekerjaan berikutnya. |
| **P1 — Operational** | Kemampuan untuk menjalankan, merawat, dan merilis sistem secara andal setelah fondasi P0 terpenuhi. |
| **P2 — Optimization** | Penyempurnaan performa, ergonomi, atau efisiensi setelah operasi dasar terbukti. |
