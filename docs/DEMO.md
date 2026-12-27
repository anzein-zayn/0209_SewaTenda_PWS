# Naskah Demo & Q&A Wawancara — API SewaTenda (PWS)

Panduan presentasi 15–30 menit untuk project akhir Pengembangan Web Service.
Semua langkah memakai Swagger UI production agar tidak bergantung pada
Postman: **https://0209-api-pws.vercel.app/api-docs**

> Kredensial demo: login sebagai admin seed (`admin@sewatenda.id`).
> Password-nya ada pada baris `SEED_ADMIN_PASSWORD` di file `.env` lokal —
> jangan ditampilkan/dibagikan ke siapa pun, dan jangan pernah commit `.env`.

## Alur demo (sekitar 10–12 menit)

### 1. Pembukaan — health & dokumentasi (±1 menit)

1. Buka `GET /v1/health` di Swagger → **Execute** → tunjukkan `200 {"success":true,"data":{"status":"ok"}}` (endpoint publik, tanpa token).
2. Sebutkan struktur: 38 operasi OpenAPI, server `/v1`, skema keamanan Bearer JWT.
3. Klik **Authorize** → masukkan access token (langkah 2) untuk membuka endpoint terproteksi.

### 2. Login admin (±1 menit)

1. `POST /auth/login` dengan akun admin seed → **Execute**.
2. Salin `access_token` dari respons; klik **Authorize**, tempel tokennya (tanpa awalan `Bearer `), **Authorize → Close**.
3. `GET /auth/me` → tunjukkan `role: "admin"`.

### 3. Katalog: kategori & unit alat (±2 menit)

1. `GET /kategori` → tunjukkan 5 kategori seed beserta `jumlah_unit`.
2. `GET /unit-alat?q=Tenda` → tunjukkan search bekerja; buka satu detail unit (ada `gambar_url`).
3. `PATCH /unit-alat/{id}/stok` dengan `{"delta": 1}` → stok naik 1 (operasional; staf pun boleh).
4. (Opsional, bila ada gambar demo) `POST /unit-alat` sebagai `multipart/form-data` dengan file `gambar` PNG → tunjukkan `gambar_url` berasal dari Supabase Storage.

### 4. Transaksi sewa (±3 menit) — inti demo

1. `POST /pelanggan` — buat pelanggan demo baru (nama + nomor telepon).
2. Catat `stok` satu unit dari langkah 3.
3. `POST /transaksi` — `jumlah: 1`, `tanggal_sewa` hari ini, `tanggal_rencana_kembali` +2 hari.
   Tunjukkan: `total_biaya` terhitung server (`harga × jumlah × hari_sewa`, hari_sewa inklusif), `kode` seperti `TRX-000123`, status `disewa`.
4. `GET /unit-alat/{id}` lagi → stok berkurang 1. **Poin yang ditekankan:** stok tidak disentuh client; server yang mengalokasikan dalam satu transaksi database.

### 5. Pengembalian dan denda (±2 menit)

1. `POST /pengembalian` dengan `tanggal_aktual` **melewati** tanggal rencana (mis. +4 hari dari tanggal sewa) → tunjukkan `terlambat_hari` dan `denda` terhitung server (`hari × harga × 20%`).
2. `GET /unit-alat/{id}` → stok kembali.
3. `PATCH /pengembalian/{id}/denda` → `{"status_denda":"lunas"}`.
4. `GET /transaksi/{id}/struk` → unduh/buka PDF struk.

### 6. Dashboard & laporan (±1 menit)

1. `GET /dashboard/summary` → tunjukkan total unit, transaksi aktif, terlambat, total denda bulan ini.
2. `GET /laporan/transaksi?format=json` → meta `{jenis, total}`.
3. Sebutkan format `pdf` dan `xlsx` (CSV) tersedia dari parameter yang sama.

### 7. Keamanan: role & token (±2 menit)

