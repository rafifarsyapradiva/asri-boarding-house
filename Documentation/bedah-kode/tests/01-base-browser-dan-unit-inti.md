[Kembali ke indeks master tests/](../kode-tests.md)

# Bedah kode `tests/` klaster 01: base TestCase, browser test, dan 19 unit test inti

Klaster pertama di folder `tests/` ini mencakup 21 file: satu kelas induk `Tests\TestCase`, satu pengujian UX tombol WhatsApp di `tests/Browser/`, dan 19 file unit test di level root `tests/Unit/`. Berdasarkan konfigurasi `phpunit.xml`, Laravel menjalankan test dengan `APP_ENV=testing`, database SQLite in-memory (`:memory:`), cache dan session `array`, serta queue `sync`, sementara direktori `tests/Browser` digabung ke dalam testsuite `Feature`.

## `tests/TestCase.php` (38 baris)

**Konteks File**
File ini menjadi kelas dasar abstrak bagi hampir seluruh test Laravel di `asri-boarding-house`, mulai dari `tests/Feature`, `tests/Browser`, sampai mayoritas file di `tests/Unit` (kecuali tiga unit test murni yang langsung mewarisi `PHPUnit\Framework\TestCase`). Setiap kali satu method test dimulai, `setUp()` di sini mereset cache, mengisi otomatis kolom wajib `User` yang kosong, dan memblokir seluruh request HTTP keluar ke API Fonnte agar tidak ada pesan WhatsApp sungguhan yang terkirim ke nomor fisik.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace, import kelas induk, dan deklarasi kelas abstrak
```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

abstract class TestCase extends BaseTestCase
{
```
- Arti: Membuka skrip PHP di namespace `Tests`, mengimpor `TestCase` bawaan Laravel dengan alias `BaseTestCase`, lalu mendefinisikan kelas abstrak `TestCase` yang mewarisinya.
- Fungsi: Menyatukan seluruh helper pengujian HTTP, database, event, dan container Laravel ke satu titik warisan, sementara kata kunci `abstract` mencegah PHPUnit menganggap file ini sebagai test suite yang bisa dieksekusi langsung.
- Kegunaan: Memberi satu tempat terpusat agar konfigurasi awal pengujian milik proyek ini otomatis berlaku untuk semua subclass tanpa harus disalin berulang kali.
- Manfaat & Dampak: Alias `BaseTestCase` mencegah tabrakan nama kelas yang sama-sama bernama `TestCase`. Kalau kata kunci `abstract` dihapus, PHPUnit bakal melaporkan peringatan karena kelas ini tidak memiliki satu pun method test.

#### Baris 9-15: Bootstrap induk dan pembersihan dua lapis cache
```php
    protected function setUp(): void
    {
        parent::setUp();

        \Illuminate\Support\Facades\Cache::flush();
        \App\Models\Setting::clearRequestCache();
```
- Arti: Menimpa lifecycle hook `setUp()` milik PHPUnit/Laravel, menjalankan setup bawaan terlebih dahulu, lalu mengosongkan cache facade dan cache statis per-request pada model `Setting`.
- Fungsi: `parent::setUp()` mem-boot instance aplikasi Laravel baru untuk satu skenario test; setelah itu `Cache::flush()` menghapus seluruh entri store cache (default `array` di `phpunit.xml`), dan `Setting::clearRequestCache()` mereset salinan cache in-memory di dalam kelas `Setting`.
- Kegunaan: Mencegah nilai pengaturan kos atau hasil query yang sempat di-cache di satu method test ikut terbawa ke method test berikutnya yang berjalan dalam proses PHP yang sama.
- Manfaat & Dampak: Memanggil `parent::setUp()` duluan wajib karena facade `Cache` butuh container aplikasi yang sudah siap. Tanpa `Setting::clearRequestCache()`, perubahan tabel `settings` di test sebelumnya bisa membekas dan memicu kegagalan acak yang bergantung pada urutan eksekusi test.

#### Baris 16-29: Pengisian otomatis kolom wajib model `User`
```php
        \App\Models\User::creating(function ($user) {
            if (empty($user->no_hp)) {
                $user->no_hp = '08' . rand(1000000000, 9999999999);
            }
            if (empty($user->nik)) {
                $user->nik = rand(1000000000000000, 9999999999999999);
            }
            if (empty($user->nama_wali)) {
                $user->nama_wali = 'Test Wali';
            }
            if (empty($user->no_wali)) {
                $user->no_wali = '08' . rand(1000000000, 9999999999);
            }
        });
```
- Arti: Mendaftarkan listener event Eloquent `creating` pada `User` untuk mengisi `no_hp`, `nik`, `nama_wali`, dan `no_wali` dengan nilai dummy setiap kali kolom tersebut kosong saat proses simpan data baru.
- Fungsi: Sebelum perintah `INSERT` ke tabel `users` dieksekusi, closure ini memeriksa keempat atribut memakai `empty()`. Jika kosong, nomor HP dan nomor wali diberi string 12 digit berawalan `08`, `nik` diberi angka acak 16 digit, dan `nama_wali` diisi `'Test Wali'`.
- Kegunaan: Memudahkan file test seperti `UserTest` dan `ReservasiServiceTest` memanggil `User::create()` cukup dengan kolom yang relevan (misalnya `nama`, `email`, `password`) tanpa terganjal constraint `NOT NULL` pada skema database `users`.
- Manfaat & Dampak: Test menjadi ringkas dan tetap mengetes jalur penyimpanan Eloquent. Risikonya, test tidak pernah menguji apakah skema database menolak `User` tanpa keempat kolom tersebut, karena hook ini diam-diam menutup kekosongan sebelum menyentuh SQLite.

#### Baris 31-38: Isolasi request HTTP keluar ke API Fonnte dan penutup kelas
```php
        \Illuminate\Support\Facades\Http::fake([
            'api.fonnte.com/*' => \Illuminate\Support\Facades\Http::response([
                'status' => true,
                'message' => 'Pesan berhasil diisolasikan oleh Anti-Gravity Guard (HP Fisik Aman)',
            ], 200),
        ]);
    }
}
```
- Arti: Mengalihkan seluruh panggilan HTTP klien Laravel yang menuju domain `api.fonnte.com` agar langsung menerima respons JSON tiruan berstatus 200 tanpa menyentuh jaringan internet.
- Fungsi: `Http::fake()` mencegat pola wildcard `'api.fonnte.com/*'` di dalam `Illuminate\Http\Client\Factory` dan membalas array `['status' => true, 'message' => '...']` dengan kode status HTTP `200`. Dua kurung kurawal terakhir menutup method `setUp()` dan kelas `TestCase`.
- Kegunaan: Melindungi kuota WhatsApp gateway Fonnte serta nomor HP admin dan penyewa asli saat test menjalankan alur yang memicu notifikasi WA.
- Manfaat & Dampak: Eksekusi test berjalan cepat, bisa offline, dan aman dari pengiriman pesan nyasar. Jika blok ini dihapus atau endpoint Fonnte berubah domain tanpa memperbarui polanya, setiap test yang mengirim notifikasi WA akan menembak server sungguhan dan bisa membuat test lambat atau mengirim pesan palsu.

**Catatan Baris Kritis**
- Baris 16-29: Hook `User::creating()` memakai `rand()` tanpa jaminan keunikan, mengisi `nik` sebagai integer 16 digit (rawan overflow bila dijalankan di PHP 32-bit, serta mengandalkan konversi implisit ke string), dan menggunakan `empty()` yang juga akan menimpa string `'0'`. Selain itu, jika ada test baru yang ingin memverifikasi error database saat `no_hp` atau `nik` dikosongkan, hook ini akan mengaburkan hasil pengujian.
- Baris 31-36: Guard HTTP hanya mencegat `api.fonnte.com/*`, bukan seluruh panggilan keluar (`Http::preventStrayRequests()` belum diaktifkan). Request ke layanan lain seperti Midtrans atau Google OAuth masih bisa lolos ke jaringan bila test lupa memanggil `Http::fake()` sendiri.

## `tests/Browser/WhatsAppFloatingButtonUxTest.php` (113 baris)

**Konteks File**
Meskipun berada di folder `tests/Browser` dan namespace `Tests\Browser`, file ini tidak memakai Laravel Dusk maupun browser headless sungguhan. Kelas ini mewarisi `Tests\TestCase`, didaftarkan di testsuite `Feature` pada `phpunit.xml`, dan melakukan request HTTP `GET /` ke landing page lalu membedah HTML mentah menggunakan regex untuk memeriksa posisi `fixed`, ukuran target sentuh WCAG 2.1, `z-index`, serta jarak tepi tombol `#wa-floating-button`.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Namespace, import, dan aktivasi `RefreshDatabase`
```php
<?php

namespace Tests\Browser;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class WhatsAppFloatingButtonUxTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan kelas test `WhatsAppFloatingButtonUxTest` di namespace `Tests\Browser`, mewarisi `Tests\TestCase`, dan memasang trait `RefreshDatabase`.
- Fungsi: Trait `RefreshDatabase` menjalankan migrasi dan membungkus setiap method test dalam transaksi database agar tabel selalu bersih sebelum skenario dimulai.
- Kegunaan: Menyiapkan lingkungan database kosong sebelum `setUp()` menjalankan `FasilitasSeeder` dan sebelum controller landing page membaca data dari DB.
- Manfaat & Dampak: Tanpa `RefreshDatabase`, `GET /` akan gagal dengan error tabel tidak ditemukan di SQLite `:memory:`, atau data seeder akan menumpuk antar-method test.

#### Baris 12-18: Seeding data fasilitas di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();
        
        // Menyiapkan data awal jika diperlukan seeder fasilitas
        (new \Database\Seeders\FasilitasSeeder())->run();
    }
```
- Arti: Menjalankan `setUp()` induk lalu langsung mengeksekusi method `run()` pada `FasilitasSeeder`.
- Fungsi: Mengisi tabel fasilitas dengan data bawaan setiap kali satu skenario test di kelas ini dimulai.
- Kegunaan: Memberi data awal yang wajar bagi render halaman utama (`/`) agar bagian daftar fasilitas tampil tanpa kekurangan konten.
- Manfaat & Dampak: Memanggil `run()` secara langsung lebih ringan daripada `$this->seed()`, tetapi tetap berarti setiap method test mengulangi proses insert yang sama. Jika `FasilitasSeeder` dihapus atau constructor-nya berubah, ketiga skenario UX di file ini langsung gagal pada tahap setup.

#### Baris 20-39: Skenario 1 - keberadaan tombol dan kelas `fixed`
```php
    /**
     * Skenario 1: Validasi Resolusi Multi-Viewport (360px, 768px, 1024px)
     * Menguji penempatan tombol WA melayang yang terkunci posisinya (fixed).
     */
    public function test_scenario_1_multi_viewport_responsiveness_and_fixed_position(): void
    {
        // Jalankan GET request ke landing page
        $response = $this->get('/');
        $response->assertStatus(200);

        // Ekstraksi elemen HTML tombol WA Floating Button
        $html = $response->getContent();
        
        // Assert elemen tombol dengan ID 'wa-floating-button' ada di dalam DOM
        $this->assertStringContainsString('id="wa-floating-button"', $html);

        // TODO: Simulasikan perubahan viewport pada browser headless ke resolusi (360, 640), (768, 1024), dan (1024, 768)
        // Di sini kita memverifikasi bahwa element memiliki class 'fixed' untuk mengunci posisinya di semua resolusi
        $this->assertMatchesRegularExpression('/id="wa-floating-button"[^>]*class="[^"]*fixed[^"]*"/', $html);
    }
```
- Arti: Mengirim `GET /`, memastikan status HTTP 200, lalu mengecek bahwa HTML memuat `id="wa-floating-button"` sekaligus class Tailwind `fixed` pada elemen yang sama.
- Fungsi: `$this->get('/')` mengeksekusi routing landing page lewat kernel HTTP Laravel tanpa server web eksternal; `$response->getContent()` mengambil string HTML hasil render Blade; dua assertion mengecek keberadaan substring ID dan pola regex class `fixed`.
- Kegunaan: Menjaga agar tombol WhatsApp melayang tetap muncul di halaman depan dan posisinya menempel di viewport saat pengunjung menggulir halaman.
- Manfaat & Dampak: Validasi ini cepat karena tidak membuka Chromium. Namun sesuai komentar `TODO` di baris 36, pengujian ini tidak benar-benar mengukur layout pada resolusi 360px, 768px, atau 1024px; ia juga rapuh bila urutan atribut di Blade berubah menjadi `class="..." id="wa-floating-button"`.

#### Baris 41-56: Skenario 2 - mengambil daftar class CSS dari tombol WA
```php
    /**
     * Skenario 2: Audit Target Sentuh (Touch Target Assertions)
     * Memastikan ukuran target sentuh tombol WA memenuhi standar WCAG 2.1 (Min. 44px) pada versi mobile & desktop.
     */
    public function test_scenario_2_touch_target_size_wcag_compliance(): void
    {
        $response = $this->get('/');
        $response->assertStatus(200);
        $html = $response->getContent();

        // Cari string class dari wa-floating-button menggunakan regex
        preg_match('/id="wa-floating-button"[^>]*class="([^"]*)"/', $html, $matches);
        $this->assertNotEmpty($matches, 'Elemen wa-floating-button tidak memiliki atribut class.');
        
        $classes = explode(' ', $matches[1]);
```
- Arti: Mengambil HTML landing page, menangkap isi atribut `class` milik elemen `#wa-floating-button` dengan capturing group regex, lalu memecahnya menjadi array berdasarkan spasi.
- Fungsi: `preg_match()` mengisi `$matches[1]` dengan teks di dalam tanda kutip ganda atribut `class`; `assertNotEmpty()` menghentikan test dengan pesan khusus jika atribut tidak ditemukan; `explode(' ', ...)` memisahkan setiap utilitas Tailwind.
- Kegunaan: Menyiapkan daftar nama class mentah untuk menghitung dimensi lebar dan tinggi tombol sebelum dibandingkan dengan ambang aksesibilitas WCAG 2.1.
- Manfaat & Dampak: Pemecahan string sederhana ini cukup untuk atribut class satu baris. Jika di Blade atribut `class` dipisahkan newline atau tab alih-alih spasi tunggal, beberapa nama class bisa menempel dan gagal terdeteksi oleh loop di bawahnya.

#### Baris 57-78: Konversi utilitas ukuran Tailwind ke piksel
```php
        // Ekstraksi ukuran width dan height utilitas Tailwind
        $mobileWidth = 0;
        $mobileHeight = 0;
        $smWidth = 0;
        $smHeight = 0;

        foreach ($classes as $class) {
            // Mobile (Default)
            if (preg_match('/^w-(\d+)$/', $class, $wMatch)) {
                $mobileWidth = (int)$wMatch[1] * 4; // 1 unit Tailwind = 4px
            }
            if (preg_match('/^h-(\d+)$/', $class, $hMatch)) {
                $mobileHeight = (int)$hMatch[1] * 4;
            }
            // Tablet/Desktop (sm:)
            if (preg_match('/^sm:w-(\d+)$/', $class, $wMatch)) {
                $smWidth = (int)$wMatch[1] * 4;
            }
            if (preg_match('/^sm:h-(\d+)$/', $class, $hMatch)) {
                $smHeight = (int)$hMatch[1] * 4;
            }
        }
```
- Arti: Melakukan iterasi pada setiap class CSS untuk mencari pola `w-<angka>`, `h-<angka>`, `sm:w-<angka>`, dan `sm:h-<angka>`, lalu mengalikan angkanya dengan 4 untuk mendapatkan ukuran piksel.
- Fungsi: Menginisialisasi empat variabel ukuran ke `0`, lalu menimpa masing-masing variabel saat regex menemukan angka integer (asumsi skala default Tailwind 1 unit = 0.25rem = 4px pada root font 16px).
- Kegunaan: Mengubah kelas utilitas seperti `w-14` atau `sm:h-16` menjadi angka piksel (`56` dan `64`) supaya bisa dicek secara numerik.
- Manfaat & Dampak: Pendekatan ini menghindari kebutuhan browser rendering, tetapi hanya mengenali utilitas integer standar. Kalau developer mengganti styling memakai `size-14`, arbitrary value `w-[52px]`, atau pecahan `w-11.5`, nilai tetap `0` dan test bakal gagal padahal tombol aslinya cukup besar.

#### Baris 80-92: Asersi ambang minimum 44px untuk mobile dan desktop
```php
        // Jalankan asersi matematika: target sentuh minimum wajib >= 44px (WCAG 2.1 Target Size)
        // Assert versi Mobile
        $this->assertGreaterThanOrEqual(44, $mobileWidth, "Lebar tombol WA versi mobile ({$mobileWidth}px) kurang dari 44px.");
        $this->assertGreaterThanOrEqual(44, $mobileHeight, "Tinggi tombol WA versi mobile ({$mobileHeight}px) kurang dari 44px.");

        // Assert versi Tablet/Desktop (sm:w-16 sm:h-16 -> 64px)
        if ($smWidth > 0) {
            $this->assertGreaterThanOrEqual(44, $smWidth, "Lebar tombol WA versi desktop ({$smWidth}px) kurang dari 44px.");
        }
        if ($smHeight > 0) {
            $this->assertGreaterThanOrEqual(44, $smHeight, "Tinggi tombol WA versi desktop ({$smHeight}px) kurang dari 44px.");
        }
    }
```
- Arti: Memastikan lebar dan tinggi tombol versi mobile minimal 44px, serta mengecek hal yang sama untuk varian `sm:` apabila class tersebut memang didefinisikan.
- Fungsi: `assertGreaterThanOrEqual()` membandingkan hasil konversi terhadap angka `44` dan mencetak pesan kegagalan yang menyertakan ukuran aktual dalam piksel. Pengecekan `sm:` dibungkus `if ($smWidth > 0)` dan `if ($smHeight > 0)` agar tidak gagal bila ukuran desktop mewarisi ukuran mobile.
- Kegunaan: Mencegah regresi UI yang membuat tombol chat WhatsApp kekecilan dan susah ditekan di layar sentuh ponsel.
- Manfaat & Dampak: Batas mobile wajib terpenuhi (nilai `0` langsung gagal), sedangkan varian `sm:` bersifat opsional. Pesan kegagalan yang eksplisit membantu developer langsung tahu sumbu mana yang terlalu kecil.

#### Baris 94-113: Skenario 3 - lapisan `z-index` dan jarak tepi kanan bawah
```php
    /**
     * Skenario 3: Pengecekan Overlap & Struktur Z-Index
     * Memastikan tombol WA melayang memiliki z-index tertinggi dan berada di posisi kanan bawah dengan ruang aman.
     */
    public function test_scenario_3_z_index_and_anti_overlapping_spacing(): void
    {
        $response = $this->get('/');
        $response->assertStatus(200);
        $html = $response->getContent();

        // 1. Assert z-index paling atas (minimal z-50) agar tidak terhalang elemen lain
        $this->assertMatchesRegularExpression('/id="wa-floating-button"[^>]*class="[^"]*z-50[^"]*"/', $html);

        // 2. Assert ruang aman (safe-padding) posisi kanan bawah layar (bottom-6 right-6)
        $this->assertMatchesRegularExpression('/id="wa-floating-button"[^>]*class="[^"]*bottom-6[^"]*"/', $html);
        $this->assertMatchesRegularExpression('/id="wa-floating-button"[^>]*class="[^"]*right-6[^"]*"/', $html);

        // TODO: Simulasikan interaksi klik atau scroll untuk memastikan tombol tidak menutupi form interaktif utama
    }
}
```
- Arti: Memuat ulang landing page lalu memastikan elemen `#wa-floating-button` memuat tiga class persis: `z-50`, `bottom-6`, dan `right-6`.
- Fungsi: Menjalankan tiga `assertMatchesRegularExpression()` terhadap HTML mentah untuk memverifikasi keberadaan masing-masing utilitas Tailwind di dalam atribut `class`.
- Kegunaan: Menjaga tombol WhatsApp tetap berada di tumpukan atas dan diberi jarak 24px dari sisi bawah serta kanan layar.
- Manfaat & Dampak: Regex ini mengunci nama class secara kaku: jika `z-50` dinaikkan menjadi `z-[60]` atau `bottom-6` diubah ke `bottom-8`, test langsung merah. Selain itu, seperti dicatat pada komentar `TODO` baris 111, test ini tidak benar-benar mendeteksi apakah tombol menutupi tombol lain di halaman saat di-scroll.

**Catatan Baris Kritis**
- Baris 38, 52, 105, 108, 109: Seluruh regex mengasumsikan atribut `id="wa-floating-button"` selalu ditulis sebelum atribut `class="..."` dan memakai tanda kutip ganda. Penataan ulang atribut di template Blade atau penambahan class yang mengandung substring `fixed` (misalnya `unfixed`) dapat memicu false negative atau false positive.
- Baris 55 dan 63-78: Pemecahan class hanya memakai spasi tunggal (`explode(' ', ...)`), dan parser tidak mendukung sintaks Tailwind v4/v3 modern seperti `size-14`, pecahan `w-11.5`, atau `w-[52px]`.

## `tests/Unit/AppServiceProviderTest.php` (143 baris)

**Konteks File**
File ini menguji aturan rate limiter `AppServiceProvider::GUEST_CHAT_LIMITER` (`guest_chat_limiter`) yang didaftarkan oleh `AppServiceProvider::boot()`. Alih-alih menembak route API penuh, test menarik closure limiter langsung dari facade `RateLimiter` dan mengujinya dengan objek `Illuminate\Http\Request` sintetis untuk mengecek pengecualian admin, urutan sumber token, proteksi input array, fallback IP, serta override konfigurasi.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, import, dan properti penyimpan closure
```php
<?php

namespace Tests\Unit;

use Tests\TestCase;
use App\Providers\AppServiceProvider;
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Cache\RateLimiting\Limit;

class AppServiceProviderTest extends TestCase
{
    private ?\Closure $limiterClosure;
```
- Arti: Mendefinisikan kelas `AppServiceProviderTest` di namespace `Tests\Unit` yang mewarisi `Tests\TestCase`, mengimpor kelas pendukung request dan rate limiting, lalu mendeklarasikan properti nullable `$limiterClosure`.
- Fungsi: Menyediakan tempat penyimpanan referensi closure rate limiter yang diambil sekali per method test di `setUp()`.
- Kegunaan: Membutuhkan boot aplikasi Laravel penuh (makanya mewarisi `Tests\TestCase`) karena `AppServiceProvider::boot()` harus sudah berjalan untuk mendaftarkan limiter.
- Manfaat & Dampak: Tipe `?\Closure` menjaga keamanan tipe di PHP 8+. Kalau impor `AppServiceProvider` atau `RateLimiter` dihapus, `setUp()` gagal langsung saat mengambil closure.

#### Baris 16-22: Pengambilan dan verifikasi registrasi limiter di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();
        
        $this->limiterClosure = RateLimiter::limiter(AppServiceProvider::GUEST_CHAT_LIMITER);
        $this->assertNotNull($this->limiterClosure, 'Rate limiter guest_chat_limiter should be registered.');
    }
```
- Arti: Setelah Laravel selesai boot, test mengambil closure yang terdaftar atas nama konstanta `GUEST_CHAT_LIMITER` dan memastikan hasilnya tidak `null`.
- Fungsi: `RateLimiter::limiter()` mengembalikan callback pembuat `Limit` jika sudah didaftarkan via `RateLimiter::for()`. `assertNotNull()` langsung menggagalkan test jika pendaftaran limiter hilang atau namanya salah.
- Kegunaan: Memverifikasi kontrak registrasi `guest_chat_limiter` sebelum delapan skenario di bawahnya memanggil closure tersebut.
- Manfaat & Dampak: Kegagalan registrasi tertangkap dengan pesan yang jelas daripada error `Value of type null is not callable` di baris pemanggilan.

#### Baris 24-39: Pengecualian rate limit untuk akun admin
```php
    /**
     * Test admin user gets Limit::none()
     */
    public function test_admin_is_exempt_from_rate_limiting(): void
    {
        $admin = new User([
            'role' => User::ROLE_ADMIN,
        ]);

        $request = Request::create('/chat', 'POST');
        $request->setUserResolver(fn() => $admin);

        $limit = ($this->limiterClosure)($request);

        $this->assertInstanceOf(\Illuminate\Cache\RateLimiting\Unlimited::class, $limit);
    }
```
- Arti: Membuat instance `User` ber-role admin di memori, memasangkannya ke `Request` palsu lewat `setUserResolver()`, memanggil closure limiter, lalu mengecek bahwa hasilnya adalah instance `Unlimited`.
- Fungsi: `Request::create()` membentuk request `POST /chat` tanpa menyentuh router; `setUserResolver()` menyimulasikan `$request->user()` mengembalikan `$admin` tanpa perlu login atau query database; `($this->limiterClosure)($request)` memanggil closure di properti objek.
- Kegunaan: Memastikan admin yang membalas banyak pesan chat tamu dalam waktu singkat tidak ikut terblokir HTTP 429 oleh throttle.
- Manfaat & Dampak: Menggunakan `new User()` menjaga test tetap cepat tanpa menyentuh SQLite. Jika logika pengecekan role di `AppServiceProvider` rusak (misalnya salah membandingkan konstanta role), admin bakal terkena batas 30 request dan assertion ini langsung gagal.

#### Baris 41-53: Kunci rate limit dari cookie `guest_chat_token`
```php
    /**
     * Test rate limit key generated from guest_chat_token cookie
     */
    public function test_rate_key_generated_from_cookie_token(): void
    {
        $request = Request::create('/chat', 'POST', [], ['guest_chat_token' => 'my-secret-cookie']);

        $limit = ($this->limiterClosure)($request);

        $this->assertInstanceOf(Limit::class, $limit);
        $this->assertEquals(30, $limit->maxAttempts);
        $this->assertEquals(hash('sha256', 'my-secret-cookie'), $limit->key);
    }
```
- Arti: Membuat request dengan cookie `guest_chat_token`, lalu memastikan limiter mengembalikan objek `Limit` berkapasitas default 30 dengan key berupa hash SHA-256 dari isi cookie.
- Fungsi: Parameter keempat `Request::create()` mengisi bag cookie; setelah closure dieksekusi, test memeriksa tiga hal: tipe `Limit`, properti `maxAttempts` bernilai `30`, dan `key` sama dengan `hash('sha256', 'my-secret-cookie')`.
- Kegunaan: Memverifikasi identitas pengunjung tamu yang mengirim token lewat cookie sekaligus memastikan token mentah tidak disimpan langsung sebagai kunci cache.
- Manfaat & Dampak: Meng-hash token dengan SHA-256 mencegah kebocoran token sesi tamu bila isi Redis atau cache store diinspeksi.

#### Baris 55-68: Kunci rate limit dari header `X-Guest-Chat-Token`
```php
    /**
     * Test rate limit key generated from X-Guest-Chat-Token header
     */
    public function test_rate_key_generated_from_header_token(): void
    {
        $request = Request::create('/chat', 'POST');
        $request->headers->set('X-Guest-Chat-Token', 'my-secret-header');

        $limit = ($this->limiterClosure)($request);

        $this->assertInstanceOf(Limit::class, $limit);
        $this->assertEquals(30, $limit->maxAttempts);
        $this->assertEquals(hash('sha256', 'my-secret-header'), $limit->key);
    }
```
- Arti: Membuat request tanpa cookie tetapi membawa header `X-Guest-Chat-Token`, lalu memastikan key limiter berasal dari hash SHA-256 header tersebut dengan batas 30.
- Fungsi: `$request->headers->set()` menyisipkan header HTTP pada request sintetis; closure limiter kemudian membaca jalur header dan mengembalikan `Limit`.
- Kegunaan: Mendukung klien API atau frontend fetch/AJAX yang mengirimkan token sesi chat tamu melalui custom header.
- Manfaat & Dampak: Menjaga jalur autentikasi header tetap konsisten hashing-nya dengan jalur cookie sehingga rate limit tidak jatuh ke IP saat cookie tidak tersedia.

#### Baris 70-82: Kunci rate limit dari parameter input `session_token`
```php
    /**
     * Test rate limit key generated from session_token input parameter
     */
    public function test_rate_key_generated_from_input_token(): void
    {
        $request = Request::create('/chat', 'POST', ['session_token' => 'my-secret-input']);

        $limit = ($this->limiterClosure)($request);

        $this->assertInstanceOf(Limit::class, $limit);
        $this->assertEquals(30, $limit->maxAttempts);
        $this->assertEquals(hash('sha256', 'my-secret-input'), $limit->key);
    }
