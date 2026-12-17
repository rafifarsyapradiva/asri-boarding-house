[Kembali ke indeks master app/](../kode-app.md)

# Bedah kode `app/` klaster 01: fondasi dan aturan

Klaster ini mengumpulkan 12 file penyangga yang bekerja di balik layar proyek `asri-boarding-house`: satu service provider utama, dua utilitas normalisasi teks dan angka, dua trait pembantu session serta input uang, tiga custom validation rule, dan empat policy otorisasi model. Hampir semua controller, form request, dan service di folder `app/` bergantung pada komponen-komponen di sini agar aturan bisnis, sanitasi data, dan hak akses tetap konsisten.

## `app/Providers/AppServiceProvider.php` (130 baris)

**Konteks File**
File ini menjadi satu-satunya service provider aplikasi yang didaftarkan di `bootstrap/providers.php`, sehingga Laravel selalu menjalankan `register()` dan `boot()` di sini pada setiap siklus request maupun command artisan. Di dalamnya, aplikasi mengikat kontrak `PdfGeneratorInterface` ke implementasi `DompdfGenerator`, memasang lima model observer, mengatur rate limiter `guest_chat_limiter` yang dipakai middleware throttle di `routes/api.php`, serta mendaftarkan `LayoutSettingComposer` supaya variabel pengaturan kos tersedia di seluruh layout Blade.

### Bedah Per Baris / Blok Kode

#### Baris 1-29: Namespace dan daftar import dependensi
```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Facades\View;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;

// Models
use App\Models\Penyewa;
use App\Models\Fasilitas;
use App\Models\Kamar;
use App\Models\Pengeluaran;
use App\Models\Setting;

// Observers
use App\Observers\PenyewaObserver;
use App\Observers\FasilitasObserver;
use App\Observers\KamarObserver;
use App\Observers\PengeluaranObserver;
use App\Observers\SettingObserver;

// Services & Composers
use App\Services\PdfGeneratorInterface;
use App\Services\DompdfGenerator;
use App\Http\View\Composers\LayoutSettingComposer;
```
- Arti: Mendeklarasikan file berada di namespace `App\Providers` lalu mengimpor seluruh facade Laravel, lima model, lima observer, interface beserta implementasi generator PDF, dan view composer layout.
- Fungsi: Memberi tahu autoloader Composer kelas mana saja yang direferensikan dengan nama pendek di dalam `AppServiceProvider`, sekaligus mengelompokkan import berdasarkan perannya lewat komentar `// Models`, `// Observers`, dan `// Services & Composers`.
- Kegunaan: Mempersiapkan seluruh simbol kelas yang dibutuhkan saat proses registrasi container, pemasangan observer, pembuatan rate limiter, dan injeksi data layout di aplikasi kos.
- Manfaat & Dampak: Pengelompokan import membuat dependensi bootstrap aplikasi cepat terbaca saat review kode. Jika salah satu `use` dihapus sementara pemanggilannya di bawah masih ada, PHP langsung melempar `Class not found` dan seluruh aplikasi gagal booting.

#### Baris 30-41: Deklarasi kelas dan konstanta rate limiter
```php
class AppServiceProvider extends ServiceProvider
{
    /**
     * Nama Kunci Rate Limiter untuk Chat Tamu
     */
    public const GUEST_CHAT_LIMITER = 'guest_chat_limiter';

    /**
     * Konstanta Default Rate Limit (Jika tidak didefinisikan di config)
     */
    public const DEFAULT_GUEST_CHAT_LIMIT = 30;
```
- Arti: Membuka kelas `AppServiceProvider` yang mewarisi `Illuminate\Support\ServiceProvider` dan mendefinisikan dua konstanta publik: nama kunci rate limiter `'guest_chat_limiter'` serta batas bawaan `30` request per menit.
- Fungsi: Menyimpan nilai string nama limiter dan angka fallback sebagai konstanta kelas agar bisa dipakai ulang secara statis tanpa menulis literal berulang kali.
- Kegunaan: Dipakai di internal method `registerRateLimiters()`, sekaligus direferensikan langsung oleh unit test dan feature test (`tests/Unit/AppServiceProviderTest.php` dan `tests/Feature/Providers/AppServiceProviderTest.php`) serta cocok dengan middleware `throttle:guest_chat_limiter` di `routes/api.php`.
- Manfaat & Dampak: Menghindari typo nama limiter antara kode produksi dan pengujian. Kalau nilai `GUEST_CHAT_LIMITER` diubah tanpa ikut memperbarui `routes/api.php`, endpoint chat tamu `/messages` dan `/send` akan melempar error karena limiter tidak ditemukan.

#### Baris 42-52: Method `register()` untuk binding singleton PDF generator
```php
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // Dependency Inversion: Bind Interface ke Concrete Implementation
        $this->app->singleton(
            PdfGeneratorInterface::class,
            DompdfGenerator::class
        );
    }
```
- Arti: Mengisi tahap `register()` pada siklus hidup Laravel dengan mengikat `PdfGeneratorInterface` ke kelas konkret `DompdfGenerator` menggunakan mode `singleton`.
- Fungsi: Setiap kali service container Laravel perlu menyelesaikan `PdfGeneratorInterface` (misalnya melalui constructor injection), container akan membuat satu instance `DompdfGenerator` sekali saja per request lalu memakai ulang instance tersebut.
- Kegunaan: Dipakai oleh `Admin\LaporanController` dan `Admin\PenyewaController` yang sama-sama menyuntikkan `PdfGeneratorInterface` untuk mencetak laporan keuangan dan dokumen penyewa.
- Manfaat & Dampak: Controller tetap bergantung pada abstraksi, jadi ketika tim ingin mengganti library PDF dari Dompdf ke Snappy atau Browsershot, cukup ubah satu baris binding di sini tanpa mengedit controller. Jika binding ini dihapus, Laravel akan gagal melakukan dependency injection dengan `BindingResolutionException` karena interface tidak bisa diinstansiasi langsung.

#### Baris 54-64: Method `boot()` sebagai koordinator inisialisasi
```php
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        // Modularisasi Booting demi mematuhi Single Responsibility Principle
        // Note: Policies dan Event Listeners ditangani oleh Laravel 11 Auto-Discovery
        $this->registerObservers();
        $this->registerRateLimiters();
        $this->registerViewComposers();
    }
```
- Arti: Menjalankan tiga method privat secara berurutan setelah seluruh service provider selesai melewati fase `register()`.
- Fungsi: Memicu pendaftaran observer Eloquent, pendaftaran custom rate limiter, dan pendaftaran view composer. Komentar di baris 60 juga memberi catatan bahwa policy serta event listener tidak didaftarkan manual di sini karena sudah memakai fitur auto-discovery bawaan Laravel modern.
- Kegunaan: Menjadi titik masuk tunggal untuk seluruh konfigurasi runtime `asri-boarding-house` saat booting.
- Manfaat & Dampak: Memecah logika `boot()` ke tiga method kecil membuat alur booting mudah ditelusuri dan dirawat. Jika salah satu pemanggilan di baris 61 sampai 63 dihapus, subsistem terkait (cache invalidation observer, proteksi spam chat tamu, atau tampilan nama/logo kos di layout) akan langsung berhenti bekerja.

#### Baris 66-76: Method `registerObservers()` untuk memasang lima model observer
```php
    /**
     * Mendaftarkan Model Observers
     */
    private function registerObservers(): void
    {
        Penyewa::observe(PenyewaObserver::class);
        Fasilitas::observe(FasilitasObserver::class);
        Kamar::observe(KamarObserver::class);
        Pengeluaran::observe(PengeluaranObserver::class);
        Setting::observe(SettingObserver::class);
    }
```
- Arti: Mengaitkan lima model Eloquent (`Penyewa`, `Fasilitas`, `Kamar`, `Pengeluaran`, dan `Setting`) ke masing-masing kelas observer pasangannya.
- Fungsi: Mendaftarkan listener ke event lifecycle Eloquent (`created`, `updated`, `deleted`, dan sejenisnya) pada kelima model tersebut agar method observer terpanggil otomatis saat data berubah lewat Eloquent.
- Kegunaan: Menjaga sinkronisasi status kamar, pembersihan cache landing page, dan pencatatan efek samping operasional kos ketika admin menambah atau mengubah penyewa, fasilitas, kamar, pengeluaran, maupun pengaturan situs.
- Manfaat & Dampak: Logika efek samping terpisah rapi dari controller dan model utama. Apabila baris registrasi observer tertentu dihapus, misalnya `Setting::observe(...)` atau `Kamar::observe(...)`, perubahan data tetap masuk ke database tetapi cache lama atau sinkronisasi status otomatis tidak ikut terbarui.

#### Baris 78-90: Registrasi rate limiter chat tamu dan pengecualian admin
```php
    /**
     * Mendaftarkan Custom Rate Limiters
     */
    private function registerRateLimiters(): void
    {
        RateLimiter::for(self::GUEST_CHAT_LIMITER, function (Request $request) {
            
            // Clean Logic & Cognitive Complexity reduction: Menggunakan null-safe operator
            $user = $request->user();
            if ($user?->isAdmin()) {
                return Limit::none();
            }
```
- Arti: Mendaftarkan aturan rate limit bernama `guest_chat_limiter` menggunakan closure yang menerima objek `Request`, lalu langsung membebaskan batas jika pengirim request adalah admin yang sedang login.
- Fungsi: Facade `RateLimiter::for()` menyimpan closure evaluasi ke registry rate limiter Laravel. Di dalamnya, `$request->user()` mengambil pengguna terautentikasi saat ini (atau `null` bagi tamu), lalu operator null-safe `?->` memanggil `isAdmin()` tanpa risiko error pada `null`. Jika hasilnya true, `Limit::none()` mengembalikan aturan tanpa batasan.
- Kegunaan: Melindungi endpoint API chat tamu (`GET /messages` dan `POST /send` di `routes/api.php`) sambil memastikan admin yang membalas banyak tamu berturut-turut tidak ikut terkena HTTP 429 Too Many Requests.
- Manfaat & Dampak: Operator `?->` memangkas pengecekan bertingkat `$user && $user->isAdmin()`. Kalau blok `if ($user?->isAdmin())` dihapus, admin yang sedang memantau atau membalas percakapan tamu dari satu IP kantor akan cepat terblokir oleh limit tamu.

#### Baris 91-108: Ekstraksi token chat tamu, hashing SHA-256, dan limit per menit
```php
            // Ambil token dari cookie, header, atau input parameter dengan null-coalescing
            $token = $request->cookie('guest_chat_token') 
                ?? $request->header('X-Guest-Chat-Token') 
                ?? $request->input('session_token');

            // Clean Logic: Validasi tipe data token (mencegah manipulasi input bertipe array / empty string)
            // Hashing token menggunakan SHA-256 untuk keamanan data di cache/database
            $rateKey = (is_string($token) && trim($token) !== '') 
                ? hash('sha256', $token) 
                : ($request->ip() ?? '127.0.0.1');

            // Bersifat testable: mengambil limit dari config, fallback ke konstanta kelas
            $limitAmount = config('services.chat.guest_limit', self::DEFAULT_GUEST_CHAT_LIMIT);

            // Batasi request per menit per token/IP sesuai konfigurasi
            return Limit::perMinute($limitAmount)->by($rateKey);
        });
    }
```
- Arti: Mencari token sesi chat tamu secara berurutan dari cookie, header kustom, atau parameter input; memvalidasi tokennya lalu meng-hash dengan SHA-256 (atau jatuh ke alamat IP); kemudian mengembalikan batas request per menit sesuai konfigurasi.
- Fungsi: Operator `??` memilih sumber token non-null pertama. Baris 98 memastikan `$token` benar-benar string dan bukan spasi kosong sebelum diubah menjadi hash SHA-256 sebagai bucket key rate limiter; kalau tidak valid, key jatuh ke `$request->ip()` dengan cadangan `'127.0.0.1'`. Nilai kuota diambil dari `config('services.chat.guest_limit')` (yang bersumber dari env `CHAT_GUEST_LIMIT` di `config/services.php`, default 30), lalu dibungkus `Limit::perMinute($limitAmount)->by($rateKey)`.
- Kegunaan: Membatasi potensi spam dan polling agresif pada fitur live chat calon penyewa di landing page tanpa saling mengganggu tamu lain yang berbagi jaringan Wi-Fi sama selama masing-masing membawa token sesi unik.
- Manfaat & Dampak: Pengecekan `is_string($token) && trim($token) !== ''` menutup dua celah sekaligus: error `TypeError` jika attacker mengirim `?session_token[]=1` (bertipe array), serta tabrakan bucket global jika token kosong. Sementara `hash('sha256', $token)` mencegah token mentah tamu tersimpan polos di backend cache atau tabel cache database. Jika pembacaan config dihapus dan angka di-hardcode, pengujian batas kuota dan penyesuaian trafik lewat `.env` menjadi kaku.

