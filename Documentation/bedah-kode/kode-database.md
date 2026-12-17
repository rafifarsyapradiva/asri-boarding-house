# Bedah kode folder database/

Folder `database/` menyimpan seluruh cetak biru struktur tabel, data awal, dan generator data uji milik aplikasi `asri-boarding-house`. Semua interaksi Eloquent dan query builder di lapisan aplikasi bergantung pada definisi skema yang tersusun secara kronologis di direktori ini.

### Peta folder `database/`

- `database/migrations/` (41 file): Riwayat lengkap perubahan struktur basis data dari tabel bawaan Laravel sampai modul bisnis kost (kamar, penyewa, tagihan, pembayaran Midtrans, reservasi, chat, keluhan, hingga optimasi indeks dan perbaikan constraint).
- `database/seeders/` (12 file): Skrip pengisi data awal dan data contoh untuk kebutuhan instalasi baru maupun pengujian lokal, mulai dari akun admin, kamar, fasilitas, hingga konten landing page seperti FAQ dan peraturan kost.
- `database/factories/` (1 file): Blueprint pembuatan model dummy untuk kebutuhan testing otomatis dengan PHPUnit.
- `database/schema/` (1 file): Berisi berkas `mysql-schema.sql` hasil dump skema otomatis.

### Gambaran umum `database/schema/mysql-schema.sql`

Berkas `database/schema/mysql-schema.sql` (605 baris) merupakan dump DDL SQL mentah yang dihasilkan oleh perintah `php artisan schema:dump` khusus untuk driver MySQL. Di dalamnya tersimpan pernyataan `DROP TABLE IF EXISTS`, `CREATE TABLE` lengkap dengan indeks dan foreign key, serta 40 baris `INSERT INTO migrations` mulai dari migrasi pertama `0001_01_01_000000_create_users_table` hingga migrasi ke-40 `2026_07_20_102435_add_terlambat_to_tagihan_status`.

Saat `php artisan migrate` dijalankan pada database MySQL yang masih kosong, Laravel akan memuat file dump ini sekali jalan agar setup tabel berlangsung jauh lebih cepat dibanding mengeksekusi puluhan file migrasi satu per satu. Setelah itu, Laravel tinggal menjalankan migrasi yang lebih baru dari isi dump (dalam repositori ini berarti migrasi ke-41, `2026_09_22_154815_remove_pdf_path_from_pembayaran_table`). Berkas dump ini sengaja tidak dibedah baris demi baris karena seluruh definisi tabel dan riwayat evolusinya sudah tercatat dan dibedah utuh lewat 41 file di `database/migrations/`.

---

## `database/migrations/0001_01_01_000000_create_users_table.php` (51 baris)

**Konteks File**
Migrasi pondasi pertama yang dijalankan Laravel saat membangun database `asri-boarding-house`. File ini memodifikasi template bawaan Laravel supaya tabel `users` sesuai dengan kebutuhan sistem kost (memakai kolom `nama`, `no_hp`, `role`, `foto`, dan `is_active`), sekaligus membuat tabel `password_reset_tokens` dan `sessions` untuk alur reset sandi serta penyimpanan sesi login berbasis database. Tabel `users` ini menjadi rujukan utama bagi model `App\Models\User` dan direferensikan lewat foreign key oleh banyak tabel lain seperti `penyewa`, `pembayaran`, `reservasi`, dan `chat_messages`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Header PHP, import facade skema, dan kelas migrasi anonim
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Membuka skrip PHP, mengimpor tiga kelas inti migrasi Laravel, lalu mengembalikan objek dari kelas anonim yang mewarisi `Migration`.
- Fungsi: Ketika `php artisan migrate` mengeksekusi file ini via `require`, Laravel langsung menerima instance kelas migrasi tanpa khawatir terjadi bentrok nama kelas dengan file migrasi lain.
- Kegunaan: Pola standar Laravel 12 yang dipakai di seluruh 41 file migrasi proyek ini supaya penamaan file bisa bebas tanpa harus mencocokkan nama kelas PHP di dalamnya.
- Manfaat & Dampak: Menggunakan anonymous class menghindari error fatal "Cannot declare class" apabila ada dua migrasi dengan nama mirip. Jika `return` dihapus, runner migrasi Laravel akan gagal karena tidak menerima objek turunan `Migration`.

#### Baris 9-24: Pembuatan tabel `users` beserta kolom akun kost
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('id');
            $table->string('nama', 100);
            $table->string('email', 150)->unique();
            $table->string('password', 255);
            $table->string('no_hp', 20)->nullable()->unique();
            $table->enum('role', ['admin', 'penyewa'])->default('penyewa')->index('idx_role');
            $table->string('foto', 255)->nullable();
            $table->tinyInteger('is_active')->default(1);
            $table->timestamps();
        });
```
- Arti: Mendefinisikan method `up()` untuk membuat tabel `users` dengan primary key integer 32-bit, identitas dasar pengguna, peran akun, foto profil, status aktif, dan cap waktu pembuatan serta pembaruan.
- Fungsi: Mengirim query DDL `CREATE TABLE users` ke MySQL/SQLite. Kolom `id` dibuat `INT UNSIGNED AUTO_INCREMENT`, `email` dan `no_hp` diberi unique index (dengan `no_hp` boleh `NULL`), `role` dibatasi hanya menerima `'admin'` atau `'penyewa'` dengan indeks bernama `idx_role`, `is_active` memakai `TINYINT` bernilai default `1`, dan `timestamps()` menghasilkan kolom `created_at` serta `updated_at`.
- Kegunaan: Menyimpan seluruh kredensial login di `asri-boarding-house`, baik untuk pengelola kost (`admin`) maupun penghuni (`penyewa`), sekaligus nomor WhatsApp yang dipakai untuk notifikasi tagihan.
- Manfaat & Dampak: Penambahan indeks `idx_role` mempercepat filter akun berdasarkan peran (misalnya mengambil daftar admin untuk routing chat atau daftar penyewa). Pilihan `increments('id')` (bukan `id()` yang 64-bit) menentukan tipe data seluruh foreign key yang merujuk ke `users` di migrasi lain; jika diubah belakangan menjadi `bigIncrements`, semua foreign key `unsignedInteger` di tabel turunan akan gagal dibuat karena ketidakcocokan tipe kolom.

#### Baris 26-30: Pembuatan tabel `password_reset_tokens`
```php
        Schema::create('password_reset_tokens', function (Blueprint $table) {
            $table->string('email')->primary();
            $table->string('token');
            $table->timestamp('created_at')->nullable();
        });
```
- Arti: Membuat tabel penyimpan token sementara untuk fitur lupa password dengan `email` sebagai kunci utama.
- Fungsi: Mengeksekusi `CREATE TABLE password_reset_tokens` tanpa kolom auto-increment maupun `updated_at`. Satu alamat email hanya bisa menyimpan satu token aktif dalam satu waktu karena `email` adalah primary key.
- Kegunaan: Dipakai oleh `PasswordBroker` bawaan Laravel saat pengguna meminta tautan reset kata sandi melalui email.
- Manfaat & Dampak: Memastikan setiap permintaan reset terbaru menimpa token sebelumnya agar tidak ada penumpukan token ganda untuk akun yang sama. Jika tabel ini dihapus sementara fitur reset password aktif, proses kirim link reset akan melempar `QueryException`.

#### Baris 32-40: Pembuatan tabel `sessions` dan penutup method `up()`
```php
        Schema::create('sessions', function (Blueprint $table) {
            $table->string('id')->primary();
            $table->unsignedInteger('user_id')->nullable()->index();
            $table->string('ip_address', 45)->nullable();
            $table->text('user_agent')->nullable();
            $table->longText('payload');
            $table->integer('last_activity')->index();
        });
    }
```
- Arti: Membuat tabel penyimpanan sesi HTTP untuk driver `SESSION_DRIVER=database`, lalu menutup blok `up()`.
- Fungsi: Menyimpan ID sesi acak sebagai primary key, ID user yang sedang login (boleh `NULL` untuk tamu), alamat IP hingga 45 karakter (mendukung IPv6), string browser di `user_agent`, data sesi terenkripsi di `payload`, serta UNIX timestamp `last_activity` yang diindeks agar pembersihan sesi kedaluwarsa berjalan cepat.
- Kegunaan: Menyimpan state login admin dan penyewa, pesan flash session, serta token CSRF saat aplikasi memakai driver sesi database (pengaturan bawaan Laravel 12).
- Manfaat & Dampak: Perhatikan baris 34 memakai `unsignedInteger('user_id')`, bukan `foreignId('user_id')` bawaan Laravel yang bertipe `BIGINT`. Penyesuaian ini menjaga keselarasan dengan `users.id` yang bertipe `INT UNSIGNED`. Kolom `ip_address` sepanjang 45 karakter mencegah pemotongan alamat IPv6 penuh (maksimal 39-45 karakter).

#### Baris 42-51: Method `down()` untuk membatalkan migrasi
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('users');
        Schema::dropIfExists('password_reset_tokens');
        Schema::dropIfExists('sessions');
    }
};
```
- Arti: Menjalankan penghapusan ketiga tabel di atas ketika migrasi di-rollback, lalu menutup definisi kelas anonim.
- Fungsi: Memanggil `DROP TABLE IF EXISTS` secara berurutan pada `users`, `password_reset_tokens`, dan `sessions` saat perintah `php artisan migrate:rollback` atau `migrate:reset` dijalankan.
- Kegunaan: Mengembalikan kondisi database ke keadaan bersih saat developer mengulang skema dari awal atau menjalankan pengujian migrasi mundur.
- Manfaat & Dampak: Pemakaian `dropIfExists` menjaga rollback tetap aman walau salah satu tabel sudah terhapus sebelumnya. Karena `users` direferensikan banyak tabel lain dengan `RESTRICT`, rollback file ini hanya akan berhasil setelah migrasi tabel-tabel anak di-rollback terlebih dahulu (yang memang otomatis dilakukan Laravel dalam urutan terbalik).

**Catatan Baris Kritis**
- Baris 15 & 34: Pemakaian `$table->increments('id')` (`INT UNSIGNED`) pada `users` mengharuskan setiap tabel anak yang memasang foreign key ke `users.id` memakai `unsignedInteger`, bukan `foreignId` (`BIGINT UNSIGNED`). Ketidakcocokan tipe ini akan memicu error MySQL errno 150 saat migrasi.
- Baris 17 & 19: Constraint `unique()` pada `email` dan `no_hp` melindungi dari duplikasi akun, tetapi jika nanti tabel memakai soft delete, panjang kolom dan nilai lama perlu penanganan khusus agar email/nomor HP yang sudah dihapus tidak memblokir pendaftaran baru (masalah ini baru ditangani di migrasi lanjutan).

---

## `database/migrations/0001_01_01_000001_create_cache_table.php` (35 baris)

**Konteks File**
Migrasi bawaan Laravel 12 yang menyiapkan penyimpanan cache berbasis database lewat dua tabel: `cache` dan `cache_locks`. Di `asri-boarding-house`, tabel ini dipakai langsung oleh facade `Cache` (misalnya caching data pengaturan atau throttle/rate limiter) selama variabel lingkungan `CACHE_STORE` diarahkan ke `database`.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Mendeklarasikan kelas migrasi anonim dan membuka method `up()` yang akan dipanggil Laravel saat proses migrasi berjalan.
- Fungsi: Mempersiapkan akses ke `Schema` dan `Blueprint` untuk membangun definisi tabel cache di database.
- Kegunaan: Kerangka standar agar Laravel dapat melacak eksekusi file ini di tabel `migrations`.
- Manfaat & Dampak: Tanpa mewarisi `Migration` dan mendefinisikan `up()`, Laravel tidak akan bisa mengeksekusi pembuatan tabel cache.

#### Baris 14-18: Pembuatan tabel `cache`
```php
        Schema::create('cache', function (Blueprint $table) {
            $table->string('key')->primary();
            $table->mediumText('value');
            $table->integer('expiration')->index();
        });
```
- Arti: Membuat tabel `cache` berisi kunci unik sebagai primary key, isi data ter-serialisasi berkapasitas besar, serta waktu kedaluwarsa yang diberi indeks.
- Fungsi: Menjalankan DDL `CREATE TABLE cache` dengan kolom `key` (`VARCHAR(255) PRIMARY KEY`), `value` (`MEDIUMTEXT`, kapasitas hingga sekitar 16 MB di MySQL), dan `expiration` (`INT` menyimpan UNIX timestamp beserta indeksnya).
- Kegunaan: Menyimpan hasil cache aplikasi seperti daftar pengaturan situs, hitungan rate limiter login, atau data sementara lain saat driver cache memakai database.
- Manfaat & Dampak: Indeks pada `expiration` mempercepat proses garbage collection Laravel saat menghapus entri cache yang sudah lewat masa berlakunya. Jika kolom `value` diturunkan ke `TEXT` biasa (64 KB), objek cache berukuran besar bisa terpotong dan merusak hasil unserialize PHP.

#### Baris 20-25: Pembuatan tabel `cache_locks` dan penutup `up()`
```php
        Schema::create('cache_locks', function (Blueprint $table) {
            $table->string('key')->primary();
            $table->string('owner');
            $table->integer('expiration')->index();
        });
    }
```
- Arti: Membuat tabel kunci atomik (`cache_locks`) yang mencatat nama kunci, pemilik lock, dan waktu kedaluwarsa lock, lalu menutup `up()`.
- Fungsi: Menyediakan mekanisme mutex tingkat aplikasi lewat database (`Cache::lock(...)`). Kolom `key` menjadi primary key sehingga database menolak dua proses bersamaan yang mencoba mengklaim lock dengan nama sama.
- Kegunaan: Dipakai Laravel untuk mencegah race condition, misalnya saat `withoutOverlapping()` di scheduler atau job queue berjalan, atau ketika aplikasi memakai `Cache::lock()` pada proses kritis seperti pembuatan tagihan.
- Manfaat & Dampak: Adanya `owner` mencegah proses B melepas lock yang masih dipegang proses A, sedangkan `expiration` berindeks menjamin lock tidak menggantung selamanya jika sebuah worker crash di tengah jalan.

#### Baris 27-35: Method `down()` dan penutup kelas
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('cache');
        Schema::dropIfExists('cache_locks');
    }
};
```
- Arti: Menghapus tabel `cache` dan `cache_locks` bila migrasi di-rollback.
- Fungsi: Mengirim dua pernyataan `DROP TABLE IF EXISTS` ke database tanpa risiko error walau tabel sudah kosong atau tidak ada.
- Kegunaan: Menjaga simetri rollback saat mereset skema database dari awal.
- Manfaat & Dampak: Jika rollback tidak menghapus kedua tabel ini, migrasi ulang (`migrate:refresh`) akan gagal dengan error "Base table or view already exists".

**Catatan Baris Kritis**
- File ini murni boilerplate migrasi bawaan Laravel 12 tanpa logika bisnis khusus atau jalur keamanan sensitif.

---

## `database/migrations/0001_01_01_000002_create_jobs_table.php` (57 baris)

**Konteks File**
Migrasi ketiga bawaan Laravel 12 yang menyiapkan infrastruktur antrean tugas latar belakang (queue) berbasis database lewat tiga tabel: `jobs`, `job_batches`, dan `failed_jobs`. Tabel-tabel ini dipakai setiap kali aplikasi mendispatch job asinkron (seperti pengiriman notifikasi email/WhatsApp di latar belakang) saat `QUEUE_CONNECTION=database`.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Mengimpor komponen skema Laravel dan membuka deklarasi kelas migrasi anonim beserta method `up()`.
- Fungsi: Menyiapkan konteks eksekusi migrasi untuk membuat ketiga tabel antrean.
- Kegunaan: Titik masuk standar yang dipanggil oleh `Migrator` Laravel.
- Manfaat & Dampak: Menjaga format migrasi seragam dengan seluruh proyek sehingga mudah dikelola bersama.

#### Baris 14-22: Pembuatan tabel `jobs` untuk antrean aktif
```php
        Schema::create('jobs', function (Blueprint $table) {
            $table->id();
            $table->string('queue')->index();
            $table->longText('payload');
            $table->unsignedTinyInteger('attempts');
            $table->unsignedInteger('reserved_at')->nullable();
            $table->unsignedInteger('available_at');
            $table->unsignedInteger('created_at');
        });
```
- Arti: Membuat tabel `jobs` yang menampung setiap tugas latar belakang yang sedang menunggu atau sedang dikerjakan worker.
- Fungsi: Mendefinisikan `id` (`BIGINT UNSIGNED AUTO_INCREMENT`), nama antrean `queue` berindeks, data job ter-serialisasi di `payload` (`LONGTEXT`), jumlah percobaan di `attempts` (0-255), waktu pemesanan worker `reserved_at` (bisa `NULL` jika belum diambil), waktu mulai boleh dijalankan `available_at` (untuk delayed job), dan `created_at`.
- Kegunaan: Menampung job antrean aplikasi saat driver queue adalah `database` dan diproses oleh perintah `php artisan queue:work`.
- Manfaat & Dampak: Indeks di `queue` membuat worker cepat memilih job pada antrean tertentu (misalnya `default` atau `notifications`). Kolom `reserved_at` mencegah dua worker memproses job yang sama bersamaan. Jika tipe `payload` terlalu kecil, job yang membawa objek besar akan gagal masuk antrean.

#### Baris 24-35: Pembuatan tabel `job_batches` untuk kelompok job paralel
```php
        Schema::create('job_batches', function (Blueprint $table) {
            $table->string('id')->primary();
            $table->string('name');
            $table->integer('total_jobs');
            $table->integer('pending_jobs');
            $table->integer('failed_jobs');
            $table->longText('failed_job_ids');
            $table->mediumText('options')->nullable();
            $table->integer('cancelled_at')->nullable();
            $table->integer('created_at');
            $table->integer('finished_at')->nullable();
        });
```
- Arti: Membuat tabel pelacak progres sekumpulan job yang dijalankan sebagai satu batch via `Bus::batch()`.
- Fungsi: Menyimpan UUID batch sebagai primary key, nama batch, penghitung jumlah total/tertunda/gagal, daftar ID job yang gagal, opsi callback ter-serialisasi, serta timestamp pembatalan, pembuatan, dan penyelesaian.
- Kegunaan: Memungkinkan aplikasi menjalankan operasi massal (misalnya broadcast pengumuman atau penagihan massal secara paralel bila memakai batch) sambil memantau persentase progresnya.
- Manfaat & Dampak: Memisahkan metadata progres batch dari tabel `jobs` menjaga pembaruan counter tetap terisolasi. Bila tabel ini absen, pemanggilan `Bus::batch()` akan langsung gagal di level database.

#### Baris 37-46: Pembuatan tabel `failed_jobs` dan penutup `up()`
```php
        Schema::create('failed_jobs', function (Blueprint $table) {
            $table->id();
            $table->string('uuid')->unique();
            $table->text('connection');
            $table->text('queue');
            $table->longText('payload');
            $table->longText('exception');
            $table->timestamp('failed_at')->useCurrent();
        });
    }
```
- Arti: Membuat tabel arsip untuk job yang selalu gagal melampaui batas percobaan (`max tries`), lalu menutup method `up()`.
- Fungsi: Merekam identitas unik `uuid`, koneksi dan antrean asal, salinan `payload` job, stack trace lengkap di `exception`, dan waktu kegagalan otomatis (`CURRENT_TIMESTAMP`).
- Kegunaan: Membantu developer dan admin melacak penyebab kegagalan tugas asinkron (misalnya error API WhatsApp/SMTP) lalu menjalankannya ulang lewat `php artisan queue:retry`.
- Manfaat & Dampak: Kolom `uuid` unik memungkinkan retry spesifik satu job tertentu tanpa mengulang semua job yang gagal. Menyimpan stack trace utuh di `longText('exception')` menghindari pemotongan pesan error yang biasanya panjang.

#### Baris 48-57: Method `down()` untuk menghapus ketiga tabel antrean
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('jobs');
        Schema::dropIfExists('job_batches');
        Schema::dropIfExists('failed_jobs');
    }
};
```
- Arti: Menghapus tabel `jobs`, `job_batches`, dan `failed_jobs` saat rollback migrasi dijalankan.
- Fungsi: Memanggil `DROP TABLE IF EXISTS` secara berurutan pada ketiga tabel antrean tersebut.
- Kegunaan: Mengembalikan kondisi skema ke posisi sebelum migrasi queue dijalankan.
- Manfaat & Dampak: Menjamin `migrate:rollback` dan `migrate:fresh` bisa berjalan bersih tanpa menyisakan tabel yatim.

**Catatan Baris Kritis**
- File ini murni boilerplate migrasi queue bawaan Laravel 12 tanpa logika bisnis kustom atau jalur keamanan sensitif.

---

## `database/migrations/2026_01_01_000001_create_kamar_table.php` (29 baris)

**Konteks File**
Migrasi domain pertama untuk entitas inti `asri-boarding-house`: tabel `kamar`. File ini menjadi sumber utama data unit kost yang dipakai oleh model `App\Models\Kamar`, ditampilkan di katalog landing page, dipilih saat reservasi, serta dihubungkan ke tabel `kamar_fasilitas`, `penyewa`, dan `reservasi`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Membuka file migrasi anonim untuk tabel `kamar` dan mendeklarasikan method `up()`.
- Fungsi: Mengimpor `Migration`, `Blueprint`, dan `Schema` agar Laravel dapat mengeksekusi DDL pembuatan tabel.
- Kegunaan: Menjadi migrasi pertama dari rangkaian `2026_01_01_*` yang membangun skema inti bisnis kost.
- Manfaat & Dampak: Urutan timestamp `000001` memastikan tabel `kamar` sudah berdiri sebelum tabel pivot `kamar_fasilitas`, `penyewa`, dan `reservasi` memasang foreign key kepadanya.

#### Baris 11-17: Kolom identitas, tipe, luas, dan tarif bulanan kamar
```php
        Schema::create('kamar', function (Blueprint $table) {
            $table->increments('id');
            $table->string('nomor_kamar', 10)->unique();
            $table->tinyInteger('lantai')->default(1);
            $table->enum('tipe', ['standar', 'deluxe', 'vip'])->default('standar');
            $table->decimal('luas_m2', 5, 2);
            $table->decimal('harga_bulan', 12, 2);
```
- Arti: Membuat tabel `kamar` dengan primary key `id`, nomor kamar unik, nomor lantai, kategori tipe kamar, luas dalam meter persegi, dan harga sewa per bulan.
- Fungsi: Menentukan `id` bertipe `INT UNSIGNED AUTO_INCREMENT`, `nomor_kamar` maksimal 10 karakter dengan unique constraint, `lantai` bertipe `TINYINT` (default 1), `tipe` dibatasi tiga nilai enum (`standar`, `deluxe`, `vip`), `luas_m2` bertipe `DECIMAL(5,2)` (hingga 999.99 m2), dan `harga_bulan` bertipe `DECIMAL(12,2)` (hingga Rp 9.999.999.999,99).
- Kegunaan: Menjadi katalog kamar yang dikelola admin lewat panel manajemen kamar sekaligus sumber acuan harga dasar saat membuat reservasi atau mendaftarkan penyewa baru.
- Manfaat & Dampak: Pemakaian `DECIMAL` untuk `harga_bulan` dan `luas_m2` mencegah galat pembulatan floating-point pada perhitungan keuangan. Namun, panjang `nomor_kamar` yang hanya 10 karakter cukup sempit apabila nanti data di-soft-delete lalu diberi akhiran timestamp agar nomor yang sama bisa dipakai ulang (panjang ini memang nanti diperlebar di migrasi `2026_06_21_150000_increase_nomor_kamar_length.php`).

#### Baris 18-23: Kolom deskripsi, foto, status ketersediaan, dan timestamps
```php
            $table->text('deskripsi')->nullable();
            $table->string('foto', 255)->nullable();
            $table->enum('status', ['tersedia', 'terisi', 'maintenance'])->default('tersedia')->index('idx_status');
            $table->timestamps();
        });
    }
```
- Arti: Melengkapi tabel `kamar` dengan deskripsi opsional, path file foto utama, status hunian berindeks, serta kolom `created_at` dan `updated_at`, lalu menutup `up()`.
- Fungsi: Menyimpan detail kamar dalam teks panjang dan path gambar (boleh kosong), serta mengunci nilai `status` pada tiga kondisi (`tersedia`, `terisi`, `maintenance`) dengan indeks bernama `idx_status`.
- Kegunaan: Mengatur kamar mana saja yang boleh muncul dan bisa dipesan di halaman publik (hanya yang berstatus `tersedia`), serta menampilkan ringkasan okupansi di dashboard admin.
- Manfaat & Dampak: Indeks `idx_status` langsung mempercepat query filter seperti `Kamar::where('status', 'tersedia')` yang sering dipanggil pengunjung landing page. Jika nilai enum `status` diubah sembarangan tanpa menyelaraskan controller dan blade view, filter ketersediaan kamar bisa salah membaca status.

#### Baris 25-29: Method `down()` dan penutup kelas
```php
    public function down(): void
    {
        Schema::dropIfExists('kamar');
    }
};
```
- Arti: Menghapus tabel `kamar` jika migrasi di-rollback.
- Fungsi: Mengeksekusi `DROP TABLE IF EXISTS kamar`.
- Kegunaan: Mendukung rollback penuh maupun reset skema saat pengembangan.
- Manfaat & Dampak: Rollback tabel ini bergantung pada sudah dihapusnya tabel anak (`penyewa`, `reservasi`, `kamar_fasilitas`) yang memegang foreign key ke `kamar.id`.

**Catatan Baris Kritis**
- Baris 13: Unique constraint pada `nomor_kamar` dengan batas hanya 10 karakter akan membatasi pola renaming saat soft delete diterapkan kemudian (sehingga kelak membutuhkan migrasi pelebaran kolom).
- Baris 17: Kolom `harga_bulan` bertipe `decimal(12, 2)` adalah acuan tarif utama. Jika ada perubahan harga kamar di masa depan, perubahan tersebut tidak boleh merusak kontrak penyewa lama (itulah alasan nanti muncul kolom `harga_sewa` terpisah di tabel `penyewa`).

---

## `database/migrations/2026_01_01_000002_create_fasilitas_table.php` (23 baris)

**Konteks File**
Migrasi master data fasilitas kost (`fasilitas`), seperti WiFi, AC, kamar mandi dalam, atau parkir motor. Tabel ini direpresentasikan oleh model `App\Models\Fasilitas` dan nantinya dihubungkan secara many-to-many ke `kamar` melalui tabel pivot `kamar_fasilitas`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Mengimpor kelas migrasi Laravel dan membuka kelas anonim beserta method `up()`.
- Fungsi: Menyiapkan builder skema untuk mendefinisikan tabel `fasilitas`.
- Kegunaan: Menjalankan pembuatan tabel master fasilitas tepat sebelum tabel pivot `kamar_fasilitas` dibuat di migrasi berikutnya (`000003`).
- Manfaat & Dampak: Urutan ini menjamin target foreign key `fasilitas.id` sudah tersedia saat migrasi `kamar_fasilitas` dieksekusi.

#### Baris 11-17: Definisi kolom awal tabel `fasilitas`
```php
        Schema::create('fasilitas', function (Blueprint $table) {
            $table->increments('id');
            $table->string('nama', 100)->unique();
            $table->string('ikon', 50)->nullable();
            $table->timestamp('created_at')->useCurrent();
        });
    }
```
- Arti: Membuat tabel `fasilitas` berisi ID auto-increment, nama fasilitas yang unik, nama kelas ikon opsional, dan cap waktu pembuatan otomatis.
- Fungsi: Membuat tabel dengan `id` (`INT UNSIGNED`), `nama` (`VARCHAR(100) UNIQUE`), `ikon` (`VARCHAR(50)` boleh `NULL`), dan hanya kolom `created_at` dengan default `CURRENT_TIMESTAMP` tanpa `updated_at`.
- Kegunaan: Menyimpan daftar fasilitas standar kost agar admin tidak perlu mengetik ulang fasilitas di setiap kamar, cukup memilih dari daftar master.
- Manfaat & Dampak: Constraint `unique()` pada `nama` mencegah entri duplikat seperti dua kali "AC" atau dua kali "WiFi". Perhatikan pada tahap awal ini belum ada `deskripsi`, `is_active`, maupun `updated_at`; ketiga kolom itu baru ditambahkan pada migrasi `2026_01_01_000010_add_fields_to_fasilitas_table.php`. Jika model Eloquent langsung memakai timestamps penuh sebelum migrasi ke-10 dijalankan, operasi update bisa error karena kolom `updated_at` belum ada.

#### Baris 19-23: Method `down()` dan penutup kelas
```php
    public function down(): void
    {
        Schema::dropIfExists('fasilitas');
    }
};
```
- Arti: Menghapus tabel `fasilitas` saat rollback migrasi.
- Fungsi: Menjalankan `DROP TABLE IF EXISTS fasilitas`.
- Kegunaan: Mengembalikan kondisi database saat migrasi dibatalkan.
- Manfaat & Dampak: Memerlukan penghapusan tabel pivot `kamar_fasilitas` terlebih dahulu agar tidak terblokir constraint foreign key.

**Catatan Baris Kritis**
- Baris 15: Tabel awalnya hanya mendefinisikan `created_at` tanpa `updated_at`. Bila migrasi berhenti sebelum `2026_01_01_000010_add_fields_to_fasilitas_table.php` dijalankan, model Eloquent dengan `$timestamps = true` akan gagal saat melakukan `save()` atau `update()`.

---

## `database/migrations/2026_01_01_000003_create_kamar_fasilitas_table.php` (26 baris)

**Konteks File**
Migrasi pembuat tabel pivot `kamar_fasilitas` yang menghubungkan `kamar` dan `fasilitas` dalam relasi many-to-many. Model `Kamar` dan `Fasilitas` memakai tabel penghubung ini lewat method relasi `belongsToMany()` untuk menyimpan daftar fasilitas apa saja yang melekat pada tiap kamar.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Mendeklarasikan kelas migrasi anonim untuk tabel pivot dan membuka method `up()`.
- Fungsi: Menyiapkan akses ke `Schema` dan `Blueprint` untuk membuat struktur tabel penghubung.
- Kegunaan: Dijalankan tepat sesudah `kamar` (`000001`) dan `fasilitas` (`000002`) terbentuk.
- Manfaat & Dampak: Urutan eksekusi ini wajib dipertahankan supaya kedua tabel induk sudah tersedia sebelum constraint foreign key dipasang.

#### Baris 11-20: Kolom penghubung, foreign key cascade, dan composite primary key
```php
        Schema::create('kamar_fasilitas', function (Blueprint $table) {
            $table->unsignedInteger('kamar_id');
            $table->unsignedInteger('fasilitas_id');
            
            $table->foreign('kamar_id')->references('id')->on('kamar')->onDelete('cascade');
            $table->foreign('fasilitas_id')->references('id')->on('fasilitas')->onDelete('cascade');
            
            $table->primary(['kamar_id', 'fasilitas_id']);
        });
    }
```
- Arti: Membuat tabel pivot tanpa kolom `id` auto-increment, cukup sepasang kolom `kamar_id` dan `fasilitas_id` yang langsung dijadikan primary key gabungan beserta foreign key otomatis hapus.
- Fungsi: Mendefinisikan dua kolom `INT UNSIGNED` sesuai tipe `increments('id')` pada `kamar` dan `fasilitas`, memasang constraint `ON DELETE CASCADE` pada keduanya, dan menetapkan `PRIMARY KEY (kamar_id, fasilitas_id)`.
- Kegunaan: Menyimpan pemetaan seperti "Kamar 101 punya AC, WiFi, dan Lemari" yang dipakai saat form edit kamar memanggil `$kamar->fasilitas()->sync(...)` maupun saat katalog kamar menampilkan ikon fasilitas.
- Manfaat & Dampak: Composite primary key mencegah pasangan kamar dan fasilitas yang sama masuk dua kali tanpa perlu menambah kolom ID tambahan atau indeks unik terpisah. Opsi `onDelete('cascade')` membersihkan baris pivot otomatis saat sebuah kamar atau fasilitas dihapus permanen, sehingga tidak meninggalkan referensi yatim. Jika tipe `unsignedInteger` diubah ke `foreignId` (`BIGINT`), MySQL akan menolak pembuatan foreign key karena `kamar.id` dan `fasilitas.id` bertipe `INT UNSIGNED`.

#### Baris 22-26: Method `down()` dan penutup kelas
```php
    public function down(): void
    {
        Schema::dropIfExists('kamar_fasilitas');
    }
};
```
- Arti: Menghapus tabel pivot `kamar_fasilitas` ketika rollback dijalankan.
- Fungsi: Menjalankan `DROP TABLE IF EXISTS kamar_fasilitas`.
- Kegunaan: Membersihkan relasi many-to-many sebelum `fasilitas` dan `kamar` ikut dihapus pada rollback mundur.
- Manfaat & Dampak: Rollback langsung tuntas karena tidak ada tabel lain yang merujuk ke `kamar_fasilitas`.

**Catatan Baris Kritis**
- Baris 15-16: Pemakaian `onDelete('cascade')` di sini cocok karena pivot hanya menyimpan pemetaan. Namun, jika suatu saat `kamar` atau `fasilitas` memakai soft delete, event `CASCADE` di level database tidak terpicu oleh `deleted_at`, jadi baris pivot tetap tersimpan (sehingga data riwayat fasilitas kamar tidak hilang jika kamar di-restore).

---

## `database/migrations/2026_01_01_000004_create_penyewa_table.php` (37 baris)

**Konteks File**
Migrasi inti yang membentuk tabel `penyewa` untuk menyimpan kontrak dan profil penghuni aktif maupun mantan penghuni kost. Tabel ini dipakai oleh model `App\Models\Penyewa`, menjadi jembatan antara akun login (`users`) dan unit yang ditempati (`kamar`), serta menjadi induk bagi `tagihan`, `log_notifikasi`, `keluhan`, dan referensi balik dari `reservasi`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Mengimpor kelas migrasi Laravel dan membuka definisi method `up()` untuk tabel `penyewa`.
- Fungsi: Menyiapkan eksekusi pembuatan skema tabel penyewa.
- Kegunaan: Dieksekusi setelah `users` dan `kamar` tersedia sehingga foreign key ke kedua tabel bisa langsung terpasang.
- Manfaat & Dampak: Memastikan dependensi tabel induk sudah siap sebelum tabel kontrak penghuni dibangun.

#### Baris 11-18: Kolom identitas relasi, NIK, periode hunian, dan status kontrak
```php
        Schema::create('penyewa', function (Blueprint $table) {
            $table->increments('id');
            $table->unsignedInteger('user_id')->unique();
            $table->unsignedInteger('kamar_id');
            $table->string('nik', 20)->unique();
            $table->date('tanggal_masuk');
            $table->date('tanggal_keluar')->nullable();
            $table->enum('status', ['aktif', 'nonaktif'])->default('aktif');
```
- Arti: Mendefinisikan ID penyewa, tautan ke akun user (unik), tautan ke kamar yang dihuni, nomor KTP unik, tanggal masuk dan keluar, serta status aktif/nonaktif.
- Fungsi: Membuat kolom `id` (`INT UNSIGNED`), `user_id` dengan unique index (memaksa satu user hanya bisa punya satu baris di tabel `penyewa` pada versi skema ini), `kamar_id` tanpa unique (karena satu kamar bisa ditempati bergantian oleh penyewa berbeda dari waktu ke waktu), `nik` maksimal 20 karakter yang unik, serta status enum `['aktif', 'nonaktif']` default `'aktif'`.
- Kegunaan: Mencatat siapa menghuni kamar mana, sejak kapan masuk, apakah sudah checkout (`tanggal_keluar` terisi dan `status = 'nonaktif'`), sekaligus menyimpan identitas KTP resmi penghuni.
- Manfaat & Dampak: Memberi `unique()` langsung pada `user_id` dan `nik` mencegah pendaftaran ganda saat aktif, tetapi memunculkan kendala bisnis ketika mantan penyewa yang sudah keluar ingin menyewa kamar lagi di kemudian hari dengan akun dan NIK yang sama. Batasan unik ketat ini kelak memang direvisi pada migrasi `2026_07_20_102144_fix_penyewa_unique_constraints.php`.

#### Baris 19-26: Kolom jadwal tagihan, skema sewa, deposit, kontak wali, dan timestamps
```php
            $table->tinyInteger('tanggal_billing')->default(1);
            $table->enum('tipe_sewa', ['harian', 'mingguan', 'bulanan'])->default('bulanan');
            $table->tinyInteger('durasi')->default(1);
            $table->decimal('deposit', 12, 2)->default(0);
            $table->string('no_wali', 20);
            $table->string('nama_wali', 100);
            $table->text('catatan')->nullable();
            $table->timestamps();
```
- Arti: Menyimpan tanggal jatuh tempo penagihan bulanan, jenis periode sewa, lama durasi sewa, nominal uang jaminan, kontak darurat wali, catatan tambahan, dan cap waktu.
- Fungsi: Menyediakan kolom `tanggal_billing` (`TINYINT` default tanggal 1 tiap bulan), `tipe_sewa` (`harian`, `mingguan`, `bulanan`), `durasi` (`TINYINT`, maksimal 127), `deposit` (`DECIMAL(12,2)` default 0), serta `no_wali` dan `nama_wali` yang wajib diisi (`NOT NULL`).
- Kegunaan: Dipakai scheduler penagihan otomatis untuk menentukan tanggal terbit tagihan tiap penyewa, mencatat uang jaminan yang perlu dikembalikan saat checkout, dan menyediakan nomor darurat keluarga penghuni bagi admin kost.
- Manfaat & Dampak: Karena `no_wali` dan `nama_wali` bersifat `NOT NULL`, semua proses pendaftaran penyewa (baik dari input admin maupun konversi dari reservasi) harus menyediakan data wali atau nilai bawaan; jika terlewat, query insert akan gagal di level database. Perhatikan pula di versi awal ini belum ada kolom `harga_sewa` (tarif kontrak terkunci baru ditambah di migrasi ke-23).

#### Baris 28-31: Constraint foreign key ke `users` dan `kamar`
```php
            $table->foreign('user_id')->references('id')->on('users')->onDelete('restrict');
            $table->foreign('kamar_id')->references('id')->on('kamar')->onDelete('restrict');
        });
    }
```
- Arti: Mengikat `user_id` ke tabel `users` dan `kamar_id` ke tabel `kamar` dengan aturan larangan hapus permanen jika masih ada data penyewa yang terhubung, lalu menutup `up()`.
- Fungsi: Memasang foreign key dengan `ON DELETE RESTRICT` pada kedua relasi tersebut.
- Kegunaan: Melindungi integritas arsip kontrak kost agar admin tidak bisa tanpa sengaja menghapus permanen data user atau kamar yang memiliki catatan sewa.
- Manfaat & Dampak: Jika seseorang mencoba menjalankan `DELETE FROM kamar WHERE id = ...` pada kamar yang pernah disewa, database langsung menolak dengan error integritas referensial. Ini menyelamatkan data keuangan dan riwayat hunian dari kehilangan referensi, sekaligus mendorong aplikasi memakai soft delete atau status nonaktif.

#### Baris 33-37: Method `down()` dan penutup kelas
```php
    public function down(): void
    {
        Schema::dropIfExists('penyewa');
    }
};
```
- Arti: Menghapus tabel `penyewa` saat migrasi di-rollback.
- Fungsi: Mengeksekusi `DROP TABLE IF EXISTS penyewa`.
- Kegunaan: Bagian dari mekanisme reset dan rollback skema Laravel.
- Manfaat & Dampak: Hanya bisa berjalan setelah tabel anak (`tagihan`, `log_notifikasi`, `keluhan`, dan referensi dari `reservasi`) sudah dihapus atau dilepas lebih dulu.

**Catatan Baris Kritis**
- Baris 13 & 15: Constraint `unique()` mutlak pada `user_id` dan `nik` membuat satu akun tidak bisa memiliki dua baris riwayat sewa (misalnya keluar lalu daftar lagi di tahun berikutnya). Inilah alasan munculnya migrasi perbaikan `2026_07_20_102144_fix_penyewa_unique_constraints.php`.
- Baris 28-29: Opsi `onDelete('restrict')` melindungi data penyewa dari penghapusan berantai, tapi kode penghapusan user/kamar harus menghormati aturan ini (atau memakai soft delete) agar tidak memicu `Integrity constraint violation` di produksi.

---

## `database/migrations/2026_01_01_000005_create_tagihan_table.php` (38 baris)

**Konteks File**
Migrasi pusat modul penagihan bulanan `asri-boarding-house`: tabel `tagihan`. Tabel ini dikelola oleh model `App\Models\Tagihan`, dibuat oleh admin atau perintah artisan/scheduler penagihan bulanan, dibayar oleh penyewa (baik tunai maupun lewat Midtrans), dan direferensikan oleh tabel `pembayaran` serta `log_notifikasi`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Menyiapkan kelas migrasi anonim dan membuka method `up()` untuk membangun tabel `tagihan`.
- Fungsi: Mengimpor builder skema Laravel agar DDL dapat dikirim ke database.
- Kegunaan: Dijalankan segera setelah tabel `penyewa` (`000004`) berdiri.
- Manfaat & Dampak: Memastikan `penyewa.id` siap direferensikan sebagai foreign key.

#### Baris 11-18: Identitas tagihan, nomor order Midtrans, periode, dan tenggat waktu
```php
        Schema::create('tagihan', function (Blueprint $table) {
            $table->increments('id');
            $table->unsignedInteger('penyewa_id');
            $table->string('order_id', 50)->unique();
            $table->tinyInteger('periode_bulan');
            $table->smallInteger('periode_tahun');
            $table->date('tanggal_tagihan');
            $table->date('tanggal_jatuh_tempo');
```
- Arti: Mendefinisikan ID tagihan, ID penyewa tertagih, kode unik `order_id`, bulan dan tahun periode tagihan, serta tanggal terbit dan tanggal jatuh tempo.
- Fungsi: Membuat `id` (`INT UNSIGNED`), `penyewa_id` (`INT UNSIGNED`), `order_id` (`VARCHAR(50) UNIQUE`), `periode_bulan` (`TINYINT`, nilai 1-12), `periode_tahun` (`SMALLINT`, misal 2026), dan dua kolom tanggal (`DATE`).
- Kegunaan: `order_id` menjadi kunci rekonsiliasi utama yang dikirim ke Midtrans Snap dan dicocokkan kembali saat webhook notifikasi pembayaran masuk. Kolom `periode_bulan` dan `periode_tahun` memisahkan tagihan setiap bulan dengan jelas, sedangkan `tanggal_jatuh_tempo` jadi patokan hitung denda keterlambatan.
- Manfaat & Dampak: Membuat `order_id` unik mencegah pengiriman nomor transaksi kembar ke Midtrans (yang pasti ditolak oleh gateway pembayaran). Jika `order_id` tidak unik, callback webhook Midtrans bisa salah melunasi tagihan penyewa lain.

#### Baris 19-26: Komponen nominal, keterlambatan, status, metode bayar, dan timestamps
```php
            $table->decimal('nominal_pokok', 12, 2);
            $table->decimal('nominal_denda', 12, 2)->default(0);
            $table->decimal('nominal_total', 12, 2);
            $table->tinyInteger('bulan_keterlambatan')->default(0);
            $table->enum('status', ['pending', 'lunas', 'gagal', 'kadaluarsa'])->default('pending');
            $table->enum('metode_pembayaran', ['midtrans', 'cash', ''])->nullable();
            $table->text('keterangan')->nullable();
            $table->timestamps();
```
- Arti: Menyimpan rincian uang tagihan (pokok, denda, total), jumlah bulan terlambat, status pembayaran, metode pelunasan, catatan opsional, dan timestamps.
- Fungsi: Memakai `DECIMAL(12,2)` untuk ketiga nominal agar perhitungan uang presisi, `bulan_keterlambatan` bertipe `TINYINT` default `0`, `status` enum empat nilai default `'pending'`, serta `metode_pembayaran` enum `['midtrans', 'cash', '']` yang juga `nullable`.
- Kegunaan: Memisahkan `nominal_pokok` dan `nominal_denda` sehingga saat cron keterlambatan memperbarui denda, harga pokok sewa tetap tercatat utuh dan bisa ditampilkan terpisah pada invoice penyewa.
- Manfaat & Dampak: Ada dua hal menarik di sini. Pertama, `metode_pembayaran` mengizinkan string kosong `''` selain `NULL`, kemungkinan untuk kompatibilitas input form lama yang mengirim string kosong saat belum dipilih. Kedua, nilai enum `status` belum memuat `'terlambat'` di versi awal ini (nilai `'terlambat'` baru ditambahkan di migrasi ke-40, `2026_07_20_102435_add_terlambat_to_tagihan_status.php`).

#### Baris 28-32: Foreign key, unique periode ganda, dan composite index cron
```php
            $table->foreign('penyewa_id')->references('id')->on('penyewa')->onDelete('restrict');
            $table->unique(['penyewa_id', 'periode_bulan', 'periode_tahun'], 'uq_periode');
            $table->index(['status', 'tanggal_jatuh_tempo'], 'idx_tagihan_cron_keterlambatan');
        });
    }
```
- Arti: Memasang foreign key ke `penyewa`, aturan anti-duplikasi tagihan dalam periode bulan-tahun yang sama, dan indeks gabungan khusus untuk job pengecekan keterlambatan, lalu menutup `up()`.
- Fungsi: `onDelete('restrict')` mencegah penghapusan penyewa yang masih punya riwayat tagihan; `uq_periode` memblokir dua tagihan untuk `(penyewa_id, periode_bulan, periode_tahun)` yang sama di level database; `idx_tagihan_cron_keterlambatan` mengindeks pasangan `(status, tanggal_jatuh_tempo)`.
- Kegunaan: `uq_periode` jadi pengaman terakhir bila scheduler penagihan bulanan tak sengaja terpicu dua kali atau admin menekan tombol generate tagihan ganda. Indeks cron mempercepat query harian seperti `WHERE status = 'pending' AND tanggal_jatuh_tempo < CURDATE()`.
- Manfaat & Dampak: Tanpa `uq_periode`, bug race condition pada cron bisa membuat satu penyewa ditagih dua kali di bulan yang sama. Tanpa `idx_tagihan_cron_keterlambatan`, seiring ribuan riwayat tagihan menumpuk, query cron harian harus memindai seluruh tabel (`full table scan`).

#### Baris 34-38: Method `down()` dan penutup kelas
```php
    public function down(): void
    {
        Schema::dropIfExists('tagihan');
    }
};
```
- Arti: Menghapus tabel `tagihan` ketika migrasi dibatalkan.
- Fungsi: Menjalankan `DROP TABLE IF EXISTS tagihan`.
- Kegunaan: Mengembalikan kondisi skema saat rollback.
- Manfaat & Dampak: Baru bisa berhasil setelah tabel `pembayaran` (yang mereferensikan `tagihan.id`) sudah dihapus terlebih dahulu.

**Catatan Baris Kritis**
- Baris 14: `order_id` bersifat `unique()` dan jadi kunci utama pencocokan webhook Midtrans; panjang 50 karakter harus selalu dijaga agar format order ID generator tidak terpotong.
- Baris 24: Adanya nilai `''` (string kosong) di dalam enum `metode_pembayaran` sekaligus `nullable()` dapat menimbulkan inkonsistensi query (`WHERE metode_pembayaran IS NULL` tidak akan menangkap baris berisi `''`), jadi kode aplikasi sebaiknya konsisten menyimpan `null` jika belum dibayar.
- Baris 29: Constraint `uq_periode` adalah pagar utama mencegah double billing bulanan di level database.

---

## `database/migrations/2026_01_01_000006_create_pembayaran_table.php` (36 baris)

**Konteks File**
Migrasi pencatat transaksi pembayaran (`pembayaran`) untuk setiap tagihan kost, baik pembayaran daring lewat Midtrans maupun pelunasan tunai di tempat yang dikonfirmasi admin. Tabel ini dikelola model `App\Models\Pembayaran` dan berelasi langsung dengan `tagihan` dan `users`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Mendeklarasikan kelas migrasi anonim dan membuka method `up()` untuk tabel `pembayaran`.
- Fungsi: Menyiapkan builder skema Laravel untuk eksekusi DDL.
- Kegunaan: Dijalankan setelah `tagihan` (`000005`) dan `users` (`000000`) terbentuk.
- Manfaat & Dampak: Memastikan target kedua foreign key (`tagihan.id` dan `users.id`) sudah ada di database.

#### Baris 11-18: Identitas pembayaran, relasi tagihan, detail kanal Midtrans, dan nominal
```php
        Schema::create('pembayaran', function (Blueprint $table) {
            $table->increments('id');
            $table->unsignedInteger('tagihan_id');
            $table->string('transaction_id', 100)->unique();
            $table->string('payment_type', 50)->nullable();
            $table->string('bank', 20)->nullable();
            $table->string('va_number', 30)->nullable();
            $table->decimal('nominal', 12, 2);
```
- Arti: Mendefinisikan kolom ID pembayaran, referensi `tagihan_id`, kode unik transaksi (`transaction_id`), tipe pembayaran (misalnya `bank_transfer` atau `qris`), nama bank, nomor virtual account, dan nominal uang yang dibayar.
- Fungsi: Memasang constraint `unique()` pada `transaction_id` (`VARCHAR(100)`) agar satu transaksi dari payment gateway atau kasir tunai tidak tercatat ganda, serta `DECIMAL(12,2)` pada `nominal`.
- Kegunaan: Menyimpan bukti transaksi dan menampilkan info nomor Virtual Account / bank yang sedang aktif atau sudah dibayar pada halaman detail tagihan penyewa.
- Manfaat & Dampak: Unique constraint pada `transaction_id` berfungsi sebagai idempotency guard di level database: jika Midtrans mengirim ulang webhook yang sama berkali-kali (retry otomatis), sistem tidak akan membuat baris pembayaran duplikat untuk `transaction_id` yang identik.

#### Baris 19-25: Status Midtrans, konfirmasi admin, keamanan webhook, payload mentah, dan path PDF
```php
            $table->string('status_midtrans', 50)->nullable();
            $table->unsignedInteger('dikonfirmasi_oleh')->nullable();
            $table->string('signature_key', 255)->nullable();
            $table->json('response_json')->nullable();
            $table->dateTime('tanggal_bayar')->nullable();
            $table->string('pdf_path', 255)->nullable();
            $table->timestamps();
```
- Arti: Melengkapi catatan pembayaran dengan status mentah dari Midtrans, ID admin pengonfirmasi (khusus bayar tunai), tanda tangan kriptografi webhook (`signature_key`), arsip payload JSON penuh dari Midtrans, waktu pelunasan, lokasi file PDF kwitansi, serta timestamps.
- Fungsi: Kolom `dikonfirmasi_oleh` bertipe `INT UNSIGNED NULLABLE` (diisi ID admin saat konfirmasi manual, `NULL` bila otomatis via Midtrans); `response_json` bertipe `JSON` untuk menyimpan seluruh respons gateway apa adanya; `pdf_path` menyimpan jalur file kwitansi.
- Kegunaan: Mempermudah audit keuangan dan investigasi bila terjadi sengketa pembayaran (karena payload mentah `response_json` dan `signature_key` tersimpan rapi), serta mencatat akuntabilitas admin mana yang menerima pembayaran cash.
- Manfaat & Dampak: Menyimpan `response_json` sangat membantu debugging sengketa webhook tanpa harus mengandalkan log file server yang bisa terhapus. Menariknya, kolom `pdf_path` di baris 24 belakangan dihapus lewat migrasi ke-41 (`2026_09_22_154815_remove_pdf_path_from_pembayaran_table.php`) setelah sistem beralih men-generate kwitansi PDF secara on-the-fly tanpa menyimpan file di storage.

#### Baris 27-30: Constraint foreign key ke `tagihan` dan `users`
```php
            $table->foreign('tagihan_id')->references('id')->on('tagihan')->onDelete('restrict');
            $table->foreign('dikonfirmasi_oleh')->references('id')->on('users')->onDelete('set null');
        });
    }
```
- Arti: Memasang aturan relasi dari `tagihan_id` ke `tagihan` (tolak hapus) dan dari `dikonfirmasi_oleh` ke `users` (ubah jadi `NULL` jika admin dihapus), lalu menutup `up()`.
- Fungsi: `onDelete('restrict')` pada `tagihan_id` melarang penghapusan tagihan yang sudah memiliki transaksi pembayaran; `onDelete('set null')` pada `dikonfirmasi_oleh` menjaga record pembayaran tetap utuh walau akun admin pemverifikasi suatu saat dihapus.
- Kegunaan: Menjaga jejak audit keuangan kost tetap utuh walaupun struktur pengelola atau akun admin berubah.
- Manfaat & Dampak: Pemilihan kebijakan berbeda antara `restrict` (untuk objek finansial `tagihan`) dan `set null` (untuk aktor opsional `dikonfirmasi_oleh`) sudah tepat guna. Jika `dikonfirmasi_oleh` salah dipasang `cascade`, menghapus satu akun mantan admin akan ikut memusnahkan seluruh riwayat pembayaran tunai yang pernah ia konfirmasi.

#### Baris 32-36: Method `down()` dan penutup kelas
```php
    public function down(): void
    {
        Schema::dropIfExists('pembayaran');
    }
};
```
- Arti: Menghapus tabel `pembayaran` saat rollback migrasi.
- Fungsi: Mengeksekusi `DROP TABLE IF EXISTS pembayaran`.
- Kegunaan: Membongkar tabel transaksi ketika melakukan rollback atau reset database.
- Manfaat & Dampak: Karena tidak ada tabel anak yang merujuk ke `pembayaran`, penghapusan ini aman dijalankan sebelum rollback `tagihan`.

**Catatan Baris Kritis**
- Baris 14: `transaction_id` unique merupakan pelindung idempotensi untuk mencegah pencatatan pembayaran ganda akibat webhook Midtrans yang dikirim ulang.
- Baris 21-22: `signature_key` dan `response_json` terkait langsung dengan keamanan dan audit integrasi Midtrans; jangan sampai terekspos ke API publik atau tampilan penyewa biasa karena berisi metadata internal gateway.
- Baris 27: `onDelete('restrict')` mencegah penghapusan `tagihan` yang sudah ada bukti bayarnya sehingga laporan keuangan tetap konsisten.

---

## `database/migrations/2026_01_01_000007_create_log_notifikasi_table.php` (30 baris)

**Konteks File**
Migrasi tabel `log_notifikasi` untuk merekam setiap pengiriman pesan pengingat atau pemberitahuan ke penyewa lewat WhatsApp, email, atau sistem internal. Tabel ini dipakai oleh model `App\Models\LogNotifikasi` dan layanan notifikasi kost (seperti pengingat jatuh tempo dan konfirmasi lunas) sebagai jejak audit pengiriman sekaligus pencegah pengiriman berulang.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Mendeklarasikan kelas migrasi anonim dan membuka method `up()` untuk tabel `log_notifikasi`.
- Fungsi: Menyiapkan pemanggilan `Schema::create()`.
- Kegunaan: Dieksekusi setelah `penyewa` dan `tagihan` dibuat.
- Manfaat & Dampak: Memastikan tabel `penyewa` siap menjadi target foreign key.

#### Baris 11-20: Kolom penerima, kanal, event, status, isi pesan, error, dan waktu kirim
```php
        Schema::create('log_notifikasi', function (Blueprint $table) {
            $table->increments('id');
            $table->unsignedInteger('penyewa_id');
            $table->unsignedInteger('tagihan_id')->nullable();
            $table->enum('channel', ['whatsapp', 'email', 'system']);
            $table->string('event', 50);
            $table->enum('status', ['sukses', 'gagal']);
            $table->text('pesan')->nullable();
            $table->text('error_msg')->nullable();
            $table->timestamp('created_at')->useCurrent();
```
- Arti: Membuat kolom identitas log, ID penyewa penerima, ID tagihan terkait (opsional), kanal pengiriman, nama kejadian pemicu, status keberhasilan, isi pesan, detail error bila gagal, dan waktu pencatatan otomatis.
- Fungsi: `tagihan_id` dibuat `nullable` agar notifikasi non-tagihan (misalnya selamat datang atau pengumuman) tetap bisa dicatat; `channel` dibatasi pada `'whatsapp'`, `'email'`, atau `'system'`; `status` hanya `'sukses'` atau `'gagal'`; dan hanya ada `created_at` dengan default `CURRENT_TIMESTAMP` tanpa `updated_at`.
- Kegunaan: Memungkinkan admin memeriksa lewat dashboard apakah pengingat WhatsApp H-3 atau notifikasi denda benar-benar terkirim ke penyewa, atau gagal karena nomor salah / gateway Fonnte bermasalah (`error_msg`).
- Manfaat & Dampak: Menghilangkan `updated_at` masuk akal karena baris log bersifat append-only (hanya ditulis sekali, tidak diedit). Model Eloquent yang memakai tabel ini harus menonaktifkan `UPDATED_AT` (`const UPDATED_AT = null;`) atau `$timestamps = false` supaya Eloquent tidak mencoba mengisi kolom `updated_at` yang memang tidak ada.

#### Baris 22-24: Foreign key `penyewa_id` dan penutup `up()`
```php
            $table->foreign('penyewa_id')->references('id')->on('penyewa')->onUpdate('cascade');
        });
    }
```
- Arti: Memasang foreign key dari `penyewa_id` ke `penyewa.id` dengan aturan `ON UPDATE CASCADE`, lalu menutup definisi tabel dan `up()`.
- Fungsi: Menjamin setiap log selalu mengacu pada `penyewa_id` yang valid. Karena `onDelete()` tidak disebutkan secara eksplisit, MySQL menerapkan perilaku bawaan `RESTRICT` (menolak hapus `penyewa` selama masih punya log). Sementara itu, kolom `tagihan_id` sengaja atau belum dipasangi constraint foreign key di migrasi ini.
- Kegunaan: Menjaga konsistensi referensi penerima notifikasi apabila suatu saat ID penyewa diperbarui, sekaligus mencegah log kehilangan pemiliknya.
- Manfaat & Dampak: Ketiadaan foreign key dan indeks pada `tagihan_id` punya dua sisi: di satu sisi tidak mengunci penghapusan/operasi tabel `tagihan`, tapi di sisi lain database tidak otomatis mencegah `tagihan_id` yang tidak valid dan pencarian log berdasarkan `tagihan_id` belum memakai indeks (indeks performa baru ditambahkan di migrasi optimasi belakangan).

#### Baris 26-30: Method `down()` dan penutup kelas
```php
    public function down(): void
    {
        Schema::dropIfExists('log_notifikasi');
    }
};
```
- Arti: Menghapus tabel `log_notifikasi` saat rollback migrasi.
- Fungsi: Menjalankan `DROP TABLE IF EXISTS log_notifikasi`.
- Kegunaan: Membersihkan tabel log ketika rollback dijalankan.
- Manfaat & Dampak: Aman dijalankan kapan saja saat rollback mundur sebelum tabel `penyewa` dihapus.

**Catatan Baris Kritis**
- Baris 14 & 22: Kolom `tagihan_id` tidak diberi foreign key maupun indeks di file ini, sedangkan `penyewa_id` hanya menetapkan `onUpdate('cascade')` tanpa `onDelete(...)` eksplisit (berarti default `RESTRICT` di MySQL). Jika suatu saat ada kebutuhan hapus permanen data `penyewa`, tabel `log_notifikasi` akan ikut memblokir operasi tersebut.

---

## `database/migrations/2026_01_01_000008_create_reservasi_table.php` (58 baris)

**Konteks File**
Migrasi utama untuk fitur pemesanan kamar daring (booking): tabel `reservasi`. Tabel ini dikelola oleh model `App\Models\Reservasi` dan menghubungkan empat entitas sekaligus (`users` sebagai pemesan, `kamar` yang dipesan, `users` sebagai admin konfirmasi, serta `penyewa` hasil konversi setelah reservasi disetujui). Selain transaksi pembayaran penuh maupun DP via Midtrans/tunai, tabel ini juga menjadi induk bagi percakapan `chat_messages`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Membuka kelas migrasi anonim untuk tabel `reservasi` beserta method `up()`.
- Fungsi: Menyiapkan pembuatan tabel pemesanan kamar menggunakan `Schema::create()`.
- Kegunaan: Dieksekusi setelah `users`, `kamar`, dan `penyewa` ada di database agar seluruh foreign key langsung valid.
- Manfaat & Dampak: Menjaga urutan ketergantungan skema tetap rapi saat `migrate` berjalan dari awal.

#### Baris 11-19: Primary key 64-bit dan empat kolom foreign key
```php
        Schema::create('reservasi', function (Blueprint $table) {
            $table->id();
            
            // Foreign Key Columns
            $table->unsignedInteger('user_id');
            $table->unsignedInteger('kamar_id');
            $table->unsignedInteger('dikonfirmasi_oleh')->nullable();
            $table->unsignedInteger('penyewa_id')->nullable();
```
- Arti: Membuat primary key `id` bertipe big integer diikuti empat kolom relasi: pemesan, kamar tujuan, admin yang mengonfirmasi (opsional), dan ID penyewa yang terbentuk setelah check-in (opsional).
- Fungsi: `$table->id()` membuat `BIGINT UNSIGNED AUTO_INCREMENT` (berbeda dari tabel-tabel sebelumnya yang memakai `increments()` 32-bit), sementara keempat kolom FK tetap memakai `unsignedInteger` agar klop dengan `INT UNSIGNED` milik `users`, `kamar`, dan `penyewa`.
- Kegunaan: Melacak seluruh siklus hidup pemesanan, mulai dari calon penghuni memilih kamar (`user_id`, `kamar_id`), diverifikasi admin (`dikonfirmasi_oleh`), hingga resmi menjadi penghuni (`penyewa_id`).
- Manfaat & Dampak: Perbedaan tipe PK `reservasi.id` (`BIGINT UNSIGNED`) dengan tabel awal (`INT UNSIGNED`) wajib diperhatikan oleh tabel anak seperti `chat_messages`, yang harus memakai `unsignedBigInteger('reservasi_id')`. Jika `dikonfirmasi_oleh` dan `penyewa_id` tidak `nullable`, pemesanan baru yang statusnya masih `pending` tidak akan bisa disimpan.

#### Baris 20-31: Kolom durasi sewa, harga, status booking, dan skema uang muka (DP)
```php
            // Business Attribute Columns
            $table->enum('tipe_sewa', ['harian', 'mingguan', 'bulanan'])->default('bulanan');
            $table->date('tanggal_mulai');
            $table->date('tanggal_selesai');
            $table->tinyInteger('durasi')->default(1);
            $table->decimal('total_harga', 12, 2);
            $table->enum('status', ['pending', 'dp', 'lunas', 'dikonfirmasi', 'batal'])->default('pending');
            $table->enum('metode_pembayaran', ['midtrans', 'cash'])->nullable();
            $table->boolean('is_dp')->default(false);
            $table->decimal('nominal_dp', 12, 2)->default(0);
            $table->decimal('nominal_sisa', 12, 2)->default(0);
```
- Arti: Menyimpan jenis sewa, rentang tanggal menginap, durasi, total biaya, status alur reservasi, metode pembayaran, serta rincian pembayaran bertahap (DP dan sisa pelunasan).
- Fungsi: Menetapkan lima tahap status (`pending`, `dp`, `lunas`, `dikonfirmasi`, `batal`), membatasi `metode_pembayaran` pada `'midtrans'` atau `'cash'` (boleh `NULL`), dan memakai `DECIMAL(12,2)` pada `total_harga`, `nominal_dp`, serta `nominal_sisa` disertai flag boolean `is_dp`.
- Kegunaan: Mendukung dua skenario pembayaran reservasi di `asri-boarding-house`: bayar lunas langsung di awal atau bayar DP lebih dulu (misalnya 30-50%) lalu melunasi `nominal_sisa` sebelum atau saat check-in.
- Manfaat & Dampak: Menyimpan `nominal_dp` dan `nominal_sisa` secara eksplisit mempermudah penghitungan tagihan pelunasan tanpa harus menghitung ulang persentase yang bisa berubah di pengaturan. Catatan kecil: `durasi` memakai `tinyInteger` (nilai maksimum 127), sehingga cocok untuk sewa hingga puluhan bulan/minggu/hari, tapi akan overflow jika ada skenario sewa harian melebihi 127 hari.

#### Baris 32-40: Kolom integrasi Midtrans, catatan dua arah, waktu konfirmasi, dan timestamps
```php
            // Transaction & Log Columns
            $table->string('snap_token', 255)->nullable();
            $table->string('order_id', 100)->unique()->nullable();
            $table->string('transaction_id', 100)->nullable();
            $table->text('catatan_user')->nullable();
            $table->text('catatan_admin')->nullable();
            $table->dateTime('tanggal_konfirmasi')->nullable();
            $table->timestamps();
```
- Arti: Menyimpan token pop-up Midtrans Snap, nomor order unik, ID transaksi pembayaran, pesan dari calon penghuni, catatan balasan/alasan dari admin, timestamp konfirmasi, dan cap waktu standar.
- Fungsi: `order_id` diberi `unique()->nullable()`, yang di MySQL mengizinkan banyak baris bernilai `NULL` (untuk reservasi tunai atau belum bayar) namun tetap melarang dua baris memakai kode `order_id` non-null yang sama. `snap_token` menyimpan token agar penyewa bisa membuka ulang jendela pembayaran tanpa perlu request token baru ke Midtrans.
- Kegunaan: Menopang proses checkout Midtrans pada halaman reservasi dan komunikasi administratif (seperti alasan penolakan/pembatalan di `catatan_admin`).
- Manfaat & Dampak: Menyimpan `snap_token` menghemat pemanggilan API ke Midtrans saat pengguna me-refresh halaman bayar. Jika `order_id` tidak unik, webhook Midtrans untuk reservasi bisa bentrok dan melunasi booking yang salah.

#### Baris 41-52: Foreign key constraints, tiga indeks performa, dan penutup `up()`
```php
            // Foreign Key Constraints
            $table->foreign('user_id')->references('id')->on('users')->restrictOnDelete();
            $table->foreign('kamar_id')->references('id')->on('kamar')->restrictOnDelete();
            $table->foreign('dikonfirmasi_oleh')->references('id')->on('users')->nullOnDelete();
            $table->foreign('penyewa_id')->references('id')->on('penyewa')->nullOnDelete();

            // Indeks perlindungan untuk pencarian query dan optimasi performance
            $table->index('status');
            $table->index('kamar_id');
            $table->index(['tanggal_mulai', 'tanggal_selesai']);
        });
    }
```
- Arti: Mengikat keempat foreign key dengan aturan penghapusan masing-masing dan memasang tiga indeks untuk mempercepat filter status, pencarian per kamar, dan pengecekan bentrok tanggal, lalu menutup `up()`.
- Fungsi: `restrictOnDelete()` melindungi `users` dan `kamar` agar tidak terhapus jika pernah dipakai reservasi; `nullOnDelete()` membiarkan histori reservasi tetap utuh jika akun admin pengonfirmasi atau data `penyewa` dihapus. Tiga indeks dibuat terpisah: `status`, `kamar_id`, dan composite index `['tanggal_mulai', 'tanggal_selesai']`.
- Kegunaan: Mempercepat halaman daftar reservasi admin (filter berdasarkan tab `status`) dan pemeriksaan ketersediaan jadwal kamar supaya tidak terjadi double booking di tanggal yang tumpang tindih.
- Manfaat & Dampak: Indeks `kamar_id` dan `['tanggal_mulai', 'tanggal_selesai']` sudah membantu, meski untuk query overlap check yang memfilter `kamar_id`, `status`, dan rentang tanggal sekaligus, indeks gabungan yang lebih spesifik baru ditambahkan pada migrasi `2026_07_11_103429_add_indexes_for_overlap_check.php`.

#### Baris 54-58: Method `down()` dan penutup kelas
```php
    public function down(): void
    {
        Schema::dropIfExists('reservasi');
    }
};
```
- Arti: Menghapus tabel `reservasi` saat rollback.
- Fungsi: Menjalankan `DROP TABLE IF EXISTS reservasi`.
- Kegunaan: Mengembalikan kondisi skema database saat rollback migrasi.
- Manfaat & Dampak: Baru bisa dijalankan sesudah `chat_messages` dihapus lebih dulu karena ada foreign key `reservasi_id` dari sana.

**Catatan Baris Kritis**
- Baris 12: Pemakaian `$table->id()` (`BIGINT UNSIGNED`) berbeda dengan tabel-tabel sebelumnya yang memakai `increments()` (`INT UNSIGNED`); tabel anak seperti `chat_messages` wajib memakai `unsignedBigInteger` saat mereferensikannya.
- Baris 34: `order_id` bersifat `unique()->nullable()`, jadi penghubung utama webhook Midtrans khusus reservasi agar tidak terjadi salah lunas atau duplikasi order.
- Baris 42-45: Campuran `restrictOnDelete()` (untuk `user_id` dan `kamar_id`) serta `nullOnDelete()` (untuk `dikonfirmasi_oleh` dan `penyewa_id`) mencegah hilangnya arsip transaksi pemesanan sekaligus menjaga agar penghapusan data opsional tidak macet.

---

## `database/migrations/2026_01_01_000009_create_chat_messages_table.php` (35 baris)

**Konteks File**
Migrasi pembuat tabel `chat_messages` untuk percakapan dua arah antara calon penyewa (atau penyewa) dan admin yang terikat pada satu transaksi `reservasi`. Model `App\Models\ChatMessage` menggunakan tabel ini untuk menampilkan riwayat chat di halaman detail reservasi dan menghitung badge pesan belum dibaca.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Membuka kelas migrasi anonim dan method `up()` untuk tabel `chat_messages`.
- Fungsi: Menyiapkan eksekusi DDL melalui facade `Schema`.
- Kegunaan: Dijalankan persis setelah tabel `reservasi` (`000008`) dibuat.
- Manfaat & Dampak: Urutan ini menjamin `reservasi.id` sudah tersedia sebelum foreign key dipasang.

#### Baris 11-22: Primary key, kolom relasi berbeda ukuran bit, isi pesan, status baca, dan cap waktu
```php
        Schema::create('chat_messages', function (Blueprint $table) {
            $table->id();
            
            // Foreign Key Columns
            $table->unsignedBigInteger('reservasi_id');
            $table->unsignedInteger('sender_id');
            
            // Attribute Columns
            $table->text('message');
            $table->boolean('is_read')->default(false);
            $table->timestamp('created_at')->useCurrent();
```
- Arti: Mendefinisikan ID pesan (`BIGINT`), referensi `reservasi_id` (`BIGINT`), referensi pengirim `sender_id` (`INT`), teks pesan, penanda sudah dibaca (`is_read`), dan waktu kirim otomatis (`created_at`).
- Fungsi: Menyelaraskan tipe `reservasi_id` dengan `reservasi.id` (`BIGINT UNSIGNED`) dan `sender_id` dengan `users.id` (`INT UNSIGNED`). Tabel ini tidak membuat `updated_at`, hanya `created_at` dengan default `CURRENT_TIMESTAMP`, sementara `is_read` memakai `BOOLEAN` default `false`.
- Kegunaan: Menampung setiap gelembung pesan pada fitur chat reservasi dan menandai pesan mana yang belum dibaca oleh lawan bicara agar muncul notifikasi angka unread.
- Manfaat & Dampak: Ketelitian mencocokkan ukuran integer (64-bit vs 32-bit) mencegah kegagalan pembuatan foreign key di MySQL. Karena kolom `updated_at` tidak ada, model `ChatMessage` wajib menonaktifkan `UPDATED_AT` agar operasi update `is_read = true` tidak gagal mencari kolom yang tidak eksis.

#### Baris 23-29: Foreign key cascade, catatan TODO indeks, dan penutup `up()`
```php
            // Foreign Key Constraints
            $table->foreign('reservasi_id')->references('id')->on('reservasi')->cascadeOnDelete();
            $table->foreign('sender_id')->references('id')->on('users')->cascadeOnDelete();

            // TODO: Tambahkan pengaturan indeks pada kolom 'reservasi_id' dan 'created_at'.
        });
    }
```
- Arti: Memasang aturan hapus berantai (`ON DELETE CASCADE`) untuk `reservasi_id` dan `sender_id`, menyertakan komentar TODO untuk penambahan indeks performa, lalu menutup `up()`.
- Fungsi: Bila sebuah reservasi atau akun user dihapus permanen, seluruh baris chat terkait ikut terhapus otomatis dari database. Pada baris 27 terlihat pengembang sengaja meninggalkan catatan TODO karena indeks gabungan belum dipasang pada fase awal ini.
- Kegunaan: Menjaga kebersihan data chat agar tidak tersisa pesan yatim ketika reservasi uji atau akun dihapus.
- Manfaat & Dampak: Ketiadaan indeks khusus pada `(reservasi_id, created_at)` atau `(reservasi_id, is_read, sender_id)` di tahap ini membuat polling chat (mengambil pesan terbaru dan menghitung unread) kurang efisien saat volume chat membesar. Catatan TODO tersebut belakangan benar-benar ditindaklanjuti pada migrasi `2026_06_21_160000_add_indexes_to_chat_messages_and_tagihan_tables.php` dan `2026_06_29_100000_optimize_chat_messages_indexes.php`.

#### Baris 31-35: Method `down()` dan penutup kelas
```php
    public function down(): void
    {
        Schema::dropIfExists('chat_messages');
    }
};
```
- Arti: Menghapus tabel `chat_messages` saat migrasi di-rollback.
- Fungsi: Mengeksekusi `DROP TABLE IF EXISTS chat_messages`.
- Kegunaan: Membersihkan tabel chat reservasi sebelum `reservasi` ikut di-rollback.
- Manfaat & Dampak: Karena tidak ada tabel lain yang merujuk ke `chat_messages`, rollback langsung berhasil tanpa hambatan constraint.

**Catatan Baris Kritis**
- Baris 15-16: Perbedaan tipe `unsignedBigInteger('reservasi_id')` dan `unsignedInteger('sender_id')` sengaja mengikuti tipe PK tabel induknya masing-masing; menyamakan keduanya secara asal akan merusak migrasi.
- Baris 25: `sender_id` memakai `cascadeOnDelete()`. Kalau akun admin pernah dihapus permanen, seluruh balasan admin tersebut dalam percakapan reservasi juga akan lenyap (menghilangkan separuh konteks percakapan).
- Baris 27: Belum adanya indeks composite di migrasi awal ini membuat query polling chat berpotensi melambat jika tidak dibarengi migrasi indeks lanjutan.

---

## `database/migrations/2026_01_01_000010_add_fields_to_fasilitas_table.php` (25 baris)

**Konteks File**
Migrasi perubahan skema pertama (`Schema::table`) di proyek ini, yang melengkapi tabel `fasilitas` hasil migrasi `000002` dengan kolom `deskripsi`, flag `is_active` berindeks, dan `updated_at`. Perubahan ini mendukung fitur manajemen fasilitas yang lebih lengkap di panel admin serta pemfilteran fasilitas aktif pada halaman publik `asri-boarding-house`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Mendeklarasikan kelas migrasi anonim dan membuka method `up()`.
- Fungsi: Mempersiapkan operasi `ALTER TABLE` pada tabel `fasilitas` yang sudah ada.
- Kegunaan: Mengubah struktur tabel `fasilitas` tanpa perlu menghapus data fasilitas yang mungkin sudah terisi.
- Manfaat & Dampak: Mengikuti prinsip migrasi inkremental sehingga database staging maupun produksi bisa di-upgrade tanpa kehilangan data lama.

#### Baris 11-16: Penambahan kolom `deskripsi`, `is_active` berindeks, dan `updated_at`
```php
        Schema::table('fasilitas', function (Blueprint $table) {
            $table->text('deskripsi')->nullable()->after('ikon');
            $table->boolean('is_active')->default(true)->after('deskripsi')->index();
            $table->timestamp('updated_at')->nullable()->useCurrentOnUpdate()->after('created_at');
        });
    }
```
- Arti: Menambahkan tiga kolom baru ke tabel `fasilitas` dengan posisi urutan kolom tertentu (`after(...)`), lalu menutup `up()`.
- Fungsi: Mengeksekusi `ALTER TABLE fasilitas ADD COLUMN` untuk `deskripsi` (`TEXT NULL` setelah `ikon`), `is_active` (`TINYINT(1) DEFAULT 1` setelah `deskripsi` sekaligus memasang indeks `fasilitas_is_active_index`), dan `updated_at` (`TIMESTAMP NULL ON UPDATE CURRENT_TIMESTAMP` setelah `created_at`).
- Kegunaan: Memberi ruang penjelasan detail tiap fasilitas (misalnya kecepatan WiFi atau tipe AC) di landing page, memungkinkan admin menonaktifkan fasilitas sementara tanpa menghapus relasi lama lewat `is_active`, dan melengkapi timestamps Eloquent agar waktu pembaruan ikut tercatat.
- Manfaat & Dampak: Nilai default `true` pada `is_active` membuat seluruh baris fasilitas lama langsung berstatus aktif tanpa perlu update manual. Memasang `->index()` pada `is_active` mempercepat query filter fasilitas aktif, dan menambahkan `updated_at` menyelesaikan potensi error Eloquent saat model `Fasilitas` menyimpan perubahan. Perhatikan modifier `->after(...)` dipakai oleh MySQL untuk kerapian urutan kolom dan diabaikan dengan aman oleh SQLite.

#### Baris 18-25: Method `down()` untuk melepas indeks dan menghapus ketiga kolom
```php
    public function down(): void
    {
        Schema::table('fasilitas', function (Blueprint $table) {
            $table->dropIndex(['is_active']);
            $table->dropColumn(['deskripsi', 'is_active', 'updated_at']);
        });
    }
};
```
- Arti: Membalik perubahan dengan melepas indeks `is_active` lebih dulu, baru menghapus ketiga kolom tambahan, lalu menutup kelas.
- Fungsi: Memanggil `dropIndex(['is_active'])` (yang oleh Laravel diterjemahkan menjadi nama indeks standar `fasilitas_is_active_index`) sebelum mengeksekusi `DROP COLUMN` untuk `deskripsi`, `is_active`, dan `updated_at`.
- Kegunaan: Menjaga migrasi tetap reversible bila diperlukan rollback.
- Manfaat & Dampak: Urutan `dropIndex` sebelum `dropColumn` wajib diperhatikan khususnya bila aplikasi dijalankan atau dites di SQLite, sebab SQLite menolak menghapus kolom yang masih terikat indeks.

**Catatan Baris Kritis**
- Baris 21-22: Menghapus indeks sebelum menghapus kolom pada `down()` mencegah error rollback pada SQLite saat menjalankan test suite yang menguji migrasi mundur.

---

## `database/migrations/2026_06_04_081826_add_require_password_change_to_users_table.php` (28 baris)

**Konteks File**
Migrasi keamanan akun yang menambahkan kolom boolean `require_password_change` ke tabel `users`. Kolom ini berinteraksi langsung dengan middleware pemaksa ganti password (seperti `EnsurePasswordChanged` atau cek setelah login) ketika admin mendaftarkan akun penyewa baru dengan kata sandi bawaan atau mereset kata sandi pengguna.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Mengimpor kelas migrasi standar dan membuka method `up()` untuk mengubah tabel `users`.
- Fungsi: Menyiapkan eksekusi `Schema::table('users', ...)`.
- Kegunaan: Menambah kapabilitas keamanan pada tabel `users` yang sudah dibuat sejak migrasi pertama.
- Manfaat & Dampak: Perubahan dilakukan lewat migrasi terpisah agar data akun yang sudah ada tetap aman.

#### Baris 14-17: Penambahan kolom `require_password_change`
```php
        Schema::table('users', function (Blueprint $table) {
            $table->boolean('require_password_change')->default(false);
        });
    }
```
- Arti: Menambahkan kolom boolean `require_password_change` dengan nilai awal `false` pada tabel `users`.
- Fungsi: Menjalankan `ALTER TABLE users ADD require_password_change TINYINT(1) NOT NULL DEFAULT 0`.
- Kegunaan: Saat admin membuatkan akun penyewa secara manual dengan password sementara, kolom ini diisi `true`. Begitu penyewa login pertama kali, middleware menangkap nilai `true` dan mengarahkan pengguna ke formulir ganti password sebelum boleh mengakses dashboard; setelah password diganti, nilainya dikembalikan ke `false`.
- Manfaat & Dampak: Default `false` mencegah akun admin dan penyewa lama yang sudah memiliki password pribadi mendadak terkunci dan dipaksa mengganti password setelah deployment. Jika nilai default disetel `true`, semua user eksisting akan langsung dialihkan ke halaman ganti password secara massal.

#### Baris 19-28: Method `down()` dan penutup kelas
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropColumn('require_password_change');
        });
    }
};
```
- Arti: Menghapus kolom `require_password_change` dari tabel `users` bila migrasi di-rollback.
- Fungsi: Mengeksekusi `ALTER TABLE users DROP COLUMN require_password_change`.
- Kegunaan: Mengembalikan tabel `users` ke struktur sebelumnya saat rollback.
- Manfaat & Dampak: Jika di-rollback sementara middleware aplikasi masih membaca `$user->require_password_change`, evaluasi properti akan bernilai `null` (dianggap falsy) atau gagal saat controller mencoba melakukan `update(['require_password_change' => false])`.

**Catatan Baris Kritis**
- Baris 15: Kolom ini mengendalikan alur keamanan login pertama; pastikan `require_password_change` tidak sembarangan masuk ke array validasi form profil umum agar pengguna tidak bisa mem-bypass pemaksaan ganti password lewat mass assignment.

---

## `database/migrations/2026_06_04_085600_create_settings_table.php` (28 baris)

**Konteks File**
Migrasi pembuat tabel `settings` berbentuk pasangan key-value untuk menyimpan konfigurasi dinamis kost yang bisa diubah admin lewat dashboard tanpa menyentuh file `.env` atau kode sumber. Model `App\Models\Setting` (dan `SettingSeeder`) memakai tabel ini untuk menyimpan info seperti nama kost, alamat, nomor WhatsApp kontak, persentase DP, atau denda keterlambatan.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Membuka definisi kelas migrasi anonim dan method `up()` untuk tabel `settings`.
- Fungsi: Menyiapkan pemanggilan `Schema::create()`.
- Kegunaan: Memulai pembuatan penyimpanan konfigurasi aplikasi di database.
- Manfaat & Dampak: Memungkinkan konfigurasi bisnis kost dikelola lewat antarmuka web admin.

#### Baris 14-19: Struktur key-value dengan `key` sebagai primary key
```php
        Schema::create('settings', function (Blueprint $table) {
            $table->string('key')->primary();
            $table->text('value')->nullable();
            $table->timestamps();
        });
    }
```
- Arti: Membuat tabel `settings` tanpa kolom `id` numerik, memakai kolom string `key` sebagai primary key, `value` bertipe text opsional, dan `timestamps()`.
- Fungsi: Mengeksekusi `CREATE TABLE settings` dengan `key VARCHAR(255) PRIMARY KEY` dan `value TEXT NULL`. Karena `key` adalah primary key, pencarian berdasarkan nama kunci (`Setting::find('nama_kost')` atau `updateOrCreate(['key' => ...])`) otomatis menggunakan indeks primer B-Tree yang cepat dan bebas duplikasi.
- Kegunaan: Menampung seluruh konfigurasi situs `asri-boarding-house` mulai dari teks hero landing page, koordinat/embed peta, jam operasional, sampai parameter finansial yang dipakai modul penagihan dan reservasi.
- Manfaat & Dampak: Memakai `text('value')` memberi keleluasaan menyimpan konfigurasi pendek (angka/URL) maupun panjang (HTML embed Google Maps atau paragraf deskripsi kost) dalam satu kolom seragam. Model Eloquent yang memakai tabel ini harus mendeklarasikan `protected $primaryKey = 'key';`, `public $incrementing = false;`, dan `protected $keyType = 'string';` agar `find()` dan `save()` bekerja sesuai tipe primary key string.

#### Baris 21-28: Method `down()` dan penutup kelas
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('settings');
    }
};
```
- Arti: Menghapus tabel `settings` saat rollback migrasi.
- Fungsi: Menjalankan `DROP TABLE IF EXISTS settings`.
- Kegunaan: Membersihkan tabel konfigurasi saat rollback.
- Manfaat & Dampak: Aman dijalankan langsung karena tidak ada tabel lain yang memasang foreign key ke `settings`.

**Catatan Baris Kritis**
- Baris 15-16: Karena tabel `settings` sering menyimpan nilai konfigurasi sensitif bisnis (seperti nominal denda, persentase DP, atau nomor rekening/kontak), akses tulis ke tabel ini wajib dibatasi hanya untuk admin, dan nilai `value` yang dirender di Blade harus tetap di-escape (`{{ }}`) kecuali benar-benar terverifikasi aman.

---

## `database/migrations/2026_06_04_091000_create_customer_reviews_table.php` (32 baris)

**Konteks File**
Migrasi pembuat tabel `customer_reviews` yang menyimpan testimoni dan rating bintang dari penghuni atau alumni kost untuk ditampilkan di landing page publik `asri-boarding-house`. Tabel ini dikelola oleh model `App\Models\CustomerReview` dan menu CMS testimoni pada panel admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Mengimpor tiga kelas migrasi Laravel dan membuka method `up()`.
- Fungsi: Mempersiapkan pembuatan tabel `customer_reviews`.
- Kegunaan: Bagian dari penambahan modul konten landing page pada batch migrasi Juni 2026.
- Manfaat & Dampak: Membuat tabel testimoni berdiri terpisah dari tabel `users` dan `penyewa` sehingga admin bebas menginput testimoni penghuni lama tanpa harus membuatkan akun login.

#### Baris 14-23: Kolom identitas pengulas, rating bintang, teks ulasan, foto, dan timestamps
```php
        Schema::create('customer_reviews', function (Blueprint $table) {
            $table->id();
            $table->string('nama', 100);
            $table->string('pekerjaan', 100)->nullable();
            $table->unsignedTinyInteger('bintang')->default(5);
            $table->text('ulasan');
            $table->string('foto')->nullable();
            $table->timestamps();
        });
    }
```
- Arti: Membuat tabel `customer_reviews` dengan ID auto-increment 64-bit, nama pemberi ulasan, pekerjaan/status (misalnya "Mahasiswa" atau "Karyawan Swasta"), skor bintang default 5, isi ulasan, path foto profil opsional, dan cap waktu.
- Fungsi: Mendefinisikan `id` (`BIGINT UNSIGNED`), `nama` (`VARCHAR(100)`), `pekerjaan` (`VARCHAR(100) NULL`), `bintang` (`TINYINT UNSIGNED DEFAULT 5`, rentang 0-255), `ulasan` (`TEXT`), `foto` (`VARCHAR(255) NULL`), dan `created_at`/`updated_at`.
- Kegunaan: Menyediakan data kartu testimoni di halaman depan untuk meningkatkan kepercayaan calon penyewa yang sedang meninjau kost.
- Manfaat & Dampak: Memakai `unsignedTinyInteger` untuk `bintang` menghemat ruang penyimpanan dibanding `INTEGER` biasa sekaligus menolak angka negatif di level tipe data. Batasan rentang 1 sampai 5 tetap harus dijaga lewat validasi controller karena MySQL tetap menerima angka seperti 99 di tipe `TINYINT UNSIGNED` jika tidak divalidasi di aplikasi.

#### Baris 25-32: Method `down()` dan penutup kelas
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('customer_reviews');
    }
};
```
- Arti: Menghapus tabel `customer_reviews` saat rollback migrasi.
- Fungsi: Menjalankan `DROP TABLE IF EXISTS customer_reviews`.
- Kegunaan: Membalikkan pembuatan tabel testimoni saat rollback.
- Manfaat & Dampak: Tidak ada dependensi foreign key sehingga dapat langsung dihapus kapan saja.

**Catatan Baris Kritis**
- File ini murni definisi tabel konten testimoni datar tanpa relasi foreign key maupun jalur keamanan sensitif (hanya pastikan validasi rentang nilai `bintang` 1-5 dilakukan di sisi aplikasi).

---

## `database/migrations/2026_06_07_110145_create_pengeluaran_table.php` (33 baris)

**Konteks File**
Migrasi pembuat tabel `pengeluaran` untuk mencatat biaya operasional dan perawatan kost di luar pemasukan sewa. Model `App\Models\Pengeluaran` menggunakan tabel ini pada modul pembukuan/laporan keuangan admin untuk menghitung arus kas bersih (pemasukan `pembayaran` dikurangi `pengeluaran`).

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Membuka kelas migrasi anonim untuk tabel `pengeluaran` beserta method `up()`.
- Fungsi: Menyiapkan pemanggilan `Schema::create('pengeluaran', ...)`.
- Kegunaan: Menambahkan sisi debit/biaya pada sistem laporan keuangan `asri-boarding-house`.
- Manfaat & Dampak: Memungkinkan pemilik kost memantau profitabilitas bulanan langsung dari satu aplikasi tanpa rekap spreadsheet terpisah.

#### Baris 14-24: Kolom deskripsi biaya, kategori enum, nominal, tanggal, bukti nota, dan timestamps
```php
        Schema::create('pengeluaran', function (Blueprint $table) {
            $table->increments('id');
            $table->string('nama_pengeluaran', 150);
            $table->enum('kategori', ['maintenance', 'utilitas', 'operasional', 'lainnya']);
            $table->decimal('nominal', 12, 2);
            $table->date('tanggal_pengeluaran');
            $table->string('bukti_nota', 255)->nullable();
            $table->text('keterangan')->nullable();
            $table->timestamps();
        });
    }
```
- Arti: Membuat tabel `pengeluaran` berisi ID, judul biaya, kategori tetap empat jenis, nominal rupiah, tanggal transaksi, path foto nota opsional, keterangan tambahan, dan cap waktu.
- Fungsi: Menetapkan `id` (`INT UNSIGNED`), `nama_pengeluaran` (`VARCHAR(150)`), `kategori` dibatasi enum `['maintenance', 'utilitas', 'operasional', 'lainnya']`, `nominal` (`DECIMAL(12,2)`), `tanggal_pengeluaran` (`DATE`), serta `bukti_nota` (`VARCHAR(255) NULL`) dan `keterangan` (`TEXT NULL`).
- Kegunaan: Mencatat pengeluaran rutin maupun insidental seperti tagihan listrik/PDAM (`utilitas`), perbaikan pompa/AC (`maintenance`), gaji kebersihan (`operasional`), dan biaya tak terduga (`lainnya`) lengkap dengan foto struknya.
- Manfaat & Dampak: Penggunaan `DECIMAL(12,2)` menjaga akurasi penjumlahan laporan keuangan tanpa galat presisi desimal. Kolom `tanggal_pengeluaran` yang terpisah dari `created_at` memudahkan admin menginput nota belanja kemarin tetap pada tanggal transaksi sebenarnya sehingga rekap bulanan akurat. Perhatikan belum ada indeks pada `tanggal_pengeluaran` atau `kategori` di migrasi awal ini (untuk filter laporan per rentang tanggal, indeks optimasi bisa ditambahkan terpisah saat volume data tumbuh).

#### Baris 26-33: Method `down()` dan penutup kelas
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('pengeluaran');
    }
};
```
- Arti: Menghapus tabel `pengeluaran` ketika rollback dijalankan.
- Fungsi: Menjalankan `DROP TABLE IF EXISTS pengeluaran`.
- Kegunaan: Membalikkan migrasi pembukuan pengeluaran.
- Manfaat & Dampak: Berdiri mandiri tanpa foreign key sehingga rollback berlangsung tanpa konflik tabel lain.

**Catatan Baris Kritis**
- Baris 18-19: `nominal` (`decimal(12, 2)`) dan `tanggal_pengeluaran` langsung memengaruhi angka laba-rugi di laporan keuangan admin; validasi sisi server harus memastikan `nominal` tidak bernilai negatif agar perhitungan total pengeluaran tidak terdistorsi.

---

## `database/migrations/2026_06_07_182742_create_faqs_table.php` (31 baris)

**Konteks File**
Migrasi pembuat tabel `faqs` untuk bagian pertanyaan yang sering diajukan (Frequently Asked Questions) di halaman depan `asri-boarding-house`. Tabel ini dipakai oleh model `App\Models\Faq`, diisi data awal lewat `FaqSeeder`, dan dikelola admin melalui panel konten landing page.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Mendeklarasikan kelas migrasi anonim dan membuka method `up()` untuk membuat tabel `faqs`.
- Fungsi: Menyiapkan eksekusi `Schema::create()` pada database aktif.
- Kegunaan: Menambahkan manajemen tanya-jawab publik secara dinamis ke aplikasi kost.
- Manfaat & Dampak: Admin bisa menambah atau mengubah FAQ sewaktu-waktu tanpa harus mengedit file Blade secara manual.

#### Baris 14-22: Kolom pertanyaan (dengan typo awal), jawaban, urutan tampil, status aktif, dan timestamps
```php
        Schema::create('faqs', function (Blueprint $table) {
            $table->increments('id');
            $table->text('pertanyaaan');
            $table->text('jawaban');
            $table->tinyInteger('urutan')->default(0);
            $table->tinyInteger('is_active')->default(1);
            $table->timestamps();
        });
    }
```
- Arti: Membuat tabel `faqs` dengan ID auto-increment 32-bit, teks pertanyaan (tertulis `'pertanyaaan'` dengan tiga huruf `a`), teks jawaban, nomor urutan tampilan, flag status aktif, dan cap waktu.
- Fungsi: Menjalankan DDL `CREATE TABLE faqs`. Kolom `pertanyaaan` dan `jawaban` bertipe `TEXT`, `urutan` bertipe `TINYINT DEFAULT 0` (cukup hingga 127 item), dan `is_active` memakai `TINYINT DEFAULT 1` (gaya numerik 1/0, konsisten dengan `users.is_active`).
- Kegunaan: Menampilkan daftar akordeon FAQ di landing page terurut sesuai `urutan`, sambil membiarkan admin menyembunyikan item tertentu sementara (`is_active = 0`) tanpa menghapus isinya.
- Manfaat & Dampak: Typo pada baris 16 (`pertanyaaan`) sempat mewariskan nama kolom tidak baku ke tahap pengembangan awal. Karena mengubah migrasi lama yang sudah berjalan di server produksi adalah anti-pattern, koreksi nama kolom baru dilakukan secara aman belakangan melalui migrasi khusus `2026_07_13_080000_rename_pertanyaaan_to_pertanyaan_in_faqs_table.php`.

#### Baris 24-31: Method `down()` dan penutup kelas
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('faqs');
    }
};
```
- Arti: Menghapus tabel `faqs` saat migrasi dibatalkan.
- Fungsi: Mengeksekusi `DROP TABLE IF EXISTS faqs`.
- Kegunaan: Mengembalikan kondisi skema ke posisi sebelum modul FAQ ada.
- Manfaat & Dampak: Tidak memiliki ketergantungan foreign key sehingga aman di-rollback langsung.

**Catatan Baris Kritis**
- Baris 16: Terdapat typo asli pada nama kolom `'pertanyaaan'` (tiga huruf `a`). File migrasi ini jangan diedit langsung apabila migrasi ke-38 (`2026_07_13_080000_rename_pertanyaaan_to_pertanyaan_in_faqs_table.php`) juga ikut dijalankan, karena migrasi rename tersebut mencari kolom bernama `'pertanyaaan'` untuk diubah menjadi `'pertanyaan'`.

---

## `database/migrations/2026_06_07_183800_create_keluhan_table.php` (40 baris)

**Konteks File**
Migrasi pembuat tabel `keluhan` untuk fitur tiket laporan kerusakan atau aduan penghuni kost. Model `App\Models\Keluhan` memakai tabel ini pada dashboard penyewa (form kirim keluhan dan pantau progres) sekaligus dashboard admin (daftar tiket masuk, ubah status, dan isi tanggapan penyelesaian).

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Mengimpor kelas migrasi Laravel dan membuka method `up()` untuk tabel `keluhan`.
- Fungsi: Mempersiapkan pemanggilan `Schema::create('keluhan', ...)`.
- Kegunaan: Menambahkan modul layanan pengaduan penghuni ke skema database kost.
- Manfaat & Dampak: Dieksekusi setelah tabel `penyewa` tersedia agar relasi pelapor langsung terikat.

#### Baris 14-24: Kolom pelapor, judul, kategori, isi aduan, bukti foto, status, dan tanggapan admin
```php
        Schema::create('keluhan', function (Blueprint $table) {
            $table->increments('id');
            $table->unsignedInteger('penyewa_id');
            $table->string('judul', 150);
            $table->enum('kategori', ['kamar', 'fasilitas_bersama', 'kebersihan', 'keamanan', 'lainnya']);
            $table->text('deskripsi');
            $table->string('foto_bukti', 255)->nullable();
            $table->enum('status', ['pending', 'diproses', 'selesai'])->default('pending');
            $table->text('tanggapan_admin')->nullable();
            $table->dateTime('tanggal_selesai')->nullable();
            $table->timestamps();
```
- Arti: Mendefinisikan ID tiket, ID penyewa pelapor, judul singkat, kategori keluhan lima pilihan, deskripsi masalah, foto bukti opsional, status penanganan tiga tahap, jawaban admin, waktu selesai, dan timestamps.
- Fungsi: `kategori` dibatasi enum `['kamar', 'fasilitas_bersama', 'kebersihan', 'keamanan', 'lainnya']`; `status` dibatasi enum `['pending', 'diproses', 'selesai']` dengan default `'pending'`; `foto_bukti`, `tanggapan_admin`, dan `tanggal_selesai` dibuat `nullable` karena tidak wajib ada saat keluhan pertama kali dibuat.
- Kegunaan: Mencatat tiket seperti "AC bocor" atau "Lampu koridor mati" beserta bukti fotonya, lalu memungkinkan admin memperbarui status ke `diproses` hingga `selesai` sambil mengisi `tanggapan_admin` dan timestamp `tanggal_selesai`.
- Manfaat & Dampak: Memisahkan `tanggal_selesai` dari `updated_at` membuat catatan waktu penyelesaian akurat meski admin nanti mengedit sedikit teks tanggapan sesudahnya. Indeks gabungan untuk mempercepat filter tiket per status/penyewa belum ada di migrasi awal ini dan baru ditambahkan belakangan melalui `2026_07_12_130000_add_composite_index_to_keluhan_table.php`.

#### Baris 26-31: Constraint foreign key ke `penyewa` dengan hapus berantai
```php
            $table->foreign('penyewa_id')
                  ->references('id')
                  ->on('penyewa')
                  ->onDelete('cascade');
        });
    }
```
- Arti: Menghubungkan `penyewa_id` ke `penyewa.id` dengan aturan `ON DELETE CASCADE`, lalu menutup definisi tabel dan `up()`.
- Fungsi: Menjamin setiap tiket keluhan pasti berasal dari data penyewa yang sah dan otomatis membersihkan seluruh keluhan milik penyewa tersebut jika baris `penyewa` dihapus permanen.
- Kegunaan: Mencegah adanya keluhan yatim tanpa pemilik kamar/penghuni.
- Manfaat & Dampak: Berbeda dari `tagihan` (yang memakai `restrict` karena menyangkut uang), penggunaan `cascade` pada `keluhan` lebih longgar karena tiket aduan tidak memblokir penghapusan data uji `penyewa`. Namun bila laporan historis kerusakan kamar ingin dipertahankan meskipun akun penyewa dihapus permanen, opsi `cascade` ini bisa ikut menghapus riwayat tersebut.

#### Baris 33-40: Method `down()` dan penutup kelas
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('keluhan');
    }
};
```
- Arti: Menghapus tabel `keluhan` saat migrasi di-rollback.
- Fungsi: Mengeksekusi `DROP TABLE IF EXISTS keluhan`.
- Kegunaan: Membalikkan pembuatan modul keluhan saat rollback.
- Manfaat & Dampak: Aman dijalankan kapan saja karena tidak ada tabel lain yang mereferensikan `keluhan`.

**Catatan Baris Kritis**
- Baris 26-29: `onDelete('cascade')` otomatis menghapus seluruh arsip keluhan apabila baris `penyewa` dihapus secara permanen (`forceDelete`), meskipun pada alur harian data penyewa umumnya dinonaktifkan atau memakai soft delete.

---

## `database/migrations/2026_06_09_000000_create_peraturan_table.php` (31 baris)

**Konteks File**
Migrasi pembuat tabel `peraturan` untuk daftar tata tertib kost (seperti jam malam tamu, larangan merokok di kamar, atau aturan kebersihan). Tabel ini dipakai oleh model `App\Models\Peraturan`, diisi lewat `PeraturanSeeder`, dan dirender pada bagian aturan kost di landing page serta panel admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Mendeklarasikan kelas migrasi anonim untuk tabel `peraturan` dan membuka method `up()`.
- Fungsi: Mempersiapkan builder skema Laravel untuk membuat tabel baru.
- Kegunaan: Menambahkan pengelolaan tata tertib kost berbasis database.
- Manfaat & Dampak: Memudahkan pengelola memperbarui peraturan kost dari dashboard tanpa deployment ulang.

#### Baris 14-22: Kolom judul, deskripsi, ikon wajib, urutan, dan timestamps
```php
        Schema::create('peraturan', function (Blueprint $table) {
            $table->increments('id');
            $table->string('judul', 100);
            $table->text('deskripsi');
            $table->string('ikon', 50);
            $table->integer('urutan')->default(0);
            $table->timestamps();
        });
    }
```
- Arti: Membuat tabel `peraturan` berisi ID auto-increment 32-bit, judul singkat aturan, penjelasan lengkap, kode nama ikon yang wajib diisi, angka urutan tampilan, dan cap waktu.
- Fungsi: Menetapkan `id` (`INT UNSIGNED`), `judul` (`VARCHAR(100)`), `deskripsi` (`TEXT`), `ikon` (`VARCHAR(50) NOT NULL`), `urutan` (`INT DEFAULT 0`), serta `created_at` dan `updated_at`.
- Kegunaan: Menampilkan kartu-kartu tata tertib berikon di halaman publik sesuai urutan prioritas yang diatur admin lewat kolom `urutan`.
- Manfaat & Dampak: Berbeda dari tabel `fasilitas` yang kolom `ikon`-nya `nullable`, di sini `ikon` bersifat `NOT NULL` sehingga form tambah/edit peraturan di admin wajib selalu mengirimkan nilai ikon (atau nilai default) agar insert tidak ditolak database. Pilihan `integer('urutan')` (bukan `tinyInteger` seperti di `faqs`) juga lebih lega dan tidak rawan overflow bila admin menomori urutan memakai kelipatan 10 atau 100.

#### Baris 24-31: Method `down()` dan penutup kelas
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('peraturan');
    }
};
```
- Arti: Menghapus tabel `peraturan` saat migrasi dibatalkan.
- Fungsi: Mengeksekusi `DROP TABLE IF EXISTS peraturan`.
- Kegunaan: Membersihkan tabel tata tertib saat rollback.
- Manfaat & Dampak: Berdiri mandiri tanpa foreign key sehingga rollback langsung tuntas.

**Catatan Baris Kritis**
- File ini murni definisi tabel konten datar tanpa relasi foreign key maupun jalur keamanan sensitif (cukup perhatikan bahwa kolom `ikon` pada baris 18 tidak `nullable`, jadi validasi form harus mewajibkannya).

---

## `database/migrations/2026_06_09_064203_create_galleries_table.php` (32 baris)

**Konteks File**
Migrasi pembuat tabel `galleries` untuk menyimpan koleksi foto fasilitas umum, bangunan, dan suasana kost di galeri landing page `asri-boarding-house`. Tabel ini dipakai oleh model `App\Models\Gallery` serta halaman manajemen galeri admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Mengimpor tiga kelas skema Laravel dan membuka method `up()` pada kelas migrasi anonim.
- Fungsi: Menyiapkan pembuatan tabel `galleries`.
- Kegunaan: Menambahkan dukungan CMS galeri foto publik ke database aplikasi.
- Manfaat & Dampak: Memisahkan foto suasana umum kost dari kolom `kamar.foto` yang khusus untuk masing-masing unit kamar.

#### Baris 14-23: Kolom judul, deskripsi opsional, path foto, urutan, flag aktif, dan timestamps
```php
        Schema::create('galleries', function (Blueprint $table) {
            $table->id();
            $table->string('judul', 100);
            $table->text('deskripsi')->nullable();
            $table->string('foto');
            $table->integer('urutan')->default(0);
            $table->boolean('is_active')->default(true);
            $table->timestamps();
        });
    }
```
- Arti: Membuat tabel `galleries` dengan ID 64-bit, judul foto, deskripsi opsional, path/URL file gambar yang wajib diisi, nomor urutan, status tayang aktif default `true`, dan timestamps.
- Fungsi: Menjalankan DDL `CREATE TABLE galleries` dengan `id` (`BIGINT UNSIGNED`), `judul` (`VARCHAR(100)`), `deskripsi` (`TEXT NULL`), `foto` (`VARCHAR(255) NOT NULL`), `urutan` (`INT DEFAULT 0`), dan `is_active` (`TINYINT(1) DEFAULT 1`).
- Kegunaan: Menyimpan daftar foto galeri yang bisa diatur urutan tampilannya maupun disembunyikan sementara oleh admin lewat toggle `is_active` tanpa perlu menghapus file gambarnya dari storage.
- Manfaat & Dampak: Mewajibkan kolom `foto` (`NOT NULL`) menjaga agar tidak ada entri galeri kosong tanpa gambar di halaman depan. Default `is_active = true` membuat setiap foto baru yang diunggah admin langsung siap tayang di landing page.

#### Baris 25-32: Method `down()` dan penutup kelas
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('galleries');
    }
};
```
- Arti: Menghapus tabel `galleries` saat rollback dijalankan.
- Fungsi: Menjalankan `DROP TABLE IF EXISTS galleries`.
- Kegunaan: Membalikkan pembuatan tabel galeri pada rollback migrasi.
- Manfaat & Dampak: Aman dihapus langsung tanpa konflik foreign key.

**Catatan Baris Kritis**
- File ini murni definisi tabel konten galeri tanpa relasi foreign key maupun jalur keamanan sensitif (pengamanan tipe file upload dan penghapusan file fisik di storage tetap ditangani oleh controller aplikasi).

---

## `database/migrations/2026_06_12_000000_create_guest_chats_tables.php` (46 baris)

**Konteks File**
Migrasi pembuat fitur live chat bagi pengunjung publik yang belum login (calon penyewa yang baru melihat-lihat landing page). Satu file ini sekaligus membangun dua tabel yang saling berelasi: `guest_chat_threads` (sesi percakapan tamu, model `App\Models\GuestChatThread`) dan `guest_chat_messages` (butir pesan tamu dan balasan admin, model `App\Models\GuestChatMessage`).

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
```
- Arti: Mengimpor kelas migrasi Laravel langsung setelah tag pembuka PHP dan membuka method `up()`.
- Fungsi: Mempersiapkan pembuatan dua tabel live chat tamu secara berurutan dalam satu transaksi migrasi logis.
- Kegunaan: Menjadi dasar fitur widget chat melayang di landing page bagi pengunjung non-member.
- Manfaat & Dampak: Menempatkan tabel induk (`guest_chat_threads`) dan anak (`guest_chat_messages`) dalam satu file menjamin keduanya selalu hadir atau terhapus bersama secara konsisten.

#### Baris 10-17: Pembuatan tabel `guest_chat_threads` untuk sesi obrolan tamu
```php
        Schema::create('guest_chat_threads', function (Blueprint $table) {
            $table->id();
            $table->string('session_token')->unique()->index();
            $table->string('name');
            $table->string('no_hp');
            $table->enum('status', ['active', 'closed'])->default('active');
            $table->timestamps();
        });
```
- Arti: Membuat tabel thread percakapan tamu yang diidentifikasi oleh `session_token` unik, nama tamu, nomor HP/WhatsApp tamu, status percakapan (`active` atau `closed`), dan timestamps.
- Fungsi: Membuat `id` (`BIGINT UNSIGNED`), `session_token` (`VARCHAR(255)` dengan unique index sekaligus normal index), `name`, `no_hp`, dan `status` enum default `'active'`.
- Kegunaan: Karena tamu tidak memiliki akun di tabel `users`, browser tamu menyimpan `session_token` (misalnya di localStorage/cookie/session) untuk melanjutkan percakapan yang sama saat berpindah halaman atau membuka situs lagi, sedangkan admin melihat nama dan nomor HP tamu di inbox admin.
- Manfaat & Dampak: Pemanggilan berantai `->unique()->index()` pada baris 12 sedikit redundan di MySQL karena constraint `UNIQUE` secara otomatis sudah membuat indeks B-Tree sendiri, sehingga penambahan `->index()` menghasilkan satu indeks duplikat ekstra pada kolom yang sama. Dari sisi keamanan, `session_token` adalah kunci akses satu-satunya bagi tamu ke riwayat chatnya, jadi token harus dihasilkan secara acak kriptografis (misalnya `Str::random(64)` atau UUID) agar tidak bisa ditebak pengunjung lain.

#### Baris 19-27: Kolom isi pesan pada tabel `guest_chat_messages`
```php
        Schema::create('guest_chat_messages', function (Blueprint $table) {
            $table->id();
            $table->unsignedBigInteger('guest_chat_thread_id');
            $table->enum('sender_type', ['guest', 'admin']);
            $table->unsignedInteger('sender_id')->nullable(); // Admin user id who replied
            $table->text('message');
            $table->boolean('is_read')->default(false);
            $table->timestamps();
```
- Arti: Membuat kolom-kolom pesan dalam thread tamu: ID pesan, ID thread induk (`BIGINT`), jenis pengirim (`guest` atau `admin`), ID user admin penjawab yang opsional (`INT`), isi teks pesan, status dibaca, dan timestamps.
- Fungsi: Menyesuaikan `guest_chat_thread_id` (`unsignedBigInteger`) dengan `guest_chat_threads.id` dan `sender_id` (`unsignedInteger`, boleh `NULL`) dengan `users.id`. Ketika tamu yang mengirim pesan, `sender_type` bernilai `'guest'` dan `sender_id` bernilai `NULL`; ketika admin membalas, `sender_type` bernilai `'admin'` dan `sender_id` terisi ID admin.
- Kegunaan: Membedakan gelembung chat sisi kiri/kanan di widget tamu maupun panel balas admin, sekaligus melacak admin mana yang membalas dan pesan mana yang belum terbaca (`is_read`).
- Manfaat & Dampak: Memakai `sender_type` + `sender_id nullable` adalah cara bersih untuk mendukung pengirim campuran (tamu anonim dan user terdaftar) dalam satu tabel pesan tanpa membuat akun palsu di `users`.

#### Baris 28-39: Foreign key constraints untuk `guest_chat_messages` dan penutup `up()`
```php
            // Foreign keys
            $table->foreign('guest_chat_thread_id')
                ->references('id')
                ->on('guest_chat_threads')
                ->cascadeOnDelete();

            $table->foreign('sender_id')
                ->references('id')
                ->on('users')
                ->cascadeOnDelete();
        });
    }
```
- Arti: Memasang foreign key dengan `ON DELETE CASCADE` dari `guest_chat_thread_id` ke `guest_chat_threads` dan dari `sender_id` ke `users`, lalu menutup `up()`.
- Fungsi: Menghapus seluruh isi pesan otomatis jika thread-nya dihapus, serta menghapus seluruh pesan balasan milik suatu akun admin apabila baris admin di `users` dihapus permanen.
- Kegunaan: Menjaga keutuhan relasi pesan terhadap thread dan akun admin.
- Manfaat & Dampak: Opsi `cascadeOnDelete()` pada `guest_chat_thread_id` sudah ideal. Namun pada `sender_id` (baris 34-37), karena kolomnya sudah `nullable`, sebenarnya `nullOnDelete()` lebih aman untuk riwayat percakapan; dengan `cascadeOnDelete()`, menghapus akun mantan admin akan ikut menghapus seluruh balasannya dari arsip chat tamu.

#### Baris 41-46: Method `down()` berurutan balik dan penutup kelas
```php
    public function down(): void
    {
        Schema::dropIfExists('guest_chat_messages');
        Schema::dropIfExists('guest_chat_threads');
    }
};
```
- Arti: Menghapus tabel anak `guest_chat_messages` lebih dulu, baru tabel induk `guest_chat_threads`, saat rollback dijalankan.
- Fungsi: Menjalankan dua pernyataan `DROP TABLE IF EXISTS` sesuai urutan ketergantungan foreign key.
- Kegunaan: Membongkar modul guest chat secara bersih bila dilakukan rollback.
- Manfaat & Dampak: Urutan drop ini sudah tepat; jika dibalik (`guest_chat_threads` dihapus duluan), MySQL akan langsung melempar error foreign key constraint violation.

**Catatan Baris Kritis**
- Baris 12: `session_token` berperan sebagai bearer credential untuk akses percakapan tamu, sehingga generatornya di aplikasi harus acak kriptografis. Selain itu `->unique()->index()` membuat indeks ganda pada kolom yang sama.
- Baris 34-37: Foreign key `sender_id` memakai `cascadeOnDelete()` padahal kolomnya `nullable`; penghapusan permanen akun admin akan ikut menghapus balasan admin pada histori obrolan tamu.

---

## `database/migrations/2026_06_12_054323_add_harga_sewa_to_penyewa_table.php` (37 baris)

**Konteks File**
Migrasi evolusi bisnis sekaligus migrasi data (backfill) pada tabel `penyewa`. File ini menambahkan kolom `harga_sewa` untuk mengunci tarif sewa per kontrak penyewa agar terpisah dari harga katalog di `kamar.harga_bulan`, lalu langsung mengisi nilai awal untuk seluruh penyewa yang sudah terdaftar sebelumnya menggunakan subquery yang kompatibel di MySQL dan SQLite.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Header PHP, import kelas, dan pembukaan method `up()`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
```
- Arti: Membuka kelas migrasi anonim dan method `up()` untuk memperbarui tabel `penyewa`.
- Fungsi: Menyiapkan perubahan skema dan pembaruan data eksisting pada tabel `penyewa`.
- Kegunaan: Mengakomodasi perubahan tarif kamar di masa depan tanpa memengaruhi nominal sewa yang sudah disepakati bersama penghuni lama.
- Manfaat & Dampak: Menyelesaikan masalah klasik sistem kost ketika admin menaikkan harga kamar di katalog, sementara penyewa lama tetap seharusnya ditagih sesuai tarif saat kontrak berjalan.

#### Baris 14-16: Penambahan kolom `harga_sewa` di tabel `penyewa`
```php
        Schema::table('penyewa', function (Blueprint $table) {
            $table->decimal('harga_sewa', 12, 2)->after('kamar_id')->nullable();
        });
```
- Arti: Menambahkan kolom desimal `harga_sewa` (total 12 digit dengan 2 angka di belakang koma) yang boleh `NULL`, diletakkan tepat sesudah kolom `kamar_id`.
- Fungsi: Menjalankan `ALTER TABLE penyewa ADD harga_sewa DECIMAL(12, 2) NULL AFTER kamar_id`.
- Kegunaan: Menjadi sumber nominal utama saat scheduler atau admin men-generate tagihan bulanan untuk penyewa tersebut, serta mendukung harga sewa khusus/negosiasi maupun sewa harian/mingguan yang berbeda dari `kamar.harga_bulan`.
- Manfaat & Dampak: Kolom sengaja dibuat `nullable()` agar `ALTER TABLE` pada database yang sudah berisi data penyewa lama tidak gagal karena melanggar `NOT NULL` sebelum langkah backfill di baris berikutnya berjalan.

#### Baris 18-26: Backfill data `harga_sewa` lintas-DBMS dengan correlated subquery
```php
        // Set default value for existing records from the kamar's harga_bulan
        // Menggunakan subquery agar kompatibel dengan MySQL dan SQLite
        \DB::table('penyewa')->update([
            'harga_sewa' => \DB::table('kamar')
                ->whereColumn('kamar.id', 'penyewa.kamar_id')
                ->select('harga_bulan')
                ->limit(1)
        ]);
    }
```
- Arti: Mengisi kolom `harga_sewa` pada semua baris `penyewa` yang sudah ada dengan menyalin `harga_bulan` dari kamar yang sedang ditempati lewat correlated subquery, lalu menutup `up()`.
- Fungsi: Laravel Query Builder menyusun query SQL `UPDATE penyewa SET harga_sewa = (SELECT harga_bulan FROM kamar WHERE kamar.id = penyewa.kamar_id LIMIT 1)`. Pemanggilan facade menggunakan global alias `\DB` (bukan `use Illuminate\Support\Facades\DB;` di atas file).
- Kegunaan: Menjamin seluruh data penyewa lama langsung memiliki nilai `harga_sewa` yang valid setelah migrasi dijalankan, sehingga proses pembuatan tagihan bulan berikutnya tidak mendapati nilai `NULL`.
- Manfaat & Dampak: Menulis `UPDATE ... JOIN` mentah hanya berjalan di MySQL dan akan meledak saat PHPUnit menjalankan migrasi di SQLite (karena SQLite tidak mendukung sintaks `UPDATE t1 JOIN t2`). Pilihan correlated subquery di sini sangat cerdas karena valid di MySQL sekaligus SQLite, dan `limit(1)` memperjelas bahwa subquery pasti mengembalikan satu nilai skalar. Perlu diwaspadai: jika ada penyewa lama dengan tipe sewa harian atau mingguan, backfill ini tetap menyalin `harga_bulan` dari `kamar`, sehingga admin perlu meninjau ulang tarif non-bulanan bila ada.

#### Baris 28-37: Method `down()` dan penutup kelas
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('penyewa', function (Blueprint $table) {
            $table->dropColumn('harga_sewa');
        });
    }
};
```
- Arti: Menghapus kolom `harga_sewa` dari tabel `penyewa` jika migrasi di-rollback.
- Fungsi: Mengeksekusi `ALTER TABLE penyewa DROP COLUMN harga_sewa`.
- Kegunaan: Mengembalikan struktur tabel `penyewa` ke versi sebelum tarif terkunci diterapkan.
- Manfaat & Dampak: Penghapusan kolom ini akan membuang seluruh tarif negosiasi khusus yang tersimpan pada tiap penyewa secara permanen, jadi rollback di produksi tidak boleh dilakukan sembarangan.

**Catatan Baris Kritis**
- Baris 20-25: Query backfill memperbarui seluruh baris `penyewa` tanpa klausa `WHERE harga_sewa IS NULL` (tidak masalah untuk sekali jalan di migrasi awal, tapi menjadi alasan mengapa migrasi ini tidak boleh dijalankan ulang secara manual setelah tarif penyewa disesuaikan). Penggunaan correlated subquery juga merupakan keputusan kompatibilitas penting agar test suite SQLite tidak rusak.
- Baris 20: Memakai alias global `\DB` yang bergantung pada alias facade Laravel; walau bekerja di runtime Laravel, pemakaian `use Illuminate\Support\Facades\DB;` biasanya lebih ramah bagi static analyzer/IDE.

---

## `database/migrations/2026_06_17_000000_create_pengumuman_table.php` (30 baris)

**Konteks File**
Migrasi ini membuat tabel `pengumuman` yang dipakai admin Asri Boarding House untuk menyiarkan informasi umum kepada penghuni, seperti jadwal pemeliharaan air atau aturan musiman. Tabel ini diikat langsung oleh model `App\Models\Pengumuman` dan dijalankan oleh Laravel saat perintah `php artisan migrate` berjalan.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Deklarasi kelas migrasi anonim dan impor kelas dasar
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Membuka skrip PHP, mengimpor kelas inti migrasi Laravel, lalu mengembalikan objek kelas anonim yang mewarisi `Migration`.
- Fungsi: Menyediakan akses ke facade `Schema` untuk mengubah struktur database dan objek `Blueprint` untuk menyusun daftar kolom di dalam tabel.
- Kegunaan: Menjadi kerangka standar Laravel 12 agar file migrasi pembuatan tabel `pengumuman` bisa didaftarkan dan dilacak otomatis di tabel `migrations`.
- Manfaat & Dampak: Pemakaian kelas anonim mencegah bentrokan nama kelas antar file migrasi. Jika `use` facade `Schema` atau `Blueprint` dihapus, eksekusi migrasi langsung berhenti karena PHP gagal menemukan definisi kelas tersebut.

#### Baris 9-21: Method `up()` untuk membentuk skema tabel `pengumuman`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('pengumuman', function (Blueprint $table) {
            $table->increments('id');
            $table->string('judul', 150);
            $table->text('isi');
            $table->boolean('is_active')->default(true);
            $table->timestamps();
        });
    }
```
- Arti: Membuat tabel baru bernama `pengumuman` dengan lima struktur kolom: `id` auto-increment, `judul` maksimal 150 karakter, `isi` bertipe teks panjang, flag boolean `is_active` bernilai default `true`, serta pasangan `created_at` dan `updated_at`.
- Fungsi: Laravel menerjemahkan perintah `Schema::create` ke DDL SQL (`CREATE TABLE pengumuman (...)`) dengan primary key `UNSIGNED INT` dari `increments('id')`.
- Kegunaan: Menyimpan konten papan pengumuman kost yang tampil di portal penyewa ketika status `is_active` aktif, sementara pengumuman lama bisa disembunyikan tanpa harus dihapus dari database.
- Manfaat & Dampak: Pemilihan `increments('id')` menjaga keseragaman tipe primary key 32-bit dengan tabel lama seperti `users` dan `kamar`, sedangkan nilai default `true` pada `is_active` membuat setiap pengumuman baru otomatis terbit. Jika panjang `judul` terlalu kecil atau `is_active` tidak diberi nilai bawaan, proses simpan dari form admin bisa melempar error SQL atau memunculkan pengumuman kosong.

#### Baris 23-30: Method `down()` untuk rollback migrasi
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('pengumuman');
    }
};
```
- Arti: Mendefinisikan langkah pembalikan dengan menghapus tabel `pengumuman` jika tabelnya memang ada di database.
- Fungsi: Mengeksekusi `DROP TABLE IF EXISTS pengumuman` saat developer menjalankan `php artisan migrate:rollback` atau `migrate:fresh`.
- Kegunaan: Memudahkan pengujian ulang dan pembatalan perubahan skema di lingkungan pengembangan tanpa harus menghapus tabel secara manual lewat klien SQL.
- Manfaat & Dampak: Pemakaian `dropIfExists` jauh lebih aman daripada `drop` biasa karena tidak memicu error ketika tabel sudah telanjur hilang. Kalau method ini dibiarkan kosong, proses rollback migrasi akan menyisakan tabel yatim yang bisa memicu bentrok saat migrasi dijalankan kembali.

**Catatan Baris Kritis**
- Baris 15: Primary key memakai `increments('id')` (`UNSIGNED INT`), bukan `id()` (`UNSIGNED BIGINT`). Jika kelak ada tabel lain yang membuat foreign key ke `pengumuman.id`, kolom referensinya wajib bertipe `unsignedInteger` agar tidak ditolak MySQL.

---

## `database/migrations/2026_06_17_062439_create_notifikasi_khusus_table.php` (36 baris)

**Konteks File**
Migrasi ini membentuk tabel `notifikasi_khusus` sebagai pusat jejak aktivitas sistem dan pemberitahuan internal admin. Model `App\Models\NotifikasiKhusus` serta subscriber event seperti `NotifikasiKhususSubscriber`, `KamarObserver`, dan `PengeluaranObserver` menulis log kejadian ke tabel ini setiap ada perubahan data operasional kost.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor dependensi dan definisi kelas migrasi anonim
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Memuat kelas `Migration`, `Blueprint`, dan `Schema` dari Laravel lalu mendeklarasikan kelas migrasi tanpa nama.
- Fungsi: Menyiapkan antarmuka Schema Builder agar migrasi tabel `notifikasi_khusus` bisa dijalankan oleh command artisan.
- Kegunaan: Struktur dasar file migrasi di proyek `asri-boarding-house`.
- Manfaat & Dampak: Menjaga standar penulisan Laravel modern tanpa risiko tabrakan nama kelas di global namespace.

#### Baris 9-22: Pembentukan kolom utama tabel `notifikasi_khusus`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('notifikasi_khusus', function (Blueprint $table) {
            $table->id();
            $table->string('sumber'); // 'reservasi', 'tagihan', 'admin'
            $table->string('tipe_aktivitas'); // e.g., 'reservasi_baru', 'tagihan_lunas', 'kamar_diubah', etc.
            $table->text('deskripsi');
            $table->json('data_detail')->nullable();
            $table->unsignedInteger('user_id')->nullable(); // Who triggered the event (optional/nullable)
            $table->timestamps();
```
- Arti: Membuat kolom `id` bertipe `BIGINT UNSIGNED` auto-increment, `sumber` asal kejadian, `tipe_aktivitas` kode peristiwa, `deskripsi` narasi manusia, `data_detail` berformat JSON opsional, `user_id` pelaku pemicu yang boleh kosong, dan timestamps.
- Fungsi: Menyusun definisi kolom fisik tabel `notifikasi_khusus`. Tipe `unsignedInteger` untuk `user_id` sengaja dipilih agar cocok dengan `users.id` yang bertipe `increments` (`UNSIGNED INT`).
- Kegunaan: Merekam audit log dan notifikasi peristiwa bisnis (seperti reservasi masuk, denda keterlambatan, kamar dihapus, hingga pengeluaran baru) sekaligus menyimpan payload mentah tambahan di `data_detail` untuk kebutuhan tampilan detail.
- Manfaat & Dampak: Menggunakan `id()` (`BIGINT`) pada tabel log mencegah kapasitas ID habis saat ribuan event menumpuk bertahun-tahun. Jika `user_id` diubah ke `foreignId()` (`BIGINT`) tanpa mengubah tabel `users`, MySQL akan langsung menggagalkan migrasi karena tipe foreign key tidak cocok dengan kolom referensi.

#### Baris 23-27: Relasi foreign key dan indeks pencarian
```php
            $table->foreign('user_id')->references('id')->on('users')->onDelete('set null');
            $table->index('sumber');
            $table->index('tipe_aktivitas');
        });
    }
```
- Arti: Mengikat `user_id` ke `users.id` dengan aturan `ON DELETE SET NULL`, lalu memasang dua indeks terpisah pada kolom `sumber` dan `tipe_aktivitas`.
- Fungsi: Database menjaga validitas referensi user sekaligus mempercepat query `WHERE sumber = ...` atau `WHERE tipe_aktivitas = ...` lewat struktur B-Tree.
- Kegunaan: Memungkinkan halaman riwayat notifikasi admin menyaring aktivitas berdasarkan modul sumber (`reservasi`, `tagihan`, `admin`) atau jenis aksinya tanpa membaca seluruh tabel secara penuh.
- Manfaat & Dampak: Opsi `onDelete('set null')` menjaga riwayat log tetap utuh meskipun akun user yang memicu kejadian suatu saat dihapus permanen. Kalau opsi itu diganti jadi `cascade`, penghapusan satu user bakal ikut menyapu seluruh jejak audit transaksi yang pernah dipicunya.

#### Baris 29-36: Method `down()` untuk rollback
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('notifikasi_khusus');
    }
};
```
- Arti: Menghapus tabel `notifikasi_khusus` beserta seluruh indeks dan relasinya saat rollback dijalankan.
- Fungsi: Menjalankan perintah SQL `DROP TABLE IF EXISTS notifikasi_khusus`.
- Kegunaan: Membalikkan efek migrasi secara bersih saat pengujian ulang skema.
- Manfaat & Dampak: Mencegah gagal rollback ketika tabel tidak ditemukan.

**Catatan Baris Kritis**
- Baris 20 dan 23: Tipe `unsignedInteger('user_id')` harus presisi menyamai `increments('id')` di tabel `users`, dan aturan `onDelete('set null')` melindungi histori audit dari kehilangan data saat ada force delete user.

---

## `database/migrations/2026_06_21_074556_add_soft_deletes_to_essential_tables.php` (52 baris)

**Konteks File**
Migrasi ini mengaktifkan dukungan soft delete secara serentak pada empat tabel inti proyek: `users`, `kamar`, `penyewa`, dan `reservasi`. Perubahan ini berjalan seiring dengan penambahan trait `Illuminate\Database\Eloquent\SoftDeletes` di model `User`, `Kamar`, `Penyewa`, dan `Reservasi` agar penghapusan data bisnis tidak menghancurkan integritas riwayat tagihan dan pembayaran.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Header dan deklarasi kelas migrasi
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Mengimpor komponen Schema Builder Laravel dan mengembalikan instance kelas migrasi anonim.
- Fungsi: Menjadi pintu masuk eksekusi migrasi perubahan kolom.
- Kegunaan: Mendefinisikan patch skema penambahan kolom `deleted_at`.
- Manfaat & Dampak: Memastikan migrasi terisolasi tanpa konflik nama kelas.

#### Baris 9-29: Method `up()` menambahkan kolom `deleted_at` berindeks ke empat tabel
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->softDeletes()->index();
        });

        Schema::table('kamar', function (Blueprint $table) {
            $table->softDeletes()->index();
        });

        Schema::table('penyewa', function (Blueprint $table) {
            $table->softDeletes()->index();
        });

        Schema::table('reservasi', function (Blueprint $table) {
            $table->softDeletes()->index();
        });
    }
```
- Arti: Memodifikasi tabel `users`, `kamar`, `penyewa`, dan `reservasi` untuk menambahkan kolom nullable `deleted_at` bertipe `TIMESTAMP` yang langsung diberi indeks tunggal.
- Fungsi: Mengubah struktur empat tabel secara berurutan lewat `ALTER TABLE ... ADD COLUMN deleted_at TIMESTAMP NULL, ADD INDEX ...`.
- Kegunaan: Saat admin menghapus kamar, penyewa, user, atau reservasi dari dashboard, Eloquent hanya mengisi stempel waktu di `deleted_at` sehingga catatan transaksi historis (tagihan, pembayaran, chat) tidak rusak oleh constraint `ON DELETE RESTRICT`.
- Manfaat & Dampak: Pemasangan `.index()` langsung membantu query global scope Eloquent (`WHERE deleted_at IS NULL`) yang selalu ikut berjalan di hampir semua query aplikasi. Jika kolom ini tidak ada saat trait `SoftDeletes` sudah aktif di model, setiap query ke empat model tersebut langsung gagal dengan error `Unknown column 'deleted_at'`.

#### Baris 31-52: Method `down()` menghapus kolom `deleted_at` secara terbalik
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('reservasi', function (Blueprint $table) {
            $table->dropSoftDeletes();
        });

        Schema::table('penyewa', function (Blueprint $table) {
            $table->dropSoftDeletes();
        });

        Schema::table('kamar', function (Blueprint $table) {
            $table->dropSoftDeletes();
        });

        Schema::table('users', function (Blueprint $table) {
            $table->dropSoftDeletes();
        });
    }
};
```
- Arti: Membalikkan perubahan dengan menghapus kolom `deleted_at` dari tabel `reservasi`, `penyewa`, `kamar`, lalu `users`.
- Fungsi: Menjalankan `ALTER TABLE ... DROP COLUMN deleted_at` (yang sekaligus menghapus indeks tunggal yang melekat pada kolom tersebut di MySQL).
- Kegunaan: Mengembalikan skema keempat tabel ke kondisi sebelum fitur soft delete diterapkan.
- Manfaat & Dampak: Urutan penghapusan dibalik dari tabel anak ke tabel induk mengikuti praktik rollback yang rapi. Catatan penting: jika rollback dijalankan saat ada data yang sudah di-soft-delete, informasi waktu penghapusan akan hilang permanen dan baris tersebut kembali muncul sebagai data aktif.

**Catatan Baris Kritis**
- Baris 15, 19, 23, 27: Kehadiran `deleted_at` mengubah perilaku constraint `UNIQUE` bawaan di MySQL karena baris terhapus tetap menghuni tabel. Efek samping inilah yang nantinya memicu migrasi tambahan pada panjang kolom unik (2026-06-21 dan 2026-07-12) serta kolom virtual unik pada 2026-07-11.

---

## `database/migrations/2026_06_21_150000_increase_nomor_kamar_length.php` (28 baris)

**Konteks File**
Migrasi ini memperlebar batas panjang kolom `nomor_kamar` pada tabel `kamar` dari 10 karakter (aturan awal di `2026_01_01_000001_create_kamar_table.php`) menjadi 50 karakter. Perubahan ini muncul beberapa jam setelah penerapan soft delete agar nomor kamar mampu menampung sufiks penanda penghapusan atau penamaan unit yang lebih panjang.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor kelas migrasi dan pembukaan kelas anonim
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Memuat kelas dasar migrasi dan Schema Builder untuk memodifikasi kolom tabel yang sudah ada.
- Fungsi: Menginisialisasi struktur kelas migrasi Laravel.
- Kegunaan: Kerangka awal untuk mengubah kapasitas kolom `kamar.nomor_kamar`.
- Manfaat & Dampak: Mencegah duplikasi nama kelas dengan migrasi lain.

#### Baris 9-17: Method `up()` melebarkan `nomor_kamar` menjadi 50 karakter
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('kamar', function (Blueprint $table) {
            $table->string('nomor_kamar', 50)->change();
        });
    }
```
- Arti: Mengubah definisi kolom `nomor_kamar` yang sudah ada di tabel `kamar` menjadi `VARCHAR(50)`.
- Fungsi: Method `->change()` memerintahkan Laravel menghasilkan query `ALTER TABLE kamar MODIFY nomor_kamar VARCHAR(50) NOT NULL` tanpa menghapus isi data maupun indeks unik yang sudah terpasang.
- Kegunaan: Memberi ruang ekstra jika sistem menempelkan sufiks soft-delete (seperti `_deleted_<timestamp>`) pada nomor kamar lama supaya nomor asli (misal `101`) bisa dipakai kembali oleh kamar baru, atau jika admin menamai kamar dengan label panjang.
- Manfaat & Dampak: Tanpa pelebaran ini, string nomor kamar yang ditempeli sufiks penghapusan akan langsung melebihi batas 10 karakter dan memicu error `SQLSTATE[22001]: Data too long for column 'nomor_kamar'`.

#### Baris 19-28: Method `down()` mengembalikan panjang kolom ke 10 karakter
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('kamar', function (Blueprint $table) {
            $table->string('nomor_kamar', 10)->change();
        });
    }
};
```
- Arti: Mengecilkan kembali kapasitas kolom `nomor_kamar` ke `VARCHAR(10)` saat migrasi di-rollback.
- Fungsi: Mengeksekusi `ALTER TABLE kamar MODIFY nomor_kamar VARCHAR(10) NOT NULL`.
- Kegunaan: Mengembalikan struktur kolom persis seperti definisi migrasi awal tahun 2026.
- Manfaat & Dampak: Jika rollback dijalankan ketika di database sudah ada baris `nomor_kamar` yang panjangnya di atas 10 karakter, MySQL dalam strict mode akan menolak operasi ini agar data tidak terpotong diam-diam.

**Catatan Baris Kritis**
- Baris 25: Penciutan kolom dari 50 ke 10 karakter pada `down()` rawan gagal di lingkungan produksi atau staging yang sudah memiliki data kamar ber-sufiks panjang.

---

## `database/migrations/2026_06_21_160000_add_indexes_to_chat_messages_and_tagihan_tables.php` (88 baris)

**Konteks File**
Migrasi ini mengoptimalkan performa query pada dua fitur sibuk: obrolan reservasi (`chat_messages`) dan daftar tagihan per penyewa (`tagihan`). Migrasi ini juga menaruh perhatian khusus pada perilaku internal MySQL soal indeks foreign key agar proses tambah dan hapus indeks berlangsung idempoten tanpa memicu error constraint.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor standar migrasi
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Mengimpor `Migration`, `Blueprint`, dan `Schema` untuk manipulasi indeks tabel.
- Fungsi: Menyiapkan API introspeksi indeks (`Schema::getIndexes`) dan modifikasi tabel.
- Kegunaan: Basis penulisan migrasi optimasi indeks `chat_messages` dan `tagihan`.
- Manfaat & Dampak: Di Laravel 12, `Schema::getIndexes()` bekerja lintas driver tanpa perlu lagi paket pihak ketiga seperti Doctrine DBAL.

#### Baris 9-23: Penambahan indeks komposit `(reservasi_id, created_at)` pada `chat_messages`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('chat_messages', function (Blueprint $table) {
            $indexes = Schema::getIndexes('chat_messages');
            $hasIndex = collect($indexes)->contains(function ($index) {
                return $index['name'] === 'chat_messages_reservasi_id_created_at_index';
            });

            if (! $hasIndex) {
                $table->index(['reservasi_id', 'created_at']);
            }
        });
```
- Arti: Memeriksa daftar seluruh indeks di tabel `chat_messages`; bila indeks bernama `chat_messages_reservasi_id_created_at_index` belum ada, barulah indeks komposit atas kolom `reservasi_id` dan `created_at` dibuat.
- Fungsi: `Schema::getIndexes('chat_messages')` mengambil metadata indeks dari database, dibungkus `collect()` untuk pengecekan keberadaan, lalu memanggil `CREATE INDEX` kondisional.
- Kegunaan: Mempercepat pengambilan histori pesan chat untuk satu reservasi yang diurutkan berdasarkan waktu kirim (`WHERE reservasi_id = ? ORDER BY created_at`).
- Manfaat & Dampak: Pengecekan idempoten (`if (! $hasIndex)`) mencegah crash `Duplicate key name` jika migrasi dijalankan pada database yang sebelumnya sudah di-patch manual. Indeks komposit ini nantinya disempurnakan lagi di migrasi 2026-06-29.

#### Baris 25-36: Penghapusan indeks tunggal redundan `chat_messages_reservasi_id_foreign`
```php
        // Drop the single-column foreign key index if it exists to avoid redundancy,
        // since the composite index covers reservasi_id as its leftmost column.
        Schema::table('chat_messages', function (Blueprint $table) {
            $indexes = Schema::getIndexes('chat_messages');
            $hasSingle = collect($indexes)->contains(function ($index) {
                return $index['name'] === 'chat_messages_reservasi_id_foreign';
            });

            if ($hasSingle) {
                $table->dropIndex('chat_messages_reservasi_id_foreign');
            }
        });
```
- Arti: Setelah indeks komposit terbentuk, blok kedua ini mengecek apakah indeks tunggal otomatis milik foreign key `chat_messages_reservasi_id_foreign` masih ada, lalu menghapusnya.
- Fungsi: Menjalankan `ALTER TABLE chat_messages DROP INDEX chat_messages_reservasi_id_foreign` secara terpisah di `Schema::table` baru agar indeks komposit sudah sah terdaftar lebih dulu.
- Kegunaan: Mengurangi overhead penulisan (`INSERT`/`UPDATE`) dan ruang disk pada tabel chat, karena aturan leftmost prefix di MySQL membuat indeks `(reservasi_id, created_at)` sudah cukup untuk menopang foreign key `reservasi_id`.
- Manfaat & Dampak: Pemisahan blok `Schema::table` sangat menentukan di sini: kalau indeks tunggal dihapus sebelum indeks komposit benar-benar terbentuk di MySQL, engine InnoDB akan menolak penghapusan dengan error `Cannot drop index: needed in a foreign key constraint`.

#### Baris 38-48: Penambahan indeks komposit `(penyewa_id, status)` pada `tagihan`
```php
        Schema::table('tagihan', function (Blueprint $table) {
            $indexes = Schema::getIndexes('tagihan');
            $hasIndex = collect($indexes)->contains(function ($index) {
                return $index['name'] === 'tagihan_penyewa_id_status_index';
            });

            if (! $hasIndex) {
                $table->index(['penyewa_id', 'status']);
            }
        });
    }
```
- Arti: Mengecek apakah indeks komposit `tagihan_penyewa_id_status_index` sudah terpasang di tabel `tagihan`, lalu membuatnya jika belum ada.
- Fungsi: Membuat B-Tree index dua kolom `(penyewa_id, status)` dengan konvensi penamaan otomatis Laravel.
- Kegunaan: Mempercepat query yang sangat sering dijalankan di portal penyewa dan panel admin, misalnya mengambil semua tagihan berstatus `pending` atau `terlambat` milik seorang penyewa tertentu.
- Manfaat & Dampak: Mengurangi full scan pada daftar tagihan satu penyewa seiring bertambahnya siklus penagihan bulanan. Menghapus indeks ini tidak merusak fungsionalitas, tetapi memperlambat dashboard billing saat data membesar.

#### Baris 50-75: Method `down()` mengembalikan indeks foreign key `chat_messages` dengan aman
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('chat_messages', function (Blueprint $table) {
            $indexes = Schema::getIndexes('chat_messages');
            $hasIndex = collect($indexes)->contains(function ($index) {
                return $index['name'] === 'chat_messages_reservasi_id_created_at_index';
            });

            if ($hasIndex) {
                // MySQL requires an index on the foreign key column (reservasi_id).
                // Before dropping the composite index (which starts with reservasi_id),
                // we must ensure a single-column index on reservasi_id exists so the foreign key constraint remains satisfied.
                $hasSingle = collect($indexes)->contains(function ($idx) {
                    return $idx['name'] === 'chat_messages_reservasi_id_foreign';
                });

                if (! $hasSingle) {
                    $table->index('reservasi_id', 'chat_messages_reservasi_id_foreign');
                }

                $table->dropIndex('chat_messages_reservasi_id_created_at_index');
            }
        });
```
- Arti: Saat rollback pada `chat_messages`, kode mengecek keberadaan indeks komposit; jika ada, ia membuat ulang indeks tunggal `chat_messages_reservasi_id_foreign` dulu sebelum menghapus indeks komposit.
- Fungsi: Memastikan constraint foreign key `reservasi_id` tetap punya indeks pendukung sepanjang transaksi `ALTER TABLE` di MySQL.
- Kegunaan: Menjaga perintah `php artisan migrate:rollback` tidak macet oleh aturan ketat InnoDB terkait foreign key index.
- Manfaat & Dampak: Jika baris 69-71 dihilangkan dan langsung memanggil `dropIndex`, MySQL akan melempar error constraint 1553 (`Cannot drop index 'chat_messages_reservasi_id_created_at_index': needed in a foreign key constraint`).

#### Baris 77-88: Rollback indeks komposit pada `tagihan`
```php
        Schema::table('tagihan', function (Blueprint $table) {
            $indexes = Schema::getIndexes('tagihan');
            $hasIndex = collect($indexes)->contains(function ($index) {
                return $index['name'] === 'tagihan_penyewa_id_status_index';
            });

            if ($hasIndex) {
                $table->dropIndex(['penyewa_id', 'status']);
            }
        });
    }
};
```
- Arti: Mengecek apakah indeks `tagihan_penyewa_id_status_index` masih terpasang di `tagihan`, dan menghapusnya jika ditemukan.
- Fungsi: Memanggil `dropIndex(['penyewa_id', 'status'])` yang otomatis dikonversi Laravel menjadi nama indeks `tagihan_penyewa_id_status_index`.
- Kegunaan: Membersihkan indeks tambahan di tabel `tagihan` secara bersih saat rollback.
- Manfaat & Dampak: Pengecekan `$hasIndex` menjaga proses rollback tetap sukses meskipun indeks sudah dihapus lebih dulu.

**Catatan Baris Kritis**
- Baris 27-36 dan 69-73: Urutan penciptaan indeks pengganti sebelum penghapusan indeks lama adalah kunci agar InnoDB MySQL tidak menolak perubahan karena ketergantungan foreign key `reservasi_id`.
- Interaksi antar-migrasi: Migrasi `2026_06_29_100000_optimize_chat_messages_indexes.php` nantinya akan menghapus `chat_messages_reservasi_id_created_at_index`, jadi migrasi ini tidak boleh dihapus atau diubah urutannya.

---

## `database/migrations/2026_06_23_100000_add_tanggal_keluar_seharusnya_to_penyewa_table.php` (49 baris)

**Konteks File**
Migrasi ini menambahkan kolom `tanggal_keluar_seharusnya` pada tabel `penyewa` sekaligus melakukan backfill (data catch-up) bagi seluruh penyewa yang sedang berstatus `aktif`. Kolom ini membedakan antara tanggal rencana habis masa sewa (`tanggal_keluar_seharusnya`) dengan tanggal aktual penyewa benar-benar keluar (`tanggal_keluar`).

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Impor dependensi migrasi, Query Builder, dan Carbon
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Carbon;

return new class extends Migration
{
```
- Arti: Selain kelas migrasi standar, file ini mengimpor facade `DB` untuk manipulasi data langsung dan `Illuminate\Support\Carbon` untuk kalkulasi tanggal.
- Fungsi: Memungkinkan migrasi melakukan operasi DML (`SELECT` dan `UPDATE`) setelah DDL (`ALTER TABLE`) selesai.
- Kegunaan: Dibutuhkan agar migrasi langsung mengisi tanggal jatuh tempo keluar bagi penghuni lama setelah kolom baru ditambahkan.
- Manfaat & Dampak: Menggunakan Query Builder (`DB::table`) ketimbang Eloquent model di dalam migrasi menghindari bentrok kalau suatu saat definisi model, mutator, atau global scope `Penyewa` berubah di masa depan.

#### Baris 11-18: Penambahan kolom `tanggal_keluar_seharusnya` di tabel `penyewa`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('penyewa', function (Blueprint $table) {
            $table->date('tanggal_keluar_seharusnya')->nullable()->after('tanggal_keluar');
        });
```
- Arti: Menambahkan kolom baru `tanggal_keluar_seharusnya` bertipe `DATE`, boleh `NULL`, tepat di sebelah kanan kolom `tanggal_keluar`.
- Fungsi: Menjalankan `ALTER TABLE penyewa ADD COLUMN tanggal_keluar_seharusnya DATE NULL AFTER tanggal_keluar`.
- Kegunaan: Menyimpan target akhir kontrak sewa penghuni berdasarkan tipe sewa dan durasi awal, yang dipakai sistem untuk pemantauan masa habis kontrak dan cek tumpang tindih jadwal kamar.
- Manfaat & Dampak: Membuat kolom ini `nullable()` sangat tepat karena baris lama belum punya nilainya sebelum backfill berjalan, dan penyewa nonaktif lama pun tidak perlu dipaksa terisi.

#### Baris 20-38: Data catch-up (backfill) bagi seluruh penyewa berstatus `aktif`
```php
        // Data Catch-up untuk penyewa yang sedang aktif saat ini
        $penyewaAktif = DB::table('penyewa')->where('status', 'aktif')->get();
        foreach ($penyewaAktif as $p) {
            $tanggalMasuk = Carbon::parse($p->tanggal_masuk);
            
            if ($p->tipe_sewa === 'harian') {
                $tanggalKeluarSeharusnya = $tanggalMasuk->copy()->addDays($p->durasi)->toDateString();
            } elseif ($p->tipe_sewa === 'mingguan') {
                $tanggalKeluarSeharusnya = $tanggalMasuk->copy()->addWeeks($p->durasi)->toDateString();
            } else {
                // bulanan
                $tanggalKeluarSeharusnya = $tanggalMasuk->copy()->addMonths($p->durasi)->toDateString();
            }

            DB::table('penyewa')->where('id', $p->id)->update([
                'tanggal_keluar_seharusnya' => $tanggalKeluarSeharusnya
            ]);
        }
    }
```
- Arti: Mengambil semua baris `penyewa` dengan `status = 'aktif'`, mem-parsing `tanggal_masuk` lewat Carbon, lalu menambah hari (`harian`), minggu (`mingguan`), atau bulan (`bulanan`) sejumlah `durasi`, dan menuliskan hasilnya ke kolom `tanggal_keluar_seharusnya`.
- Fungsi: Melakukan loop pembaruan satu per satu berdasarkan ID penyewa memakai `copy()` agar objek `$tanggalMasuk` tidak termutasi.
- Kegunaan: Mengisi data historis secara otomatis saat migrasi dijalankan di produksi supaya fitur pemantauan kontrak berakhir dan validasi overlap langsung bekerja pada penyewa yang sudah telanjur menghuni kost.
- Manfaat & Dampak: Jika data catch-up ini tidak ada, seluruh penyewa aktif lama akan memiliki nilai `NULL` di `tanggal_keluar_seharusnya` sehingga fitur pengingat masa sewa atau kalkulasi ketersediaan kamar bisa salah membaca status kamar mereka. Perlu diperhatikan bahwa pembaruan di dalam loop tidak dibungkus transaksi khusus; untuk skala ratusan kamar kost hal ini masih sangat cepat, tetapi bisa berat jika suatu hari baris aktif mencapai puluhan ribu.

#### Baris 40-49: Method `down()` menghapus kolom `tanggal_keluar_seharusnya`
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('penyewa', function (Blueprint $table) {
            $table->dropColumn('tanggal_keluar_seharusnya');
        });
    }
};
```
- Arti: Menghapus kolom `tanggal_keluar_seharusnya` dari tabel `penyewa` saat rollback.
- Fungsi: Mengeksekusi `ALTER TABLE penyewa DROP COLUMN tanggal_keluar_seharusnya`.
- Kegunaan: Mengembalikan struktur tabel `penyewa` seperti sebelum migrasi dijalankan.
- Manfaat & Dampak: Menghapus kolom ini juga akan menghapus seluruh nilai hasil backfill dan jadwal keluar yang sudah disimpan. Selain itu, migrasi 2026-07-11 nantinya memasang CHECK constraint `chk_penyewa_tanggal_logic` yang merujuk kolom ini, jadi rollback harus selalu berurutan mundur.

**Catatan Baris Kritis**
- Baris 21-37: Operasi backfill membaca kolom `tanggal_masuk` dan `durasi` secara langsung. Jika ada data korup dengan `tanggal_masuk` kosong pada penyewa aktif, `Carbon::parse(null)` akan menghasilkan tanggal hari ini alih-alih melempar error, yang diam-diam bisa menghasilkan tanggal keluar yang meleset.

---

## `database/migrations/2026_06_29_100000_optimize_chat_messages_indexes.php` (42 baris)

**Konteks File**
Migrasi ini menyempurnakan strategi indexing pada tabel `chat_messages` yang sebelumnya dipasang pada `2026_06_21_160000_add_indexes_to_chat_messages_and_tagihan_tables.php`. Perubahan difokuskan untuk mempercepat polling/fetch pesan baru berbasis `id` (bukan `created_at`) sekaligus mempercepat pembaruan status pesan belum dibaca (`is_read`).

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor standar dan deklarasi kelas migrasi
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Mengimpor `Migration`, `Blueprint`, dan `Schema` untuk mengubah daftar indeks pada tabel `chat_messages`.
- Fungsi: Menyediakan metode tambah dan hapus indeks Laravel.
- Kegunaan: Kerangka migrasi optimasi lanjutan tabel obrolan reservasi.
- Manfaat & Dampak: Mengikuti format kelas anonim standar Laravel.

#### Baris 9-20: Pembuatan dua indeks komposit baru di `chat_messages`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('chat_messages', function (Blueprint $table) {
            // 1. Tambah indeks komposit baru untuk optimasi kueri fetch chat (reservasi_id, id)
            $table->index(['reservasi_id', 'id'], 'chat_messages_reservasi_id_id_index');

            // 2. Tambah indeks komposit baru untuk optimasi kueri update is_read (reservasi_id, is_read, sender_id)
            $table->index(['reservasi_id', 'is_read', 'sender_id'], 'chat_messages_reservasi_read_status_index');
        });
```
- Arti: Menambahkan dua indeks komposit dengan nama eksplisit: `(reservasi_id, id)` untuk pembacaan pesan urut ID, dan `(reservasi_id, is_read, sender_id)` untuk menyaring serta memperbarui status pesan yang belum terbaca milik lawan bicara.
- Fungsi: Menjalankan `ALTER TABLE chat_messages ADD INDEX ...` yang otomatis tetap memenuhi kebutuhan leftmost prefix foreign key `reservasi_id` di MySQL.
- Kegunaan: Mempercepat endpoint polling chat (`WHERE reservasi_id = ? AND id > ? ORDER BY id ASC`) serta query mark-as-read (`UPDATE chat_messages SET is_read = 1 WHERE reservasi_id = ? AND is_read = 0 AND sender_id != ?`).
- Manfaat & Dampak: Pengurutan berbasis `id` (integer auto-increment yang sudah menjadi clustered key InnoDB) jauh lebih stabil dan cepat daripada `created_at` yang bisa memiliki nilai kembar dalam satu detik. Indeks kedua juga mengurangi lock contention ketika admin dan penyewa saling membuka ruang chat secara bersamaan.

#### Baris 22-26: Penghapusan indeks komposit lama `(reservasi_id, created_at)`
```php
        Schema::table('chat_messages', function (Blueprint $table) {
            // 3. Hapus indeks komposit lama yang kurang efisien
            $table->dropIndex('chat_messages_reservasi_id_created_at_index');
        });
    }
```
- Arti: Menghapus indeks lama `chat_messages_reservasi_id_created_at_index` dalam panggilan `Schema::table` tersendiri.
- Fungsi: Mengeksekusi `ALTER TABLE chat_messages DROP INDEX chat_messages_reservasi_id_created_at_index`.
- Kegunaan: Membersihkan indeks usang setelah penggantinya `(reservasi_id, id)` sudah terpasang supaya tidak memboroskan ruang memori buffer pool dan memperlambat operasi insert pesan.
- Manfaat & Dampak: Karena indeks baru yang berawalan `reservasi_id` sudah selesai dibuat di blok sebelumnya, MySQL mengizinkan penghapusan indeks lama tanpa mengeluhkan foreign key constraint. Sebaliknya, jika indeks lama tidak ditemukan (misalnya karena migrasi sebelumnya dilewati), baris ini akan melempar SQL error karena tidak memakai pengecekan `Schema::getIndexes()`.

#### Baris 28-42: Method `down()` membalikkan perubahan indeks
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('chat_messages', function (Blueprint $table) {
            $table->index(['reservasi_id', 'created_at'], 'chat_messages_reservasi_id_created_at_index');
        });

        Schema::table('chat_messages', function (Blueprint $table) {
            $table->dropIndex('chat_messages_reservasi_id_id_index');
            $table->dropIndex('chat_messages_reservasi_read_status_index');
        });
    }
};
```
- Arti: Membuat ulang indeks lama `(reservasi_id, created_at)` lebih dulu, baru kemudian menghapus kedua indeks komposit baru.
- Fungsi: Menjaga kesinambungan dukungan indeks untuk foreign key `reservasi_id` sepanjang rollback berlangsung.
- Kegunaan: Memulihkan kondisi indeks tabel `chat_messages` persis seperti setelah migrasi 2026-06-21.
- Manfaat & Dampak: Jika urutan dua blok `Schema::table` di `down()` ditukar, InnoDB akan menggagalkan rollback saat mencoba menghapus kedua indeks yang diawali `reservasi_id` karena foreign key bakal kehilangan seluruh indeks pendukungnya.

**Catatan Baris Kritis**
- Baris 24 dan 33-40: Urutan tambah-dulu-baru-hapus di `up()` maupun `down()` wajib dipertahankan demi kepatuhan foreign key `reservasi_id` pada InnoDB. Selain itu, migrasi ini tidak membungkus `dropIndex` dengan cek keberadaan indeks, sehingga bergantung mutlak pada migrasi `2026_06_21_160000_add_indexes_to_chat_messages_and_tagihan_tables.php`.

---

## `database/migrations/2026_06_29_101500_add_composite_indexes_for_soft_deletes_and_performance.php` (64 baris)

**Konteks File**
Setelah soft delete aktif di empat tabel utama (`kamar`, `penyewa`, `reservasi`, dan `users`), hampir semua query filter aplikasi menggabungkan kondisi bisnis (seperti `status`, `tipe`, `lantai`, `kamar_id`, `user_id`, `role`) dengan klausa otomatis `deleted_at IS NULL`. Migrasi ini memasang sepuluh indeks komposit berpasangan dengan `deleted_at` agar MySQL bisa melayani kedua kondisi tersebut dalam satu kali pencarian indeks.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor dasar dan kelas migrasi anonim
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Memuat `Migration`, `Blueprint`, dan `Schema` lalu membuka kelas migrasi anonim.
- Fungsi: Menyiapkan Schema Builder untuk mendaftarkan indeks komposit di empat tabel.
- Kegunaan: Struktur awal migrasi akselerasi query soft delete.
- Manfaat & Dampak: Mengikuti pola standar seluruh file migrasi di proyek ini.

#### Baris 9-18: Tiga indeks komposit untuk tabel `kamar`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('kamar', function (Blueprint $table) {
            $table->index(['status', 'deleted_at'], 'idx_kamar_status_deleted_at');
            $table->index(['tipe', 'deleted_at'], 'idx_kamar_tipe_deleted_at');
            $table->index(['lantai', 'deleted_at'], 'idx_kamar_lantai_deleted_at');
        });
```
- Arti: Memasang tiga indeks komposit pada tabel `kamar` dengan nama eksplisit yang masing-masing memasangkan `status`, `tipe`, dan `lantai` dengan `deleted_at`.
- Fungsi: Membuat tiga B-Tree index di tabel `kamar` untuk mempercepat filter katalog dan dashboard.
- Kegunaan: Dipakai saat halaman katalog depan atau panel admin menyaring kamar aktif yang berstatus `tersedia`, bertipe `vip`/`deluxe`/`standar`, atau berada di lantai 1 dan 2.
- Manfaat & Dampak: Penamaan eksplisit seperti `idx_kamar_status_deleted_at` mempermudah identifikasi saat audit `EXPLAIN` atau saat penghapusan indeks di migrasi mendatang. Karena `idx_kamar_status_deleted_at` berawalan `status`, indeks lama `idx_status` jadi redundan dan nantinya dibuang pada migrasi optimasi 2026-07-11.

#### Baris 20-35: Indeks komposit untuk tabel `penyewa`, `reservasi`, dan `users`
```php
        Schema::table('penyewa', function (Blueprint $table) {
            $table->index(['status', 'deleted_at'], 'idx_penyewa_status_deleted_at');
            $table->index(['kamar_id', 'deleted_at'], 'idx_penyewa_kamar_deleted_at');
            $table->index(['user_id', 'deleted_at'], 'idx_penyewa_user_deleted_at');
        });

        Schema::table('reservasi', function (Blueprint $table) {
            $table->index(['status', 'deleted_at'], 'idx_reservasi_status_deleted_at');
            $table->index(['kamar_id', 'deleted_at'], 'idx_reservasi_kamar_deleted_at');
            $table->index(['user_id', 'deleted_at'], 'idx_reservasi_user_deleted_at');
        });

        Schema::table('users', function (Blueprint $table) {
            $table->index(['role', 'deleted_at'], 'idx_users_role_deleted_at');
        });
    }
```
- Arti: Memasang masing-masing tiga indeks komposit pada `penyewa` dan `reservasi` (`status`, `kamar_id`, `user_id` digabung `deleted_at`), ditambah satu indeks komposit `(role, deleted_at)` pada `users`.
- Fungsi: Memungkinkan query relasi Eloquent (seperti `hasMany`, `belongsTo`, maupun filter role admin/penyewa) menghindari table scan saat klausa `AND deleted_at IS NULL` disisipkan otomatis oleh trait `SoftDeletes`.
- Kegunaan: Mempercepat penghitungan statistik dashboard, pengecekan reservasi atau penyewa aktif per user dan per kamar, serta daftar akun berdasarkan role.
- Manfaat & Dampak: Penempatan kolom dengan selektivitas filter utama di sisi kiri (`status`, `kamar_id`, `user_id`, `role`) membuat indeks ini sekaligus melayani query tanpa `deleted_at` (misalnya `withTrashed()`). Khusus `idx_penyewa_user_deleted_at` sempat dianggap redundan lalu di-drop pada migrasi 2026-07-11 karena saat itu `penyewa.user_id` masih punya unique constraint.

#### Baris 37-64: Method `down()` menghapus kesepuluh indeks komposit
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropIndex('idx_users_role_deleted_at');
        });

        Schema::table('reservasi', function (Blueprint $table) {
            $table->dropIndex('idx_reservasi_status_deleted_at');
            $table->dropIndex('idx_reservasi_kamar_deleted_at');
            $table->dropIndex('idx_reservasi_user_deleted_at');
        });

        Schema::table('penyewa', function (Blueprint $table) {
            $table->dropIndex('idx_penyewa_status_deleted_at');
            $table->dropIndex('idx_penyewa_kamar_deleted_at');
            $table->dropIndex('idx_penyewa_user_deleted_at');
        });

        Schema::table('kamar', function (Blueprint $table) {
            $table->dropIndex('idx_kamar_status_deleted_at');
            $table->dropIndex('idx_kamar_tipe_deleted_at');
            $table->dropIndex('idx_kamar_lantai_deleted_at');
        });
    }
};
```
- Arti: Menghapus seluruh indeks komposit yang dibuat pada `up()` dengan urutan tabel terbalik (`users`, `reservasi`, `penyewa`, `kamar`).
- Fungsi: Menjalankan perintah `DROP INDEX` untuk masing-masing nama indeks eksplisit.
- Kegunaan: Menyediakan jalur rollback bersih bila migrasi indeks dibatalkan.
- Manfaat & Dampak: Karena semua indeks memakai nama kustom eksplisit, `dropIndex` menjadi ringkas dan bebas dari risiko salah tebak nama otomatis Laravel.

**Catatan Baris Kritis**
- Baris 23, 27-28, dan 33: Beberapa indeks komposit di sini (`idx_penyewa_user_deleted_at`, `idx_reservasi_status_deleted_at`, `idx_reservasi_kamar_deleted_at`, `idx_users_role_deleted_at`, dan `idx_kamar_status_deleted_at`) menjadi dasar bagi migrasi `2026_07_11_160000_optimize_database_performance.php` saat membuang indeks tunggal lama. Mengubah nama indeks di sini akan memutus kompatibilitas dengan migrasi tersebut.

---
## `database/migrations/2026_07_11_100325_create_whatsapp_clicks_table.php` (33 baris)

**Konteks File**
Migrasi ini membuat tabel `whatsapp_clicks` untuk mencatat statistik klik tombol WhatsApp dari pengunjung website Asri Boarding House. Model `App\Models\WhatsappClick` menulis ke tabel ini setiap kali calon penyewa mengeklik CTA WhatsApp di halaman utama maupun detail kamar, sehingga admin bisa melacak kamar mana yang paling banyak menarik minat.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor standar dan deklarasi kelas migrasi
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Memuat kelas `Migration`, `Blueprint`, dan `Schema` dari Laravel lalu mengembalikan kelas migrasi anonim.
- Fungsi: Menyiapkan antarmuka pembuat tabel baru di dalam pipeline migrasi artisan.
- Kegunaan: Kerangka dasar pembentukan tabel analitik klik WhatsApp.
- Manfaat & Dampak: Mencegah konflik penamaan antar file migrasi di seluruh proyek.

#### Baris 9-24: Method `up()` membentuk kolom dan foreign key `whatsapp_clicks`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('whatsapp_clicks', function (Blueprint $table) {
            $table->id();
            $table->string('source', 50);
            $table->unsignedInteger('kamar_id')->nullable();
            $table->string('ip_address', 45)->nullable();
            $table->text('user_agent')->nullable();
            $table->timestamps();

            $table->foreign('kamar_id')->references('id')->on('kamar')->onDelete('set null');
        });
    }
```
- Arti: Membentuk tabel `whatsapp_clicks` berisi `id` (`BIGINT UNSIGNED`), `source` (asal tombol maksimal 50 karakter), `kamar_id` opsional bertipe `UNSIGNED INT`, `ip_address` maksimal 45 karakter, `user_agent` teks panjang, timestamps, serta foreign key `kamar_id` ke `kamar.id` dengan aturan `set null` saat kamar dihapus.
- Fungsi: Menyimpan catatan mentah setiap interaksi klik WhatsApp sekaligus menjaga validitas ID kamar jika klik berasal dari halaman detail unit.
- Kegunaan: Memberi bahan laporan konversi dan trafik prospek pada dashboard analitik admin, termasuk membedakan klik dari tombol mengambang umum vs tombol tanya kamar spesifik.
- Manfaat & Dampak: Panjang `ip_address` 45 karakter sengaja disiapkan untuk menampung format alamat IPv6 penuh (maksimal 39-45 karakter termasuk IPv4-mapped IPv6). Memakai `onDelete('set null')` mencegah data histori klik ikut terhapus atau menggagalkan penghapusan permanen kamar.

#### Baris 26-33: Method `down()` menghapus tabel `whatsapp_clicks`
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('whatsapp_clicks');
    }
};
```
- Arti: Menghapus tabel `whatsapp_clicks` jika ada saat migrasi dibatalkan.
- Fungsi: Mengeksekusi `DROP TABLE IF EXISTS whatsapp_clicks`.
- Kegunaan: Membalikkan efek pembuatan tabel analitik saat rollback.
- Manfaat & Dampak: Aman dijalankan ulang walaupun tabel sudah hilang lebih dulu.

**Catatan Baris Kritis**
- Baris 17 dan 22: Kolom `kamar_id` menggunakan `unsignedInteger` agar selaras dengan `increments('id')` pada tabel `kamar`. Jika diubah ke `foreignId()`, MySQL akan langsung menolak constraint foreign key karena perbedaan tipe 32-bit vs 64-bit.

---

## `database/migrations/2026_07_11_103429_add_indexes_for_overlap_check.php` (36 baris)

**Konteks File**
Migrasi ini memasang indeks komposit empat kolom pada tabel `penyewa` dan `reservasi` khusus untuk mempercepat validasi bentrok jadwal (overlap check). Saat calon penyewa memilih tanggal masuk dan keluar di halaman booking, atau ketika admin mendaftarkan penghuni baru, aplikasi mengecek kedua tabel ini agar satu kamar tidak sampai disewa dua orang pada rentang tanggal yang bersinggungan.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor standar dan pembukaan kelas migrasi
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Mengimpor `Migration`, `Blueprint`, dan `Schema` untuk menambahkan indeks pada tabel eksisting.
- Fungsi: Menyiapkan Schema Builder Laravel.
- Kegunaan: Pembuka file migrasi indeks pengecekan bentrok tanggal.
- Manfaat & Dampak: Standar anonim class Laravel 12 agar tidak terjadi tabrakan nama kelas.

#### Baris 9-21: Method `up()` menambahkan indeks komposit overlap pada `penyewa` dan `reservasi`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('penyewa', function (Blueprint $table) {
            $table->index(['kamar_id', 'status', 'tanggal_masuk', 'tanggal_keluar'], 'idx_penyewa_overlap_check');
        });

        Schema::table('reservasi', function (Blueprint $table) {
            $table->index(['kamar_id', 'status', 'tanggal_mulai', 'tanggal_selesai'], 'idx_reservasi_overlap_check');
        });
    }
```
- Arti: Membuat indeks `idx_penyewa_overlap_check` di tabel `penyewa` atas `(kamar_id, status, tanggal_masuk, tanggal_keluar)` dan `idx_reservasi_overlap_check` di tabel `reservasi` atas `(kamar_id, status, tanggal_mulai, tanggal_selesai)`.
- Fungsi: Menyusun struktur covering/range index yang diawali filter kesetaraan (`kamar_id` dan `status`), lalu diikuti kolom rentang tanggal.
- Kegunaan: Mempercepat query anti-double-booking yang menyaring satu kamar pada status aktif/pending/dp/lunas lalu memeriksa irisan tanggal (`tanggal_mulai < $end AND tanggal_selesai > $start`).
- Manfaat & Dampak: Urutan kolom di indeks ini sudah pas dengan aturan B-Tree (equality columns di depan, range columns di belakang), sehingga engine database bisa langsung melompat ke irisan kamar dan status yang dicari, bahkan menjalankan index-only scan untuk `EXISTS`. Jika urutan tanggal diletakkan sebelum `kamar_id`, efektivitas indeks untuk satu kamar tertentu akan merosot tajam.

#### Baris 23-36: Method `down()` menghapus kedua indeks overlap
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('reservasi', function (Blueprint $table) {
            $table->dropIndex('idx_reservasi_overlap_check');
        });

        Schema::table('penyewa', function (Blueprint $table) {
            $table->dropIndex('idx_penyewa_overlap_check');
        });
    }
};
```
- Arti: Membuang `idx_reservasi_overlap_check` dan `idx_penyewa_overlap_check` berdasarkan nama eksplisitnya saat rollback.
- Fungsi: Menjalankan dua perintah `ALTER TABLE ... DROP INDEX`.
- Kegunaan: Mengembalikan kondisi indeks tabel ke semula bila migrasi dibatalkan.
- Manfaat & Dampak: Karena indeks lain yang diawali `kamar_id` masih ada di kedua tabel, penghapusan indeks ini tidak akan bentrok dengan constraint foreign key `kamar_id`.

**Catatan Baris Kritis**
- Baris 15 dan 19: Kedua indeks ini berinteraksi erat dengan query validasi ketersediaan kamar pada proses reservasi; mengubah urutan kolom indeks (terutama memindahkan `kamar_id` dari posisi paling kiri) bisa mematikan manfaat pencarian cepat sekaligus menghilangkan perlindungan cadangan untuk foreign key `kamar_id`.

---

## `database/migrations/2026_07_11_134300_add_profile_fields_to_users_table.php` (30 baris)

**Konteks File**
Migrasi ini memperluas tabel `users` dengan tiga kolom profil kependudukan dan kontak darurat: `nik`, `nama_wali`, dan `no_wali`. Sebelumnya ketiga informasi itu hanya tersimpan di tabel `penyewa`, sehingga calon penyewa yang baru mendaftar akun belum bisa melengkapi profil sebelum memesan kamar; perubahan ini juga terhubung langsung dengan state `incompleteProfile()` di `UserFactory`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor standar dan deklarasi kelas migrasi
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Mengimpor `Migration`, `Blueprint`, dan `Schema` lalu membuka kelas migrasi anonim.
- Fungsi: Menyiapkan Schema Builder untuk memodifikasi tabel `users`.
- Kegunaan: Struktur dasar penambahan kolom profil user.
- Manfaat & Dampak: Konsisten dengan konvensi Laravel 12.

#### Baris 9-19: Method `up()` menambah `nik`, `nama_wali`, dan `no_wali` ke tabel `users`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('nik', 20)->nullable()->unique()->after('no_hp');
            $table->string('nama_wali', 100)->nullable()->after('nik');
            $table->string('no_wali', 20)->nullable()->after('nama_wali');
        });
    }
```
- Arti: Menambahkan kolom `nik` (`VARCHAR(20)`, nullable, unique) setelah `no_hp`, diikuti `nama_wali` (`VARCHAR(100)`, nullable), dan `no_wali` (`VARCHAR(20)`, nullable).
- Fungsi: Menjalankan `ALTER TABLE users ADD COLUMN ...` sekaligus menciptakan constraint unik bernama `users_nik_unique` pada kolom `nik`.
- Kegunaan: Memungkinkan user melengkapi biodata KTP dan nomor wali di halaman profil akun, yang kemudian bisa diprefill otomatis saat membuat reservasi atau dikonversi menjadi penyewa resmi.
- Manfaat & Dampak: Sifat `nullable()` sangat dibutuhkan karena akun admin (seperti yang dibuat oleh `AdminUserSeeder`) maupun user baru yang baru registrasi belum wajib mengisi NIK dan data wali. Constraint unik `users_nik_unique` di baris 15 nantinya diganti dengan virtual column `active_nik` pada migrasi optimasi yang berjalan pada hari yang sama (`2026_07_11_160000`), lalu kapasitas kolom `nik` juga dilebarkan ke 50 karakter pada `2026_07_12_170000`.

#### Baris 21-30: Method `down()` menghapus ketiga kolom profil
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropColumn(['nik', 'nama_wali', 'no_wali']);
        });
    }
};
```
- Arti: Menghapus sekaligus kolom `nik`, `nama_wali`, dan `no_wali` dari tabel `users`.
- Fungsi: Menjalankan `ALTER TABLE users DROP COLUMN ...` (sekaligus membuang indeks unik `users_nik_unique` jika masih ada).
- Kegunaan: Mengembalikan tabel `users` ke kondisi sebelum fitur kelengkapan profil ditambahkan.
- Manfaat & Dampak: Di SQLite lama maupun beberapa skenario, pastikan indeks unik virtual yang merujuk ke `nik` (dari migrasi `160000`) sudah di-rollback lebih dulu sebelum menjalankan `down()` di file ini agar tidak gagal karena ketergantungan kolom virtual.

**Catatan Baris Kritis**
- Baris 15: Pemasangan `->unique()` pada `nik` membuat indeks `users_nik_unique` yang secara eksplisit di-drop di `2026_07_11_160000_optimize_database_performance.php`. Mengubah nama atau menghilangkan `unique()` di sini akan menyebabkan migrasi `160000` gagal saat memanggil `dropUnique('users_nik_unique')`.

---

## `database/migrations/2026_07_11_160000_optimize_database_performance.php` (365 baris)

**Konteks File**
Ini adalah migrasi refactoring database terbesar di seluruh proyek `asri-boarding-house`. Dalam satu paket terkoordinasi, file ini menyelesaikan empat masalah arsitektur sekaligus: mengganti constraint `UNIQUE` biasa menjadi virtual generated columns agar kompatibel dengan soft delete, membuang indeks tunggal yang redundan, menambah indeks pelaporan keuangan dan chat, memperbaiki perilaku foreign key `log_notifikasi`, serta memasang `CHECK` constraints dan MySQL Event Scheduler untuk pembersihan otomatis sesi dan log lama. Seluruh bagian dipecah dengan pengecekan `$driver === 'mysql'` supaya test suite yang berjalan di SQLite tetap bisa melahap migrasi ini tanpa crash.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Impor facade dan deteksi driver database aktif
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;
use Illuminate\Support\Facades\DB;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        $driver = DB::getDriverName();
```
- Arti: Mengimpor `DB` di samping `Migration`, `Blueprint`, dan `Schema`, lalu membaca nama driver koneksi database saat ini (misalnya `'mysql'` atau `'sqlite'`) ke variabel `$driver`.
- Fungsi: Variabel `$driver` diteruskan ke closure `Schema::table(...)` dan cabang kondisi di bawahnya untuk memisahkan sintaks khusus MySQL (seperti `dropForeign`, `CHECK` constraint mentah, dan `CREATE EVENT`) dari fitur standar yang juga didukung SQLite saat PHPUnit berjalan.
- Kegunaan: Menjaga migrasi tetap aman dijalankan di server MySQL lokal/produksi maupun database in-memory SQLite pada automated testing.
- Manfaat & Dampak: Tanpa pengecekan `$driver`, menjalankan `php artisan test` dengan SQLite akan langsung gagal pada perintah `SET GLOBAL event_scheduler = ON` atau `dropIndex` yang perilaku nama indeksnya berbeda antara MySQL dan SQLite.

#### Baris 17-33: Optimasi tabel `users` dengan tiga kolom virtual unik ramah soft-delete
```php
        // 1. users table: Drop redundant indexes and apply virtual column unique indexes
        Schema::table('users', function (Blueprint $table) use ($driver) {
            $table->dropUnique('users_email_unique');
            $table->dropUnique('users_no_hp_unique');
            $table->dropUnique('users_nik_unique');
            if ($driver === 'mysql') {
                $table->dropIndex('idx_role');
            }

            $table->string('active_email', 150)->nullable()->virtualAs("CASE WHEN deleted_at IS NULL THEN email ELSE NULL END")->after('email');
            $table->string('active_no_hp', 20)->nullable()->virtualAs("CASE WHEN deleted_at IS NULL THEN no_hp ELSE NULL END")->after('no_hp');
            $table->string('active_nik', 20)->nullable()->virtualAs("CASE WHEN deleted_at IS NULL THEN nik ELSE NULL END")->after('nik');

            $table->unique('active_email', 'uq_users_active_email');
            $table->unique('active_no_hp', 'uq_users_active_no_hp');
            $table->unique('active_nik', 'uq_users_active_nik');
        });
```
- Arti: Menghapus tiga unique constraint lama (`email`, `no_hp`, `nik`) serta indeks `idx_role` (khusus MySQL karena sudah tercakup oleh `idx_users_role_deleted_at`), lalu membuat tiga kolom virtual (`active_email`, `active_no_hp`, `active_nik`) yang hanya terisi ketika `deleted_at IS NULL` dan bernilai `NULL` saat data sudah di-soft-delete, kemudian memasang unique index pada ketiga kolom virtual itu.
- Fungsi: Memanfaatkan aturan SQL bahwa nilai `NULL` dalam indeks `UNIQUE` boleh muncul berkali-kali, sehingga hanya baris aktif saja yang dibatasi unik oleh database. Kolom `virtualAs` dihitung otomatis tanpa memakan ruang penyimpanan baris utama (hanya disimpan di B-Tree indeksnya).
- Kegunaan: Memungkinkan mantan penghuni yang akunnya pernah di-soft-delete mendaftar ulang memakai email, nomor HP, atau NIK yang sama tanpa membentur error duplikasi database.
- Manfaat & Dampak: Pendekatan ini menyelesaikan konflik klasik antara `UNIQUE` dan `SoftDeletes` langsung di level engine database, jauh lebih aman daripada validasi PHP semata yang rentan race condition. Catatan penting: panjang `active_no_hp` dan `active_nik` di sini masih `20`, sementara migrasi 2026-07-12 melebarkan kolom asli `no_hp` dan `nik` ke `50` (kolom virtual tetap aman untuk baris terhapus karena hasilnya `NULL`, tetapi baris aktif tetap hanya bisa menampung maksimal 20 karakter untuk kedua kolom itu).

#### Baris 35-44: Optimasi tabel `kamar` dengan kolom virtual `active_nomor_kamar`
```php
        // 2. kamar table: Drop redundant indexes and apply virtual column unique index
        Schema::table('kamar', function (Blueprint $table) use ($driver) {
            $table->dropUnique('kamar_nomor_kamar_unique');
            if ($driver === 'mysql') {
                $table->dropIndex('idx_status');
            }

            $table->string('active_nomor_kamar', 50)->nullable()->virtualAs("CASE WHEN deleted_at IS NULL THEN nomor_kamar ELSE NULL END")->after('nomor_kamar');
            $table->unique('active_nomor_kamar', 'uq_kamar_active_nomor');
        });
```
- Arti: Membuang constraint unik lama `kamar_nomor_kamar_unique` dan indeks tunggal `idx_status` (yang sudah digantikan `idx_kamar_status_deleted_at`), lalu menambah kolom virtual `active_nomor_kamar` sepanjang 50 karakter beserta indeks unik `uq_kamar_active_nomor`.
- Fungsi: Menjaga nomor kamar tetap unik di antara kamar aktif sambil mengizinkan kamar yang sudah di-soft-delete punya nomor yang sama dengan kamar baru.
- Kegunaan: Jika admin menghapus kamar `101` lalu membuat ulang unit `101` setelah renovasi, database tetap menerima nomor `101` baru sembari menjaga sejarah transaksi kamar lama.
- Manfaat & Dampak: Pembuangan `idx_status` memangkas pemeliharaan indeks ganda tiap kali status kamar berpindah antara `tersedia`, `terisi`, dan `maintenance`. Panjang 50 di `active_nomor_kamar` sudah serasi dengan pelebaran kolom di migrasi `2026_06_21_150000`.

#### Baris 46-55: Optimasi tabel `penyewa` dengan kolom virtual `active_nik`
```php
        // 3. penyewa table: Drop redundant indexes and apply virtual column unique index
        Schema::table('penyewa', function (Blueprint $table) use ($driver) {
            $table->dropUnique('penyewa_nik_unique');
            if ($driver === 'mysql') {
                $table->dropIndex('idx_penyewa_user_deleted_at');
            }

            $table->string('active_nik', 20)->nullable()->virtualAs("CASE WHEN deleted_at IS NULL THEN nik ELSE NULL END")->after('nik');
            $table->unique('active_nik', 'uq_penyewa_active_nik');
        });
```
- Arti: Menghapus unique constraint `penyewa_nik_unique` dan indeks `idx_penyewa_user_deleted_at` (di MySQL), lalu membuat kolom virtual `active_nik` (20 karakter) dengan constraint `uq_penyewa_active_nik`.
- Fungsi: Menjamin satu NIK hanya aktif sekali di tabel `penyewa` pada waktu yang sama (saat migrasi ini ditulis), sembari melepas indeks `idx_penyewa_user_deleted_at` karena saat itu `penyewa.user_id` masih punya indeks unik tunggal.
- Kegunaan: Membolehkan penyewa lama yang record-nya pernah di-soft-delete didaftarkan kembali.
- Manfaat & Dampak: Desain ini nantinya direvisi lagi pada migrasi `2026_07_20_102144_fix_penyewa_unique_constraints.php` karena kebutuhan bisnis berkembang sehingga satu user/NIK boleh memiliki lebih dari satu riwayat kontrak (misalnya status `nonaktif` lalu kontrak `aktif` baru tanpa harus di-soft-delete), sehingga `uq_penyewa_active_nik` di-drop di migrasi tersebut.

#### Baris 57-67: Optimasi tabel `reservasi` dengan kolom virtual `active_order_id`
```php
        // 4. reservasi table: Drop redundant indexes and apply virtual column unique index
        Schema::table('reservasi', function (Blueprint $table) use ($driver) {
            $table->dropUnique('reservasi_order_id_unique');
            if ($driver === 'mysql') {
                $table->dropIndex('reservasi_status_index');
                $table->dropIndex('reservasi_kamar_id_index');
            }

            $table->string('active_order_id', 100)->nullable()->virtualAs("CASE WHEN deleted_at IS NULL THEN order_id ELSE NULL END")->after('order_id');
            $table->unique('active_order_id', 'uq_reservasi_active_order_id');
        });
```
- Arti: Menghapus unique constraint `reservasi_order_id_unique`, membuang indeks tunggal `reservasi_status_index` dan `reservasi_kamar_id_index` di MySQL, lalu menambahkan kolom virtual `active_order_id` (100 karakter) dan indeks unik `uq_reservasi_active_order_id`.
- Fungsi: Mengganti mekanisme keunikan `order_id` Midtrans agar menghormati `deleted_at` sekaligus membersihkan dua indeks tunggal yang sudah tercover oleh `idx_reservasi_status_deleted_at`, `idx_reservasi_kamar_deleted_at`, dan `idx_reservasi_overlap_check`.
- Kegunaan: Menjaga konsistensi `order_id` pada reservasi aktif dan mengurangi beban update indeks saat status reservasi sering berganti dari `pending` ke `dp`, `lunas`, atau `dikonfirmasi`.
- Manfaat & Dampak: Penghapusan `reservasi_kamar_id_index` aman di MySQL karena indeks komposit `idx_reservasi_kamar_deleted_at` dan `idx_reservasi_overlap_check` masih mengawal kolom paling kiri `kamar_id` untuk foreign key-nya.

#### Baris 69-92: Penambahan lima indeks pelaporan dan chat pada tabel pendukung
```php
        // 5. guest_chat_messages table: Add composite index
        Schema::table('guest_chat_messages', function (Blueprint $table) {
            $table->index(['guest_chat_thread_id', 'id'], 'idx_guest_chat_messages_thread_id_id');
        });

        // 6. notifikasi_khusus table: Add composite index
        Schema::table('notifikasi_khusus', function (Blueprint $table) {
            $table->index(['user_id', 'created_at'], 'idx_notifikasi_khusus_user_created');
        });

        // 7. pengeluaran table: Add date index
        Schema::table('pengeluaran', function (Blueprint $table) {
            $table->index('tanggal_pengeluaran', 'idx_pengeluaran_tanggal');
        });

        // 8. pembayaran table: Add date & status index
        Schema::table('pembayaran', function (Blueprint $table) {
            $table->index(['status_midtrans', 'tanggal_bayar'], 'idx_pembayaran_tanggal_status');
        });

        // 9. whatsapp_clicks table: Add date index
        Schema::table('whatsapp_clicks', function (Blueprint $table) {
            $table->index('created_at', 'idx_whatsapp_clicks_created');
        });
```
- Arti: Memasang lima indeks sekaligus: `(guest_chat_thread_id, id)` untuk chat tamu, `(user_id, created_at)` untuk notifikasi per user, `tanggal_pengeluaran` untuk laporan biaya, `(status_midtrans, tanggal_bayar)` untuk rekap pemasukan, serta `created_at` untuk grafik klik WhatsApp harian/bulanan.
- Fungsi: Membangun B-Tree index sesuai pola filter dan sorting pada fitur chat tamu, feed notifikasi, serta dashboard analitik keuangan.
- Kegunaan: Mempercepat query `DashboardAnalyticsService` saat menarik total pemasukan, total pengeluaran, tren klik WhatsApp per rentang tanggal, serta polling pesan di widget live chat tamu.
- Manfaat & Dampak: Pada tabel `pembayaran`, menaruh `status_midtrans` sebelum `tanggal_bayar` sangat efisien untuk query rekap pemasukan sah (`WHERE status_midtrans IN ('settlement', 'capture') AND tanggal_bayar BETWEEN ...`). Tanpa kelima indeks ini, halaman laporan keuangan dan grafik bulanan harus melakukan full table scan setiap kali dibuka admin.

#### Baris 94-114: Perbaikan foreign key dan indeks pada `log_notifikasi`
```php
        // 10. log_notifikasi table: Fix foreign key RESTRICT delete and add tagihan_id index/FK
        Schema::table('log_notifikasi', function (Blueprint $table) use ($driver) {
            if ($driver === 'mysql') {
                $table->dropForeign('log_notifikasi_penyewa_id_foreign');
                $table->foreign('penyewa_id')
                      ->references('id')
                      ->on('penyewa')
                      ->onDelete('cascade')
                      ->onUpdate('cascade');
            }

            $table->unsignedInteger('tagihan_id')->nullable()->change();
            $table->index('tagihan_id', 'idx_log_notifikasi_tagihan_id');
            
            if ($driver === 'mysql') {
                $table->foreign('tagihan_id')
                      ->references('id')
                      ->on('tagihan')
                      ->onDelete('set null');
            }
        });
```
- Arti: Di MySQL, foreign key lama `log_notifikasi_penyewa_id_foreign` (yang aslinya memakai perilaku default `RESTRICT` saat delete) dilepas lalu dibuat ulang dengan `onDelete('cascade')` dan `onUpdate('cascade')`. Berikutnya kolom `tagihan_id` dipastikan bertipe `unsignedInteger` nullable, diberi indeks `idx_log_notifikasi_tagihan_id`, lalu diikat sebagai foreign key ke `tagihan.id` dengan `onDelete('set null')`.
- Fungsi: Memperbaiki integritas referensial tabel log agar tidak mengunci penghapusan permanen data penyewa, sekaligus menutup celah orphan `tagihan_id` yang sebelumnya belum punya constraint FK sama sekali.
- Kegunaan: Saat penyewa di-force-delete di panel admin atau test cleanup, log notifikasi miliknya ikut bersih otomatis; sementara bila sebuah tagihan dihapus, log notifikasi tetap tersimpan dengan `tagihan_id = NULL`.
- Manfaat & Dampak: Sebelum perbaikan ini, menghapus permanen penyewa yang pernah dikirimi notifikasi WhatsApp/email akan langsung ditolak MySQL dengan error foreign key constraint 1451. Blok `if ($driver === 'mysql')` menjaga SQLite tidak error karena SQLite tidak mendukung `DROP FOREIGN KEY` lewat `ALTER TABLE`.

#### Baris 116-119: Penyesuaian tipe kolom `payload` pada tabel `sessions`
```php
        // 11. sessions table: Modify payload to mediumText to prevent fragmentation
        Schema::table('sessions', function (Blueprint $table) {
            $table->mediumText('payload')->change();
        });
```
- Arti: Mengubah tipe kolom `sessions.payload` dari `LONGTEXT` (maksimal 4 GB) menjadi `MEDIUMTEXT` (maksimal 16 MB).
- Fungsi: Mengeksekusi `ALTER TABLE sessions MODIFY payload MEDIUMTEXT NOT NULL`.
- Kegunaan: Menyimpan data sesi login Laravel dengan ukuran kolom yang lebih realistis untuk aplikasi web, mengurangi overhead metadata penyimpanan dan risiko fragmentasi di InnoDB.
- Manfaat & Dampak: Data sesi PHP jarang sekali melampaui beberapa kilobyte, sehingga batas 16 MB sudah sangat berlebih sekaligus lebih rapi di level penyimpanan dibanding 4 GB.

#### Baris 121-138: Pemasangan 12 `CHECK` constraints khusus MySQL untuk validitas finansial dan tanggal
```php
        // 12. MySQL Specific Check Constraints & Events
        if ($driver === 'mysql') {
            DB::statement("ALTER TABLE `tagihan` ADD CONSTRAINT `chk_tagihan_nominal_pokok` CHECK (`nominal_pokok` >= 0)");
            DB::statement("ALTER TABLE `tagihan` ADD CONSTRAINT `chk_tagihan_nominal_denda` CHECK (`nominal_denda` >= 0)");
            DB::statement("ALTER TABLE `tagihan` ADD CONSTRAINT `chk_tagihan_nominal_total` CHECK (`nominal_total` >= 0)");

            DB::statement("ALTER TABLE `reservasi` ADD CONSTRAINT `chk_reservasi_total_harga` CHECK (`total_harga` >= 0)");
            DB::statement("ALTER TABLE `reservasi` ADD CONSTRAINT `chk_reservasi_nominal_dp` CHECK (`nominal_dp` >= 0)");
            DB::statement("ALTER TABLE `reservasi` ADD CONSTRAINT `chk_reservasi_nominal_sisa` CHECK (`nominal_sisa` >= 0)");
            DB::statement("ALTER TABLE `reservasi` ADD CONSTRAINT `chk_reservasi_tanggal_logic` CHECK (`tanggal_selesai` >= `tanggal_mulai`)");

            DB::statement("ALTER TABLE `pembayaran` ADD CONSTRAINT `chk_pembayaran_nominal` CHECK (`nominal` >= 0)");
            DB::statement("ALTER TABLE `pengeluaran` ADD CONSTRAINT `chk_pengeluaran_nominal` CHECK (`nominal` >= 0)");

            DB::statement("ALTER TABLE `penyewa` ADD CONSTRAINT `chk_penyewa_harga_sewa` CHECK (`harga_sewa` >= 0)");
            DB::statement("ALTER TABLE `penyewa` ADD CONSTRAINT `chk_penyewa_deposit` CHECK (`deposit` >= 0)");
            DB::statement("ALTER TABLE `penyewa` ADD CONSTRAINT `chk_penyewa_tanggal_logic` CHECK (`tanggal_keluar_seharusnya` IS NULL OR `tanggal_keluar_seharusnya` >= `tanggal_masuk`)");
```
- Arti: Khusus pada driver MySQL, blok ini mengeksekusi 12 pernyataan `ALTER TABLE ... ADD CONSTRAINT ... CHECK (...)` untuk melarang angka negatif pada seluruh kolom uang (`nominal_pokok`, `nominal_denda`, `nominal_total`, `total_harga`, `nominal_dp`, `nominal_sisa`, `nominal` pembayaran & pengeluaran, `harga_sewa`, `deposit`) serta memastikan tanggal selesai/keluar tidak lebih awal dari tanggal mulai/masuk.
- Fungsi: Menegakkan aturan integritas domain langsung di engine MySQL 8+ (atau MariaDB 10.2.1+), sehingga setiap `INSERT` atau `UPDATE` yang melanggar otomatis ditolak database bahkan jika validasi di controller terlewati.
- Kegunaan: Menjadi benteng pertahanan terakhir data finansial dan jadwal sewa Asri Boarding House dari bug kalkulasi diskon, bug denda, maupun input API yang keliru.
- Manfaat & Dampak: Sangat efektif mencegah nilai uang minus atau kontrak bertanggal mundur masuk ke pembukuan. Namun, jika sebelum migrasi dijalankan sudah ada satu baris data lama yang melanggar aturan ini (misalnya `tanggal_selesai < tanggal_mulai`), perintah `ALTER TABLE` akan gagal total sampai data kotor tersebut diperbaiki.

#### Baris 139-162: Aktivasi MySQL Event Scheduler dan dua event pembersih berkala
```php
            // Event Scheduler setup
            DB::statement("SET GLOBAL event_scheduler = ON");

            DB::unprepared("
                CREATE EVENT IF NOT EXISTS `ev_purge_expired_sessions`
                ON SCHEDULE EVERY 1 DAY
                STARTS CURRENT_TIMESTAMP
                DO
                BEGIN
                  DELETE FROM `sessions` WHERE `last_activity` < UNIX_TIMESTAMP(DATE_SUB(NOW(), INTERVAL 7 DAY));
                END
            ");

            DB::unprepared("
                CREATE EVENT IF NOT EXISTS `ev_purge_old_notification_logs`
                ON SCHEDULE EVERY 1 DAY
                STARTS CURRENT_TIMESTAMP
                DO
                BEGIN
                  DELETE FROM `log_notifikasi` WHERE `created_at` < DATE_SUB(NOW(), INTERVAL 90 DAY);
                END
            ");
        }
    }
```
- Arti: Mengaktifkan `event_scheduler` secara global di server MySQL, lalu menciptakan dua tugas terjadwal harian: `ev_purge_expired_sessions` untuk menghapus baris `sessions` yang sudah tidak aktif lebih dari 7 hari, dan `ev_purge_old_notification_logs` untuk menyapu `log_notifikasi` yang berumur di atas 90 hari.
- Fungsi: Menggunakan `DB::unprepared()` karena definisi `CREATE EVENT ... BEGIN ... END` tidak bisa dijalankan lewat prepared statement PDO biasa. Kedua event akan berjalan otomatis setiap 24 jam di background MySQL tanpa bergantung pada cron Laravel.
- Kegunaan: Menjaga ukuran tabel `sessions` dan `log_notifikasi` tidak membengkak tak terkendali selama aplikasi berjalan berbulan-bulan.
- Manfaat & Dampak: Baris 140 (`SET GLOBAL event_scheduler = ON`) membutuhkan hak istimewa `SUPER` atau `SYSTEM_VARIABLES_ADMIN` di MySQL. Di lingkungan XAMPP lokal (user `root`) perintah ini langsung sukses, tetapi di shared hosting atau managed database cloud (RDS, PlanetScale, cPanel), baris ini sering ditolak dengan `Access denied` sehingga perlu penyesuaian privilege atau pemindahan logika cleanup ke Laravel Scheduler.

#### Baris 164-193: Method `down()` bagian awal (rollback `CHECK` constraints dan MySQL events)
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        $driver = DB::getDriverName();

        // 12. Drop CHECK Constraints & Events in MySQL
        if ($driver === 'mysql') {
            try {
                DB::statement("ALTER TABLE `tagihan` DROP CONSTRAINT `chk_tagihan_nominal_pokok`, DROP CONSTRAINT `chk_tagihan_nominal_denda`, DROP CONSTRAINT `chk_tagihan_nominal_total`");
            } catch (\Exception $e) {}
            try {
                DB::statement("ALTER TABLE `reservasi` DROP CONSTRAINT `chk_reservasi_total_harga`, DROP CONSTRAINT `chk_reservasi_nominal_dp`, DROP CONSTRAINT `chk_reservasi_nominal_sisa`, DROP CONSTRAINT `chk_reservasi_tanggal_logic`");
            } catch (\Exception $e) {}
            try {
                DB::statement("ALTER TABLE `pembayaran` DROP CONSTRAINT `chk_pembayaran_nominal`");
            } catch (\Exception $e) {}
            try {
                DB::statement("ALTER TABLE `pengeluaran` DROP CONSTRAINT `chk_pengeluaran_nominal`");
            } catch (\Exception $e) {}
            try {
                DB::statement("ALTER TABLE `penyewa` DROP CONSTRAINT `chk_penyewa_harga_sewa`, DROP CONSTRAINT `chk_penyewa_deposit`, DROP CONSTRAINT `chk_penyewa_tanggal_logic`");
            } catch (\Exception $e) {}

            try {
                DB::statement("DROP EVENT IF EXISTS `ev_purge_expired_sessions`");
                DB::statement("DROP EVENT IF EXISTS `ev_purge_old_notification_logs`");
            } catch (\Exception $e) {}
        }
```
- Arti: Membalikkan bagian 12 dengan menghapus seluruh 12 CHECK constraints pada lima tabel dan menghapus kedua MySQL scheduled events, dengan masing-masing pernyataan dibungkus `try { ... } catch (\Exception $e) {}`.
- Fungsi: Membersihkan aturan validasi database dan background job MySQL saat rollback, sambil mengabaikan error jika salah satu constraint sudah lebih dulu hilang.
- Kegunaan: Membuat rollback migrasi besar ini tetap tangguh dan tidak berhenti di tengah jalan jika kondisi database hanya separuh termigrasi.
- Manfaat & Dampak: Pengelompokan beberapa `DROP CONSTRAINT` dalam satu `ALTER TABLE` mengurangi jumlah table rebuild, namun karena MySQL 8 memakai sintaks `DROP CHECK` atau `DROP CONSTRAINT` (tergantung versi MariaDB vs MySQL), pembungkusan `try-catch` membuat rollback tidak macet. Kelemahannya, menangkap `\Exception` kosong juga menyembunyikan pesan error apabila penghapusan gagal diam-diam.

#### Baris 195-243: Method `down()` membalikkan `sessions`, `log_notifikasi`, `whatsapp_clicks`, `pembayaran`, dan `pengeluaran`
```php
        // Rest of downs
        try {
            Schema::table('sessions', function (Blueprint $table) {
                $table->longText('payload')->change();
            });
        } catch (\Exception $e) {}

        try {
            Schema::table('log_notifikasi', function (Blueprint $table) use ($driver) {
                if ($driver === 'mysql') {
                    try {
                        $table->dropForeign('log_notifikasi_tagihan_id_foreign');
                    } catch (\Exception $ex) {}
                }
                try {
                    $table->dropIndex('idx_log_notifikasi_tagihan_id');
                } catch (\Exception $ex) {}
                
                if ($driver === 'mysql') {
                    try {
                        $table->dropForeign('log_notifikasi_penyewa_id_foreign');
                    } catch (\Exception $ex) {}
                    try {
                        $table->foreign('penyewa_id')
                              ->references('id')
                              ->on('penyewa')
                              ->onUpdate('cascade');
                    } catch (\Exception $ex) {}
                }
            });
        } catch (\Exception $e) {}

        try {
            Schema::table('whatsapp_clicks', function (Blueprint $table) {
                $table->dropIndex('idx_whatsapp_clicks_created');
            });
        } catch (\Exception $e) {}

        try {
            Schema::table('pembayaran', function (Blueprint $table) {
                $table->dropIndex('idx_pembayaran_tanggal_status');
            });
        } catch (\Exception $e) {}

        try {
            Schema::table('pengeluaran', function (Blueprint $table) {
                $table->dropIndex('idx_pengeluaran_tanggal');
            });
        } catch (\Exception $e) {}
```
- Arti: Mengembalikan `sessions.payload` ke `longText`, mencabut foreign key `tagihan_id` dan indeksnya di `log_notifikasi`, mengembalikan foreign key `penyewa_id` ke bentuk awal (`onUpdate('cascade')` tanpa `onDelete('cascade')`), lalu menghapus indeks pada `whatsapp_clicks`, `pembayaran`, dan `pengeluaran`.
- Fungsi: Menjalankan langkah balik secara berurutan (mencabut FK dulu baru mencabut indeks `tagihan_id` agar MySQL tidak menolak), seluruhnya dengan pelindung `try-catch` bertingkat.
- Kegunaan: Memulihkan bagian 7 sampai 11 ke keadaan sebelum optimasi.
- Manfaat & Dampak: Di dalam satu closure `Schema::table('log_notifikasi', ...)`, penting diketahui bahwa Blueprint sebenarnya menampung perintah lalu mengeksekusinya di akhir closure, sehingga `try-catch` bagian dalam tidak menangkap error eksekusi SQL secara individual, melainkan `try-catch` terluar yang menangkap jika ada kegagalan eksekusi SQL.

#### Baris 245-271: Method `down()` membalikkan indeks `notifikasi_khusus` dan `guest_chat_messages`
```php
        try {
            Schema::table('notifikasi_khusus', function (Blueprint $table) use ($driver) {
                if ($driver === 'mysql') {
                    try {
                        // Re-create the dropped foreign key index to prevent Needed in a Foreign Key Constraint error
                        $table->index('user_id', 'notifikasi_khusus_user_id_foreign');
                    } catch (\Exception $ex) {}
                }
                try {
                    $table->dropIndex('idx_notifikasi_khusus_user_created');
                } catch (\Exception $ex) {}
            });
        } catch (\Exception $e) {}

        try {
            Schema::table('guest_chat_messages', function (Blueprint $table) use ($driver) {
                if ($driver === 'mysql') {
                    try {
                        // Re-create foreign key index
                        $table->index('guest_chat_thread_id', 'guest_chat_messages_guest_chat_thread_id_foreign');
                    } catch (\Exception $ex) {}
                }
                try {
                    $table->dropIndex('idx_guest_chat_messages_thread_id_id');
                } catch (\Exception $ex) {}
            });
        } catch (\Exception $e) {}
```
- Arti: Sebelum menghapus indeks komposit `idx_notifikasi_khusus_user_created` dan `idx_guest_chat_messages_thread_id_id`, kode terlebih dahulu memastikan indeks tunggal bagi kolom foreign key (`user_id` dan `guest_chat_thread_id`) ada di MySQL.
- Fungsi: Mencegah error InnoDB 1553 (`Needed in a Foreign Key Constraint`) ketika rollback mencabut indeks komposit yang kolom paling kirinya merupakan kolom foreign key.
- Kegunaan: Menjaga proses rollback untuk bagian 5 dan 6 berhasil meskipun sebelumnya indeks FK otomatis pernah terhapus atau digantikan.
- Manfaat & Dampak: Komentar eksplisit di baris 249 dan 263 menjelaskan alasan teknis kehati-hatian ini. Bila indeks tunggal aslinya ternyata masih ada, perintah `ADD INDEX` di MySQL bisa melempar `Duplicate key name`, dan karena berada dalam satu `Schema::table`, blok `try-catch` luar yang menelan error tersebut bisa membuat `dropIndex` ikut batal tereksekusi.

#### Baris 273-331: Method `down()` membalikkan kolom virtual dan indeks pada `reservasi`, `penyewa`, dan `kamar`
```php
        try {
            Schema::table('reservasi', function (Blueprint $table) use ($driver) {
                try {
                    $table->dropUnique('uq_reservasi_active_order_id');
                } catch (\Exception $ex) {}
                try {
                    $table->dropColumn('active_order_id');
                } catch (\Exception $ex) {}
                try {
                    $table->unique('order_id', 'reservasi_order_id_unique');
                } catch (\Exception $ex) {}
                if ($driver === 'mysql') {
                    try {
                        $table->index('status', 'reservasi_status_index');
                    } catch (\Exception $ex) {}
                    try {
                        $table->index('kamar_id', 'reservasi_kamar_id_index');
                    } catch (\Exception $ex) {}
                }
            });
        } catch (\Exception $e) {}

        try {
            Schema::table('penyewa', function (Blueprint $table) use ($driver) {
                try {
                    $table->dropUnique('uq_penyewa_active_nik');
                } catch (\Exception $ex) {}
                try {
                    $table->dropColumn('active_nik');
                } catch (\Exception $ex) {}
                try {
                    $table->unique('nik', 'penyewa_nik_unique');
                } catch (\Exception $ex) {}
                if ($driver === 'mysql') {
                    try {
                        $table->index(['user_id', 'deleted_at'], 'idx_penyewa_user_deleted_at');
                    } catch (\Exception $ex) {}
                }
            });
        } catch (\Exception $e) {}

        try {
            Schema::table('kamar', function (Blueprint $table) use ($driver) {
                try {
                    $table->dropUnique('uq_kamar_active_nomor');
                } catch (\Exception $ex) {}
                try {
                    $table->dropColumn('active_nomor_kamar');
                } catch (\Exception $ex) {}
                try {
                    $table->unique('nomor_kamar', 'kamar_nomor_kamar_unique');
                } catch (\Exception $ex) {}
                if ($driver === 'mysql') {
                    try {
                        $table->index('status', 'idx_status');
                    } catch (\Exception $ex) {}
                }
            });
        } catch (\Exception $e) {}
```
- Arti: Secara berturut-turut untuk tabel `reservasi`, `penyewa`, dan `kamar`, kode menghapus unique index virtual, menghapus kolom virtualnya, memasang ulang unique constraint asli (`order_id`, `nik`, `nomor_kamar`), serta menghidupkan kembali indeks lama yang sempat dibuang di MySQL (`reservasi_status_index`, `reservasi_kamar_id_index`, `idx_penyewa_user_deleted_at`, `idx_status`).
- Fungsi: Memulihkan struktur indeks dan kolom ketiga tabel transaksi/master tersebut ke kondisi sebelum optimasi.
- Kegunaan: Memberi jalan kembali jika virtual column di MySQL/SQLite menimbulkan kendala operasional.
- Manfaat & Dampak: Pemasangan kembali constraint unik biasa (`order_id`, `nik`, `nomor_kamar`) bisa gagal apabila selama sistem berjalan sudah telanjur ada baris aktif dan baris terhapus yang memakai nilai kembar.

#### Baris 333-365: Method `down()` membalikkan kolom virtual dan indeks pada tabel `users`
```php
        try {
            Schema::table('users', function (Blueprint $table) use ($driver) {
                try {
                    $table->dropUnique('uq_users_active_email');
                } catch (\Exception $ex) {}
                try {
                    $table->dropUnique('uq_users_active_no_hp');
                } catch (\Exception $ex) {}
                try {
                    $table->dropUnique('uq_users_active_nik');
                } catch (\Exception $ex) {}
                try {
                    $table->dropColumn(['active_email', 'active_no_hp', 'active_nik']);
                } catch (\Exception $ex) {}

                try {
                    $table->unique('email', 'users_email_unique');
                } catch (\Exception $ex) {}
                try {
                    $table->unique('no_hp', 'users_no_hp_unique');
                } catch (\Exception $ex) {}
                try {
                    $table->unique('nik', 'users_nik_unique');
                } catch (\Exception $ex) {}
                if ($driver === 'mysql') {
                    try {
                        $table->index('role', 'idx_role');
                    } catch (\Exception $ex) {}
                }
            });
        } catch (\Exception $e) {}
    }
};
```
- Arti: Mencabut tiga unique index virtual pada `users`, menghapus ketiga kolom virtual (`active_email`, `active_no_hp`, `active_nik`), lalu memasang ulang constraint unik asli (`users_email_unique`, `users_no_hp_unique`, `users_nik_unique`) dan indeks `idx_role` di MySQL.
- Fungsi: Menyelesaikan seluruh urutan rollback di file migrasi optimasi.
- Kegunaan: Mengembalikan tabel `users` ke skema persis setelah migrasi `2026_07_11_134300_add_profile_fields_to_users_table.php`.
- Manfaat & Dampak: Sama seperti tiga tabel sebelumnya, `try-catch` membuat rollback tidak menghentikan seluruh batch walaupun ada satu indeks yang sudah terubah, tapi perlu diingat bahwa perintah-perintah di dalam satu closure `Schema::table` dikompilasi dan dieksekusi sekaligus saat closure selesai.

**Catatan Baris Kritis**
- Baris 26-28, 42, 53, 65: Virtual generated columns (`virtualAs`) membutuhkan MySQL 5.7+ / MariaDB 10.2+ atau SQLite 3.31+. Selain itu, panjang `active_no_hp` (20) dan `active_nik` (20) perlu diperhatikan saat berinteraksi dengan migrasi `2026_07_12_170000` yang mengubah `no_hp` dan `nik` asli ke `VARCHAR(50)`.
- Baris 123-137: Seluruh 12 `CHECK` constraint memproteksi integritas finansial dan logika tanggal di level database; migrasi akan gagal jika ada data produksi lama yang bernilai negatif atau bertanggal terbalik.
- Baris 140-160: `SET GLOBAL event_scheduler = ON` dan `CREATE EVENT` memerlukan privilege admin database (`SUPER` / `EVENT`). Di lingkungan managed cloud atau shared hosting yang membatasi `SET GLOBAL`, baris ini akan melempar error akses.
- Baris 196-363: Pola `try-catch` di dalam closure `Schema::table` sebenarnya tidak menangkap error eksekusi SQL per pernyataan karena Laravel mengeksekusi kumpulan operasi `Blueprint` setelah closure selesai; hanya `try-catch` di luar `Schema::table` yang menangkap error SQL dan menelannya tanpa log.

---
## `database/migrations/2026_07_12_130000_add_composite_index_to_keluhan_table.php` (28 baris)

**Konteks File**
Migrasi ini memasang indeks komposit dua kolom pada tabel `keluhan` untuk mempercepat filter laporan gangguan atau perbaikan fasilitas berdasarkan penyewa dan status penanganannya. Indeks ini mendukung model `App\Models\Keluhan` saat menampilkan daftar keluhan aktif di portal penyewa maupun badge pending di dashboard admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor standar dan kelas migrasi anonim
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Memuat kelas `Migration`, `Blueprint`, dan `Schema` dari Laravel lalu mengembalikan kelas migrasi tanpa nama.
- Fungsi: Menyiapkan antarmuka Schema Builder untuk modifikasi tabel `keluhan`.
- Kegunaan: Kerangka dasar migrasi penambahan indeks keluhan.
- Manfaat & Dampak: Konsisten dengan pola migrasi Laravel 12 di seluruh proyek.

#### Baris 9-17: Method `up()` menambah indeks komposit `(penyewa_id, status)`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('keluhan', function (Blueprint $table) {
            $table->index(['penyewa_id', 'status'], 'idx_keluhan_penyewa_status');
        });
    }
```
- Arti: Membuat indeks komposit bernama `idx_keluhan_penyewa_status` pada kolom `penyewa_id` diikuti `status` di tabel `keluhan`.
- Fungsi: Mengeksekusi `ALTER TABLE keluhan ADD INDEX idx_keluhan_penyewa_status (penyewa_id, status)`.
- Kegunaan: Mempercepat query seperti mengambil daftar keluhan berstatus `pending` atau `diproses` milik penyewa yang sedang login, serta menghitung jumlah keluhan terbuka per penghuni.
- Manfaat & Dampak: Penamaan eksplisit memudahkan pemeliharaan dan analisis query lewat `EXPLAIN`. Karena `penyewa_id` berada di posisi leftmost, indeks ini juga mempercepat pencarian semua keluhan milik satu penyewa tanpa filter status.

#### Baris 19-28: Method `down()` mencabut indeks komposit
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('keluhan', function (Blueprint $table) {
            $table->dropIndex('idx_keluhan_penyewa_status');
        });
    }
};
```
- Arti: Menghapus indeks `idx_keluhan_penyewa_status` dari tabel `keluhan` saat migrasi dibatalkan.
- Fungsi: Menjalankan `ALTER TABLE keluhan DROP INDEX idx_keluhan_penyewa_status`.
- Kegunaan: Mengembalikan daftar indeks tabel `keluhan` ke keadaan semula ketika rollback dilakukan.
- Manfaat & Dampak: Aman dijalankan karena foreign key `penyewa_id` masih memiliki indeks bawaannya sendiri dari migrasi penciptaan tabel `keluhan`.

**Catatan Baris Kritis**
- File ini hanya menambah dan mencabut satu indeks komposit tanpa menyentuh struktur data atau jalur keamanan; tidak ada baris sensitif yang berisiko terhadap data maupun akses.

---

## `database/migrations/2026_07_12_170000_increase_unique_fields_length_for_soft_deletes.php` (38 baris)

**Konteks File**
Migrasi ini memperlebar batas panjang kolom `no_hp` dan `nik` pada tabel `users`, serta kolom `nik` pada tabel `penyewa`, dari 20 karakter menjadi 50 karakter. Perubahan ini berkaitan langsung dengan mekanisme soft delete pada `App\Models\User` (yang menempelkan sufiks `_deleted_<timestamp>` pada `email`, `no_hp`, dan `nik` saat user dihapus) dan proses pembersihan sufiks di `TransisiPenyewaService`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor standar dan pembukaan kelas migrasi
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Mengimpor `Migration`, `Blueprint`, dan `Schema` untuk memodifikasi definisi kolom pada dua tabel.
- Fungsi: Menyiapkan Schema Builder Laravel.
- Kegunaan: Kerangka dasar migrasi pelebaran kolom unik.
- Manfaat & Dampak: Mengikuti gaya kelas anonim bawaan Laravel.

#### Baris 9-22: Method `up()` melebarkan `users.no_hp`, `users.nik`, dan `penyewa.nik` ke 50 karakter
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('no_hp', 50)->nullable()->change();
            $table->string('nik', 50)->nullable()->change();
        });

        Schema::table('penyewa', function (Blueprint $table) {
            $table->string('nik', 50)->change();
        });
    }
```
- Arti: Mengubah tipe kolom `users.no_hp` dan `users.nik` menjadi `VARCHAR(50) NULL`, serta `penyewa.nik` menjadi `VARCHAR(50) NOT NULL`.
- Fungsi: Menjalankan `ALTER TABLE ... MODIFY ...` tanpa menghilangkan data lama maupun kolom virtual yang mengacu padanya.
- Kegunaan: Menyediakan ruang karakter memadai ketika aplikasi memodifikasi nilai `no_hp` dan `nik` dengan sufiks penanda penghapusan (seperti `_deleted_` ditambah stempel waktu) saat soft delete berjalan.
- Manfaat & Dampak: Nomor HP Indonesia sepanjang 12-14 digit dan NIK 16 digit bakal langsung melebihi batas lama 20 karakter begitu ditempeli sufiks `_deleted_` + timestamp. Tanpa migrasi ini, proses soft delete akun penyewa berpotensi memicu error `Data too long for column`.

#### Baris 24-38: Method `down()` mengembalikan panjang kolom ke 20 karakter
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('no_hp', 20)->nullable()->change();
            $table->string('nik', 20)->nullable()->change();
        });

        Schema::table('penyewa', function (Blueprint $table) {
            $table->string('nik', 20)->change();
        });
    }
};
```
- Arti: Mengubah kembali panjang `users.no_hp`, `users.nik`, dan `penyewa.nik` menjadi `VARCHAR(20)` dengan mempertahankan status `nullable()` masing-masing.
- Fungsi: Menjalankan `ALTER TABLE ... MODIFY ... VARCHAR(20)` saat rollback migrasi.
- Kegunaan: Memulihkan spesifikasi panjang kolom sesuai definisi migrasi sebelumnya.
- Manfaat & Dampak: Jika di database sudah ada baris soft-deleted yang panjang `no_hp` atau `nik`-nya lebih dari 20 karakter, rollback ini akan ditolak oleh MySQL strict mode agar data tidak terpotong.

**Catatan Baris Kritis**
- Baris 15-16 dan 20: Kolom virtual `active_no_hp` dan `active_nik` dari migrasi `2026_07_11_160000` masih berukuran 20 karakter. Karena baris soft-deleted membuat kolom virtual bernilai `NULL`, sufiks `_deleted_` pada baris terhapus tidak bentrok dengan batas 20 karakter di kolom virtual; namun jika ada baris aktif yang suatu saat mengisi `no_hp` atau `nik` lebih dari 20 karakter, MySQL tetap akan menolak saat menghitung kolom virtualnya.

---

## `database/migrations/2026_07_13_080000_rename_pertanyaaan_to_pertanyaan_in_faqs_table.php` (28 baris)

**Konteks File**
Migrasi ini memperbaiki salah ketik (typo) nama kolom `pertanyaaan` (kelebihan satu huruf `a`) yang sempat terbentuk pada migrasi awal `2026_06_07_182742_create_faqs_table.php` menjadi `pertanyaan`. Perbaikan ini menyelaraskan skema tabel `faqs` dengan model `App\Models\Faq`, halaman FAQ publik, panel admin FAQ, serta `FaqSeeder`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor standar dan deklarasi kelas migrasi
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Mengimpor `Migration`, `Blueprint`, dan `Schema` untuk mengubah nama kolom tabel `faqs`.
- Fungsi: Menyiapkan antarmuka Schema Builder Laravel.
- Kegunaan: Pembuka file migrasi perbaikan nama kolom FAQ.
- Manfaat & Dampak: Menjaga keseragaman struktur migrasi anonim.

#### Baris 9-17: Method `up()` mengganti nama kolom `pertanyaaan` menjadi `pertanyaan`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('faqs', function (Blueprint $table) {
            $table->renameColumn('pertanyaaan', 'pertanyaan');
        });
    }
```
- Arti: Mengganti nama kolom `pertanyaaan` di tabel `faqs` menjadi `pertanyaan` tanpa mengubah tipe (`TEXT`) maupun isi datanya.
- Fungsi: Mengeksekusi `ALTER TABLE faqs RENAME COLUMN pertanyaaan TO pertanyaan` (atau sintaks `CHANGE` pada MySQL lama).
- Kegunaan: Memungkinkan `FaqSeeder`, validasi form admin, dan view Blade mengakses `$faq->pertanyaan` dengan ejaan Bahasa Indonesia yang benar.
- Manfaat & Dampak: Menjalankan perbaikan typo lewat migrasi terpisah (alih-alih mengedit file migrasi lama) adalah kebiasaan sehat agar lingkungan staging/produksi yang sudah telanjur menjalankan migrasi awal tetap bisa disinkronkan lewat `php artisan migrate`. Tanpa migrasi ini, `FaqSeeder` akan gagal dengan error `Unknown column 'pertanyaan' in 'field list'`.

#### Baris 19-28: Method `down()` mengembalikan nama kolom ke `pertanyaaan`
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('faqs', function (Blueprint $table) {
            $table->renameColumn('pertanyaan', 'pertanyaaan');
        });
    }
};
```
- Arti: Membalikkan nama kolom `pertanyaan` kembali menjadi `pertanyaaan` apabila migrasi di-rollback.
- Fungsi: Mengeksekusi perintah rename kolom arah kebalikan di database.
- Kegunaan: Menjaga reversibilitas riwayat migrasi Laravel secara utuh.
- Manfaat & Dampak: Memastikan `php artisan migrate:rollback` berjalan tanpa hambatan.

**Catatan Baris Kritis**
- Baris 15: Setiap query atau seeder (termasuk `FaqSeeder`) yang menulis ke kolom `pertanyaan` bergantung penuh pada eksekusi migrasi ini; jangan pernah me-rollback file ini pada lingkungan aktif karena halaman FAQ langsung rusak.

---

## `database/migrations/2026_07_20_102144_fix_penyewa_unique_constraints.php` (146 baris)

**Konteks File**
Migrasi ini mengubah aturan kardinalitas tabel `penyewa` dari relasi 1-ke-1 ketat (satu akun user dan satu NIK hanya boleh punya satu baris kontrak seumur hidup) menjadi relasi 1-ke-banyak yang memungkinkan riwayat kontrak ganda. Di lapangan, satu penghuni yang kontraknya sudah `nonaktif` lalu kembali menyewa kamar di masa depan (atau diperpanjang sebagai kontrak baru lewat `TransisiPenyewaService`) membutuhkan baris `penyewa` baru tanpa menghapus rekam jejak kontrak lama.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Impor, deklarasi kelas, dan pengambilan metadata koneksi database
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;
use Illuminate\Support\Facades\DB;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        $dbName = DB::connection()->getDatabaseName();
        $driver = Schema::getConnection()->getDriverName();
```
- Arti: Mengimpor `DB` selain kelas migrasi standar, lalu mengambil nama skema database aktif ke `$dbName` dan jenis driver (`mysql` / `sqlite`) ke `$driver`.
- Fungsi: `$dbName` dipakai untuk menyaring tabel sistem `INFORMATION_SCHEMA.KEY_COLUMN_USAGE` agar hanya memeriksa constraint di database aplikasi ini, sedangkan `$driver` memisahkan jalur penanganan MySQL dan SQLite.
- Kegunaan: Menyiapkan operasi introspeksi constraint foreign key secara defensif sebelum melepas indeks unik `penyewa_user_id_unique`.
- Manfaat & Dampak: Tanpa menyaring `CONSTRAINT_SCHEMA = '$dbName'`, query ke `INFORMATION_SCHEMA` pada server MySQL yang memiliki banyak database (misalnya lokal + staging di satu instance) bisa keliru mendeteksi constraint milik database lain.

#### Baris 18-26: Langkah 1 `up()` melepas foreign key `penyewa_user_id_foreign` di MySQL
```php
        // 1. Drop foreign key if it exists (MySQL only)
        if ($driver === 'mysql') {
            $foreigns = DB::select("SELECT CONSTRAINT_NAME FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE WHERE TABLE_NAME = 'penyewa' AND CONSTRAINT_SCHEMA = '$dbName' AND CONSTRAINT_NAME = 'penyewa_user_id_foreign'");
            if (!empty($foreigns)) {
                Schema::table('penyewa', function (Blueprint $table) {
                    $table->dropForeign('penyewa_user_id_foreign');
                });
            }
        }
```
- Arti: Khusus di MySQL, blok ini mengecek apakah constraint foreign key `penyewa_user_id_foreign` terdaftar pada tabel `penyewa`, lalu melepasnya lebih dulu jika ada.
- Fungsi: Menjalankan query ke `INFORMATION_SCHEMA.KEY_COLUMN_USAGE` lalu mengeksekusi `ALTER TABLE penyewa DROP FOREIGN KEY penyewa_user_id_foreign`.
- Kegunaan: Di MySQL InnoDB, unique index `penyewa_user_id_unique` ikut dipakai sebagai penopang foreign key `user_id` (apalagi indeks komposit `idx_penyewa_user_deleted_at` sudah sempat dihapus pada migrasi 2026-07-11), sehingga foreign key harus dilepas sementara agar indeks unik bisa dicabut.
- Manfaat & Dampak: Jika langkah ini dilewati dan langsung memanggil `dropUnique('penyewa_user_id_unique')`, MySQL akan melempar error 1553 (`Cannot drop index: needed in a foreign key constraint`).

#### Baris 28-40: Langkah 2 `up()` menghapus constraint unik `user_id` dan `active_nik`
```php
        // 2. Drop unique constraints if they exist
        Schema::table('penyewa', function (Blueprint $table) {
            $indexes = Schema::getIndexes('penyewa');
            $indexNames = array_column($indexes, 'name');

            if (in_array('penyewa_user_id_unique', $indexNames)) {
                $table->dropUnique('penyewa_user_id_unique');
            }

            if (in_array('uq_penyewa_active_nik', $indexNames)) {
                $table->dropUnique('uq_penyewa_active_nik');
            }
        });
```
- Arti: Membaca semua indeks yang sedang terpasang di tabel `penyewa`, mengumpulkan namanya ke array `$indexNames`, lalu menghapus `penyewa_user_id_unique` dan `uq_penyewa_active_nik` jika ditemukan.
- Fungsi: Mengeksekusi `DROP INDEX` bersyarat lewat `Schema::getIndexes()` untuk melepas pembatasan unik satu-user-satu-baris dan satu-NIK-satu-baris.
- Kegunaan: Membuka kemampuan tabel `penyewa` menyimpan lebih dari satu catatan kontrak untuk `user_id` atau `nik` yang sama (misalnya kontrak lama berstatus `nonaktif` dan kontrak baru berstatus `aktif`).
- Manfaat & Dampak: Pengecekan dengan `in_array` membuat migrasi tetap idempoten jika salah satu unique index sudah tidak ada. Validasi agar tidak ada dua kontrak berstatus `aktif` bersamaan untuk user yang sama kini sepenuhnya dijaga oleh layer aplikasi/service.

#### Baris 42-62: Langkah 3 `up()` memasang indeks biasa pada `user_id` dan `nik`
```php
        // 3. Add normal indexes if they do not exist
        Schema::table('penyewa', function (Blueprint $table) {
            $indexes = Schema::getIndexes('penyewa');
            $user_id_indexed = false;
            $nik_indexed = false;
            foreach ($indexes as $index) {
                if ($index['columns'] === ['user_id']) {
                    $user_id_indexed = true;
                }
                if ($index['columns'] === ['nik']) {
                    $nik_indexed = true;
                }
            }

            if (!$user_id_indexed) {
                $table->index('user_id');
            }
            if (!$nik_indexed) {
                $table->index('nik');
            }
        });
```
- Arti: Menginspeksi ulang metadata indeks tabel `penyewa` berdasarkan susunan kolom (`$index['columns']`) untuk memeriksa apakah sudah ada indeks tunggal tepat pada `['user_id']` dan `['nik']`, lalu menambahkan indeks non-unik jika belum ada.
- Fungsi: Menciptakan B-Tree index biasa (`penyewa_user_id_index` dan `penyewa_nik_index`) pengganti indeks unik yang barusan dihapus.
- Kegunaan: Mempertahankan kecepatan lookup pencarian riwayat penyewa berdasarkan `user_id` maupun `nik`, sekaligus menyediakan indeks pendukung yang wajib ada sebelum foreign key `user_id` dipasang kembali pada langkah 4.
- Manfaat & Dampak: Memeriksa berdasar `$index['columns']` jauh lebih cermat daripada menebak nama indeks saja, karena nama indeks bisa berbeda antara MySQL dan SQLite.

#### Baris 64-82: Langkah 4 `up()` memasang ulang foreign key `user_id` lintas driver
```php
        // 4. Re-create foreign key if it does not exist (MySQL only)
        if ($driver === 'mysql') {
            $foreignsAfter = DB::select("SELECT CONSTRAINT_NAME FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE WHERE TABLE_NAME = 'penyewa' AND CONSTRAINT_SCHEMA = '$dbName' AND CONSTRAINT_NAME = 'penyewa_user_id_foreign'");
            if (empty($foreignsAfter)) {
                Schema::table('penyewa', function (Blueprint $table) {
                    $table->foreign('user_id')->references('id')->on('users')->onDelete('restrict');
                });
            }
        } else {
            // For SQLite, re-create foreign key simply
            Schema::table('penyewa', function (Blueprint $table) {
                try {
                    $table->foreign('user_id')->references('id')->on('users')->onDelete('restrict');
                } catch (\Exception $e) {
                    // SQLite handles it gracefully
                }
            });
        }
    }
```
- Arti: Di MySQL, kode mengecek lagi `INFORMATION_SCHEMA` dan memasang ulang foreign key `penyewa.user_id -> users.id` dengan `onDelete('restrict')` bila belum ada. Pada driver lain (SQLite), ia memanggil deklarasi foreign key yang sama di dalam blok `try-catch`.
- Fungsi: Mengembalikan perlindungan integritas referensial antara `penyewa` dan `users` setelah indeks uniknya berganti menjadi indeks biasa.
- Kegunaan: Menjamin tidak ada record penyewa yang menunjuk ke `user_id` fiktif dan mencegah penghapusan permanen user yang masih memiliki riwayat kontrak.
- Manfaat & Dampak: Jika blok langkah 4 ini lupa ditulis, `penyewa.user_id` akan kehilangan constraint foreign key secara permanen setelah langkah 1 melepasnya, sehingga data yatim bisa masuk kapan saja.

#### Baris 84-100: Langkah 1 `down()` melepas foreign key `penyewa_user_id_foreign` saat rollback
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        $dbName = DB::connection()->getDatabaseName();
        $driver = Schema::getConnection()->getDriverName();

        // 1. Drop foreign key if it exists (MySQL only)
        if ($driver === 'mysql') {
            $foreigns = DB::select("SELECT CONSTRAINT_NAME FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE WHERE TABLE_NAME = 'penyewa' AND CONSTRAINT_SCHEMA = '$dbName' AND CONSTRAINT_NAME = 'penyewa_user_id_foreign'");
            if (!empty($foreigns)) {
                Schema::table('penyewa', function (Blueprint $table) {
                    $table->dropForeign('penyewa_user_id_foreign');
                });
            }
        }
```
- Arti: Memulai rollback dengan membaca `$dbName` dan `$driver`, lalu di MySQL melepas sementara foreign key `penyewa_user_id_foreign` jika terdaftar.
- Fungsi: Membebaskan indeks non-unik `user_id` agar bisa dicabut pada langkah rollback berikutnya.
- Kegunaan: Menjaga urutan operasi rollback aman dari error constraint InnoDB 1553.
- Manfaat & Dampak: Polanya cerminan langsung dari langkah 1 di `up()`.

#### Baris 102-113: Langkah 2 `down()` menghapus indeks non-unik `user_id` dan `nik`
```php
        // 2. Drop normal indexes if they exist
        Schema::table('penyewa', function (Blueprint $table) {
            $indexes = Schema::getIndexes('penyewa');
            foreach ($indexes as $index) {
                if ($index['columns'] === ['user_id'] && !$index['unique']) {
                    $table->dropIndex($index['name']);
                }
                if ($index['columns'] === ['nik'] && !$index['unique']) {
                    $table->dropIndex($index['name']);
                }
            }
        });
```
- Arti: Melakukan iterasi pada seluruh indeks tabel `penyewa` dan menghapus setiap indeks non-unik (`!$index['unique']`) yang tepat menargetkan kolom `['user_id']` atau `['nik']`.
- Fungsi: Membersihkan indeks biasa hasil langkah 3 `up()` berdasarkan nama aktual yang dilaporkan database.
- Kegunaan: Menyiapkan tabel sebelum constraint unik lama dikembalikan agar tidak menyisakan indeks duplikat pada kolom yang sama.
- Manfaat & Dampak: Pengecekan `!$index['unique']` memastikan kode tidak salah menghapus indeks unik lain apabila rollback berjalan pada kondisi parsial.

#### Baris 115-126: Langkah 3 `down()` mengembalikan constraint unik `user_id` dan `active_nik`
```php
        // 3. Restore unique indexes if they do not exist
        Schema::table('penyewa', function (Blueprint $table) {
            $indexes = Schema::getIndexes('penyewa');
            $indexNames = array_column($indexes, 'name');

            if (!in_array('penyewa_user_id_unique', $indexNames)) {
                $table->unique('user_id', 'penyewa_user_id_unique');
            }
            if (!in_array('uq_penyewa_active_nik', $indexNames)) {
                $table->unique('active_nik', 'uq_penyewa_active_nik');
            }
        });
```
- Arti: Mengecek apakah `penyewa_user_id_unique` dan `uq_penyewa_active_nik` belum terpasang, lalu membangunnya kembali.
- Fungsi: Mengembalikan pembatasan unik pada `user_id` serta kolom virtual `active_nik`.
- Kegunaan: Memulihkan kondisi skema persis seperti sesudah migrasi `2026_07_11_160000_optimize_database_performance.php`.
- Manfaat & Dampak: Jika selama operasional aplikasi sudah sempat tercipta dua baris `penyewa` dengan `user_id` atau `active_nik` yang kembar, langkah rollback ini akan gagal dengan error `Duplicate entry`.

#### Baris 128-146: Langkah 4 `down()` memasang ulang foreign key `user_id`
```php
        // 4. Restore foreign key if it does not exist (MySQL only)
        if ($driver === 'mysql') {
            $foreignsAfter = DB::select("SELECT CONSTRAINT_NAME FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE WHERE TABLE_NAME = 'penyewa' AND CONSTRAINT_SCHEMA = '$dbName' AND CONSTRAINT_NAME = 'penyewa_user_id_foreign'");
            if (empty($foreignsAfter)) {
                Schema::table('penyewa', function (Blueprint $table) {
                    $table->foreign('user_id')->references('id')->on('users')->onDelete('restrict');
                });
            }
        } else {
            Schema::table('penyewa', function (Blueprint $table) {
                try {
                    $table->foreign('user_id')->references('id')->on('users')->onDelete('restrict');
                } catch (\Exception $e) {
                    // SQLite handles it gracefully
                }
            });
        }
    }
};
```
- Arti: Memulihkan kembali foreign key `penyewa_user_id_foreign` (`ON DELETE RESTRICT`) di MySQL maupun SQLite setelah indeks unik kembali terpasang.
- Fungsi: Menutup rangkaian rollback agar integritas relasi `penyewa -> users` tetap terjaga.
- Kegunaan: Memastikan skema tabel `penyewa` pasca-rollback identik sepenuhnya dengan keadaan sebelum migrasi.
- Manfaat & Dampak: Menjaga tidak ada foreign key yang tertinggal hilang sesudah rollback.

**Catatan Baris Kritis**
- Baris 20, 66, 94, 130: Variabel `$dbName` diinterpolasi langsung ke string SQL (`CONSTRAINT_SCHEMA = '$dbName'`) alih-alih memakai parameter binding `DB::select("... WHERE CONSTRAINT_SCHEMA = ?", [$dbName])`. Walaupun nilainya bersumber dari konfigurasi koneksi `.env`, membiasakan parameter binding jauh lebih aman untuk menghindari celah sintaks maupun injeksi jika nama database mengandung karakter khusus.
- Baris 33-39: Setelah constraint unik di-drop, pencegahan agar satu user tidak memiliki dua kontrak berstatus `aktif` secara bersamaan sepenuhnya bergantung pada transaksi dan validasi di service PHP (`TransisiPenyewaService` dan controller terkait).

---

## `database/migrations/2026_07_20_102435_add_terlambat_to_tagihan_status.php` (33 baris)

**Konteks File**
Migrasi ini menambahkan opsi nilai `'terlambat'` ke dalam kolom ENUM `status` pada tabel `tagihan`. Sebelumnya `tagihan.status` hanya memiliki empat nilai (`pending`, `lunas`, `gagal`, `kadaluarsa`) sesuai migrasi awal `2026_01_01_000005_create_tagihan_table.php`. Perubahan ini langsung dipakai oleh `BillingService::prosesKeterlambatan()`, scope `Tagihan::scopeTerlambat()`, `CalendarStyleHelper`, serta laporan tunggakan di `DashboardAnalyticsService`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor standar dan pembukaan kelas migrasi
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Memuat `Migration`, `Blueprint`, dan `Schema` untuk mengubah definisi kolom ENUM di tabel `tagihan`.
- Fungsi: Menyiapkan antarmuka Schema Builder Laravel.
- Kegunaan: Pembuka file migrasi pembaruan status tagihan.
- Manfaat & Dampak: Standar kelas anonim Laravel.

#### Baris 9-17: Method `up()` menambahkan `'terlambat'` pada ENUM `tagihan.status`
```php
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('tagihan', function (Blueprint $table) {
            $table->enum('status', ['pending', 'lunas', 'gagal', 'kadaluarsa', 'terlambat'])->default('pending')->change();
        });
    }
```
- Arti: Mengubah kolom `status` pada tabel `tagihan` menjadi ENUM lima nilai dengan menyisipkan `'terlambat'` di posisi terakhir serta mempertahankan nilai bawaan `'pending'`.
- Fungsi: Menjalankan `ALTER TABLE tagihan MODIFY status ENUM('pending','lunas','gagal','kadaluarsa','terlambat') NOT NULL DEFAULT 'pending'`.
- Kegunaan: Memungkinkan cron/service penagihan menandai tagihan melewati jatuh tempo sebagai `'terlambat'` secara eksplisit di database sehingga bisa diindeks oleh `idx_tagihan_cron_keterlambatan` dan `tagihan_penyewa_id_status_index`, alih-alih dihitung ulang di PHP setiap kali halaman dibuka.
- Manfaat & Dampak: Menambahkan anggota baru di ujung daftar ENUM di MySQL umumnya bisa berlangsung cepat sebagai perubahan metadata (instant/metadata-only di InnoDB) tanpa membangun ulang seluruh tabel. Jika migrasi ini belum dijalankan, eksekusi `BillingService::prosesKeterlambatan()` yang mengisi `$tagihanLocked->status = 'terlambat'` akan langsung gagal dengan `Data truncated for column 'status'`.

#### Baris 19-33: Method `down()` membersihkan baris `'terlambat'` sebelum menciutkan ENUM
```php
    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('tagihan', function (Blueprint $table) {
            // Note: If reverting, make sure to clean up any 'terlambat' rows to 'pending' first
            \Illuminate\Support\Facades\DB::table('tagihan')
                ->where('status', 'terlambat')
                ->update(['status' => 'pending']);

            $table->enum('status', ['pending', 'lunas', 'gagal', 'kadaluarsa'])->default('pending')->change();
        });
    }
};
```
- Arti: Sebelum mengembalikan definisi ENUM menjadi empat nilai asal, kode terlebih dulu memperbarui semua baris `tagihan` berstatus `'terlambat'` menjadi `'pending'` memakai facade `DB` dengan namespace penuh.
- Fungsi: Mengamankan operasi `ALTER TABLE` dari kegagalan validasi nilai ENUM saat rollback.
- Kegunaan: Menjamin proses `php artisan migrate:rollback` tidak error meskipun sudah ada tagihan yang telanjur diberi status `'terlambat'`.
- Manfaat & Dampak: Karena perintah `DB::table(...)->update(...)` dieksekusi langsung saat closure berjalan sementara `$table->enum(...)->change()` baru dijalankan oleh Laravel sesudah closure selesai, urutannya tepat: data dibersihkan dulu, baru skema diubah. Tanpa langkah cleanup di baris 26-28, MySQL strict mode akan langsung menolak penyusutan daftar ENUM.

**Catatan Baris Kritis**
- Baris 26-28: Rollback akan mengubah seluruh status `'terlambat'` menjadi `'pending'` secara permanen (tanpa mereset kolom `bulan_keterlambatan` maupun `nominal_denda`). Jalankan rollback hanya jika benar-benar berniat mundur versi, karena informasi status keterlambatan sebelumnya akan berubah.

---

## `database/migrations/2026_09_22_154815_remove_pdf_path_from_pembayaran_table.php` (30 baris)

**Konteks File**
Migrasi penutup di rangkaian evolusi skema ini menghapus kolom `pdf_path` dari tabel `pembayaran` (yang awalnya dibuat di `2026_01_01_000006_create_pembayaran_table.php`). Seperti dijelaskan pada komentar docblock-nya, pembuatan kwitansi PDF di Asri Boarding House sudah dipindahkan ke client-side rendering di browser, sehingga server tidak lagi menyimpan file PDF kwitansi di disk maupun mencatat path-nya di tabel `pembayaran`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Impor standar dan pembukaan kelas migrasi
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
```
- Arti: Mengimpor `Migration`, `Blueprint`, dan `Schema` untuk mengubah struktur tabel `pembayaran`.
- Fungsi: Menyiapkan Schema Builder Laravel.
- Kegunaan: Kerangka dasar penghapusan kolom usang `pdf_path`.
- Manfaat & Dampak: Mengikuti standar penulisan kelas anonim migrasi Laravel 12.

#### Baris 9-18: Method `up()` menghapus kolom `pdf_path` dari `pembayaran`
```php
    /**
     * Run the migrations.
     * Menghapus kolom pdf_path karena sistem PDF telah dimigrasikan ke client-side rendering.
     */
    public function up(): void
    {
        Schema::table('pembayaran', function (Blueprint $table) {
            $table->dropColumn('pdf_path');
        });
    }
```
- Arti: Menghapus kolom `pdf_path` dari tabel `pembayaran`.
- Fungsi: Mengeksekusi `ALTER TABLE pembayaran DROP COLUMN pdf_path`.
- Kegunaan: Merapikan skema tabel transaksi pembayaran dengan membuang kolom legacy yang selalu kosong setelah fitur cetak kwitansi beralih ke sisi klien.
- Manfaat & Dampak: Menghemat ruang penyimpanan baris dan mencegah kebingungan developer baru yang mengira kwitansi PDF masih digenerate dan disimpan oleh backend. Pastikan tidak ada lagi kode di `Pembayaran`, controller, atau test yang membaca/menulis `$pembayaran->pdf_path` karena akan langsung memicu error kolom tidak ditemukan saat query `INSERT`/`UPDATE`.

#### Baris 20-30: Method `down()` memulihkan kolom `pdf_path`
```php
    /**
     * Reverse the migrations.
     * Mengembalikan kolom pdf_path jika migration di-rollback.
     */
    public function down(): void
    {
        Schema::table('pembayaran', function (Blueprint $table) {
            $table->string('pdf_path')->nullable()->after('tanggal_bayar');
        });
    }
};
```
- Arti: Menambahkan kembali kolom `pdf_path` bertipe `VARCHAR(255) NULL` tepat sesudah kolom `tanggal_bayar` ketika rollback dijalankan.
- Fungsi: Mengeksekusi `ALTER TABLE pembayaran ADD COLUMN pdf_path VARCHAR(255) NULL AFTER tanggal_bayar`.
- Kegunaan: Memulihkan struktur tabel `pembayaran` persis seperti posisi dan panjang kolom awalnya pada migrasi `2026_01_01_000006`.
- Manfaat & Dampak: Walau skema kolomnya pulih saat rollback, seluruh nilai string `pdf_path` lama (jika sebelumnya ada data) sudah hilang permanen saat `up()` dijalankan.

**Catatan Baris Kritis**
- Baris 16: Operasi `dropColumn` bersifat destruktif terhadap isi kolom `pdf_path`. Di lingkungan produksi, migrasi ini hanya boleh dijalankan setelah seluruh fitur cetak kwitansi benar-benar lepas dari ketergantungan path PDF sisi server.

---
## `database/seeders/DatabaseSeeder.php` (28 baris)

**Konteks File**
File ini menjadi orkestrator utama pengisian data awal proyek `asri-boarding-house` setiap kali developer menjalankan `php artisan db:seed` atau `php artisan migrate:fresh --seed`. Ia menentukan urutan eksekusi sembilan seeder inti agar data relasional (terutama `FasilitasSeeder` sebelum `KamarSeeder`) terbentuk tanpa ketergantungan yang terbalik, sementara `AdminSeeder` (duplikat lama) dan `ReservasiSeeder` (data transaksi dummy opsional) sengaja tidak masuk ke daftar panggilan otomatis di sini.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace, impor `Seeder`, dan deklarasi kelas
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
```
- Arti: Menempatkan kelas `DatabaseSeeder` pada namespace `Database\Seeders` dan mewarisi kelas dasar `Illuminate\Database\Seeder`.
- Fungsi: Mendaftarkan entry point default yang otomatis dicari Laravel ketika `php artisan db:seed` dijalankan tanpa opsi `--class`.
- Kegunaan: Titik masuk tunggal untuk mengisi database lokal maupun lingkungan demo Asri Boarding House.
- Manfaat & Dampak: Jika namespace atau nama kelas ini diubah tanpa menyesuaikan konfigurasi, perintah `db:seed` standar akan langsung gagal menemukan seeder utama.

#### Baris 9-26: Method `run()` memanggil sembilan seeder secara berurutan
```php
    /**
     * Seed the application's database.
     */
    public function run(): void
    {
        $this->call([
            AdminUserSeeder::class,
            UserPenyewaSeeder::class,
            SettingSeeder::class,
            FasilitasSeeder::class,
            KamarSeeder::class,
            CustomerReviewSeeder::class,
            FaqSeeder::class,
            PeraturanSeeder::class,
            GallerySeeder::class,
        ]);
    }
}
```
- Arti: Memanggil `$this->call([...])` untuk mengeksekusi sembilan kelas seeder satu per satu sesuai urutan array: akun admin, akun penyewa contoh, konfigurasi website, master fasilitas, 32 unit kamar, ulasan pelanggan, FAQ, peraturan kost, dan galeri foto.
- Fungsi: Laravel menginstansiasi masing-masing kelas lewat service container, menjalankan method `run()` mereka secara sekuensial, lalu mencetak log waktu eksekusi tiap kelas di konsol.
- Kegunaan: Membangun isi lengkap aplikasi dari nol (akun login, CMS landing page, dan seluruh katalog 32 kamar beserta fasilitasnya) dalam satu perintah.
- Manfaat & Dampak: Urutan baris 18 (`FasilitasSeeder`) sebelum baris 19 (`KamarSeeder`) wajib dijaga karena `KamarSeeder` membaca ID fasilitas langsung dari tabel `fasilitas` berdasar namanya; kalau dibalik, seluruh 32 kamar akan tercipta tanpa satu pun relasi fasilitas. Perhatikan pula bahwa `CustomerReviewSeeder` dan `GallerySeeder` memakai `create()` tanpa pengecekan duplikat, jadi memanggil `db:seed` berulang kali tanpa `migrate:fresh` akan menggandakan data ulasan dan galeri.

#### Baris 28: Komentar catatan pipeline di akhir file
```php
// Seeder Pipeline: Ensure deterministic mock data sequence for local development testing.
```
- Arti: Komentar satu baris penutup yang menegaskan tujuan urutan seeder untuk pengujian lokal yang deterministik.
- Fungsi: Diabaikan oleh parser PHP saat runtime; murni sebagai catatan dokumentasi developer.
- Kegunaan: Mengingatkan tim bahwa urutan array di `DatabaseSeeder` ditujukan untuk replikasi data uji lokal yang konsisten.
- Manfaat & Dampak: Tidak memiliki efek eksekusi apa pun, namun menjaga catatan konteks bagi developer baru yang ingin menambahkan seeder tambahan.

**Catatan Baris Kritis**
- Baris 18-19: Ketergantungan ketat antara `FasilitasSeeder` dan `KamarSeeder` tidak boleh dibalik.
- Baris 20, 21, 22, 23: Memanggil `DatabaseSeeder` di database produksi yang sudah berjalan berisiko besar karena `FaqSeeder` dan `PeraturanSeeder` memanggil `truncate()` (menghapus semua editan admin), sedangkan `CustomerReviewSeeder` dan `GallerySeeder` akan menggandakan baris setiap kali dijalankan ulang.

---

## `database/seeders/AdminSeeder.php` (30 baris)

**Konteks File**
Seeder ini membuat atau memperbarui satu akun administrator default di tabel `users`. Dari struktur dan isinya, file ini merupakan salinan identik dari `AdminUserSeeder.php` (yang dipakai di `DatabaseSeeder.php`), sehingga `AdminSeeder` hanya jalan apabila dipanggil manual lewat `php artisan db:seed --class=AdminSeeder`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Namespace, impor facade `DB` dan `Hash`, serta deklarasi kelas
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;

class AdminSeeder extends Seeder
{
```
- Arti: Mendeklarasikan kelas `AdminSeeder` di namespace `Database\Seeders` sambil mengimpor Query Builder `DB` dan helper enkripsi password `Hash`.
- Fungsi: Menyediakan akses langsung ke tabel `users` tanpa lewat Eloquent model serta fasilitas hashing Bcrypt/Argon2 dari konfigurasi `config/hashing.php`.
- Kegunaan: Persiapan seeding akun admin pertama untuk masuk ke panel `/admin`.
- Manfaat & Dampak: Menggunakan `DB::table('users')` melewati mass-assignment `$fillable`, mutator, maupun observer model `User`, jadi pengisian tetap bekerja walau kolom `role` dilindungi di model.

#### Baris 11-30: Method `run()` mengisi akun admin lewat `updateOrInsert`
```php
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
        DB::table('users')->updateOrInsert(
            ['role' => 'admin'],
            [
                'nama' => 'Admin Asep',
                'email' => 'asri-asep@gmail.com',
                'password' => Hash::make('asriasep48'),
                'no_hp' => '6281234567890',
                'require_password_change' => false,
                'is_active' => 1,
                'created_at' => now(),
                'updated_at' => now(),
            ]
        );
    }
}
```
- Arti: Mencari baris di tabel `users` yang memiliki `role = 'admin'`; jika sudah ada, seluruh kolom pada array kedua diperbarui, dan jika belum ada, baris baru disisipkan dengan gabungan kedua array tersebut.
- Fungsi: Menjalankan query `SELECT` cek keberadaan diikuti `UPDATE` atau `INSERT` pada tabel `users`, dengan password plaintext `'asriasep48'` di-hash dulu melalui `Hash::make()`.
- Kegunaan: Memberikan kredensial login admin bawaan (`asri-asep@gmail.com` / `asriasep48`) yang langsung aktif (`is_active = 1`) dan tidak dipaksa mengganti password saat login pertama (`require_password_change = false`).
- Manfaat & Dampak: Ada dua efek samping teknis dari blok ini: pertama, karena kondisi pencocokannya adalah `['role' => 'admin']` (bukan berdasarkan `email`), jika suatu saat ada lebih dari satu akun admin, pemanggilan `updateOrInsert` ini akan menimpa seluruh akun ber-role `admin` dengan email dan nomor HP yang sama sehingga bisa melempar error `Duplicate entry` pada unique index `uq_users_active_email`; kedua, `created_at` juga ikut ter-update ke `now()` setiap kali seeder ini dijalankan ulang.

**Catatan Baris Kritis**
- Baris 20-21: Email dan password admin plaintext (`asriasep48`) ditulis langsung di source code. Jika file ini ikut masuk repositori publik atau dijalankan di produksi tanpa penggantian password segera, siapa saja yang membaca kode dapat mengambil alih dashboard admin.
- Baris 17: Kondisi `['role' => 'admin']` terlalu lebar dibanding `['email' => 'asri-asep@gmail.com']` dan berisiko menimpa admin lain. Selain itu, keberadaan `AdminSeeder` yang 100% duplikat dengan `AdminUserSeeder` rawan memicu kebingungan perawatan bila salah satu diubah dan yang lain lupa ikut diperbarui.

---

## `database/seeders/AdminUserSeeder.php` (30 baris)

**Konteks File**
Seeder inilah yang dipanggil pertama kali oleh `DatabaseSeeder.php` untuk menyediakan akun administrator utama Asri Boarding House. Seluruh logika dan kredensialnya identik dengan `AdminSeeder.php`, hanya berbeda pada nama kelasnya.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Namespace, impor, dan deklarasi kelas `AdminUserSeeder`
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;

class AdminUserSeeder extends Seeder
{
```
- Arti: Mendefinisikan kelas `AdminUserSeeder` turunan `Seeder` dengan impor `DB` dan `Hash`.
- Fungsi: Menyiapkan Query Builder langsung ke tabel `users` dan hashing password standar Laravel.
- Kegunaan: Dipanggil oleh `DatabaseSeeder` sebagai langkah paling awal pengisian data lokal dan pengujian.
- Manfaat & Dampak: Melewati Eloquent events sehingga tidak memicu log atau observer user saat bootstrap database awal.

#### Baris 11-30: Method `run()` menyisipkan atau memperbarui akun admin bawaan
```php
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
        DB::table('users')->updateOrInsert(
            ['role' => 'admin'],
            [
                'nama' => 'Admin Asep',
                'email' => 'asri-asep@gmail.com',
                'password' => Hash::make('asriasep48'),
                'no_hp' => '6281234567890',
                'require_password_change' => false,
                'is_active' => 1,
                'created_at' => now(),
                'updated_at' => now(),
            ]
        );
    }
}
```
- Arti: Melakukan upsert satu akun admin (`Admin Asep`, email `asri-asep@gmail.com`, HP `6281234567890`, status aktif, tanpa paksaan ganti sandi) berdasarkan kondisi `role = 'admin'`.
- Fungsi: Mengisi tabel `users` secara idempoten selama hanya ada satu akun ber-role `admin` di database.
- Kegunaan: Menjamin developer dan tester selalu punya akun pengelola siap pakai begitu `php artisan migrate:fresh --seed` selesai.
- Manfaat & Dampak: Karena `AdminUserSeeder` juga tidak menyetel `deleted_at => null`, apabila akun admin sempat di-soft-delete maka `updateOrInsert` akan memperbarui baris terhapus itu tanpa mengembalikannya menjadi aktif (tetap memiliki `deleted_at`), sehingga admin justru tidak bisa login.

**Catatan Baris Kritis**
- Baris 20-21: Kredensial admin hardcoded (`asri-asep@gmail.com` / `asriasep48`) harus diganti atau diambil dari variabel `.env` sebelum dipakai pada server publik.
- Baris 17: Pencocokan memakai `['role' => 'admin']` akan bermasalah bila aplikasi punya lebih dari satu akun admin atau jika akun admin pernah di-soft-delete.

---

## `database/seeders/SettingSeeder.php` (71 baris)

**Konteks File**
Seeder ini mengisi seluruh pasangan kunci-nilai (key-value) pengaturan situs di tabel `settings` melalui model `App\Models\Setting`. Seluruh teks dinamis pada halaman depan (hero section, kontak, embed peta Google Maps, rekening bank, paket promo, serta profil tentang kami/visi/misi) dan nilai default durasi sewa diambil aplikasi dari data yang ditanam file ini.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, impor model `Setting`, dan pembukaan method `run()`
```php
<?php

namespace Database\Seeders;

use App\Models\Setting;
use Illuminate\Database\Seeder;

class SettingSeeder extends Seeder
{
    /**
     * Run the database seeds.
     * Mengisi tabel settings dengan nilai default resmi sesuai Blueprint & PRD.
     */
    public function run(): void
    {
```
- Arti: Mendeklarasikan `SettingSeeder` dengan impor model Eloquent `App\Models\Setting`.
- Fungsi: Memungkinkan pengisian pengaturan lewat Eloquent agar timestamps otomatis terisi dan cache atau hook model (jika ada di `Setting`) ikut terpanggil.
- Kegunaan: Dipanggil oleh `DatabaseSeeder` untuk mengisi 35 konfigurasi bawaan CMS kost.
- Manfaat & Dampak: Menggunakan model Eloquent lebih konsisten daripada raw query karena terhubung langsung dengan logika model `Setting`.

#### Baris 16-34: Pengaturan identitas brand, hero, kontak, peta, rekening bank, dan durasi default
```php
        $settings = [
            'logo_text' => 'Asri Boarding House',
            'logo_icon' => '🏡',
            'hero_tagline' => 'DIGITAL BOARDING HOUSE',
            'hero_title' => 'HUNIAN KOST EXCLUSIVE & MODERN',
            'hero_description' => 'Solusi kost eksklusif bebas ribet untuk mahasiswa dan pekerja di Semarang. Satu harga sudah mencakup semua kenyamanan: Internet Super Cepat tanpa kuota, Listrik Gratis, serta lingkungan yang Aman & Tenteram. Tersedia 32 unit kamar eksklusif yang siap menjadi tempat terbaikmu untuk produktif sekaligus beristirahat setelah seharian beraktivitas.',
            'hero_image' => 'images/hero-dummy.png',

            'contact_address' => 'Jl. Maera Sari No.1/no.12, Tembalang, Kec. Tembalang, Kota Semarang, Jawa Tengah 50275',
            'contact_whatsapp' => '62895330031313',
            'contact_email' => 'info@asriboardinghouse.com',
            'google_maps_embed' => '<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3959.6052329388147!2d110.4357388!3d-7.0555541!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2e708c3ea3f605a1%3A0x6338b7e289bf6560!2sJl.%20Maera%20Sari%2C%20Tembalang%2C%20Kec.%20Tembalang%2C%20Kota%20Semarang%2C%20Jawa%20Tengah!5e0!3m2!1sid!2sid!4v1717460000000!5m2!1sid!2sid" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade" class="w-full h-full"></iframe>',

            'bank_name' => 'Bank Mandiri',
            'bank_account_number' => '123-456-7890',
            'bank_account_owner' => 'Asri Boarding House',

            'durasi_sewa_default' => '12',
```
- Arti: Mendefinisikan array asosiatif tahap pertama berisi 14 kunci pengaturan untuk header/hero landing page, alamat lokasi Tembalang Semarang, nomor WhatsApp (`62895330031313`), email, potongan HTML `<iframe>` Google Maps, info rekening transfer manual, dan `durasi_sewa_default` sebesar 12 bulan.
- Fungsi: Menyimpan nilai bawaan berbentuk string yang akan disalin ke kolom `key` dan `value` di tabel `settings`.
- Kegunaan: Memastikan landing page, tombol klik WhatsApp, halaman pembayaran, dan form pengaturan admin langsung terisi teks serta koordinat lokasi resmi tanpa menampilkan field kosong.
- Manfaat & Dampak: Semua nilai disimpan sebagai string (termasuk `'12'` untuk `durasi_sewa_default` dan kode emoji pada `logo_icon`), sehingga database wajib memakai charset `utf8mb4` agar emoji rumah di baris 18 tidak memicu error `Incorrect string value`. Nomor rekening `123-456-7890` jelas masih placeholder yang wajib diganti admin sebelum go-live.

#### Baris 35-62: Pengaturan tiga paket promo sewa dan konten halaman Tentang Kami
```php
            'promo_section_title' => 'Paket Promo Spesial',
            'promo_section_subtitle' => 'Pilih paket sewa terbaik untuk hemat lebih banyak!',
            'promo_pkg1_name' => 'Paket Fleksibel Bulanan',
            'promo_pkg1_type' => 'bulanan',
            'promo_pkg1_duration' => '1',
            'promo_pkg1_discount' => '0',
            'promo_pkg1_desc' => 'Sewa bulanan standar tanpa komitmen panjang, bayar per bulan sesuai kebutuhan.',

            'promo_pkg2_name' => 'Paket Hemat Triwulan',
            'promo_pkg2_type' => 'bulanan',
            'promo_pkg2_duration' => '3',
            'promo_pkg2_discount' => '5',
            'promo_pkg2_desc' => 'Pilihan cerdas sewa 3 bulan sekaligus dengan harga promo lebih terjangkau.',

            'promo_pkg3_name' => 'Paket Tahunan Super Promo',
            'promo_pkg3_type' => 'bulanan',
            'promo_pkg3_duration' => '12',
            'promo_pkg3_discount' => '8.33',
            'promo_pkg3_desc' => 'Hemat maksimal! Sewa 12 bulan penuh, diskon spesial setara GRATIS 1 bulan sewa.',

            'about_title' => 'Tentang Kami',
            'about_description' => 'Kost Asri Boarding House adalah hunian eksklusif modern yang didesain secara khusus untuk memenuhi kebutuhan tempat tinggal mahasiswa dan profesional muda di kawasan Semarang. Berkomitmen menghadirkan keseimbangan antara kenyamanan, fungsionalitas, keamanan, serta kemudahan transaksi digital.',
            'about_visi' => 'Menjadi pelopor hunian kost modern terintegrasi yang paling tepercaya dengan mengedepankan kualitas layanan, kelengkapan fasilitas, serta integrasi teknologi untuk memberikan pengalaman tinggal terbaik bagi mahasiswa dan pekerja.',
            'about_misi_1' => 'Konsisten memelihara kebersihan, ketertiban, dan keindahan lingkungan hunian.',
            'about_misi_2' => 'Menyediakan fasilitas premium modern demi kemudahan belajar dan produktivitas bekerja.',
            'about_misi_3' => 'Menerapkan sistem administrasi reservasi dan pembayaran digital yang aman, transparan, dan realtime.',
            'about_misi_4' => 'Membangun komunikasi dan hubungan kekeluargaan yang baik dengan seluruh penghuni.',
        ];
```
- Arti: Mendefinisikan 21 kunci tambahan: judul/subjudul seksi promo, tiga paket sewa (1 bulan diskon 0%, 3 bulan diskon 5%, 12 bulan diskon 8.33% yang setara 1/12 harga atau gratis 1 bulan), serta narasi Tentang Kami (judul, deskripsi, visi, dan empat butir misi).
- Fungsi: Menyediakan konfigurasi persentase diskon dan durasi paket promo yang dibaca oleh logika kalkulasi harga reservasi maupun kartu promo di landing page.
- Kegunaan: Memudahkan admin mengubah angka diskon, durasi paket, maupun narasi profil kost lewat panel pengaturan tanpa perlu mengubah kode Blade ataupun deploy ulang.
- Manfaat & Dampak: Perubahan nilai `promo_pkg3_discount` (`'8.33'`) atau `promo_pkg2_discount` (`'5'`) langsung berdampak ke perhitungan nominal pembayaran pada reservasi paket; typo pada nama key (misal `promo_pkg2_duration`) akan membuat promo gagal terbaca di frontend maupun backend.

#### Baris 64-71: Loop `Setting::updateOrCreate` untuk penyimpanan idempoten
```php
        foreach ($settings as $key => $value) {
            Setting::updateOrCreate(
                ['key' => $key],
                ['value' => $value]
            );
        }
    }
}
```
- Arti: Melakukan iterasi pada semua 35 pasangan `$key => $value`, lalu memanggil `Setting::updateOrCreate(['key' => $key], ['value' => $value])`.
- Fungsi: Jika kunci belum ada di tabel `settings`, Laravel membuat baris baru; jika sudah ada, nilainya ditimpa kembali ke nilai default seeder.
- Kegunaan: Memastikan tidak ada duplikasi `key` saat seeder dijalankan ulang.
- Manfaat & Dampak: Sifat `updateOrCreate` berarti menjalankan ulang `SettingSeeder` di server produksi akan mereset semua perubahan pengaturan yang pernah disimpan admin (termasuk nomor rekening, nomor WA, dan paket promo) kembali ke nilai default. Bila hanya ingin menambah key yang hilang tanpa menimpa pengaturan admin, `firstOrCreate` jauh lebih aman.

**Catatan Baris Kritis**
- Baris 27: Nilai `google_maps_embed` menyimpan tag HTML `<iframe>` utuh. Karena field ini biasanya dirender tanpa escaping di Blade, controller pengaturan admin wajib memvalidasi domain `src` hanya berasal dari `https://www.google.com/maps/embed` agar tidak menjadi celah Stored XSS.
- Baris 29-31 dan 65-68: `bank_account_number` berisi angka dummy `123-456-7890`, dan `updateOrCreate` akan menimpa pengaturan produksi jika seeder tak sengaja dijalankan ulang.

---

## `database/seeders/FasilitasSeeder.php` (77 baris)

**Konteks File**
Seeder ini mengisi delapan data master fasilitas kamar ke tabel `fasilitas` melalui model `App\Models\Fasilitas`. Data yang ditanam di sini menjadi prasyarat langsung bagi `KamarSeeder.php` yang memetakan fasilitas ke tipe kamar VIP, Deluxe, dan Standar berdasarkan pencocokan persis kolom `nama`.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor model `Fasilitas`, dan pembukaan `run()`
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Fasilitas;

class FasilitasSeeder extends Seeder
{
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
```
- Arti: Mendeklarasikan kelas `FasilitasSeeder` dan mengimpor model `App\Models\Fasilitas`.
- Fungsi: Menyiapkan kelas seeder standar Laravel yang berinteraksi dengan tabel `fasilitas` melalui Eloquent.
- Kegunaan: Dipanggil oleh `DatabaseSeeder` tepat sebelum `KamarSeeder`.
- Manfaat & Dampak: Konsisten dengan arsitektur seeder Eloquent lainnya di proyek ini.

#### Baris 15-64: Daftar delapan data master fasilitas beserta ikon dan deskripsi
```php
        $fasilitas = [
            [
                'nama' => 'Air Conditioner (AC)',
                'ikon' => 'snowflake',
                'is_active' => true,
                'deskripsi' => 'Pendingin ruangan untuk kenyamanan maksimal sepanjang hari.',
            ],
            [
                'nama' => 'Wi-Fi High Speed',
                'ikon' => 'wifi',
                'is_active' => true,
                'deskripsi' => 'Koneksi internet nirkabel cepat dan stabil di seluruh area kamar.',
            ],
            [
                'nama' => 'Free Listrik',
                'ikon' => 'bolt',
                'is_active' => true,
                'deskripsi' => 'Biaya sewa sudah termasuk penggunaan listrik standar.',
            ],
            [
                'nama' => 'Kamar Mandi Dalam',
                'ikon' => 'bath',
                'is_active' => true,
                'deskripsi' => 'Kamar mandi pribadi di dalam kamar dilengkapi fasilitas saniter modern.',
            ],
            [
                'nama' => 'Kamar Mandi Luar (Bersama)',
                'ikon' => 'shower',
                'is_active' => true,
                'deskripsi' => 'Kamar mandi luar bersih untuk digunakan bersama.',
            ],
            [
                'nama' => 'Lemari Pakaian',
                'ikon' => 'door-closed',
                'is_active' => true,
                'deskripsi' => 'Lemari pakaian luas untuk penyimpanan pakaian.',
            ],
            [
                'nama' => 'Meja Belajar',
                'ikon' => 'desktop',
                'is_active' => true,
                'deskripsi' => 'Meja belajar/kerja minimalis dengan kursi nyaman.',
            ],
            [
                'nama' => 'Kasur Springbed Queen',
                'ikon' => 'bed',
                'is_active' => true,
                'deskripsi' => 'Kasur berkualitas tinggi untuk istirahat tidur yang nyaman.',
            ],
        ];
```
- Arti: Mendefinisikan array berisi delapan item fasilitas standar kost: AC, Wi-Fi High Speed, Free Listrik, Kamar Mandi Dalam, Kamar Mandi Luar (Bersama), Lemari Pakaian, Meja Belajar, dan Kasur Springbed Queen; setiap item memiliki nama, kode ikon FontAwesome/UI (`snowflake`, `wifi`, `bolt`, `bath`, `shower`, `door-closed`, `desktop`, `bed`), status `is_active => true`, dan deskripsi singkat.
- Fungsi: Menyediakan sumber data awal yang akan disinkronkan ke tabel `fasilitas`.
- Kegunaan: Menjadi opsi fasilitas yang tampil di bagian Fasilitas landing page, filter/detail kartu kamar, serta pilihan checkbox di form tambah/edit kamar admin.
- Manfaat & Dampak: Setiap string `'nama'` di sini dipakai sebagai kunci pencocokan literal di `KamarSeeder` (`whereIn('nama', [...])`). Jika salah satu nama diubah huruf atau spasinya (misal mengubah `'Air Conditioner (AC)'` menjadi `'AC'`), kamar VIP yang di-seed oleh `KamarSeeder` tidak akan mendapatkan relasi fasilitas AC.

#### Baris 66-77: Loop `Fasilitas::updateOrCreate` berdasarkan kolom `nama`
```php
        foreach ($fasilitas as $item) {
            Fasilitas::updateOrCreate(
                ['nama' => $item['nama']],
                [
                    'ikon' => $item['ikon'],
                    'deskripsi' => $item['deskripsi'],
                    'is_active' => $item['is_active'],
                ]
            );
        }
    }
}
```
- Arti: Mengulang kedelapan item dan memanggil `Fasilitas::updateOrCreate` dengan kunci pencarian `nama` agar item yang sama diperbarui alih-alih digandakan.
- Fungsi: Menjalankan `SELECT` berdasarkan `nama`, lalu melakukan `UPDATE` pada `ikon`, `deskripsi`, dan `is_active` bila sudah ada, atau `INSERT` jika belum ada.
- Kegunaan: Membuat seeder ini aman dijalankan ulang (idempoten) tanpa menggandakan baris fasilitas maupun memutus ID relasi pivot `kamar_fasilitas`.
- Manfaat & Dampak: Berbeda dengan `truncate()`, pendekatan `updateOrCreate` mempertahankan ID lama sehingga relasi foreign key di tabel pivot `kamar_fasilitas` tidak rusak atau error oleh constraint.

**Catatan Baris Kritis**
- Baris 17, 23, 29, 35, 41, 47, 53, 59: Kedelapan string `nama` terikat ketat dengan query `whereIn('nama', ...)` di `KamarSeeder.php`. Perubahan ejaan sekecil apa pun di sini wajib disinkronkan ke `KamarSeeder.php`.

---

## `database/seeders/KamarSeeder.php` (125 baris)

**Konteks File**
Seeder ini membangun seluruh 32 unit kamar fisik Asri Boarding House (16 unit di lantai 1 bernomor `101`-`116` dan 16 unit di lantai 2 bernomor `201`-`216`) ke tabel `kamar` sekaligus menyambungkan fasilitasnya ke tabel pivot `kamar_fasilitas`. File ini bergantung langsung pada data yang sebelumnya ditanam oleh `FasilitasSeeder`, dan datanya selanjutnya dipakai oleh `ReservasiSeeder` (yang mengambil kamar `101` sampai `104`).

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor model `Kamar` dan `Fasilitas`, serta pembukaan `run()`
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Kamar;
use App\Models\Fasilitas;

class KamarSeeder extends Seeder
{
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
```
- Arti: Mendeklarasikan `KamarSeeder` dan mengimpor dua model Eloquent yang terlibat: `Kamar` dan `Fasilitas`.
- Fungsi: Menyiapkan akses ORM ke tabel `kamar`, tabel `fasilitas`, serta relasi many-to-many `$kamar->fasilitas()`.
- Kegunaan: Entry point seeding inventaris 32 unit kamar kost.
- Manfaat & Dampak: Memakai model Eloquent membuat sinkronisasi tabel pivot `kamar_fasilitas` cukup satu baris memakai `sync()`.

#### Baris 16-43: Pengambilan ID fasilitas dinamis per kategori kamar (VIP, Deluxe, Standar)
```php
        // Hubungkan Fasilitas secara dinamis berdasarkan nama fasilitas (Bebas dari pergeseran Auto Increment ID)
        $vipFasilitas = Fasilitas::whereIn('nama', [
            'Air Conditioner (AC)',
            'Wi-Fi High Speed',
            'Free Listrik',
            'Kamar Mandi Dalam',
            'Lemari Pakaian',
            'Meja Belajar',
            'Kasur Springbed Queen'
        ])->pluck('id')->toArray();

        $deluxeFasilitas = Fasilitas::whereIn('nama', [
            'Wi-Fi High Speed',
            'Free Listrik',
            'Kamar Mandi Dalam',
            'Lemari Pakaian',
            'Meja Belajar',
            'Kasur Springbed Queen'
        ])->pluck('id')->toArray();

        $standarFasilitas = Fasilitas::whereIn('nama', [
            'Wi-Fi High Speed',
            'Free Listrik',
            'Kamar Mandi Luar (Bersama)',
            'Lemari Pakaian',
            'Meja Belajar',
            'Kasur Springbed Queen'
        ])->pluck('id')->toArray();
```
- Arti: Menjalankan tiga query `whereIn('nama', ...)->pluck('id')->toArray()` untuk mengumpulkan daftar ID fasilitas bagi tiga kelas kamar: VIP (7 fasilitas: AC + Kamar Mandi Dalam + 5 dasar), Deluxe (6 fasilitas: Kamar Mandi Dalam tanpa AC), dan Standar (6 fasilitas: Kamar Mandi Luar tanpa AC).
- Fungsi: Memuat ID aktual dari tabel `fasilitas` ke tiga array memori PHP sebelum loop pembuatan 32 kamar dimulai.
- Kegunaan: Memetakan pembeda utama tiap tipe kamar kost secara konsisten ke tabel pivot `kamar_fasilitas`.
- Manfaat & Dampak: Strategi pencarian berdasar `nama` ini menghindari asumsi hardcoded ID (`[1, 2, 3, ...]`) yang gampang meleset ketika auto-increment bergeser akibat hapus-tambah data. Selain itu, karena query dilakukan sekali di luar loop (hanya 3 query), seeder tidak membebani DB dengan 96 query berulang di dalam loop 32 kamar.

#### Baris 45-83: Loop pembuatan 16 unit kamar Lantai 1 (`101`-`116`)
```php
        // Lantai 1 (16 Kamar: 101 - 116)
        // 3 VIP, 1 Deluxe, 12 Standar
        for ($i = 1; $i <= 16; $i++) {
            $nomorKamar = '1' . str_pad($i, 2, '0', STR_PAD_LEFT);
            if ($i <= 3) {
                $tipe = 'vip';
                $harga = 1400000;
                $luas = 24.00;
                $fasilitasIds = $vipFasilitas;
                $deskripsi = 'Kamar VIP mewah di lantai 1 dengan fasilitas terlengkap dan AC.';
            } elseif ($i == 4) {
                $tipe = 'deluxe';
                $harga = 950000;
                $luas = 18.00;
                $fasilitasIds = $deluxeFasilitas;
                $deskripsi = 'Kamar Deluxe nyaman di lantai 1 dengan kamar mandi dalam.';
            } else {
                $tipe = 'standar';
                $harga = 750000;
                $luas = 12.00;
                $fasilitasIds = $standarFasilitas;
                $deskripsi = 'Kamar Standar hemat di lantai 1 dengan fasilitas lengkap dan kamar mandi luar.';
            }

            $kamar = Kamar::updateOrCreate(
                ['nomor_kamar' => $nomorKamar],
                [
                    'lantai' => 1,
                    'tipe' => $tipe,
                    'luas_m2' => $luas,
                    'harga_bulan' => $harga,
                    'deskripsi' => $deskripsi,
                    'status' => 'tersedia',
                ]
            );

            // Sync fasilitas untuk idempotensi seeder
            $kamar->fasilitas()->sync($fasilitasIds);
        }
```
- Arti: Melakukan perulangan dari `1` sampai `16`, membentuk nomor kamar 3 digit dengan `str_pad` (`101` hingga `116`), menentukan spesifikasi tipe/harga/luas/deskripsi (`101-103` VIP Rp1.400.000 luas 24 m2, `104` Deluxe Rp950.000 luas 18 m2, `105-116` Standar Rp750.000 luas 12 m2), menyimpan lewat `Kamar::updateOrCreate`, lalu menyinkronkan pivot fasilitas dengan `sync($fasilitasIds)`.
- Fungsi: Menjalankan 16 operasi upsert pada tabel `kamar` diikuti sinkronisasi relasi many-to-many di `kamar_fasilitas`.
- Kegunaan: Mengisi separuh pertama dari total 32 unit kamar di gedung lantai 1 agar katalog langsung bisa dijelajahi dan dipesan.
- Manfaat & Dampak: Pemakaian `sync()` membuat pengulangan seeder tidak menciptakan baris duplikat di `kamar_fasilitas` sekaligus mengganti daftar fasilitas lama jika berubah. Namun perlu diwaspadai bahwa `'status' => 'tersedia'` di baris 77 ikut masuk ke payload update, sehingga menjalankan ulang `KamarSeeder` pada database yang sudah memiliki penghuni akan menimpa status kamar `'terisi'` menjadi `'tersedia'`.

#### Baris 85-125: Loop pembuatan 16 unit kamar Lantai 2 (`201`-`216`)
```php
        // Lantai 2 (16 Kamar: 201 - 216)
        // 3 VIP, 2 Deluxe, 11 Standar
        for ($i = 1; $i <= 16; $i++) {
            $nomorKamar = '2' . str_pad($i, 2, '0', STR_PAD_LEFT);
            if ($i <= 3) {
                $tipe = 'vip';
                $harga = 1400000;
                $luas = 24.00;
                $fasilitasIds = $vipFasilitas;
                $deskripsi = 'Kamar VIP mewah di lantai 2 dengan pemandangan luar dan fasilitas terlengkap.';
            } elseif ($i == 4 || $i == 5) {
                $tipe = 'deluxe';
                $harga = 950000;
                $luas = 18.00;
                $fasilitasIds = $deluxeFasilitas;
                $deskripsi = 'Kamar Deluxe nyaman di lantai 2 dengan kamar mandi dalam.';
            } else {
                $tipe = 'standar';
                $harga = 750000;
                $luas = 12.00;
                $fasilitasIds = $standarFasilitas;
                $deskripsi = 'Kamar Standar hemat di lantai 2 dengan fasilitas lengkap dan kamar mandi luar.';
            }

            $kamar = Kamar::updateOrCreate(
                ['nomor_kamar' => $nomorKamar],
                [
                    'lantai' => 2,
                    'tipe' => $tipe,
                    'luas_m2' => $luas,
                    'harga_bulan' => $harga,
                    'deskripsi' => $deskripsi,
                    'status' => 'tersedia',
                ]
            );

            // Sync fasilitas untuk idempotensi seeder
            $kamar->fasilitas()->sync($fasilitasIds);
        }
    }
}
```
- Arti: Melakukan perulangan kedua dari `1` sampai `16` untuk lantai 2 (`201` hingga `216`) dengan komposisi berbeda sedikit dari lantai 1: 3 VIP (`201-203`), 2 Deluxe (`204-205`), dan 11 Standar (`206-216`), dengan harga, luas, upsert kamar, dan sinkronisasi fasilitas yang sejalan.
- Fungsi: Melengkapi inventaris menjadi total 32 unit kamar (6 VIP, 3 Deluxe, 23 Standar) sesuai teks hero di `SettingSeeder`.
- Kegunaan: Menyediakan data kamar lantai 2 untuk filter lantai, denah/katalog unit, dan simulasi okupansi.
- Manfaat & Dampak: Pola penomoran konsisten (`1xx` lantai 1, `2xx` lantai 2) memudahkan pencarian maupun pengurutan kamar. Catatan teknis: `Kamar::updateOrCreate` memakai global scope `SoftDeletes`, jadi jika kamar `201` pernah di-soft-delete, `updateOrCreate` akan membuat baris `201` baru yang aman berkat kolom virtual `active_nomor_kamar`.

**Catatan Baris Kritis**
- Baris 77 dan 117: Field `'status' => 'tersedia'` selalu ditimpa pada setiap eksekusi `updateOrCreate`. Jangan jalankan `KamarSeeder` ulang pada database aktif yang sudah berisi penyewa karena seluruh kamar berstatus `terisi` atau `maintenance` akan tiba-tiba berubah kembali menjadi `tersedia` dan berisiko memicu double booking.
- Baris 17-43: Jika `FasilitasSeeder` belum dijalankan sebelumnya, ketiga array ID fasilitas akan kosong (`[]`) dan seluruh kamar tetap tercipta tanpa warning apa pun, namun tanpa satu pun relasi fasilitas.

---
## `database/seeders/PeraturanSeeder.php` (79 baris)

**Konteks File**
Seeder ini mengisi sembilan butir tata tertib resmi Asri Boarding House ke tabel `peraturan` menggunakan model `App\Models\Peraturan`. Data ini dipanggil otomatis oleh `DatabaseSeeder` untuk langsung menghidupkan bagian Peraturan Kost di halaman depan serta halaman manajemen peraturan di dashboard admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, impor model `Peraturan`, dan pengosongan tabel lewat `truncate()`
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Peraturan;

class PeraturanSeeder extends Seeder
{
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
        // Kosongkan tabel terlebih dahulu untuk menghindari duplikasi data
        Peraturan::truncate();
```
- Arti: Mendeklarasikan `PeraturanSeeder`, mengimpor `App\Models\Peraturan`, lalu di awal `run()` langsung mengosongkan seluruh isi tabel `peraturan` memakai `Peraturan::truncate()`.
- Fungsi: Mengeksekusi `TRUNCATE TABLE peraturan` yang menghapus semua baris sekaligus mereset counter `AUTO_INCREMENT` ke 1.
- Kegunaan: Mencegah tumpukan duplikat aturan ketika seeder dijalankan ulang selama pengembangan lokal.
- Manfaat & Dampak: Berbeda dari `updateOrCreate`, cara `truncate()` menghapus total semua aturan tambahan atau hasil suntingan admin di tabel `peraturan`. Di MySQL, perintah `TRUNCATE` juga memicu implicit commit yang memutus transaksi aktif apabila seeder ini dipanggil di dalam `DB::transaction()`.

#### Baris 18-73: Definisi sembilan butir peraturan kost lengkap dengan ikon dan urutan
```php
        $rules = [
            [
                'judul' => 'Kebersihan & Kerapian',
                'deskripsi' => 'Selalu menjaga kebersihan, kerapian, dan ketertiban di lingkungan bersama Asri Boarding House.',
                'ikon' => 'sparkles',
                'urutan' => 1,
            ],
            [
                'judul' => 'Penggunaan Energi',
                'deskripsi' => 'Apabila meninggalkan kamar kost, wajib mematikan AC, lampu, serta seluruh peralatan elektronik lainnya.',
                'ikon' => 'bolt',
                'urutan' => 2,
            ],
            [
                'judul' => 'Elektronik Tambahan',
                'deskripsi' => 'Wajib melaporkan dengan jujur kepada pengelola kost apabila membawa dan menggunakan barang elektronik tambahan di luar fasilitas standar.',
                'ikon' => 'computer-desktop',
                'urutan' => 3,
            ],
            [
                'judul' => 'Siklus Pembayaran',
                'deskripsi' => 'Pembayaran uang sewa kost wajib dilakukan tepat waktu di awal bulan, paling lambat sebelum tanggal 10. Jika terjadi keterlambatan, penyewa wajib segera melakukan konfirmasi kepada pengelola.',
                'ikon' => 'credit-card',
                'urutan' => 4,
            ],
            [
                'judul' => 'Disiplin Saluran Pembuangan',
                'deskripsi' => 'Dilarang keras membuang pembalut wanita, tisu, sisa makanan, atau benda apa pun ke dalam kloset dan saluran pembuangan kamar mandi.',
                'ikon' => 'exclamation-triangle',
                'urutan' => 5,
            ],
            [
                'judul' => 'Ketentuan Tamu Menginap',
                'deskripsi' => 'Tamu yang menginap lebih dari 24 jam wajib melapor kepada pengelola kost. Apabila tamu menginap lebih dari 3 malam, akan dikenakan biaya tambahan sesuai ketentuan.',
                'ikon' => 'user-group',
                'urutan' => 6,
            ],
            [
                'judul' => 'Aturan Tamu Pria',
                'deskripsi' => 'Tamu pria dilarang keras masuk ke dalam kamar maupun area dalam kost putri. Menerima tamu pria hanya diizinkan di ruang tamu utama yang telah disediakan, kecuali atas izin khusus pengelola.',
                'ikon' => 'shield-alert',
                'urutan' => 7,
            ],
            [
                'judul' => 'Larangan Merokok',
                'deskripsi' => 'Dilarang keras merokok di dalam seluruh area lantai 1, lantai 2, maupun lingkungan dalam kawasan kost putri.',
                'ikon' => 'no-symbol',
                'urutan' => 8,
            ],
            [
                'judul' => 'Jam Malam & Akses Gerbang',
                'deskripsi' => 'Batas jam malam bertamu maksimal pukul 22:00 WIB. Bagi penghuni yang pulang ke kost di atas pukul 22:00 WIB, wajib memberikan laporan atau izin terlebih dahulu kepada pengelola/penjaga kost.',
                'ikon' => 'moon',
                'urutan' => 9,
            ],
        ];
```
- Arti: Menyusun sembilan item peraturan operasional kost (kebersihan, penghematan listrik/AC, deklarasi elektronik tambahan, tenggat pembayaran sebelum tanggal 10, larangan menyumbat saluran air, batas tamu menginap, aturan tamu pria, larangan merokok, serta jam malam pukul 22:00 WIB), masing-masing dengan `judul`, `deskripsi`, nama ikon Heroicons (`sparkles`, `bolt`, `computer-desktop`, `credit-card`, `exclamation-triangle`, `user-group`, `shield-alert`, `no-symbol`, `moon`), dan nomor `urutan` 1 sampai 9.
- Fungsi: Menyediakan array data statis siap sisip ke kolom tabel `peraturan`.
- Kegunaan: Menampilkan daftar kartu tata tertib kost secara berurutan di landing page dan portal penyewa.
- Manfaat & Dampak: Penentuan kolom `urutan` eksplisit membuat urutan tampil di frontend tidak bergantung pada ID auto-increment semata, sehingga admin tetap bisa menukar urutan tampil lewat CMS tanpa mengubah isi aturan.

#### Baris 75-79: Loop penyimpanan via `Peraturan::create()`
```php
        foreach ($rules as $rule) {
            Peraturan::create($rule);
        }
    }
}
```
- Arti: Melakukan perulangan untuk menyimpan kesembilan aturan satu per satu ke database menggunakan Eloquent `create()`.
- Fungsi: Menjalankan sembilan query `INSERT` yang otomatis mengisi `created_at` dan `updated_at` sekaligus memvalidasi daftar `$fillable` pada model `Peraturan`.
- Kegunaan: Memasukkan seluruh tata tertib bawaan ke database.
- Manfaat & Dampak: Untuk 9 baris data, loop `create()` sangat ringan dan menjaga event/timestamp Eloquent berjalan normal dibandingkan `insert()` massal yang membiarkan timestamps kosong.

**Catatan Baris Kritis**
- Baris 16: Pemanggilan `Peraturan::truncate()` bersifat destruktif dan langsung menyapu seluruh isi tabel tanpa memedulikan perubahan manual dari admin. Hindari menjalankan seeder ini di server produksi yang sudah beroperasi.

---

## `database/seeders/FaqSeeder.php` (55 baris)

**Konteks File**
Seeder ini mengisi lima pertanyaan yang paling sering diajukan calon penyewa (FAQ) ke tabel `faqs` lewat model `App\Models\Faq`. Eksekusi file ini bergantung langsung pada migrasi `2026_07_13_080000_rename_pertanyaaan_to_pertanyaan_in_faqs_table.php` karena key yang disisipkan menggunakan ejaan benar `'pertanyaan'`.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, impor model `Faq`, dan `Faq::truncate()`
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Faq;

class FaqSeeder extends Seeder
{
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
        // Kosongkan tabel terlebih dahulu untuk menghindari duplikasi data
        Faq::truncate();
```
- Arti: Mendeklarasikan `FaqSeeder` dengan model `App\Models\Faq` lalu mengosongkan tabel `faqs` sebelum mengisi ulang data bawaan.
- Fungsi: Menjalankan `TRUNCATE TABLE faqs` untuk menghapus data lama dan mereset ID ke 1.
- Kegunaan: Menjaga tidak ada baris FAQ kembar saat seeder dijalankan berkali-kali di lokal.
- Manfaat & Dampak: Sama seperti `PeraturanSeeder`, `truncate()` akan menghapus semua FAQ kustom yang pernah ditulis admin bila seeder ini dijalankan ulang di produksi.

#### Baris 18-49: Definisi lima pasangan pertanyaan dan jawaban FAQ
```php
        $faqs = [
            [
                'pertanyaan' => 'Bagaimana cara memesan kamar di Asri Boarding House? Apakah bisa online?',
                'jawaban' => 'Sangat mudah dan praktis! Anda bisa memesan kamar impian 100% online secara aman. Cukup pilih kamar yang Anda suka di halaman Katalog Kamar, klik "Pesan Unit", isi formulir data diri singkat, lalu selesaikan pembayaran Uang Muka (DP minimal 30%) atau pelunasan langsung secara online melalui virtual account, QRIS/e-wallet, atau kartu kredit via Midtrans.',
                'urutan' => 1,
                'is_active' => 1,
            ],
            [
                'pertanyaan' => 'Apakah harga sewa bulanan sudah termasuk biaya listrik dan air?',
                'jawaban' => 'Benar sekali! Seluruh biaya sewa kamar di Asri Boarding House sudah bersifat All-In, yaitu sudah mencakup gratis listrik harian dan pemakaian air bersih. Anda tidak perlu lagi khawatir dengan tagihan tambahan atau pusing memikirkan token listrik bulanan!',
                'urutan' => 2,
                'is_active' => 1,
            ],
            [
                'pertanyaan' => 'Fasilitas eksklusif apa saja yang sudah siap saya gunakan di dalam kamar?',
                'jawaban' => 'Kamar kami siap huni (ready-to-use) dengan fasilitas premium: AC dingin, kamar mandi dalam bersih & modern, kasur spring bed premium yang empuk, meja & kursi belajar nyaman, lemari pakaian fungsional, sirkulasi udara optimal dengan jendela luar, serta koneksi Wi-Fi super cepat 24 jam.',
                'urutan' => 3,
                'is_active' => 1,
            ],
            [
                'pertanyaan' => 'Bagaimana dengan sistem akses gerbang? Apakah ada jam malam?',
                'jawaban' => 'Demi menunjang produktivitas Anda, kami memberikan akses bebas penuh 24 jam. Pintu masuk area kost menggunakan sistem keamanan mandiri (smart access gate & digital lock), sehingga Anda bebas pulang-pergi dengan aman sesuai kesibukan kuliah/kerja tanpa perlu cemas terkunci di luar.',
                'urutan' => 4,
                'is_active' => 1,
            ],
            [
                'pertanyaan' => 'Bagaimana cara membayar tagihan sewa untuk bulan-bulan berikutnya?',
                'jawaban' => 'Pembayaran sangat transparan dan otomatis. Anda cukup masuk ke Portal Penyewa, buka menu "Tagihan Saya", dan selesaikan pembayaran secara instan menggunakan metode online (Virtual Account bank pilihan, ShopeePay/GoPay/OVO/Dana, QRIS, atau gerai ritel). Sistem kami akan langsung mencatat pembayaran Anda dalam hitungan detik secara otomatis.',
                'urutan' => 5,
                'is_active' => 1,
            ],
        ];
```
- Arti: Mendefinisikan lima butir FAQ seputar alur booking online (DP minimal 30% via Midtrans), skema biaya all-in listrik dan air, fasilitas kamar, akses gerbang 24 jam, serta cara pembayaran tagihan bulanan lewat Portal Penyewa; seluruh item diberi `urutan` 1-5 dan status `is_active => 1`.
- Fungsi: Menyediakan array asosiatif yang key-nya memetakan langsung ke kolom `pertanyaan`, `jawaban`, `urutan`, dan `is_active` pada tabel `faqs`.
- Kegunaan: Mengisi komponen accordion FAQ pada halaman depan Asri Boarding House agar calon penghuni langsung mendapat jawaban awal atas pertanyaan umum.
- Manfaat & Dampak: Semua baris diset `is_active => 1` agar langsung muncul di frontend. Catatan kecil di konten bisnis: jawaban nomor 4 menyatakan akses bebas 24 jam tanpa jam malam, yang isinya berbeda dengan peraturan nomor 9 di `PeraturanSeeder` (wajib lapor jika pulang lewat 22:00 WIB), sehingga admin perlu menyelaraskan kontennya lewat CMS sebelum rilis.

#### Baris 51-55: Loop `Faq::create()` untuk memasukkan seluruh item
```php
        foreach ($faqs as $faq) {
            Faq::create($faq);
        }
    }
}
```
- Arti: Menyimpan kelima elemen array `$faqs` satu per satu ke tabel `faqs` memakai Eloquent `create()`.
- Fungsi: Menjalankan 5 query `INSERT` beserta pengisian otomatis `created_at` dan `updated_at`.
- Kegunaan: Mengakhiri pengisian data FAQ awal.
- Manfaat & Dampak: Jika migrasi rename kolom `pertanyaaan -> pertanyaan` belum dijalankan, baris 52 akan langsung melempar `QueryException: Unknown column 'pertanyaan'`.

**Catatan Baris Kritis**
- Baris 16: `Faq::truncate()` langsung menghapus seluruh baris `faqs` tanpa backup; jalankan hanya saat inisialisasi awal atau reset lingkungan pengembangan.

---

## `database/seeders/GallerySeeder.php` (43 baris)

**Konteks File**
Seeder ini menambahkan tiga item galeri foto kamar (VIP, Deluxe, dan Standar) ke tabel `galleries` lewat model `App\Models\Gallery`. File ini dipanggil pada urutan terakhir di `DatabaseSeeder.php` agar seksi Galeri di halaman publik langsung memiliki gambar ilustrasi kamar.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor model `Gallery`, dan pembukaan `run()`
```php
<?php

namespace Database\Seeders;

use App\Models\Gallery;
use Illuminate\Database\Seeder;

class GallerySeeder extends Seeder
{
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
```
- Arti: Mendeklarasikan kelas `GallerySeeder` dan mengimpor model `App\Models\Gallery`.
- Fungsi: Menyiapkan kelas seeder yang berinteraksi dengan tabel `galleries` lewat Eloquent.
- Kegunaan: Menanam konten awal galeri foto kamar untuk landing page.
- Manfaat & Dampak: Menggunakan model Eloquent membuat pengisian kolom timestamps berjalan otomatis.

#### Baris 15-37: Array tiga foto galeri dari URL eksternal Unsplash
```php
        $galleries = [
            [
                'judul' => 'Kamar VIP Eksklusif',
                'deskripsi' => 'Desain interior mewah dengan tempat tidur queen size, AC, smart TV, kamar mandi dalam, dan meja kerja modern.',
                'foto' => 'https://images.unsplash.com/photo-1618773928121-c32242e63f39?auto=format&fit=crop&w=800&q=80',
                'urutan' => 1,
                'is_active' => true,
            ],
            [
                'judul' => 'Kamar Deluxe Nyaman',
                'deskripsi' => 'Kamar luas dengan pencahayaan alami yang baik, dilengkapi dengan AC, kamar mandi dalam, lemari pakaian, dan meja belajar.',
                'foto' => 'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=800&q=80',
                'urutan' => 2,
                'is_active' => true,
            ],
            [
                'judul' => 'Kamar Standar Fungsional',
                'deskripsi' => 'Hunian kost yang praktis dan efisien dengan kasur single, AC, meja belajar, lemari, sirkulasi udara optimal, dan kamar mandi dalam.',
                'foto' => 'https://images.unsplash.com/photo-1598928506311-c55ded91a20c?auto=format&fit=crop&w=800&q=80',
                'urutan' => 3,
                'is_active' => true,
            ],
        ];
```
- Arti: Mendefinisikan tiga entri galeri bertipe VIP, Deluxe, dan Standar dengan `judul`, `deskripsi`, URL gambar CDN Unsplash berlebar 800px di kolom `foto`, `urutan` 1-3, serta `is_active => true`.
- Fungsi: Menyiapkan payload visual awal untuk katalog foto di halaman utama.
- Kegunaan: Memberi pratinjau estetika ruangan bagi pengunjung saat proyek pertama kali dipasang, sebelum pemilik kost mengunggah foto asli ruangan ke storage lokal.
- Manfaat & Dampak: Karena kolom `foto` menyimpan URL eksternal `https://images.unsplash.com/...` (bukan path file lokal), tampilan gambar di browser bergantung pada koneksi internet pengguna dan stabilitas tautan Unsplash tersebut; di lingkungan offline lokal, gambar akan muncul broken sampai diganti unggahan lokal lewat admin panel.

#### Baris 39-43: Loop `Gallery::create()` tanpa pengecekan duplikasi
```php
        foreach ($galleries as $gallery) {
            Gallery::create($gallery);
        }
    }
}
```
- Arti: Mengulang ketiga array galeri dan langsung menyisipkannya sebagai baris baru lewat `Gallery::create($gallery)`.
- Fungsi: Menjalankan tiga query `INSERT` setiap kali seeder dipanggil.
- Kegunaan: Menyimpan data galeri ke tabel `galleries`.
- Manfaat & Dampak: Berbeda dengan `FasilitasSeeder` dan `KamarSeeder` yang memakai `updateOrCreate`, maupun `PeraturanSeeder` yang memakai `truncate()`, file ini tidak idempoten. Setiap pemanggilan ulang `php artisan db:seed` akan terus menambah 3 salinan baru yang identik di halaman galeri.

**Catatan Baris Kritis**
- Baris 39-41: Tidak ada perlindungan idempotensi (`updateOrCreate` atau `firstOrCreate`), sehingga menjalankan ulang seeder akan menduplikasi seluruh isi galeri.

---

## `database/seeders/CustomerReviewSeeder.php` (39 baris)

**Konteks File**
Seeder ini menyisipkan tiga testimoni penghuni contoh (Rian Hidayat, Amelia Putri, dan Bagas Saputra) ke tabel `customer_reviews` melalui model `App\Models\CustomerReview`. File ini dipanggil oleh `DatabaseSeeder` untuk mengisi seksi Ulasan Penghuni pada landing page publik Asri Boarding House.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor model `CustomerReview`, dan pembukaan `run()`
```php
<?php

namespace Database\Seeders;

use App\Models\CustomerReview;
use Illuminate\Database\Seeder;

class CustomerReviewSeeder extends Seeder
{
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
```
- Arti: Mendeklarasikan kelas `CustomerReviewSeeder` dan mengimpor model `App\Models\CustomerReview`.
- Fungsi: Mempersiapkan seeder Eloquent untuk tabel `customer_reviews`.
- Kegunaan: Pengisian data awal komponen testimoni landing page.
- Manfaat & Dampak: Mengikuti struktur standar seeder Laravel.

#### Baris 15-39: Tiga panggilan `CustomerReview::create()` untuk testimoni bintang 5
```php
        CustomerReview::create([
            'nama' => 'Rian Hidayat',
            'pekerjaan' => 'Mahasiswa Rantau (Bandung) - Universitas Diponegoro',
            'bintang' => 5,
            'ulasan' => 'Sebagai mahasiswa rantau dari Bandung, tinggal di Asri Boarding House bener-bener membantu banget. Kamarnya nyaman dan luas buat belajar, internetnya super kencang tanpa putus buat ngerjain tugas kuliah, dan deket banget ke kampus UNDIP. Suasana lingkungannya juga tenang dan aman!',
            'foto' => null,
        ]);

        CustomerReview::create([
            'nama' => 'Amelia Putri',
            'pekerjaan' => 'Pekerja Kantoran (Jakarta) - IT Consultant Semarang',
            'bintang' => 5,
            'ulasan' => 'Sangat cocok untuk pekerja rantau yang butuh ketenangan setelah seharian kerja. Fasilitas AC-nya dingin, kamar mandi bersih di dalam, dan yang paling penting listriknya sudah include (tidak perlu pusing beli token lagi). Akses ke pusat kota juga gampang sekali.',
            'foto' => null,
        ]);

        CustomerReview::create([
            'nama' => 'Bagas Saputra',
            'pekerjaan' => 'Mahasiswa Rantau (Surabaya) - Polines',
            'bintang' => 5,
            'ulasan' => 'Sudah hampir 2 tahun ngekost di sini. Kamarnya bersih, ada fasilitas cleaning service mingguan, dan pengelolanya sangat ramah serta responsif kalau ada kendala fasilitas. Dekat dengan warung makan dan minimarket, jadi gampang cari kebutuhan sehari-hari.',
            'foto' => null,
        ]);
    }
}
```
- Arti: Memanggil `CustomerReview::create()` tiga kali secara terpisah untuk menanam tiga ulasan bintang 5 dari latar belakang mahasiswa UNDIP, pekerja kantoran Semarang, dan mahasiswa Polines, dengan kolom `foto` diset `null` (sehingga frontend menampilkan avatar inisial/default).
- Fungsi: Mengeksekusi tiga query `INSERT` ke tabel `customer_reviews` beserta stempel waktu Eloquent.
- Kegunaan: Mengisi kartu testimoni halaman depan agar desain grid 3 kolom pada landing page langsung terlihat penuh saat demo dan pengembangan.
- Manfaat & Dampak: Karena memanggil `create()` langsung tanpa `updateOrCreate` atau pengecekan `nama`, seeder ini sama seperti `GallerySeeder`: tidak idempoten. Jika `php artisan db:seed` dijalankan dua kali tanpa reset database, testimoni yang sama bakal muncul dua kali lipat di halaman depan.

**Catatan Baris Kritis**
- Baris 15-37: Tanpa `firstOrCreate`/`updateOrCreate`, menjalankan ulang seeder akan menciptakan duplikasi testimoni di tabel `customer_reviews`.

---

## `database/seeders/UserPenyewaSeeder.php` (53 baris)

**Konteks File**
Seeder ini membuat atau memperbarui satu akun user ber-role `'penyewa'` (`rafif.arsya.pradiva@gmail.com`) di tabel `users`. Seperti dijelaskan di komentar docblock-nya, seeder ini sengaja hanya membuat akun login di tabel `users` tanpa langsung mendaftarkan baris di tabel `penyewa`, supaya developer dapat menguji alur pendaftaran penyewa manual oleh admin lewat `/admin/penyewa/create` maupun login ke portal penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Namespace, impor `DB` & `Hash`, serta dokumentasi alur akun
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;

class UserPenyewaSeeder extends Seeder
{
    /**
     * Run the database seeds.
     * Memasukkan data user penyewa portal tagihan.
     * Akun ini dibuat secara manual oleh admin.
     * Admin perlu mendaftarkan penyewa ini melalui panel admin (/admin/penyewa/create)
     * agar dapat mengakses portal penyewa (/penyewa/login).
     */
    public function run(): void
    {
```
- Arti: Mendeklarasikan `UserPenyewaSeeder` dengan Query Builder `DB` dan facade `Hash`, ditambah penjelasan bahwa akun user ini baru sebatas entitas login sebelum dihubungkan ke data kontrak penyewa oleh admin.
- Fungsi: Menyiapkan operasi baca/tulis langsung ke tabel `users`.
- Kegunaan: Dipanggil kedua oleh `DatabaseSeeder` (tepat setelah `AdminUserSeeder`) agar pengujian lokal punya satu akun penyewa siap pakai.
- Manfaat & Dampak: Menggunakan `DB::table('users')` menjaga seeder tetap jalan terlepas dari aturan mass-assignment di model `User`.

#### Baris 20-38: Pengecekan akun eksisting dan pembaruan kredensial tanpa mengubah `no_hp`
```php
        $email = 'rafif.arsya.pradiva@gmail.com';

        $existing = DB::table('users')
            ->where('email', $email)
            ->first();

        if ($existing) {
            // Update kredensial tanpa mengubah no_hp
            DB::table('users')
                ->where('email', $email)
                ->update([
                    'nama'                    => 'Rafif Arsya Pradiva',
                    'password'                => Hash::make('rapipap27'),
                    'role'                    => 'penyewa',
                    'is_active'               => 1,
                    'require_password_change' => false,
                    'updated_at'              => now(),
                ]);
```
- Arti: Memeriksa apakah sudah ada baris di tabel `users` dengan email `'rafif.arsya.pradiva@gmail.com'`. Jika ditemukan, nama, password (`rapipap27`), role, status aktif, flag `require_password_change`, dan `updated_at` diperbarui, sambil sengaja mempertahankan `no_hp` dan `created_at` yang sudah ada.
- Fungsi: Menjalankan query `SELECT ... LIMIT 1` diikuti `UPDATE` selektif berdasarkan `email`.
- Kegunaan: Memungkinkan seeder ini dijalankan ulang untuk mereset password uji coba tanpa merusak nomor HP yang mungkin sudah disesuaikan developer saat menguji integrasi notifikasi WhatsApp Fonnte.
- Manfaat & Dampak: Pemisahan cabang `if ($existing)` ini lebih rapi daripada `updateOrInsert` pada `AdminUserSeeder` karena tidak menimpa `created_at` dan menjaga `no_hp` tetap utuh. Namun karena query memakai `DB::table` (tanpa global scope `SoftDeletes`), apabila baris dengan email tersebut berstatus soft-deleted (tetapi email belum diubah sufiksnya), `update` hanya memperbarui kredensial tanpa menghapus `deleted_at`.

#### Baris 38-53: Cabang `else` untuk penyisipan akun penyewa baru
```php
        } else {
            // Insert baru
            DB::table('users')->insert([
                'nama'                    => 'Rafif Arsya Pradiva',
                'email'                   => $email,
                'password'                => Hash::make('rapipap27'),
                'no_hp'                   => '628000000001',
                'role'                    => 'penyewa',
                'is_active'               => 1,
                'require_password_change' => false,
                'created_at'              => now(),
                'updated_at'              => now(),
            ]);
        }
    }
}
```
- Arti: Apabila email belum ditemukan di tabel `users`, blok ini menyisipkan baris baru lengkap dengan `no_hp` dummy `'628000000001'`, password ter-hash `'rapipap27'`, role `'penyewa'`, aktif, serta `created_at` dan `updated_at`.
- Fungsi: Menjalankan query `INSERT INTO users ...`.
- Kegunaan: Menyediakan akun penyewa uji standar begitu database baru dibuat.
- Manfaat & Dampak: Apabila sebelumnya sudah ada akun lain yang secara kebetulan memakai `no_hp = '628000000001'` dalam kondisi aktif (`deleted_at IS NULL`), perintah `insert` ini akan bentrok dengan unique constraint `uq_users_active_no_hp`.

**Catatan Baris Kritis**
- Baris 20, 32, 43: Email pribadi dan password plaintext (`rapipap27`) tertanam langsung di kode sumber dan ikut terpanggil lewat `DatabaseSeeder`. Untuk lingkungan produksi, seeder ini seharusnya tidak dijalankan agar tidak meninggalkan akun default berkredensial publik di database aktif.

---

## `database/seeders/ReservasiSeeder.php` (116 baris)

**Konteks File**
Seeder ini membuat data simulasi siklus hidup reservasi secara lengkap mencakup empat status berbeda (`pending`, `dp`, `lunas`, dan `batal`) milik satu akun uji (`rudi@example.com`) untuk kamar `101` sampai `104`. File ini tidak didaftarkan di `DatabaseSeeder.php`, melainkan dirancang untuk dijalankan manual (`php artisan db:seed --class=ReservasiSeeder`) sesudah `KamarSeeder` berjalan ketika developer ingin menguji tampilan tabel reservasi admin, detail pembayaran, dan alur konfirmasi.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, impor model & Carbon, serta pembukaan `run()`
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\User;
use App\Models\Kamar;
use App\Models\Reservasi;
use Illuminate\Support\Facades\Hash;
use Carbon\Carbon;

class ReservasiSeeder extends Seeder
{
    public function run(): void
    {
```
- Arti: Mendeklarasikan `ReservasiSeeder` dan mengimpor tiga model (`User`, `Kamar`, `Reservasi`), facade `Hash`, serta `Carbon\Carbon` untuk perhitungan tanggal mulai dan selesai reservasi.
- Fungsi: Menyediakan akses ORM untuk membuat user uji, mencari empat unit kamar, dan menyisipkan empat transaksi reservasi.
- Kegunaan: Alat bantu cepat mengisi berbagai status reservasi saat pengujian lokal UI maupun fitur filter status.
- Manfaat & Dampak: Semua operasi lewat Eloquent sehingga timestamps dan casting atribut pada model `User` dan `Reservasi` aktif berjalan.

#### Baris 16-35: Pembuatan akun dummy Rudi Gunawan dan pengambilan 4 kamar lantai 1
```php
        // 1. Create a dummy tenant user
        $user = User::updateOrCreate(
            ['email' => 'rudi@example.com'],
            [
                'nama' => 'Rudi Gunawan',
                'password' => Hash::make('password123'),
                'no_hp' => '081234567895',
                'role' => 'penyewa',
                'is_active' => 1,
                'require_password_change' => false,
            ]
        );

        $kamar101 = Kamar::where('nomor_kamar', '101')->first();
        $kamar102 = Kamar::where('nomor_kamar', '102')->first();
        $kamar103 = Kamar::where('nomor_kamar', '103')->first();
        $kamar104 = Kamar::where('nomor_kamar', '104')->first();

        $now = Carbon::now();
```
- Arti: Membuat atau memperbarui akun penyewa dummy `'Rudi Gunawan'` (`rudi@example.com` / `password123`), lalu mengambil empat record kamar (`101`, `102`, `103` bertipe VIP dan `104` bertipe Deluxe) serta menyimpan tanggal/waktu saat ini ke `$now`.
- Fungsi: Menyiapkan ID relasi (`$user->id` dan `$kamar10x->id`) serta acuan tanggal dinamis agar tanggal reservasi selalu relevan dengan waktu eksekusi seeder.
- Kegunaan: Menghubungkan empat reservasi uji ke kamar nyata hasil `KamarSeeder` dan satu user uji terpisah.
- Manfaat & Dampak: Baris 29-32 tidak memakai `firstOrFail()` maupun pengecekan null; jika `KamarSeeder` belum pernah dijalankan (atau kamar `101`-`104` sudah dihapus), baris-baris selanjutnya langsung melempar error PHP `Attempt to read property "id" on null`.

#### Baris 36-74: Reservasi berstatus `pending` (`101`) dan `dp` (`102`) dengan skema DP 30%
```php
        // 2. Pending Reservation
        Reservasi::updateOrCreate(
            ['order_id' => 'RSV-PENDING-RUDI'],
            [
                'user_id' => $user->id,
                'kamar_id' => $kamar101->id,
                'tipe_sewa' => 'bulanan',
                'tanggal_mulai' => $now->toDateString(),
                'tanggal_selesai' => $now->copy()->addMonth()->toDateString(),
                'durasi' => 1,
                'total_harga' => 1400000,
                'status' => 'pending',
                'metode_pembayaran' => 'midtrans',
                'is_dp' => true,
                'nominal_dp' => 420000,
                'nominal_sisa' => 980000,
                'catatan_user' => 'Mohon infokan jika kamar sudah siap ditempati.',
            ]
        );

        // 3. DP Paid Reservation
        Reservasi::updateOrCreate(
            ['order_id' => 'RSV-DP-RUDI'],
            [
                'user_id' => $user->id,
                'kamar_id' => $kamar102->id,
                'tipe_sewa' => 'bulanan',
                'tanggal_mulai' => $now->toDateString(),
                'tanggal_selesai' => $now->copy()->addMonth()->toDateString(),
                'durasi' => 1,
                'total_harga' => 1400000,
                'status' => 'dp',
                'metode_pembayaran' => 'midtrans',
                'is_dp' => true,
                'nominal_dp' => 420000,
                'nominal_sisa' => 980000,
                'catatan_user' => 'Saya sudah membayar DP lewat Midtrans, terima kasih.',
            ]
        );
```
- Arti: Membuat dua reservasi kamar VIP (`101` dan `102`) berdurasi 1 bulan seharga Rp1.400.000 dengan metode `midtrans` dan opsi `is_dp => true` (DP 30% = Rp420.000, sisa Rp980.000): yang pertama berstatus `pending` (`RSV-PENDING-RUDI`) dan yang kedua berstatus `dp` (`RSV-DP-RUDI`).
- Fungsi: Menyimpan atau memperbarui data secara idempoten dengan kunci unik `order_id`, memakai `$now->copy()->addMonth()` agar `$now` tidak termutasi dan memenuhi `CHECK` constraint `tanggal_selesai >= tanggal_mulai`.
- Kegunaan: Menguji tampilan status menunggu pembayaran dan status DP lunas (siap pelunasan sisa/konfirmasi oleh admin) pada halaman kelola reservasi.
- Manfaat & Dampak: Nilai `total_harga` (1.400.000), `nominal_dp` (420.000), dan `nominal_sisa` (980.000) konsisten secara aritmetika (`420.000 + 980.000 = 1.400.000`) dan semuanya non-negatif sehingga lolos seluruh `CHECK` constraint database.

#### Baris 76-116: Reservasi berstatus `lunas` (`103`) dan `batal` (`104`)
```php
        // 4. Lunas (Fully Paid) Reservation
        Reservasi::updateOrCreate(
            ['order_id' => 'RSV-LUNAS-RUDI'],
            [
                'user_id' => $user->id,
                'kamar_id' => $kamar103->id,
                'tipe_sewa' => 'bulanan',
                'tanggal_mulai' => $now->toDateString(),
                'tanggal_selesai' => $now->copy()->addMonth()->toDateString(),
                'durasi' => 1,
                'total_harga' => 1400000,
                'status' => 'lunas',
                'metode_pembayaran' => 'midtrans',
                'is_dp' => false,
                'nominal_dp' => 0,
                'nominal_sisa' => 0,
                'catatan_user' => 'Saya membayar lunas langsung lunas penuh.',
            ]
        );

        // 5. Batal (Cancelled) Reservation
        Reservasi::updateOrCreate(
            ['order_id' => 'RSV-BATAL-RUDI'],
            [
                'user_id' => $user->id,
                'kamar_id' => $kamar104->id,
                'tipe_sewa' => 'bulanan',
                'tanggal_mulai' => $now->toDateString(),
                'tanggal_selesai' => $now->copy()->addMonth()->toDateString(),
                'durasi' => 1,
                'total_harga' => 950000,
                'status' => 'batal',
                'metode_pembayaran' => 'cash',
                'is_dp' => false,
                'nominal_dp' => 0,
                'nominal_sisa' => 0,
                'catatan_user' => 'Saya ingin membatalkan sewa karena ada dinas luar kota.',
            ]
        );
    }
}
```
- Arti: Membuat dua reservasi lagi: `RSV-LUNAS-RUDI` untuk kamar VIP `103` (Rp1.400.000, `status => 'lunas'`, `metode_pembayaran => 'midtrans'`, tanpa DP sehingga `nominal_dp` dan `nominal_sisa` bernilai 0) serta `RSV-BATAL-RUDI` untuk kamar Deluxe `104` (Rp950.000, `status => 'batal'`, `metode_pembayaran => 'cash'`).
- Fungsi: Melengkapi empat variasi status utama reservasi sekaligus memvariasikan metode pembayaran (`midtrans` dan `cash`) dengan upsert berbasis `order_id`.
- Kegunaan: Memudahkan developer dan QA memverifikasi badge warna status, tombol aksi konfirmasi/batal, serta perhitungan filter di dashboard admin tanpa harus mengetik form booking berulang kali.
- Manfaat & Dampak: Menggunakan `updateOrCreate` berdasarkan `order_id` membuat seeder ini idempoten saat dijalankan berkali-kali. Perhatikan bahwa seeder ini tidak mengubah kolom `status` pada tabel `kamar` (`101`-`104` tetap `tersedia`) dan belum menyertakan skenario status kelima (`dikonfirmasi`), sehingga alur konfirmasi menjadi penyewa aktif tetap perlu diuji lewat tombol admin atau test otomatis.

**Catatan Baris Kritis**
- Baris 29-32 dan 41, 61, 81, 101: Tidak ada pengecekan apakah `$kamar101` hingga `$kamar104` benar-benar ada sebelum mengakses `->id`. Menjalankan seeder ini sebelum `KamarSeeder` langsung memicu fatal error null property access.
- Baris 18-22: Akun dummy dengan sandi lemah (`password123`) hanya ditujukan untuk lingkungan pengembangan/pengujian lokal, bukan server produksi.

---
## `database/factories/UserFactory.php` (82 baris)

**Konteks File**
Ini adalah satu-satunya model factory di direktori `database/factories/`, yang dipasangkan langsung dengan trait `HasFactory` pada `App\Models\User`. Factory ini menjadi tulang punggung pembuatan data user dummy pada feature test dan unit test PHPUnit di proyek `asri-boarding-house`, lengkap dengan empat state modifier untuk mensimulasikan skenario otorisasi admin, akun nonaktif, kewajiban ganti password saat login pertama, serta user dengan profil biodata belum lengkap.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, impor, anotasi generik, dan cache statis `$password`
```php
<?php

namespace Database\Factories;

use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Facades\Hash;

/**
 * @extends Factory<User>
 */
class UserFactory extends Factory
{
    /**
     * The current password being used by the factory.
     */
    protected static ?string $password;
```
- Arti: Mendeklarasikan `UserFactory` pada namespace `Database\Factories`, mengimpor model `User`, kelas dasar `Factory`, dan `Hash`, menyertakan PHPDoc `@extends Factory<User>` untuk bantuan static analysis/IDE, serta menyiapkan properti statis nullable `$password`.
- Fungsi: Properti `protected static ?string $password` menyimpan hasil hash Bcrypt dari string `'password'` di memori selama satu siklus eksekusi PHP agar tidak perlu dihitung ulang berulang kali.
- Kegunaan: Mempercepat eksekusi test suite secara nyata ketika puluhan atau ratusan pengujian memanggil `User::factory()->create()`.
- Manfaat & Dampak: Hashing Bcrypt sengaja dibuat lambat oleh desain keamanannya; tanpa cache properti statis ini, pembuatan 100 user di test akan menjalankan Bcrypt 100 kali dan memperlambat waktu tunggu test secara drastis.

#### Baris 19-38: Method `definition()` sebagai kondisi bawaan user penyewa aktif
```php
    /**
     * Define the model's default state.
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'nama' => fake()->name(),
            'email' => fake()->unique()->safeEmail(),
            'no_hp' => fake()->unique()->numerify('08##########'),
            'nik' => fake()->unique()->numerify('################'),
            'nama_wali' => fake()->name(),
            'no_wali' => fake()->numerify('08##########'),
            'role' => User::ROLE_PENYEWA,
            'password' => static::$password ??= Hash::make('password'),
            'is_active' => 1,
            'require_password_change' => false,
        ];
    }
```
- Arti: Menghasilkan satu set lengkap atribut default user ber-role `User::ROLE_PENYEWA` yang aktif dan profilnya sudah terisi penuh: `nama`, `email` unik berdomain aman, `no_hp` 12 digit unik berawalan `08`, `nik` 16 digit unik, `nama_wali`, `no_wali`, `password` ter-hash `'password'` dengan operator null-coalescing assignment (`??=`), `is_active => 1`, dan `require_password_change => false`.
- Fungsi: Setiap kali test memanggil `User::factory()->make()` atau `create()`, Laravel menjalankan method ini untuk membentuk array data sesuai skema final tabel `users` (termasuk tiga kolom profil tambahan dari migrasi `2026_07_11_134300`).
- Kegunaan: Memungkinkan setiap test langsung mendapatkan akun penyewa valid yang lolos validasi kelengkapan profil, lolos unique index `active_email`/`active_no_hp`/`active_nik`, dan bisa langsung login dengan password `'password'`.
- Manfaat & Dampak: Penggunaan `fake()->unique()` pada `email`, `no_hp`, dan `nik` selaras dengan tiga unique constraint virtual di tabel `users`, sedangkan `numerify('################')` menghasilkan tepat 16 digit angka sesuai format KTP Indonesia. Perlu diperhatikan: jika sebuah test mengubah driver/rounds hashing di tengah jalan, `static::$password` tetap menyimpan hash lama sampai proses PHP berakhir.

#### Baris 40-58: State modifier `admin()` dan `inactive()`
```php
    /**
     * State untuk user dengan role Admin.
     */
    public function admin(): static
    {
        return $this->state(fn (array $attributes) => [
            'role' => User::ROLE_ADMIN,
        ]);
    }

    /**
     * State untuk user nonaktif.
     */
    public function inactive(): static
    {
        return $this->state(fn (array $attributes) => [
            'is_active' => 0,
        ]);
    }
```
- Arti: Mendefinisikan dua method fluent state: `admin()` menimpa `role` menjadi konstanta `User::ROLE_ADMIN`, sedangkan `inactive()` mengubah `is_active` menjadi `0`.
- Fungsi: Memanfaatkan `$this->state(...)` milik Laravel Factory untuk memodifikasi sebagian atribut secara composable tanpa harus mengulang seluruh definisi array.
- Kegunaan: Dipakai di feature test seperti `User::factory()->admin()->create()` untuk menguji rute `/admin/*` dan middleware hak akses, serta `User::factory()->inactive()->create()` untuk memastikan akun yang dinonaktifkan ditolak saat login.
- Manfaat & Dampak: Merujuk konstanta `User::ROLE_ADMIN` dan `User::ROLE_PENYEWA` (bukan string mentah `'admin'`) mencegah typo halus apabila nilai role suatu saat direfaktor. Return type `: static` juga menjaga chaining lanjutan (misalnya `->admin()->inactive()`) tetap terbaca jelas oleh IDE.

#### Baris 60-82: State modifier `requirePasswordChange()` dan `incompleteProfile()`
```php
    /**
     * State untuk user yang diwajibkan mengubah password pada login pertama.
     */
    public function requirePasswordChange(): static
    {
        return $this->state(fn (array $attributes) => [
            'require_password_change' => true,
        ]);
    }

    /**
     * State untuk user dengan profil belum lengkap (no_hp, NIK, nama_wali kosong).
     */
    public function incompleteProfile(): static
    {
        return $this->state(fn (array $attributes) => [
            'no_hp' => null,
            'nik' => null,
            'nama_wali' => null,
            'no_wali' => null,
        ]);
    }
}
```
- Arti: Menambahkan dua state khusus lagi: `requirePasswordChange()` menyetel flag `require_password_change` ke `true`, dan `incompleteProfile()` mengosongkan keempat field biodata tambahan (`no_hp`, `nik`, `nama_wali`, `no_wali`) menjadi `null`.
- Fungsi: Menimpa atribut bawaan factory untuk dua alur bisnis penting Asri Boarding House.
- Kegunaan: `requirePasswordChange()` dipakai menguji redirect paksa ke halaman ganti password bagi akun penyewa baru buatan admin, sementara `incompleteProfile()` menguji proteksi halaman reservasi atau profil ketika user baru mendaftar dan belum melengkapi nomor HP, NIK, maupun kontak wali.
- Manfaat & Dampak: Karena `no_hp`, `nik`, `nama_wali`, dan `no_wali` seluruhnya didefinisikan `nullable()` di database, memanggil `incompleteProfile()` berkali-kali dalam satu test tidak pernah melanggar unique index `uq_users_active_no_hp` maupun `uq_users_active_nik` sebab nilai `NULL` diizinkan muncul berulang pada kolom unik SQL.

**Catatan Baris Kritis**
- Baris 28-30: `fake()->unique()` pada `email`, `no_hp`, dan `nik` mencegah tabrakan unique constraint saat membuat banyak user sekaligus di test, namun pada test yang menghasilkan ribuan user dalam satu proses bisa memicu `OverflowException` apabila ruang unik Faker tidak di-reset.
- Baris 34: Password bawaan `'password'` hanya aman karena factory ini semata-mata digunakan untuk testing otomatis dan tidak pernah dipakai untuk provisioning akun produksi.

