# Software Requirements Specification (SRS)
## REST API SewaTenda — Project Akhir Pengembangan Web Service

| Keterangan | Isi |
|---|---|
| Nama proyek | 0209_SewaTenda_PWS (REST API SewaTenda) |
| Mata kuliah | Pengembangan Web Service 2026 |
| Penulis | Andy Zaky Zein |
| NIM | 20240140209 |
| Kelas | C |
| Program studi | Teknologi Informasi |
| Repository | https://github.com/anzein-zayn/0209_SewaTenda_PWS |
| URL production | https://0209-api-pws.vercel.app |
| Dokumentasi API | https://0209-api-pws.vercel.app/api-docs |
| Versi dokumen | 1.0 — 27 Desember 2026 (draf untuk diunggah ke G-Docs) |
| Link G-Docs SRS | `<isi link setelah diunggah>` |
| Link G-Docs ERD | `<isi link setelah diunggah>` |
| Link G-Docs Use Case | `<isi link setelah diunggah>` |

---

## 1. Pendahuluan

### 1.1 Latar belakang

Penyewaan perlengkapan pendakian (tenda, carrier, sleeping bag, matras,
headlamp, dan sejenisnya) melibatkan pencatatan kategori alat, stok unit,
pelanggan, transaksi sewa, pengembalian, serta perhitungan denda
keterlambatan. Pencatatan tersebut membutuhkan backend yang terstruktur agar
data konsisten, stok selalu akurat, dan aturan denda diterapkan seragam.

Dokumen ini adalah *Software Requirements Specification* untuk **REST API
SewaTenda** yang dibangun sebagai project akhir mata kuliah Pengembangan Web
Service. Sistem ini merupakan pengembangan backend domain SewaTenda yang
sebelumnya diimplementasikan dengan PHP/MySQL, kini diimplementasikan ulang
dengan stack yang diajarkan pada mata kuliah Web Service: Node.js, Express,
PostgreSQL, dan Sequelize, lengkap dengan dokumentasi OpenAPI/Swagger dan
deployment cloud.

### 1.2 Tujuan

Dokumen ini bertujuan untuk:

1. Mendeskripsikan kebutuhan fungsional dan nonfungsional REST API SewaTenda
   secara terukur dan dapat ditelusuri ke implementasi.
2. Menjadi pedoman pengembangan, pengujian, demonstrasi, dan penilaian
   project akhir.
3. Menjelaskan aturan bisnis inti: alokasi stok, perhitungan biaya sewa,
   perhitungan denda, transisi status, serta pembatasan hak akses berbasis
   role.

### 1.3 Ruang lingkup

**Dalam lingkup (in scope):**

- REST API JSON dengan awalan `/v1`, autentikasi JWT (access token + refresh
  token), dan authorization berbasis role (admin, staf).
- CRUDS (Create, Read, Update, Delete, Search) atas lima entitas utama:
  kategori, unit alat, pelanggan, transaksi, dan pengembalian.
- Dashboard ringkasan, laporan (JSON/PDF/CSV), dan struk penyewaan PDF.
- Upload gambar unit alat ke cloud storage (Supabase Storage).
- Dokumentasi OpenAPI 3.0.3 + Swagger UI, pengujian otomatis integrasi HTTP,
  dan deployment ke Vercel dengan database cloud Supabase.

**Di luar lingkup (out of scope):**

- Aplikasi antarmuka pengguna (mobile/web). Sistem ini murni backend API
  untuk mata kuliah Pengembangan Web Service dan berdiri sendiri; ia dapat
  dikonsumsi oleh client apa pun (browser Swagger UI, Postman, atau aplikasi
  lain) melalui HTTP.
- Akun pelanggan: `pelanggan` adalah data master yang dikelola operator,
  bukan pengguna yang login. Pengguna API hanyalah admin dan staf.
- Pembayaran online dan notifikasi (tidak diminta pedoman project).

### 1.4 Referensi

1. Pedoman Semester Review & Final Project Pengembangan Web Service 2026
   (slide ketentuan umum, fungsional, teknis, dokumentasi/deployment, dan
   pengumpulan).
