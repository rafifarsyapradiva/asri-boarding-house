# Bedah kode folder `bootstrap/`

Folder `bootstrap/` di `asri-boarding-house` hanya berisi dua file PHP yang ditulis langsung oleh developer, yaitu `bootstrap/app.php` (54 baris) dan `bootstrap/providers.php` (7 baris). Subfolder `bootstrap/cache/` memang sengaja tidak dibedah di sini karena isinya adalah berkas manifest otomatis hasil kompilasi Laravel dan Composer. Meski jumlah filenya sedikit, semua request HTTP dan perintah Artisan masuk lewat dua file ini dulu sebelum sampai ke rute atau controller.

---

## `bootstrap/app.php` (54 baris)

**Konteks File**
File ini menjadi pusat perakitan aplikasi Laravel 12 yang dipanggil oleh `public/index.php` (untuk web/API) dan skrip `artisan` (untuk CLI/cron). Di Laravel 12, pengaturan rute, middleware, event discovery, dan exception handler disatukan ke sini menggantikan `Http/Kernel.php`, `Console/Kernel.php`, dan `Exceptions/Handler.php` pada versi lama.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Pembuka PHP dan import class inti
```php
<?php

use App\Services\Auth\PortalRedirectResolver;
use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Foundation\Configuration\Middleware;
use Illuminate\Http\Request;
```
- Arti: Baris 1 menandai awal kode PHP. Baris 3-7 mengimpor lima class yang akan dipakai untuk menyusun konfigurasi booting aplikasi, mulai dari builder utama `Application`, pengatur middleware, pengatur error, objek `Request`, sampai resolver pengalihan portal milik proyek sendiri.
- Fungsi: PHP mendaftarkan alias nama class singkat supaya di bawah kita cukup menulis `Application::configure(...)` atau `PortalRedirectResolver::class` tanpa mengetik namespace panjang berulang kali.
- Kegunaan: Mempersiapkan semua tipe data yang dipakai dalam closure `withMiddleware()` dan `withExceptions()` agar type-hinting bekerja dan IDE maupun runtime PHP mengenali class yang dimaksud.
- Manfaat & Dampak: Import yang rapi membuat dependensi booting langsung terbaca dari baris paling atas. Kalau satu baris `use` ini hilang, khususnya `PortalRedirectResolver` atau `Request`, aplikasi akan langsung melempar `Class not found` atau mismatch tipe argumen saat middleware redirect dieksekusi.

#### Baris 9-15: Inisialisasi aplikasi dan pendaftaran jalur routing
```php
return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        api: __DIR__.'/../routes/api.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
```
- Arti: Baris 9 memulai pembuatan objek aplikasi Laravel dengan lokasi folder akar satu tingkat di atas `bootstrap/`. Baris 10-15 menyambungkan tiga file rute utama proyek ditambah satu jalur cek kesehatan aplikasi di `/up`.
- Fungsi: `Application::configure()` membuat builder konfigurasi sambil menyalakan kernel HTTP/Console serta pemindaian command di `app/Console/Commands/` secara otomatis. Method `withRouting()` mengikat `web.php` ke grup middleware `web` (session, cookie, CSRF), mengikat `api.php` ke grup `api` dengan awalan URL `/api`, memuat jadwal cron dari `console.php`, dan mendaftarkan endpoint `GET /up` yang memicu event `DiagnosingHealth`.
- Kegunaan: Menjadi pintu masuk seluruh halaman landing kos, panel admin, portal penyewa, webhook Midtrans, live chat tamu, serta 9 jadwal cron harian/bulanan Asri Boarding House. Endpoint `/up` dipakai untuk mengecek apakah aplikasi hidup walau sedang mode maintenance.
- Manfaat & Dampak: Memisahkan rute web, api, dan console membuat setiap jalur mendapat lapisan middleware yang tepat sejak awal. Jika baris `api:` terhapus, webhook pembayaran Midtrans dan API live chat tamu langsung 404; jika `commands:` dihapus, seluruh penagihan bulanan otomatis dan pembatalan reservasi kedaluwarsa berhenti jalan.