1. `POST /auth/register` akun baru (password ≥ 8) → akun itu **staf**, bukan admin meski body berisi role.
2. Login akun staf → Authorize dengan token staf.
3. `DELETE /v1/kategori/{id}` sebagai staf → **403 Tidak memiliki hak akses** (tahap ini khusus admin).
4. `POST /auth/refresh` dengan refresh token staf → pasangan token baru; coba pakai refresh lama → **401** (rotasi).
5. `POST /auth/logout` → `GET /auth/me` dengan token lama → **401 Token telah dicabut (logout)**.

### 8. Penutup (±1 menit)

1. Tunjukkan GitHub: 30+ commit bertahap, README, `docs/` (SRS, ERD, Use Case, Demo ini).
2. Tunjukkan arsitektur satu slide: Vercel (Express) → Supabase PostgreSQL (Singapore) + Storage; push ke `main` = deploy otomatis.
3. Picu satu perubahan kecil bila ada waktu (mis. edit README lalu push) untuk membuktikan auto-deploy.

Durasi total ±15 menit, menyisakan ruang tanya-jawab.

---

## Q&A wawancara teknis (jawaban singkat)

**Arsitektur & kode**

1. *Bagaimana struktur backend Anda?* — Routes (per resource) → Middleware (CORS, auth JWT berbasis DB, role guard) → Controller → Service (stok, storage) → Model Sequelize. Pemisahan ini mengikuti pola Model–Controller–Routes dari praktikum agar tiap tanggung jawab terisolasi dan mudah diuji.
2. *Kenapa stok tidak diatur trigger database seperti versi lama?* — Di PostgreSQL/Sequelize alokasi dihitung dari status transaksi (`dikembalikan` = alokasi 0, selain itu = `jumlah`) dan semua perubahan berjalan dalam satu `sequelize.transaction`. Atomik, mudah ditelusuri, dan tidak bergantung trigger yang sulit greppable di migration.
3. *Bagaimana mencegah stok minus/race condition?* — Pada pembuatan transaksi stok dicek lalu di-decrement dalam transaksi yang sama; pada PostgreSQL unit dikunci `FOR UPDATE` dalam transaksi. Uji integrasi membuktikan skenario stok kurang → 409 dan realokasi antar-unit konsisten.
4. *Framework/ORM/base path?* — Express 5, Sequelize 6, PostgreSQL 8 (driver `pg`), awalan `/v1` dipertahankan dari API sebelumnya.

**Keamanan**

5. *Bagaimana autentikasi bekerja?* — Register (password `bcrypt` cost 10, minimal 8 karakter) → login menerbitkan access token JWT 15 menit + refresh token 7 hari. Refresh token disimpan sebagai **hash SHA-256**, dirotasi setiap dipakai, dan dapat dicabut; logout juga menonaktifkan sesi (`aktif=0`) sehingga access token langsung tidak berlaku meski belum kedaluwarsa.
6. *Kenapa register publik tidak bisa menjadi admin?* — Role dari body sengaja diabaikan; akun publik selalu staf. Admin hanya dari seed. Ini mencegah eskalasi hak akses lewat endpoint publik (kelemahan versi awal diperbaiki).
7. *Bagaimana authorization role diterapkan?* — Middleware `requireRole` per route sesuai matriks: staf boleh operasional (transaksi, pengembalian, stok, status, laporan) tetapi tidak boleh DELETE dan tidak boleh membuat/mengubah master kategori & unit. Pelanggaran → 403.
8. *Di mana secret disimpan?* — Hanya di environment variable (`.env` lokal yang di-gitignore / dashboard Vercel). Connection string, JWT secret, dan service role key tidak pernah masuk repository; script pengecekan hanya mencetak nama variabel dan status.
9. *Kenapa error 500 generik?* — Pesan internal (`error.message`) tidak dibocorkan ke client; detail hanya di log server. Error yang terpetakan (duplikat 409, validasi 422, FK 409) tetap informatif.

**Bisnis: transaksi, denda, status**