2. Bodnar, A. *Sequelize ORM documentation*; Express.js documentation;
   Supabase documentation (PostgreSQL, connection pooling, Storage).
3. Spesifikasi OpenAPI 3.0.3 dan Swagger UI.

---

## 2. Gambaran umum sistem

### 2.1 Konteks sistem

```
Client (browser/Postman/aplikasi lain)
        │  HTTP/HTTPS JSON, Authorization: Bearer <access_token>
        ▼
┌──────────────────────────────────────────────────────────────┐
│ Vercel — Express.js (preset Express, auto-deploy dari GitHub) │
│  Routes → Middleware (CORS, Auth, Role) → Controller          │
│         → Service (stok, storage) → Model Sequelize           │
└──────────────┬──────────────────────┬─────────────────────────┘
               │ PostgreSQL (pooler)  │ HTTPS API
               ▼                      ▼
        Supabase PostgreSQL    Supabase Storage
        (region Singapore)     bucket publik `unit-alat`
```

### 2.2 Aktor

| Aktor | Deskripsi | Hak akses |
|---|---|---|
| **Admin** | Pengelola penuh sistem | Semua operasi, termasuk hapus data dan mengelola master kategori/unit alat |
| **Staf** | Operator operasional | Operasi harian (pelanggan, transaksi, pengembalian, stok, status, denda, laporan); tidak boleh menghapus data dan tidak boleh membuat/mengubah master kategori & unit alat |
| **Client anonim** | Belum terautentikasi | Hanya `GET /v1/health`, `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh` |

### 2.3 Asumsi dan dependensi

- Client memiliki akses internet; API selalu diakses melalui HTTPS pada
  production.
- Database PostgreSQL disediakan oleh Supabase (pooler *session*,
  `ap-southeast-1`); file upload disimpan di Supabase Storage karena
  filesystem serverless bersifat ephemeral.
- Kredensial (connection string, secret JWT, service role key) hanya berada
  di environment variable / file `.env` lokal dan tidak pernah masuk
  repository.
- Aset Swagger UI dimuat dari CDN jsDelivr sehingga browser membutuhkan
  akses internet untuk menampilkannya.

---

## 3. Kebutuhan fungsional

Konvensi umum: respons sukses berbentuk `{success:true, data, meta?}`,
respons gagal `{success:false, message, errors?}`. Status HTTP yang dipakai:
200 (sukses), 201 (terbuat), 204 (terhapus tanpa body), 400 (validasi dasar),
401 (tidak terautentikasi/dicabut), 403 (role tidak berhak), 404 (tidak
ditemukan), 409 (konflik: duplikat/stok kurang/relasi aktif), 422 (validasi
field), 503 (storage belum dikonfigurasi), 500 (kesalahan server generik).

### 3.1 Autentikasi dan otorisasi (FR-AUTH)

| ID | Kebutuhan |
|---|---|
| FR-AUTH-01 | Sistem menyediakan `POST /v1/auth/register` (publik) yang membuat akun baru. Field wajib: `nama`, `email`, `password` (minimal 8 karakter). Role pada body **diabaikan**; akun publik selalu dibuat sebagai **staf** agar endpoint publik tidak dapat membuat akun istimewa. Email duplikat dibalas 409. |
| FR-AUTH-02 | Sistem menyediakan `POST /v1/auth/login` (publik) yang memverifikasi password dengan `bcrypt` dan menerbitkan access token JWT berumur pendek (bawaan 15 menit, dapat diatur `JWT_ACCESS_EXPIRES`) serta refresh token JWT (bawaan 7 hari). Login menegaskan kembali flag `aktif = 1` pada akun. Kredensial salah dibalas 401 generik. |
| FR-AUTH-03 | Refresh token hanya disimpan sebagai **hash SHA-256** di tabel `refresh_tokens`, dapat dicabut (`revoked`), dan **dirotasi** pada setiap `POST /v1/auth/refresh`: token lama dicabut dan pasangan token baru diterbitkan. Penggunaan ulang token lama yang sudah dirotasi/dicabut dibalas 401. |
| FR-AUTH-04 | `POST /v1/auth/logout` (butuh access token) mencabut refresh token pada body bila diberikan, atau seluruh refresh token pengguna bila tidak diberikan, dan menonaktifkan sesi (`aktif = 0`) sehingga access token yang masih berlaku pun langsung ditolak. |
| FR-AUTH-05 | Setiap request terproteksi memverifikasi access token lalu memuat ulang pengguna dari database untuk memeriksa keberadaan akun dan flag `aktif` (mengikuti perilaku sesi versi sebelumnya). |
| FR-AUTH-06 | `GET /v1/auth/me` mengembalikan profil pengguna aktif `{id, nama, email, role, aktif}`. |
| FR-AUTH-07 | Authorization ditegakkan middleware per-role sesuai matriks pada 3.2; pelanggaran dibalas 403. |