#### Baris 16-22: Pendaftaran alias middleware kustom proyek
```php
    ->withMiddleware(function (Middleware $middleware): void {
        $middleware->alias([
            'ensure.profile.complete' => \App\Http\Middleware\EnsureProfileIsComplete::class,
            'role' => \App\Http\Middleware\RoleMiddleware::class,
            'ensure.tenant.active' => \App\Http\Middleware\EnsureTenantIsActive::class,
            'ensure.password.changed' => \App\Http\Middleware\EnsurePasswordChanged::class,
        ]);
```
- Arti: Membuka blok konfigurasi middleware global lalu memberi nama panggilan singkat untuk empat middleware buatan proyek sendiri.
- Fungsi: Laravel menyimpan pemetaan string alias ke nama class lengkap di dalam router. Begitu `routes/web.php` menuliskan `->middleware('role:admin')` atau `ensure.tenant.active`, router langsung tahu class mana yang harus diinstansiasi dari container.
- Kegunaan: Menjaga akses berlapis di proyek ini: `role` memisahkan admin dan penyewa, `ensure.profile.complete` menahan penyewa yang belum melengkapi NIK/no HP agar ke `/profil/complete`, `ensure.tenant.active` membatasi akses tagihan dan nota hanya bagi penghuni aktif, dan `ensure.password.changed` memaksa ganti password bawaan saat akun dibuatkan manual oleh admin.
- Manfaat & Dampak: Rute di `routes/web.php` jadi jauh lebih singkat dibaca dan konsisten dipakai ulang di banyak grup rute. Kalau salah satu alias ini salah ketik atau dihapus, Laravel langsung melempar `BindingResolutionException` (Target class does not exist) di setiap request yang melewati grup rute terkait.

#### Baris 24-30: Pengaturan redirect dinamis untuk tamu dan user login
```php
        $middleware->redirectGuestsTo(
            fn (Request $request) => app(PortalRedirectResolver::class)->resolveGuestRedirect($request)
        );

        $middleware->redirectUsersTo(
            fn (Request $request) => app(PortalRedirectResolver::class)->resolveAuthenticatedRedirect($request)
        );
```
- Arti: Mengatur tujuan lemparan ketika tamu mengakses halaman terkunci (`redirectGuestsTo`) dan ketika user yang sudah login membuka halaman login/register (`redirectUsersTo`), dengan menyerahkan keputusannya ke `PortalRedirectResolver`.
- Fungsi: Laravel mengeksekusi closure di baris 25 saat middleware `auth` menolak pengunjung belum login, dan menjalankan closure di baris 29 saat middleware `guest` mendeteksi sesi sudah login. Pemanggilan `app(PortalRedirectResolver::class)` mengambil instance resolver dari service container di waktu request berjalan.
- Kegunaan: Proyek ini punya tiga portal login terpisah (`/admin/login`, `/penyewa/login`, `/reservasi/login`). Kalau tamu nyelonong ke `/admin/kamar`, resolver mengarahkan ke `admin.login`; kalau ke `/penyewa/dashboard`, diarahkan ke `penyewa.login`. Sebaliknya, jika user login nyasar ke portal login role lain, `resolveAuthenticatedRedirect()` menangani pengalihan atau logout aman sesuai aturan portal.
- Manfaat & Dampak: Logika pemisahan tiga portal tidak berserakan di file rute atau middleware bawaan. Jika kedua blok ini dihapus, Laravel akan kembali ke perilaku standar yang melempar semua tamu ke satu rute `login` saja dan berpotensi memicu loop redirect pada akun lintas role.

