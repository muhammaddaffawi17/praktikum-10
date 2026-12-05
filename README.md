 Praktikum 10: Authentication dan Authorization pada Diary App

Aplikasi catatan harian (diary) dengan sistem login dan registrasi. Setiap pengguna hanya dapat melihat, mengubah, dan menghapus catatan miliknya sendiri.

Proyek ini merupakan lanjutan dari praktikum sebelumnya (CRUD diary melalui REST API). Pada praktikum ini ditambahkan:

- Registrasi dan login dengan password yang di-hash menggunakan bcrypt
- Token JWT (HS256, berlaku 1 jam) untuk mengidentifikasi pengguna
- Middleware `requireAuth` yang melindungi seluruh endpoint catatan
- Pembatasan data berdasarkan `user_id` pada setiap query
- Aplikasi mobile dengan protected routes, Redux Toolkit, dan penyimpanan token dengan SecureStore

 Teknologi

Backend (`diary-api10`)

- Node.js dengan Express 5
- MySQL dengan library `mysql2`
- `bcryptjs` untuk hashing password
- `jsonwebtoken` untuk JWT
- `cors`, `dotenv`, dan `nodemon` untuk pengembangan

Frontend (`diary-app10`)

- React Native dengan Expo SDK 58
- Expo Router untuk navigasi berbasis berkas
- Redux Toolkit dan react-redux untuk state
- `expo-secure-store` untuk menyimpan token di perangkat native
- `@expo/vector-icons` untuk ikon

Struktur Project

```
modul-10/
├── diary-api10/          # Backend Express + MySQL
│   ├── src/
│   │   ├── db.js         # Koneksi pool MySQL
│   │   ├── auth.js       # Registrasi, login, middleware requireAuth, profil
│   │   ├── diaries.js    # CRUD catatan yang dilindungi
│   │   └── server.js     # Konfigurasi dan routing aplikasi
│   ├── schema.sql        # Skema database diary_app10
│   └── .env              # Konfigurasi lokal (tidak di-commit)
└── diary-app10/          # Aplikasi mobile React Native
    ├── app/
    │   ├── _layout.tsx   # Redux Provider dan protected routes
    │   ├── (auth)/       # Halaman login dan register
    │   └── (private)/    # Home, create, detail, edit
    └── src/
        ├── api.ts        # Pembungkus fetch dan alamat API
        ├── session.ts    # Penyimpanan token (SecureStore / memori di web)
        ├── authSlice.ts  # State autentikasi
        ├── diarySlice.ts # State catatan dan thunk CRUD
        ├── store.ts      # Konfigurasi Redux store
        └── ui.tsx        # Komponen input password dan gaya bersama
```

Persyaratan

- Node.js (disarankan versi LTS terbaru) dan npm
- MySQL Server
- Postman (untuk pengujian API, opsional)
- Browser atau Expo Go untuk menjalankan aplikasi mobile

Cara Menjalankan

1. Siapkan database

Jalankan isi berkas `diary-api10/schema.sql` pada MySQL. Berkas ini membuat database `diary_app10` dengan charset `utf8mb4`, lalu membuat tabel `users` dan `diaries`.

```bash
mysql -u root -p < diary-api10/schema.sql
```

2. Jalankan backend

```bash
cd diary-api10
npm install
```

Buat berkas `.env` di dalam folder `diary-api10` dengan isi berikut (sesuaikan nilainya):

```env
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=isi_password_mysql
DB_NAME=diary_app10
JWT_SECRET=isi_kunci_rahasia_minimal_32_karakter
```

> `JWT_SECRET` wajib diisi, minimal 32 karakter, dan tidak boleh diawali teks `GANTI`. Server akan berhenti jika syarat ini tidak terpenuhi.

Jalankan server:

```bash
npm run dev      # mode pengembangan dengan nodemon
# atau
npm start        # tanpa auto-reload
```

Server aktif di `http://localhost:3000`. Cek kondisinya dengan membuka `http://localhost:3000/health`.

 3. Jalankan aplikasi mobile

```bash
cd diary-app10
npm install
```

Buat berkas `.env` di dalam folder `diary-app10` yang berisi alamat backend:

```env
EXPO_PUBLIC_API_URL=http://localhost:3000
```