```
- Arti: Mengirim `session_token` di body/parameter POST request dan memeriksa bahwa limiter memakai hash SHA-256 dari nilai tersebut dengan kuota 30.
- Fungsi: Parameter ketiga `Request::create()` mengisi payload POST; closure membaca `$request->input('session_token')` dan memprosesnya menjadi key `Limit`.
- Kegunaan: Menutup skenario fallback pengiriman token tamu lewat payload form/JSON ketika cookie maupun header tidak dikirim.
- Manfaat & Dampak: Jika dukungan parameter `session_token` diubah atau dihapus di `AppServiceProvider`, test ini segera memberi sinyal sebelum merusak klien yang masih mengirim token di body.

#### Baris 84-97: Fallback ke IP klien saat tidak ada token
```php
    /**
     * Test rate limit fallback to client IP when no token is present
     */
    public function test_rate_key_falls_back_to_client_ip_when_no_token(): void
    {
        $request = Request::create('/chat', 'POST');
        $request->server->set('REMOTE_ADDR', '203.0.113.1');

        $limit = ($this->limiterClosure)($request);

        $this->assertInstanceOf(Limit::class, $limit);
        $this->assertEquals(30, $limit->maxAttempts);
        $this->assertEquals('203.0.113.1', $limit->key);
    }
```
- Arti: Menguji request tanpa token sama sekali sambil mengatur `REMOTE_ADDR` ke `203.0.113.1`, lalu memastikan key limiter jatuh ke alamat IP tersebut tanpa di-hash.
- Fungsi: `$request->server->set('REMOTE_ADDR', ...)` menyetel IP asal request yang dibaca `$request->ip()`. Closure menghasilkan `Limit` dengan `maxAttempts` `30` dan `key` `'203.0.113.1'`.
- Kegunaan: Mencegah pengunjung baru atau bot yang belum punya token chat melakukan spam tanpa batas.
- Manfaat & Dampak: Menggunakan alamat dokumentasi RFC 5737 (`203.0.113.1`) menjaga test aman dan deterministik. Tanpa fallback IP, semua request anonim bisa menumpuk ke satu key kosong atau lolos tanpa pembatasan.

#### Baris 99-112: Proteksi input array pada `session_token`
```php
    /**
     * Test safety check: array input in session_token parameter falls back to client IP and doesn't crash
     */
    public function test_array_input_falls_back_to_client_ip_without_crashing(): void
    {
        $request = Request::create('/chat', 'POST', ['session_token' => ['attack']]);
        $request->server->set('REMOTE_ADDR', '203.0.113.1');

        $limit = ($this->limiterClosure)($request);

        $this->assertInstanceOf(Limit::class, $limit);
        $this->assertEquals(30, $limit->maxAttempts);
        $this->assertEquals('203.0.113.1', $limit->key);
    }
```
- Arti: Mengirim payload berbahaya berbentuk array (`session_token[]=attack`) dan memastikan limiter tidak melempar `TypeError`, melainkan mundur ke IP klien `203.0.113.1`.
- Fungsi: Di PHP 8, fungsi `hash('sha256', ['attack'])` akan melempar fatal `TypeError` jika tidak dijaga pengecekan `is_string()`. Test ini memastikan closure menolak nilai non-string dan jatuh ke `REMOTE_ADDR`.
- Kegunaan: Menjaga endpoint chat tamu tahan terhadap serangan parameter pollution sederhana yang bisa memicu HTTP 500 di lapisan middleware throttle.
- Manfaat & Dampak: Kalau pengecekan `is_string()` pada `AppServiceProvider` suatu saat terhapus saat refactor, test ini langsung menangkap bug sebelum masuk produksi.

#### Baris 114-127: Fallback IP localhost ketika `REMOTE_ADDR` kosong
```php
    /**
     * Test CLI/Null IP fallback
     */
    public function test_rate_key_falls_back_to_localhost_ip_when_ip_is_null(): void
    {
        $request = Request::create('/chat', 'POST');
        $request->server->remove('REMOTE_ADDR');

        $limit = ($this->limiterClosure)($request);

        $this->assertInstanceOf(Limit::class, $limit);
        $this->assertEquals(30, $limit->maxAttempts);
        $this->assertEquals('127.0.0.1', $limit->key);
    }
```
- Arti: Menghapus `REMOTE_ADDR` dari request sintetis untuk menyimulasikan lingkungan CLI atau request tanpa IP, lalu mengecek bahwa key fallback ke `'127.0.0.1'`.
- Fungsi: `server->remove('REMOTE_ADDR')` membuat `$request->ip()` mengembalikan `null`. Closure limiter harus mengubah nilai `null` tersebut menjadi string `'127.0.0.1'`.
- Kegunaan: Menghindari key cache `null` atau string kosong saat limiter terpicu di konteks non-HTTP seperti pengujian internal atau proxy yang salah konfigurasi.
- Manfaat & Dampak: Memberi perilaku default yang terprediksi. Tanpa fallback ini, request tanpa IP bisa menyebabkan error tipe atau memicu key rate limit kosong yang ambigu.

#### Baris 129-143: Pembacaan kuota dari konfigurasi `services.chat.guest_limit`
```php
    /**
     * Test rate limit uses config value if defined
     */
    public function test_rate_limit_uses_config_value(): void
    {
        config(['services.chat.guest_limit' => 10]);

        $request = Request::create('/chat', 'POST', [], ['guest_chat_token' => 'custom-config-token']);

        $limit = ($this->limiterClosure)($request);

        $this->assertInstanceOf(Limit::class, $limit);
        $this->assertEquals(10, $limit->maxAttempts);
    }
}
```
- Arti: Mengubah config `services.chat.guest_limit` menjadi `10` secara dinamis lalu memverifikasi closure memakai angka baru tersebut sebagai `maxAttempts`.
- Fungsi: Helper `config([...])` menimpa nilai di repository konfigurasi Laravel untuk request test ini saja; saat closure dipanggil ulang, nilai `maxAttempts` yang keluar harus `10` (bukan default `30`).
- Kegunaan: Memastikan batas pesan chat tamu bisa diubah lewat file konfigurasi atau `.env` tanpa perlu mengubah kode PHP di `AppServiceProvider`.
- Manfaat & Dampak: Sekaligus membuktikan bahwa nilai config dibaca saat closure dieksekusi, bukan di-hardcode ketika `boot()` pertama kali berjalan.

**Catatan Baris Kritis**
- Baris 29-34: `new User(['role' => User::ROLE_ADMIN])` bergantung pada `role` yang bisa diisi via mass assignment (`$fillable` atau tidak di-guard). Jika nanti `role` dikeluarkan dari `$fillable` demi mencegah privilege escalation, baris ini harus diubah ke assignment langsung (`$admin->role = User::ROLE_ADMIN`).
- Baris 44-82: Masing-masing sumber token (cookie, header, input) diuji secara terpisah; belum ada test yang mengirim ketiganya bersamaan untuk mengunci urutan prioritasnya jika terjadi konflik token.
- Baris 102-112: Celah `TypeError` saat input `session_token` berupa array dijaga di sini, tetapi kasus cookie atau header bernilai kosong (`''`) belum diuji secara eksplisit.

## `tests/Unit/ConfigurationTest.php` (214 baris)

**Konteks File**
File ini memverifikasi logika parsing, type casting, dan nilai fallback di beberapa file konfigurasi proyek: `config/services.php`, `config/reservasi.php`, `config/queue.php`, `config/midtrans.php`, `config/fonnte.php`, dan `config/settings.php`. Setiap test memanipulasi `Illuminate\Support\Env::getRepository()` di dalam blok `try...finally` lalu melakukan `require base_path('config/...')` secara langsung agar evaluasi file config dijalankan ulang terhadap variabel lingkungan tiruan.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Namespace, import, dan deklarasi kelas
```php
<?php

namespace Tests\Unit;

use Tests\TestCase;
use Illuminate\Support\Env;

class ConfigurationTest extends TestCase
{
```
- Arti: Membuka kelas `ConfigurationTest` di namespace `Tests\Unit`, mewarisi `Tests\TestCase`, dan mengimpor facade/helper `Illuminate\Support\Env`.
- Fungsi: `Tests\TestCase` menyediakan helper `base_path()` dan `config()`, sedangkan `Env` memberi akses ke repository environment (`phpdotenv`) yang dibaca oleh fungsi `env()` di dalam file `config/*.php`.
- Kegunaan: Menjadi fondasi pengujian unit bagi seluruh file konfigurasi kustom di proyek `asri-boarding-house`.
- Manfaat & Dampak: Menggunakan `Env::getRepository()` jauh lebih akurat daripada hanya memanggil `putenv()`, karena Laravel 12 memakai repository `Env` tersebut sebagai sumber baca `env()`.

#### Baris 10-23: Backup nilai konfigurasi di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();
        
        // Backup original values to clean up config space dynamically
        $this->originalAppUrl = config('app.url');
        $this->originalGoogleRedirect = config('services.google.redirect');
        $this->originalWaOwner = config('services.wa_owner');
        $this->originalWaOwnerName = config('services.wa_owner_name');
        $this->originalDpPercentage = config('reservasi.dp_percentage');
        $this->originalExpireHours = config('reservasi.expire_hours');
        $this->originalAdminWa = config('reservasi.admin_wa');
        $this->originalQueueBackoff = config('queue.jobs.backoff');
    }
```
- Arti: Menyimpan delapan nilai konfigurasi awal ke delapan properti objek sebelum setiap method test dijalankan.
- Fungsi: Membaca `app.url`, pengaturan Google redirect, WA owner, reservasi, dan queue backoff dari repository config lalu menyimpannya sebagai properti dinamis pada `$this` (karena tidak ada deklarasi properti di atas `setUp()`).
- Kegunaan: Bertujuan menjaga kebersihan state `config()` antar-test bila ada test yang sempat memodifikasi konfigurasi runtime.
- Manfaat & Dampak: Di PHP 8.2 ke atas, pembuatan properti dinamis tanpa deklarasi atau atribut `#[AllowDynamicProperties]` memicu warning deprecation. Selain itu, semua test di kelas ini sebenarnya memodifikasi `Env::getRepository()` dan memanggil `require`, bukan mengubah `config()` runtime.

#### Baris 25-38: Pemulihan nilai konfigurasi di `tearDown()`
```php
    protected function tearDown(): void
    {
        // Restore original configs
        config(['app.url' => $this->originalAppUrl]);
        config(['services.google.redirect' => $this->originalGoogleRedirect]);
        config(['services.wa_owner' => $this->originalWaOwner]);
        config(['services.wa_owner_name' => $this->originalWaOwnerName]);
        config(['reservasi.dp_percentage' => $this->originalDpPercentage]);
        config(['reservasi.expire_hours' => $this->originalExpireHours]);
        config(['reservasi.admin_wa' => $this->originalAdminWa]);
        config(['queue.jobs.backoff' => $this->originalQueueBackoff]);

        parent::tearDown();
    }
```
- Arti: Menuliskan kembali delapan nilai konfigurasi yang sudah dicadangkan sebelum memanggil `parent::tearDown()`.
- Fungsi: Menjalankan delapan pemanggilan `config([...])` lalu menyerahkan pembersihan container aplikasi ke `TestCase::tearDown()`.
- Kegunaan: Menjadi pasangan `setUp()` untuk memulihkan state konfigurasi setelah satu test selesai.
- Manfaat & Dampak: Pemanggilan `config()` dilakukan sebelum `parent::tearDown()` karena setelah `parent::tearDown()`, container aplikasi Laravel sudah dihancurkan dan helper `config()` tidak lagi tersedia.

#### Baris 40-59: Pemangkasan trailing slash pada redirect URI Google OAuth
```php
    /**
     * Test Google OAuth redirect URI trims trailing slash.
     */
    public function test_google_redirect_uri_trims_trailing_slash(): void
    {
        $repository = Env::getRepository();
        $originalAppUrl = $repository->get('APP_URL');
        
        try {
            $repository->set('APP_URL', 'http://localhost:8000/');
            $services = require base_path('config/services.php');
            $this->assertEquals('http://localhost:8000/auth/google/callback', $services['google']['redirect']);
        } finally {
            if ($originalAppUrl === null) {
                $repository->clear('APP_URL');
            } else {
                $repository->set('APP_URL', $originalAppUrl);
            }
        }
    }
```
- Arti: Mengatur `APP_URL` dengan garis miring penutup (`/`), memuat ulang `config/services.php`, dan mengecek bahwa `google.redirect` tidak memiliki double slash (`//auth/google/callback`).
- Fungsi: Menyimpan nilai lama `APP_URL`, mengubahnya lewat `$repository->set()`, mengeksekusi ulang `config/services.php` (memakai `require`, bukan `require_once`), lalu memulihkan `APP_URL` di blok `finally` bahkan jika assertion gagal.
- Kegunaan: Mencegah error `redirect_uri_mismatch` dari Google OAuth ketika developer menulis `APP_URL=https://domain.com/` di `.env`.
- Manfaat & Dampak: Memakai `require` wajib agar PHP benar-benar mengevaluasi ulang array konfigurasi. Blok `finally` mencegah polusi `APP_URL` ke test lain di proses PHPUnit yang sama.

#### Baris 61-82: Pengujian type casting `config/reservasi.php` (bagian `try`)
```php
    /**
     * Test type casting for reservation configurations.
     */
    public function test_reservasi_config_type_casting(): void
    {
        $repository = Env::getRepository();
        $originalDp = $repository->get('RESERVASI_DP_PERCENTAGE');
        $originalExpire = $repository->get('RESERVASI_EXPIRE_HOURS');

        try {
            // Set string values in env repository
            $repository->set('RESERVASI_DP_PERCENTAGE', '0.35');
            $repository->set('RESERVASI_EXPIRE_HOURS', '48');

            $reservasi = require base_path('config/reservasi.php');

            $this->assertIsFloat($reservasi['dp_percentage']);
            $this->assertEquals(0.35, $reservasi['dp_percentage']);

            $this->assertIsInt($reservasi['expire_hours']);
            $this->assertEquals(48, $reservasi['expire_hours']);
        } finally {
```
- Arti: Memasukkan string `'0.35'` dan `'48'` ke repository env lalu memverifikasi bahwa `config/reservasi.php` mengubahnya menjadi `float` dan `int` yang sesuai.
- Fungsi: `assertIsFloat()` dan `assertIsInt()` mengecek tipe data secara ketat, sementara `assertEquals()` mengecek besar angkanya.
- Kegunaan: Variabel `.env` selalu datang sebagai string; tanpa casting ke `float`/`int`, perhitungan DP atau penambahan jam kedaluwarsa reservasi bisa bermasalah pada kode dengan `strict_types` atau `Carbon::addHours()`.
- Manfaat & Dampak: Menjaga kontrak tipe data `reservasi.dp_percentage` dan `reservasi.expire_hours` tetap konsisten untuk `Kamar` dan `ReservasiService`.

#### Baris 83-96: Pemulihan env reservasi (bagian `finally`)
```php
            // Restore original env states
            if ($originalDp === null) {
                $repository->clear('RESERVASI_DP_PERCENTAGE');
            } else {
                $repository->set('RESERVASI_DP_PERCENTAGE', $originalDp);
            }

            if ($originalExpire === null) {
                $repository->clear('RESERVASI_EXPIRE_HOURS');
            } else {
                $repository->set('RESERVASI_EXPIRE_HOURS', $originalExpire);
            }
        }
    }
```
- Arti: Mengembalikan `RESERVASI_DP_PERCENTAGE` dan `RESERVASI_EXPIRE_HOURS` ke kondisi semula: dihapus bila awalnya `null`, atau diset ulang ke nilai lamanya.
- Fungsi: Membedakan antara key yang tidak ada (`clear()`) dan key yang memang bernilai string (`set()`), karena menyetel `null` di beberapa adapter env berbeda maknanya dengan menghapus key.
- Kegunaan: Mencegah angka DP `0.35` bocor ke `ReservasiServiceTest` atau `KamarTest` yang mengharapkan default `0.30`.
- Manfaat & Dampak: Isolasi env tetap aman meskipun assertion sebelumnya melempar exception.

#### Baris 98-121: Parsing `QUEUE_JOBS_BACKOFF` untuk string kosong, spasi, dan normal
```php
    /**
     * Test queue backoff safely handles empty string settings.
     */
    public function test_queue_backoff_handles_empty_string_safely(): void
    {
        $repository = Env::getRepository();
        $originalEnvBackoff = $repository->get('QUEUE_JOBS_BACKOFF');

        try {
            // Set to empty string
            $repository->set('QUEUE_JOBS_BACKOFF', '');
            $queue = require base_path('config/queue.php');
            $this->assertEquals([30, 60, 120], $queue['jobs']['backoff']);

            // Set to space values
            $repository->set('QUEUE_JOBS_BACKOFF', ' ');
            $queue = require base_path('config/queue.php');
            $this->assertEquals([30, 60, 120], $queue['jobs']['backoff']);

            // Set to standard values
            $repository->set('QUEUE_JOBS_BACKOFF', '10,20,30');
            $queue = require base_path('config/queue.php');
            $this->assertEquals([10, 20, 30], $queue['jobs']['backoff']);
        } finally {
```
- Arti: Menguji tiga nilai `QUEUE_JOBS_BACKOFF` (`''`, `' '`, dan `'10,20,30'`) dan memeriksa hasil array di `$queue['jobs']['backoff']`.
- Fungsi: Memuat ulang `config/queue.php` tiga kali berturut-turut. Untuk input kosong dan spasi, config harus jatuh ke default `[30, 60, 120]`; untuk string dipisah koma `'10,20,30'`, hasilnya harus `[10, 20, 30]`.
- Kegunaan: Menghindari jebakan `explode(',', '')` yang menghasilkan `['']` atau `[0]` sehingga job antrean gagal di-retry langsung tanpa jeda.
- Manfaat & Dampak: Melindungi layanan eksternal seperti Fonnte dan SMTP email dari retry storm saat admin lupa mengisi `QUEUE_JOBS_BACKOFF=` di `.env`.

#### Baris 122-129: Pemulihan env `QUEUE_JOBS_BACKOFF`
```php
            // Restore original env state
            if ($originalEnvBackoff === null) {
                $repository->clear('QUEUE_JOBS_BACKOFF');
            } else {
                $repository->set('QUEUE_JOBS_BACKOFF', $originalEnvBackoff);
            }
        }
    }
```
- Arti: Menghapus atau mengembalikan nilai awal `QUEUE_JOBS_BACKOFF` setelah pengujian selesai.
- Fungsi: Menjalankan `clear()` jika `$originalEnvBackoff === null`, atau `set()` jika sebelumnya terisi.
- Kegunaan: Menjaga nilai backoff env tidak berubah bagi test lain seperti `QueueConfigurationTest`.
- Manfaat & Dampak: Tanpa blok ini, `'10,20,30'` akan tertinggal di environment proses dan bisa merusak ekspektasi default `[30, 60, 120]`.

#### Baris 131-152: Nilai fallback default nomor dan nama WhatsApp pemilik kos
```php
    /**
     * Test default fallback values of WhatsApp owner config are configured.
     */
    public function test_whatsapp_owner_default_configuration(): void
    {
        $repository = Env::getRepository();
        $originalOwner = $repository->get('WA_OWNER_NUMBER');
        $originalName = $repository->get('WA_OWNER_NAME');

        try {
            // Clear WA owner env to force fallback
            $repository->clear('WA_OWNER_NUMBER');
            $repository->clear('WA_OWNER_NAME');

            $services = require base_path('config/services.php');

            // Check fallback works both top-level and nested
            $this->assertEquals('62895330031313', $services['wa_owner']);
            $this->assertEquals('Admin Asri Boarding House', $services['wa_owner_name']);
            $this->assertEquals('62895330031313', $services['whatsapp']['owner_number']);
            $this->assertEquals('Admin Asri Boarding House', $services['whatsapp']['owner_name']);
        } finally {
```
- Arti: Menghapus sementara `WA_OWNER_NUMBER` dan `WA_OWNER_NAME`, lalu memastikan `config/services.php` mengembalikan nomor `62895330031313` dan nama `Admin Asri Boarding House` baik di key top-level maupun nested.
- Fungsi: `$repository->clear()` memaksa panggilan `env()` memakai argumen fallback kedua. Empat assertion mengecek `wa_owner`, `wa_owner_name`, `whatsapp.owner_number`, dan `whatsapp.owner_name`.
- Kegunaan: Memastikan tombol WhatsApp dan notifikasi pemilik tetap memiliki kontak cadangan meski file `.env` tidak mencantumkan variabel WA, sekaligus menjaga kompatibilitas dua struktur key (lama top-level dan baru nested).
- Manfaat & Dampak: Jika seseorang mengganti fallback di salah satu key saja dan lupa menyamakan key satunya, test ini langsung mendeteksi ketidaksinkronan.

#### Baris 153-160: Pemulihan env WA owner
```php
            if ($originalOwner !== null) {
                $repository->set('WA_OWNER_NUMBER', $originalOwner);
            }
            if ($originalName !== null) {
                $repository->set('WA_OWNER_NAME', $originalName);
            }
        }
    }
```
- Arti: Mengembalikan `WA_OWNER_NUMBER` dan `WA_OWNER_NAME` apabila keduanya memang ada sebelum test berjalan.
- Fungsi: Karena test hanya melakukan `clear()`, bila nilai awal sudah `null`, tidak perlu aksi tambahan; jika tidak `null`, nilai lama ditulis ulang.
- Kegunaan: Memulihkan `.env` in-memory setelah skenario fallback selesai.
- Manfaat & Dampak: Lebih ringkas dibanding cabang `if/else`, dan tetap aman karena tidak ada key baru yang diset di blok `try`.

#### Baris 162-180: Resolusi dinamis URL sandbox dan produksi Midtrans
```php
    /**
     * Test Midtrans dynamic base and snap URL resolution.
     */
    public function test_midtrans_url_dynamic_resolution(): void
    {
        $repository = Env::getRepository();
        $originalProd = $repository->get('MIDTRANS_IS_PRODUCTION');

        try {
            $repository->set('MIDTRANS_IS_PRODUCTION', 'false');
            $midtrans = require base_path('config/midtrans.php');
            $this->assertFalse($midtrans['is_production']);
            $this->assertStringContainsString('sandbox', $midtrans['base_url']);

            $repository->set('MIDTRANS_IS_PRODUCTION', 'true');
            $midtransProd = require base_path('config/midtrans.php');
            $this->assertTrue($midtransProd['is_production']);
            $this->assertStringNotContainsString('sandbox', $midtransProd['base_url']);
        } finally {
```
- Arti: Menguji sakelar `MIDTRANS_IS_PRODUCTION` saat bernilai `'false'` dan `'true'` untuk memastikan boolean `is_production` dan `base_url` ikut beralih antara sandbox dan produksi.
- Fungsi: `env()` Laravel mengubah string `'false'` menjadi boolean `false` dan `'true'` menjadi `true`. Test mengecek bahwa URL mode sandbox mengandung kata `'sandbox'`, sedangkan mode produksi tidak.
- Kegunaan: Mencegah transaksi testing atau pembayaran asli nyasar ke endpoint Midtrans yang salah.
- Manfaat & Dampak: Catatan kecilnya, komentar docblock menyebut "base and snap URL", tetapi kode hanya memeriksa `base_url` (bukan `snap_url`).

#### Baris 181-187: Pemulihan env `MIDTRANS_IS_PRODUCTION`
```php
            if ($originalProd !== null) {
                $repository->set('MIDTRANS_IS_PRODUCTION', $originalProd);
            } else {
                $repository->clear('MIDTRANS_IS_PRODUCTION');
            }
        }
    }
```
- Arti: Mengembalikan atau menghapus `MIDTRANS_IS_PRODUCTION` di blok `finally`.
- Fungsi: Memastikan mode produksi tiruan (`'true'`) tidak tertinggal di environment setelah test selesai.
- Kegunaan: Menjaga test pembayaran lain tetap berjalan pada mode sandbox atau default aslinya.
- Manfaat & Dampak: Mencegah risiko test berikutnya mengira aplikasi sedang berjalan di mode Midtrans produksi.

#### Baris 189-201: Verifikasi default konfigurasi Fonnte
```php
    /**
     * Test Fonnte configuration options.
     */
    public function test_fonnte_configuration_defaults(): void
    {
        $fonnte = require base_path('config/fonnte.php');

        $this->assertArrayHasKey('token', $fonnte);
        $this->assertArrayHasKey('url', $fonnte);
        $this->assertIsInt($fonnte['timeout']);
        $this->assertIsInt($fonnte['connect_timeout']);
        $this->assertEquals('https://api.fonnte.com/send', $fonnte['url']);
    }
```
- Arti: Memuat `config/fonnte.php` dan mengecek keberadaan key `token` serta `url`, tipe integer pada `timeout` dan `connect_timeout`, serta URL default `https://api.fonnte.com/send`.
- Fungsi: Langsung me-`require` file config tanpa membersihkan env terlebih dahulu, lalu menjalankan lima assertion struktur dan nilai.
- Kegunaan: Memastikan layanan pengirim WhatsApp Fonnte memiliki opsi timeout numerik dan endpoint yang sesuai dengan pola `Http::fake()` di `tests/TestCase.php`.
- Manfaat & Dampak: Karena env `FONNTE_URL` tidak di-clear dulu, test ini akan gagal di mesin developer yang sengaja mengarahkan `FONNTE_URL` ke mock server lokal di file `.env`.

#### Baris 203-214: Verifikasi struktur default paket promo di `config/settings.php`
```php
    /**
     * Test structured settings promo packages.
     */
    public function test_structured_settings_promo_section(): void
    {
        $settings = require base_path('config/settings.php');

        $this->assertArrayHasKey('promo_section', $settings['defaults']);
        $this->assertIsArray($settings['defaults']['promo_section']['packages']);
        $this->assertCount(3, $settings['defaults']['promo_section']['packages']);
    }
}
```
- Arti: Memuat `config/settings.php` dan memastikan `defaults.promo_section.packages` ada, bertipe array, dan berisi tepat 3 item paket promo.
- Fungsi: Memvalidasi bentuk struktur array default pengaturan sebelum data tersebut dibaca oleh tampilan landing page atau halaman admin CMS.
- Kegunaan: Menjaga bagian promo kos tidak error ketika tabel `settings` belum diisi atau belum memiliki baris `promo_section`.
- Manfaat & Dampak: Assertion `assertCount(3, ...)` mengunci jumlah paket default secara ketat; jika suatu hari bisnis menambah paket keempat, test ini harus ikut diperbarui.

**Catatan Baris Kritis**
- Baris 15-22 dan 28-35: Kedelapan properti `original*` tidak dideklarasikan pada kelas sehingga memicu deprecation properti dinamis di PHP 8.2+. Selain itu, tidak ada satu pun test di file ini yang memodifikasi `config()` secara langsung, sehingga backup di `setUp()`/`tearDown()` sebenarnya tidak melindungi mutasi `Env::getRepository()` (yang sudah ditangani masing-masing `try...finally`).
- Baris 43-59: `test_google_redirect_uri_trims_trailing_slash()` hanya mengubah `APP_URL` tanpa menghapus `GOOGLE_REDIRECT_URI` (jika `config/services.php` mendukung override env tersebut). Bila `.env` lokal mengisi `GOOGLE_REDIRECT_URI` kustom, test bisa gagal meski `APP_URL` sudah benar.
- Baris 148 dan 150: Nomor telepon pemilik (`62895330031313`) di-hardcode di dalam test; bila nomor cadangan kos diganti di `config/services.php`, test ini otomatis gagal sampai ikut disesuaikan.

## `tests/Unit/ExampleTest.php` (16 baris)

**Konteks File**
File ini adalah contoh unit test bawaan kerangka Laravel yang belum dihapus. Berbeda dari mayoritas file lain di `tests/Unit/`, `ExampleTest` langsung mewarisi `PHPUnit\Framework\TestCase` sehingga tidak mem-boot container Laravel, tidak menjalankan `tests/TestCase::setUp()`, dan tidak menyentuh kode aplikasi mana pun.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace, import PHPUnit murni, dan deklarasi kelas
```php
<?php

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;

class ExampleTest extends TestCase
{
```
- Arti: Mendefinisikan kelas `ExampleTest` di namespace `Tests\Unit` yang langsung turun dari `PHPUnit\Framework\TestCase`.
- Fungsi: Memberi akses ke assertion dasar PHPUnit tanpa menginisialisasi framework Laravel.
- Kegunaan: Dipakai sebagai smoke check bawaan bahwa runner PHPUnit dan autoloader Composer terpasang dengan benar.
- Manfaat & Dampak: Eksekusinya berlangsung dalam hitungan milidetik. Menghapus file ini tidak memengaruhi cakupan kode bisnis `asri-boarding-house` sama sekali.

#### Baris 9-16: Method `test_that_true_is_true` dan penutup kelas
```php
    /**
     * A basic test example.
     */
    public function test_that_true_is_true(): void
    {
        $this->assertTrue(true);
    }
}
```
- Arti: Satu method test tunggal yang memeriksa apakah nilai literal boolean `true` bernilai `true`.
- Fungsi: Menjalankan satu assertion tautologi `assertTrue(true)` lalu menutup blok method dan kelas.
- Kegunaan: Placeholder bawaan instalasi awal Laravel agar perintah `php artisan test` langsung memiliki minimal satu test hijau.
- Manfaat & Dampak: Tidak ada logika domain yang diuji di sini; jika diubah menjadi `assertTrue(false)`, test gagal hanya karena literalnya sendiri.

**Catatan Baris Kritis**
- File ini murni boilerplate bawaan Laravel tanpa jalur keamanan kritis atau keterkaitan dengan kode produksi.

## `tests/Unit/FasilitasTest.php` (52 baris)

**Konteks File**
File ini menguji accessor `emoji` pada model `App\Models\Fasilitas`, yang menerjemahkan slug nama ikon menjadi karakter emoji untuk ditampilkan di antarmuka daftar fasilitas kos. Karena kedua test membuat record lewat `Fasilitas::create()`, file ini mewarisi `Tests\TestCase` dan memakai trait `RefreshDatabase` agar tabel `fasilitas` tersedia dan selalu bersih.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, import model, dan `RefreshDatabase`
```php
<?php

namespace Tests\Unit;

use Tests\TestCase;
use App\Models\Fasilitas;
use Illuminate\Foundation\Testing\RefreshDatabase;

class FasilitasTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `FasilitasTest` di namespace `Tests\Unit`, mewarisi `Tests\TestCase`, mengimpor model `Fasilitas`, serta mengaktifkan trait `RefreshDatabase`.
- Fungsi: Menjalankan migrasi database SQLite `:memory:` dan mengisolasi perubahan data per method test.
- Kegunaan: Menyiapkan tabel fasilitas agar method `Fasilitas::create()` di bawahnya bisa menyimpan record nyata.
- Manfaat & Dampak: Tanpa `RefreshDatabase`, query `INSERT` akan gagal karena tabel belum dibuat. Di sisi lain, jika accessor `emoji` tidak bergantung pada kolom hasil DB, `new Fasilitas(...)` sebenarnya sudah cukup tanpa biaya migrasi.

#### Baris 13-34: Pembuatan tiga data fasilitas dengan ikon yang dikenal
```php
    public function test_emoji_returns_correct_symbol_for_known_icons()
    {
        $fas1 = Fasilitas::create([
            'nama' => 'WiFi Gratis',
            'ikon' => 'wifi',
            'deskripsi' => 'WiFi cepat',
            'is_active' => true
        ]);

        $fas2 = Fasilitas::create([
            'nama' => 'AC Hemat Energi',
            'ikon' => 'snowflake',
            'deskripsi' => 'AC dingin',
            'is_active' => true
        ]);

        $fas3 = Fasilitas::create([
            'nama' => 'Listrik Token',
            'ikon' => 'bolt',
            'deskripsi' => 'Listrik mandiri',
            'is_active' => true
        ]);
```
- Arti: Memasukkan tiga baris fasilitas aktif ke database dengan nilai `ikon` masing-masing `'wifi'`, `'snowflake'`, dan `'bolt'`.
- Fungsi: Menjalankan tiga operasi `INSERT` Eloquent ke tabel fasilitas (sekaligus secara tidak langsung mengecek bahwa keempat kolom tersebut bisa di-mass assign lewat `$fillable`).
- Kegunaan: Menyediakan sampel representatif untuk tiga pemetaan ikon yang umum dipakai di halaman fasilitas kos.
- Manfaat & Dampak: Karena memakai `create()`, perubahan skema atau `$fillable` pada `nama`, `ikon`, `deskripsi`, atau `is_active` otomatis terdeteksi di sini.

#### Baris 36-39: Verifikasi output accessor `emoji` untuk ikon dikenal
```php
        $this->assertEquals('📶', $fas1->emoji);
        $this->assertEquals('❄️', $fas2->emoji);
        $this->assertEquals('⚡', $fas3->emoji);
    }
```
- Arti: Memastikan atribut dinamis `$fas->emoji` mengembalikan emoji sinyal, kepingan salju, dan petir sesuai nama ikonnya.
- Fungsi: Memicu accessor `getEmojiAttribute()` atau `emoji(): Attribute` pada masing-masing instance `Fasilitas`, lalu membandingkan hasilnya memakai `assertEquals()`.
- Kegunaan: Mengunci konsistensi simbol visual di Blade atau notifikasi yang membaca `$fasilitas->emoji`.
- Manfaat & Dampak: Perlu diperhatikan bahwa `'❄️'` mengandung variation selector Unicode (`U+FE0F`); jika implementasi di model `Fasilitas` menyimpan `'❄'` tanpa variation selector, assertion ini akan gagal meski tampilannya mirip.

#### Baris 41-52: Pengujian fallback emoji untuk ikon tidak dikenal
```php
    public function test_emoji_returns_fallback_symbol_for_unknown_icons()
    {
        $fas = Fasilitas::create([
            'nama' => 'Fasilitas Misterius',
            'ikon' => 'unknown-icon-name',
            'deskripsi' => 'Misteri',
            'is_active' => true
        ]);

        $this->assertEquals('🏠', $fas->emoji);
    }
}
```
- Arti: Menyimpan satu fasilitas dengan slug ikon `'unknown-icon-name'` lalu mengecek bahwa accessor `emoji` mengembalikan emoji rumah sebagai nilai cadangan.
- Fungsi: Menguji cabang `default` pada `match` atau lookup array di accessor `emoji` milik model `Fasilitas`.
- Kegunaan: Menjaga tampilan kartu fasilitas tetap memiliki ikon walau admin mengetik nama ikon baru yang belum terdaftar di daftar pemetaan.
- Manfaat & Dampak: Jika cabang fallback dihapus atau diubah dari simbol rumah ke string kosong, test ini langsung gagal dan mencegah layout kartu tampil bolong.

**Catatan Baris Kritis**
- Baris 15-38: Test ini hanya memverifikasi tiga slug ikon (`wifi`, `snowflake`, `bolt`) dan satu ikon asing; slug lain yang mungkin ada di `Fasilitas::emoji` (atau nilai `ikon` bernilai `null`/string kosong) belum ikut diuji.

## `tests/Unit/HandlesReservationSessionTest.php` (178 baris)

**Konteks File**
File ini menguji trait `App\Traits\HandlesReservationSession`, khususnya method `protected storeReservationSessionState(Request $request)` yang dipakai controller saat tamu yang belum login menekan tombol reservasi. Trait tersebut menyimpan pilihan `tipe_sewa` dan `durasi` ke session serta mencatat `url.intended` untuk redirect pasca-login, sambil menyaring URL blacklist, domain eksternal, serangan domain prefix spoofing, dan self-redirect agar tidak menimbulkan celah open redirect atau infinite loop.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Namespace, import, dan properti objek dummy
```php
<?php