#### Baris 32-42: Pengecualian CSRF, enkripsi cookie, dan trust proxies
```php
        $middleware->validateCsrfTokens(except: [
            'api/midtrans/callback',
            'api/midtrans/callback-reservasi',
        ]);

        $middleware->encryptCookies(except: [
            'guest_chat_token',
        ]);

        $middleware->trustProxies(at: '*');
    })
```
- Arti: Baris 32-35 meloloskan dua alamat callback Midtrans dari pemeriksaan token CSRF. Baris 37-39 membiarkan cookie `guest_chat_token` disimpan dalam bentuk teks mentah tanpa dienkripsi Laravel, lalu baris 41 memberi tahu aplikasi agar memercayai header penerusan dari proxy mana pun.
- Fungsi: Middleware `VerifyCsrfToken` melewati validasi token `_token` untuk dua URI Midtrans tersebut. Middleware `EncryptCookies` tidak ikut mengenkripsi atau mendekripsi cookie `guest_chat_token` saat request masuk maupun response keluar. Sementara `trustProxies(at: '*')` membuat objek `Request` membaca header `X-Forwarded-For`, `X-Forwarded-Host`, dan `X-Forwarded-Proto` sebagai informasi koneksi yang sah.
- Kegunaan: Menjaga webhook server-to-server Midtrans tidak tertolak error 419, membuat JavaScript di `resources/js/components/guest-chat.js` bisa membaca dan menyinkronkan UUID `guest_chat_token` antara `document.cookie` dan `localStorage`, serta memastikan URL HTTPS dan IP pengunjung tetap akurat saat aplikasi berada di balik reverse proxy, Cloudflare, atau tunnel ngrok.
- Manfaat & Dampak: Bila pengecualian `guest_chat_token` dihapus, Laravel akan menganggap cookie mentah buatan browser tidak valid lalu membuangnya, sehingga `GuestChatApiController::extractToken()` gagal melacak thread obrolan tamu. Tanpa `trustProxies`, link signed URL atau redirect HTTPS di belakang reverse proxy bisa salah menghasilkan skema `http://`.

#### Baris 43-45: Pemindaian otomatis listener event
```php
    ->withEvents(discover: [
        __DIR__.'/../app/Listeners',
    ])
```
- Arti: Menginstruksikan Laravel untuk mencari semua class listener secara otomatis di dalam folder `app/Listeners`.
- Fungsi: Saat booting (atau saat menjalankan `php artisan event:cache`), framework memakai Reflection PHP untuk membaca method publik `handle` atau `handle*` di folder tersebut, melihat tipe event pada parameter pertamanya, lalu mengikat listener ke event yang bersangkutan.
- Kegunaan: Menghubungkan 11 domain event proyek (seperti `TagihanDibuat`, `ReservasiDibayar`, `PembayaranCashDikonfirmasi`, `KeluhanDibuat`) ke 11 listener notifikasi/transisi plus `NotifikasiKhususSubscriber` tanpa perlu menulis array `$listen` manual.
- Manfaat & Dampak: Menambah listener baru cukup dengan membuat class di `app/Listeners/` dan memberi type-hint event yang benar. Jika direktori ini diganti atau dihapus sambil mematikan discovery, seluruh pengiriman WA/Email otomatis, audit log `notifikasi_khusus`, dan transisi penyewa setelah bayar tidak akan terpicu.