### 3.2 Matriks hak akses berbasis role

| Aksi | Admin | Staf |
|---|---|---|
| Lihat semua data, search, dashboard, laporan, struk | ✔ | ✔ |
| Buat/ubah/hapus kategori | ✔ | ✖ 403 |
| Buat/ubah unit alat (termasuk upload gambar) | ✔ | ✖ 403 |
| Buat/ubah pelanggan | ✔ | ✔ |
| Buat/ubah transaksi, PATCH status transaksi | ✔ | ✔ |
| Buat/ubah pengembalian, PATCH status denda | ✔ | ✔ |
| PATCH stok unit | ✔ | ✔ |
| Hapus data apa pun (DELETE) | ✔ | ✖ 403 |

### 3.3 Kategori (FR-KAT)

| ID | Kebutuhan |
|---|---|
| FR-KAT-01 | `POST /v1/kategori` (admin) membuat kategori; `nama` wajib; `deskripsi`, `ikon`, `aktif` opsional (bawaan aktif). Balasan 201 berisi kategori beserta `jumlah_unit`. |
| FR-KAT-02 | `GET /v1/kategori` dan `GET /v1/kategori/{id}` membaca daftar/detail; mendukung pencarian `?q=` (alias `?search=`) pada nama/deskripsi dan pagination `?page=&limit=` (batas 100) dengan `meta {page, limit, total}`. |
| FR-KAT-03 | `PUT /v1/kategori/{id}` (admin) mengubah field yang dikirim saja; body tanpa field yang dikenal dibalas 400. |
| FR-KAT-04 | `DELETE /v1/kategori/{id}` (admin) dibalas 204; bila kategori masih memiliki unit, dibalas 409. |

### 3.4 Unit alat dan stok (FR-UNIT)

| ID | Kebutuhan |
|---|---|
| FR-UNIT-01 | `POST /v1/unit-alat` (admin) menerima JSON atau `multipart/form-data`. Field wajib: `kategori_id`, `nama`, `stok`, `kondisi`, `harga_sewa`. Alias `id_kategori`, `nama_unit`, `harga_per_hari` diterima. Kategori tidak ditemukan → 404; kondisi di luar enum → 422; stok/harga negatif → 422. |
| FR-UNIT-02 | Unit memiliki field `gambar_url` (nullable). Bila request multipart menyertakan file `gambar` (JPG/PNG/WebP, maksimal 5 MB), file diunggah ke bucket Supabase Storage `unit-alat` dan URL publiknya disimpan. Bila storage belum dikonfigurasi, upload dibalas 503. |
| FR-UNIT-03 | `GET /v1/unit-alat` mendukung pencarian nama/kondisi, filter `kategori_id` dan `kondisi`, pagination; detail mengembalikan `{id, kategori_id, nama, stok, kondisi, harga_sewa, gambar_url, kategori:{id,nama}}`. |
| FR-UNIT-04 | `PUT /v1/unit-alat/{id}` (admin) mengubah field yang dikirim (termasuk mengganti gambar; gambar lama di storage dihapus best-effort). |
| FR-UNIT-05 | `PATCH /v1/unit-alat/{id}/stok` menerima `delta` (relatif) atau `stok` (absolut); hasil negatif dibalas 409; keduanya tidak dikirim → 422. |
| FR-UNIT-06 | `DELETE /v1/unit-alat/{id}` (admin) dibalas 204 dan menghapus gambar terkait; bila unit masih terikat transaksi, dibalas 409. |

