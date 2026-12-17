# Bedah kode folder `public/`

Folder `public/` adalah satu-satunya direktori yang boleh diekspos sebagai document root web server (Apache/XAMPP atau Nginx). Di luar aset statis, gambar, dan hasil kompilasi Vite (`public/build/`, `public/images/`, `favicon.ico`, `hero-dummy.png`) yang memang tidak dibedah di sini, hanya ada tiga file kode/konfigurasi yang mengatur bagaimana setiap request dari internet masuk ke Laravel: `public/index.php` (60 baris), `public/.htaccess` (25 baris), dan `public/robots.txt` (3 baris).

---

## `public/index.php` (60 baris)

**Konteks File**
File ini bertindak sebagai Front Controller PHP tunggal untuk seluruh request HTTP yang tidak mengarah ke file statis fisik. Setelah Apache (melalui `.htaccess`) meneruskan URL ke sini, file ini menyalakan autoloader Composer, memanggil `bootstrap/app.php`, lalu menyerahkan request ke kernel Laravel. Versi di `asri-boarding-house` sudah dimodifikasi dari bawaan Laravel dengan menambahkan handler fatal error yang rapi agar pesan error mentah PHP tidak bocor ke browser.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Import class dan penanda waktu mulai request
```php
<?php

use Illuminate\Foundation\Application;
use Illuminate\Http\Request;

if (!defined('LARAVEL_START')) {
    define('LARAVEL_START', microtime(true));
}
```
- Arti: Baris 3-4 mengimpor class `Application` dan `Request`. Baris 6-8 mengecek apakah konstanta `LARAVEL_START` sudah ada; kalau belum, diisi timestamp presisi mikrodetik saat eksekusi dimulai.
- Fungsi: `microtime(true)` mencatat angka float waktu mulai request di awal siklus PHP. Pengecekan `!defined(...)` mencegah warning PHP apabila skrip ini di-include lebih dari sekali pada skenario tertentu.
- Kegunaan: Menjadi titik acuan awal ketika developer atau tool debugging menghitung berapa lama satu request di `asri-boarding-house` diproses dari masuknya HTTP hingga selesai dirender.
- Manfaat & Dampak: Memberikan angka durasi eksekusi yang akurat sejak sebelum Composer autoload dimuat. Kalau dihapus, aplikasi tetap jalan, tetapi metrik durasi internal Laravel yang membaca `LARAVEL_START` akan kehilangan titik awal pengukuran.

#### Baris 10-29: Closure helper `$terminateWithError` untuk menangani fatal error booting
```php
/**
 * Helper closure to handle fatal bootstrap and execution errors gracefully (DRY).
 *
 * @param string $message
 * @param \Throwable|null $exception
 * @return void
 */
$terminateWithError = static function (string $message, ?\Throwable $exception = null): void {
    if ($exception !== null) {
        error_log((string) $exception);
    }

    if (!headers_sent()) {
        http_response_code(500);
        header('Content-Type: text/plain; charset=utf-8');
    }

    echo $message;
    exit(1);
};
```
- Arti: Mendefinisikan fungsi anonim statis bernama `$terminateWithError` yang menerima pesan error teks dan objek exception opsional untuk mencatat error ke log server, mengirim status HTTP 500 polos, mencetak pesan aman, lalu menghentikan proses PHP.
- Fungsi: Ketika dipanggil dengan exception, baris 18-20 menulis stack trace lengkap ke log error PHP (`error_log`) tanpa menampilkannya ke pengunjung. Baris 22-25 memastikan header HTTP 500 dan `text/plain` hanya dikirim kalau output belum telanjur terkirim ke browser. Baris 27-28 menampilkan pesan singkat dan keluar dengan kode exit `1`.
- Kegunaan: Dipakai ulang (DRY) pada tiga titik gagal kritis di bawahnya: saat `vendor/autoload.php` tidak ada, saat `bootstrap/app.php` hilang, atau saat `handleRequest()` melempar exception yang tidak tertangkap oleh Laravel sendiri.
- Manfaat & Dampak: Mencegah kebocoran path direktori server, kredensial, atau trace fatal PHP ke layar pengunjung ketika server salah deploy atau folder `vendor/` lupa diinstal. Tanpa helper ini, error awal sebelum Laravel menyala akan mencetak fatal error PHP bawaan atau layar putih kosong dengan kode status 200.