#### Baris 110-130: Method `registerViewComposers()` untuk menyuntikkan setting layout
```php
    /**
     * Mendaftarkan View Composers untuk menyuntikkan data settings ke layout views.
     */
    private function registerViewComposers(): void
    {
        View::composer(
            [
                'layouts.landing',
                'layouts.navigation-landing',
                'layouts.guest',
                'layouts.navigation',
                'layouts.app',
                'layouts.admin-sidebar',
                'landing.*',
                'penyewa.*',
                'auth.*',
            ],
            LayoutSettingComposer::class
        );
    }
}
```
- Arti: Memasang `LayoutSettingComposer` pada sembilan target view (enam file layout spesifik dan tiga pola wildcard folder view).
- Fungsi: Setiap kali Laravel me-render salah satu view yang cocok dengan daftar array tersebut, container akan menjalankan `LayoutSettingComposer::compose()` untuk menempelkan data pengaturan kos (seperti nama properti, nomor WhatsApp, alamat, atau logo) ke variabel view secara otomatis.
- Kegunaan: Membuat halaman landing, autentikasi, portal penyewa, dan layout admin selalu punya akses ke data `Setting` tanpa setiap method controller harus mengoper query pengaturan secara manual.
- Manfaat & Dampak: Menghilangkan duplikasi kode pengambilan setting di puluhan controller dan tetap membatasi cakupan view agar composer tidak dipanggil sia-sia di partial kecil atau template email/PDF. Kalau salah satu pola seperti `layouts.landing` atau `penyewa.*` terhapus, halaman terkait akan gagal render dengan `Undefined variable` atau menampilkan metadata kos kosong.

**Catatan Baris Kritis**
- Baris 87-89: Bypass rate limit untuk admin bergantung pada `$user?->isAdmin()`. Perubahan pada definisi role atau method `isAdmin()` langsung berdampak pada siapa saja yang mendapat akses tanpa batas di API chat tamu.
- Baris 98-100: Validasi tipe `is_string($token)` dan hashing `hash('sha256', $token)` menjadi benteng terhadap input bertipe array serta kebocoran token sesi tamu di storage cache. Jangan langsung memakai `$token` mentah sebagai key `by(...)`.
- Baris 103: Nilai `config('services.chat.guest_limit', self::DEFAULT_GUEST_CHAT_LIMIT)` menentukan toleransi spam chat; nilai 0 atau angka negatif di `.env` bisa mematikan seluruh fitur chat tamu.

## `app/Helpers/PhoneNumberHelper.php` (71 baris)

**Konteks File**
Helper statis ini mengurus normalisasi dan variasi format nomor telepon Indonesia. Ada dua service utama yang langsung memanggilnya: `App\Services\FonnteService` memakai `formatInternational()` sebelum menembak API WhatsApp Fonnte, sedangkan `App\Services\PenyewaAuthService` memakai `getPhoneVariations()` saat mencari akun penyewa berdasarkan nomor HP agar format `08...` dan `628...` tetap ketemu saat login atau pencocokan data.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, deklarasi kelas, dan guard input kosong pada `formatInternational()`
```php
<?php

namespace App\Helpers;

class PhoneNumberHelper
{
    /**
     * Normalisasi nomor telepon ke format internasional Indonesia (62...).
     */
    public static function formatInternational(?string $nomor): string
    {
        if (empty($nomor)) {
            return '';
        }
```
- Arti: Mendeklarasikan kelas `PhoneNumberHelper` dengan method statis `formatInternational()` yang menerima string nullable dan langsung mengembalikan string kosong jika inputnya kosong.
- Fungsi: Berfungsi sebagai guard clause awal untuk menghentikan pemrosesan ketika nilai `$nomor` bernilai `null`, `''`, atau `'0'`.
- Kegunaan: Mencegah pemanggilan fungsi regex dan manipulasi string yang tidak perlu ketika field nomor HP penyewa atau kontak belum diisi.
- Manfaat & Dampak: Mengembalikan string kosong yang konsisten sebagai penanda nomor tidak valid, sehingga pemanggil seperti `FonnteService` cukup mengecek hasil kosong sebelum mengirim request HTTP keluar. Jika guard ini dihapus dan `$nomor` bernilai `null`, `preg_replace()` di baris berikutnya akan memicu deprecation warning di PHP 8.1+.

#### Baris 16-26: Pembersihan karakter non-angka dan koreksi prefix `620`
```php
        // 1. Hilangkan semua karakter non-numerik
        $nomor = preg_replace('/[^0-9]/', '', $nomor);

        if (empty($nomor)) {
            return '';
        }

        // 2. Koreksi prefix '620...' -> '62...'
        if (str_starts_with($nomor, '620')) {
            $nomor = '62' . substr($nomor, 3);
        }
```
- Arti: Membuang seluruh karakter selain digit `0-9`, mengecek ulang apakah ada angka yang tersisa, lalu memperbaiki kesalahan ketik umum saat pengguna menulis awalan `620` (misalnya `+62 0812...`) menjadi `62`.
- Fungsi: `preg_replace('/[^0-9]/', '', $nomor)` menghapus tanda `+`, spasi, tanda kurung, maupun tanda hubung `-`. Jika setelah dibersihkan tidak ada digit tersisa, fungsi berhenti. Bila awalan hasil bersih adalah `'620'`, tiga karakter pertama dipotong lewat `substr($nomor, 3)` dan diganti `'62'`.
- Kegunaan: Menangani kebiasaan pengguna di Indonesia yang sering menyalin nomor seperti `+62 0812-3456-7890` atau `(0812) 345-678` ke formulir kos.
- Manfaat & Dampak: API WhatsApp seperti Fonnte akan menolak pengiriman pesan ke nomor `6208...` karena dianggap tidak terdaftar. Menghapus blok koreksi `620` akan membuat notifikasi tagihan atau reservasi ke nomor dengan format tersebut diam-diam gagal terkirim.

#### Baris 28-42: Penyeragaman awalan `62` dan validasi panjang 10-15 digit
```php
        // 3. Ubah awalan menjadi format internasional '62'
        if (str_starts_with($nomor, '0')) {
            $nomor = '62' . substr($nomor, 1);
        } elseif (!str_starts_with($nomor, '62')) {
            $nomor = '62' . $nomor;
        }

        // 4. Validasi panjang nomor (10-15 digit)
        $panjang = strlen($nomor);
        if ($panjang < 10 || $panjang > 15) {
            return '';
        }

        return $nomor;
    }
```
- Arti: Mengubah nomor berawalan `0` menjadi `62`, menambahkan `62` jika nomor belum diawali `62` (seperti input `812...`), lalu memastikan panjang akhir berada di rentang 10 sampai 15 digit.
- Fungsi: Cabang `if/elseif` menjamin seluruh hasil lolos pasti diawali `'62'`. Setelah itu `strlen($nomor)` memeriksa batas panjang standar nomor telepon E.164 untuk nomor Indonesia; nomor yang terlalu pendek (di bawah 10 digit) atau terlalu panjang (di atas 15 digit) ditolak dengan return `''`.
- Kegunaan: Menjamin `FonnteService` hanya menerima format nomor Indonesia siap pakai (`628...`) dengan panjang realistis sebelum memanggil endpoint WhatsApp eksternal.
- Manfaat & Dampak: Menghemat kuota dan menghindari error HTTP dari gateway WhatsApp akibat nomor asal-asalan seperti `"0812"` atau deretan angka terlalu panjang. Cabang `elseif (!str_starts_with($nomor, '62'))` akan memaksa kode negara `62` pada nomor luar negeri (misalnya nomor AS `1555...` menjadi `621555...`), jadi method ini memang khusus untuk nomor Indonesia.

#### Baris 44-58: Deklarasi `getPhoneVariations()` dan pembersihan awal nomor
```php
    /**
     * Dapatkan semua variasi format nomor telepon (08... dan 62...).
     *
     * @return array<int, string>
     */
    public static function getPhoneVariations(?string $phone): array
    {
        if (empty($phone)) {
            return [];
        }

        $cleaned = preg_replace('/[^0-9]/', '', $phone);
        if (empty($cleaned)) {
            return [];
        }
```
- Arti: Membuka method statis `getPhoneVariations()` yang mengembalikan daftar string variasi nomor telepon, diawali pengecekan input kosong dan penyaringan karakter non-angka.
- Fungsi: Memastikan input `null`, kosong, atau berisi huruf/simbol saja langsung menghasilkan array kosong `[]` tanpa menjalankan proses pembentukan variasi.
- Kegunaan: Dipakai oleh `PenyewaAuthService` untuk membangun daftar nilai kandidat query `whereIn('no_hp', ...)` saat mencocokkan nomor telepon penyewa.
- Manfaat & Dampak: Mengembalikan array kosong yang aman dipakai pada query builder maupun pengecekan kondisional. Jika pembersihan regex dihapus, format berstrip seperti `0812-3456-7890` tidak akan cocok dengan data bersih di database.

#### Baris 60-71: Pembentukan variasi lokal-internasional, deduplikasi, dan komentar penutup
```php
        $variations = [$cleaned];
        if (str_starts_with($cleaned, '0')) {
            $variations[] = '62' . substr($cleaned, 1);
        } elseif (str_starts_with($cleaned, '62')) {
            $variations[] = '0' . substr($cleaned, 2);
        }

        return array_values(array_unique($variations));
    }
}

// Normalization Helper: Standardize local Indonesian phone numbers (08xx -> 628xx).
```
- Arti: Memasukkan nomor bersih sebagai elemen pertama, menambahkan padanan `62...` kalau asalnya diawali `0` atau padanan `0...` kalau asalnya diawali `62`, lalu menghapus duplikat dan mengindeks ulang array; baris 71 hanya komentar penutup file.
- Fungsi: Membentuk maksimal dua representasi nomor (lokal dan internasional), merapikannya dengan `array_unique()` supaya tidak ada nilai kembar, lalu mereset indeks numerik lewat `array_values()`.
- Kegunaan: Memungkinkan penyewa login atau dicek datanya di `PenyewaAuthService` tanpa peduli apakah di tabel `users`/`penyewas` nomornya dulu tersimpan sebagai `0812...` atau `62812...`.
- Manfaat & Dampak: Mencegah kegagalan login atau duplikasi deteksi akun akibat perbedaan penulisan awalan nomor di database lama dan baru. Berbeda dari `formatInternational()`, method ini tidak memperbaiki prefix `620...` dan tidak menambahkan `62` untuk input `812...`, jadi kalau pengguna mengetik `812...` tanpa `0` atau `62`, variasi yang keluar hanya `['812...']`.

**Catatan Baris Kritis**
- Baris 31-33: Cabang `elseif (!str_starts_with($nomor, '62'))` otomatis menempelkan prefix `62` ke semua nomor yang tidak diawali `0` maupun `62`. Jika suatu saat kos menerima penyewa dengan WhatsApp nomor luar negeri, logika ini akan merusak kode negara aslinya.
- Baris 37-39: Ambang batas `< 10 || > 15` mengembalikan string kosong secara senyap. Pemanggil wajib memeriksa hasil kosong agar tidak mengirim target kosong ke API Fonnte.

## `app/Support/Sanitizer.php` (159 baris)

**Konteks File**
Kelas utilitas ini menjadi pusat pembersihan input di lapisan aplikasi untuk tiga jenis data: nominal uang (`currency()`), nomor HP (`phoneNumber()`), dan alamat email (`email()`). Pemanggil utamanya adalah trait `App\Http\Requests\Traits\HasSanitizedInput` (yang dipakai di berbagai FormRequest) serta trait `App\Traits\SanitizesCurrency` (yang dipakai pada request konfirmasi reservasi dan input pengeluaran admin). Pengujian menyeluruhnya tersedia di `tests/Unit/SanitizerTest.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-26: Namespace, deklarasi kelas, dan konstanta pola regex serta kode negara
```php
<?php

namespace App\Support;

class Sanitizer
{
    /**
     * Regex pattern untuk menghapus semua karakter kecuali angka, titik, dan koma.
     */
    private const CURRENCY_CLEAN_PATTERN = '/[^\d.,]/';

    /**
     * Regex pattern heuristik format ribuan Indonesia (misal "1.500" atau "150.000").
     */
    private const IDR_THOUSANDS_HEURISTIC_PATTERN = '/^\d{1,3}\.\d{3}$/';

    /**
     * Regex pattern untuk menghapus semua karakter non-numerik.
     */
    private const PHONE_CLEAN_PATTERN = '/[^0-9]/';