namespace Tests\Unit;

use App\Traits\HandlesReservationSession;
use Illuminate\Http\Request;
use Tests\TestCase;

class HandlesReservationSessionTest extends TestCase
{
    private object $dummy;
```
- Arti: Mendeklarasikan `HandlesReservationSessionTest` di `Tests\Unit`, mengimpor trait target dan `Illuminate\Http\Request`, serta menyiapkan properti `$dummy` bertipe `object`.
- Fungsi: Karena trait PHP tidak bisa di-instansiasi langsung, test menyimpan instance kelas anonim ke `$this->dummy`.
- Kegunaan: Menguji perilaku `HandlesReservationSession` secara terisolasi tanpa terikat pada controller tertentu atau rute auth.
- Manfaat & Dampak: Pewarisan `Tests\TestCase` menyediakan helper session (`session(...)`) dan `$this->from(...)` yang dibutuhkan semua method test di kelas ini.

#### Baris 13-26: Pembuatan anonymous class pembuka method `protected` di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();

        $this->dummy = new class {
            use HandlesReservationSession;
            
            // Expose protected methods for testing if needed
            public function callStoreReservationSessionState(Request $request): string
            {
                return $this->storeReservationSessionState($request);
            }
        };
    }
```
- Arti: Membuat kelas anonim yang memasang trait `HandlesReservationSession` dan menambahkan wrapper publik `callStoreReservationSessionState()` untuk memanggil method `protected storeReservationSessionState()`.
- Fungsi: Membuka visibilitas method `protected` tanpa perlu memakai `ReflectionMethod`, sekaligus memaksa return type `: string` sesuai kontrak method aslinya.
- Kegunaan: Menjadi pintu masuk bagi seluruh sembilan method test di file ini.
- Manfaat & Dampak: Lebih rapi dan aman tipe daripada reflection; jika signature atau return type `storeReservationSessionState()` berubah (misalnya jadi `?string` atau `void`), PHP langsung memunculkan `TypeError` saat wrapper dipanggil.

#### Baris 28-42: Penyimpanan `tipe_sewa` dan `durasi` ke session
```php
    /**
     * Test menyimpan parameter reservasi tipe sewa dan durasi ke dalam session.
     */
    public function test_stores_reservation_parameters_in_session(): void
    {
        $request = Request::create('/reserve', 'POST', [
            'tipe_sewa' => 'harian',
            'durasi' => '3',
        ]);

        $this->dummy->callStoreReservationSessionState($request);

        $this->assertEquals('harian', session('reservasi_tipe_sewa'));
        $this->assertEquals('3', session('reservasi_durasi'));
    }
```
- Arti: Mengirim `POST /reserve` berisi `tipe_sewa=harian` dan `durasi=3`, lalu memastikan keduanya tersimpan di session dengan key `reservasi_tipe_sewa` dan `reservasi_durasi`.
- Fungsi: Memanggil method trait dengan request sintetis lalu membaca ulang store session `array` melalui helper `session()`.
- Kegunaan: Menjaga pilihan durasi dan tipe sewa calon penyewa tetap utuh setelah mereka dialihkan ke halaman login atau registrasi.
- Manfaat & Dampak: Kalau nama key session diubah di trait tetapi belum disesuaikan di form reservasi pasca-login, test ini langsung menangkap ketidaksesuaiannya.

#### Baris 44-56: Tidak menimpa session saat parameter tidak dikirim
```php
    /**
     * Test tidak menyimpan parameter reservasi jika input request kosong.
     */
    public function test_does_not_overwrite_session_if_parameters_are_absent(): void
    {
        session(['reservasi_tipe_sewa' => 'bulanan']);
        
        $request = Request::create('/reserve', 'POST'); // Tanpa input

        $this->dummy->callStoreReservationSessionState($request);

        $this->assertEquals('bulanan', session('reservasi_tipe_sewa'));
    }
```
- Arti: Mengisi `reservasi_tipe_sewa` dengan `'bulanan'` terlebih dahulu, menjalankan method trait memakai request tanpa payload, lalu memastikan nilai `'bulanan'` tidak tertimpa menjadi `null`.
- Fungsi: Menguji bahwa trait mengecek keberadaan/keterisian input (`$request->filled(...)`) sebelum memanggil `session()->put(...)`.
- Kegunaan: Mencegah pilihan sewa yang sudah dipilih pengguna hilang ketika mereka membuka halaman login atau pindah antar-tab auth tanpa membawa parameter ulang.
- Manfaat & Dampak: Tanpa guard ini, user yang bolak-balik antara form login dan register harus memilih ulang paket sewa dari awal.

#### Baris 58-71: Pencatatan `url.intended` untuk URL lokal yang valid
```php
    /**
     * Test mencatat url.intended jika URL sebelumnya valid, lokal, dan bukan blacklist.
     */
    public function test_saves_intended_url_when_valid_local_and_not_excluded(): void
    {
        $this->from('http://localhost/rooms/kamar-asri-1');
        
        $request = Request::create('/reserve', 'GET');
        $request->headers->set('HOST', 'localhost');

        $this->dummy->callStoreReservationSessionState($request);

        $this->assertEquals('http://localhost/rooms/kamar-asri-1', session('url.intended'));
    }
```
- Arti: Menyetel URL sebelumnya (`url()->previous()`) ke halaman detail kamar di `localhost`, memastikan header `HOST` cocok, lalu mengecek bahwa URL tersebut disimpan ke `session('url.intended')`.
- Fungsi: `$this->from(...)` mengisi session `_previous.url` yang dibaca helper `url()->previous()`; `$request->headers->set('HOST', 'localhost')` menyamakan host request dengan host URL sebelumnya.
- Kegunaan: Memungkinkan Laravel mengarahkan pengguna kembali tepat ke halaman kamar yang tadi mereka lihat begitu login berhasil.
- Manfaat & Dampak: Jika header `HOST` tidak diset manual pada `Request::create()`, host default bisa berbeda dari `APP_URL` dan membuat pengecekan domain lokal gagal.

#### Baris 73-85: Daftar URL autentikasi yang diblokir dari `url.intended`
```php
    /**
     * Test menghindari penyimpanan url.intended jika URL sebelumnya adalah halaman login, register, dll.
     */
    public function test_does_not_save_intended_url_if_excluded(): void
    {
        $excludedUrls = [
            'http://localhost/login',
            'http://localhost/register',
            'http://localhost/forgot-password',
            'http://localhost/reset-password',
            'http://localhost/auth/google',
            'http://localhost/logout',
        ];
```
- Arti: Mendefinisikan array berisi enam path autentikasi yang tidak boleh dicatat sebagai tujuan redirect pasca-login.
- Fungsi: Menjadi daftar kasus uji bagi loop pengecekan blacklist di baris berikutnya, mencakup login, register, lupa password, reset password, OAuth Google, dan logout.
- Kegunaan: Mencegah pengguna yang baru login malah dilempar kembali ke `/logout` (langsung keluar lagi) atau `/login`.
- Manfaat & Dampak: Mengelompokkan semua URL pengecualian dalam satu array membuat penambahan rute auth baru tinggal menyisipkan satu baris string.

#### Baris 87-98: Loop verifikasi penolakan setiap URL blacklist
```php
        foreach ($excludedUrls as $url) {
            session()->forget('url.intended');
            $this->from($url);

            $request = Request::create('/reserve', 'GET');
            $request->headers->set('HOST', 'localhost');

            $this->dummy->callStoreReservationSessionState($request);

            $this->assertNull(session('url.intended'), "Fails to exclude URL: {$url}");
        }
    }
```
- Arti: Mengulangi setiap URL di `$excludedUrls`, membersihkan `url.intended` sebelumnya, memanggil trait, dan memastikan `url.intended` tetap `null`.
- Fungsi: `session()->forget('url.intended')` memastikan iterasi sebelumnya tidak mengotori iterasi berikutnya. Pesan kegagalan mencantumkan `{$url}` agar langsung terlihat path mana yang bocor dari blacklist.
- Kegunaan: Menjaga konsistensi seluruh jalur pengecualian autentikasi di `HandlesReservationSession`.
- Manfaat & Dampak: Jika salah satu path (misalnya `/auth/google`) terlewat dari filter trait, test langsung melaporkan URL persis yang lolos.

#### Baris 100-113: Penolakan domain eksternal (proteksi open redirect)
```php
    /**
     * Test menghindari open redirect dengan tidak mencatat url.intended jika URL eksternal/berbeda domain.
     */
    public function test_does_not_save_intended_url_if_external_domain(): void
    {
        $this->from('https://malicious-website.com/phishing');

        $request = Request::create('/reserve', 'GET');
        $request->headers->set('HOST', 'localhost');

        $this->dummy->callStoreReservationSessionState($request);

        $this->assertNull(session('url.intended'));
    }
```
- Arti: Menyimulasikan referrer/previous URL dari `https://malicious-website.com/phishing` sementara `HOST` adalah `localhost`, lalu memastikan `url.intended` tidak disimpan.
- Fungsi: Menguji validasi host pada `HandlesReservationSession` agar tautan eksternal ditolak mentah-mentah.
- Kegunaan: Menutup celah keamanan open redirect di mana penyerang mengirim link login yang setelah berhasil mengarahkan korban ke situs phishing.
- Manfaat & Dampak: Kegagalan pada test ini menandakan bug keamanan langsung pada alur login/reservasi.

#### Baris 115-130: Tidak menimpa `url.intended` yang sudah tersimpan
```php
    /**
     * Test tidak menimpa url.intended yang sudah ada sebelumnya di session.
     */
    public function test_does_not_overwrite_existing_intended_url(): void
    {
        session(['url.intended' => 'http://localhost/rooms/original-choice']);
        
        $this->from('http://localhost/rooms/new-choice');

        $request = Request::create('/reserve', 'GET');
        $request->headers->set('HOST', 'localhost');

        $this->dummy->callStoreReservationSessionState($request);

        $this->assertEquals('http://localhost/rooms/original-choice', session('url.intended'));
    }
```
- Arti: Menaruh URL `original-choice` di `url.intended`, lalu memanggil trait dengan previous URL `new-choice`, dan memastikan nilai lama tetap dipertahankan.
- Fungsi: Memverifikasi adanya pengecekan `!session()->has('url.intended')` di dalam trait.
- Kegunaan: Menjaga tujuan awal pengguna (misalnya kamar yang diklik sebelum pindah ke halaman lain saat login) tidak tertimpa halaman perantara.
- Manfaat & Dampak: Mencegah pengalaman membingungkan ketika pengguna diarahkan ke halaman kedua alih-alih kamar yang pertama kali mereka klik.

#### Baris 132-145: Pemblokiran domain prefix spoofing
```php
    /**
     * Test memblokir domain prefix spoofing open redirect (misal localhost.attacker.com).
     */
    public function test_blocks_domain_prefix_spoofing_open_redirect(): void
    {
        $this->from('http://localhost.attacker.com/phishing');

        $request = Request::create('/reserve', 'GET');
        $request->headers->set('HOST', 'localhost');

        $this->dummy->callStoreReservationSessionState($request);

        $this->assertNull(session('url.intended'));
    }
```
- Arti: Menguji URL tipuan `http://localhost.attacker.com/phishing` yang diawali string `http://localhost` tetapi domain aslinya `attacker.com`, lalu memastikan `url.intended` tetap `null`.
- Fungsi: Menangkap implementasi validasi naif berbasis `str_starts_with($previous, $request->getSchemeAndHttpHost())` yang keliru meloloskan `localhost.attacker.com`.
- Kegunaan: Memastikan trait benar-benar membandingkan hasil `parse_url(..., PHP_URL_HOST)` secara persis (`===`), bukan kecocokan awalan string.
- Manfaat & Dampak: Menutup salah satu bypass open redirect paling umum di aplikasi web.

#### Baris 147-161: Tidak menimpa session saat parameter bernilai string kosong
```php
    /**
     * Test tidak menyimpan parameter reservasi jika input bernilai string kosong.
     */
    public function test_does_not_overwrite_session_if_parameters_are_empty_string(): void
    {
        session(['reservasi_tipe_sewa' => 'bulanan']);

        $request = Request::create('/reserve', 'POST', [
            'tipe_sewa' => '',
        ]);

        $this->dummy->callStoreReservationSessionState($request);

        $this->assertEquals('bulanan', session('reservasi_tipe_sewa'));
    }
```
- Arti: Mirip dengan test parameter absent, tetapi kali ini key `tipe_sewa` tetap dikirim dengan nilai string kosong `''`, dan nilai session `'bulanan'` harus tetap bertahan.
- Fungsi: Membedakan `$request->has()` (yang mengembalikan `true` untuk `''`) dengan `$request->filled()` (yang mengembalikan `false` untuk `''`).
- Kegunaan: Melindungi session saat form mengirim hidden input `tipe_sewa=""` yang tidak diisi.
- Manfaat & Dampak: Jika seseorang mengganti `filled()` menjadi `has()` di trait, test ini langsung menangkap bug-nya.

#### Baris 163-178: Pencegahan self-referencing `url.intended`
```php
    /**
     * Test mencegah self-referencing url.intended (prevents infinite redirect loop).
     */
    public function test_prevents_self_referencing_intended_url(): void
    {
        $currentUrl = 'http://localhost/reserve';
        $this->from($currentUrl);

        $request = Request::create('/reserve', 'GET');
        $request->headers->set('HOST', 'localhost');

        $this->dummy->callStoreReservationSessionState($request);

        $this->assertNull(session('url.intended'));
    }
}
```
- Arti: Menyetel previous URL sama persis dengan URL request saat ini (`http://localhost/reserve`), lalu memastikan `url.intended` tidak disimpan.
- Fungsi: Menguji perbandingan antara URL sebelumnya dan URL saat ini (`$request->fullUrl()` atau `$request->url()`) agar halaman tidak menunjuk dirinya sendiri sebagai tujuan redirect.
- Kegunaan: Mencegah redirect loop tak berujung jika pengguna me-refresh atau mengklik ulang route reservasi yang sama.
- Manfaat & Dampak: Nilai kembalian `string` dari `callStoreReservationSessionState()` sendiri belum pernah di-assert di sembilan test ini; seluruh assertion hanya mengecek efek samping pada session.

**Catatan Baris Kritis**
- Baris 103-113 dan 135-145: Kedua test ini menjadi pengaman utama terhadap celah open redirect; variasi serangan seperti scheme-relative URL (`//attacker.com`), userinfo spoofing (`http://localhost@attacker.com`), atau perbedaan port (`http://localhost:9999`) belum tercakup dan layak dipertimbangkan bila trait diubah.
- Baris 21: Wrapper mengembalikan `: string`, namun belum ada satu pun test yang memeriksa isi nilai string kembalian dari `storeReservationSessionState()`.

## `tests/Unit/HasSanitizedInputTest.php` (136 baris)

**Konteks File**
File ini menguji trait `App\Http\Requests\Traits\HasSanitizedInput`, yang biasa dipasang pada kelas `FormRequest` di `asri-boarding-house` untuk membersihkan input uang, nomor HP, email, spasi, maupun callback kustom sebelum validasi berjalan. Karena `HasSanitizedInput` memanggil method milik `FormRequest` (seperti `replace()` dan `all()`), `setUp()` membungkus trait ke dalam kelas anonim yang mewarisi `Illuminate\Foundation\Http\FormRequest`.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, import (termasuk satu import tak terpakai), dan properti
```php
<?php

namespace Tests\Unit;


use PHPUnit\Framework\Attributes\Test;
use App\Http\Requests\Traits\HasSanitizedInput;
use Illuminate\Foundation\Http\FormRequest;
use Tests\TestCase;

class HasSanitizedInputTest extends TestCase
{
    private object $dummyRequest;
```
- Arti: Mendeklarasikan `HasSanitizedInputTest` di `Tests\Unit`, mengimpor trait `HasSanitizedInput` dan `FormRequest`, lalu menyiapkan properti `$dummyRequest`.
- Fungsi: Baris 6 mengimpor atribut `PHPUnit\Framework\Attributes\Test`, tetapi tidak pernah dipakai di bawah karena semua method menggunakan prefiks `test_`.
- Kegunaan: Menyiapkan lingkungan unit test untuk trait sanitasi `FormRequest`.
- Manfaat & Dampak: Import tak terpakai tidak membuat PHP error, tetapi memicu warning pada linter/static analyzer dan menambah noise saat membaca dependensi file.

#### Baris 15-27: Anonymous `FormRequest` dan wrapper sanitasi massal di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();

        $this->dummyRequest = new class extends FormRequest {
            use HasSanitizedInput;

            public function testSanitizeInputs(array $inputData, array $rules): array
            {
                $this->replace($inputData);
                $this->sanitizeInputs($rules);
                return $this->all();
            }
```
- Arti: Membuat subclass anonim dari `FormRequest` yang memakai `HasSanitizedInput`, lalu menambahkan helper `testSanitizeInputs()` untuk mengganti seluruh input request, menjalankan `sanitizeInputs()`, dan mengembalikan hasilnya.
- Fungsi: `$this->replace($inputData)` menyuntikkan payload tanpa membuat request HTTP penuh; `sanitizeInputs($rules)` memproses field sesuai aturan dan menuliskannya kembali ke parameter request; `$this->all()` mengambil state akhir input.
- Kegunaan: Menyimulasikan perilaku `prepareForValidation()` di `FormRequest` asli secara ringan dan deterministik.
- Manfaat & Dampak: Memisahkan pengujian sanitasi dari aturan validasi dan otorisasi `FormRequest` sungguhan.

#### Baris 29-49: Wrapper method sanitasi tunggal dan proxy deprecated
```php
            public function testSingleCurrency(mixed $val): mixed
            {
                return $this->sanitizeCurrency($val);
            }

            public function testSinglePhone(?string $val): string
            {
                return $this->sanitizePhoneNumber($val);
            }

            public function testSingleEmail(?string $val): string
            {
                return $this->sanitizeEmail($val);
            }

            public function testDeprecatedPhone(?string $val): string
            {
                return $this->bersihkanNomorHp($val);
            }
        };
    }
```
- Arti: Mengekspos empat method `protected` pada trait (`sanitizeCurrency`, `sanitizePhoneNumber`, `sanitizeEmail`, dan alias lama `bersihkanNomorHp`) melalui wrapper `public`.
- Fungsi: Masing-masing method meneruskan argumen apa adanya ke trait dan mengembalikan nilainya dengan type hint eksplisit (`mixed` untuk mata uang, `string` untuk telepon dan email).
- Kegunaan: Memungkinkan pengujian langsung per helper sanitasi sebelum menguji pemanggilan batch.
- Manfaat & Dampak: Type hint pada wrapper ikut memverifikasi bahwa `sanitizePhoneNumber(null)` dan `sanitizeEmail(null)` tetap mengembalikan `string`, bukan `null`.

#### Baris 51-58: Pengujian `sanitizeCurrency()`
```php
    /**
     * Test single currency sanitization.
     */
    public function test_sanitizes_currency_correctly(): void
    {
        $this->assertEquals(1500000.0, $this->dummyRequest->testSingleCurrency('Rp 1.500.000'));
        $this->assertEquals(750000.5, $this->dummyRequest->testSingleCurrency('750000,50'));
    }
```
- Arti: Memastikan string `'Rp 1.500.000'` dikonversi menjadi `1500000.0` dan `'750000,50'` menjadi `750000.5`.
- Fungsi: Menguji delegasi `HasSanitizedInput::sanitizeCurrency()` untuk format ribuan titik plus prefiks `Rp` serta desimal koma gaya Indonesia.
- Kegunaan: Memastikan nominal sewa atau biaya yang diketik admin dengan format Rupiah berubah menjadi angka sebelum divalidasi `numeric`.
- Manfaat & Dampak: Karena memakai `assertEquals()` (bukan `assertSame()`), perbedaan tipis antara `int` dan `float` masih lolos, sedangkan salah posisi titik/koma langsung terdeteksi.

#### Baris 60-68: Pengujian `sanitizePhoneNumber()` pada nomor normal dan pendek
```php
    /**
     * Test single phone number sanitization does not mutate short input to empty string.
     */
    public function test_sanitizes_phone_number_without_truncating_short_inputs(): void
    {
        $this->assertEquals('628123456789', $this->dummyRequest->testSinglePhone('08123456789'));
        // Short phone input should normalize to 628123 without truncating to empty string
        $this->assertEquals('628123', $this->dummyRequest->testSinglePhone('08123'));
    }
```
- Arti: Mengecek bahwa `'08123456789'` dinormalisasi menjadi `'628123456789'`, dan nomor pendek tidak valid `'08123'` tetap diubah menjadi `'628123'` tanpa dikosongkan menjadi `''`.
- Fungsi: Memastikan trait hanya menormalisasi awalan `08` ke `628` tanpa memotong atau mengosongkan input pendek secara sepihak.
- Kegunaan: Penting agar validator `min:` atau regex nomor HP di Laravel masih bisa menampilkan pesan error yang tepat ke pengguna (alih-alih pesan `required` karena inputnya dikosongkan saat sanitasi).
- Manfaat & Dampak: Mencegah regresi jika suatu saat seseorang menambahkan aturan `if (strlen < 10) return ''` di helper sanitasi.

#### Baris 70-77: Pengujian `sanitizeEmail()`
```php
    /**
     * Test single email sanitization.
     */
    public function test_sanitizes_email_correctly(): void
    {
        $this->assertEquals('user@example.com', $this->dummyRequest->testSingleEmail('  USER@EXAMPLE.COM  '));
        $this->assertEquals('', $this->dummyRequest->testSingleEmail(null));
    }
