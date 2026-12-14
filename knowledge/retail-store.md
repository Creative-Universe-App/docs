# Retail Store · Cabang, pembukaan, dan KV

[Knowledge Base](../README.md) · [Open Decisions](../OPEN_DECISIONS.md#keputusan-modul)

**Usulan · RTL-01–04.** Cabang beridentitas stabil dapat terkait dengan beberapa pembukaan dan tugas KV. Alur mengaitkan vendor, pelaksana, CC, keputusan atas versi desain dan waktu pengiriman. Timeline pembukaan dan deadline KV mempunyai histori masing-masing. Pemilik proses/data Retail menetapkan kode master, otoritas pencatatan ACC eksternal, audiens event, periode pembanding dan ambang performa. [PRD terpin][prd] · [Blueprint Retail][blueprint] · [KD-16](../OPEN_DECISIONS.md#keputusan-modul)

| Jejak | Bukti implementasi pada snapshot |
|---|---|
| Cabang dan vendor → pembukaan → timeline Branding | Portal development menyediakan katalog, histori cabang dan timeline. Fixture menguji penggunaan ulang kecocokan cabang persis dan akses Branding yang terbatas pada progres terkait. [Route Portal][portal] · [Skema katalog][catalog] · [Skema pembukaan][opening] · [Tes Retail][test] |
| Tugas KV → ACC eksternal dicatat → pengiriman atau batal | Route development memisahkan peserta, file, status dan deadline. Fixture memeriksa akses baca CC dan pencabutan akses file, serta perekaman keputusan versi yang berlaku dan waktu kirim aktual. [Route Portal][portal] · [Skema tugas][task] · [Tes Retail][test] |
| Jadwal berubah → laporan performa | Fixture menguji perubahan jadwal opening yang mempertahankan deadline KV dan pemisahan status batal dari hitungan ketepatan. Grant laporan diperiksa terpisah dari Branding. [Route fixture][fixture] · [Tes Retail][test] |

**Penerimaan.** Tes fixture memberi contoh penolakan akses dan histori dengan data sintetis. Pembaca UI perlu kontrak development atau rilis yang ditinjau backend dan pemilik proses. Pemetaan data lama membutuhkan keputusan pemilik sebelum menyamakan identitas cabang atau membawa histori. [KD-08](../OPEN_DECISIONS.md#kd-08--data-legacy) · [Kriteria pilot](arah-produk-dan-pilot.md#jejak-penerimaan)

[prd]: https://github.com/anjskurniawan/project-notes/blob/011b0c728b13b98bea858f3bf149eafaf258fc7b/Creative%20Universe/PRD%20Creative%20Universe.md#retail-store
[blueprint]: https://github.com/anjskurniawan/project-notes/tree/45a4c75e7d2504975b339b231a325783196f50b0/Creative%20Universe/Retail%20Store
[portal]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/web.php#L390-L432
[fixture]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/routes/retail.php
[catalog]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_094000_create_portal_retail_catalogs.php
[opening]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_094100_create_portal_retail_openings.php
[task]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/database/migrations/2026_12_06_094200_create_retail_kv_tasks.php
[test]: https://github.com/Creative-Universe-App/backend/blob/138ab9eb030a872b414cf22fce128c2196834b97/tests/Feature/FixtureRetailTest.php