#### Baris 46-54: Penanganan kustom error 419 dan pembuatan instance aplikasi
```php
    ->withExceptions(function (Exceptions $exceptions): void {
        $exceptions->render(function (\Symfony\Component\HttpKernel\Exception\HttpException $e, Request $request) {
            if ($e->getStatusCode() === 419) {
                return redirect()->back()
                    ->withInput($request->except('_token'))
                    ->withErrors(['email' => 'Sesi keamanan halaman telah habis karena dibiarkan terlalu lama. Silakan coba tekan tombol login lagi.']);
            }
        });
    })->create();
```
- Arti: Mendaftarkan penangkap error khusus untuk `HttpException` dengan kode status 419 (CSRF expired), lalu menutup rangkaian konfigurasi dengan `->create()` agar objek aplikasi final dikembalikan.
- Fungsi: Saat terjadi 419, handler tidak membiarkan Laravel merender halaman kosong "419 Page Expired". Sebagai gantinya, user langsung diarahkan balik ke halaman sebelumnya (`redirect()->back()`) sambil menyimpan ulang seluruh input form kecuali `_token` yang sudah basi, dan menyisipkan pesan ramah bahasa Indonesia ke bag error `email`. Untuk status HTTP selain 419, closure tidak mengembalikan apa-apa sehingga Laravel melanjutkan penanganan error standar. Di akhir baris 54, `create()` mengembalikan objek `Illuminate\Foundation\Application`.
- Kegunaan: Menangani kasus umum calon penyewa atau admin yang membuka halaman login lalu membiarkannya terbuka terlalu lama sampai session/CSRF kedaluwarsa, supaya mereka tidak bingung melihat layar error hitam/abu-abu bawaan framework.
- Manfaat & Dampak: Pengalaman login jadi jauh lebih nyaman tanpa mengorbankan proteksi CSRF karena `except('_token')` memaksa browser memakai token CSRF baru hasil reload halaman. Jika `except('_token')` dibuang, input lama bisa membawa token basi kembali; jika seluruh blok `withExceptions` dihapus, pengguna akan mentok di layar 419 mentah.

**Catatan Baris Kritis**
- Baris 32-35: Pengecualian CSRF pada dua webhook Midtrans wajib tetap berpasangan dengan middleware `VerifyMidtransSignature` di `routes/api.php`. Jangan pernah menambahkan endpoint form browser ke array `except` ini.
- Baris 37-39: Karena `guest_chat_token` sengaja tidak dienkripsi, server tidak boleh menyimpan data sensitif di dalam cookie tersebut; saat ini isinya memang hanya token acak UUID yang di-hash SHA-256 di sisi server.
- Baris 41: `trustProxies(at: '*')` memercayai semua sumber header `X-Forwarded-*`. Di server production yang menerima trafik langsung tanpa firewall/proxy di depan, pengaturan ini berisiko dimanfaatkan untuk memalsukan IP pada rate limiter, sehingga idealnya dipersempit ke daftar IP proxy tepercaya.

---

## `bootstrap/providers.php` (7 baris)

**Konteks File**
File ini dipanggil otomatis oleh `Application::configure()` untuk mengetahui daftar service provider buatan proyek yang harus diregistrasikan saat fase booting Laravel, melengkapi provider bawaan framework dan package Composer.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Deklarasi daftar service provider aplikasi
```php
<?php

use App\Providers\AppServiceProvider;

return [
    AppServiceProvider::class,
];
```
- Arti: Mengimpor `AppServiceProvider` lalu mengembalikan array berisi satu class provider tersebut.
- Fungsi: Saat kernel Laravel menjalankan fase `RegisterProviders`, framework membaca array ini dan memanggil method `register()` serta `boot()` milik `App\Providers\AppServiceProvider` pada setiap siklus hidup aplikasi.
- Kegunaan: Mengaktifkan seluruh konfigurasi kustom `asri-boarding-house` yang berpusat di `AppServiceProvider`, yakni binding `PdfGeneratorInterface` ke `DompdfGenerator`, pendaftaran 5 model observer (`Penyewa`, `Fasilitas`, `Kamar`, `Pengeluaran`, `Setting`), rate limiter `guest_chat_limiter`, serta injeksi pengaturan konten CMS lewat `LayoutSettingComposer`.
- Manfaat & Dampak: Semua provider kustom proyek terdaftar di satu tempat yang jelas dan bisa di-cache ke `bootstrap/cache/services.php`. Jika baris `AppServiceProvider::class` terhapus, cetak PDF langsung rusak karena interface tidak terikat, cache landing tidak pernah ter-invalidate saat admin mengubah data, rate limiter guest chat gagal dikenali, dan tampilan layout kehilangan variabel setting CMS.

**Catatan Baris Kritis**
- Baris 6: Menghapus `AppServiceProvider::class` dari array ini akan memutus 5 observer cache, rate limiter `guest_chat_limiter`, dan view composer layout sekaligus di seluruh aplikasi.