```
- Arti: Memastikan spasi di kiri/kanan email dipangkas, huruf kapital diubah ke huruf kecil, dan input `null` berubah menjadi string kosong `''`.
- Fungsi: Memanggil `sanitizeEmail()` dua kali dengan string kotor dan `null`.
- Kegunaan: Mencegah duplikasi akun akibat perbedaan huruf besar/kecil atau kegagalan validasi `email` karena pengguna tidak sengaja menyisipkan spasi di ujung.
- Manfaat & Dampak: Perlu waspada bila ada form dengan field email opsional (`nullable|email`): string kosong `''` harus ditangani middleware `ConvertEmptyStringsToNull` atau aturan sanitasi yang tepat.

#### Baris 79-85: Pengujian method lama `bersihkanNomorHp()`
```php
    /**
     * Test deprecated bersihkanNomorHp method proxies to sanitizePhoneNumber.
     */
    public function test_deprecated_phone_method_proxies_properly(): void
    {
        $this->assertEquals('628123456789', $this->dummyRequest->testDeprecatedPhone('08123456789'));
    }
```
- Arti: Memastikan method berbahasa Indonesia `bersihkanNomorHp()` masih berfungsi dan meneruskan panggilan ke `sanitizePhoneNumber()`.
- Fungsi: Menjaga kompatibilitas mundur (backward compatibility) bagi `FormRequest` lama yang mungkin belum dimigrasikan ke nama method berbahasa Inggris.
- Kegunaan: Memberi jaring pengaman selama masa transisi penamaan API internal proyek.
- Manfaat & Dampak: Bila `bersihkanNomorHp()` dihapus sebelum seluruh pemanggilnya direfactor, test ini langsung gagal sebagai pengingat.

#### Baris 87-106: Penyiapan data dan aturan sanitasi batch deklaratif
```php
    /**
     * Test batch input sanitization via sanitizeInputs().
     */
    public function test_performs_batch_sanitization_declaratively(): void
    {
        $input = [
            'email'      => ' USER@EXAMPLE.COM ',
            'no_hp'      => '0812-3456-7890',
            'harga_sewa' => 'Rp 2.500.000',
            'catatan'    => '  bebas  ',
            'custom'     => 'hello world',
        ];

        $rules = [
            'email'      => 'email',
            'no_hp'      => 'phone',
            'harga_sewa' => 'currency',
            'catatan'    => 'trim',
            'custom'     => fn ($val) => strtoupper($val),
        ];
```
- Arti: Menyiapkan lima field input kotor beserta array aturan `$rules` yang memetakan setiap field ke tipe sanitizer (`email`, `phone`, `currency`, `trim`, dan arrow function `strtoupper`).
- Fungsi: Menguji seluruh variasi aturan yang didukung `sanitizeInputs()`, baik berupa keyword string bawaan maupun `callable`/closure kustom.
- Kegunaan: Mencerminkan pola pemakaian nyata di `FormRequest` pendaftaran penyewa atau input tagihan yang membersihkan banyak kolom sekaligus dalam satu panggilan.
- Manfaat & Dampak: Pengujian gabungan ini memastikan kelima cabang di `sanitizeInputs()` tidak saling menimpa key lain.

#### Baris 108-115: Eksekusi dan verifikasi hasil sanitasi batch
```php
        $result = $this->dummyRequest->testSanitizeInputs($input, $rules);

        $this->assertEquals('user@example.com', $result['email']);
        $this->assertEquals('6281234567890', $result['no_hp']);
        $this->assertEquals(2500000.0, $result['harga_sewa']);
        $this->assertEquals('bebas', $result['catatan']);
        $this->assertEquals('HELLO WORLD', $result['custom']);
    }
```
- Arti: Menjalankan `testSanitizeInputs()` lalu memeriksa kelima nilai hasil sanitasi satu per satu.
- Fungsi: Memastikan `email` ter-lowercase dan ter-trim, tanda hubung di `no_hp` hilang dan berawalan `62`, `harga_sewa` jadi `2500000.0`, `catatan` ter-trim, dan `custom` menjadi `'HELLO WORLD'`.
- Kegunaan: Memverifikasi kontrak keluaran `$this->all()` setelah sanitasi massal selesai.
- Manfaat & Dampak: Jika salah satu cabang rule (misalnya `is_callable($rule)`) rusak, assertion field terkait langsung gagal dengan jelas.

#### Baris 117-136: Mengabaikan field yang tidak ada di input
```php
    /**
     * Test sanitizeInputs ignores fields not present in input.
     */
    public function test_sanitize_inputs_ignores_missing_fields(): void
    {
        $input = [
            'email' => 'TEST@TEST.COM',
        ];

        $rules = [
            'email' => 'email',
            'no_hp' => 'phone',
        ];

        $result = $this->dummyRequest->testSanitizeInputs($input, $rules);

        $this->assertEquals('test@test.com', $result['email']);
        $this->assertArrayNotHasKey('no_hp', $result);
    }
}
```
- Arti: Memberikan input yang hanya berisi `email` sementara `$rules` juga mencantumkan `no_hp`, lalu memastikan `no_hp` tidak tiba-tiba disuntikkan ke hasil request sebagai `''` atau `null`.
- Fungsi: `assertArrayNotHasKey('no_hp', $result)` mengecek bahwa `sanitizeInputs()` melewati key yang tidak dikirim lewat `array_key_exists` atau `$this->has()`.
- Kegunaan: Mencegah bug pada request `PATCH`/update parsial yang bisa menimpa kolom `no_hp` lama dengan string kosong hanya karena user cuma memperbarui email.
- Manfaat & Dampak: Menjaga aturan validasi `sometimes` tetap bekerja normal di Laravel karena field yang absen tidak dibuat-buat keberadaannya.

**Catatan Baris Kritis**
- Baris 6: `use PHPUnit\Framework\Attributes\Test;` tidak digunakan di file ini.
- Baris 90-135: Test belum mencakup kasus ketika field dikirim dengan nilai `null` atau array, maupun ketika nama aturan string di `$rules` tidak dikenali (apakah diabaikan diam-diam atau melempar exception).

## `tests/Unit/KamarTest.php` (99 baris)

**Konteks File**
File ini menguji dua tanggung jawab model `App\Models\Kamar`: accessor `foto_url` (termasuk fallback foto Unsplash berdasarkan tipe kamar) serta tiga method kalkulasi harga (`kalkulasiHargaDasar`, `kalkulasiHargaSewa`, dan `kalkulasiMinimalDp`). Dua test pertama menyentuh database dan `Storage::fake('public')`, sementara tiga test kalkulasi hanya memakai instance `new Kamar(...)` di memori.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, import `Kamar` dan `Storage`, serta `RefreshDatabase`
```php
<?php

namespace Tests\Unit;

use Tests\TestCase;
use App\Models\Kamar;
use Illuminate\Support\Facades\Storage;
use Illuminate\Foundation\Testing\RefreshDatabase;

class KamarTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendefinisikan `KamarTest` yang mewarisi `Tests\TestCase`, mengimpor model `Kamar` dan facade `Storage`, lalu memasang `RefreshDatabase`.
- Fungsi: Menyiapkan tabel `kamar` di SQLite `:memory:` serta akses filesystem palsu untuk pengujian upload foto.
- Kegunaan: Mendukung test `foto_url` yang memanggil `Kamar::create()` dan `Storage::fake('public')`.
- Manfaat & Dampak: Tanpa `RefreshDatabase`, dua method pertama akan gagal karena tabel belum termigrasi atau `nomor_kamar` unik saling bertabrakan.

#### Baris 14-30: Pengujian `foto_url` ketika file ada di disk `public`
```php
    public function test_foto_url_returns_storage_path_when_file_exists()
    {
        Storage::fake('public');
        Storage::disk('public')->put('rooms/test-room.jpg', 'fake content');

        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'deluxe',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'foto' => 'rooms/test-room.jpg',
            'status' => 'tersedia'
        ]);

        $this->assertEquals(asset('storage/rooms/test-room.jpg'), $kamar->foto_url);
    }
```
- Arti: Mengaktifkan disk `public` tiruan, menulis file dummy `rooms/test-room.jpg`, menyimpan data kamar yang merujuk ke file itu, lalu memeriksa apakah `$kamar->foto_url` sama dengan `asset('storage/rooms/test-room.jpg')`.
- Fungsi: `Storage::fake('public')` mengalihkan operasi filesystem ke direktori sementara Laravel agar folder `storage/app/public` asli tidak kotor oleh file test. Saat `$kamar->foto_url` diakses, model mengecek keberadaan file di disk `public` dan mengembalikan URL aset publiknya.
- Kegunaan: Memastikan foto kamar yang sudah diunggah admin benar-benar ditayangkan dari symlink `public/storage`.
- Manfaat & Dampak: Jika `Storage::fake('public')` lupa dipanggil, file sampah akan tertinggal di disk proyek dan berpotensi ikut ter-commit.

#### Baris 32-62: Penyiapan tiga kamar tanpa foto untuk tiap tipe
```php
    public function test_foto_url_returns_unsplash_fallback_when_foto_is_empty()
    {
        $kamarVip = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'vip',
            'luas_m2' => 15.0,
            'harga_bulan' => 2000000,
            'foto' => null,
            'status' => 'tersedia'
        ]);

        $kamarDeluxe = Kamar::create([
            'nomor_kamar' => '103',
            'lantai' => 1,
            'tipe' => 'deluxe',
            'luas_m2' => 12.0,
            'harga_bulan' => 1200000,
            'foto' => null,
            'status' => 'tersedia'
        ]);

        $kamarStandar = Kamar::create([
            'nomor_kamar' => '104',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 10.0,
            'harga_bulan' => 800000,
            'foto' => null,
            'status' => 'tersedia'
        ]);
```
- Arti: Membuat tiga record kamar bertipe `vip`, `deluxe`, dan `standar` dengan kolom `foto` bernilai `null`.
- Fungsi: Menyimpan ketiga baris ke tabel `kamar` dengan nomor kamar berbeda (`102`, `103`, `104`).
- Kegunaan: Menyiapkan data uji bagi cabang fallback gambar di accessor `Kamar::foto_url`.
- Manfaat & Dampak: Memastikan setiap kategori kamar yang ada di katalog kos diuji secara terpisah.

#### Baris 64-72: Verifikasi URL fallback Unsplash per tipe kamar
```php
        $this->assertStringContainsString('unsplash.com', $kamarVip->foto_url);
        $this->assertStringContainsString('photo-1618773928121-c32242e63f39', $kamarVip->foto_url);

        $this->assertStringContainsString('unsplash.com', $kamarDeluxe->foto_url);
        $this->assertStringContainsString('photo-1590490360182-c33d57733427', $kamarDeluxe->foto_url);

        $this->assertStringContainsString('unsplash.com', $kamarStandar->foto_url);
        $this->assertStringContainsString('photo-1598928506311-c55ded91a20c', $kamarStandar->foto_url);
    }
```
- Arti: Mengecek bahwa setiap kamar tanpa foto mengarah ke domain `unsplash.com` dengan ID foto yang spesifik untuk masing-masing tipe.
- Fungsi: Menjalankan enam `assertStringContainsString()` terhadap `$kamar->foto_url` tanpa memeriksa query string ukuran gambar di belakang ID foto.
- Kegunaan: Menjaga halaman katalog kamar tidak menampilkan ikon gambar rusak ketika admin belum mengunggah foto asli kamar.
- Manfaat & Dampak: Karena hanya memeriksa substring ID foto, query parameter seperti `?w=800&q=80` masih bebas diubah di model tanpa mematahkan test. Namun bila ID foto Unsplash diganti ke gambar lokal atau aset baru, test ini harus ikut diperbarui.

#### Baris 74-81: Kalkulasi harga dasar harian, mingguan, dan bulanan
```php
    public function test_kalkulasi_harga_dasar_calculates_correctly()
    {
        $kamar = new Kamar(['harga_bulan' => 3000000]);

        $this->assertEquals(200000, $kamar->kalkulasiHargaDasar('harian', 2));
        $this->assertEquals(750000, $kamar->kalkulasiHargaDasar('mingguan', 1));
        $this->assertEquals(9000000, $kamar->kalkulasiHargaDasar('bulanan', 3));
    }
```
- Arti: Dengan harga bulanan Rp 3.000.000, test mengecek bahwa sewa harian 2 hari bernilai Rp 200.000 (100.000/hari, yaitu dibagi 30), mingguan 1 minggu bernilai Rp 750.000 (dibagi 4), dan bulanan 3 bulan bernilai Rp 9.000.000.
- Fungsi: Menginstansiasi `Kamar` langsung di memori (tanpa `create()`) lalu memanggil `kalkulasiHargaDasar($tipe, $durasi)` tiga kali.
- Kegunaan: Mengunci rumus pembagian tarif dasar sewa kamar yang dipakai saat menghitung ringkasan biaya reservasi.
- Manfaat & Dampak: Angka `3000000` dipilih karena habis dibagi 30 dan 4, sehingga hasil tidak mengalami pembulatan desimal. Sayangnya, perilaku pembulatan untuk harga yang tidak habis dibagi (misalnya `1000000 / 30`) belum teruji di sini.

#### Baris 83-89: Kalkulasi harga sewa dengan diskon override
```php
    public function test_kalkulasi_harga_sewa_applies_discount_override()
    {
        $kamar = new Kamar(['harga_bulan' => 1000000]);

        // 2 bulan = 2.000.000, diskon 10% = 1.800.000
        $this->assertEquals(1800000, $kamar->kalkulasiHargaSewa('bulanan', 2, 10.0));
    }
```
- Arti: Memastikan sewa bulanan 2 bulan seharga Rp 1.000.000/bulan dengan diskon 10.0% menghasilkan Rp 1.800.000.
- Fungsi: Memanggil `kalkulasiHargaSewa('bulanan', 2, 10.0)` dengan argumen ketiga sebagai persentase diskon override.
- Kegunaan: Memverifikasi potongan harga untuk paket promo multi-bulan atau diskon manual saat reservasi.
- Manfaat & Dampak: Menjamin `10.0` diperlakukan sebagai 10 persen (bukan 10 rupiah atau 1000 persen).

#### Baris 91-99: Kalkulasi nominal DP minimal
```php
    public function test_kalkulasi_minimal_dp_calculates_correct_percentage()
    {
        config(['reservasi.dp_percentage' => 0.30]);
        $kamar = new Kamar();

        $this->assertEquals(300000, $kamar->kalkulasiMinimalDp(1000000));
        $this->assertEquals(0, $kamar->kalkulasiMinimalDp(0));
    }
}
```
- Arti: Menyetel `reservasi.dp_percentage` ke `0.30`, lalu memastikan DP minimal dari Rp 1.000.000 adalah Rp 300.000 dan dari `0` adalah `0`.
- Fungsi: Menguji bahwa `kalkulasiMinimalDp()` membaca persentase DP dari config dan menanganinya dengan benar untuk total nol.
- Kegunaan: Menjaga konsistensi nominal uang muka yang harus dibayar calon penyewa di Midtrans.
- Manfaat & Dampak: Menyetel config secara eksplisit di baris 93 membuat test ini kebal terhadap perubahan nilai default `RESERVASI_DP_PERCENTAGE` di `.env`.

**Catatan Baris Kritis**
- Baris 78-80 dan 88: Semua angka uji habis dibagi bulat; kasus batas seperti `durasi = 0`, `durasi` negatif, `diskon > 100`, `harga_bulan` tidak habis dibagi 30, atau tipe sewa tidak valid belum diuji.
- Baris 32-72: Belum ada test untuk kasus kolom `foto` berisi path file yang sudah terhapus dari disk `public` (bukan `null`).

## `tests/Unit/KeluhanTest.php` (32 baris)

**Konteks File**
File ini menguji dua accessor presentasi pada model `App\Models\Keluhan`: `kategori_label` (mengubah slug snake_case kategori ke judul rapi) dan `status_badge_class` (mengembalikan nama class CSS badge admin sesuai status keluhan). Walaupun kedua test hanya memakai `new Keluhan(...)` tanpa menyentuh database, file ini tetap memasang trait `RefreshDatabase`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, import, dan `RefreshDatabase`
```php
<?php

namespace Tests\Unit;

use Tests\TestCase;
use App\Models\Keluhan;
use Illuminate\Foundation\Testing\RefreshDatabase;

class KeluhanTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `KeluhanTest` di `Tests\Unit`, mewarisi `Tests\TestCase`, mengimpor model `Keluhan`, dan memasang `RefreshDatabase`.
- Fungsi: Mem-boot aplikasi Laravel dan memigrasi SQLite `:memory:` sebelum menjalankan dua test accessor.
- Kegunaan: Menyediakan kerangka pengujian model `Keluhan`.
- Manfaat & Dampak: Karena tidak ada satu pun query database di file ini, `RefreshDatabase` sebenarnya hanya menambah sedikit overhead waktu saat suite dijalankan.

#### Baris 13-20: Pengujian accessor `kategori_label`
```php
    public function test_kategori_label_accessor_formats_properly()
    {
        $keluhan = new Keluhan(['kategori' => 'fasilitas_bersama']);
        $this->assertEquals('Fasilitas Bersama', $keluhan->kategori_label);

        $keluhan2 = new Keluhan(['kategori' => 'kebersihan']);
        $this->assertEquals('Kebersihan', $keluhan2->kategori_label);
    }
```
- Arti: Mengecek bahwa slug `'fasilitas_bersama'` diformat menjadi `'Fasilitas Bersama'` dan `'kebersihan'` menjadi `'Kebersihan'`.
- Fungsi: Mengakses properti virtual `kategori_label` pada dua instance `Keluhan` di memori untuk menguji penggantian garis bawah (`_`) dan kapitalisasi tiap kata.
- Kegunaan: Menampilkan label kategori keluhan yang enak dibaca di dashboard admin dan riwayat laporan penyewa.
- Manfaat & Dampak: Mencegah slug mentah seperti `fasilitas_bersama` bocor ke tampilan pengguna.

#### Baris 22-32: Pengujian accessor `status_badge_class` dan penutup kelas
```php
    public function test_status_badge_class_accessor_returns_correct_css_class()
    {
        $keluhanPending = new Keluhan(['status' => 'pending']);
        $keluhanDiproses = new Keluhan(['status' => 'diproses']);
        $keluhanSelesai = new Keluhan(['status' => 'selesai']);

        $this->assertEquals('admin-badge-warning', $keluhanPending->status_badge_class);
        $this->assertEquals('admin-badge-info', $keluhanDiproses->status_badge_class);
        $this->assertEquals('admin-badge-success', $keluhanSelesai->status_badge_class);
    }
}
```
- Arti: Memastikan tiga status keluhan dipetakan ke class CSS badge yang tepat: `pending` ke `admin-badge-warning`, `diproses` ke `admin-badge-info`, dan `selesai` ke `admin-badge-success`.
- Fungsi: Menguji setiap cabang pemetaan status pada accessor `status_badge_class` di model `Keluhan`.
- Kegunaan: Memberi kode warna konsisten (kuning, biru, hijau) pada tabel keluhan di panel admin.
- Manfaat & Dampak: Jika seseorang salah ketik nama class CSS di model `Keluhan`, test ini langsung menangkapnya sebelum tampilan badge kehilangan warna.

**Catatan Baris Kritis**
- Baris 11: Trait `RefreshDatabase` tidak dibutuhkan karena seluruh method hanya membuat objek `new Keluhan(...)` tanpa query SQL.
- Baris 22-31: Cabang fallback untuk status tak dikenal atau `null` belum diuji.

## `tests/Unit/ListenerStaggerTest.php` (155 baris)

**Konteks File**
File ini menguji mekanisme penundaan bertahap (stagger delay) pada listener `App\Listeners\HandleTagihanDibuat` dan trait `App\Listeners\Traits\StaggersJobs`. Mekanisme ini memberi jeda bertingkat antar-job notifikasi ketika banyak tagihan dibuat bersamaan (misalnya saat generate tagihan bulanan massal) agar layanan WhatsApp atau email tidak terkena rate limit. Untuk memeriksa state statis internal yang bersifat `private`/`protected`, file ini menyediakan dua helper `ReflectionClass`.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Namespace, import listener/event/facade, dan deklarasi kelas
```php
<?php

namespace Tests\Unit;

use Tests\TestCase;
use App\Listeners\HandleTagihanDibuat;
use App\Events\TagihanDibuat;
use App\Models\Tagihan;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Carbon;