### 3.5 Pelanggan (FR-PEL)

| ID | Kebutuhan |
|---|---|
| FR-PEL-01 | `POST /v1/pelanggan` dengan `nama` dan `no_telepon` wajib (`alamat`, `catatan` opsional); balasan 201. |
| FR-PEL-02 | `GET /v1/pelanggan` (search nama/telepon/alamat) dan detail; `PUT` parsial; format respons `{id, nama, no_telepon, alamat, catatan}`. |
| FR-PEL-03 | `DELETE /v1/pelanggan/{id}` (admin) dibalas 204; bila pelanggan masih memiliki transaksi, dibalas 409. |
| FR-PEL-04 | `GET /v1/pelanggan/{id}/transaksi` mengembalikan riwayat transaksi pelanggan (pagination, urut terbaru), 404 bila pelanggan tidak ada. |

### 3.6 Transaksi (FR-TRX)

| ID | Kebutuhan |
|---|---|
| FR-TRX-01 | `POST /v1/transaksi` menerima `pelanggan_id`, `unit_id`, `jumlah` (≥1), `tanggal_sewa`, `tanggal_rencana_kembali` (format `YYYY-MM-DD`, kembali tidak boleh sebelum sewa). Urutan pemeriksaan mengikuti kebutuhan bisnis: unit ditemukan (404) → stok mencukupi (409) → pelanggan ditemukan (404). |
| FR-TRX-02 | Total biaya dihitung server: `harga_per_hari × jumlah × hari_sewa`, dengan `hari_sewa = selisih tanggal + 1` (minimal 1). Status awal `disewa`. Stok unit dikurangi dalam transaksi database yang sama dengan pembuatan transaksi. |
| FR-TRX-03 | `PUT /v1/transaksi/{id}` menghitung ulang total dari harga unit terbaru dan **mengalokasikan ulang stok**: alokasi lama dilepas ke unit lama, alokasi baru diambil dari unit baru (dicek kecukupannya secara atomik). |
| FR-TRX-04 | `PATCH /v1/transaksi/{id}/status` hanya menerima `disewa`/`dikembalikan`/`terlambat` (lainnya 422) dan menyesuaikan alokasi stok: menjadi `dikembalikan` melepaskan stok, sebaliknya menahannya lagi. |
| FR-TRX-05 | `DELETE /v1/transaksi/{id}` (admin) dibalas 204 dan mengembalikan stok yang sedang ditahan; bila transaksi sudah memiliki pengembalian, dibalas 409. |
| FR-TRX-06 | Daftar/detail mendukung pencarian `?q=` (nama pelanggan/status), filter `status`, `from`/`to` pada `tanggal_sewa`, dan pagination. Respons menyertakan `kode` (`TRX-000001`), relasi `pelanggan {nama, telepon}` dan `unit {nama, harga_sewa}`. |
| FR-TRX-07 | **Status efektif:** transaksi `disewa` yang sudah melewati tanggal kembali rencana tanpa pengembalian berubah menjadi `terlambat` secara otomatis (perubahan disimpan) ketika dibaca. |
| FR-TRX-08 | `GET /v1/transaksi/{id}/struk` mengembalikan struk PDF berisi kode, pelanggan, unit, jumlah, tanggal, total biaya (format Rupiah), dan status efektif. |

### 3.7 Pengembalian dan denda (FR-KMB)

