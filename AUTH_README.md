# Authentication System - Base App

## Fitur yang Telah Diimplementasikan

### 1. Login
- **Route**: `GET /` dan `POST /login`
- **View**: `resources/views/auth/login.blade.php`
- **Controller**: `AuthController@login` dan `AuthController@loginPost`
- **Fitur**:
  - Validasi email dan password (minimal 6 karakter)
  - Menampilkan error jika kredensial tidak valid
  - Menampilkan success message setelah logout
  - Redirect ke `/cms/users` setelah login berhasil
  - Session regeneration untuk keamanan

### 2. Forgot Password
- **Route**: `GET /forgot-password` dan `POST /forgot-password`
- **View**: `resources/views/auth/forgot.blade.php`
- **Controller**: `AuthController@forgot` dan `AuthController@forgotPost`
- **Fitur**:
  - Validasi email
  - Generate token reset password
  - Menyimpan token ke tabel `password_reset_tokens`
  - Menampilkan success message
  - **Catatan**: Fitur email belum diimplementasikan (masih menggunakan komentar)

### 3. Logout
- **Route**: `POST /logout`
- **Controller**: `AuthController@logout`
- **Fitur**:
  - Logout user dari session
  - Session invalidation dan regenerate token
  - Redirect ke halaman login dengan success message
  - Tombol logout tersedia di header CMS (`cms/layouts/app.blade.php`)

## Struktur File

```
app/
├── Http/Controllers/Auth/
│   └── AuthController.php          # Controller untuk autentikasi
├── Repositories/
│   ├── Interfaces/
│   │   └── AuthRepositoryInterface.php   # Interface repository
│   └── Implementations/
│       └── AuthRepository.php       # Implementasi repository pattern
└── Providers/
    └── RepositoryServiceProvider.php     # Binding interface ke implementation

resources/views/
├── auth/
│   ├── login.blade.php             # Halaman login
│   └── forgot.blade.php            # Halaman forgot password
└── cms/layouts/
    └── app.blade.php               # Layout CMS dengan tombol logout

routes/
└── web.php                         # Routing aplikasi
```

## Middleware

- **Guest Middleware**: Digunakan untuk route login dan forgot password
  - User yang sudah login tidak bisa mengakses halaman ini
  
- **Auth Middleware**: Digunakan untuk route logout dan semua route CMS
  - User yang belum login akan diarahkan ke halaman login

## Cara Penggunaan

### Login
1. Akses halaman utama `/`
2. Masukkan email dan password
3. Klik tombol "Login"
4. Jika berhasil, akan diarahkan ke `/cms/users`

### Forgot Password
1. Dari halaman login, klik tombol "Forgot Password"
2. Masukkan email yang terdaftar
3. Klik tombol "Send Reset Link"
4. Token reset akan disimpan di database
5. **Catatan**: Untuk saat ini, token ditampilkan dalam response (hanya untuk development)

### Logout
1. Di halaman CMS, klik tombol "Logout" di header
2. Session akan dibersihkan
3. User akan diarahkan kembali ke halaman login

## Database Requirements

Pastikan tabel `password_reset_tokens` sudah ada di database dengan struktur:
```sql
CREATE TABLE password_reset_tokens (
    email VARCHAR(255) PRIMARY KEY,
    token VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NULL
);
```

## Catatan Pengembangan

1. **Raw HTML**: Semua view menggunakan raw HTML tanpa styling, sesuai requirement bahwa styling akan disesuaikan dengan project
2. **Email Notification**: Kode untuk mengirim email sudah disiapkan dalam bentuk komentar di `AuthRepository@forgot`
3. **Security**: Sudah menggunakan:
   - CSRF protection
   - Password hashing
   - Session regeneration
   - Token hashing untuk password reset
4. **Repository Pattern**: Menggunakan repository pattern untuk memudahkan testing dan maintainability

## Next Steps (Opsional)

1. Implementasi pengiriman email untuk forgot password
2. Tambahkan halaman reset password dengan form input password baru
3. Tambahkan remember me functionality
4. Implementasi rate limiting untuk login attempts
5. Tambahkan logging untuk aktivitas autentikasi