class ListenerStaggerTest extends TestCase
{
```
- Arti: Membuka `ListenerStaggerTest` dengan mengimpor listener `HandleTagihanDibuat`, event `TagihanDibuat`, model `Tagihan`, facade `Queue`, dan `Carbon`.
- Fungsi: Menyiapkan dependensi untuk menyimulasikan dispatch event tagihan tanpa benar-benar menjalankan job queue maupun menunggu waktu riil.
- Kegunaan: Menguji perilaku penjadwalan jeda notifikasi tagihan secara cepat dan deterministik.
- Manfaat & Dampak: `Queue::fake()` dan manipulasi jam `Carbon` membuat test selesai seketika alih-alih tidur 6 atau 11 detik sungguhan.

#### Baris 14-18: Reset delay statis di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();
        HandleTagihanDibuat::resetStaggerDelay();
    }
```
- Arti: Mereset counter delay statis `HandleTagihanDibuat` ke nol sebelum setiap method test dimulai.
- Fungsi: Memanggil method statis `resetStaggerDelay()` karena properti statis PHP bertahan sepanjang proses PHPUnit berjalan (tidak ikut hilang saat `parent::setUp()` mem-boot ulang aplikasi Laravel).
- Kegunaan: Menjamin isolasi antar-test pada kelas listener yang menyimpan state statis.
- Manfaat & Dampak: Tanpa baris 17, urutan eksekusi test akan memengaruhi nilai awal `delaySeconds` di `test_stagger_delay_increments()` dan menyebabkan kegagalan fluktuatif.

#### Baris 20-35: Kenaikan bertahap `delaySeconds` saat event dipanggil beruntun
```php
    public function test_stagger_delay_increments()
    {
        Queue::fake();

        $listener = new HandleTagihanDibuat();
        $tagihan = new Tagihan();

        // Panggil pertama -> delay 0s
        $listener->handle(new TagihanDibuat($tagihan));
        
        // Panggil kedua -> delay 3s
        $listener->handle(new TagihanDibuat($tagihan));

        // Karena static variable, nilai delaySeconds internal bertambah ke 6
        $this->assertEquals(6, $this->getPrivateProperty($listener, 'delaySeconds'));
    }
```
- Arti: Mengaktifkan `Queue::fake()`, memanggil `$listener->handle()` dua kali berturut-turut, lalu mengintip properti internal `delaySeconds` dan memastikan nilainya sudah naik menjadi `6` (0 lalu 3, siap 6 untuk panggilan ketiga).
- Fungsi: `Queue::fake()` mencegah job pengirim notifikasi masuk ke driver `sync` dan gagal karena `$tagihan` kosong. `getPrivateProperty()` membaca nilai `delaySeconds` lewat reflection.
- Kegunaan: Memverifikasi bahwa step default stagger sebesar 3 detik benar-benar bertambah setiap kali `TagihanDibuat` ditangani.
- Manfaat & Dampak: Mengandalkan `delaySeconds` langsung menguji detail implementasi internal; jika nanti nama properti di trait diganti atau diubah menjadi array statis, test ini harus ikut disesuaikan.

#### Baris 37-54: Reset otomatis `delaySeconds` setelah melewati ambang waktu
```php
    public function test_stagger_delay_resets_after_threshold()
    {
        Queue::fake();
        Carbon::setTestNow(now());

        $listener = new HandleTagihanDibuat();
        $tagihan = new Tagihan();

        // Panggil pertama -> delay 0s
        $listener->handle(new TagihanDibuat($tagihan));

        // Maju 6 detik ke depan (melebihi threshold default 5 detik)
        $this->travel(6)->seconds();

        // Panggil kedua -> harus direset kembali ke 0s, dan bertambah ke 3s untuk selanjutnya
        $listener->handle(new TagihanDibuat($tagihan));
        $this->assertEquals(3, $this->getPrivateProperty($listener, 'delaySeconds'));
    }
```
- Arti: Membekukan jam Carbon, memanggil `handle()` sekali, memajukan jam 6 detik (melewati batas default 5 detik), memanggil `handle()` lagi, dan memastikan `delaySeconds` kembali ke `3` (bukan `6`).
- Fungsi: `Carbon::setTestNow(now())` dan `$this->travel(6)->seconds()` memanipulasi waktu aplikasi Laravel tanpa `sleep()`. Trait mendeteksi jeda lebih dari 5 detik sehingga mereset delay ke 0 sebelum menambahkannya ke 3.
- Kegunaan: Mencegah tagihan satuan yang dibuat beberapa menit kemudian ikut menerima delay panjang sisa batch sebelumnya.
- Manfaat & Dampak: Sekaligus membuktikan bahwa `StaggersJobs` memakai jam `Carbon`/Laravel (bukan `microtime(true)` PHP mentah) untuk menghitung selisih waktu.

#### Baris 56-67: Reset delay secara eksplisit lewat `resetStaggerDelay()`
```php
    public function test_reset_stagger_delay_explicitly()
    {
        $listener = new HandleTagihanDibuat();
        
        // Simulasikan kenaikan delay
        $this->callPrivateMethod($listener, 'getStaggerDelay');
        $this->assertEquals(3, $this->getPrivateProperty($listener, 'delaySeconds'));

        // Reset delay secara manual
        HandleTagihanDibuat::resetStaggerDelay();
        $this->assertEquals(0, $this->getPrivateProperty($listener, 'delaySeconds'));
    }
```
- Arti: Memanggil `getStaggerDelay()` lewat reflection sehingga `delaySeconds` naik ke `3`, memanggil `HandleTagihanDibuat::resetStaggerDelay()`, lalu memastikan nilainya kembali `0`.
- Fungsi: Menguji kontrak method statis pembersih state yang juga dipakai `setUp()` di berbagai test.
- Kegunaan: Memberi cara resmi bagi test atau proses worker jangka panjang untuk mengulang hitungan delay dari awal.
- Manfaat & Dampak: Jika `resetStaggerDelay()` lupa mengembalikan `delaySeconds` ke `0`, test ini langsung gagal.

#### Baris 69-85: Override properti stagger pada kelas anonim
```php
    public function test_respects_custom_stagger_properties_if_overridden()
    {
        // Buat kelas dinamis untuk menguji properti override
        $customStagger = new class {
            use \App\Listeners\Traits\StaggersJobs;
            protected int $staggerStep = 5;
            protected int $staggerMaxDelay = 10;
            protected float $staggerResetThreshold = 10.0;

            public function getStaggerDelayPublic(): int
            {
                return $this->getStaggerDelay();
            }
        };

        $customStagger::resetStaggerDelay();
```
- Arti: Membuat kelas anonim yang memakai `StaggersJobs` dan menimpa tiga properti konfigurasi (`$staggerStep = 5`, `$staggerMaxDelay = 10`, `$staggerResetThreshold = 10.0`), lalu mereset state statisnya.
- Fungsi: Menguji apakah trait membaca properti pada `$this` sebelum jatuh ke nilai default/config.
- Kegunaan: Memungkinkan listener tertentu memakai jeda lebih lambat atau lebih cepat sesuai batas rate limit layanan yang dipakainya.
- Manfaat & Dampak: Memakai kelas anonim menjaga test tetap terpisah dari `HandleTagihanDibuat`.

#### Baris 86-97: Verifikasi urutan step, batas maksimum, dan reset 11 detik
```php
        // Tes Step
        $this->assertEquals(0, $customStagger->getStaggerDelayPublic());
        $this->assertEquals(5, $customStagger->getStaggerDelayPublic());
        $this->assertEquals(10, $customStagger->getStaggerDelayPublic());
        $this->assertEquals(10, $customStagger->getStaggerDelayPublic()); // Capped

        // Tes Reset Threshold (maju 11 detik)
        Carbon::setTestNow(now());
        $customStagger->getStaggerDelayPublic();
        $this->travel(11)->seconds();
        $this->assertEquals(0, $customStagger->getStaggerDelayPublic());
    }
```
- Arti: Mengecek urutan delay `0, 5, 10, 10` (tertahan di batas maksimum 10), lalu memajukan waktu 11 detik (melebihi threshold 10.0) dan memastikan panggilan berikutnya kembali mengembalikan `0`.
- Fungsi: Empat assertion pertama memverifikasi kenaikan dan capping `min(..., $staggerMaxDelay)`. Bagian kedua membekukan jam, memanggil sekali agar timestamp terakhir tercatat pada jam beku, lalu melompat 11 detik dan memeriksa reset.
- Kegunaan: Mencegah delay tumbuh tanpa batas hingga berjam-jam saat ada ribuan tagihan dibuat sekaligus.
- Manfaat & Dampak: Pemanggilan `$customStagger->getStaggerDelayPublic()` tepat setelah `Carbon::setTestNow(now())` memastikan timestamp referensi benar-benar sinkron dengan jam uji sebelum `$this->travel(11)->seconds()`.

#### Baris 99-120: Isolasi state delay antar-listener berbeda
```php
    public function test_stagger_delay_is_isolated_between_different_listeners()
    {
        $listenerA = new class {
            use \App\Listeners\Traits\StaggersJobs;
            public function getDelay(): int { return $this->getStaggerDelay(); }
        };
        $listenerB = new class {
            use \App\Listeners\Traits\StaggersJobs;
            public function getDelay(): int { return $this->getStaggerDelay(); }
        };

        $listenerA::resetStaggerDelay();
        $listenerB::resetStaggerDelay();

        // Pemanggilan Listener A
        $this->assertEquals(0, $listenerA->getDelay());
        $this->assertEquals(3, $listenerA->getDelay());

        // Listener B harus mulai dari 0s (terisolasi lewat Late Static Binding)
        $this->assertEquals(0, $listenerB->getDelay());
        $this->assertEquals(3, $listenerB->getDelay());
    }
```
- Arti: Membuat dua kelas anonim terpisah (`$listenerA` dan `$listenerB`) yang sama-sama memakai `StaggersJobs`, menaikkan delay pada A (`0`, `3`), lalu memastikan B tetap memulai dari `0` dan `3`.
- Fungsi: Di PHP, setiap deklarasi `new class` di baris berbeda menghasilkan nama kelas unik, sehingga `static::$delaySeconds` (via late static binding) memiliki salinan tersendiri di tiap kelas.
- Kegunaan: Memastikan lonjakan event tagihan tidak ikut memperlambat listener lain (misalnya listener notifikasi pembayaran atau reservasi) yang memakai trait yang sama.
- Manfaat & Dampak: Jika trait keliru memakai properti statis di dalam kelas bersama atau `self::` alih-alih `static::`, `$listenerB` bakal langsung melompat ke `6` dan test gagal.

#### Baris 122-138: Pembacaan `queue.stagger.step` dan `queue.stagger.max_delay` dari config
```php
    public function test_respects_queue_stagger_config_values()
    {
        config(['queue.stagger.step' => 10]);
        config(['queue.stagger.max_delay' => 20]);

        $configStagger = new class {
            use \App\Listeners\Traits\StaggersJobs;
            public function getDelay(): int { return $this->getStaggerDelay(); }
        };

        $configStagger::resetStaggerDelay();

        $this->assertEquals(0, $configStagger->getDelay());
        $this->assertEquals(10, $configStagger->getDelay());
        $this->assertEquals(20, $configStagger->getDelay());
        $this->assertEquals(20, $configStagger->getDelay()); // Capped pada max_delay 20
    }
```
- Arti: Mengubah config `queue.stagger.step` menjadi `10` dan `queue.stagger.max_delay` menjadi `20`, lalu mengecek urutan keluaran kelas anonim tanpa override properti: `0, 10, 20, 20`.
- Fungsi: Memverifikasi bahwa tanpa properti override, trait mengambil pengaturan dari `config('queue.stagger.*')`.
- Kegunaan: Memudahkan operator mengatur kecepatan kirim notifikasi massal lewat konfigurasi atau `.env` tanpa menyentuh kode listener.
- Manfaat & Dampak: Catatan kecilnya, `queue.stagger.reset_threshold` belum ikut diuji di method ini.

#### Baris 140-155: Helper reflection `getPrivateProperty` dan `callPrivateMethod`
```php
    protected function getPrivateProperty($object, $propertyName)
    {
        $reflector = new \ReflectionClass($object);
        $property = $reflector->getProperty($propertyName);
        $property->setAccessible(true);
        return $property->getValue($object);
    }

    protected function callPrivateMethod($object, $methodName, array $parameters = [])
    {
        $reflector = new \ReflectionClass($object);
        $method = $reflector->getMethod($methodName);
        $method->setAccessible(true);
        return $method->invokeArgs($object, $parameters);
    }
}
```
- Arti: Dua helper internal yang memakai `ReflectionClass` untuk membaca properti non-publik dan memanggil method non-publik pada suatu objek.
- Fungsi: `setAccessible(true)` membuka akses visibilitas `private`/`protected` (di PHP 8.1+ panggilan ini sudah tidak wajib karena reflection otomatis bisa mengaksesnya, namun masih aman); `getValue()` dan `invokeArgs()` menjalankan pembacaan/pemanggilan.
- Kegunaan: Dipakai oleh tiga test pertama di file ini untuk memeriksa `delaySeconds` dan memanggil `getStaggerDelay()` pada `HandleTagihanDibuat`.
- Manfaat & Dampak: Menggunakan reflection mengikat test ke nama properti/method internal; apabila `HandleTagihanDibuat` diuji lewat inspeksi delay job yang didorong ke `Queue::fake()`, test akan lebih tahan terhadap refactor internal.

**Catatan Baris Kritis**
- Baris 20-35 dan 140-146: `test_stagger_delay_increments()` hanya memeriksa properti statis `delaySeconds`, belum memverifikasi dengan `Queue::assertPushed()` bahwa job notifikasi yang di-dispatch benar-benar membawa delay 0 detik dan 3 detik.
- Baris 144 dan 152: `setAccessible(true)` bersifat no-op sejak PHP 8.1 dan tidak diperlukan lagi pada PHP modern (8.2/8.3/8.4).
- Baris 34: Bila `delaySeconds` diakses secara statis dengan `isset`/array keyed per class di masa depan, helper ini perlu disesuaikan.

## `tests/Unit/NeoBrutalistPaginationTest.php` (100 baris)

**Konteks File**
File ini menguji rendering template Blade paginasi kustom `resources/views/vendor/pagination/neo-brutalist.blade.php` terhadap dua jenis paginator Laravel: `LengthAwarePaginator` (halaman pertama, tengah, terakhir, serta satu halaman saja) dan `Paginator` sederhana (`simplePaginate`). Semua lima method test menggunakan atribut PHP 8 `#[Test]` dan prefiks nama `it_`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, import atribut `#[Test]` dan paginator, serta kelas
```php
<?php

namespace Tests\Unit;


use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;
use Illuminate\Pagination\LengthAwarePaginator;
use Illuminate\Pagination\Paginator;

class NeoBrutalistPaginationTest extends TestCase
{
```
- Arti: Mendeklarasikan `NeoBrutalistPaginationTest` yang mewarisi `Tests\TestCase`, mengimpor atribut `Test` milik PHPUnit 10+/11+, serta dua kelas paginator Laravel.
- Fungsi: `Tests\TestCase` mem-boot view engine Blade agar `$paginator->render('vendor.pagination.neo-brutalist')` dapat mengompilasi template `.blade.php`.
- Kegunaan: Memverifikasi output HTML komponen paginasi bertema neo-brutalist tanpa harus melewati controller atau query database.
- Manfaat & Dampak: Atribut `#[Test]` menggantikan anotasi docblock `@test` yang sudah deprecated di PHPUnit 11.

#### Baris 13-31: Render `LengthAwarePaginator` pada halaman pertama
```php
    #[Test]
    public function it_renders_length_aware_pagination_on_first_page_correctly()
    {
        $paginator = new LengthAwarePaginator(
            array_fill(0, 30, 'item'),
            30, // total
            10, // per page
            1,  // current page
            ['path' => 'http://localhost/test']
        );

        $rendered = $paginator->render('vendor.pagination.neo-brutalist')->toHtml();

        $this->assertStringContainsString('Showing', $rendered);
        $this->assertStringContainsString('1', $rendered);
        $this->assertStringContainsString('10', $rendered);
        $this->assertStringContainsString('30', $rendered);
        $this->assertStringContainsString('aria-disabled="true"', $rendered);
    }
```
- Arti: Membuat paginator berisi total 30 item, 10 per halaman, berada di halaman 1, me-render view `vendor.pagination.neo-brutalist` ke HTML, lalu mengecek kemunculan teks `Showing`, angka `1`, `10`, `30`, dan atribut aksesibilitas `aria-disabled="true"` (untuk tombol Previous).
- Fungsi: `render(...)->toHtml()` mengembalikan string HTML penuh dari view Blade. Lima assertion mengecek substring yang diharapkan ada di HTML tersebut.
- Kegunaan: Memastikan ringkasan jumlah data ("Showing 1 to 10 of 30 results") tampil dan tombol halaman sebelumnya dinonaktifkan saat berada di halaman awal.
- Manfaat & Dampak: Assertion `'1'`, `'10'`, dan `'30'` cukup longgar karena angka tersebut bisa muncul di tempat lain (misalnya atribut CSS atau URL), dan `array_fill(0, 30, 'item')` mengirim seluruh 30 item alih-alih potongan 10 item untuk halaman 1 (tetap berhasil karena template hanya membaca metadata paginator).

#### Baris 33-49: Render `LengthAwarePaginator` pada halaman tengah
```php
    #[Test]
    public function it_renders_length_aware_pagination_on_middle_page_correctly()
    {
        $paginator = new LengthAwarePaginator(
            array_fill(0, 30, 'item'),
            30, // total
            10, // per page
            2,  // current page
            ['path' => 'http://localhost/test']
        );

        $rendered = $paginator->render('vendor.pagination.neo-brutalist')->toHtml();

        $this->assertStringContainsString('rel="prev"', $rendered);
        $this->assertStringContainsString('rel="next"', $rendered);
        $this->assertStringContainsString('aria-current="page"', $rendered);
    }
```
- Arti: Me-render paginator yang sama pada halaman 2 (dari 3 halaman) lalu mengecek keberadaan tautan `rel="prev"`, `rel="next"`, serta penanda `aria-current="page"` untuk halaman aktif.
- Fungsi: Memastikan kedua tombol navigasi aktif sebagai link `<a>` sekaligus mematuhi atribut aksesibilitas pembaca layar.
- Kegunaan: Menjaga navigasi maju-mundur pada daftar tabel admin yang memiliki lebih dari dua halaman.
- Manfaat & Dampak: Jika seseorang lupa memasang `aria-current="page"` atau menghapus `rel="prev"`/`rel="next"` saat mengubah styling Blade, test ini langsung gagal.

#### Baris 51-66: Render `LengthAwarePaginator` pada halaman terakhir
```php
    #[Test]
    public function it_renders_length_aware_pagination_on_last_page_correctly()
    {
        $paginator = new LengthAwarePaginator(
            array_fill(0, 30, 'item'),
            30, // total
            10, // per page
            3,  // current page
            ['path' => 'http://localhost/test']
        );

        $rendered = $paginator->render('vendor.pagination.neo-brutalist')->toHtml();

        $this->assertStringContainsString('rel="prev"', $rendered);
        $this->assertStringContainsString('aria-disabled="true"', $rendered);
    }
```
- Arti: Me-render paginator pada halaman 3 (halaman terakhir) lalu memastikan tombol `rel="prev"` aktif dan `aria-disabled="true"` hadir untuk tombol Next.
- Fungsi: Menguji cabang `$paginator->hasMorePages() === false` di dalam template paginasi.
- Kegunaan: Mencegah tombol Next tetap bisa diklik ke halaman 4 yang kosong.
- Manfaat & Dampak: Belum ada `assertStringNotContainsString('rel="next"', $rendered)` untuk memastikan tautan Next benar-benar hilang, meski keberadaan `aria-disabled="true"` sudah dicek.

#### Baris 68-82: Render `Paginator` sederhana (`simplePaginate`)
```php
    #[Test]
    public function it_renders_simple_paginator_without_errors()
    {
        $paginator = new Paginator(
            array_fill(0, 15, 'item'),
            10,
            2,
            ['path' => 'http://localhost/test']
        );

        $rendered = $paginator->render('vendor.pagination.neo-brutalist')->toHtml();

        $this->assertStringContainsString('Page 2', $rendered);
        $this->assertStringNotContainsString('Showing', $rendered);
    }
```
- Arti: Menggunakan `Illuminate\Pagination\Paginator` (yang tidak memiliki method `total()` atau `lastPage()`) dengan 15 item, 10 per halaman, halaman 2, lalu memastikan HTML menampilkan `Page 2` dan tidak menampilkan `Showing`.
- Fungsi: Menguji apakah template Blade mengecek `$paginator instanceof LengthAwarePaginator` (atau `method_exists($paginator, 'total')`) sehingga tidak melempar `BadMethodCallException` saat dipakai dengan `simplePaginate()`.
- Kegunaan: Menjaga template paginasi tunggal tetap aman bila suatu controller memakai `simplePaginate()` demi performa.
- Manfaat & Dampak: Tanpa cabang ini, memanggil `->links('vendor.pagination.neo-brutalist')` pada hasil `simplePaginate()` akan meledak dengan HTTP 500.

#### Baris 84-100: Tidak merender `<nav>` jika hanya ada satu halaman
```php
    #[Test]
    public function it_does_not_render_nav_when_there_are_no_extra_pages()
    {
        $paginator = new LengthAwarePaginator(
            array_fill(0, 5, 'item'),
            5,
            10,
            1,
            ['path' => 'http://localhost/test']
        );

        $rendered = $paginator->render('vendor.pagination.neo-brutalist')->toHtml();

        $this->assertStringNotContainsString('<nav', $rendered);
    }
}
```
- Arti: Membuat paginator dengan 5 item dan batas 10 per halaman (total 1 halaman), lalu memastikan tag `<nav` tidak muncul sama sekali di HTML hasil render.
- Fungsi: Memverifikasi pembungkus `@if ($paginator->hasPages())` di template Blade. Baris 100 di file sumber adalah baris kosong penutup setelah kurung kurawal kelas.
- Kegunaan: Mencegah kotak navigasi kosong atau tombol Next/Prev yang sama-sama mati muncul di bawah tabel yang datanya sedikit.
- Manfaat & Dampak: Menjaga tampilan tabel tetap rapi ketika jumlah kamar atau keluhan kurang dari satu halaman penuh.

**Catatan Baris Kritis**
- Baris 26-30 dan 64-65: Pengecekan HTML berbasis substring sangat longgar (`'1'`, `'10'`, `'30'`, `'aria-disabled="true"'`), sehingga tidak menjamin `aria-disabled="true"` menempel tepat pada tombol Previous (halaman 1) atau Next (halaman 3).
- Baris 17, 37, 55: `array_fill(0, 30, 'item')` mengirim seluruh 30 item ke `LengthAwarePaginator` meskipun `perPage` bernilai 10; untuk memverifikasi `firstItem()` dan `lastItem()` secara akurat pada semua implementasi, lebih lazim mengirim potongan 10 item (`array_fill(0, 10, 'item')`).

## `tests/Unit/PeraturanTest.php` (38 baris)

**Konteks File**
File ini menguji dua accessor presentasi pada model `App\Models\Peraturan`: `badge_color_class` (warna latar badge berdasarkan slug ikon) dan `ikon_label` (mengubah slug bertanda hubung menjadi teks berspasi). Seperti `ExampleTest`, kelas ini langsung mewarisi `PHPUnit\Framework\TestCase` tanpa mem-boot Laravel ataupun menyentuh database.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Namespace, import PHPUnit murni dan `Peraturan`, serta kelas
```php
<?php

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;
use App\Models\Peraturan;

class PeraturanTest extends TestCase
{
```
- Arti: Mendeklarasikan `PeraturanTest` yang langsung turun dari `PHPUnit\Framework\TestCase` dan mengimpor model `App\Models\Peraturan`.
- Fungsi: Menjalankan pengujian Eloquent murni di memori tanpa boot container Laravel.
- Kegunaan: Memverifikasi accessor ringan pada model `Peraturan` dengan waktu eksekusi minimal.
- Manfaat & Dampak: Selama accessor `Peraturan` tidak memanggil helper yang butuh container (`config()`, `url()`, `Storage`), pewarisan `PHPUnit\Framework\TestCase` jauh lebih cepat; kalau suatu hari accessor tersebut mulai memanggil facade, test akan gagal dan perlu dipindah ke `Tests\TestCase`.

#### Baris 10-21: Pengujian `badge_color_class` untuk empat ikon dikenal
```php
    public function test_badge_color_class_returns_correct_css_class_for_known_icons()
    {
        $peraturan1 = new Peraturan(['ikon' => 'sparkles']);
        $peraturan2 = new Peraturan(['ikon' => 'bolt']);
        $peraturan3 = new Peraturan(['ikon' => 'computer-desktop']);
        $peraturan4 = new Peraturan(['ikon' => 'moon']);

        $this->assertStringContainsString('bg-indigo-300', $peraturan1->badge_color_class);
        $this->assertStringContainsString('bg-amber-300', $peraturan2->badge_color_class);
        $this->assertStringContainsString('bg-blue-300', $peraturan3->badge_color_class);
        $this->assertStringContainsString('bg-purple-300', $peraturan4->badge_color_class);
    }
```
- Arti: Mengecek empat slug ikon (`sparkles`, `bolt`, `computer-desktop`, `moon`) untuk memastikan accessor `badge_color_class` memuat class Tailwind `bg-indigo-300`, `bg-amber-300`, `bg-blue-300`, dan `bg-purple-300`.
- Fungsi: Memakai `assertStringContainsString()` agar test tetap fokus pada warna latar meski accessor juga mengembalikan class lain seperti warna teks atau border.
- Kegunaan: Membedakan warna visual tiap kategori peraturan kos (kebersihan, listrik, internet/kerja, jam malam) di landing page dan panel admin.
- Manfaat & Dampak: Perubahan warna aksen yang disengaja pada model akan langsung terdeteksi di sini.

#### Baris 23-28: Pengujian fallback `badge_color_class` untuk ikon tidak dikenal
```php
    public function test_badge_color_class_returns_fallback_class_for_unknown_icons()
    {
        $peraturan = new Peraturan(['ikon' => 'non-existent-icon']);

        $this->assertStringContainsString('bg-slate-300', $peraturan->badge_color_class);
    }
```
- Arti: Memberikan slug ikon `'non-existent-icon'` dan memastikan warna cadangan `bg-slate-300` dikembalikan.
- Fungsi: Menguji cabang `default` pada pemetaan warna di model `Peraturan`.
- Kegunaan: Mencegah `UnhandledMatchError` atau badge transparan saat admin memilih ikon baru yang belum diberi warna khusus.
- Manfaat & Dampak: Menjaga tampilan kartu peraturan tetap konsisten dengan palet abu-abu netral untuk ikon asing.

#### Baris 30-38: Pengujian accessor `ikon_label` dan penutup kelas
```php
    public function test_ikon_label_formats_hyphenated_slugs_to_readable_text()
    {
        $peraturan1 = new Peraturan(['ikon' => 'computer-desktop']);
        $peraturan2 = new Peraturan(['ikon' => 'exclamation-triangle']);

        $this->assertEquals('computer desktop', $peraturan1->ikon_label);
        $this->assertEquals('exclamation triangle', $peraturan2->ikon_label);
    }
}
```
- Arti: Memastikan tanda hubung `-` pada slug Heroicons diubah menjadi spasi (`'computer-desktop'` menjadi `'computer desktop'`, `'exclamation-triangle'` menjadi `'exclamation triangle'`).
- Fungsi: Menguji transformasi string `str_replace('-', ' ', ...)` pada accessor `ikon_label` (tetap huruf kecil, tidak dikapitalisasi).
- Kegunaan: Menampilkan label teks yang lebih ramah dibaca pada tabel daftar peraturan atau dropdown pilihan ikon.
- Manfaat & Dampak: Mengunci ekspektasi bahwa output `ikon_label` berhuruf kecil semua; bila kelak diubah menjadi `ucwords()`, kedua assertion ini akan langsung memberi tahu.

**Catatan Baris Kritis**
- File ini murni menguji accessor string/CSS sederhana di memori tanpa jalur keamanan atau query database; catatan kecilnya hanya belum ada uji untuk nilai `ikon` bernilai `null`.

## `tests/Unit/PoliciesTest.php` (180 baris)

**Konteks File**
File ini menguji aturan otorisasi (IDOR guard dan kontrol akses berbasis role) pada seluruh empat policy di `App\Policies`: `KeluhanPolicy`, `PembayaranPolicy`, `TagihanPolicy`, dan `ReservasiPolicy`. Semua model dan relasi disusun di memori memakai `new Model(...)`, assignment `->id` eksplisit, dan `setRelation()` tanpa menyentuh database sehingga pengujian berjalan cepat.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace, import enam model dan empat policy, serta kelas
```php
<?php

namespace Tests\Unit;

use App\Models\User;
use App\Models\Keluhan;
use App\Models\Pembayaran;
use App\Models\Tagihan;
use App\Models\Reservasi;
use App\Models\Penyewa;
use App\Policies\KeluhanPolicy;
use App\Policies\PembayaranPolicy;
use App\Policies\TagihanPolicy;
use App\Policies\ReservasiPolicy;
use Tests\TestCase;

class PoliciesTest extends TestCase
{
```
- Arti: Membuka `PoliciesTest` di namespace `Tests\Unit` dan mengimpor enam model domain (`User`, `Keluhan`, `Pembayaran`, `Tagihan`, `Reservasi`, `Penyewa`) beserta keempat kelas policy yang akan diuji.
- Fungsi: Menyatukan pengujian seluruh lapisan otorisasi objek dalam satu file test tanpa `RefreshDatabase`.
- Kegunaan: Menjaga konsistensi aturan siapa boleh melihat, mengunduh nota, membayar, chat, atau membatalkan data milik penyewa di `asri-boarding-house`.
- Manfaat & Dampak: Semua policy dapat diaudit berdampingan di satu tempat; jika ada perubahan nama policy atau namespace, test langsung melaporkannya.

#### Baris 19-44: `test_keluhan_policy` - akses admin dan penyewa pemilik keluhan
```php
    /**
     * Test KeluhanPolicy
     */
    public function test_keluhan_policy(): void
    {
        $policy = new KeluhanPolicy();

        // 1. Admin can view complaints
        $admin = new User(['role' => User::ROLE_ADMIN]);
        $keluhan = new Keluhan();
        
        $this->assertTrue($policy->view($admin, $keluhan));

        // 2. Owner tenant can view their complaints
        $tenantUser = new User([
            'role' => User::ROLE_PENYEWA,
            'id' => 42
        ]);
        $tenantUser->id = 42; // Force ID since mass assignment might guard it

        $penyewa = new Penyewa(['user_id' => 42]);
        $ownerKeluhan = new Keluhan();
        $ownerKeluhan->setRelation('penyewa', $penyewa);

        $this->assertTrue($policy->view($tenantUser, $ownerKeluhan));
```
- Arti: Memastikan `KeluhanPolicy::view()` mengizinkan admin melihat keluhan mana pun, dan mengizinkan penyewa ber-ID 42 melihat keluhan yang relasi `penyewa`-nya memiliki `user_id` 42.
- Fungsi: Baris 37 menetapkan `$tenantUser->id = 42` secara manual karena `id` umumnya tidak masuk `$fillable` sehingga dilewati oleh constructor mass assignment. `setRelation('penyewa', $penyewa)` mengisi relasi Eloquent di memori agar policy tidak memicu lazy-loading query ke database.
- Kegunaan: Menguji jalur positif otorisasi detail keluhan bagi admin dan pelapor asli.
- Manfaat & Dampak: Tanpa `setRelation()`, memanggil `$keluhan->penyewa` di policy akan mencoba menjalankan query SQL dan gagal atau mengembalikan `null`.

#### Baris 45-59: `test_keluhan_policy` - penolakan penyewa lain dan keluhan yatim
```php
        // 3. Other tenant cannot view complaint
        $otherTenantUser = new User([
            'role' => User::ROLE_PENYEWA,
            'id' => 99
        ]);
        $otherTenantUser->id = 99;

        $this->assertFalse($policy->view($otherTenantUser, $ownerKeluhan));

        // 4. Keluhan without penyewa cannot be viewed by tenant
        $noTenantKeluhan = new Keluhan();
        $noTenantKeluhan->setRelation('penyewa', null);

        $this->assertFalse($policy->view($tenantUser, $noTenantKeluhan));
    }
```
- Arti: Memastikan penyewa lain (ID 99) ditolak melihat keluhan milik ID 42, serta keluhan dengan relasi `penyewa` bernilai `null` juga ditolak tanpa melempar error null-pointer.
- Fungsi: Memverifikasi null-safe operator (`?->`) atau pengecekan `if ($keluhan->penyewa)` di dalam `KeluhanPolicy::view()`.
- Kegunaan: Mencegah penyewa mengintip keluhan penghuni lain (IDOR) maupun memicu HTTP 500 bila ada data keluhan yatim di database.
- Manfaat & Dampak: Jika policy keliru membandingkan `==` antara `null` dan `null`, kasus 4 langsung menangkap bug otorisasinya.

#### Baris 61-85: `test_pembayaran_policy` - izin unduh nota bagi admin dan pemilik
```php
    /**
     * Test PembayaranPolicy
     */
    public function test_pembayaran_policy(): void
    {
        $policy = new PembayaranPolicy();

        // 1. Admin can download invoice
        $admin = new User(['role' => User::ROLE_ADMIN]);
        $pembayaran = new Pembayaran();
        
        $this->assertTrue($policy->downloadNota($admin, $pembayaran));

        // 2. Owner tenant can download invoice
        $tenantUser = new User(['role' => User::ROLE_PENYEWA]);
        $penyewa = new Penyewa();
        $penyewa->id = 10;
        $tenantUser->setRelation('penyewa', $penyewa);

        $tagihan = new Tagihan(['penyewa_id' => 10]);
        $ownerPembayaran = new Pembayaran();
        $ownerPembayaran->setRelation('tagihan', $tagihan);

        $this->assertTrue($policy->downloadNota($tenantUser, $ownerPembayaran));
```
- Arti: Menguji `PembayaranPolicy::downloadNota()` agar mengizinkan admin dan penyewa pemilik tagihan terkait (dicocokkan lewat `$user->penyewa->id === $pembayaran->tagihan->penyewa_id`).
- Fungsi: Menyuntikkan dua relasi berantai di memori: `penyewa` (ID 10) pada `$tenantUser`, dan `tagihan` (`penyewa_id` 10) pada `$ownerPembayaran`.
- Kegunaan: Melindungi endpoint unduh kuitansi PDF pembayaran.
- Manfaat & Dampak: Memastikan rantai kepemilikan dua tingkat (`User -> Penyewa` vs `Pembayaran -> Tagihan`) dievaluasi benar tanpa perlu membuat empat baris database.

#### Baris 86-99: `test_pembayaran_policy` - penolakan penyewa lain dan user non-penyewa
```php
        // 3. Other tenant cannot download invoice
        $otherTenantUser = new User(['role' => User::ROLE_PENYEWA]);
        $otherPenyewa = new Penyewa();
        $otherPenyewa->id = 99;
        $otherTenantUser->setRelation('penyewa', $otherPenyewa);

        $this->assertFalse($policy->downloadNota($otherTenantUser, $ownerPembayaran));

        // 4. User without penyewa record cannot download invoice
        $nonTenantUser = new User(['role' => User::ROLE_PENYEWA]);
        $nonTenantUser->setRelation('penyewa', null);

        $this->assertFalse($policy->downloadNota($nonTenantUser, $ownerPembayaran));
    }
```
- Arti: Memastikan penyewa ID 99 dan akun ber-role `penyewa` yang belum memiliki record `Penyewa` (`null`) sama-sama ditolak mengunduh nota pembayaran orang lain.
- Fungsi: Menutup kemungkinan calon penyewa (yang sudah punya akun `User` tetapi belum aktif sebagai `Penyewa`) mengakses kuitansi PDF atau memicu crash `Attempt to read property "id" on null`.
- Kegunaan: Mencegah kebocoran bukti transaksi keuangan antarakun.
- Manfaat & Dampak: Kasus `$ownerPembayaran->setRelation('tagihan', null)` sendiri belum ikut dicek di sini, jadi hanya sisi user yang diuji `null`.

#### Baris 101-119: `test_tagihan_policy` - penyiapan aktor dan objek tagihan
```php
    /**
     * Test TagihanPolicy
     */
    public function test_tagihan_policy(): void
    {
        $policy = new TagihanPolicy();

        $admin = new User(['role' => User::ROLE_ADMIN]);
        
        $tenantUser = new User([
            'role' => User::ROLE_PENYEWA,
            'id' => 5
        ]);
        $tenantUser->id = 5;

        $penyewa = new Penyewa(['user_id' => 5]);
        $tagihan = new Tagihan();
        $tagihan->setRelation('penyewa', $penyewa);
```
- Arti: Menyiapkan instance `TagihanPolicy`, satu akun admin, satu akun penyewa ber-ID 5, dan satu objek `Tagihan` yang relasi `penyewa`-nya dimiliki `user_id` 5.
- Fungsi: Membangun fixture in-memory untuk dua ability tagihan (`view` dan `pay`).
- Kegunaan: Menguji `TagihanPolicy` tanpa perlu migrasi atau seeder.
- Manfaat & Dampak: Perhatikan bahwa `TagihanPolicy` mencocokkan lewat `$tagihan->penyewa->user_id`, berbeda dari `PembayaranPolicy` yang memakai `$user->penyewa->id`.

#### Baris 120-135: `test_tagihan_policy` - matriks izin `view` dan `pay`
```php
        // View ability
        $this->assertTrue($policy->view($admin, $tagihan));
        $this->assertTrue($policy->view($tenantUser, $tagihan));

        $otherUser = new User([
            'role' => User::ROLE_PENYEWA,
            'id' => 99
        ]);
        $otherUser->id = 99;
        $this->assertFalse($policy->view($otherUser, $tagihan));

        // Pay ability
        $this->assertTrue($policy->pay($tenantUser, $tagihan));
        $this->assertFalse($policy->pay($otherUser, $tagihan));
        $this->assertFalse($policy->pay($admin, $tagihan)); // Admin cannot pay tenant's bill
    }
```
- Arti: Mengecek bahwa `view` diizinkan untuk admin dan pemilik tagihan (ditolak untuk ID 99), sementara `pay` hanya diizinkan untuk pemilik tagihan (ditolak untuk penyewa lain maupun admin).
- Fungsi: Menjalankan enam assertion boolean pada `TagihanPolicy`.
- Kegunaan: Memastikan admin dapat memantau tagihan seluruh penghuni, tetapi tidak bisa memicu alur pembayaran Midtrans atas nama penyewa (admin menggunakan jalur konfirmasi manual sendiri).
- Manfaat & Dampak: Menjaga pemisahan peran (separation of duties) antara admin pengelola dan penyewa pembayar.

#### Baris 137-159: `test_reservasi_policy` - penyiapan aktor dan objek reservasi
```php
    /**
     * Test ReservasiPolicy
     */
    public function test_reservasi_policy(): void
    {
        $policy = new ReservasiPolicy();

        $admin = new User(['role' => User::ROLE_ADMIN]);
        
        $owner = new User([
            'role' => User::ROLE_PENYEWA,
            'id' => 12
        ]);
        $owner->id = 12;

        $other = new User([
            'role' => User::ROLE_PENYEWA,
            'id' => 34
        ]);
        $other->id = 34;

        $reservasi = new Reservasi(['user_id' => 12]);
```
- Arti: Menyiapkan tiga aktor (admin, owner ID 12, other ID 34) serta satu objek `Reservasi` dengan `user_id` 12.
- Fungsi: Membentuk fixture langsung di memori; `Reservasi` menyimpan `user_id` langsung tanpa perantara model `Penyewa`.
- Kegunaan: Menyiapkan data uji untuk keempat ability `ReservasiPolicy`.
- Manfaat & Dampak: Sederhana dan langsung mencerminkan skema kepemilikan reservasi calon penyewa.

#### Baris 160-180: `test_reservasi_policy` - matriks izin `view`, `chat`, `pay`, dan `update`
```php
        // 1. view
        $this->assertTrue($policy->view($admin, $reservasi));
        $this->assertTrue($policy->view($owner, $reservasi));
        $this->assertFalse($policy->view($other, $reservasi));

        // 2. chat
        $this->assertTrue($policy->chat($admin, $reservasi));
        $this->assertTrue($policy->chat($owner, $reservasi));
        $this->assertFalse($policy->chat($other, $reservasi));

        // 3. pay
        $this->assertTrue($policy->pay($owner, $reservasi));
        $this->assertFalse($policy->pay($admin, $reservasi));
        $this->assertFalse($policy->pay($other, $reservasi));

        // 4. update (cancel)
        $this->assertTrue($policy->update($owner, $reservasi));
        $this->assertFalse($policy->update($admin, $reservasi));
        $this->assertFalse($policy->update($other, $reservasi));
    }
}
```
- Arti: Memverifikasi 12 kombinasi aktor dan ability: `view` dan `chat` boleh untuk admin serta owner, sedangkan `pay` dan `update` (pembatalan) hanya boleh untuk owner.
- Fungsi: Menjalankan empat kelompok assertion boolean pada `ReservasiPolicy` lalu menutup method dan kelas.
- Kegunaan: Melindungi ruang chat reservasi dari pihak ketiga, serta membatasi pembayaran dan pembatalan reservasi hanya pada pemesan asli.
- Manfaat & Dampak: Matriks 3x4 yang rapi ini langsung menangkap jika seseorang menambahkan `before()` di `ReservasiPolicy` yang secara tidak sengaja meloloskan admin untuk `pay` atau `update`.

**Catatan Baris Kritis**
- Baris 27, 69, 108, 144: Semua policy diuji dengan memanggil method policy secara langsung, bukan lewat `Gate::allows()` atau `$user->can()`. Artinya, file ini tidak menguji apakah keempat policy sudah benar-benar terdaftar di `Gate` Laravel, dan tidak ikut memicu callback `Gate::before()` global jika ada.
- Baris 33-37, 46-50, 110-114, 146-156: Penulisan `'id' => ...` di dalam array `new User([...])` diikuti assignment manual `$user->id = ...` sedikit redundan; selain itu, `role` masih diisi via mass assignment sehingga bergantung pada `$fillable`.

## `tests/Unit/QueueConfigurationTest.php` (87 baris)

**Konteks File**
File ini menguji trait `App\Jobs\Traits\QueueConfiguration` yang dipasang pada kelas-kelas Job antrean di `App\Jobs` untuk menyeragamkan jumlah percobaan ulang (`tries`), batas waktu eksekusi (`timeout`), jeda retry (`backoff`), serta properti `deleteWhenMissingModels` dan `afterCommit`.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace, import, dan helper pembungkus trait
```php
<?php

namespace Tests\Unit;

use Tests\TestCase;
use App\Jobs\Traits\QueueConfiguration;

class QueueConfigurationTest extends TestCase
{
    /**
     * Helper to instantiate an anonymous class using the trait.
     */
    private function getJobWithTrait()
    {
        return new class {
            use QueueConfiguration;
        };
    }
```
- Arti: Mendefinisikan `QueueConfigurationTest` dan helper privat `getJobWithTrait()` yang mengembalikan instance kelas anonim dengan trait `QueueConfiguration`.
- Fungsi: Membungkus trait ke objek konkret tanpa perlu memanggil Job sungguhan (yang mungkin butuh argumen constructor model/payload).
- Kegunaan: Mempermudah pengujian method dan properti trait secara terisolasi.
- Manfaat & Dampak: Setiap test mendapat instance baru yang bersih.

#### Baris 20-27: Pengosongan config `queue.jobs.*` di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();
        // Clear configuration changes between tests
        config(['queue.jobs.tries' => null]);
        config(['queue.jobs.timeout' => null]);
        config(['queue.jobs.backoff' => null]);
    }