| ID | Kebutuhan |
|---|---|
| FR-KMB-01 | `POST /v1/pengembalian` menerima `transaksi_id` (alias `id_transaksi`) dan `tanggal_aktual` (format `YYYY-MM-DD`). Transaksi tidak ditemukan → 404; transaksi sudah `dikembalikan` → 409; pengembalian kedua untuk transaksi yang sama → 409. |
| FR-KMB-02 | Server menghitung `terlambat_hari = max(0, tanggal_aktual − tanggal_kembali_rencana)` dan **denda = terlambat_hari × harga_per_hari × tarif**, dengan tarif bawaan **20%** (`TARIF_DENDA`). Catatan penting: rumus ini mengikuti implementasi bisnis saat ini dan **tidak mengalikan jumlah unit**. |
| FR-KMB-03 | Pencatatan pengembalian mengubah status transaksi menjadi `dikembalikan` dan mengembalikan stok unit, dalam satu transaksi database. `status_denda` bawaan `belum_bayar`. |
| FR-KMB-04 | `PUT /v1/pengembalian/{id}` menghitung ulang keterlambatan dan denda dari tanggal aktual terbaru. |
| FR-KMB-05 | `PATCH /v1/pengembalian/{id}/denda` hanya menerima `belum_bayar`/`lunas` (lainnya 422). |
| FR-KMB-06 | `DELETE /v1/pengembalian/{id}` (admin) dibalas 409 selama denda > 0 dan belum `lunas`; bila lunas/0, pengembalian dihapus, status transaksi kembali `disewa`, dan stok ditahan kembali (stok harus mencukupi). |
| FR-KMB-07 | Daftar mendukung pencarian `?q=` (status denda/nama pelanggan), filter `status_denda`, `from`/`to` pada `tanggal_aktual`, pagination; respons menyertakan data join (rencana kembali, jumlah, harga, nama pelanggan, nama unit). |

### 3.8 Monitoring (FR-MON)

| ID | Kebutuhan |
|---|---|
| FR-MON-01 | `GET /v1/health` (publik) mengembalikan `{success:true, data:{status:"ok"}}` sebagai healthcheck server. |
| FR-MON-02 | `GET /v1/dashboard/summary` mengembalikan `total_unit` (total stok), `transaksi_aktif`, `terlambat`, `total_denda_bulan_ini`, `total_transaksi`, `total_pelanggan`. Alias `GET /v1/dashboard` berperilaku sama. |
| FR-MON-03 | `GET /v1/laporan/{transaksi\|pengembalian}` mendukung `?format=json` (bawaan, dengan meta), `pdf`, dan `xlsx`; filter `from`/`to` (alias `dari`/`sampai`) pada tanggal sewa atau tanggal aktual. Format `xlsx` menghasilkan **CSV** (`text/csv`, nama file `laporan-<jenis>.csv`) demi kompatibilitas perilaku; jenis/format tidak valid → 422. |

### 3.9 Kebutuhan platform

- FR-PLAT-01: Seluruh endpoint terdaftar di OpenAPI 3.0.3 (`/openapi.json`)
  dan dapat diuji melalui Swagger UI (`/api-docs`) dengan autentikasi Bearer.
- FR-PLAT-02: Endpoint yang tidak dikenal di bawah `/v1/` dibalas 404;
  path dikenal dengan method tidak tersedia dibalas 405.
- FR-PLAT-03: Request `OPTIONS` (preflight CORS) dibalas 204 dengan header
  metode `GET, POST, PUT, PATCH, DELETE, OPTIONS`.

---

## 4. Kebutuhan nonfungsional