    /**
     * Kode negara default untuk normalisasi nomor HP (Indonesia).
     */
    private const DEFAULT_COUNTRY_CODE = '62';
```
- Arti: Mendefinisikan empat konstanta privat di kelas `Sanitizer` yang menyimpan pola regex pembersih mata uang, heuristik pemisah ribuan Indonesia, pembersih nomor HP, dan kode negara default `'62'`.
- Fungsi: Memusatkan seluruh pola regular expression dan konstanta domain di bagian atas kelas agar setiap method statis memakai referensi yang sama.
- Kegunaan: Dipakai internal oleh `currency()`, `phoneNumber()`, dan `normalizeNumericSeparators()` untuk membersihkan input form frontend yang sering masih membawa format visual seperti `Rp 1.500.000,50` atau `+62 812-3456-7890`.
- Manfaat & Dampak: Pola regex `IDR_THOUSANDS_HEURISTIC_PATTERN` (`/^\d{1,3}\.\d{3}$/`) membedakan angka ribuan bergaya Indonesia seperti `150.000` dari angka desimal seperti `12.3456`. Jika pola ini diubah sembarangan (misalnya jadi `\d+` di depan), angka desimal 3 angka di belakang koma seperti `1500.250` bisa keliru berubah menjadi jutaan.

#### Baris 27-48: Method `currency()` tahap awal (tipe data, spasi Unicode, tanda negatif, simbol)
```php
    /**
     * Memformat string mata uang/angka menjadi nilai float standar database.
     * Mampu menangani format Indonesia, format Inggris/Internasional, serta simbol mata uang (Rp, $, USD, dll).
     */
    public static function currency(mixed $value): mixed
    {
        if (!is_string($value)) {
            return $value;
        }

        // Hapus semua variasi spasi (termasuk non-breaking space)
        $cleaned = preg_replace('/\s+/u', '', $value);

        // Deteksi nilai negatif (minus prefix atau tanda kurung akuntansi)
        $isNegative = self::isNegativeCurrency($cleaned);

        // Hapus simbol mata uang dan karakter non-numerik (kecuali angka, titik, koma)
        $cleaned = preg_replace(self::CURRENCY_CLEAN_PATTERN, '', $cleaned);

        if ($cleaned === '') {
            return $value;
        }
```
- Arti: Memastikan nilai yang diproses bertipe string, membuang semua whitespace termasuk non-breaking space, mencatat apakah nominal bernilai negatif, lalu membuang simbol mata uang dan huruf sambil mempertahankan digit, titik, serta koma.
- Fungsi: Jika `$value` sudah bertipe `int`, `float`, `null`, atau array, method langsung mengembalikannya apa adanya. Modifier `/u` pada `/\s+/u` membuat PHP mengenali karakter spasi Unicode seperti `\u{00A0}` (yang sering muncul saat menyalin angka dari Excel atau `Intl.NumberFormat` browser). Deteksi negatif dijalankan *sebelum* `CURRENCY_CLEAN_PATTERN` menghapus tanda `-`, `(`, dan `)`. Bila hasil pembersihan kosong (misalnya input `"Rp abc"`), nilai asli `$value` dikembalikan utuh.
- Kegunaan: Membersihkan input nominal seperti `"Rp 1.500.000"`, `"(1.500.000)"`, atau `"Rp\u{00A0}1.500.000"` sebelum masuk aturan validasi `numeric` di FormRequest admin.
- Manfaat & Dampak: Mengembalikan `$value` asli saat `$cleaned === ''` membuat validasi Laravel tetap bisa menolak input sampah dengan pesan error yang tepat, bukan diam-diam mengubah teks acak menjadi angka `0`. Urutan baris 41 sebelum baris 44 juga tidak boleh dibalik, karena tanda minus dan tanda kurung akuntansi akan hilang setelah baris 44 dieksekusi.

#### Baris 50-57: Tahap normalisasi pemisah, pengembalian tanda negatif, dan casting float
```php
        $cleaned = self::normalizeNumericSeparators($cleaned);

        if ($isNegative) {
            $cleaned = '-' . $cleaned;
        }

        return is_numeric($cleaned) ? (float) $cleaned : $value;
    }
```
- Arti: Menyeragamkan titik dan koma ke format desimal standar, menempelkan kembali tanda minus di depan jika terdeteksi negatif, lalu mengonversi ke `float` bila hasilnya valid numerik.
- Fungsi: Memanggil helper privat `normalizeNumericSeparators()`, menambahkan awalan `'-'` bila `$isNegative` bernilai `true`, dan menjalankan `is_numeric($cleaned)` sebagai pengaman terakhir sebelum casting `(float)`. Jika string masih rusak (contohnya kombinasi pemisah aneh), method mengembalikan `$value` mentah.
- Kegunaan: Menghasilkan angka float siap simpan untuk kolom decimal/numeric database seperti nominal pengeluaran, harga kamar, atau pembayaran reservasi.
- Manfaat & Dampak: Pengecekan `is_numeric()` mencegah PHP melakukan casting paksa terhadap string yang masih ambigu, sehingga error validasi tetap jatuh ke FormRequest yang memanggilnya.

#### Baris 59-73: Method `phoneNumber()` tahap guard dan pembersihan digit
```php
    /**
     * Membersihkan dan menormalisasi nomor HP ke format Indonesia standar Fonnte (628xxx).
     */
    public static function phoneNumber(?string $value): string
    {
        if ($value === null || trim($value) === '') {
            return '';
        }

        // Hapus karakter non-numerik
        $cleaned = preg_replace(self::PHONE_CLEAN_PATTERN, '', $value);

        if ($cleaned === '') {
            return '';
        }
```
- Arti: Memvalidasi agar input nomor HP bukan `null` atau spasi kosong, lalu menghapus semua karakter selain angka `0-9` dan mengembalikan `''` jika tidak ada angka tersisa.
- Fungsi: Menghindari peringatan deprecation pada input `null` dan menyaring simbol format seperti `+`, `-`, spasi, atau tanda kurung sebelum memeriksa awalan nomor.
- Kegunaan: Dipanggil oleh trait `HasSanitizedInput` untuk membersihkan nomor telepon pada form pendaftaran, profil, atau data penyewa sebelum divalidasi dan disimpan.
- Manfaat & Dampak: Menjaga agar kolom nomor HP di database tidak tercemar karakter spasi atau tanda baca yang bisa mengganggu pencocokan nomor dan integrasi WhatsApp.

#### Baris 75-89: Normalisasi prefix nomor HP Indonesia tanpa mengubah nomor asing
```php
        // Normalisasi format prefix khusus Indonesia (08xxx -> 628xxx, 6208xxx -> 628xxx, 8xxx -> 628xxx)
        if (str_starts_with($cleaned, self::DEFAULT_COUNTRY_CODE . '0')) {
            return self::DEFAULT_COUNTRY_CODE . substr($cleaned, 3);
        }

        if (str_starts_with($cleaned, '0')) {
            return self::DEFAULT_COUNTRY_CODE . substr($cleaned, 1);
        }

        if (str_starts_with($cleaned, '8')) {
            return self::DEFAULT_COUNTRY_CODE . $cleaned;
        }

        return $cleaned;
    }
```
- Arti: Menyamakan tiga pola penulisan nomor seluler Indonesia (`620...`, `0...`, dan `8...`) menjadi awalan `62...`, sementara awalan lain dikembalikan apa adanya.
- Fungsi: Menggunakan tiga early return berurutan: pola `620` dipotong 3 karakter lalu diganti `62`; pola `0` dipotong 1 karakter lalu diganti `62`; pola `8` langsung diberi awalan `62`. Nomor seperti `+1 555-0100` (yang setelah dibersihkan menjadi `15550100`) melewati ketiga kondisi dan kembali sebagai `15550100`.
- Kegunaan: Memberi sanitasi nomor HP yang kompatibel dengan gateway Fonnte sekaligus tidak merusak nomor internasional non-Indonesia yang mungkin masuk lewat form.
- Manfaat & Dampak: Desain ini lebih aman untuk nomor luar negeri dibanding `PhoneNumberHelper::formatInternational()` yang memaksa prefix `62` untuk semua awalan selain `62`. Urutan pengecekan `620` sebelum `0` juga menjaga agar nomor `6208...` tidak terlewat.

#### Baris 91-105: Method `email()` dan helper privat `isNegativeCurrency()`
```php
    /**
     * Membersihkan string email (trim whitespace dan konversi ke huruf kecil).
     */
    public static function email(?string $value): string
    {
        return is_string($value) ? trim(strtolower($value)) : '';
    }

    /**
     * Mengecek apakah string mata uang bernilai negatif.
     */
    private static function isNegativeCurrency(string $value): bool
    {
        return str_starts_with($value, '-') || (str_contains($value, '(') && str_contains($value, ')'));
    }
```
- Arti: `email()` menghapus spasi di pinggir string lalu mengubah seluruh huruf email menjadi huruf kecil (atau `''` bila `null`); `isNegativeCurrency()` mengecek apakah string nominal diawali tanda minus atau mengandung sepasang tanda kurung akuntansi.
- Fungsi: `email()` melakukan normalisasi kanonis agar `USER@EXAMPLE.COM` dan `user@example.com` dianggap identik di aplikasi maupun query case-sensitive. `isNegativeCurrency()` mengembalikan `true` jika `$value` diawali `'-'` atau memuat karakter `'('` sekaligus `')'`.
- Kegunaan: `email()` dipakai di `HasSanitizedInput` saat menyaring input email form user/penyewa; `isNegativeCurrency()` dipakai internal oleh `currency()` untuk mendukung format minus biasa maupun format pembukuan seperti `(1.500.000)`.
- Manfaat & Dampak: Normalisasi email mencegah kegagalan login atau duplikasi email berbeda kapitalisasi pada database tertentu. Pada `isNegativeCurrency()`, ada satu tepi kasus kecil: string seperti `"Rp -1.500"` setelah spasi dihapus menjadi `"Rp-1.500"`, sehingga `str_starts_with($value, '-')` bernilai `false` (hanya `"-Rp 1.500"` atau `"Rp (1.500)"` yang terdeteksi negatif).

#### Baris 107-128: Method `normalizeNumericSeparators()` untuk kasus titik dan koma bersamaan
```php
    /**
     * Menormalisasi pemisah ribuan dan desimal menjadi format standar database (titik sebagai desimal).
     */
    private static function normalizeNumericSeparators(string $cleaned): string
    {
        $dotCount = substr_count($cleaned, '.');
        $commaCount = substr_count($cleaned, ',');

        // Kasus 1: Terdapat titik dan koma sekaligus (e.g., "1.500.000,50" atau "1,500,000.50")
        if ($dotCount > 0 && $commaCount > 0) {
            $lastDot = strrpos($cleaned, '.');
            $lastComma = strrpos($cleaned, ',');

            if ($lastComma > $lastDot) {
                // Format Indonesia: titik = ribuan, koma = desimal
                $cleaned = str_replace('.', '', $cleaned);
                return str_replace(',', '.', $cleaned);
            }

            // Format Inggris/Internasional: koma = ribuan, titik = desimal
            return str_replace(',', '', $cleaned);
        }
```
- Arti: Menghitung jumlah titik dan koma dalam string nominal; ketika keduanya hadir bersamaan, posisi pemisah terakhir dipakai untuk menentukan apakah angka itu berformat Indonesia atau internasional.
- Fungsi: `strrpos()` mencari indeks kemunculan terakhir masing-masing tanda. Jika koma muncul lebih kanan daripada titik (`1.500.000,50`), semua titik dihapus sebagai ribuan dan koma diganti titik sebagai desimal. Sebaliknya (`1,500,000.50`), seluruh koma dihapus dan titik dibiarkan tetap sebagai desimal.
- Kegunaan: Menangani angka hasil copy-paste dari laporan keuangan lokal maupun spreadsheet berbahasa Inggris tanpa membuat admin perlu mengetik ulang.
- Manfaat & Dampak: Aturan posisi pemisah terakhir bekerja akurat untuk hampir semua format mata uang berdesimal di dunia. Jika bagian ini salah urutan (`str_replace` koma dulu baru titik), titik desimal baru akan ikut terhapus dan nominal berubah ratusan kali lipat.

#### Baris 130-143: Cabang hanya titik dengan heuristik ribuan Indonesia
```php
        // Kasus 2: Hanya terdapat titik
        if ($dotCount > 0) {
            if ($dotCount > 1) {
                // Lebih dari satu titik pasti ribuan Indonesia (e.g. 1.500.000)
                return str_replace('.', '', $cleaned);
            }

            // Satu titik: heuristik ribuan Indonesia (e.g. 1.500 vs 12.3456)
            if (preg_match(self::IDR_THOUSANDS_HEURISTIC_PATTERN, $cleaned) && !str_starts_with($cleaned, '0.')) {
                return str_replace('.', '', $cleaned);
            }

            return $cleaned;
        }
```
- Arti: Menangani nominal yang hanya memakai tanda titik: jika titiknya lebih dari satu, semua titik dibuang; jika hanya satu titik, heuristik regex mengecek apakah polanya cocok dengan ribuan Indonesia (1 sampai 3 digit diikuti 3 digit) kecuali yang diawali `0.`.
- Fungsi: Input seperti `"1.500.000"` punya 2 titik sehingga langsung jadi `"1500000"`. Input `"150.000"` cocok dengan `/^\d{1,3}\.\d{3}$/` dan tidak diawali `"0."`, sehingga titiknya dibuang menjadi `"150000"`. Sebaliknya, `"1400000.00"`, `"12.3456"`, dan `"0.500"` gagal memenuhi heuristik sehingga titiknya dipertahankan sebagai desimal.
- Kegunaan: Memungkinkan form di `asri-boarding-house` menerima input angka polos dari database (`1400000.00`) sekaligus input ribuan rupiah bertitik dari mask JavaScript (`750.000`).
- Manfaat & Dampak: Pengecualian `!str_starts_with($cleaned, '0.')` mencegah angka desimal kecil seperti `0.250` berubah menjadi `250`. Meski begitu, nilai desimal murni dengan format seperti `1.250` (satu koma dua lima) tetap akan dianggap `1250` karena konteks aplikasi ini adalah Rupiah.

#### Baris 145-158: Cabang hanya koma dan fallback akhir `normalizeNumericSeparators()`
```php
        // Kasus 3: Hanya terdapat koma
        if ($commaCount > 0) {
            if ($commaCount > 1) {
                // Lebih dari satu koma pasti ribuan Internasional (e.g. 1,500,000)
                return str_replace(',', '', $cleaned);
            }

            // Satu koma: di Indonesia koma tunggal selalu desimal (e.g. 1500,50)
            return str_replace(',', '.', $cleaned);
        }

        return $cleaned;
    }
}
```
- Arti: Menangani nominal yang hanya memakai tanda koma: lebih dari satu koma dianggap pemisah ribuan internasional lalu dihapus, sedangkan koma tunggal dianggap pemisah desimal Indonesia lalu diganti titik. Jika tidak ada titik maupun koma, string dikembalikan langsung.
- Fungsi: `"1,500,000"` diubah menjadi `"1500000"`, `"1500,50"` diubah menjadi `"1500.50"`, dan `"1500000"` langsung lolos tanpa perubahan.
- Kegunaan: Memastikan admin yang mengetik desimal memakai koma (kebiasaan penulisan angka di Indonesia) tetap mendapatkan angka float yang benar di backend.
- Manfaat & Dampak: Seperti yang diuji secara eksplisit pada `SanitizerTest.php` baris 47, aturan koma tunggal ini berarti input berbahasa Inggris seperti `"1,000"` (seribu dengan satu koma) akan dibaca sebagai `1.0`. Ini pilihan sadar demi konsistensi locale Indonesia; jika diubah menjadi ribuan, input seperti `"50,250"` justru akan meleset jauh.

**Catatan Baris Kritis**
- Baris 41-44: Deteksi negatif (`isNegativeCurrency`) wajib dieksekusi sebelum penghapusan karakter non-numerik, dan untuk input negatif dengan simbol mata uang di depan tanda minus (seperti `"Rp -1.500"`) tanda minus tidak akan terdeteksi karena `str_starts_with()` memeriksa karakter paling awal.
- Baris 138-140 dan 152-153: Heuristik satu titik (`1.500` -> `1500`) dan satu koma (`1,000` -> `1.0`) langsung memengaruhi nominal uang yang masuk ke database pengeluaran dan reservasi. Setiap perubahan pola di sini bisa menyebabkan selisih ribuan kali lipat pada laporan keuangan.

## `app/Traits/HandlesReservationSession.php` (111 baris)

**Konteks File**
Trait ini menangani penyimpanan sementara pilihan sewa calon penghuni dan URL halaman tujuan (`url.intended`) ketika tamu yang belum login diarahkan ke alur autentikasi saat hendak memesan kamar. Dua controller auth memakai trait ini langsung: `App\Http\Controllers\Auth\ReservasiAuthController` dan `App\Http\Controllers\Auth\SocialiteController` (login Google OAuth). Pengujian perilakunya ada di `tests/Unit/HandlesReservationSessionTest.php`, sedangkan daftar path pengecualiannya tersambung dengan `config/auth.php` (`excluded_intended_paths`).

### Bedah Per Baris / Blok Kode

#### Baris 1-22: Namespace, import, deklarasi trait, dan pemetaan kunci session reservasi
```php
<?php