```
- Arti: Menyetel `queue.jobs.tries`, `queue.jobs.timeout`, dan `queue.jobs.backoff` ke `null` sebelum setiap test dijalankan.
- Fungsi: Memaksa trait memicu nilai fallback bawaannya alih-alih nilai dari `config/queue.php`. Karena `config('key', $default)` di Laravel tetap mengembalikan `null` saat key eksis dan bernilai `null`, trait harus mengandalkan operator `??` untuk jatuh ke default.
- Kegunaan: Memisahkan pengujian nilai default trait dari nilai yang kebetulan terpasang di `.env` atau `config/queue.php`.
- Manfaat & Dampak: Sekaligus memastikan trait memakai operator null-coalescing `??` (atau `?:`) dengan tepat ketika key config bernilai `null`.

#### Baris 29-40: Pengujian nilai default saat environment `testing`
```php
    /**
     * Test default values when no config is set.
     */
    public function test_default_values(): void
    {
        $job = $this->getJobWithTrait();

        $this->assertEquals(3, $job->tries());
        $this->assertEquals(60, $job->timeout());
        // Since tests run in 'testing' env, backoff() should return 0 by default.
        $this->assertEquals(0, $job->backoff());
    }
```
- Arti: Memastikan nilai bawaan trait adalah `tries() = 3`, `timeout() = 60`, dan `backoff() = 0` ketika berjalan di environment `testing`.
- Fungsi: Memanggil ketiga method tanpa mengubah config (setelah di-set `null` di `setUp()`).
- Kegunaan: Menjaga suite test tetap cepat karena job yang di-retry di environment `testing` tidak menunggu jeda 30 detik.
- Manfaat & Dampak: Jika seseorang menghapus pengecekan `app()->environment('testing')` di trait, test ini langsung gagal dan menyelamatkan waktu eksekusi test lain.

#### Baris 42-56: Pengujian override `tries` dan `timeout` lewat config
```php
    /**
     * Test configuration can be customized dynamically.
     */
    public function test_customized_configuration(): void
    {
        $job = $this->getJobWithTrait();

        config([
            'queue.jobs.tries' => 5,
            'queue.jobs.timeout' => 90,
        ]);

        $this->assertEquals(5, $job->tries());
        $this->assertEquals(90, $job->timeout());
    }
```
- Arti: Mengatur `queue.jobs.tries = 5` dan `queue.jobs.timeout = 90` setelah objek `$job` dibuat, lalu memeriksa bahwa kedua method langsung mengembalikan nilai baru.
- Fungsi: Menguji pembacaan konfigurasi dinamis di dalam `tries()` dan `timeout()`.
- Kegunaan: Memungkinkan penyetelan ulang batas retry dan timeout job lewat `config/queue.php` tanpa mengubah setiap file Job.
- Manfaat & Dampak: Membuktikan juga bahwa nilai tidak di-cache di constructor objek job.

#### Baris 58-75: Pengujian `backoff()` pada environment non-testing (`production`)
```php
    /**
     * Test backoff in non-testing environments.
     */
    public function test_backoff_in_non_testing_environment(): void
    {
        $job = $this->getJobWithTrait();
        $originalEnv = app()->environment();
        
        app()['env'] = 'production';
        try {
            $this->assertEquals([30, 60, 120], $job->backoff());

            config(['queue.jobs.backoff' => [10, 20]]);
            $this->assertEquals([10, 20], $job->backoff());
        } finally {
            app()['env'] = $originalEnv;
        }
    }
```
- Arti: Menyimpan nama environment asli, menggantinya sementara menjadi `'production'`, memastikan `backoff()` mengembalikan default `[30, 60, 120]` lalu mengikuti override `[10, 20]`, dan memulihkan environment di `finally`.
- Fungsi: `app()['env'] = 'production'` memodifikasi binding `env` di container Laravel yang dibaca `app()->environment()`. Blok `try...finally` menjaga agar `app()['env']` kembali ke `'testing'` sebelum `tearDown()` atau test berikutnya berjalan.
- Kegunaan: Memastikan retry job di server produksi benar-benar menerapkan jeda bertahap (30s, 60s, 120s) dan tidak tertinggal di angka `0`.
- Manfaat & Dampak: Tanpa `try...finally`, kegagalan assertion di baris 68 bisa membiarkan `app()['env']` tetap `'production'` dan memicu perilaku aneh saat cleanup.

#### Baris 77-87: Pengujian nilai default properti publik trait
```php
    /**
     * Test property default value and type.
     */
    public function test_properties(): void
    {
        $job = $this->getJobWithTrait();

        $this->assertTrue($job->deleteWhenMissingModels);
        $this->assertNull($job->afterCommit);
    }
}
```
- Arti: Mengecek bahwa properti `$deleteWhenMissingModels` bernilai `true` dan `$afterCommit` bernilai `null`.
- Fungsi: Memverifikasi flag standar queue Laravel yang diekspos oleh trait.
- Kegunaan: `deleteWhenMissingModels = true` mencegah job gagal masuk `failed_jobs` bila model Eloquent (misalnya reservasi/tagihan) sudah dihapus sebelum worker sempat memprosesnya; `afterCommit = null` membiarkan job mengikuti pengaturan default koneksi queue (bukan memaksa `true`/`false`).
- Manfaat & Dampak: Menjaga perilaku penanganan job yatim dan transaksi database tetap seragam di seluruh job aplikasi.

**Catatan Baris Kritis**
- Baris 66-74: Mengubah `app()['env'] = 'production'` hanya memengaruhi instance `Application` Laravel saat ini; pastikan tidak pernah digabung dengan perintah migrasi atau guard berbasis `APP_ENV` tanpa `finally`.
- Baris 24-26: Tidak ada test untuk kasus `queue.jobs.backoff` diset saat environment masih `testing` (apakah tetap mengembalikan `0` atau mengikuti override).

## `tests/Unit/ReservasiServiceTest.php` (152 baris)

**Konteks File**
File ini menguji layanan bisnis inti `App\Services\ReservasiService` yang dipakai alur pemesanan kamar: `hitungHarga()`, `cekDoubleBooking()`, dan `buatReservasi()`. Karena ketiganya berinteraksi dengan tabel `kamar`, `users`, dan `reservasi`, kelas ini memakai `RefreshDatabase` dan mewarisi `Tests\TestCase`.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, import model/service, dan `RefreshDatabase`
```php
<?php

namespace Tests\Unit;

use App\Models\Kamar;
use App\Models\User;
use App\Models\Reservasi;
use App\Services\ReservasiService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ReservasiServiceTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `ReservasiServiceTest`, mengimpor `Kamar`, `User`, `Reservasi`, dan `ReservasiService`, lalu memasang trait `RefreshDatabase`.
- Fungsi: Mengisolasi setiap method test dalam transaksi database SQLite `:memory:` agar email unik `'penyewa@dummy.com'` bisa dipakai ulang di dua test berbeda tanpa error constraint.
- Kegunaan: Menguji logika harga, deteksi bentrok jadwal, dan penyimpanan reservasi pada `ReservasiService`.
- Manfaat & Dampak: Secara teknis lebih dekat ke integration/service test daripada unit test murni karena menulis langsung ke database SQLite.

#### Baris 16-38: Pengujian `hitungHarga()` untuk sewa bulanan 2 bulan
```php
    /**
     * Test the hitungHarga calculation logic.
     */
    public function test_hitung_harga_kalkulasi_dengan_benar(): void
    {
        // TODO: Buat mock/data dummy Kamar, panggil `ReservasiService::hitungHarga()`, dan buat assertion `assertEquals()` untuk memastikan nominal total sewa, nilai DP 30%, dan sisa pelunasan terhitung secara presisi sesuai rumus matematika.

        $kamar = Kamar::create([
            'nomor_kamar' => '101',
            'lantai' => 1,
            'tipe' => 'standar',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'tersedia'
        ]);

        $service = new ReservasiService();
        $rincian = $service->hitungHarga($kamar, 'bulanan', 2);

        $this->assertEquals(2000000, $rincian['total_harga']);
        $this->assertEquals(600000, $rincian['nominal_dp']);
        $this->assertEquals(1400000, $rincian['nominal_sisa']);
    }
```
- Arti: Membuat kamar seharga Rp 1.000.000/bulan, memanggil `hitungHarga($kamar, 'bulanan', 2)`, lalu mengecek bahwa `total_harga` = `2000000`, `nominal_dp` = `600000` (30%), dan `nominal_sisa` = `1400000`.
- Fungsi: Memverifikasi struktur array kembalian `$rincian` beserta hubungan `total_harga = nominal_dp + nominal_sisa`.
- Kegunaan: Menjaga perhitungan nominal yang dikirim ke Midtrans dan dicatat ke tabel `reservasi`.
- Manfaat & Dampak: Baris 21 masih menyisakan komentar `// TODO:` lama padahal implementasi test sudah selesai ditulis. Selain itu, test ini mengasumsikan `reservasi.dp_percentage` bernilai default `0.30` (tidak menyetel `config()` eksplisit seperti `KamarTest`).

#### Baris 40-67: `test_cek_double_booking` - setup data dan cek jadwal kosong
```php
    /**
     * Test cekDoubleBooking scheduling collision checker.
     */
    public function test_cek_double_booking_mendeteksi_tumpangan_jadwal(): void
    {
        $user = User::create([
            'nama' => 'Penyewa Dummy',
            'email' => 'penyewa@dummy.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567890',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '102',
            'lantai' => 1,
            'tipe' => 'deluxe',
            'luas_m2' => 15.0,
            'harga_bulan' => 1500000,
            'status' => 'tersedia'
        ]);

        $service = new ReservasiService();

        // 1. Awalnya tidak ada booking, harus ketersediaan bernilai false (tidak double booking)
        $this->assertFalse($service->cekDoubleBooking($kamar, '2026-06-01', '2026-06-05'));
```
- Arti: Membuat satu user penyewa dan satu kamar, lalu mengecek bahwa `cekDoubleBooking()` mengembalikan `false` (tidak bentrok) saat belum ada reservasi sama sekali.
- Fungsi: Menyiapkan baseline sebelum memasukkan data reservasi aktif dan batal.
- Kegunaan: Memastikan kamar kosong tidak keliru dilaporkan sedang terpesan.
- Manfaat & Dampak: Catatan kecilnya, `User::create()` di sini menggunakan `nik`, `nama_wali`, dan `no_wali` yang diisi otomatis oleh hook `User::creating()` di `tests/TestCase.php`.

#### Baris 68-86: Deteksi bentrok pada reservasi berstatus `pending`
```php
        // 2. Buat reservasi aktif (pending)
        Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => '2026-06-01',
            'tanggal_selesai' => '2026-06-10',
            'durasi' => 1,
            'total_harga' => 1500000,
            'status' => 'pending',
            'order_id' => 'RSV-AKTIF',
        ]);

        // 3. Rentang tanggal bersinggungan langsung (overlap) -> harus mengembalikan true
        $this->assertTrue($service->cekDoubleBooking($kamar, '2026-06-05', '2026-06-15'));

        // 4. Rentang tanggal tidak bersinggungan -> harus mengembalikan false
        $this->assertFalse($service->cekDoubleBooking($kamar, '2026-06-11', '2026-06-15'));
```
- Arti: Memasukkan reservasi `pending` pada `2026-06-01` sampai `2026-06-10`, lalu memastikan rentang `2026-06-05`..`2026-06-15` dianggap bentrok (`true`) dan `2026-06-11`..`2026-06-15` dianggap aman (`false`).
- Fungsi: Menguji query overlap tanggal pada `ReservasiService::cekDoubleBooking()` untuk status `pending`.
- Kegunaan: Mencegah dua calon penyewa memesan kamar yang sama pada tanggal yang tumpang tindih sementara pemesan pertama masih menunggu pembayaran.
- Manfaat & Dampak: Kasus batas tanggal menempel persis (`2026-06-10` sampai `2026-06-15`), overlap yang berada penuh di dalam rentang (`2026-06-03`..`2026-06-04`), atau rentang yang membungkus penuh (`2026-05-25`..`2026-06-20`) belum ikut dicek.

#### Baris 87-102: Reservasi berstatus `batal` tidak memblokir jadwal
```php
        // 5. Buat reservasi yang batal (status = batal)
        Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => '2026-06-20',
            'tanggal_selesai' => '2026-06-25',
            'durasi' => 1,
            'total_harga' => 1500000,
            'status' => 'batal',
            'order_id' => 'RSV-BATAL',
        ]);

        // 6. Memesan di rentang tanggal reservasi yang batal -> harus mengembalikan false (tidak terblokir)
        $this->assertFalse($service->cekDoubleBooking($kamar, '2026-06-22', '2026-06-24'));
    }
```
- Arti: Membuat reservasi berstatus `'batal'` pada `2026-06-20`..`2026-06-25`, lalu memastikan pemesanan di tengah rentang itu (`2026-06-22`..`2026-06-24`) mengembalikan `false`.
- Fungsi: Memverifikasi bahwa query `cekDoubleBooking()` mengecualikan status `batal` (misalnya lewat `whereIn('status', [...])` atau `whereNotIn`).
- Kegunaan: Membebaskan kamar agar langsung bisa dipesan orang lain setelah reservasi dibatalkan.
- Manfaat & Dampak: Status lain seperti `kadaluarsa`, `lunas`, atau `ditolak` belum diuji di method ini.

#### Baris 104-128: `test_buat_reservasi` - penyiapan user dan kamar
```php
    /**
     * Test buatReservasi records values accurately.
     */
    public function test_buat_reservasi_berhasil_menyimpan_dan_hitung_dp(): void
    {
        // TODO: Siapkan array data input parameter reservasi baru yang valid, panggil fungsi `buatReservasi()`, kemudian lakukan `assertDatabaseHas()` pada tabel reservasi untuk memverifikasi penyimpanan data dan keunikan order_id.

        $user = User::create([
            'nama' => 'Penyewa Dummy',
            'email' => 'penyewa@dummy.com',
            'password' => bcrypt('password'),
            'no_hp' => '081234567890',
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        $kamar = Kamar::create([
            'nomor_kamar' => '103',
            'lantai' => 1,
            'tipe' => 'vip',
            'luas_m2' => 20.0,
            'harga_bulan' => 2000000,
            'status' => 'tersedia'
        ]);
```
- Arti: Menyiapkan user penyewa dan kamar VIP seharga Rp 2.000.000/bulan untuk menguji pembuatan reservasi baru.
- Fungsi: Menyimpan dua baris prasyarat foreign key (`user_id` dan `kamar_id`). Sama seperti baris 21, komentar `// TODO:` di baris 109 adalah sisa draf lama.
- Kegunaan: Menyediakan data input yang valid bagi `ReservasiService::buatReservasi()`.
- Manfaat & Dampak: Aman menggunakan ulang `'penyewa@dummy.com'` karena `RefreshDatabase` me-rollback transaksi dari test sebelumnya.

#### Baris 129-152: Pemanggilan `buatReservasi()`, assertion database, dan komentar akhir
```php
        $service = new ReservasiService();
        
        $dataInput = [
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'tipe_sewa' => 'bulanan',
            'tanggal_mulai' => '2026-07-01',
            'tanggal_selesai' => '2026-07-31',
            'durasi' => 1,
        ];

        $reservasi = $service->buatReservasi($dataInput);

        $this->assertDatabaseHas('reservasi', [
            'id' => $reservasi->id,
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'total_harga' => 2000000,
            'nominal_dp' => 600000,
        ]);
    }
}

// Test Suite: Validate anti-overlap collision detection during room reservation booking.
```
- Arti: Memanggil `$service->buatReservasi($dataInput)` lalu mengecek tabel `reservasi` berisi baris dengan `id`, `user_id`, `kamar_id`, `total_harga = 2000000`, dan `nominal_dp = 600000`.
- Fungsi: `assertDatabaseHas()` menjalankan query `SELECT COUNT(*)` ke SQLite untuk memverifikasi data tersimpan akurat. Baris 152 adalah komentar satu baris di luar blok kelas (dengan akhiran CRLF di file sumber).
- Kegunaan: Memastikan `buatReservasi()` otomatis menghitung dan menyimpan `total_harga` serta `nominal_dp` berdasarkan harga kamar di database, bukan menerima angka mentah dari client.
- Manfaat & Dampak: Meskipun komentar `TODO` di baris 109 menyebut pengecekan "keunikan `order_id`", assertion di baris 142-148 tidak memeriksa kolom `order_id`, `status`, maupun `nominal_sisa`.

**Catatan Baris Kritis**
- Baris 21, 109, dan 152: Dua komentar `TODO` belum dibersihkan (dan bagian verifikasi keunikan `order_id` belum benar-benar di-assert), sementara baris 152 berisi komentar tunggal di luar kelas yang memicu line-ending CRLF terpisah dari baris lain.
- Baris 36 dan 147: Keduanya bergantung pada `reservasi.dp_percentage` default `0.30`; jika `.env` lokal mengubah persentase DP, kedua test ini langsung gagal.
- Baris 66-101: Skenario boundary date (check-in tepat di hari check-out `2026-06-10`), kamar berbeda (tidak boleh saling memblokir), dan status `kadaluarsa`/`lunas` belum diuji.

## `tests/Unit/SanitizerTest.php` (156 baris)

**Konteks File**
File ini menguji langsung tiga method statis pada kelas utilitas `App\Support\Sanitizer`: `Sanitizer::currency()`, `Sanitizer::phoneNumber()`, dan `Sanitizer::email()`. Karena `Sanitizer` adalah kelas PHP murni tanpa dependensi framework, file ini mewarisi `PHPUnit\Framework\TestCase` dan mencakup 13 method test termasuk format Rupiah Indonesia, format Inggris/internasional, angka negatif/akuntansi, spasi Unicode NBSP, dan normalisasi nomor telepon internasional.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Namespace, import `Sanitizer`, dan deklarasi kelas
```php
<?php

namespace Tests\Unit;

use App\Support\Sanitizer;
use PHPUnit\Framework\TestCase;

class SanitizerTest extends TestCase
{
```
- Arti: Membuka `SanitizerTest` di namespace `Tests\Unit`, mengimpor `App\Support\Sanitizer`, dan mewarisi `PHPUnit\Framework\TestCase` langsung.
- Fungsi: Menjalankan 13 unit test murni tanpa mem-boot container Laravel.
- Kegunaan: Menguji komponen sanitasi inti yang dipakai ulang oleh trait `HasSanitizedInput`, `SanitizesCurrency`, dan berbagai `FormRequest`.
- Manfaat & Dampak: Eksekusi super cepat dan sekaligus membuktikan bahwa `Sanitizer` bebas dari ketergantungan facade Laravel.

#### Baris 10-18: Input numerik dan `null` pada `Sanitizer::currency()`
```php
    /**
     * Test currency parsing with integer and float inputs.
     */
    public function test_currency_passes_numeric_types_directly(): void
    {
        $this->assertEquals(1500000, Sanitizer::currency(1500000));
        $this->assertEquals(1250.75, Sanitizer::currency(1250.75));
        $this->assertNull(Sanitizer::currency(null));
    }
```
- Arti: Memastikan integer `1500000`, float `1250.75`, dan `null` dilewatkan apa adanya tanpa salah diparse sebagai string.
- Fungsi: Mencegah bug di mana angka `1250.75` dikonversi menjadi string lalu titik desimalnya keliru dianggap pemisah ribuan.
- Kegunaan: Menangani payload JSON API atau pemanggilan internal yang sudah mengirim angka bertipe `int`/`float` atau `null`.
- Manfaat & Dampak: Menjamin idempotensi `Sanitizer::currency()` saat dipanggil dua kali pada nilai yang sudah bersih.

#### Baris 20-27: Parsing string desimal standar database
```php
    /**
     * Test currency parsing with standard database decimal string format.
     */
    public function test_currency_parses_database_decimal_format(): void
    {
        $this->assertEquals(1400000.0, Sanitizer::currency('1400000.00'));
        $this->assertEquals(750000.5, Sanitizer::currency('750000.5'));
    }
```
- Arti: Memastikan string `'1400000.00'` menjadi `1400000.0` dan `'750000.5'` menjadi `750000.5` (titik diikuti 1 atau 2 digit dianggap desimal, bukan ribuan).
- Fungsi: Menguji heuristik titik desimal saat data datang dari kolom `DECIMAL` MySQL/SQLite yang oleh PHP PDO sering dikembalikan sebagai string.
- Kegunaan: Mencegah harga `1400000.00` membengkak 100 kali lipat menjadi `140000000` saat admin membuka form edit kamar dan menekan simpan tanpa mengubah nominal.
- Manfaat & Dampak: Salah satu bug paling fatal di aplikasi finansial Indonesia (menghapus semua titik secara membabi buta) ditahan oleh test ini.