#### Baris 31-39: Penentuan path inti dan pengecekan mode maintenance
```php
// Determine paths to critical files
$maintenancePath = __DIR__ . '/../storage/framework/maintenance.php';
$autoloadPath = __DIR__ . '/../vendor/autoload.php';
$bootstrapPath = __DIR__ . '/../bootstrap/app.php';

// Determine if the application is in maintenance mode...
if (file_exists($maintenancePath)) {
    require $maintenancePath;
}
```
- Arti: Menyimpan path absolut tiga file penting relatif terhadap folder `public/` ke variabel, lalu mengecek apakah file penanda mode maintenance tersedia.
- Fungsi: Jika admin menjalankan `php artisan down`, Laravel membuat file `storage/framework/maintenance.php`. Baris 37-39 langsung memuat file tersebut sebelum Composer dan Laravel sempat jalan, sehingga request segera dibalas dengan respons 503 Maintenance Mode.
- Kegunaan: Memungkinkan maintenance situs Asri Boarding House (misalnya saat migrasi database atau deploy update pembayaran) berlangsung aman tanpa ada transaksi masuk di tengah jalan, sambil tetap menghemat memori karena framework tidak perlu booting penuh.
- Manfaat & Dampak: Penempatan cek maintenance sebelum `vendor/autoload.php` membuat situs tetap bisa menampilkan halaman maintenance meskipun folder `vendor/` sedang diperbarui lewat `composer install`. Jika blok ini dihapus, perintah `php artisan down` tidak akan memutus request di gerbang terdepan.

#### Baris 41-50: Pemuatan Composer autoloader dan validasi keberadaan `bootstrap/app.php`
```php
// Register the Composer autoloader...
if (!file_exists($autoloadPath)) {
    $terminateWithError('Error: Composer autoloader not found. Please run "composer install".');
}
require $autoloadPath;

// Bootstrap Laravel and handle the request...
if (!file_exists($bootstrapPath)) {
    $terminateWithError('Error: Laravel bootstrap file not found. Please verify your installation.');
}
```
- Arti: Mengecek apakah `vendor/autoload.php` ada; jika hilang, proses langsung dihentikan lewat `$terminateWithError`. Bila ada, file autoloader dimuat, lalu dilakukan pengecekan yang sama untuk `bootstrap/app.php`.
- Fungsi: `require $autoloadPath` mendaftarkan fungsi autoloading PSR-4 dari `composer.json` sehingga seluruh class `App\*` dan library di `vendor/` bisa dimuat otomatis saat dipanggil. Dua blok `if (!file_exists(...))` memberi pesan diagnostik yang jelas jika instalasi belum lengkap.
- Kegunaan: Menyalakan sistem pemuatan class untuk seluruh proyek Laravel sekaligus memberi petunjuk cepat saat setup proyek baru di XAMPP lokal atau server hosting.
- Manfaat & Dampak: Memastikan kegagalan deploy langsung mengeluarkan status HTTP 500 dengan pesan terarah, bukannya PHP Fatal Error mentah. Jika `require $autoloadPath` dihapus, semua class Laravel (`Application`, `Request`, controller, model) tidak akan dikenali sama sekali.

#### Baris 52-60: Booting Laravel dan eksekusi siklus request
```php
/** @var Application $app */
$app = require_once $bootstrapPath;

try {
    $app->handleRequest(Request::capture());
} catch (\Throwable $e) {
    $terminateWithError('Fatal Error: Failed to handle the incoming request.', $e);
}
```
- Arti: Memuat objek aplikasi hasil rakitan `bootstrap/app.php` ke variabel `$app`, menangkap request HTTP dari variabel global PHP (`$_GET`, `$_POST`, `$_COOKIE`, `$_SERVER`, `$_FILES`), lalu menyuruh Laravel memprosesnya di dalam blok `try/catch`.
- Fungsi: `Request::capture()` membungkus seluruh data request mentah menjadi objek `Illuminate\Http\Request`. Method `$app->handleRequest(...)` menjalankan seluruh pipeline kernel HTTP (global middleware, routing, controller, view, dan pengiriman response ke browser). Apabila terjadi kegagalan tingkat sangat rendah yang lolos dari exception handler Laravel, blok `catch (\Throwable $e)` menangkapnya lalu mencatatnya lewat `$terminateWithError`.
- Kegunaan: Menjadi baris eksekusi aktual untuk setiap halaman, form, AJAX, dan webhook di `asri-boarding-house`.
- Manfaat & Dampak: Blok `try/catch` terluar ini bertindak sebagai jaring pengaman terakhir bila error terjadi pada komponen inti seperti kerusakan file `.env` atau masalah koneksi di fase sangat awal. Kalau baris 56 dihapus, browser hanya akan menerima respons kosong untuk seluruh URL.

