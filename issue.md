# Pengembangan Fitur Registrasi User dengan Clean Architecture di Sistem manajemen perpustakaan Monolitik

## Deskripsi Tugas
Tugas ini bertujuan untuk menambahkan fungsionalitas registrasi pengguna (User Registration) pada aplikasi yang sudah ada. Implementasi harus dirancang menggunakan prinsip **Clean Architecture** (memisahkan layer `domain`, `usecase`, dan `interface`) mengikuti *best practice* struktur proyek industri teknologi tahun 2026.

## Spesifikasi Kebutuhan

### 1. Skema Database (Tabel `users`)
Buat entitas/tabel `users` dengan spesifikasi berikut:
- `id`: Primary key, auto increment (tipe numerik/Long).
- `name`: String, tidak boleh kosong (`Not Null`).
- `email`: String, unik (`Unique`), tidak boleh kosong (`Not Null`).
- `password`: String, tidak boleh kosong (`Not Null`). **Wajib** menyimpan hasil hashing dari Bcrypt, bukan plain text.
- `created_at`: Timestamp, dengan default nilai `CURRENT_TIMESTAMP`.

### 2. API Endpoint Registrasi
- **Method**: `POST`
- **Endpoint**: `/api/register`
- **Request Body** (JSON):
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "password": "secretpassword"
  }
  ```
- **Response Sukses**:
  ```json
  {
    "data": "OK"
  }
  ```
- **Error Handling**:
  - Jika format email tidak valid atau data wajib ada yang kosong -> Kembalikan HTTP 400 Bad Request.
  - Jika email sudah terdaftar di database -> Kembalikan HTTP 409 Conflict (atau 400) dengan struktur error JSON yang informatif.

---

## Panduan Struktur Direktori (Clean Architecture)
Agar kode skalabel dan mengikuti standar terbaik, tata ulang atau buat direktori di dalam `src/main/java/com/example/library/` dengan struktur pemisahan tugas berikut:

```text
com.example.library
├── domain           # Layer paling dalam: Core business rules & entities.
│   ├── entity       # Class User (Representasi tabel users)
│   └── repository   # Interface UserRepository (Kontrak/abstraksi akses data)
├── usecase          # Layer logika aplikasi: Application business rules.
│   ├── dto          # Class UserRegisterRequest (objek transfer data input)
│   ├── exception    # Class error kustom (misal: EmailAlreadyExistsException)
│   └── service      # Class UserRegisterUseCase (mengatur alur bisnis registrasi)
├── interface        # Layer terluar: Controller, Presenter, dan implementasi detail.
│   ├── controller   # Class AuthController (menangani endpoint HTTP REST)
│   └── persistence  # Implementasi dari Spring Data JPA
└── config           # Layer konfigurasi framework (SecurityConfig, dll)
```
*(Catatan: Penggunaan Spring Data JPA sebagai interface repository diperbolehkan selama domain tidak terikat dengan logika web).*

---

## Tahapan Implementasi (Langkah demi Langkah)

Bagi programmer/model yang mengimplementasikan tugas ini, silakan ikuti tahapan berikut secara berurutan:

### Tahap 1: Pembuatan Layer Domain (Entity & Repository)
1. Buat class `User` di dalam `domain.entity`. Lengkapi dengan anotasi JPA (`@Entity`, `@Table(name="users")`) dan deklarasikan field: `id`, `name`, `email`, `password`, dan `createdAt`.
2. Gunakan anotasi Lombok (`@Data`, dll) untuk menghemat boilerplate. Untuk `createdAt`, gunakan anotasi hibernate `@CreationTimestamp`.
3. Buat interface `UserRepository` di `domain.repository` yang *extends* `JpaRepository<User, Long>`.
4. Deklarasikan method `boolean existsByEmail(String email);` di dalam interface tersebut.

### Tahap 2: Pembuatan DTO dan Custom Exception
1. Buat class `UserRegisterRequest` di `usecase.dto` yang menampung `name`, `email`, dan `password`.
2. Tambahkan anotasi validasi dari `javax.validation` seperti `@NotBlank` dan `@Email`.
3. Buat class `DuplicateEmailException` di `usecase.exception` yang *extends* `RuntimeException`.

### Tahap 3: Implementasi Layer Usecase (Business Logic)
1. Buat class `UserRegisterUseCase` di `usecase.service` dan tambahkan anotasi `@Service`.
2. Lakukan *dependency injection* untuk `UserRepository` dan `PasswordEncoder` (dari Spring Security) melalui constructor.
3. Buat method `public void register(UserRegisterRequest request)`.
4. **Logika utama**:
   - Pengecekan: Jika `userRepository.existsByEmail(request.getEmail())` menghasilkan nilai true, *throw* `DuplicateEmailException`.
   - Lakukan hashing password menggunakan `passwordEncoder.encode(request.getPassword())`.
   - Buat instansiasi objek `User` baru, lalu isi datanya.
   - Simpan objek tersebut dengan `userRepository.save(user)`.

### Tahap 4: Implementasi Layer Interface (Controller)
1. Buat `AuthController` di `interface.controller` dengan anotasi `@RestController` dan `@RequestMapping("/api")`.
2. Deklarasikan endpoint dengan `@PostMapping("/register")`.
3. Jadikan parameter request body sebagai objek tervalidasi menggunakan `@Valid @RequestBody UserRegisterRequest request`.
4. Panggil method `register` dari UseCase.
5. Kembalikan response berupa JSON sesuai spesifikasi: `{"data": "OK"}`.

### Tahap 5: Implementasi Error Handling Global
1. Buat class `GlobalExceptionHandler` di `interface.controller` (atau package `interface.advice`) dengan anotasi `@RestControllerAdvice`.
2. Tangkap (catch) exception `DuplicateEmailException` dan berikan balikan respons JSON dengan status code 409 atau 400.
3. Tangkap `MethodArgumentNotValidException` (terjadi saat validasi `@NotBlank`/`@Email` gagal) dan format pesannya menjadi response JSON yang rapi.

### Tahap 6: Konfigurasi Keamanan (Spring Security)
1. Buka file konfigurasi `config/SecurityConfig.java`.
2. Pada bagian DSL keamanan, izinkan akses publik ke API ini dengan menambahkan `.antMatchers("/api/register").permitAll()`.
3. Pastikan sudah terdapat `@Bean` yang mereturn `BCryptPasswordEncoder` (atau `PasswordEncoder` implementasi BCrypt) agar bisa di-*inject* oleh UseCase.

### Tahap Akhir: Verifikasi
Uji implementasi Anda dengan Postman atau `curl` untuk mengirim HTTP POST ke `/api/register`. Pastikan user sukses terdaftar ke dalam database (cek datanya terhash dengan benar) dan pastikan validasi error berjalan jika mengirimkan email yang sama dua kali.