10. *Bagaimana total biaya dihitung?* — Server menghitung `harga_per_hari × jumlah × hari_sewa`, `hari_sewa = selisih tanggal + 1` (inklusif, minimal 1). Client tidak mengirim total.
11. *Bagaimana denda dihitung?* — `terlambat_hari × harga_per_hari × 20%` (`TARIF_DENDA` dari env), dihitung server saat pengembalian dicatat dan dihitung ulang saat pengembalian diubah. Rumus ini mengikuti implementasi bisnis yang ada; faktor `jumlah` tidak ikut mengalikan — keputusan ini terdokumentasi eksplisit di SRS/README agar konsisten.
12. *Bagaimana status terlambat ditentukan?* — Status efektif: transaksi `disewa` yang melewati tanggal rencana kembali dan belum ada pengembalian otomatis menjadi `terlambat` (disimpan) saat dibaca.
13. *Kenapa pengembalian yang dendanya belum lunas tidak bisa dihapus?* — Agar kewajiban denda tidak hilang diam-diam; setelah lunas, penghapusan mengembalikan transaksi ke `disewa` dan menahan stok lagi (stok harus mencukupi).

**Data & deployment**

14. *Bagaimana relasi datanya?* — Kategori 1–banyak unit; pelanggan & unit 1–banyak transaksi; transaksi 1–maksimal-1 pengembalian (`id_transaksi` unik); user 1–banyak refresh token (cascade). FK `RESTRICT` mencegah hapus diam-diam. Lihat ERD.
15. *Kenapa PostgreSQL di Supabase region Singapore, dan bagaimana koneksi dari Vercel?* — Pooler *session* Supabase (`POSTGRES_URL`) dipakai dari serverless; migrasi dijalankan sekali via sequelize-cli, hasilnya adalah 7 tabel + tipe enum. Region Singapore dipilih agar dekat dengan pengguna di Indonesia.
16. *Bug deployment apa yang pernah ditemui?* — Dua: (a) password pada connection string yang mengandung karakter khusus berubah bentuk bila URI di-reserialisasi lewat `new URL().toString()`, diperbaiki dengan mengambil field eksplisit + `decodeURIComponent` pada password; (b) `vercel.json` berisi rewrite ke `/index.js` mengganti path asli menjadi `/index.js` sehingga semua route 404 — diperbaiki dengan mengandalkan preset Express Vercel yang meneruskan path asli.
17. *Bagaimana upload gambar bekerja di serverless?* — File diterima Multer di memori (bukan disk, karena filesystem serverless ephemeral), lalu diunggah ke Supabase Storage; hanya URL publiknya yang disimpan di `gambar_url`. Bucket dibuat sekali via script `storage:init` memakai service role key yang hanya ada di server.
18. *Bagaimana pengujian dilakukan?* — Suite integrasi `node:test` (19 skenario, database sqlite in-memory untuk kecepatan) mencakup kontrak, auth/role, CRUDS, stok, denda, laporan, PDF, upload (400/503), dan logout; ditambah verifikasi live ke Supabase dan production (health, login, upload, transaksi, logout).
19. *Apa batasan/keterbatasan saat ini?* — Free tier Supabase dapat pause saat idle; belum ada rate limiting/CORS allowlist spesifik (saat ini `*`); pencarian memakai LIKE (bukan full-text); belum ada paginasi kursor. Semua itu pengembangan lanjutan, bukan syarat project.
20. *Apa yang akan dikembangkan selanjutnya?* — Reset password mandiri, notifikasi keterlambatan, laporan terjadwal, dan pindah pencarian ke full-text index bila data besar.

## Checklist sebelum presentasi

- [ ] Login admin seed berhasil di Swagger production; token tersimpan (Authorize).
- [ ] Siapkan satu pelanggan & unit demo yang akan dipakai (atau buat baru saat demo).
- [ ] Siapkan file PNG kecil untuk demo upload gambar.
- [ ] Buka tab: Swagger UI, GitHub repo, dashboard Vercel (deployments), Supabase (opsional).
- [ ] Uji alur penuh sekali (langkah 2–6) dalam waktu ±12 menit dengan stopwatch.
- [ ] Hadir 15 menit sebelum jadwal; pastikan laptop terhubung internet stabil.