**Catatan Baris Kritis**
- Baris 17-29 & 55-59: Pesan yang dicetak ke browser sengaja dibikin generik (`Fatal Error: Failed to handle the incoming request.`), sementara detail `$e` diarahkan ke `error_log()`. Jangan mengubah baris 27 untuk ikut mencetak `$exception->getMessage()` karena berpotensi membocorkan kredensial database atau server key Midtrans ke publik.
- Baris 37-39: Posisi pengecekan `maintenance.php` harus tetap berada sebelum `require $autoloadPath` agar mode `php artisan down` tetap bekerja saat update Composer berlangsung.

---

## `public/.htaccess` (25 baris)

**Konteks File**
File konfigurasi khusus web server Apache (dipakai langsung di lingkungan XAMPP lokal maupun hosting berbasis Apache/LiteSpeed). Aturan di dalamnya mengarahkan semua URL rapi (clean URLs) ke `public/index.php`, meneruskan header autentikasi penting ke PHP, dan melarang orang melihat daftar isi folder.

### Bedah Per Baris / Blok Kode

#### Baris 1-6: Aktivasi modul rewrite dan penguncian opsi direktori
```apache
<IfModule mod_rewrite.c>
    <IfModule mod_negotiation.c>
        Options -MultiViews -Indexes
    </IfModule>

    RewriteEngine On
```
- Arti: Mengecek apakah modul `mod_rewrite` Apache aktif sebelum menjalankan seluruh aturan di dalamnya. Di bagian atasnya, mematikan fitur `MultiViews` dan `Indexes` jika modul negosiasi konten aktif, lalu menyalakan mesin penulisan ulang URL.
- Fungsi: `-Indexes` mencegah Apache menampilkan daftar file otomatis bila pengunjung membuka folder tanpa file `index` (misalnya `/images/`). `-MultiViews` mematikan tebakan otomatis Apache terhadap ekstensi file yang sering bentrok dengan nama route Laravel. `RewriteEngine On` mengaktifkan semua aturan `RewriteCond` dan `RewriteRule` di bawahnya.
- Kegunaan: Mengamankan direktori `public/` di XAMPP dan hosting Apache sekaligus memastikan URL seperti `/kamar`, `/fasilitas`, atau `/galeri` tidak bentrok dengan nama subfolder fisik di `public/`.
- Manfaat & Dampak: Tanpa `-Indexes`, siapa saja bisa mengintip seluruh daftar foto dan aset di folder publik. Tanpa `-MultiViews`, URL route yang kebetulan mirip nama folder atau file statis bisa dibalas 404 atau konten yang salah oleh Apache sebelum sempat menyentuh Laravel.

#### Baris 8-14: Penerusan header `Authorization` dan `X-XSRF-Token` ke PHP
```apache
    # Handle Authorization Header
    RewriteCond %{HTTP:Authorization} .
    RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]

    # Handle X-XSRF-Token Header
    RewriteCond %{HTTP:x-xsrf-token} .
    RewriteRule .* - [E=HTTP_X_XSRF_TOKEN:%{HTTP:X-XSRF-Token}]
```
- Arti: Jika request membawa header `Authorization` atau `X-XSRF-Token` yang tidak kosong (`.` berarti minimal satu karakter), salin nilainya ke variabel lingkungan Apache `HTTP_AUTHORIZATION` dan `HTTP_X_XSRF_TOKEN` tanpa mengubah URL (`-`).
- Fungsi: Beberapa konfigurasi Apache + PHP-FPM/FastCGI membuang header `Authorization` dan header XSRF kustom demi keamanan default CGI. Dua pasang aturan ini menyuntikkan kembali nilai header tersebut ke `$_SERVER` agar bisa dibaca oleh `Request::capture()`.
- Kegunaan: Memastikan autentikasi Bearer token (`auth:sanctum` pada `GET /api/user`) dan request AJAX Axios/fetch yang membawa header `X-XSRF-Token` (seperti live chat, polling, dan submit form dinamis) tetap lolos validasi di server Apache.
- Manfaat & Dampak: Kalau baris 9-10 dihapus, endpoint berproteksi token Bearer di Apache/FastCGI bisa selalu membalas 401 Unauthenticated meski klien sudah mengirim token valid. Jika baris 13-14 dihapus, request AJAX yang mengandalkan cookie XSRF bisa ditolak dengan 419.