namespace App\Traits;

use Illuminate\Http\Request;
use Illuminate\Support\Str;

trait HandlesReservationSession
{
    /**
     * Dapatkan pemetaan kunci input request ke kunci session untuk data reservasi.
     * Mengikuti Open/Closed Principle agar dapat di-override oleh kelas pengguna.
     *
     * @return array<string, string>
     */
    protected function getReservationSessionKeys(): array
    {
        return [
            'tipe_sewa' => 'reservasi_tipe_sewa',
            'durasi' => 'reservasi_durasi',
        ];
    }
```
- Arti: Mendeklarasikan trait `HandlesReservationSession` dengan method `protected` bernama `getReservationSessionKeys()` yang memetakan nama parameter request ke nama kunci session.
- Fungsi: Mengembalikan array asosiatif dimana key adalah nama input HTTP (`tipe_sewa`, `durasi`) dan value adalah nama key di session Laravel (`reservasi_tipe_sewa`, `reservasi_durasi`).
- Kegunaan: Menjaga pilihan tipe sewa (bulanan/tahunan) dan durasi yang sudah dipilih calon penyewa di halaman detail kamar supaya tidak hilang setelah mereka bolak-balik ke halaman login atau OAuth Google.
- Manfaat & Dampak: Dibuat `protected` agar controller pemakai bisa melakukan override apabila suatu saat butuh menyimpan parameter tambahan (misalnya tanggal mulai sewa atau kode promo) tanpa mengubah kode trait inti. Kalau pemetaan ini berubah tanpa menyamakan key yang dibaca saat redirect balik ke form reservasi, pilihan awal calon penyewa akan kembali kosong.

#### Baris 24-40: Daftar path URL yang dikecualikan dari `url.intended`
```php
    /**
     * Dapatkan daftar path URL yang dikecualikan dari perekaman URL tujuan (url.intended).
     * Mengambil dari konfigurasi sistem atau fallback ke array default.
     *
     * @return array<int, string>
     */
    protected function getExcludedIntendedPaths(): array
    {
        return config('auth.excluded_intended_paths', [
            '/login',
            '/register',
            '/forgot-password',
            '/reset-password',
            '/auth/',
            '/logout',
        ]);
    }
```
- Arti: Mengambil daftar potongan path URL yang tidak boleh dijadikan tujuan redirect pasca-login dari `config/auth.php`, dengan array cadangan enam path autentikasi bawaan.
- Fungsi: Memanggil helper `config('auth.excluded_intended_paths', [...])` sehingga konfigurasi terpusat di `config/auth.php` menjadi sumber utama, sementara fallback array tetap bekerja bila key config belum ada saat unit testing terisolasi.
- Kegunaan: Mencegah pengguna yang selesai login malah dilempar balik ke `/login`, `/register`, `/auth/google`, atau `/logout`.
- Manfaat & Dampak: Memusatkan blacklist di `config/auth.php` membuat penambahan endpoint autentikasi baru (seperti verifikasi OTP atau callback OAuth lain) cukup dilakukan di satu file config. Jika daftar ini dihapus atau kosong, pengguna yang bolak-balik antara halaman login dan register bisa terjebak redirect balik ke halaman login sendiri setelah berhasil masuk.

#### Baris 42-64: Method `storeReservationSessionState()` untuk menyimpan parameter dan URL asal
```php
    /**
     * Simpan parameter reservasi ke session dan catat URL asal jika valid.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return string
     */
    protected function storeReservationSessionState(Request $request): string
    {
        // 1. Simpan parameter reservasi yang terisi (non-empty) ke session
        foreach ($this->getReservationSessionKeys() as $requestKey => $sessionKey) {
            if ($request->filled($requestKey)) {
                session([$sessionKey => $request->input($requestKey)]);
            }
        }

        // 2. Simpan URL asal untuk redirect pasca login jika memenuhi kriteria
        $previousUrl = url()->previous() ?: '';
        if ($this->shouldSaveIntendedUrl($previousUrl, $request)) {
            session(['url.intended' => $previousUrl]);
        }

        return $previousUrl;
    }
```
- Arti: Melakukan loop pada daftar kunci reservasi untuk menyimpan nilai yang benar-benar terisi ke session, lalu mengambil URL sebelumnya dan menyimpannya ke `url.intended` bila lolos pemeriksaan keamanan.
- Fungsi: `$request->filled($requestKey)` memeriksa apakah input ada dan tidak kosong (berbeda dengan `has()` yang tetap true untuk string kosong), sehingga nilai valid lama di session tidak tertimpa oleh parameter kosong. Selanjutnya `url()->previous() ?: ''` membaca URL perujuk (referer atau session previous URL Laravel), memvalidasinya lewat `shouldSaveIntendedUrl()`, menyimpannya ke `session(['url.intended' => $previousUrl])` jika layak, dan mengembalikan string `$previousUrl` ke pemanggil.
- Kegunaan: Dipanggil oleh `ReservasiAuthController` dan `SocialiteController` sebelum mengalihkan tamu ke form login/registrasi atau halaman consent Google.
- Manfaat & Dampak: Menggabungkan penyimpanan parameter sewa dan pencatatan `url.intended` dalam satu aksi atomik di level session membuat kedua alur login (form lokal dan Google OAuth) berperilaku seragam. Jika `$request->filled()` diganti `$request->has()`, query string kosong seperti `?durasi=` bisa menghapus pilihan durasi yang sebelumnya sudah tersimpan di session.

#### Baris 66-88: Guard clause awal pada `shouldSaveIntendedUrl()`
```php
    /**
     * Tentukan apakah URL asal layak disimpan sebagai url.intended.
     * Mencegah open redirect, menghindari self-referencing, dan menyederhanakan guard clause.
     *
     * @param  string  $previousUrl
     * @param  \Illuminate\Http\Request  $request
     * @return bool
     */
    protected function shouldSaveIntendedUrl(string $previousUrl, Request $request): bool
    {
        if (empty($previousUrl)) {
            return false;
        }

        // Jangan timpa url.intended yang sudah ada
        if (session()->has('url.intended')) {
            return false;
        }

        // Mencegah self-referencing redirect loop (URL asal sama dengan URL request saat ini)
        if ($previousUrl === $request->fullUrl()) {
            return false;
        }
```
- Arti: Menjalankan tiga penyaringan cepat sebelum memeriksa domain: menolak URL kosong, menolak menimpa `url.intended` yang sudah tercatat, dan menolak URL asal yang identik dengan URL request saat ini.
- Fungsi: Mengembalikan `false` segera jika salah satu kondisi terpenuhi. Guard `session()->has('url.intended')` menjaga URL tujuan awal yang mungkin sudah dipasang oleh middleware `auth` Laravel sebelumnya. Guard `$previousUrl === $request->fullUrl()` memotong potensi infinite loop bila browser mengirim referer ke halaman yang sama.
- Kegunaan: Melindungi alur navigasi autentikasi reservasi saat pengguna menekan tombol login berulang kali, gagal validasi form login, atau berpindah dari form login biasa ke tombol login Google.
- Manfaat & Dampak: Tanpa guard `session()->has('url.intended')`, saat pengguna dari halaman detail kamar masuk ke halaman login lalu klik "Masuk dengan Google", `url.intended` yang tadinya menunjuk ke halaman kamar akan tertimpa atau hilang.

#### Baris 90-111: Validasi host, port (anti open redirect), dan blacklist path
```php
        // KEAMANAN: Pastikan URL bersifat lokal dengan validasi Host dan Port secara ketat (Anti-Open Redirect)
        $parsedPrevHost = parse_url($previousUrl, PHP_URL_HOST);
        $parsedPrevPort = parse_url($previousUrl, PHP_URL_PORT);
        $requestHost    = $request->getHost();
        $requestPort    = $request->getPort();

        if (strtolower((string) $parsedPrevHost) !== strtolower($requestHost)) {
            return false;
        }

        if ($parsedPrevPort !== null && $parsedPrevPort !== $requestPort) {
            return false;
        }

        // Ambil path saja untuk dicocokkan dengan blacklist
        $path = parse_url($previousUrl, PHP_URL_PATH) ?: '/';

        // Gunakan helper Laravel Str::contains yang menerima array pattern untuk efisiensi
        return !Str::contains($path, $this->getExcludedIntendedPaths());
    }
}
```
- Arti: Memecah host, port, dan path dari `$previousUrl` lalu memastikan host cocok persis dengan host aplikasi saat ini (case-insensitive), port cocok bila dicantumkan, serta path tidak mengandung potongan yang masuk blacklist.
- Fungsi: `parse_url()` mengekstrak komponen URL secara terpisah sehingga attacker tidak bisa mengecoh pengecekan dengan URL seperti `https://evil.com/kamar?next=asri.test`. Perbandingan host menormalisasi huruf kecil di kedua sisi. Baris 100 membandingkan port jika `$parsedPrevPort` tidak `null`. Terakhir, `$path` dicek memakai `Str::contains()` terhadap array dari `getExcludedIntendedPaths()`, lalu hasilnya dinegasikan (`!`).
- Kegunaan: Menutup celah serangan open redirect di endpoint autentikasi reservasi yang membaca header `Referer` lewat `url()->previous()`.
- Manfaat & Dampak: Apabila attacker menaruh link dari situs phishing yang mengarah ke endpoint auth reservasi, aplikasi menolak menyimpan domain luar ke `url.intended` sehingga korban tidak akan dialihkan keluar situs setelah login. Catatan kecil di baris 100: jika `$parsedPrevPort === null` (misalnya port default 80/443 tidak ditulis di URL) sementara server di balik proxy melaporkan `$requestPort` berbeda, pengecekan port dilewati agar tidak memblokir redirect sah di balik reverse proxy, selama host sudah pasti sama.

**Catatan Baris Kritis**
- Baris 91-102: Ini titik pertahanan utama anti open redirect. Mengubah perbandingan ketat `!==` menjadi `str_contains()` pada host akan membuka celah bypass lewat subdomain atau nama domain buatan penyerang (misalnya `asri.test.attacker.com`).
- Baris 81-83: Guard `session()->has('url.intended')` menjaga agar tujuan halaman kamar tidak tertimpa selama proses perpindahan metode login; menghapusnya membuat alur redirect pasca-login OAuth sering gagal kembali ke kamar yang dipilih.

## `app/Traits/SanitizesCurrency.php` (41 baris)