> Jika aplikasi dijalankan di HP dengan Expo Go, ganti `localhost` dengan alamat IP komputer di jaringan yang sama, misalnya `http://192.168.1.10:3000`.

Jalankan aplikasi:

```bash
npm run web       # di browser (localhost:8081)
npm run android   # emulator Android
npm run ios       # simulator iOS (macOS)
npm start         # Expo dev server, dibuka dengan Expo Go
```

 Endpoint API

| Metode | Alamat | Perlu token | Keterangan |
|---|---|---|---|
| GET | `/health` | Tidak | Memeriksa server dan koneksi database |
| POST | `/api/auth/register` | Tidak | Membuat akun baru, password disimpan sebagai hash |
| POST | `/api/auth/login` | Tidak | Memeriksa kredensial dan menerbitkan JWT |
| GET | `/api/auth/me` | Ya | Profil akun pemilik token |
| GET | `/api/diaries` | Ya | Daftar catatan milik pemilik token |
| GET | `/api/diaries/:id` | Ya | Detail satu catatan milik pemilik token |
| POST | `/api/diaries` | Ya | Menambah catatan (`user_id` diambil dari token) |
| PUT | `/api/diaries/:id` | Ya | Mengubah catatan (seluruh field wajib dikirim) |
| DELETE | `/api/diaries/:id` | Ya | Menghapus catatan milik pemilik token |

Contoh Penggunaan

Registrasi:

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Budi","email":"budi@example.com","password":"Latihan123!"}'
```

Login (simpan nilai `token` dari respons):

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"budi@example.com","password":"Latihan123!"}'
```

Mengambil daftar catatan:

```bash
curl http://localhost:3000/api/diaries \
  -H "Authorization: Bearer ISI_TOKEN_DI_SINI"
```

Membuat catatan:

```bash
curl -X POST http://localhost:3000/api/diaries \
  -H "Authorization: Bearer ISI_TOKEN_DI_SINI" \
  -H "Content-Type: application/json" \
  -d '{"title":"Belajar JWT","diary_date":"2026-12-05","body":"Catatan pribadi.","mood":"Senang"}'
```

Aturan Validasi

Registrasi

- Nama wajib diisi, maksimal 100 karakter
- Format email harus valid, dan email yang sudah terdaftar ditolak dengan status 409
- Password minimal 8 karakter dan maksimal 72 byte

Catatan (diary)

- Judul wajib diisi, maksimal 150 karakter
- Isi wajib diisi, maksimal 15.000 karakter
- Mood maksimal 20 karakter (boleh kosong)
- Tanggal dengan format `yyyy-mm-dd` dan harus berupa tanggal yang valid

Seluruh masukan teks dipangkas spasinya (`trim`) sebelum disimpan.

 Keamanan

- Password tidak pernah disimpan dalam bentuk teks asli. Server menggunakan bcrypt dengan cost factor 12.
- Respons register dan login tidak pernah memuat password maupun hash-nya.
- Token JWT berisi ID pengguna pada klaim `sub` dan tidak memuat data sensitif.
- Setiap query catatan memakai syarat `id` dan `user_id`, sehingga akun tidak dapat mengakses catatan milik akun lain.
- Pesan kesalahan login bersifat umum (`Email/password salah`), sehingga tidak menunjukkan apakah email terdaftar.
- Kesalahan server yang tidak tertangani hanya mengembalikan pesan `Request gagal`, sementara detailnya dicatat di konsol server.

 Keterbatasan

Proyek ini dibuat untuk lingkungan latihan dan belum siap untuk produksi:

- Logout hanya menghapus token di sisi client. Token yang sudah disalin tetap berlaku sampai kedaluwarsa (1 jam).
- Belum menggunakan HTTPS.
- Belum ada pembatasan jumlah percobaan login (rate limiting).
- Belum ada refresh token.
- Pada aplikasi web, token hanya disimpan di memori sehingga reload halaman memerlukan login ulang.

 Pengujian

Pengujian dilakukan dengan Postman untuk endpoint API dan melalui aplikasi mobile untuk alur pengguna (register, login, tambah, lihat, ubah, hapus, dan logout).

 Pembuat

**Muhammad Daffa Wicasksono**
Program Studi Teknik Informatika, Fakultas Sains dan Teknologi
Universitas Muhammadiyah Sukabumi, 2026