| ID | Aspek | Kebutuhan |
|---|---|---|
| NFR-01 | Keamanan kredensial | Password di-hash `bcrypt` (cost 10). Access token berumur pendek; refresh token di-hash SHA-256, dirotasi, dan dapat dicabut. Semua secret hanya dari environment variable; `.env` tidak masuk repository. |
| NFR-02 | Keamanan aplikasi | Prepared statement melalui ORM (menghindari injeksi SQL); validasi input eksplisit (wajib, enum, tanggal, rentang); pesan error internal tidak dibocorkan (500 generik, detail hanya di log server). |
| NFR-03 | Integritas data | Foreign key `RESTRICT` antar entitas utama; perubahan stok dan status transaksi/pengembalian selalu dalam transaksi database; pengembalian unik per transaksi. |
| NFR-04 | Ketersediaan | Deployment serverless di Vercel dengan database cloud Supabase (pooler, region Singapore). Koneksi database diinisialisasi malas (lazy) setelah dokumentasi, sehingga Swagger/health tetap dapat diakses saat database dingin. |
| NFR-05 | Kemudahan pemeliharaan | Arsitektur berlapis Model–Controller–Routes–Middleware dengan service terpisah (`stokService`, `storageService`) dan utilitas bersama. |
| NFR-06 | Dokumentasi penguji | README berisi cara menjalankan, matriks role, daftar endpoint, aturan bisnis, dan bukti pengujian; ERD/Use Case tersedia sebagai sumber G-Docs. |
| NFR-07 | Keterujian | Suite pengujian integrasi HTTP otomatis (`npm test`) mencakup kontrak, auth/role, CRUDS, stok, denda, laporan, PDF, upload, dan pencabutan token. |
| NFR-08 | Portabilitas | Dapat dijalankan lokal (Node.js) dengan PostgreSQL/Supabase atau sqlite khusus pengembangan cepat; migrasi schema dapat diulang (`db:migrate:undo`). |

---

## 5. Model data

Rincian visual pada `docs/ERD.md` (sumber G-Docs). Ringkasan:

| Tabel | Primary key | Relasi dan aturan utama |
|---|---|---|
| `users` | `id` | `email` unik; `role` ∈ {admin, staf}; `aktif` 1/0 |
| `refresh_tokens` | `id` | `id_user` FK cascade; `token_hash` unik; `revoked` 1/0 |
| `kategori` | `id_kategori` | 1–banyak ke `unit_alat` |
| `unit_alat` | `id_unit` | `id_kategori` FK restrict; `kondisi` ∈ {baik, rusak_ringan, rusak_berat}; `gambar_url` nullable |
| `pelanggan` | `id_pelanggan` | 1–banyak ke `transaksi` |
| `transaksi` | `id_transaksi` | `id_pelanggan`, `id_unit` FK restrict; `status` ∈ {disewa, dikembalikan, terlambat} |
| `pengembalian` | `id_pengembalian` | `id_transaksi` FK unik; `status_denda` ∈ {belum_bayar, lunas} |

Lima entitas utama adalah kategori, unit alat, pelanggan, transaksi, dan
pengembalian. `users` dan `refresh_tokens` adalah entitas pendukung
autentikasi.

Aturan bisnis turunan dari model:

1. Alokasi stok sebuah transaksi = `jumlah` bila status bukan
   `dikembalikan`, dan 0 bila `dikembalikan`. Seluruh perubahan alokasi
   (buat, ubah, ganti status, pengembalian, hapus) tunduk pada aturan ini.
2. Penghapusan entitas yang masih terikat relasi aktif ditolak (409), bukan
   cascade diam-diam.

---

## 6. Antarmuka dan dokumentasi API

- Base URL production: `https://0209-api-pws.vercel.app/v1`
- Base URL lokal: `http://localhost:3000/v1`
- OpenAPI JSON: `<base>/openapi.json`; Swagger UI: `<base>/api-docs` dengan
  tombol **Authorize** untuk access token (isi token saja, tanpa awalan
  `Bearer `).
- Format tanggal selalu `YYYY-MM-DD`. Pencarian memakai `?q=` (alias lama
  `?search=` diterima). Pagination `?page=&limit=` dengan `meta` pada respons
  daftar.
- Daftar lengkap 38 operasi beserta skema request/response, parameter, dan
  kode status tersedia langsung di Swagger UI/OpenAPI dan pada `README.md`.

---

## 7. Deployment dan operasi