**Konteks File**
Trait ringan ini menyediakan pembungkus pembersihan input rupiah khusus untuk kelas `FormRequest`. Saat ini ada dua request admin yang memakainya: `App\Http\Requests\Admin\KonfirmasiReservasiRequest` dan `App\Http\Requests\Admin\StorePengeluaranRequest`. Logika parsing sebenarnya didelegasikan penuh ke `App\Support\Sanitizer::currency()`, dan perilakunya diverifikasi oleh `tests/Unit/SanitizesCurrencyTest.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Namespace, import `Sanitizer`, deklarasi trait, dan `sanitizeCurrency()`
```php
<?php

namespace App\Traits;

use App\Support\Sanitizer;

trait SanitizesCurrency
{
    /**
     * Memformat string rupiah visual frontend menjadi nilai decimal/numeric database standar.
     * Menggunakan utilitas terpusat Sanitizer untuk memastikan konsistensi dan keandalan parser.
     *
     * @param mixed $value
     * @return mixed
     */
    protected function sanitizeCurrency(mixed $value): mixed
    {
        return Sanitizer::currency($value);
    }
```
- Arti: Mendeklarasikan trait `SanitizesCurrency` yang mengimpor `App\Support\Sanitizer` dan menyediakan method `protected` bernama `sanitizeCurrency()` sebagai penerus langsung ke `Sanitizer::currency()`.
- Fungsi: Menerima nilai bertipe apa saja (`mixed`) lalu langsung mengembalikan hasil pemrosesan `Sanitizer::currency($value)`.
- Kegunaan: Memungkinkan kelas `FormRequest` memanggil `$this->sanitizeCurrency(...)` secara singkat di dalam `prepareForValidation()` tanpa perlu mengimpor `Sanitizer` berulang kali.
- Manfaat & Dampak: Menjaga single source of truth untuk aturan parsing Rupiah. Ketika ada perbaikan bug format mata uang (seperti penanganan non-breaking space atau tanda kurung akuntansi), seluruh FormRequest yang memakai trait ini otomatis ikut terperbaiki.

#### Baris 21-41: Helper `sanitizeCurrencyFields()` untuk sanitasi banyak field sekaligus
```php
    /**
     * Helper opsional untuk memproses multiple field currency pada FormRequest.
     *
     * @param array<int, string> $fields
     * @return void
     */
    protected function sanitizeCurrencyFields(array $fields): void
    {
        $sanitized = [];
        foreach ($fields as $field) {
            if ($this->has($field) && $this->input($field) !== null) {
                $sanitized[$field] = $this->sanitizeCurrency($this->input($field));
            }
        }

        if (!empty($sanitized)) {
            $this->merge($sanitized);
        }
    }
}
```
- Arti: Melakukan iterasi pada daftar nama field nominal, membersihkan nilai setiap field yang memang dikirim dan tidak `null`, lalu menggabungkan hasilnya kembali ke payload request lewat `$this->merge()`.
- Fungsi: Memeriksa `$this->has($field) && $this->input($field) !== null` agar field opsional yang tidak ikut dikirim (atau sengaja bernilai `null`) tidak tiba-tiba disisipkan ke request. Setelah loop selesai, `$this->merge($sanitized)` hanya dijalankan jika ada minimal satu field yang dibersihkan.
- Kegunaan: Dipanggil di dalam `prepareForValidation()` pada FormRequest yang memiliki satu atau beberapa kolom uang (misalnya `nominal` pada pengeluaran atau `jumlah_bayar`/`dp` pada konfirmasi reservasi) sebelum validator Laravel menjalankan rule `numeric` dan `min`.
- Manfaat & Dampak: Mengurangi boilerplate array merge di setiap FormRequest. Karena method ini memanggil `$this->has()`, `$this->input()`, dan `$this->merge()`, trait ini secara implisit mengharuskan kelas pemakainya adalah turunan `Illuminate\Http\Request` atau `FormRequest`; jika dipasang pada kelas biasa tanpa method tersebut, PHP akan melempar `BadMethodCallException` atau error undefined method.

**Catatan Baris Kritis**
- Baris 31-37: Pengecekan `$this->has($field) && $this->input($field) !== null` penting untuk mencegah efek samping validasi seperti rule `nullable` atau `sometimes` terpicu keliru pada field yang sebenarnya tidak dikirim klien.

## `app/Rules/KamarTersediaRule.php` (66 baris)

**Konteks File**
Custom validation rule ini menjaga agar kamar yang tidak berstatus `tersedia` tidak bisa dipilih sembarangan saat admin menambah atau mengedit data penyewa. Pemanggil resminya ada di `App\Http\Requests\StorePenyewaRequest` (tanpa argumen constructor karena membuat penyewa baru) dan `App\Http\Requests\UpdatePenyewaRequest` (mengoper `$penyewaModel` dan `$this->input('status')` untuk membedakan skenario edit biasa, pindah kamar, dan reaktivasi). Unit test lengkapnya berada di `tests/Unit/Rules/KamarTersediaRuleTest.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-25: Namespace, import, konstanta status, dan constructor rule
```php
<?php

namespace App\Rules;

use App\Models\Kamar;
use App\Models\Penyewa;
use Closure;
use Illuminate\Contracts\Validation\ValidationRule;

class KamarTersediaRule implements ValidationRule
{
    public const STATUS_TERSEDIA = 'tersedia';
    public const STATUS_AKTIF = 'aktif';
    public const STATUS_NONAKTIF = 'nonaktif';

    /**
     * Create a new rule instance.
     *
     * @param Penyewa|null $penyewaModel Model penyewa yang sedang di-update (jika ada)
     * @param string|null $newStatus Status baru yang dikirim pada request
     */
    public function __construct(
        protected ?Penyewa $penyewaModel = null,
        protected ?string $newStatus = null
    ) {}
```
- Arti: Mendeklarasikan kelas rule yang mengimplementasikan kontrak `ValidationRule` Laravel, menetapkan tiga konstanta status kamar/penyewa, dan menerima dua parameter opsional di constructor memakai PHP constructor property promotion.
- Fungsi: Menyimpan konteks opsional `$penyewaModel` (data penyewa yang sedang diedit sebelum perubahan) dan `$newStatus` (nilai status baru yang diajukan form) sebagai properti `protected`.
- Kegunaan: Memungkinkan satu kelas rule dipakai di dua alur berbeda: pendaftaran penyewa baru (`new KamarTersediaRule()`) maupun pembaruan data penyewa lama (`new KamarTersediaRule($penyewaModel, $this->input('status'))`).
- Manfaat & Dampak: Konstanta publik `STATUS_TERSEDIA`, `STATUS_AKTIF`, dan `STATUS_NONAKTIF` ikut dipakai langsung di test suite agar literal status konsisten. Jika nilai konstanta diubah tidak sesuai enum/nilai kolom di tabel `kamars` dan `penyewas`, pengecekan status di bawah akan meleset semua.

#### Baris 27-46: Validasi angka ID, pencarian kamar di database, dan jalur cepat kamar tersedia
```php
    /**
     * Run the validation rule.
     */
    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        if (!is_numeric($value)) {
            $fail('ID Kamar harus berupa angka.');
            return;
        }

        $kamar = Kamar::find($value);
        if (!$kamar) {
            $fail('Kamar tidak ditemukan.');
            return;
        }

        // Guard Clause: Jika kamar dalam status 'tersedia', maka kamar selalu dapat dipilih
        if ($kamar->status === self::STATUS_TERSEDIA) {
            return;
        }
```
- Arti: Memastikan nilai `kamar_id` bertipe numerik, mengambil record `Kamar` dari database, lalu langsung meloloskan validasi bila status kamar tersebut `'tersedia'`.
- Fungsi: `is_numeric($value)` menyaring input non-angka sebelum menyentuh database; jika gagal, closure `$fail(...)` mencatat pesan error dan berhenti. `Kamar::find($value)` mengeksekusi query primary key; bila tidak ditemukan, validasi gagal. Bila `$kamar->status === 'tersedia'`, method langsung `return` tanpa memanggil `$fail` (artinya lolos).
- Kegunaan: Menangani kasus paling umum saat penyewa baru ditempatkan ke kamar kosong atau penyewa lama dipindahkan ke kamar yang sedang kosong.
- Manfaat & Dampak: Pengecekan `is_numeric()` mencegah query error pada database yang ketat terhadap tipe integer (seperti PostgreSQL) atau lookup aneh saat klien mengirim string acak. Early return ketika status kamar `'tersedia'` membuat cabang di bawah khusus mengurus kondisi kamar yang sedang `terisi`, `dipesan`, atau `perbaikan`.

#### Baris 48-66: Logika pengecualian ketika kamar sedang tidak berstatus `tersedia`
```php
        // Logika jika kamar TIDAK dalam status 'tersedia'
        if ($this->penyewaModel) {
            $isSameKamar = (int) $value === (int) $this->penyewaModel->kamar_id;
            $isReactivating = $this->newStatus === self::STATUS_AKTIF && $this->penyewaModel->status === self::STATUS_NONAKTIF;

            if ($isSameKamar && $isReactivating) {
                $fail("Kamar tidak tersedia (status kamar: {$kamar->status}). Kamar harus dalam status tersedia untuk diaktifkan kembali.");
                return;
            }

            if (!$isSameKamar) {
                $fail('Kamar yang dipilih tidak tersedia.');
                return;
            }
        } else {
            $fail('Kamar yang dipilih tidak tersedia.');
        }
    }
}
```
- Arti: Mengevaluasi kamar yang tidak berstatus `tersedia`: jika sedang membuat penyewa baru (`else`), langsung ditolak; jika sedang mengedit penyewa lama (`if ($this->penyewaModel)`), hanya boleh lanjut bila tetap memakai kamar yang sama *dan* bukan sedang mengaktifkan ulang penyewa nonaktif.
- Fungsi: Membandingkan `(int) $value === (int) $this->penyewaModel->kamar_id` (casting `int` menghindari beda tipe antara string input form dan integer kolom DB). Variabel `$isReactivating` bernilai true hanya saat status lama `nonaktif` diubah menjadi `aktif`. Jika penyewa lama direaktivasi di kamar yang sama padahal kamar itu sedang tidak `tersedia` (misalnya sudah dipakai orang lain atau sedang perbaikan), validasi gagal dengan pesan yang menyebut status kamar saat ini. Jika penyewa dicoba dipindahkan ke kamar lain (`!$isSameKamar`) yang tidak tersedia, validasi juga gagal. Kasus yang tetap lolos adalah penyewa aktif yang hanya mengedit biodata di kamarnya sendiri, penyewa aktif yang dinonaktifkan, atau penyewa nonaktif yang diedit sambil tetap nonaktif.
- Kegunaan: Memungkinkan admin memperbarui nomor HP, KTP, atau menonaktifkan penyewa aktif tanpa terblokir hanya karena status kamarnya sendiri saat ini memang `'terisi'`, sekaligus mencegah bentrok kamar saat reaktivasi penyewa lama.
- Manfaat & Dampak: Tanpa pengecekan `$isSameKamar`, form edit penyewa aktif tidak akan pernah bisa disimpan karena kamarnya sendiri berstatus `'terisi'`. Sebaliknya, tanpa pengecekan `$isReactivating`, admin bisa tanpa sengaja mengaktifkan kembali mantan penghuni ke kamar lamanya yang sekarang sudah terisi atau rusak.

**Catatan Baris Kritis**
- Baris 50-56: Kombinasi `$isSameKamar` dan `$isReactivating` adalah kunci pencegahan bentrok hunian saat update. Jangan hapus casting `(int)` di baris 50 karena `$value` dari HTTP request biasanya bertipe string (`"5"`) sementara `$this->penyewaModel->kamar_id` bertipe integer (`5`), sehingga perbandingan ketat `===` tanpa casting akan selalu gagal.
- Baris 37: Query `Kamar::find($value)` di level validasi tidak menggunakan database row lock (`lockForUpdate`), sehingga perlindungan akhir terhadap race condition dua admin menginput bersamaan tetap harus dijaga di transaksi service/controller.

## `app/Rules/TanpaPenyewaAktifLainRule.php` (43 baris)

**Konteks File**
Rule ini bekerja berpasangan dengan `KamarTersediaRule` di dalam `App\Http\Requests\UpdatePenyewaRequest` (tepatnya pada validasi field `status`). Tugasnya spesifik: memastikan tidak ada penyewa berstatus `aktif` lain di kamar target ketika seorang penyewa sedang dipertahankan atau diubah statusnya menjadi `aktif`. Pengujian skenarionya ditulis di `tests/Unit/Rules/TanpaPenyewaAktifLainRuleTest.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-22: Namespace, import, konstanta status aktif, dan constructor
```php
<?php

namespace App\Rules;

use App\Models\Penyewa;
use Closure;
use Illuminate\Contracts\Validation\ValidationRule;

class TanpaPenyewaAktifLainRule implements ValidationRule
{
    public const STATUS_AKTIF = 'aktif';

