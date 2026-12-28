# 0209_SewaTenda_PWS — API SewaTenda (Web Service)

**REST API backend aplikasi penyewaan perlengkapan pendakian SewaTenda**, dibangun dengan
Node.js + Express + PostgreSQL + Sequelize sebagai project akhir Pengembangan Web Service.
Versi ini adalah migrasi dari `0209_API_SewaTenda` (PHP native + MySQL) dengan **kontrak
`/v1` yang dipertahankan persis**. API ini berdiri sendiri sebagai project akhir mata
kuliah Pengembangan Web Service — bukan bagian dari integrasi aplikasi lain.

Sorotan pemenuhan syarat final project (PPT Semester Review & Final Project):

- Autentikasi register, login, JWT access token berumur pendek, dan refresh token
  (tersimpan sebagai hash SHA-256 dan dirotasi setiap pemakaian).
- Authorization berbasis role: **admin** akses penuh, **staf** operasional terbatas.
- 5 entitas utama berelasi dengan CRUDS lengkap (+ search `?q=`, filter, pagination).
- Upload gambar unit alat via Multer ke **Supabase Storage**.
- Dokumentasi **Swagger/OpenAPI 3.0.3** (`/api-docs`) dan siap deploy **Vercel + Supabase**.

## Teknologi

| Komponen | Teknologi |
|---|---|
| Runtime & framework | Node.js 18+ dan Express 5 |
| Database & ORM | PostgreSQL (Supabase) dan Sequelize 6 (migrasi via sequelize-cli) |
| Keamanan | JWT (`jsonwebtoken`), `bcrypt` cost 10, middleware autentikasi + role |
| Upload | Multer (memori) → Supabase Storage bucket `unit-alat` (public) |
| Dokumentasi | OpenAPI 3.0.3 hand-written di `docs/openapi.json`, Swagger UI via CDN jsDelivr |
| Deployment | Vercel (Express app) + Supabase PostgreSQL |
| Pengujian | `node:test` integrasi HTTP pada database sqlite in-memory |

## Struktur

```
0209_SewaTenda_PWS/
├── index.js                  # app Express, lazy DB init, ekspor untuk Vercel
├── config/                   # config.js (env per-lingkungan), db.js (authenticate)
├── models/                   # User, RefreshToken, Kategori, UnitAlat,
│                             # Pelanggan, Transaksi, Pengembalian
├── controller/               # auth, kategori, unitAlat, pelanggan,
│                             # transaksi, pengembalian, dashboard, laporan
├── routes/                   # v1.js + auth/kategori/unitAlat/pelanggan/
│                             # transaksi/pengembalian/misc (dengan matriks role)
├── middleware/               # cors, authMiddleware + requireRole,
│                             # uploadMiddleware (Multer), errorHandler
├── services/                 # stokService (pengganti trigger MySQL),
│                             # storageService (Supabase Storage)
├── utils/                    # response (envelope PHP), business (denda/status),
│                             # token (JWT+hash), pdf, query, errors
├── migrations/               # migrasi awal 7 tabel PostgreSQL
├── scripts/                  # seed.js, initStorage.js, checkDb.js
├── docs/                     # openapi.json, swagger.js, ERD.md, USE_CASE.md
├── tests/                    # api.test.js (integrasi end-to-end)
└── .env.example
```

## Model data dan relasi

| Tabel | PK | Relasi |
|---|---|---|
| `users` | `id` | 1–banyak `refresh_tokens`; `role` ∈ {admin, staf}; `aktif` 1/0 |
| `refresh_tokens` | `id` | milik user (cascade); menyimpan `token_hash` SHA-256 |
| `kategori` | `id_kategori` | 1–banyak `unit_alat` |
| `unit_alat` | `id_unit` | milik kategori; punya `gambar_url` (Supabase Storage) |
| `pelanggan` | `id_pelanggan` | 1–banyak `transaksi` |
| `transaksi` | `id_transaksi` | `pelanggan_id` + `unit_id`; status disewa/dikembalikan/terlambat |
| `pengembalian` | `id_pengembalian` | satu per transaksi (`id_transaksi` UNIQUE) |