| Komponen | Cara |
|---|---|
| Repository | GitHub `anzein-zayn/0209_SewaTenda_PWS`; push ke branch `main` memicu deploy otomatis |
| Hosting API | Vercel, preset Express terdeteksi otomatis dari `package.json`; aplikasi mengekspor `app` dan tidak membuka port saat berjalan di Vercel |
| Environment variables (Production) | `POSTGRES_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `JWT_ACCESS_EXPIRES`, `JWT_REFRESH_EXPIRES`, `TARIF_DENDA`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_BUCKET` |
| Database | `npm run db:migrate` (sequelize-cli) lalu `npm run db:seed` (admin dari env + 5 kategori + 6 unit contoh) |
| Storage | `npm run storage:init` membuat bucket publik `unit-alat` bila belum ada |
| Verifikasi pasca-deploy | `GET /v1/health`, buka `/api-docs`, login admin seed, uji satu alur transaksi dan satu upload gambar |

Catatan penerapan penting: `vercel.json` berisi rewrite ke `/index.js`
**tidak** digunakan, karena rewrite tersebut mengganti path request asli
menjadi `/index.js` di dalam function sehingga semua route `/v1/...`
menjadi 404. Preset Express Vercel meneruskan path asli dengan benar.

---

## 8. Pengujian dan bukti kesesuaian

| Verifikasi | Metode | Hasil |
|---|---|---|
| Kontrak & bisnis lokal | `npm test` — integrasi HTTP pada sqlite in-memory, 19 skenario subtest | Lulus (20 termasuk test induk) |
| Migrasi & seed | `npm run db:migrate`, `db:seed`, `db:check` pada sqlite file dan PostgreSQL Supabase | Lulus; hitungan seed 1 admin/5 kategori/6 unit |
| Database live | Login admin seed, daftar kategori/unit, buat transaksi, upload gambar asli ke Storage, cleanup | Lulus (201/200 sesuai skenario) |
| Production Vercel | `GET /v1/health`, `/api-docs`, `/openapi.json`, login, upload, logout + penolakan token sesudahnya | Lulus |
| Batas pengujian | Suite otomatis tidak mencakup Supabase live, render browser CDN, dan deployment — ketiganya diverifikasi manual di atas | Terdokumentasi pada README |

---

## 9. Perubahan sadar dari versi PHP sebelumnya

1. `register` publik selalu membuat akun **staf** (PHP lama memaksa admin).
2. Access token kini berumur pendek dan refresh token **di-hash serta
   dirotasi** (PHP lama: access tanpa expiry, refresh tersimpan polos).
3. Role admin/staf kini benar-benar ditegakkan (PHP lama hanya menyimpan
   role tanpa membedakan hak akses endpoint).
4. Validasi diperketat: enum kondisi/status, `jumlah ≥ 1`, keberadaan
   kategori/pelanggan pada update — pelanggaran dibalas 422/404 yang spesifik.
5. `GET /v1/health` tidak menunggu koneksi database; CORS kini mengizinkan
   `PATCH` secara eksplisit.
6. Perilaku yang dipertahankan persis demi kompatibilitas kontrak: bentuk
   envelope respons, pesan error berbahasa Indonesia, rumus hari sewa,
   rumus denda (termasuk tidak adanya faktor `jumlah`), format CSV pada
   `format=xlsx`, dan status efektif `terlambat`.

---

## Lampiran A — Ketertelusuran kebutuhan ke pengujian

| Kebutuhan | Bukti pengujian utama |
|---|---|
| FR-AUTH-01 s.d. 07 | Skenario register/login, hash & rotasi refresh, 401/403, logout pada suite integrasi |
| FR-KAT, FR-UNIT, FR-PEL | Skenario CRUDS + search + guard hapus + PATCH stok |
| FR-TRX | Skenario total biaya, stok berkurang, status efektif terlambat, realokasi PUT, PATCH status, struk PDF |
| FR-KMB | Skenario hitung denda, stok kembali, PATCH denda, guard DELETE |
| FR-MON | Skenario dashboard, laporan JSON/PDF/CSV |
| Upload gambar (FR-UNIT-02) | Skenario 400 tipe salah & 503 storage kosong (lokal); upload asli 201 (live Supabase & production) |

## Lampiran B — Riwayat versi dokumen

| Versi | Tanggal | Perubahan |
|---|---|---|
| 1.0 | 27 Desember 2026 | Draf awal SRS Web Service standalone berdasarkan implementasi dan pedoman project akhir |