    /**
     * Create a new rule instance.
     *
     * @param int|string|null $kamarId ID kamar yang dipilih
     * @param int|null $penyewaId ID penyewa yang dikecualikan (untuk update)
     */
    public function __construct(
        protected int|string|null $kamarId,
        protected ?int $penyewaId = null
    ) {}
```
- Arti: Membuka rule `TanpaPenyewaAktifLainRule` dengan konstanta `STATUS_AKTIF = 'aktif'` dan constructor yang menerima ID kamar tujuan (`int|string|null`) serta ID penyewa yang dikecualikan (`?int`, opsional).
- Fungsi: Menyimpan `$kamarId` dan `$penyewaId` agar bisa dipakai saat Laravel memanggil method `validate()` pada atribut `status`.
- Kegunaan: Memberi konteks kamar mana yang harus dicek dan penyewa mana yang sedang diedit pada `UpdatePenyewaRequest` (`new TanpaPenyewaAktifLainRule($this->input('kamar_id'), $penyewaId)`).
- Manfaat & Dampak: Menerima union type `int|string|null` pada `$kamarId` membuat rule ini toleran terhadap nilai mentah dari `$this->input('kamar_id')` tanpa memicu `TypeError` ketika input form masih berbentuk string angka atau kosong.

#### Baris 24-43: Guard clause, query eksistensi penyewa aktif lain, dan panggilan `$fail`
```php
    /**
     * Run the validation rule.
     */
    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        if ($value !== self::STATUS_AKTIF || empty($this->kamarId)) {
            return;
        }

        $otherActiveTenantExists = Penyewa::query()
            ->where('kamar_id', $this->kamarId)
            ->where('status', self::STATUS_AKTIF)
            ->when($this->penyewaId, fn ($query) => $query->where('id', '!=', $this->penyewaId))
            ->exists();

        if ($otherActiveTenantExists) {
            $fail('Kamar yang dipilih sudah diisi oleh penyewa aktif lain.');
        }
    }
}
```
- Arti: Melewati pengecekan jika status yang dikirim bukan `'aktif'` atau `kamar_id` kosong; jika statusnya `'aktif'`, jalankan query `EXISTS` ke tabel `penyewas` untuk mencari penyewa aktif lain pada kamar yang sama, dan gagalkan validasi bila ditemukan.
- Fungsi: Baris 29 menjadi jalur keluar cepat saat penyewa dinonaktifkan atau input kamar kosong (biar rule `required`/`exists` pada `kamar_id` yang menangani error kamar kosong). Baris 33 sampai 37 menyusun query Eloquent dengan `where('kamar_id', ...)`, `where('status', 'aktif')`, serta klausa kondisional `when($this->penyewaId, ...)` untuk mengecualikan baris penyewa yang sedang diperbarui (`id != $this->penyewaId`). Method `exists()` menghasilkan `SELECT EXISTS(...)` yang ringan tanpa perlu memuat seluruh model ke memori.
- Kegunaan: Mencegah satu kamar kos tercatat memiliki dua penyewa aktif sekaligus di tabel `penyewas`, bahkan jika suatu saat status di tabel `kamars` sempat tidak sinkron dengan tabel `penyewas`.
- Manfaat & Dampak: Berfungsi sebagai lapisan proteksi silang di luar `KamarTersediaRule` yang hanya melihat kolom `kamars.status`. Kalau klausa `when($this->penyewaId, ...)` dihapus atau `$penyewaId` lupa dioper saat update, seorang penyewa aktif yang sedang diedit akan mendeteksi dirinya sendiri sebagai "penyewa aktif lain" sehingga data pribadinya tidak bisa disimpan.

**Catatan Baris Kritis**
- Baris 36: Pengecualian `where('id', '!=', $this->penyewaId)` wajib menerima ID penyewa yang valid pada alur update; jika bernilai `null` atau `0`, kondisi `when()` bernilai falsy sehingga record penyewa sendiri ikut terhitung.
- Baris 33-37: Sama seperti `KamarTersediaRule`, pengecekan `exists()` ini berjalan di fase validasi sebelum transaksi penyimpanan. Konsistensi penuh pada trafik konkuren tetap memerlukan penguncian baris atau constraint di lapisan penyimpanan.

## `app/Rules/ValidGoogleMapsEmbed.php` (217 baris)

**Konteks File**
Custom rule keamanan ini dipasang di `App\Http\Controllers\Admin\SettingController` (baris 54) saat admin menyimpan kode embed peta Google Maps pada halaman pengaturan kos. Karena potongan HTML `<iframe>` yang disimpan akan dirender langsung ke halaman publik landing page, rule ini membedah input memakai `DOMDocument` dan `DOMXPath` untuk menolak tag berbahaya, komentar HTML tersembunyi, event handler XSS, maupun URL tujuan di luar Google Maps HTTPS. Pasangan sanitasi akhirnya ada di `App\Services\SanitizerService::sanitizeGoogleMapsEmbed` (dipanggil dari model `Setting`), sedangkan unit test lengkapnya tersedia di `tests/Unit/Rules/ValidGoogleMapsEmbedTest.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-41: Namespace, import ekstensi DOM, dan konstanta allowlist atribut serta tag
```php
<?php

namespace App\Rules;

use Closure;
use Illuminate\Contracts\Validation\ValidationRule;
use DOMDocument;
use DOMElement;
use DOMText;
use DOMComment;
use DOMXPath;

class ValidGoogleMapsEmbed implements ValidationRule
{
    /**
     * Allowed iframe attributes for styling, layout, and responsiveness.
     */
    private const ALLOWED_ATTRIBUTES = [
        'src',
        'width',
        'height',
        'style',
        'allowfullscreen',
        'loading',
        'referrerpolicy',
        'class',
        'id',
        'title',
        'frameborder'
    ];

    /**
     * Allowed HTML tag names in the parsed document structure.
     */
    private const ALLOWED_TAGS = [
        'html',
        'head',
        'meta',
        'body',
        'iframe'
    ];
```
- Arti: Mengimpor kelas parser DOM bawaan PHP lalu mendefinisikan dua daftar putih (allowlist) sebagai konstanta privat: sebelas nama atribut yang boleh muncul pada `<iframe>` dan lima nama tag HTML yang boleh ada di pohon DOM hasil parsing.
- Fungsi: `ALLOWED_ATTRIBUTES` membatasi atribut iframe hanya ke atribut presentasi/embed standar (seperti `src`, `width`, `height`, `loading`, `referrerpolicy`, dan `allowfullscreen`), sehingga atribut berbahaya seperti `onload`, `onerror`, `srcdoc`, atau `onclick` otomatis ditolak. `ALLOWED_TAGS` hanya mengizinkan kerangka pembungkus (`html`, `head`, `meta`, `body`) plus satu tag `iframe`. Catatan kecil pada baris 9 dan 10: `DOMText` dan `DOMComment` ikut diimpor meskipun tidak direferensikan langsung di badan kelas karena pengecekan teks dan komentar dilakukan lewat query XPath.
- Kegunaan: Menjadi aturan dasar keamanan saat admin menempelkan kode "Embed a map" dari Google Maps ke pengaturan aplikasi.
- Manfaat & Dampak: Pendekatan allowlist jauh lebih aman dibanding blacklist (sekadar memblokir `<script>` atau `onload`) karena atribut event handler HTML baru tidak akan pernah bisa lolos. Jika atribut `srcdoc` atau `onload` suatu hari ditambahkan ke `ALLOWED_ATTRIBUTES`, celah Stored XSS langsung terbuka di halaman landing.

#### Baris 43-61: Guard tipe string serta pengecekan awal tag pembuka dan penutup iframe
```php
    /**
     * Run the validation rule.
     *
     * @param  \Closure(string): \Illuminate\Translation\PotentiallyTranslatedString  $fail
     */
    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        if (!is_string($value)) {
            $fail('Format Google Maps Embed harus berupa teks.');
            return;
        }

        $trimmed = trim($value);

        // 1. Basic check for start and end tags to prevent simple bypasses
        if (!str_starts_with(strtolower($trimmed), '<iframe') || !str_ends_with(strtolower($trimmed), '</iframe>')) {
            $fail('Format Google Maps Embed harus diawali dengan <iframe dan diakhiri dengan </iframe>.');
            return;
        }
```
- Arti: Memastikan nilai input bertipe string, memangkas spasi pinggirnya, lalu memeriksa bahwa teks tersebut diawali `<iframe` dan diakhiri `</iframe>` tanpa memedulikan kapitalisasi huruf.
- Fungsi: Menjadi filter cepat tahap pertama sebelum membebani ekstensi `libxml`/`DOMDocument`. Penggunaan `strtolower()` memastikan variasi seperti `<IFRAME ...></IFRAME>` tetap masuk tahap parsing DOM.
- Kegunaan: Langsung menolak teks sembarangan seperti link pendek `https://maps.app.goo.gl/...` yang kadang keliru ditempel admin alih-alih kode embed HTML.
- Manfaat & Dampak: Memberi pesan error yang jelas dan langsung mengarahkan admin memperbaiki formatnya, sekaligus mencegah pemborosan memori parser DOM pada payload non-iframe.

#### Baris 63-78: Parsing HTML dengan `DOMDocument` dan isolasi error `libxml`
```php
        $dom = new DOMDocument();
        $previousLibxmlState = libxml_use_internal_errors(true);

        try {
            // Wrap in standard HTML structural elements to ensure proper DOM parsing
            $html = '<html><head><meta http-equiv="Content-Type" content="text/html; charset=utf-8"></head><body>' . $trimmed . '</body></html>';
            $loaded = $dom->loadHTML($html, LIBXML_HTML_NOIMPLIED | LIBXML_HTML_NODEFDTD);

            // Check for HTML parser warnings or errors (such as unclosed comments/tags)
            $errors = libxml_get_errors();
            libxml_clear_errors();

            if (!$loaded || count($errors) > 0) {
                $fail('Format HTML iframe tidak valid atau memiliki error parsing.');
                return;
            }
```
- Arti: Membuat instance `DOMDocument`, mengalihkan error `libxml` ke buffer internal agar tidak bocor sebagai PHP warning, membungkus input iframe ke dokumen HTML UTF-8 lengkap, memuatnya tanpa auto-DTD, lalu menolak jika parser mencatat satu error atau warning pun.
- Fungsi: `libxml_use_internal_errors(true)` mengembalikan status sebelumnya ke `$previousLibxmlState` untuk dipulihkan di blok `finally`. Pembungkus `<html><head><meta ... utf-8></head><body>...</body></html>` menjaga agar encoding UTF-8 terbaca benar dan struktur DOM konsisten ketika flag `LIBXML_HTML_NOIMPLIED | LIBXML_HTML_NODEFDTD` dipakai. `libxml_get_errors()` menangkap HTML cacat seperti tag tidak tertutup, kutip atribut rusak, atau komentar tidak lengkap, lalu `libxml_clear_errors()` mengosongkan buffer global.
- Kegunaan: Memastikan string embed yang dikirim benar-benar HTML terstruktur rapi dan bebas teknik mutasi HTML (mXSS) yang memanfaatkan perbedaan cara parser memperbaiki tag rusak.
- Manfaat & Dampak: Menolak setiap warning parser (`count($errors) > 0`) menutup trik penyusupan payload lewat markup setengah rusak. Jika `libxml_clear_errors()` dilewatkan, error dari request sebelumnya bisa menumpuk di memori proses PHP-FPM dan memengaruhi proses parsing XML/HTML lain.

#### Baris 80-118: Orkestrasi lima tahap pemeriksaan DOM dan pemulihan status `libxml`
```php
            // 2. Strict DOM Structure and Tag Validation
            if (!$this->validateDomStructure($dom, $fail)) {
                return;
            }

            $iframes = $dom->getElementsByTagName('iframe');
            if ($iframes->length !== 1) {
                $fail('Harus berisi tepat satu tag <iframe>.');
                return;
            }

            $iframe = $iframes->item(0);

            // 3. Prevent nested elements inside iframe
            if (!$this->validateIframeChildren($iframe, $fail)) {
                return;
            }

            // 4. Validate iframe attributes
            if (!$this->validateAttributes($iframe, $fail)) {
                return;
            }

            // 5. Validate the source URL
            $src = $iframe->getAttribute('src');
            if (!$src) {
                $fail('Iframe harus memiliki atribut src.');
                return;
            }

            if (!$this->validateUrl($src, $fail)) {
                return;
            }

        } finally {
            // Restore previous libxml error state to avoid global side effects
            libxml_use_internal_errors($previousLibxmlState);
        }
    }
```
- Arti: Menjalankan validasi secara bertahap mulai dari struktur dokumen, kepastian jumlah elemen `<iframe>` tepat satu, isi anak elemen iframe, seluruh atribut iframe, keberadaan atribut `src`, hingga keabsahan URL `src`, lalu selalu mengembalikan konfigurasi global `libxml` lewat blok `finally`.
- Fungsi: Setiap helper mengembalikan boolean; bila ada satu tahap yang gagal, `$fail` sudah terpanggil di dalam helper dan `validate()` langsung berhenti (fail-fast). Pengecekan `$iframes->length !== 1` menghalau input ganda seperti `<iframe ...></iframe><iframe ...></iframe>` yang lolos pengecekan awal/akhir di baris 58. Blok `finally` menjamin `libxml_use_internal_errors($previousLibxmlState)` tetap dieksekusi meskipun terjadi return dini atau exception tak terduga.
- Kegunaan: Memecah verifikasi embed peta menjadi pipeline berlapis yang gampang dibaca dan diuji satu per satu.
- Manfaat & Dampak: Pemisahan ke empat helper privat menjaga alur utama tetap linier dan ringkas. Tanpa blok `finally`, error handler `libxml` akan tetap tertinggal dalam mode internal setiap kali ada early return, yang bisa menyembunyikan warning sah di bagian kode lain (termasuk library PDF atau XML parser).