#### Baris 29-37: Parsing format angka Indonesia
```php
    /**
     * Test currency parsing with Indonesian thousand separator and decimals.
     */
    public function test_currency_parses_indonesian_formats(): void
    {
        $this->assertEquals(1500000.0, Sanitizer::currency('1.500.000'));
        $this->assertEquals(1500000.5, Sanitizer::currency('1.500.000,50'));
        $this->assertEquals(1500000.5, Sanitizer::currency('1500000,50'));
    }
```
- Arti: Memastikan pemisah ribuan titik (`1.500.000`), gabungan titik ribuan + koma desimal (`1.500.000,50`), dan koma desimal tanpa pemisah ribuan (`1500000,50`) semuanya diubah menjadi float yang tepat.
- Fungsi: Menguji konversi titik (dihapus) dan koma (diubah jadi titik) untuk lokalisasi `id_ID`.
- Kegunaan: Menangani format ketikan manual pengguna/admin Indonesia di form harga kamar, pengeluaran, dan tagihan.
- Manfaat & Dampak: Memastikan ketiga variasi penulisan menghasilkan nilai numerik standar yang aman disimpan ke kolom `DECIMAL`.

#### Baris 39-48: Penghapusan simbol `Rp`, `Rp.`, spasi, dan interpretasi `'1,000'`
```php
    /**
     * Test currency parsing with prefix and non-numeric symbols.
     */
    public function test_currency_strips_symbols_and_spaces(): void
    {
        $this->assertEquals(1500000.0, Sanitizer::currency('Rp 1.500.000'));
        $this->assertEquals(1500000.5, Sanitizer::currency('Rp. 1.500.000,50'));
        // In Indonesian locale, comma is decimal, so '1,000' is 1.0 (one)
        $this->assertEquals(1.0, Sanitizer::currency('1,000'));
    }
```
- Arti: Memastikan awalan `'Rp '` dan `'Rp. '` dibuang dengan bersih, sekaligus mengunci keputusan desain bahwa `'1,000'` (satu koma tunggal) diperlakukan sebagai angka `1.0` (desimal Indonesia), bukan seribu.
- Fungsi: Menguji pembersihan karakter non-numerik dan mendokumentasikan aturan ambiguitas koma tunggal.
- Kegunaan: Mendukung input hasil copy-paste dari tampilan harga Rupiah (`Rp 1.500.000`) dan menjaga konsistensi aturan locale Indonesia.
- Manfaat & Dampak: Baris 47 menandai kontrak perilaku yang disengaja: jika pengguna memasukkan angka Inggris `1,000` (tanpa `.00`), sistem membacanya sebagai `1.0`.

#### Baris 50-57: Pelestarian desimal presisi 4 digit
```php
    /**
     * Test currency parsing does not corrupt standard decimals with 3+ decimal places.
     */
    public function test_currency_does_not_corrupt_standard_precise_decimals(): void
    {
        // "12.3456" should remain 12.3456 (4 decimal places), while "12.345" is 12345 (thousands separator)
        $this->assertEquals(12.3456, Sanitizer::currency('12.3456'));
    }
```
- Arti: Memastikan `'12.3456'` (4 angka di belakang titik) tetap `12.3456` dan tidak dianggap pemisah ribuan (karena pemisah ribuan selalu tepat 3 digit di belakang titik).
- Fungsi: Menguji regex pendeteksi ribuan `\.(\d{3})` agar tidak salah memakan pecahan 4+ digit.
- Kegunaan: Menjaga nilai desimal presisi tinggi (misalnya hasil kalkulasi atau rasio) tidak rusak jika melewati `Sanitizer::currency()`.
- Manfaat & Dampak: Mencegah bug lonjakan 10.000x pada string desimal presisi.

#### Baris 59-68: Input kosong dan non-digit pada `Sanitizer::phoneNumber()`
```php
    /**
     * Test phone number normalization with empty inputs.
     */
    public function test_phone_number_returns_empty_on_empty_input(): void
    {
        $this->assertEquals('', Sanitizer::phoneNumber(null));
        $this->assertEquals('', Sanitizer::phoneNumber(''));
        $this->assertEquals('', Sanitizer::phoneNumber('   '));
        $this->assertEquals('', Sanitizer::phoneNumber('abc'));
    }
```
- Arti: Memastikan `null`, string kosong, spasi saja, dan huruf `'abc'` semuanya mengembalikan `''`.
- Fungsi: Menguji penghapusan karakter non-digit dan guard string kosong agar tidak memicu penambahan awalan `'62'` pada hasil kosong.
- Kegunaan: Menjaga data `no_hp` tetap bersih saat input opsional dikosongkan atau diisi teks acak.
- Manfaat & Dampak: Mencegah bug klasik di mana input `''` malah berubah menjadi `'62'`.

#### Baris 70-86: Normalisasi empat variasi prefiks nomor Indonesia
```php
    /**
     * Test phone number normalization formats.
     */
    public function test_phone_number_normalizes_prefixes(): void
    {
        // 08... -> 628...
        $this->assertEquals('628123456789', Sanitizer::phoneNumber('08123456789'));
        
        // 6208... -> 628...
        $this->assertEquals('628123456789', Sanitizer::phoneNumber('6208123456789'));
        
        // 812... -> 62812...
        $this->assertEquals('628123456789', Sanitizer::phoneNumber('8123456789'));
        
        // 628... -> 628...
        $this->assertEquals('628123456789', Sanitizer::phoneNumber('628123456789'));
    }
```
- Arti: Memastikan format `08...`, salah ketik `6208...`, tanpa nol `812...`, dan format standar `628...` semuanya bermuara pada `'628123456789'`.
- Fungsi: Menguji urutan cabang normalisasi kode negara Indonesia pada `Sanitizer::phoneNumber()`.
- Kegunaan: Menyeragamkan nomor HP penyewa dan wali agar sesuai dengan format yang diminta API Fonnte dan tautan `wa.me/628...`.
- Manfaat & Dampak: Kasus `6208...` sangat sering terjadi saat pengguna menyalin nomor dari formulir yang sudah menyisipkan `+62` lalu mengetik ulang `08`.

#### Baris 88-95: Pembersihan simbol pemisah nomor HP
```php
    /**
     * Test phone number sanitizes non-numeric formatting characters.
     */
    public function test_phone_number_strips_formatting_characters(): void
    {
        $this->assertEquals('6281234567890', Sanitizer::phoneNumber('+62 812-3456-7890'));
        $this->assertEquals('6281234567890', Sanitizer::phoneNumber('(0812) 3456-7890'));
    }
```
- Arti: Memastikan tanda `+`, spasi, `-`, dan kurung `( )` dibuang sebelum prefiks dinormalisasi.
- Fungsi: Menguji regex `preg_replace('/\D+/', '', ...)` yang dipadukan dengan normalisasi prefiks `62`.
- Kegunaan: Memudahkan pengguna menempelkan nomor langsung dari daftar kontak ponsel tanpa perlu menghapus spasi dan strip secara manual.
- Manfaat & Dampak: Mencegah kegagalan kirim WhatsApp akibat karakter pemisah yang tersisa di nomor tujuan.

#### Baris 97-104: Pelestarian kode negara asing
```php
    /**
     * Test phone number keeps international prefixes intact if not Indonesian.
     */
    public function test_phone_number_preserves_other_international_prefixes(): void
    {
        // US number +1 555-0100 -> should clean to 15550100 and NOT prepend 62
        $this->assertEquals('15550100', Sanitizer::phoneNumber('+1 555-0100'));
    }
```
- Arti: Memastikan nomor Amerika `'+1 555-0100'` dibersihkan menjadi `'15550100'` tanpa dipaksa ditambah awalan `'62'`.
- Fungsi: Memverifikasi bahwa penambahan prefiks `62` hanya berlaku untuk nomor berawalan `0` atau `8`, bukan semua nomor yang tidak berawalan `62`.
- Kegunaan: Mengakomodasi calon penyewa atau wali yang memakai nomor luar negeri.
- Manfaat & Dampak: Mencegah perusakan nomor internasional seperti `15550100` menjadi `6215550100`.

#### Baris 106-118: Parsing format mata uang Inggris/internasional
```php
    /**
     * Test currency parsing with English/International formats.
     */
    public function test_currency_parses_english_and_international_formats(): void
    {
        // English formats with multiple commas
        $this->assertEquals(1500000.0, Sanitizer::currency('1,500,000'));
        $this->assertEquals(1500000.5, Sanitizer::currency('1,500,000.50'));
        $this->assertEquals(1500.5, Sanitizer::currency('1,500.50'));
        
        // Symbols with English formats
        $this->assertEquals(1500.5, Sanitizer::currency('$ 1,500.50'));
    }
```
- Arti: Memastikan format Inggris dengan lebih dari satu koma (`1,500,000`), atau koma yang diikuti titik desimal (`1,500.50`, `$ 1,500.50`), berhasil dikenali dan diubah menjadi float yang benar.
- Fungsi: Menguji cabang pembanding posisi koma dan titik terakhir serta jumlah koma pada `Sanitizer::currency()`.
- Kegunaan: Mendukung angka hasil salinan dari spreadsheet atau browser yang memakai locale `en-US`.
- Manfaat & Dampak: Tetap konsisten dengan baris 47: koma tunggal tanpa titik (`1,000`) dibaca `1.0`, sedangkan koma ganda (`1,500,000`) atau koma-plus-titik (`1,500.50`) dibaca ribuan Inggris.

#### Baris 120-134: Parsing format angka negatif (tanda minus dan kurung akuntansi)
```php
    /**
     * Test currency parsing with negative formatting styles.
     */
    public function test_currency_parses_negative_formats(): void
    {
        // Negative sign prefixes
        $this->assertEquals(-1500000.0, Sanitizer::currency('-1.500.000'));
        $this->assertEquals(-1500000.5, Sanitizer::currency('-Rp 1.500.000,50'));
        $this->assertEquals(-1500.5, Sanitizer::currency('- $1,500.50'));

        // Parentheses formatting (accounting)
        $this->assertEquals(-1500000.0, Sanitizer::currency('(1.500.000)'));
        $this->assertEquals(-1500000.5, Sanitizer::currency('Rp (1.500.000,50)'));
        $this->assertEquals(-1500.5, Sanitizer::currency('($1,500.50)'));
    }
```
- Arti: Menguji enam variasi penulisan negatif, baik dengan tanda `-` (`-1.500.000`, `-Rp 1.500.000,50`, `- $1,500.50`) maupun tanda kurung akuntansi (`(1.500.000)`, `Rp (1.500.000,50)`, `($1,500.50)`).
- Fungsi: Memastikan tanda negatif dideteksi sebelum simbol/kurung dibersihkan, lalu diterapkan kembali ke hasil float.
- Kegunaan: Penting untuk nominal penyesuaian, pengembalian dana, atau angka negatif hasil copy-paste laporan keuangan Excel. Selain itu, dengan melestarikan tanda minus, rule validasi `min:0` pada Laravel bisa menolak input negatif alih-alih diam-diam mengubah `-500000` menjadi `500000`.
- Manfaat & Dampak: Mencegah manipulasi atau salah ketik nominal negatif yang berpotensi menyamar menjadi positif.

#### Baris 136-143: Penanganan spasi Unicode (NBSP)
```php
    /**
     * Test currency parsing handles non-breaking spaces and multi-byte whitespace.
     */
    public function test_currency_handles_unicode_whitespace(): void
    {
        // Non-breaking space \u{00A0}
        $this->assertEquals(1500000.0, Sanitizer::currency("Rp\u{00A0}1.500.000"));
    }
```
- Arti: Memastikan string `"Rp\u{00A0}1.500.000"` yang memakai non-breaking space (`U+00A0`) di antara `Rp` dan angka tetap diparse menjadi `1500000.0`.
- Fungsi: Escape sequence `\u{00A0}` di dalam string kutip ganda PHP menghasilkan byte NBSP UTF-8 (`0xC2 0xA0`). Test memastikan regex pembersih memakai modifier Unicode (`/u`) sehingga NBSP terhapus bersih.
- Kegunaan: `Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR' })` di JavaScript browser secara default menyisipkan NBSP setelah `Rp`; test ini menjaga input yang disalin dari browser tidak gagal dibaca backend.
- Manfaat & Dampak: Tanpa modifier `/u`, `preg_replace` atau `trim()` standar PHP tidak selalu menghapus `\u{00A0}`.

#### Baris 145-156: Pengujian `Sanitizer::email()` dan penutup kelas
```php
    /**
     * Test email sanitization trims and lowercases input.
     */
    public function test_email_sanitization(): void
    {
        $this->assertEquals('user@example.com', Sanitizer::email('  USER@EXAMPLE.COM  '));
        $this->assertEquals('', Sanitizer::email(null));
        $this->assertEquals('', Sanitizer::email('   '));
    }
}
```
- Arti: Memastikan `Sanitizer::email()` memangkas spasi tepi, mengubah huruf kapital menjadi kecil, serta mengubah `null` dan spasi saja menjadi `''`.
- Fungsi: Menjalankan tiga assertion terakhir lalu menutup kelas (baris 155-156 berupa baris kosong penutup di file sumber).
- Kegunaan: Mengunci aturan normalisasi email tunggal yang dipakai di seluruh lapisan form request.
- Manfaat & Dampak: Menjaga pencocokan email saat login dan pendaftaran konsisten case-insensitive.

**Catatan Baris Kritis**
- Baris 47 dan 112-114: Ada batas semantik tipis antara `'1,000'` (`1.0`) dan `'1,500,000'` (`1500000.0`) atau `'1,500.50'` (`1500.5`). Siapa pun yang mengubah `Sanitizer::currency()` perlu memperhatikan aturan ambiguitas koma tunggal ini agar tidak memecahkan salah satu kontrak.
- Baris 123-134: Kasus tanda negatif yang ditulis di belakang (`1.500.000-`) atau dua tanda negatif (`--1000`) serta input string sampah tanpa angka (`'Rp -'`) belum diuji.

## `tests/Unit/SanitizesCurrencyTest.php` (75 baris)

**Konteks File**
File ini menguji trait `App\Traits\SanitizesCurrency` yang menyediakan helper `sanitizeCurrency()` dan `sanitizeCurrencyFields()` untuk membersihkan string format Rupiah di controller atau `FormRequest`. Untuk tiga test pertama, trait dipasang pada kelas anonim polos di `setUp()`, sedangkan test keempat membungkusnya di dalam subclass anonim `FormRequest`.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Namespace, import, dan properti objek dummy
```php
<?php

namespace Tests\Unit;

use App\Traits\SanitizesCurrency;
use Illuminate\Http\Request;
use Tests\TestCase;

class SanitizesCurrencyTest extends TestCase
{
    private object $dummy;
```
- Arti: Mendeklarasikan `SanitizesCurrencyTest` di `Tests\Unit`, mengimpor trait `SanitizesCurrency` dan `Illuminate\Http\Request`, serta menyiapkan properti `$dummy`.
- Fungsi: Menyiapkan kelas test Laravel untuk membungkus trait. Baris 6 (`use Illuminate\Http\Request;`) tidak pernah dipakai karena test keempat langsung memakai FQCN `\Illuminate\Foundation\Http\FormRequest`.
- Kegunaan: Menguji sanitasi mata uang di level trait tanpa terikat pada satu `FormRequest` spesifik.
- Manfaat & Dampak: Import `Request` yang menganggur aman dihapus saat merapikan kode tanpa mengubah hasil test.

#### Baris 13-25: Inisialisasi kelas anonim di `setUp()`
```php
    protected function setUp(): void
    {
        parent::setUp();

        $this->dummy = new class {
            use SanitizesCurrency;

            public function testSanitize(mixed $value): mixed
            {
                return $this->sanitizeCurrency($value);
            }
        };
    }
```
- Arti: Membuat objek anonim baru sebelum setiap test untuk membuka akses publik ke method `protected sanitizeCurrency()`.
- Fungsi: `testSanitize()` meneruskan argumen bertipe `mixed` langsung ke trait dan mengembalikan hasilnya tanpa mengubah tipe.
- Kegunaan: Mempermudah pemanggilan `sanitizeCurrency()` pada tiga skenario unit test berikut.
- Manfaat & Dampak: Memastikan trait tetap bisa dipakai di kelas non-`FormRequest` (seperti service atau command) selama hanya memanggil `sanitizeCurrency()`.

#### Baris 27-35: Pengujian string berformat Rupiah
```php
    /**
     * Test sanitasi string format Rupiah ke decimal/numeric.
     */
    public function test_sanitizes_formatted_rupiah_string(): void
    {
        $this->assertEquals(1500000, $this->dummy->testSanitize('Rp 1.500.000'));
        $this->assertEquals(250000, $this->dummy->testSanitize('Rp. 250.000'));
        $this->assertEquals(75000, $this->dummy->testSanitize('75.000'));
    }
```
- Arti: Mengecek bahwa `'Rp 1.500.000'`, `'Rp. 250.000'`, dan `'75.000'` semuanya dibersihkan menjadi angka `1500000`, `250000`, dan `75000`.
- Fungsi: Memverifikasi tiga bentuk umum input Rupiah tanpa desimal melalui `SanitizesCurrency::sanitizeCurrency()`.
- Kegunaan: Memastikan form yang masih memakai trait `SanitizesCurrency` (bukan `HasSanitizedInput`) tetap membersihkan prefiks `Rp` dan titik ribuan.
- Manfaat & Dampak: Memakai `assertEquals()` sehingga cocok baik bila kembalian berupa `int` maupun `float` (`1500000.0`).

#### Baris 37-44: Pengujian input `null` dan string kosong
```php
    /**
     * Test penanganan input null dan string kosong.
     */
    public function test_handles_null_and_empty_inputs(): void
    {
        $this->assertNull($this->dummy->testSanitize(null));
        $this->assertEquals('', $this->dummy->testSanitize(''));
    }
```
- Arti: Memastikan `null` tetap `null` dan `''` tetap `''` (tidak dipaksa menjadi `0`).
- Fungsi: Menguji guard input kosong di awal `sanitizeCurrency()`.
- Kegunaan: Memungkinkan field biaya opsional atau rule validasi `required`/`nullable` membedakan antara "tidak diisi" (`null`/`''`) dan "diisi nol rupiah" (`0`).
- Manfaat & Dampak: Tanpa guard ini, field nominal wajib yang dibiarkan kosong bisa diam-diam lolos validasi sebagai `0`.

#### Baris 46-53: Pengujian input integer dan float
```php
    /**
     * Test sanitasi input numerik (int dan float).
     */
    public function test_sanitizes_numeric_inputs(): void
    {
        $this->assertEquals(500000, $this->dummy->testSanitize(500000));
        $this->assertEquals(125000.75, $this->dummy->testSanitize(125000.75));
    }
```
- Arti: Memastikan angka `500000` dan `125000.75` dikembalikan dengan nilai yang sama tanpa terkorupsi.
- Fungsi: Menguji jalur cepat (`is_int`/`is_float`) pada `sanitizeCurrency()`.
- Kegunaan: Menjaga input JSON numerik atau nilai yang sudah disanitasi sebelumnya tidak berubah ketika melewati trait.
- Manfaat & Dampak: Mencegah titik pada float `125000.75` hilang dan menjadi `12500075`.

#### Baris 55-75: Pengujian helper batch `sanitizeCurrencyFields()` pada `FormRequest`
```php
    /**
     * Test batch helper sanitizeCurrencyFields pada Request.
     */
    public function test_sanitizes_multiple_currency_fields_on_request(): void
    {
        $formRequest = new class extends \Illuminate\Foundation\Http\FormRequest {
            use SanitizesCurrency;

            public function runSanitizeFields(array $fields): void
            {
                $this->sanitizeCurrencyFields($fields);
            }
        };

        $formRequest->initialize(['nominal' => 'Rp 500.000', 'biaya_tambahan' => 'Rp 50.000']);
        $formRequest->runSanitizeFields(['nominal', 'biaya_tambahan']);

        $this->assertEquals(500000, $formRequest->input('nominal'));
        $this->assertEquals(50000, $formRequest->input('biaya_tambahan'));
    }
}
```
- Arti: Membuat subclass anonim `FormRequest` yang memakai `SanitizesCurrency`, mengisinya dengan dua field Rupiah (`nominal` dan `biaya_tambahan`), menjalankan `sanitizeCurrencyFields()`, lalu memeriksa kedua nilai lewat `$formRequest->input()`.
- Fungsi: `$formRequest->initialize([...])` mengisi query bag pada objek Symfony/Laravel `Request` tanpa mengeksekusi validasi. `sanitizeCurrencyFields()` melakukan sanitasi lalu me-`merge()` balik nilai bersihnya ke request.
- Kegunaan: Memverifikasi pembersihan serentak beberapa kolom nominal pada form pengeluaran atau pembayaran manual.
- Manfaat & Dampak: Belum ada kasus uji ketika salah satu nama field di `$fields` tidak dikirim di payload request.

**Catatan Baris Kritis**
- Baris 6: `use Illuminate\Http\Request;` tidak dipakai di mana pun dalam file ini.
- Baris 58-74: Hanya field yang hadir dan berbentuk string Rupiah yang diuji; perilaku saat field tidak ada atau bernilai `null`/array di dalam `sanitizeCurrencyFields()` belum terverifikasi.

## `tests/Unit/TagihanBannerTest.php` (90 baris)

**Konteks File**
File ini menguji accessor `banner_status` pada model `App\Models\Tagihan` yang menentukan judul dan pesan banner peringatan di dashboard penyewa. Lima skenario dengan atribut `#[Test]` mencakup status `pending` (belum jatuh tempo dan jatuh tempo hari ini) serta eskalasi `terlambat` untuk bulan ke-1, ke-2, dan ke-3 ke atas.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, import, dan `RefreshDatabase`
```php
<?php

namespace Tests\Unit;


use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;
use App\Models\Tagihan;
use Carbon\Carbon;
use Illuminate\Foundation\Testing\RefreshDatabase;

class TagihanBannerTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `TagihanBannerTest`, mengimpor atribut `#[Test]`, model `Tagihan`, `Carbon\Carbon`, dan trait `RefreshDatabase`.
- Fungsi: Mem-boot aplikasi Laravel dan memigrasi SQLite `:memory:` sebelum setiap test.
- Kegunaan: Menyiapkan lingkungan pengujian untuk accessor `Tagihan::banner_status`.
- Manfaat & Dampak: Sama seperti `KeluhanTest`, seluruh test di file ini hanya memakai `new Tagihan(...)` tanpa query DB, sehingga `RefreshDatabase` sebenarnya tidak dibutuhkan dan hanya menambah beban eksekusi.

#### Baris 16-29: Banner menunggu pembayaran ketika belum jatuh tempo
```php
    #[Test]
    public function it_returns_waiting_payment_banner_when_not_late()
    {
        $tagihan = new Tagihan([
            'status' => 'pending',
            'bulan_keterlambatan' => 0,
            'tanggal_jatuh_tempo' => Carbon::now()->addDays(3),
        ]);

        $banner = $tagihan->banner_status;

        $this->assertEquals('Tagihan Menunggu Pembayaran', $banner['title']);
        $this->assertStringContainsString('3 Hari lagi', $banner['message']);
    }
```
- Arti: Membuat tagihan `pending` dengan `bulan_keterlambatan = 0` yang jatuh tempo 3 hari dari sekarang, lalu mengecek bahwa `banner_status['title']` adalah `'Tagihan Menunggu Pembayaran'` dan pesannya memuat `'3 Hari lagi'`.
- Fungsi: Memicu accessor `banner_status` pada `Tagihan` yang menghitung selisih hari terhadap tanggal hari ini.
- Kegunaan: Memberi pengingat ramah kepada penyewa sebelum tanggal jatuh tempo tiba.
- Manfaat & Dampak: Karena `Carbon::now()` tidak dibekukan dengan `Carbon::setTestNow()`, bila accessor menghitung `diffInDays()` terhadap `now()` dan jam sempat bergeser 1 detik di antara baris 22 dan baris 25 (atau tepat tengah malam), hasil bisa turun ke `2` hari jika tidak memakai `startOfDay()`.

#### Baris 31-44: Banner ketika jatuh tempo tepat hari ini
```php
    #[Test]
    public function it_returns_today_due_message_when_due_date_is_today()
    {
        $tagihan = new Tagihan([
            'status' => 'pending',
            'bulan_keterlambatan' => 0,
            'tanggal_jatuh_tempo' => Carbon::today(),
        ]);

        $banner = $tagihan->banner_status;

        $this->assertEquals('Tagihan Menunggu Pembayaran', $banner['title']);
        $this->assertStringContainsString('Hari ini adalah batas akhir pembayaran', $banner['message']);
    }
```
- Arti: Menyetel `tanggal_jatuh_tempo` ke `Carbon::today()` (hari ini pukul 00:00:00) dan memeriksa pesan khusus `'Hari ini adalah batas akhir pembayaran'`.
- Fungsi: Menguji cabang selisih hari `=== 0` pada accessor `banner_status`.
- Kegunaan: Mengganti teks canggung `'0 Hari lagi'` menjadi pemberitahuan tegas bahwa hari ini batas akhir bayar.
- Manfaat & Dampak: Mengonfirmasi bahwa perbandingan tanggal di model menormalisasi jam ke awal hari (bukan membandingkan timestamp `00:00:00` terhadap jam siang hari ini yang akan dianggap sudah lewat).

#### Baris 46-59: Banner keterlambatan bulan 1 (belum ada denda)
```php
    #[Test]
    public function it_returns_overdue_month_1_banner_when_bulan_keterlambatan_is_1()
    {
        $tagihan = new Tagihan([
            'status' => 'terlambat',
            'bulan_keterlambatan' => 1,
            'tanggal_jatuh_tempo' => Carbon::now()->subDays(5),
        ]);

        $banner = $tagihan->banner_status;

        $this->assertEquals('Tagihan Terlambat (Bulan 1)', $banner['title']);
        $this->assertStringContainsString('Belum ada denda', $banner['message']);
    }
```
- Arti: Menguji tagihan `terlambat` dengan `bulan_keterlambatan = 1` dan jatuh tempo 5 hari lalu; judul harus `'Tagihan Terlambat (Bulan 1)'` dan pesan memuat `'Belum ada denda'`.
- Fungsi: Menguji cabang eskalasi tunggakan tahap pertama di `Tagihan::banner_status`.
- Kegunaan: Mengomunikasikan kebijakan kos bahwa keterlambatan bulan pertama belum dikenai denda.
- Manfaat & Dampak: Mencegah penyewa keliru mengira sudah terkena denda pada bulan keterlambatan pertama.

#### Baris 61-74: Banner keterlambatan bulan 2 (orang tua/wali dihubungi)
```php
    #[Test]
    public function it_returns_overdue_month_2_banner_when_bulan_keterlambatan_is_2()
    {
        $tagihan = new Tagihan([
            'status' => 'terlambat',
            'bulan_keterlambatan' => 2,
            'tanggal_jatuh_tempo' => Carbon::now()->subMonth(),
        ]);

        $banner = $tagihan->banner_status;

        $this->assertEquals('Tagihan Terlambat (Bulan 2)', $banner['title']);
        $this->assertStringContainsString('Orang tua Anda telah dihubungi', $banner['message']);
    }
```
- Arti: Menguji `bulan_keterlambatan = 2` dengan judul `'Tagihan Terlambat (Bulan 2)'` dan pesan `'Orang tua Anda telah dihubungi'`.
- Fungsi: Memverifikasi cabang eskalasi tahap kedua.
- Kegunaan: Memberi tahu penyewa bahwa tunggakan bulan kedua sudah dieskalasi ke kontak wali.
- Manfaat & Dampak: Mengunci salinan teks penting pada level copywriting; perubahan kata di model harus diikuti pembaruan di sini.

#### Baris 76-90: Banner keterlambatan bulan 3+ (denda 5%)
```php
    #[Test]
    public function it_returns_overdue_month_3_plus_banner_when_bulan_keterlambatan_is_3()
    {
        $tagihan = new Tagihan([
            'status' => 'terlambat',
            'bulan_keterlambatan' => 3,
            'tanggal_jatuh_tempo' => Carbon::now()->subMonths(2),
        ]);

        $banner = $tagihan->banner_status;

        $this->assertEquals('Tagihan Terlambat (Bulan 3+)', $banner['title']);
        $this->assertStringContainsString('Denda keterlambatan 5%', $banner['message']);
    }
}
```
- Arti: Menguji `bulan_keterlambatan = 3` dengan judul `'Tagihan Terlambat (Bulan 3+)'` dan pesan memuat `'Denda keterlambatan 5%'`.
- Fungsi: Memverifikasi cabang eskalasi tertinggi (`>= 3`) pada `Tagihan::banner_status`.
- Kegunaan: Menginformasikan pengenaan denda 5% kepada penyewa yang menunggak 3 bulan atau lebih.
- Manfaat & Dampak: Status lain seperti `lunas`, `gagal`, atau `bulan_keterlambatan = 4` (untuk membuktikan `>= 3`, bukan `=== 3`) belum diuji, begitu juga key style/warna banner jika ada.