Diagram lengkap: [`docs/ERD.md`](docs/ERD.md) dan [`docs/USE_CASE.md`](docs/USE_CASE.md)
(sumber untuk diunggah ke G-Docs saat pengumpulan).

### Aturan bisnis

- **Stok otomatis (pengganti trigger MySQL):** transaksi berstatus selain
  `dikembalikan` menahan stok sebesar `jumlah`. Buat transaksi mengurangi stok;
  pengembalian mengembalikannya; ubah transaksi/ganti status mengalokasikan ulang —
  semua dalam satu transaksi database.
- **Total biaya** dihitung server: `harga_per_hari × jumlah × hari_sewa`,
  dengan `hari_sewa = selisih tanggal + 1` (minimal 1), sama seperti PHP.
- **Denda** mengikuti implementasi PHP saat ini: `hari_terlambat × harga_per_hari × 20%`.
  Perhatian: rumus PHP **tidak** mengalikan `jumlah` unit (narasi README lama menulis
  sebaliknya); paritas perilaku dipertahankan agar tidak mengubah hasil lama.
- **Status efektif:** transaksi `disewa` yang melewati `tanggal_kembali_rencana`
  tanpa pengembalian otomatis menjadi `terlambat` (disimpan) saat dibaca.
- **Guard hapus (409):** kategori yang masih punya unit, unit/pelanggan yang masih
  punya transaksi, transaksi yang sudah ada pengembaliannya, dan pengembalian dengan
  denda > 0 yang belum lunas tidak dapat dihapus. Hapus berhasil membalas **204**.
- **Laporan:** `format=xlsx` menghasilkan **CSV** (Content-Type `text/csv`,
  `laporan-<jenis>.csv`) — kompatibilitas perilaku versi PHP, bukan file Excel biner.

## Role dan hak akses

Semua endpoint `/v1` selain `health`, `register`, `login`, dan `refresh` butuh
`Authorization: Bearer <access_token>`.

| Aksi | Admin | Staf |
|---|---|---|
| Lihat semua data, search, dashboard, laporan, struk | ✔ | ✔ |
| Buat/ubah/hapus kategori dan unit alat (termasuk upload gambar) | ✔ | ✖ (403) |
| Buat/ubah pelanggan, transaksi, pengembalian | ✔ | ✔ |
| PATCH stok, status transaksi, status denda | ✔ | ✔ |
| Hapus semua jenis data (DELETE) | ✔ | ✖ (403) |

Perubahan keamanan dari versi PHP: `register` publik **selalu** membuat akun `staf`
(role dari body diabaikan; versi PHP lama memaksa semua pendaftar menjadi admin).
Akun `admin` hanya berasal dari seed. Selain itu role sekarang benar-benar ditegakkan
middleware (403), access token berumur pendek, dan refresh token di-hash + dirotasi.

## Endpoint