#### Baris 16-19: Normalisasi garis miring penutup (trailing slash)
```apache
    # Redirect Trailing Slashes If Not A Folder...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_URI} (.+)/$
    RewriteRule ^ %1 [L,R=301]
```
- Arti: Jika alamat yang diminta bukan folder fisik di disk (`!-d`) dan diakhiri garis miring `/`, alihkan permanen (HTTP 301) ke alamat yang sama tanpa garis miring di ujungnya (`%1`). Flag `L` menghentikan pemrosesan aturan lanjutan pada siklus itu.
- Fungsi: Browser atau crawler yang mengakses `/kamar/` langsung diarahkan ke `/kamar`.
- Kegunaan: Menjaga konsistensi URL halaman publik `asri-boarding-house` (`/fasilitas`, `/galeri`, `/faq`, `/kamar/{id}`) agar tidak dianggap sebagai dua URL berbeda oleh mesin pencari dan router.
- Manfaat & Dampak: Menghindari duplikasi URL SEO dan inkonsistensi rute. Namun perlu diingat bahwa redirect 301 pada request POST akan diubah browser menjadi GET, sehingga semua form dan endpoint API (seperti webhook Midtrans) harus selalu memanggil URL tanpa garis miring di akhir.

#### Baris 21-25: Pengalihan semua request non-fisik ke Front Controller
```apache
    # Send Requests To Front Controller...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^ index.php [L]
</IfModule>
```
- Arti: Jika path yang diminta bukan direktori fisik (`!-d`) dan bukan file fisik (`!-f`), kirim seluruh request tersebut ke `index.php` lalu berhenti memproses aturan lain (`[L]`).
- Fungsi: File statis seperti gambar kamar di `public/storage/` atau bundle CSS/JS di `public/build/` dilayani langsung oleh Apache dengan cepat tanpa menyalakan PHP. Sementara semua rute dinamis Laravel (`/admin/dashboard`, `/api/midtrans/callback`, `/kamar/1`) dialihkan masuk ke `public/index.php`.
- Kegunaan: Menjadi syarat mutlak agar seluruh routing Laravel 12 berjalan bersih tanpa harus mengetik `/index.php/...` di setiap URL.
- Manfaat & Dampak: Mempertahankan performa tinggi untuk file statis sekaligus mengaktifkan clean URL di seluruh aplikasi. Jika blok ini dihapus atau `mod_rewrite` mati di Apache, hanya halaman beranda `/` yang bisa dibuka dan seluruh halaman lain langsung mengembalikan 404 Not Found dari Apache.

**Catatan Baris Kritis**
- Baris 3: Menghapus `-Indexes` langsung membuka celah directory listing pada folder publik di server Apache.
- Baris 9-14: Penting dipertahankan saat deploy ke cPanel/shared hosting berbasis Apache + FastCGI agar header `Authorization` dan `X-XSRF-Token` tidak terpotong di tengah jalan.
- Baris 22-24: Jika file `.htaccess` ini terhapus atau terabaikan karena `AllowOverride None` di konfigurasi VirtualHost Apache, seluruh rute selain `/` akan lumpuh (404).

---

## `public/robots.txt` (3 baris)

**Konteks File**
File standar protokol pemindaian mesin pencari (Robots Exclusion Protocol) yang dibaca oleh bot seperti Googlebot di alamat `/robots.txt`.

### Bedah Per Baris / Blok Kode

#### Baris 1-3: Aturan izin crawling mesin pencari
```text
User-agent: *
Disallow:
```
- Arti: Berlaku untuk seluruh bot mesin pencari (`*`), dan daftar jalur terlarang (`Disallow:`) dibiarkan kosong.
- Fungsi: Memberi tahu crawler bahwa seluruh halaman publik yang dapat diakses tanpa login boleh diindeks oleh mesin pencari.
- Kegunaan: Membantu halaman landing kos, daftar kamar, galeri, fasilitas, testimoni, dan FAQ Asri Boarding House muncul di hasil pencarian Google tanpa terblokir.
- Manfaat & Dampak: Praktis untuk SEO halaman promosi kos. Meski begitu, karena tidak ada baris `Disallow: /admin` atau `Disallow: /penyewa`, halaman login portal tetap berpotensi ikut terindeks oleh Google (halaman di balik login sendiri tetap aman karena membalas redirect ke login, bukan konten sensitif).

**Catatan Baris Kritis**
- File ini murni konfigurasi standar publik tanpa jalur eksekusi kode; di production, bisa dipertimbangkan menambahkan `Disallow: /admin/` dan `Disallow: /penyewa/` apabila tidak ingin halaman login portal muncul di hasil pencarian publik.