**Catatan Baris Kritis**
- Baris 14: `RefreshDatabase` tidak diperlukan karena seluruh test hanya membuat model di memori.
- Baris 22, 37, 52, 67, 82: Tidak memakai `Carbon::setTestNow()`, sehingga test bergantung pada jam sistem saat dijalankan (rawan flaky jika melewati pergantian hari tepat di tengah eksekusi).

## `tests/Unit/TagihanTest.php` (112 baris)

**Konteks File**
File ini menguji lima accessor dan satu method domain pada model `App\Models\Tagihan`: `nominal_deposit`, `nominal_pokok_display`, `status_badge_class`, `wa_confirmation_message`, `computed_status`, dan `canBeConfirmedManually()`. Seluruh tujuh method test menggunakan `new Tagihan(...)` di memori tanpa menyimpan data ke database, meskipun kelas tetap memasang `RefreshDatabase`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, import `Tagihan`, dan `RefreshDatabase`
```php
<?php

namespace Tests\Unit;

use Tests\TestCase;
use App\Models\Tagihan;
use Illuminate\Foundation\Testing\RefreshDatabase;

class TagihanTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `TagihanTest` yang mewarisi `Tests\TestCase`, mengimpor model `Tagihan`, dan memasang `RefreshDatabase`.
- Fungsi: Mem-boot Laravel dan menyiapkan migrasi database sebelum tiap method test.
- Kegunaan: Menjadi wadah pengujian perilaku finansial dan tampilan pada model `Tagihan`.
- Manfaat & Dampak: Seperti `KeluhanTest` dan `TagihanBannerTest`, trait `RefreshDatabase` belum terpakai karena tidak ada satu pun query SQL di file ini.

#### Baris 13-22: Kalkulasi accessor `nominal_deposit`
```php
    public function test_nominal_deposit_accessor_calculates_correctly()
    {
        $tagihan = new Tagihan([
            'nominal_total' => 1500000,
            'nominal_pokok' => 1200000,
            'nominal_denda' => 100000,
        ]);

        $this->assertEquals(200000, $tagihan->nominal_deposit);
    }
```
- Arti: Dengan total Rp 1.500.000, pokok Rp 1.200.000, dan denda Rp 100.000, selisihnya (`1500000 - 1200000 - 100000`) harus menghasilkan `nominal_deposit = 200000`.
- Fungsi: Menguji rumus derivasi deposit dari selisih tiga kolom nominal pada tabel `tagihan`.
- Kegunaan: Menampilkan rincian komponen deposit di kuitansi PDF dan halaman detail tagihan.
- Manfaat & Dampak: Jika urutan pengurangan keliru (misalnya lupa mengurangi `nominal_denda`), test langsung menangkap selisihnya.

#### Baris 24-33: Guard agar `nominal_deposit` tidak pernah negatif
```php
    public function test_nominal_deposit_accessor_never_returns_negative_values()
    {
        $tagihan = new Tagihan([
            'nominal_total' => 1000000,
            'nominal_pokok' => 1200000,
            'nominal_denda' => 100000,
        ]);

        $this->assertEquals(0, $tagihan->nominal_deposit);
    }
```
- Arti: Saat `nominal_total` (`1000000`) lebih kecil daripada `nominal_pokok + nominal_denda` (`1300000`), hasil `nominal_deposit` harus dijepit di `0`, bukan `-300000`.
- Fungsi: Memverifikasi penggunaan `max(0, ...)` di dalam accessor `nominal_deposit`.
- Kegunaan: Mencegah angka deposit minus muncul pada tagihan yang mendapat diskon atau penyesuaian manual.
- Manfaat & Dampak: Menjaga tampilan invoice tetap masuk akal meskipun ada data diskon yang menurunkan `nominal_total`.

#### Baris 35-47: Regresi data legacy full payment multi-bulan
```php
    public function test_full_payment_multi_month_invoice_never_reports_deposit()
    {
        // Legacy production data shape: 3-month full payment with 1-month nominal_pokok
        $legacyTagihan = new Tagihan([
            'nominal_pokok' => 712500,
            'nominal_denda' => 0,
            'nominal_total' => 2137500,
            'keterangan' => 'Tagihan bulan pertama lunas via Reservasi Online (Full Payment).',
        ]);

        $this->assertEquals(0, $legacyTagihan->nominal_deposit);
        $this->assertEquals(2137500.0, $legacyTagihan->nominal_pokok_display);
```
- Arti: Menyimulasikan bentuk data produksi lama di mana pembayaran lunas 3 bulan mencatat `nominal_pokok` hanya 1 bulan (`712500`) sedangkan `nominal_total` adalah 3 bulan (`2137500`), lalu memastikan `nominal_deposit` tetap `0` (bukan `1425000`) dan `nominal_pokok_display` menampilkan `2137500.0`.
- Fungsi: Menguji logika pengecualian berbasis `keterangan` (`Full Payment`) agar selisih 2 bulan sisa tidak salah dianggap sebagai uang deposit.
- Kegunaan: Melindungi nota lama penyewa yang sudah lunas 3 bulan di database produksi dari laporan deposit fiktif.
- Manfaat & Dampak: Regression test yang sangat bernilai karena mengunci bug historis nyata di data produksi; tanpa ini, refactor `nominal_deposit` bisa menghidupkan kembali bug lama.

#### Baris 48-58: Data baru full payment multi-bulan
```php
        // New data shape: nominal_pokok equals total_harga
        $newTagihan = new Tagihan([
            'nominal_pokok' => 2137500,
            'nominal_denda' => 0,
            'nominal_total' => 2137500,
            'keterangan' => 'Tagihan sewa 3 bulan lunas via Reservasi Online (Full Payment).',
        ]);

        $this->assertEquals(0, $newTagihan->nominal_deposit);
        $this->assertEquals(2137500.0, $newTagihan->nominal_pokok_display);
    }
```
- Arti: Memverifikasi format data baru di mana `nominal_pokok` sudah sama dengan `nominal_total` (`2137500`), menghasilkan `nominal_deposit = 0` dan `nominal_pokok_display = 2137500.0`.
- Fungsi: Memastikan aturan perbaikan data legacy tidak merusak perhitungan untuk data baru.
- Kegunaan: Menjaga konsistensi tampilan nota baik untuk transaksi lama maupun transaksi baru.
- Manfaat & Dampak: Memastikan kedua format data bermuara pada keluaran tampilan yang identik.

#### Baris 60-71: Pengujian accessor `status_badge_class`
```php
    public function test_status_badge_class_accessor_returns_correct_css_class()
    {
        $tagihanLunas = new Tagihan(['status' => 'lunas']);
        $tagihanPending = new Tagihan(['status' => 'pending']);
        $tagihanTerlambat = new Tagihan(['status' => 'terlambat']);
        $tagihanGagal = new Tagihan(['status' => 'gagal']);

        $this->assertEquals('admin-badge-success', $tagihanLunas->status_badge_class);
        $this->assertEquals('admin-badge-warning', $tagihanPending->status_badge_class);
        $this->assertEquals('admin-badge-danger', $tagihanTerlambat->status_badge_class);
        $this->assertEquals('admin-badge-danger', $tagihanGagal->status_badge_class);
    }
```
- Arti: Memastikan `lunas` dipetakan ke `admin-badge-success`, `pending` ke `admin-badge-warning`, serta `terlambat` dan `gagal` sama-sama ke `admin-badge-danger`.
- Fungsi: Menguji pemetaan status ke class CSS badge pada `Tagihan`.
- Kegunaan: Memberi penanda warna konsisten di tabel daftar tagihan admin dan penyewa.
- Manfaat & Dampak: Status `kadaluarsa` dan status tak dikenal belum ikut dicek pada method ini.

#### Baris 73-87: Format pesan konfirmasi WhatsApp `wa_confirmation_message`
```php
    public function test_wa_confirmation_message_accessor_formats_correctly()
    {
        $tagihan = new Tagihan([
            'order_id' => 'INV-2026-001',
            'periode_bulan' => 7,
            'periode_tahun' => 2026,
            'nominal_total' => 1500000,
        ]);

        $message = $tagihan->wa_confirmation_message;

        $this->assertStringContainsString('INV-2026-001', $message);
        $this->assertStringContainsString('07/2026', $message);
        $this->assertStringContainsString('Rp 1.500.000', $message);
    }
```
- Arti: Mengecek bahwa `wa_confirmation_message` menyertakan nomor invoice `INV-2026-001`, periode bulan ber-zero-padding `07/2026` (dari angka `7`), dan nominal berformat Rupiah `Rp 1.500.000`.
- Fungsi: Menguji `str_pad(..., 2, '0', STR_PAD_LEFT)` atau `sprintf('%02d/%d', ...)` serta `number_format(..., 0, ',', '.')` di dalam accessor.
- Kegunaan: Dipakai sebagai teks pra-isi tombol WhatsApp ketika penyewa mengonfirmasi pembayaran ke admin.
- Manfaat & Dampak: Hanya memeriksa tiga fragmen inti sehingga kalimat sapaan di sekitarnya bisa diubah bebas tanpa merusak test.

#### Baris 89-98: Pengujian `computed_status` saat `pending` melewati jatuh tempo
```php
    public function test_computed_status_returns_terlambat_when_past_due_date()
    {
        $tagihan = new Tagihan([
            'status' => 'pending',
            'tanggal_jatuh_tempo' => now()->subDays(2),
        ]);

        $this->assertEquals('terlambat', $tagihan->computed_status);
        $this->assertEquals('admin-badge-danger', $tagihan->status_badge_class);
    }
```
- Arti: Membuat tagihan yang status mentahnya masih `'pending'` tetapi jatuh tempo 2 hari lalu, lalu memastikan `computed_status` berubah menjadi `'terlambat'` dan `status_badge_class` ikut menjadi `'admin-badge-danger'`.
- Fungsi: Membuktikan bahwa `status_badge_class` membaca `computed_status` (bukan langsung `$this->status`), sehingga UI langsung menandai tagihan menunggak walau cron job penanda terlambat belum berjalan.
- Kegunaan: Mencegah tagihan lewat jatuh tempo tampil hijau/kuning seolah masih aman sebelum scheduler harian mengeksekusi update status.
- Manfaat & Dampak: Catatan: skenario `status = 'lunas'` yang jatuh temponya sudah lewat (harus tetap `'lunas'`, bukan `'terlambat'`) belum diuji di sini.

#### Baris 100-112: Aturan izin konfirmasi manual `canBeConfirmedManually()`
```php
    public function test_can_be_confirmed_manually_returns_true_only_for_pending_or_terlambat()
    {
        $pendingTagihan = new Tagihan(['status' => 'pending']);
        $terlambatTagihan = new Tagihan(['status' => 'terlambat']);
        $lunasTagihan = new Tagihan(['status' => 'lunas']);
        $kadaluarsaTagihan = new Tagihan(['status' => 'kadaluarsa']);

        $this->assertTrue($pendingTagihan->canBeConfirmedManually());
        $this->assertTrue($terlambatTagihan->canBeConfirmedManually());
        $this->assertFalse($lunasTagihan->canBeConfirmedManually());
        $this->assertFalse($kadaluarsaTagihan->canBeConfirmedManually());
    }
}
```
- Arti: Memastikan `canBeConfirmedManually()` hanya mengembalikan `true` untuk status `pending` dan `terlambat`, dan `false` untuk `lunas` maupun `kadaluarsa`.
- Fungsi: Menguji guard domain sebelum admin boleh menekan tombol "Konfirmasi Lunas Manual" pada tagihan.
- Kegunaan: Mencegah konfirmasi ganda pada tagihan yang sudah lunas atau menghidupkan kembali tagihan kadaluarsa.
- Manfaat & Dampak: Status `'gagal'` belum ikut dimasukkan ke empat contoh di method ini; bila `'gagal'` tidak boleh dikonfirmasi manual, sebaiknya dicek juga di masa depan.

**Catatan Baris Kritis**
- Baris 11: `RefreshDatabase` tidak dibutuhkan karena seluruh method hanya menguji objek `new Tagihan(...)` di memori.
- Baris 35-58: Pengecualian `Full Payment` sangat sensitif terhadap kalimat di kolom `keterangan` (`(Full Payment)`). Jika string di `keterangan` berubah di service pembuat tagihan tanpa memperbarui deteksi di model `Tagihan`, `nominal_deposit` berisiko kembali menampilkan angka keliru.
- Baris 89-98: Sebaiknya ditambahkan uji bahwa tagihan `'lunas'` dengan tanggal jatuh tempo lampau tetap mengembalikan `computed_status === 'lunas'`.

## `tests/Unit/UserTest.php` (202 baris)

**Konteks File**
File ini menguji lima fitur utama pada model `App\Models\User`: pengecekan status penghuni aktif (`isActiveTenant()`), accessor inisial nama (`initials`), deteksi reservasi berjalan (`hasBookingInProgress()`), penentuan nama route dashboard berdasarkan role/status (`getDashboardRouteName()`), serta alias accessor/mutator `name` ke kolom `nama`. Lima test pertama menyimpan data nyata ke SQLite lewat `RefreshDatabase` (dan memanfaatkan hook `User::creating()` di `tests/TestCase.php`), sedangkan test terakhir berjalan di memori.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, import empat model, dan `RefreshDatabase`
```php
<?php

namespace Tests\Unit;

use Tests\TestCase;
use App\Models\User;
use App\Models\Penyewa;
use App\Models\Reservasi;
use App\Models\Kamar;
use Illuminate\Foundation\Testing\RefreshDatabase;

class UserTest extends TestCase
{
    use RefreshDatabase;
```
- Arti: Mendeklarasikan `UserTest`, mengimpor `User`, `Penyewa`, `Reservasi`, dan `Kamar`, serta memasang `RefreshDatabase`.
- Fungsi: Memigrasi dan mengisolasi database SQLite `:memory:` untuk setiap test relasi `User`.
- Kegunaan: Menguji method `User` yang menjalankan query terhadap tabel `penyewa` dan `reservasi`.
- Manfaat & Dampak: Memastikan email dan data `nik` pada tabel `penyewa` tidak saling bentrok antar-method test.

#### Baris 16-26: Helper `createKamar()` untuk kebutuhan foreign key
```php
    private function createKamar()
    {
        return Kamar::create([
            'nomor_kamar' => 'K-' . rand(100, 999),
            'lantai' => 1,
            'tipe' => 'deluxe',
            'luas_m2' => 12.5,
            'harga_bulan' => 1000000,
            'status' => 'tersedia',
        ]);
    }
```
- Arti: Helper privat yang membuat satu record `Kamar` dummy dengan `nomor_kamar` acak berpola `'K-XXX'` (100 sampai 999).
- Fungsi: Menghindari duplikasi array `Kamar::create([...])` di empat method test yang membutuhkan `kamar_id` sebagai foreign key `Penyewa` atau `Reservasi`.
- Kegunaan: Menyediakan kamar valid secara cepat setiap kali test perlu membuat record `Penyewa` atau `Reservasi`.
- Manfaat & Dampak: Karena hanya dipakai sekali per test method, `rand(100, 999)` hampir tidak pernah bentrok; tetapi jika suatu test memanggilnya berkali-kali dalam satu method, ada peluang kecil tabrakan constraint unik `nomor_kamar`.

#### Baris 28-51: `isActiveTenant()` mengembalikan `true` saat `penyewa` berstatus `aktif`
```php
    public function test_isActiveTenant_returns_true_when_penyewa_is_aktif()
    {
        $user = User::create([
            'nama' => 'Tenant Active',
            'email' => 'active@example.com',
            'password' => bcrypt('password'),
            'role' => User::ROLE_PENYEWA,
        ]);

        $kamar = $this->createKamar();

        Penyewa::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'status' => 'aktif',
            'no_kamar' => '101',
            'nik' => '1234567890123456',
            'tanggal_masuk' => now()->toDateString(),
            'no_wali' => '08123456789',
            'nama_wali' => 'Wali Active',
        ]);

        $this->assertTrue($user->isActiveTenant());
    }
```
- Arti: Membuat `User` ber-role penyewa yang memiliki record `Penyewa` berstatus `'aktif'`, lalu mengecek bahwa `$user->isActiveTenant()` bernilai `true`.
- Fungsi: Memverifikasi relasi `user -> penyewa` dan pemeriksaan kolom `status === 'aktif'`. Perhatikan `User::create()` tidak perlu mengisi `no_hp`, `nik`, `nama_wali`, atau `no_wali` karena semuanya otomatis diisi oleh hook `User::creating()` di `tests/TestCase.php`.
- Kegunaan: Menentukan apakah pengguna berhak masuk ke dashboard penghuni aktif (fitur tagihan bulanan dan keluhan).
- Manfaat & Dampak: Jika relasi `penyewa()` di model `User` salah foreign key atau pengecekan status berubah dari `'aktif'` ke `'active'`, test ini langsung gagal.

#### Baris 53-74: `isActiveTenant()` - penyiapan penyewa berstatus `nonaktif`
```php
    public function test_isActiveTenant_returns_false_when_penyewa_is_not_aktif_or_null()
    {
        $userWithPendingTenant = User::create([
            'nama' => 'Tenant Pending',
            'email' => 'pending@example.com',
            'password' => bcrypt('password'),
            'role' => User::ROLE_PENYEWA,
        ]);

        $kamar = $this->createKamar();

        Penyewa::create([
            'user_id' => $userWithPendingTenant->id,
            'kamar_id' => $kamar->id,
            'status' => 'nonaktif',
            'no_kamar' => '102',
            'nik' => '1234567890123457',
            'tanggal_masuk' => now()->toDateString(),
            'no_wali' => '08123456789',
            'nama_wali' => 'Wali Pending',
        ]);
```
- Arti: Membuat user penyewa yang memiliki record `Penyewa` berstatus `'nonaktif'` (meski variabelnya dinamai `$userWithPendingTenant`).
- Fungsi: Menyiapkan kasus uji penghuni lama yang sudah keluar atau belum diaktifkan.
- Kegunaan: Memastikan sistem tidak cukup hanya mengecek `$user->penyewa !== null`, melainkan juga mengecek `status === 'aktif'`.
- Manfaat & Dampak: Mencegah mantan penghuni tetap mendapat akses menu dashboard penghuni aktif.

#### Baris 75-84: `isActiveTenant()` - user tanpa record `penyewa` dan assertion
```php
        $userWithNoTenant = User::create([
            'nama' => 'User No Tenant',
            'email' => 'notenant@example.com',
            'password' => bcrypt('password'),
            'role' => User::ROLE_PENYEWA,
        ]);

        $this->assertFalse($userWithPendingTenant->isActiveTenant());
        $this->assertFalse($userWithNoTenant->isActiveTenant());
    }
```
- Arti: Membuat user penyewa tanpa record `Penyewa` sama sekali, lalu memastikan kedua user (`nonaktif` dan tanpa `penyewa`) menghasilkan `false` saat memanggil `isActiveTenant()`.
- Fungsi: Memverifikasi null-safety pada akses `$this->penyewa?->status === 'aktif'`.
- Kegunaan: Menjaga pendaftar akun baru (calon penyewa yang baru mendaftar atau sedang proses booking) tidak masuk ke dashboard penghuni aktif.
- Manfaat & Dampak: Menangkap potensi error `Attempt to read property "status" on null` jika operator null-safe terhapus.

#### Baris 86-110: Penyiapan empat variasi nama untuk accessor `initials`
```php
    public function test_initials_accessor_extracts_correct_initials()
    {
        $userSingle = User::create([
            'nama' => 'Gajahmada',
            'email' => 'gajah@example.com',
            'password' => bcrypt('password'),
        ]);

        $userMultiple = User::create([
            'nama' => 'Muhammad Hatta',
            'email' => 'hatta@example.com',
            'password' => bcrypt('password'),
        ]);

        $userTrimmed = User::create([
            'nama' => '   Ki Hajar  ',
            'email' => 'hajar@example.com',
            'password' => bcrypt('password'),
        ]);

        $userEmpty = User::create([
            'nama' => '',
            'email' => 'empty@example.com',
            'password' => bcrypt('password'),
        ]);
```
- Arti: Membuat empat record `User` dengan variasi `nama`: satu kata (`'Gajahmada'`), dua kata (`'Muhammad Hatta'`), berspasi di ujung (`'   Ki Hajar  '`), dan string kosong (`''`).
- Fungsi: Menyimpan keempat user ke SQLite untuk menguji accessor avatar inisial.
- Kegunaan: Menguji perilaku `User::initials` pada berbagai pola input nama di dunia nyata.
- Manfaat & Dampak: Nama tiga kata atau lebih (misalnya `'Budi Santoso Wijaya'` untuk mengecek apakah diambil 2 huruf pertama `'BS'` atau pertama-terakhir `'BW'`) belum ikut diuji.

#### Baris 112-116: Verifikasi output `initials`
```php
        $this->assertEquals('G', $userSingle->initials);
        $this->assertEquals('MH', $userMultiple->initials);
        $this->assertEquals('KH', $userTrimmed->initials);
        $this->assertEquals('U', $userEmpty->initials);
    }
```
- Arti: Memastikan inisial yang keluar adalah `'G'`, `'MH'`, `'KH'`, dan fallback `'U'` (untuk User) ketika `nama` kosong.
- Fungsi: Menguji ekstraksi huruf awal kapital, pemangkasan spasi tepi (`trim`), dan nilai cadangan saat string kosong.
- Kegunaan: Mengisi avatar bulat inisial di navbar dan tabel pengguna ketika user belum punya foto profil.
- Manfaat & Dampak: Mencegah lingkaran avatar tampil kosong atau menghasilkan peringatan `Undefined array key 0` saat `nama` kosong.

#### Baris 118-142: Pengujian `hasBookingInProgress()`
```php
    public function test_hasBookingInProgress_detects_pending_reservations()
    {
        $user = User::create([
            'nama' => 'Penyewa Pending',
            'email' => 'pending-res@example.com',
            'password' => bcrypt('password'),
            'role' => User::ROLE_PENYEWA,
        ]);

        $kamar = $this->createKamar();

        $this->assertFalse($user->hasBookingInProgress());

        Reservasi::create([
            'user_id' => $user->id,
            'kamar_id' => $kamar->id,
            'status' => 'pending',
            'tanggal_mulai' => now()->toDateString(),
            'tanggal_selesai' => now()->addMonth()->toDateString(),
            'durasi' => 1,
            'total_harga' => 500000,
        ]);

        $this->assertTrue($user->hasBookingInProgress());
    }
```
- Arti: Mengecek bahwa user tanpa reservasi mengembalikan `false`, lalu setelah dibuatkan satu `Reservasi` berstatus `'pending'`, `hasBookingInProgress()` mengembalikan `true`.
- Fungsi: Memverifikasi query `exists()` pada relasi `reservasi()` untuk status `'pending'`. Karena assertion kedua langsung sukses tanpa memanggil `$user->refresh()`, `hasBookingInProgress()` terbukti menjalankan query relasi (bukan mengandalkan cache properti `$user->reservasi` yang sudah telanjur dimuat kosong).
- Kegunaan: Dipakai middleware atau view untuk mengarahkan calon penyewa yang masih punya reservasi menggantung agar menyelesaikan pembayaran daripada membuat booking ganda.
- Manfaat & Dampak: Status reservasi lain seperti `'batal'`, `'lunas'`, atau `'kadaluarsa'` belum ikut dicek untuk memastikan ketiganya mengembalikan `false`.

#### Baris 144-170: `getDashboardRouteName()` - penyiapan admin dan penyewa aktif
```php
    public function test_dashboard_route_accessor_returns_correct_dashboard()
    {
        $admin = User::create([
            'nama' => 'Admin User',
            'email' => 'admin@example.com',
            'password' => bcrypt('password'),
            'role' => User::ROLE_ADMIN,
        ]);

        $kamar = $this->createKamar();

        $activeTenantUser = User::create([
            'nama' => 'Active Tenant',
            'email' => 'active-tenant@example.com',
            'password' => bcrypt('password'),
            'role' => User::ROLE_PENYEWA,
        ]);
        Penyewa::create([
            'user_id' => $activeTenantUser->id,
            'kamar_id' => $kamar->id,
            'status' => 'aktif',
            'no_kamar' => '106',
            'nik' => '1234567890123458',
            'tanggal_masuk' => now()->toDateString(),
            'no_wali' => '08123456789',
            'nama_wali' => 'Wali Active',
        ]);
```
- Arti: Membuat akun admin (`User::ROLE_ADMIN`) dan akun penyewa aktif (`Penyewa` berstatus `'aktif'`).
- Fungsi: Menyiapkan dua dari tiga peran tujuan redirect dashboard pasca-login.
- Kegunaan: Menguji method `getDashboardRouteName()` yang dipakai controller auth setelah login atau registrasi.
- Manfaat & Dampak: Memastikan jalur redirect admin dan penghuni aktif tetap terpisah.

#### Baris 172-192: `getDashboardRouteName()` - penyewa nonaktif dan assertion tiga route
```php
        $pendingTenantUser = User::create([
            'nama' => 'Pending Tenant',
            'email' => 'pending-tenant@example.com',
            'password' => bcrypt('password'),
            'role' => User::ROLE_PENYEWA,
        ]);
        Penyewa::create([
            'user_id' => $pendingTenantUser->id,
            'kamar_id' => $kamar->id,
            'status' => 'nonaktif', // status isn't 'aktif'
            'no_kamar' => '107',
            'nik' => '1234567890123459',
            'tanggal_masuk' => now()->toDateString(),
            'no_wali' => '08123456789',
            'nama_wali' => 'Wali Pending',
        ]);

        $this->assertEquals('admin.dashboard', $admin->getDashboardRouteName());
        $this->assertEquals('penyewa.dashboard', $activeTenantUser->getDashboardRouteName());
        $this->assertEquals('penyewa.reservasi.dashboard', $pendingTenantUser->getDashboardRouteName());
    }
```
- Arti: Membuat akun penyewa berstatus `'nonaktif'`, lalu mengecek bahwa `getDashboardRouteName()` mengembalikan `'admin.dashboard'` untuk admin, `'penyewa.dashboard'` untuk penyewa aktif, dan `'penyewa.reservasi.dashboard'` untuk penyewa nonaktif.
- Fungsi: Menguji ketiga cabang routing tujuan login pada model `User`.
- Kegunaan: Mengarahkan tiap tipe akun ke beranda yang sesuai tanpa menaruh blok `if/else` berulang di `AuthenticatedSessionController` dan `GoogleAuthController`.
- Manfaat & Dampak: Jika nama route di `routes/web.php` diganti, test ini hanya mengecek string nama route (bukan `Route::has(...)`), sehingga perubahan nama route perlu disinkronkan di model dan test.

#### Baris 194-202: Pengujian alias atribut `name` terhadap kolom `nama`
```php
    public function test_name_attribute_accessor_and_mutator_alias_nama()
    {
        $user = new User();
        $user->name = 'Budi Santoso';

        $this->assertEquals('Budi Santoso', $user->nama);
        $this->assertEquals('Budi Santoso', $user->name);
    }
}
```
- Arti: Menetapkan `$user->name = 'Budi Santoso'` pada objek `User` baru lalu memastikan `$user->nama` dan `$user->name` keduanya mengembalikan `'Budi Santoso'`.
- Fungsi: Menguji mutator (mengalihkan penulisan `name` ke atribut `nama`) sekaligus accessor (membaca `name` dari `nama`).
- Kegunaan: Menjaga kompatibilitas dengan paket atau konvensi bawaan Laravel/Breeze (seperti reset password, notifikasi, atau view auth) yang mengharapkan kolom `name` sementara skema tabel `users` proyek memakai `nama`.
- Manfaat & Dampak: Tanpa alias ini, kode bawaan Laravel yang mengakses `auth()->user()->name` akan mengembalikan `null` atau gagal saat menyimpan kolom `name` yang tidak ada di database.

**Catatan Baris Kritis**
- Baris 19: `'K-' . rand(100, 999)` berpotensi memicu collision unik jika suatu saat satu method memanggil `createKamar()` berkali-kali.
- Baris 30-35, 55-60, 120-125, 146-151: Pembuatan `User` bergantung secara implisit pada listener `User::creating()` di `tests/TestCase.php` untuk mengisi `no_hp`, `nik`, `nama_wali`, dan `no_wali`.
- Baris 131-141: `test_hasBookingInProgress_detects_pending_reservations()` hanya memeriksa status `'pending'`; belum ada jaminan bahwa status `'batal'` atau `'lunas'` mengembalikan `false`.