Base URL lokal: `http://localhost:3000/v1`. Envelope sukses
`{success, data, meta?}`, gagal `{success:false, message, errors?}`.

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/health` | Pemeriksaan server (tanpa token) |
| POST | `/auth/register` | Registrasi akun staf |
| POST | `/auth/login` | Login → access + refresh token |
| POST | `/auth/refresh` | Rotasi refresh token → pasangan baru |
| POST | `/auth/logout` | Cabut token & nonaktifkan sesi |
| GET | `/auth/me` | Data pengguna aktif |
| GET/POST | `/kategori` | List (`?q=`) / tambah (admin) |
| GET/PUT/DELETE | `/kategori/{id}` | Detail / ubah / hapus (admin) |
| GET/POST | `/unit-alat` | List (`?q=`, `?kategori_id=`, `?kondisi=`) / tambah (admin, multipart opsional) |
| GET/PUT/DELETE | `/unit-alat/{id}` | Detail / ubah / hapus (admin) |
| PATCH | `/unit-alat/{id}/stok` | Sesuaikan stok (`delta` atau `stok`) |
| GET/POST | `/pelanggan` | List (`?q=`) / tambah |
| GET/PUT/DELETE | `/pelanggan/{id}` | Detail / ubah / hapus (admin) |
| GET | `/pelanggan/{id}/transaksi` | Riwayat transaksi pelanggan |
| GET/POST | `/transaksi` | List (`?q=`, `?status=`, `?from=&to=`) / buat |
| GET/PUT/DELETE | `/transaksi/{id}` | Detail / ubah (stok realokasi) / hapus (admin) |
| PATCH | `/transaksi/{id}/status` | Ubah status (stok menyesuaikan) |
| GET | `/transaksi/{id}/struk` | Struk PDF |
| GET/POST | `/pengembalian` | List (`?q=`, `?status_denda=`, `?from=&to=`) / catat (denda otomatis) |
| GET/PUT/DELETE | `/pengembalian/{id}` | Detail / ubah (denda dihitung ulang) / hapus (admin) |
| PATCH | `/pengembalian/{id}/denda` | Tandai denda lunas / belum dibayar |
| GET | `/dashboard/summary` | Ringkasan statistik |
| GET | `/laporan/{transaksi\|pengembalian}` | Rekap `?format=json\|pdf\|xlsx&from=&to=` |

Total 38 operasi terdokumentasi di `docs/openapi.json` dan teruji terhadap router.

## Menjalankan di lokal

Prasyarat: Node.js 18+ terpasang. Database bisa (a) sqlite khusus pengembangan cepat
pada variabel `DB_DIALECT=sqlite`, atau (b) **PostgreSQL Supabase** (disarankan).

```powershell
Copy-Item .env.example .env     # lalu isi nilainya sendiri, jangan di-commit
npm install
```

Isi `.env` minimal:

- `POSTGRES_URL` — connection string Supabase (Connect → Session pooler/URI), **atau**
  `DB_DIALECT=sqlite` untuk jalan cepat tanpa PostgreSQL.
- `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` — secret acak kuat yang berbeda.
- `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_BUCKET=unit-alat` — untuk upload.
- `SEED_ADMIN_PASSWORD` — password admin awal untuk seed.

```powershell
npm run db:migrate              # PostgreSQL/Supabase (lewati untuk sqlite: pakai npm test,
                                # atau sinkronkan schema lewat script bila perlu)
npm run db:seed                 # admin (dari env) + 5 kategori + 6 unit contoh
npm run storage:init            # buat bucket `unit-alat` public bila belum ada
npm run dev                     # atau: npm start
```

Buka `http://localhost:3000/v1/health`, dokumentasi di
`http://localhost:3000/api-docs`, JSON di `http://localhost:3000/openapi.json`.

Contoh login (PowerShell, ganti password dengan `SEED_ADMIN_PASSWORD` Anda):

```powershell
$body = @{ email='admin@sewatenda.id'; password='<password-admin-anda>' } | ConvertTo-Json
Invoke-RestMethod 'http://localhost:3000/v1/auth/login' -Method Post -Body $body -ContentType 'application/json'
```

## Pengujian melalui Swagger UI

1. `POST /auth/register` — isi nama, email, password (minimal 8 karakter) → role staf.
2. `POST /auth/login` dengan akun admin seed atau akun staf, salin `access_token`.
3. Klik **Authorize**, masukkan token saja (tanpa awalan `Bearer `), klik **Authorize**.
4. Coba endpoint terproteksi. Endpoint khusus admin akan membalas **403** untuk staf.

## Pengujian otomatis

```powershell
npm test
```

Suite integrasi HTTP (`node:test`, sqlite in-memory) mencakup 19 skenario: health &
kesesuaian OpenAPI, validasi register, hash & rotasi refresh token, penolakan tanpa/
dengan token invalid, CRUDS + search + pagination, PATCH stok, upload (400 tipe salah,
503 storage belum dikonfigurasi), hitung total & denda, alokasi stok
buat/ubah/ganti-status/hapus transaksi, guard hapus berelasi, dashboard, laporan
JSON/PDF/CSV, struk PDF, 404/405, dan pencabutan token saat logout.
Batas pengujian: database Supabase live, render Swagger UI di browser, dan deployment
Vercel tidak tercakup suite ini — diverifikasi manual setelah kredensial tersedia.