#### Baris 120-154: Helper `validateDomStructure()` untuk menyaring tag, komentar, dan teks luar
```php
    /**
     * Validate that only allowed elements, no HTML comments, and no text outside the iframe exist.
     */
    private function validateDomStructure(DOMDocument $dom, Closure $fail): bool
    {
        // Ensure no disallowed elements are present in the entire document
        $allElements = $dom->getElementsByTagName('*');
        foreach ($allElements as $element) {
            $tagName = strtolower($element->nodeName);
            if (!in_array($tagName, self::ALLOWED_TAGS, true)) {
                $fail("Tag HTML '{$element->nodeName}' tidak diperbolehkan.");
                return false;
            }
        }

        $xpath = new DOMXPath($dom);

        // Disallow any HTML comments to prevent potential obfuscation/bypass vectors
        $comments = $xpath->query('//comment()');
        if ($comments->length > 0) {
            $fail('Komentar HTML tidak diperbolehkan.');
            return false;
        }

        // Disallow any non-whitespace text directly outside of structural/iframe elements
        $bodyTexts = $xpath->query('//body/text()');
        foreach ($bodyTexts as $text) {
            if (trim($text->textContent) !== '') {
                $fail('Tidak diperbolehkan ada teks di luar tag iframe.');
                return false;
            }
        }

        return true;
    }
```
- Arti: Memeriksa seluruh node elemen di dokumen agar hanya memakai tag dari `ALLOWED_TAGS`, memakai XPath untuk melarang keberadaan komentar HTML di mana pun, dan menolak teks non-spasi yang menempel di dalam `<body>` di luar tag `<iframe>`.
- Fungsi: `getElementsByTagName('*')` menyapu setiap elemen (termasuk yang disisipkan di antara dua iframe seperti `<script>`, `<img>`, atau `<svg>`). Query XPath `//comment()` mendeteksi semua komentar `<!-- ... -->` yang kerap dipakai penyerang untuk mengaburkan tag berbahaya. Query `//body/text()` mengecek apakah ada teks bebas di antara atau di samping tag iframe; spasi dan baris baru diizinkan lewat `trim($text->textContent) !== ''`.
- Kegunaan: Menjamin markup yang disimpan di tabel `settings` murni berisi satu elemen `<iframe>` bersih tanpa sisipan HTML, komentar, maupun teks tambahan yang merusak tampilan landing page.
- Manfaat & Dampak: Pemakaian `in_array($tagName, self::ALLOWED_TAGS, true)` dengan mode strict dan `strtolower()` mencegah bypass kapitalisasi seperti `<ScRiPt>`. Jika pengecekan komentar atau `//body/text()` dihapus, admin atau penyerang bisa menyisipkan teks atau komentar tersembunyi di antara dua elemen (meski jumlah iframe dibatasi satu, komentar di dalam atau di luar iframe tetap berisiko disalahgunakan).

#### Baris 156-168: Helper `validateIframeChildren()` untuk menolak elemen HTML bersarang
```php
    /**
     * Ensure the iframe does not contain nested elements (e.g., fallback <script> tags).
     */
    private function validateIframeChildren(DOMElement $iframe, Closure $fail): bool
    {
        foreach ($iframe->childNodes as $child) {
            if ($child instanceof DOMElement) {
                $fail('Tag iframe tidak boleh berisi element HTML lain.');
                return false;
            }
        }
        return true;
    }
```
- Arti: Memeriksa setiap child node di dalam `<iframe ...>...</iframe>` dan langsung menggagalkan validasi jika ada node bertipe `DOMElement`.
- Fungsi: Mengiterasi `$iframe->childNodes` dan memakai `instanceof DOMElement` untuk menangkap elemen bersarang (misalnya `<iframe ...><iframe ...></iframe></iframe>` atau tag fallback HTML). Node teks biasa (seperti spasi atau teks fallback polos) masih dibiarkan lewat.
- Kegunaan: Memperkuat proteksi berlapis selain `validateDomStructure()`, terutama terhadap skenario penyisipan elemen `iframe` di dalam `iframe` atau markup tersembunyi di body iframe.
- Manfaat & Dampak: Meskipun `validateDomStructure()` sudah membatasi tag ke `ALLOWED_TAGS` dan baris 86 membatasi jumlah iframe jadi satu, pengecekan eksplisit ini mencegah adanya tag `head`/`body`/`meta` disisipkan secara aneh di dalam `<iframe>` (karena tag-tag itu ada di `ALLOWED_TAGS`).

#### Baris 170-185: Helper `validateAttributes()` untuk memfilter atribut dengan allowlist
```php
    /**
     * Validate iframe attributes against an allowlist and block event handlers.
     */
    private function validateAttributes(DOMElement $iframe, Closure $fail): bool
    {
        foreach ($iframe->attributes as $attr) {
            $attrName = strtolower($attr->nodeName);

            if (!in_array($attrName, self::ALLOWED_ATTRIBUTES, true)) {
                $fail("Atribut '{$attr->nodeName}' tidak diperbolehkan pada iframe.");
                return false;
            }
        }

        return true;
    }
```
- Arti: Menelusuri seluruh atribut yang menempel pada elemen `<iframe>` dan menolak atribut mana pun yang namanya tidak tercantum di `ALLOWED_ATTRIBUTES`.
- Fungsi: Membaca `$iframe->attributes`, menormalisasi nama atribut ke huruf kecil, lalu mencocokkannya dengan `in_array(..., true)`. Begitu satu atribut asing ditemukan (contoh `onload="alert(1)"`, `srcdoc="..."`, atau `data-custom`), validasi langsung berhenti dengan menyebutkan nama atribut yang ditolak.
- Kegunaan: Memblokir vektor XSS berbasis atribut HTML pada embed peta.
- Manfaat & Dampak: Menyebutkan nama atribut yang bermasalah di pesan error memudahkan admin paham kenapa kode embed buatannya ditolak (misalnya jika ada atribut baru hasil salinan editor lain).

#### Baris 187-217: Helper `validateUrl()` untuk memverifikasi HTTPS, domain Google, dan path `/maps/`
```php
    /**
     * Validate the source URL scheme, host, and path structure.
     */
    private function validateUrl(string $src, Closure $fail): bool
    {
        $parsedUrl = parse_url($src);
        if (!$parsedUrl || !isset($parsedUrl['host'])) {
            $fail('Atribut src pada iframe bukan merupakan tautan URL yang valid.');
            return false;
        }

        if (!isset($parsedUrl['scheme']) || strtolower($parsedUrl['scheme']) !== 'https') {
            $fail('Tautan src iframe harus menggunakan protokol HTTPS.');
            return false;
        }

        $host = strtolower($parsedUrl['host']);
        if (!preg_match('/^(.*\.)?google\.(com|co\.id)$/', $host)) {
            $fail('Tautan src iframe harus mengarah ke domain Google resmi (google.com atau google.co.id).');
            return false;
        }

        $path = isset($parsedUrl['path']) ? strtolower($parsedUrl['path']) : '';
        if (!str_starts_with($path, '/maps/')) {
            $fail('Tautan src iframe harus mengarah ke path Google Maps (/maps/...).');
            return false;
        }

        return true;
    }
}
```
- Arti: Memecah nilai atribut `src` memakai `parse_url()` lalu memverifikasi empat syarat secara berurutan: URL valid dan punya host, skema protokol wajib `https`, host harus domain utama atau subdomain `google.com` / `google.co.id`, serta path harus diawali `/maps/`.
- Fungsi: Pengecekan skema `'https'` otomatis memblokir `javascript:...`, `data:...`, `http://...`, dan URL protocol-relative (`//...`). Regex `/^(.*\.)?google\.(com|co\.id)$/` memastikan ujung host benar-benar `.google.com`, `google.com`, `.google.co.id`, atau `google.co.id` (sehingga `evilgoogle.com` dan `google.com.evil.com` sama-sama gagal). Pemeriksaan `str_starts_with($path, '/maps/')` mencegah penyematan layanan Google lain yang bukan peta.
- Kegunaan: Memastikan iframe di halaman publik `asri-boarding-house` hanya memuat konten peta resmi dari Google Maps lewat koneksi terenkripsi HTTPS, tanpa risiko mixed-content warning atau phishing frame dari situs asing.
- Manfaat & Dampak: Gabungan validasi skema, host anchored regex, dan awalan path menutup hampir semua teknik pengalihan iframe ke halaman berbahaya. Jika karakter anchor `^` atau `$` pada regex baris 204 terhapus, domain palsu seperti `google.com.attacker.tld` bisa langsung lolos.

**Catatan Baris Kritis**
- Baris 18-30: Konstanta `ALLOWED_ATTRIBUTES` masih mengizinkan atribut `style` untuk menampung `border:0;` bawaan embed Google Maps. Karena rule ini tidak memvalidasi isi CSS di dalam `style`, lapisan sanitasi tambahan di `SanitizerService::sanitizeGoogleMapsEmbed` tetap dibutuhkan saat menampilkan atau menyimpan embed.
- Baris 64 dan 114-117: Pengelolaan `libxml_use_internal_errors` harus tetap berada di pasangan `try ... finally` agar tidak menimbulkan efek samping global pada parser XML/HTML lain di seluruh aplikasi.
- Baris 198-213: Validasi protokol `https`, regex host `/^(.*\.)?google\.(com|co\.id)$/`, dan path `/maps/` merupakan garis pertahanan terakhir terhadap iframe phishing maupun eksekusi skema `javascript:`.

## `app/Policies/KeluhanPolicy.php` (22 baris)

**Konteks File**
Policy otorisasi ini ditemukan otomatis oleh fitur policy auto-discovery Laravel untuk model `App\Models\Keluhan`. Pemanggilnya adalah `App\Http\Controllers\Penyewa\KeluhanController` pada baris 106 (`$this->authorize('view', $keluhan)`) ketika pengguna membuka detail sebuah laporan keluhan. Cakupan unit test untuk keempat policy di folder `app/Policies` disatukan dalam `tests/Unit/PoliciesTest.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace, import model, dan deklarasi kelas policy
```php
<?php

namespace App\Policies;

use App\Models\User;
use App\Models\Keluhan;

class KeluhanPolicy
{
```
- Arti: Mendeklarasikan kelas `KeluhanPolicy` di namespace `App\Policies` dengan mengimpor model `User` dan `Keluhan`.
- Fungsi: Memenuhi konvensi penamaan auto-discovery Laravel (`App\Models\<Model>` dipetakan otomatis ke `App\Policies\<Model>Policy`), sehingga tidak perlu registrasi manual di `AppServiceProvider`.
- Kegunaan: Menjadi pusat aturan izin akses untuk resource keluhan penyewa.
- Manfaat & Dampak: Selama nama kelas dan namespace mengikuti konvensi ini, panggilan `$this->authorize('view', $keluhan)` di controller langsung menemukan kelas ini. Mengganti nama kelas tanpa mendaftarkannya secara eksplisit akan membuat otorisasi selalu menolak akses (HTTP 403).

#### Baris 10-22: Method `view()` untuk membatasi akses lihat detail keluhan
```php
    /**
     * Determine if the user can view the complaint.
     */
    public function view(User $user, Keluhan $keluhan): bool
    {
        if ($user->role === User::ROLE_ADMIN) {
            return true;
        }

        return $keluhan->penyewa?->user_id === $user->id;
    }
}
```
- Arti: Mengizinkan akses melihat keluhan jika pengguna berstatus admin, atau jika `user_id` milik relasi `penyewa` pada keluhan tersebut sama persis dengan `$user->id`.
- Fungsi: Mengecek `$user->role === User::ROLE_ADMIN` terlebih dahulu sebagai jalur pintas untuk admin. Jika bukan admin, operator null-safe `?->` menelusuri `$keluhan->penyewa` lalu membandingkan `user_id` secara ketat (`===`) terhadap `$user->id`. Apabila relasi `penyewa` bernilai `null` (data yatim/orphan), sisi kiri bernilai `null`, dan karena `$user->id` pada pengguna yang sudah login berupa integer non-null, hasilnya aman bernilai `false`.
- Kegunaan: Mencegah celah IDOR (Insecure Direct Object Reference) di portal penyewa sehingga seorang penghuni tidak bisa mengintip keluhan atau foto kerusakan milik penghuni lain hanya dengan mengganti angka ID di URL.
- Manfaat & Dampak: Pemakaian `===` dan `?->` sekaligus menghindari potensi error "Attempt to read property on null" maupun bug type juggling PHP. Jika baris otorisasi ini tidak dipanggil di controller atau syaratnya dilonggarkan, privasi data keluhan seluruh penghuni bisa terbaca oleh penyewa mana saja.

**Catatan Baris Kritis**
- Baris 15-19: Pengecekan role `User::ROLE_ADMIN` dan perbandingan kepemilikan `$keluhan->penyewa?->user_id === $user->id` menjadi satu-satunya penghalang IDOR pada endpoint detail keluhan. Jangan ubah perbandingan ketat `===` menjadi `==`.

## `app/Policies/PembayaranPolicy.php` (27 baris)

**Konteks File**
Policy ini otomatis terhubung ke model `App\Models\Pembayaran` dan dipanggil oleh `App\Http\Controllers\Penyewa\TagihanController` baris 77 (`$this->authorize('downloadNota', $pembayaran)`) sebelum server men-generate serta mengunduh PDF kuitansi/nota pembayaran. Unit test-nya berada di `tests/Unit/PoliciesTest.php`, mencakup skenario admin, pemilik nota, penyewa lain, dan user yang belum punya profil penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace, import model, dan deklarasi kelas policy
```php
<?php