## Deployment Vercel + Supabase

Status live: **https://0209-api-pws.vercel.app** (project Vercel `0209-api-pws`,
terhubung ke repo GitHub di bawah sehingga setiap push ke `main` ter-deploy otomatis).

1. Push repository ini ke GitHub dengan nama **`0209_SewaTenda_PWS`** (commit bertahap).
2. Di Supabase: siapkan project, salin connection string ke `POSTGRES_URL` lokal,
   jalankan `npm run db:migrate`, `npm run db:seed`, dan `npm run storage:init`.
   Bucket `unit-alat` dibuat **public** oleh script; bila gagal, buat manual di
   dashboard Storage dengan nama yang sama dan akses public.
3. Di Vercel: import repository GitHub (preset **Express** terdeteksi otomatis dari
   `package.json`), lalu tambahkan environment variables berikut:
   `POSTGRES_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `JWT_ACCESS_EXPIRES`,
   `JWT_REFRESH_EXPIRES`, `TARIF_DENDA`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`,
   `SUPABASE_BUCKET`. (Variabel `SEED_*` hanya untuk menjalankan seed lokal.)
4. Deploy, lalu verifikasi `https://0209-api-pws.vercel.app/v1/health` dan
   `https://0209-api-pws.vercel.app/api-docs` dari browser tanpa login.

Catatan deployment: sengaja **tidak** memakai `vercel.json` berisi rewrite ke
`/index.js`, karena rewrite semacam itu mengganti path asli request menjadi
`/index.js` di dalam function sehingga semua route `/v1/...` menjadi 404.
Preset Express Vercel meneruskan path asli ke aplikasi (`index.js` mengekspor
`app` dan tidak membuka port saat `VERCEL` terpasang) — pola yang sama dipakai
project contoh yang sudah live.

## Pengumpulan & progres

- Repository GitHub: https://github.com/anzein-zayn/0209_SewaTenda_PWS
- URL Vercel: https://0209-api-pws.vercel.app
- Swagger UI: https://0209-api-pws.vercel.app/api-docs
- ERD (G-Docs): `<isi link — sumber docs/ERD.md>`
- Use Case (G-Docs): `<isi link — sumber docs/USE_CASE.md>`
- SRS: [`docs/SRS.md`](docs/SRS.md) (sumber untuk diunggah ke G-Docs: `<isi link>`)

| Tanggal | Progres |
|---|---|
| 27 Desember 2026 | Scaffold, model & migrasi PostgreSQL, auth JWT + refresh ter-hash, middleware role, CRUDS seluruh entitas, transaksi & stok, pengembalian & denda, dashboard, laporan, struk PDF, upload Supabase Storage, Swagger/OpenAPI, seed, pengujian integrasi, deployment Vercel (live), rename repo, dan draf SRS |
| 28 Desember 2026 | Naskah demo + Q&A wawancara (`docs/DEMO.md`), render diagram ERD/Use Case menjadi PNG (`docs/ERD.png`, `docs/USE_CASE.png`), dan verifikasi akhir production. Link G-Docs ERD/Use Case/SRS diserahkan terpisah saat pengumpulan |
| 29 Desember 2026 | Presentasi/wawancara — tidak ada commit baru |

## Keamanan

- `.env` dan `node_modules/` ada di `.gitignore`; jangan pernah commit credential,
  connection string, atau service role key. Service role key hanya dipakai server.
- Password di-hash `bcrypt`; refresh token hanya disimpan sebagai hash SHA-256;
  logout langsung mencabut akses lewat flag `aktif` dan pencabutan refresh token.
- Error tak terduga dibalas generik `Terjadi kesalahan pada server` (detail hanya di log).

## Penulis

| Keterangan | Isi |
|---|---|
| Nama | Andy Zaky Zein |
| NIM | 20240140209 |
| Kelas | C |
| Program Studi | Teknologi Informasi |
| Mata Kuliah | Pengembangan Web Service 2026 (project akhir) — REST API standalone SewaTenda |
| Dosen Pengampu | _<diisi>_ |
| NIDN | _<diisi>_ |