namespace App\Policies;

use App\Models\User;
use App\Models\Pembayaran;

class PembayaranPolicy
{
```
- Arti: Mendefinisikan kelas `PembayaranPolicy` di namespace `App\Policies` dengan import `User` dan `Pembayaran`.
- Fungsi: Menghubungkan model `Pembayaran` secara otomatis ke sistem Gate/Policy Laravel lewat konvensi nama.
- Kegunaan: Menyediakan titik pemeriksaan hak akses terpusat khusus untuk dokumen transaksi pembayaran.
- Manfaat & Dampak: Menjaga logika kepemilikan nota terpisah dari logika pembuatan PDF di `TagihanController`.

#### Baris 10-27: Method `downloadNota()` untuk verifikasi kepemilikan nota pembayaran
```php
    /**
     * Determine if the user can download the invoice PDF of the payment.
     */
    public function downloadNota(User $user, Pembayaran $pembayaran): bool
    {
        if ($user->role === User::ROLE_ADMIN) {
            return true;
        }

        $penyewaId = $user->penyewa?->id;
        if (!$penyewaId) {
            return false;
        }

        return $pembayaran->tagihan?->penyewa_id === $penyewaId;
    }
}
```
- Arti: Memberi izin unduh nota PDF kepada admin, sedangkan untuk non-admin hanya diizinkan bila akunnya memang punya record `penyewa` dan `penyewa_id` pada tagihan milik pembayaran itu cocok dengan ID penyewa miliknya.
- Fungsi: Setelah shortcut admin di baris 15 sampai 17, baris 19 mengambil `$user->penyewa?->id`. Baris 20 sampai 22 secara eksplisit menolak pengguna yang belum terdaftar sebagai penyewa (`if (!$penyewaId) return false;`). Baris 24 menelusuri relasi `$pembayaran->tagihan?->penyewa_id` lalu membandingkannya secara ketat dengan `$penyewaId`.
- Kegunaan: Melindungi endpoint download nota PDF di `Penyewa\TagihanController` dari akses lintas penyewa maupun akses user biasa (misalnya akun yang baru mendaftar tetapi belum menjadi penghuni aktif).
- Manfaat & Dampak: Guard clause di baris 20 sampai 22 menutup celah perbandingan nilai kosong: tanpa guard itu, jika seorang user bukan penyewa (`$penyewaId === null`) mencoba mengakses data pembayaran yang tagihannya sudah terhapus atau hilang (`$pembayaran->tagihan?->penyewa_id === null`), ekspresi `null === null` akan menghasilkan `true` dan membocorkan nota ke orang yang tidak berhak.

**Catatan Baris Kritis**
- Baris 19-24: Guard `if (!$penyewaId) { return false; }` wajib dipertahankan sebelum membandingkan `$pembayaran->tagihan?->penyewa_id === $penyewaId` untuk mencegah celah perbandingan `null === null` ketika kedua relasi sama-sama kosong.

## `app/Policies/ReservasiPolicy.php` (50 baris)

**Konteks File**
Policy ini menjadi pengawal akses terlengkap di antara keempat policy karena mengatur empat aksi sekaligus pada model `App\Models\Reservasi`: melihat detail (`view`), mengirim/membaca chat reservasi (`chat`), membuat token pembayaran (`pay`), dan mengubah atau membatalkan reservasi (`update`). Pemanggilnya tersebar di tiga controller: `App\Http\Controllers\Penyewa\ReservasiController` (`view`, `update`, `chat`), `App\Http\Controllers\Api\ChatController` (`chat`), dan `App\Http\Controllers\Api\SnapTokenController` (`pay`). Pengujiannya tercatat di `tests/Unit/PoliciesTest.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace, import model, dan deklarasi kelas policy
```php
<?php

namespace App\Policies;

use App\Models\User;
use App\Models\Reservasi;

class ReservasiPolicy
{
```
- Arti: Mendeklarasikan kelas `ReservasiPolicy` untuk menangani pemeriksaan otorisasi model `Reservasi`.
- Fungsi: Terdaftar otomatis lewat auto-discovery Laravel sehingga bisa dipanggil lewat `$this->authorize(...)` maupun `Gate::authorize(...)`.
- Kegunaan: Menyatukan aturan izin reservasi yang dipakai bersama oleh halaman web portal penyewa dan endpoint JSON API (chat serta Midtrans Snap token).
- Manfaat & Dampak: Satu sumber kebenaran otorisasi menjamin tidak ada ketimpangan hak akses antara endpoint Blade dan endpoint API.

#### Baris 10-24: Method `view()` dan `chat()` yang terbuka untuk admin maupun pemilik
```php
    /**
     * Determine if the user can view the reservation.
     */
    public function view(User $user, Reservasi $reservasi): bool
    {
        return $user->role === User::ROLE_ADMIN || $this->isOwner($user, $reservasi);
    }

    /**
     * Determine if the user can chat in the reservation.
     */
    public function chat(User $user, Reservasi $reservasi): bool
    {
        return $user->role === User::ROLE_ADMIN || $this->isOwner($user, $reservasi);
    }
```
- Arti: Mengizinkan admin dan pengguna pemilik reservasi untuk melihat detail reservasi (`view`) serta berinteraksi di ruang chat reservasi (`chat`).
- Fungsi: Menggunakan evaluasi short-circuit operator `||`: jika `$user->role === User::ROLE_ADMIN` bernilai true, `isOwner()` tidak perlu dijalankan lagi; jika bukan admin, akses ditentukan oleh hasil `$this->isOwner($user, $reservasi)`.
- Kegunaan: `view` dipakai di `Penyewa\ReservasiController` baris 90, sedangkan `chat` dipakai di `Penyewa\ReservasiController` baris 325 serta `Api\ChatController` baris 21 dan 102 (untuk mengambil pesan dan mengirim balasan).
- Manfaat & Dampak: Admin bisa memantau detail reservasi dan membalas pesan calon penghuni di ruang chat yang sama, sementara calon penghuni lain tetap terblokir dari membaca percakapan maupun data reservasi yang bukan miliknya.

#### Baris 26-50: Method `pay()`, `update()`, dan helper privat `isOwner()`
```php
    /**
     * Determine if the user can pay the reservation.
     */
    public function pay(User $user, Reservasi $reservasi): bool
    {
        return $this->isOwner($user, $reservasi);
    }

    /**
     * Determine if the user can update (cancel) the reservation.
     */
    public function update(User $user, Reservasi $reservasi): bool
    {
        return $this->isOwner($user, $reservasi);
    }

    /**
     * Check if the user is the owner of the reservation.
     */
    private function isOwner(User $user, Reservasi $reservasi): bool
    {
        return $user->id === $reservasi->user_id;
    }
}
```
- Arti: Membatasi aksi pembayaran (`pay`) dan pembaruan/pembatalan mandiri (`update`) hanya untuk pemilik reservasi saja (tanpa pengecualian admin), dengan pengecekan kepemilikan dipusatkan di helper privat `isOwner()` yang membandingkan `$user->id === $reservasi->user_id`.
- Fungsi: Berbeda dengan `view()` dan `chat()`, kedua method ini sengaja tidak menyertakan syarat `$user->role === User::ROLE_ADMIN`. Helper `isOwner()` membandingkan langsung integer `$user->id` dengan kolom foreign key `$reservasi->user_id` tanpa perlu memuat relasi tambahan ke database.
- Kegunaan: `pay` dipanggil di `Api\SnapTokenController` baris 79 sebelum meminta Snap token Midtrans untuk pembayaran booking, sedangkan `update` dipanggil di `Penyewa\ReservasiController` baris 245 saat penyewa membatalkan reservasinya sendiri.
- Manfaat & Dampak: Pemisahan ini mencegah admin secara tidak sengaja memicu endpoint pembayaran online atau pembatalan sisi penyewa (admin punya alur konfirmasi/penolakan sendiri di panel admin). Pengecekan langsung `$reservasi->user_id` juga lebih hemat query dibanding harus melompat lewat relasi model.

**Catatan Baris Kritis**
- Baris 29-40: Sengaja tidak membuka akses `pay` dan `update` untuk `ROLE_ADMIN`. Menambahkan bypass admin pada `pay()` akan membiarkan akun admin membangkitkan Snap token pembayaran milik calon penyewa lewat API penyewa.
- Baris 47: Perbandingan `$user->id === $reservasi->user_id` mengandalkan kolom `user_id` di tabel `reservasis` bertipe integer yang konsisten dengan `$user->id` (cast integer Eloquent); kalau di lingkungan database tertentu driver mengembalikan string, perbandingan ketat bisa salah menolak pemilik asli kecuali cast model sudah benar.

## `app/Policies/TagihanPolicy.php` (34 baris)

**Konteks File**
Policy ini mengontrol hak akses terhadap model `App\Models\Tagihan` untuk dua tindakan: melihat detail tagihan (`view`) dan melakukan pembayaran online (`pay`). Pemanggil resminya ada di `App\Http\Controllers\Penyewa\TagihanController` baris 60 (`$this->authorize('view', $tagihan)`) dan `App\Http\Controllers\Api\SnapTokenController` baris 28 (`Gate::authorize('pay', $tagihan)`). Unit test-nya tergabung di `tests/Unit/PoliciesTest.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace, import model, dan deklarasi kelas policy
```php
<?php

namespace App\Policies;

use App\Models\User;
use App\Models\Tagihan;

class TagihanPolicy
{
```
- Arti: Mendeklarasikan `TagihanPolicy` di namespace `App\Policies` untuk model `Tagihan`.
- Fungsi: Terpetakan otomatis ke `App\Models\Tagihan` melalui auto-discovery Laravel.
- Kegunaan: Menjadi batas otorisasi bersama antara tampilan rincian tagihan di portal penyewa dan endpoint pembuatan Snap token pembayaran tagihan bulanan.
- Manfaat & Dampak: Menjaga aturan siapa yang boleh melihat dan siapa yang boleh membayar tagihan tetap seragam di web controller maupun API controller.

#### Baris 10-34: Method `view()`, `pay()`, dan helper privat `isOwner()`
```php
    /**
     * Determine if the user can view the tagihan.
     */
    public function view(User $user, Tagihan $tagihan): bool
    {
        return $user->role === User::ROLE_ADMIN || $this->isOwner($user, $tagihan);
    }

    /**
     * Determine if the user can pay the tagihan.
     */
    public function pay(User $user, Tagihan $tagihan): bool
    {
        return $this->isOwner($user, $tagihan);
    }

    /**
     * Check if the user is the owner of the tagihan.
     */
    private function isOwner(User $user, Tagihan $tagihan): bool
    {
        return $tagihan->penyewa?->user_id === $user->id;
    }
}
```
- Arti: Mengizinkan admin dan pemilik tagihan membuka detail tagihan (`view`), tetapi membatasi pembayaran (`pay`) khusus untuk penyewa pemilik tagihan tersebut lewat helper `isOwner()` yang mengecek `$tagihan->penyewa?->user_id === $user->id`.
- Fungsi: `view()` memakai logika OR antara role admin dan `isOwner()`, sementara `pay()` langsung mengembalikan `isOwner()`. Di dalam `isOwner()`, operator `?->` membaca relasi `penyewa` milik `Tagihan` secara aman lalu mencocokkan `user_id` terhadap `$user->id`. Karena `$user->id` pengguna terautentikasi selalu bernilai integer non-null, bila `$tagihan->penyewa` kosong maka `null === $user->id` tetap aman bernilai `false`.
- Kegunaan: Melindungi detail tagihan dari intipan penyewa lain di `Penyewa\TagihanController` serta mencegah penyewa lain (maupun admin) memicu transaksi Snap Midtrans untuk tagihan orang lain di `Api\SnapTokenController`.
- Manfaat & Dampak: Memakai pola yang sejalan dengan `ReservasiPolicy` (admin boleh melihat, hanya pemilik yang boleh membayar lewat jalur penyewa) sehingga alur pembayaran Midtrans dan pencatatan kas manual admin tidak saling tumpang tindih. Jika `isOwner()` tidak mengecek relasi `penyewa` dengan benar, satu penyewa bisa membayar atau melihat riwayat tunggakan penghuni kamar sebelah.

**Catatan Baris Kritis**
- Baris 21-24: Pembatasan `pay()` khusus untuk pemilik menjaga agar permintaan Snap token Midtrans di `Api\SnapTokenController` hanya bisa dipicu oleh pemilik tagihan yang sah.
- Baris 31: Ekspresi `$tagihan->penyewa?->user_id === $user->id` memicu lazy loading relasi `penyewa` jika controller belum melakukan eager load (`$tagihan->load('penyewa')`); itu tidak bermasalah untuk pengecekan tunggal per halaman detail, tetapi bisa menimbulkan query N+1 kalau suatu saat policy ini dipanggil di dalam loop daftar banyak tagihan.
