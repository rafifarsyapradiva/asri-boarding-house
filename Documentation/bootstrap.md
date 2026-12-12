# Bedah folder `bootstrap/` Asri Boarding House

Folder `bootstrap/` di proyek Laravel 12 (`12.61.0`) ini cuma punya dua file PHP inti dan satu subfolder `cache/`, tapi seluruh aplikasi mulai jalan dari sini. Setiap kali ada orang buka halaman landing kos, Midtrans menembak webhook, atau cron tengah malam menjalankan `php artisan schedule:run`, semuanya pasti melewati `bootstrap/app.php` dulu sebelum menyentuh controller, model, atau database.

Buat yang masih kebawa kebiasaan Laravel versi 10 ke bawah, struktur di sini agak berbeda. File `app/Http/Kernel.php`, `app/Console/Kernel.php`, `app/Exceptions/Handler.php`, `RouteServiceProvider`, sampai `EventServiceProvider` sudah tidak dipakai lagi di folder `app/`. Seluruh urusan penyambungan rute, middleware, event discovery, dan penanganan error sekarang dipusatkan ke satu file saja, yaitu `bootstrap/app.php`.

## Daftar isi folder `bootstrap/`

Di workspace lokal sekarang, isi lengkap folder `bootstrap/` terdiri dari file-file berikut:

```text
bootstrap/
├── app.php             (54 baris)  Titik rakit aplikasi: routing, middleware, event discovery, exception 419
├── providers.php       (7 baris)   Daftar service provider buatan proyek (AppServiceProvider)
└── cache/
    ├── .gitignore      (2 baris)   Menjaga folder cache/ tetap ada di Git sambil mengabaikan semua file .php
    ├── packages.php    (62 baris)  Manifest auto-discovery 8 package Composer dari vendor/
    └── services.php    (271 baris) Manifest 32 service provider (15 eager, 17 deferred) hasil kompilasi Laravel
```

Di server production yang sudah menjalankan `php artisan optimize`, folder `bootstrap/cache/` bakal bertambah beberapa file lagi: `config.php`, `routes-v7.php`, dan `events.php`. Di mesin lokal XAMPP ketiga file itu memang sengaja tidak ada supaya setiap perubahan di `.env`, `config/`, `routes/`, atau `app/Listeners/` langsung terasa begitu browser di-refresh.

## Fungsi dan peran tiap file

### `bootstrap/app.php`

Semua urusan booting aplikasi dirakit di file ini. Baris pertamanya memanggil `Application::configure(basePath: dirname(__DIR__))`, yang membuat instance `Illuminate\Foundation\Application` dengan root proyek satu tingkat di atas `bootstrap/`. Di balik layar, `configure()` juga langsung menyalakan empat hal bawaan Laravel 12 tanpa perlu kita tulis manual: mendaftarkan HTTP dan Console Kernel (`withKernels()`), mengaktifkan layanan event (`withEvents()`), memindai command Artisan di `app/Console/Commands/` (`withCommands()`), serta menunjuk `bootstrap/providers.php` sebagai daftar provider proyek (`withProviders()`).

Setelah `configure()`, proyek merangkai empat blok konfigurasi kustom sebelum memanggil `->create()`.

Blok `->withRouting(...)` memetakan semua jalur masuk aplikasi:
- `web: __DIR__.'/../routes/web.php'` memuat rute halaman publik, portal login, panel admin, dan portal penyewa dengan grup middleware `web` (session, cookie, CSRF).
- `api: __DIR__.'/../routes/api.php'` memuat endpoint webhook Midtrans, cek ketersediaan kamar, dan API live chat tamu dengan grup middleware `api` serta prefix URL otomatis `/api`.
- `commands: __DIR__.'/../routes/console.php'` mendaftarkan command closure `inspire` sekaligus sembilan jadwal cron `Schedule::command(...)` dengan timezone `Asia/Jakarta` (generate tagihan bulanan, proses denda, pengingat kontrak habis, pembatalan reservasi kedaluwarsa, sampai bersih-bersih log dan session).
- `health: '/up'` membuka endpoint health check bawaan Laravel di `GET /up`. Saat diakses, endpoint ini memicu event `DiagnosingHealth` lalu mengembalikan halaman status HTTP `200` (atau `500` bila terjadi exception). Selain itu, Laravel otomatis mengecualikan `/up` dari middleware `PreventRequestsDuringMaintenance`, jadi tool monitoring tetap dapat balasan walau aplikasi sedang masuk mode `php artisan down`.

Urusan middleware ditangani di blok `->withMiddleware(...)`. Di sini proyek memasang lima aturan yang langsung terasa ke jalannya aplikasi sehari-hari:

1. Pendaftaran empat alias middleware di `$middleware->alias([...])` agar bisa dipakai singkat di `routes/web.php`:
   - `ensure.profile.complete` mengarah ke `App\Http\Middleware\EnsureProfileIsComplete`. Middleware ini mencegat akun `penyewa` yang data profilnya belum lengkap lalu membelokkannya ke `profil.complete`, kecuali untuk delapan rute profil dan logout.
   - `role` mengarah ke `App\Http\Middleware\RoleMiddleware`. Tugasnya mengecek role user yang login; kalau belum login dibalas `401` (JSON) atau redirect ke `login`, kalau role-nya tidak cocok langsung ditolak `403`.
   - `ensure.tenant.active` mengarah ke `App\Http\Middleware\EnsureTenantIsActive`. Halaman khusus penghuni aktif (seperti dashboard penyewa, tagihan, cetak nota, dan generate token bayar tagihan) dijaga di sini; penyewa yang masih status reservasi pending/DP akan dilempar ke `penyewa.reservasi.dashboard`.
   - `ensure.password.changed` mengarah ke `App\Http\Middleware\EnsurePasswordChanged`. Kalau kolom `require_password_change` bernilai true, admin dipaksa ke `admin.force-change-password` dan penyewa diarahkan ke `profile.edit` tab password sebelum boleh membuka fitur lain.
2. Pengalihan tamu dan user login lewat `redirectGuestsTo()` dan `redirectUsersTo()`. Keduanya diserahkan ke `App\Services\Auth\PortalRedirectResolver` (di-resolve lewat service container `app(...)`). Jadi saat tamu belum login mencoba membuka `/admin/*`, dia otomatis dilempar ke `admin.login`; kalau membuka `/penyewa/*` diarahkan ke `penyewa.login`; sisanya ke `reservasi.login`. Sebaliknya, ketika user yang sudah login malah membuka halaman login, `resolveAuthenticatedRedirect()` mengecek apakah role-nya cocok dengan portal itu. Kalau cocok, langsung masuk ke dashboard masing-masing. Kalau nyasar ke portal login role lain (misalnya penyewa buka `/admin/login`), resolver justru melakukan logout plus invalidate session agar dia bisa masuk memakai akun portal yang benar.
3. Pengecualian CSRF lewat `validateCsrfTokens(except: ['api/midtrans/callback', 'api/midtrans/callback-reservasi'])`. Kedua endpoint itu menerima POST server-to-server dari Midtrans yang jelas tidak membawa token CSRF browser. Grup middleware `api` sebenarnya memang tidak menjalankan validasi CSRF secara default, tetapi pendaftaran pengecualian ini menjadi lapis pengaman tambahan agar webhook Midtrans tidak pernah terganjal error 419; urusan keaslian payload ditangani oleh verifikasi hash SHA-512 di `VerifyMidtransSignature` dan controller callback.
4. Pengecualian enkripsi cookie lewat `encryptCookies(except: ['guest_chat_token'])`. Secara bawaan Laravel mengenkripsi semua cookie, sedangkan widget live chat di `resources/js/components/guest-chat.js` membaca dan menyinkronkan token UUID `guest_chat_token` secara plain text antara `document.cookie` dan `localStorage`. Kalau cookie ini ikut dienkripsi atau ditolak karena tidak terenkripsi, `GuestChatApiController::extractToken()` dan rate limiter `guest_chat_limiter` di `AppServiceProvider` bakal gagal membaca token asli yang perlu di-hash SHA-256 ke tabel `guest_chat_threads`.
5. `trustProxies(at: '*')` membuat Laravel memercayai header `X-Forwarded-*` dari reverse proxy, load balancer, Cloudflare, atau tunnel lokal seperti ngrok. Pengaturan ini menjaga deteksi protokol HTTPS, host URL, dan alamat IP pengunjung tetap akurat saat aplikasi berada di balik proxy.

Untuk urusan event, blok `->withEvents(discover: [__DIR__.'/../app/Listeners'])` menyuruh `EventServiceProvider` bawaan Laravel memindai seluruh file di `app/Listeners/`. Cara kerjanya memakai PHP Reflection: setiap method publik bernama `handle`, `handle*`, atau `__invoke` yang parameter pertamanya punya type-hint class event akan otomatis didaftarkan ke event tersebut. Di proyek ini, pemindaian tersebut menangkap 11 listener individual (seperti `HandleTagihanDibuat`, `HandleReservasiDibayar`, sampai `ProsesTransisiPenyewa`) plus 10 method `handle*` di dalam `NotifikasiKhususSubscriber`, yang totalnya menempel ke 11 domain event `App\Events\*` dan `Illuminate\Auth\Events\Registered`. Secara default Laravel 12 sebenarnya sudah memindai `app/Listeners`, tapi menuliskannya terang-terangan di `bootstrap/app.php` membuat lokasi discovery langsung kelihatan saat orang membaca file konfigurasi.

Sementara itu, blok `->withExceptions(...)` mendaftarkan renderer kustom untuk `Symfony\Component\HttpKernel\Exception\HttpException`. Kalau muncul status `419` (CSRF token kedaluwarsa karena halaman kelamaan dibiarkan), user langsung dilempar balik (`redirect()->back()`) ketimbang mentok di halaman bawaan "419 Page Expired". Input form tetap dipertahankan kecuali `_token`, dan pesan error disisipkan ke key `email`: `"Sesi keamanan halaman telah habis karena dibiarkan terlalu lama. Silakan coba tekan tombol login lagi."`.

Di ujung rantai, `->create()` mengembalikan objek `Application` yang sudah terkonfigurasi ke file pemanggil. Saat `bootstrap/app.php` selesai dijalankan, file rute, config, dan service provider proyek sebenarnya belum dieksekusi; semuanya baru dicatat sebagai callback dan baru jalan begitu kernel mulai melakukan bootstrap.

### `bootstrap/providers.php`

Isi file ini pendek sekali, cuma tujuh baris yang mengembalikan array berisi satu class:

```php
return [
    AppServiceProvider::class,
];
```

Setiap kali kita membuat service provider baru milik proyek (misalnya lewat `php artisan make:provider`), namanya didaftarkan ke array ini. Saat fase `RegisterProviders` berjalan, Laravel menggabungkan daftar di `bootstrap/providers.php` dengan 23 provider inti framework dan provider dari package pihak ketiga.

Di proyek Asri Boarding House, seluruh inisialisasi aplikasi memang dikumpulkan di satu provider yaitu `App\Providers\AppServiceProvider`, yang bertugas:
- Mengikat interface `PdfGeneratorInterface` ke implementasi singleton `DompdfGenerator` di method `register()`.
- Mendaftarkan 5 model observer (`PenyewaObserver`, `FasilitasObserver`, `KamarObserver`, `PengeluaranObserver`, `SettingObserver`) di `boot()` untuk urusan invalidasi cache dan sinkronisasi status kamar.
- Mendaftarkan rate limiter `guest_chat_limiter` (admin bebas limit, pengunjung dibatasi sesuai `config('services.chat.guest_limit', 30)` per menit berdasarkan hash SHA-256 token chat atau IP).
- Memasang `LayoutSettingComposer` pada sembilan pola view Blade (`layouts.landing`, `layouts.navigation-landing`, `layouts.guest`, `layouts.navigation`, `layouts.app`, `layouts.admin-sidebar`, `landing.*`, `penyewa.*`, `auth.*`) agar data CMS kos tersedia otomatis di layout.

### `bootstrap/cache/` dan seluruh isinya

Folder `bootstrap/cache/` adalah tempat Laravel menyimpan file PHP hasil kompilasi metadata booting supaya framework tidak perlu mengulang kerja berat yang sama di setiap request.

File `.gitignore` di dalamnya cuma berisi dua baris (`*` dan `!.gitignore`), dan `.gitignore` di root proyek ikut menguncinya lewat aturan `/bootstrap/cache/*.php` serta `!/bootstrap/cache/.gitignore`. Dengan begitu, folder `bootstrap/cache/` selalu ikut terbawa saat repo di-clone tanpa pernah menyeret file `.php` hasil generate mesin lokal ke commit Git.

Dua file cache yang hampir selalu ada di sini adalah `packages.php` dan `services.php`.

Perintah `php artisan package:discover` yang menghasilkan `bootstrap/cache/packages.php` (jalan otomatis setiap kali kamu menjalankan `composer install`, `composer update`, atau `composer dump-autoload` lewat hook `post-autoload-dump` di `composer.json`). Laravel membaca `vendor/composer/installed.json`, mengumpulkan package yang mendeklarasikan blok `extra.laravel`, lalu menyimpannya sebagai array PHP datar. Di repo lokal sekarang, ada delapan package yang tercatat di sana:
- Package runtime dan dependensi transitif: `laravel/socialite` (mendaftarkan `SocialiteServiceProvider` beserta alias facade `Socialite`), `laravel/tinker`, `nesbot/carbon`, dan `nunomaduro/termwind`.
- Package khusus development (`require-dev` di `composer.json`): `laravel/breeze`, `laravel/pail`, `laravel/sail`, dan `nunomaduro/collision`.

Sementara itu, `Illuminate\Foundation\ProviderRepository` menyusun `bootstrap/cache/services.php` secara otomatis waktu aplikasi pertama kali menyala atau ketika daftar provider berubah. Isinya berupa manifest dari seluruh 32 service provider yang aktif di lokal sekarang: 23 provider bawaan `Illuminate\*`, 8 provider package dari `packages.php`, dan 1 `App\Providers\AppServiceProvider`. Supaya booting tetap ringan, Laravel memecah 32 provider tadi ke dalam empat bagian:
- `providers`: daftar lengkap seluruh 32 provider.
- `eager`: 15 provider yang langsung dimuat di setiap request (10 provider inti seperti Auth, Database, Session, View, Cookie; 4 provider package yaitu Pail, Carbon, Collision, Termwind; ditambah `AppServiceProvider`).
- `deferred`: peta 159 binding layanan yang ditunda pemuatannya, berasal dari 17 provider sisanya (seperti `ConsoleSupportServiceProvider` untuk ratusan command Artisan, `MailServiceProvider`, `QueueServiceProvider`, `CacheServiceProvider`, `SocialiteServiceProvider`, `BreezeServiceProvider`, `SailServiceProvider`, dan `TinkerServiceProvider`). Selama sebuah request HTTP tidak memanggil `Mail` atau `Socialite`, provider-nya tidak akan pernah diinstansiasi.
- `when`: daftar event pemicu pemuatan untuk 17 deferred provider tersebut (saat ini semuanya array kosong).

Selain dua file itu, ada tiga file cache opsional lain yang bisa dibuat Laravel di folder yang sama:

| File di `bootstrap/cache/` | Perintah pembuat | Override env path | Isi yang di-cache |
| --- | --- | --- | --- |
| `packages.php` | `php artisan package:discover` | `APP_PACKAGES_CACHE` | Provider dan alias facade dari package `vendor/` |
| `services.php` | Otomatis saat boot (dihapus `clear-compiled`) | `APP_SERVICES_CACHE` | Pemetaan 32 provider (`eager`, `deferred`, `when`) |
| `config.php` | `php artisan config:cache` | `APP_CONFIG_CACHE` | Gabungan `.env`, 14 file `config/*.php`, dan `bootstrap/providers.php` |
| `routes-v7.php` | `php artisan route:cache` | `APP_ROUTES_CACHE` | Kompilasi seluruh rute `web.php`, `api.php`, dan `/up` |
| `events.php` | `php artisan event:cache` | `APP_EVENTS_CACHE` | Peta event ke listener hasil pemindaian `app/Listeners/` |

## Koneksi `bootstrap/` ke bagian lain proyek

Keterhubungan folder ini jalan dua arah: ada file pintu masuk yang memanggil `bootstrap/app.php`, lalu dari dalam sini Laravel menarik rute, middleware, listener, provider, sampai konfigurasi.

### Pihak yang memanggil `bootstrap/app.php`

- `public/index.php` (jalur web/HTTP). File ini mencatat waktu mulai `LARAVEL_START`, mengecek `storage/framework/maintenance.php` untuk mode maintenance, memuat `vendor/autoload.php`, lalu melakukan `require_once` ke `bootstrap/app.php` dan memanggil `$app->handleRequest(Request::capture())`. Di proyek ini, `public/index.php` punya helper kustom `$terminateWithError` yang langsung membalas HTTP `500` plain text sambil menulis ke `error_log` jika `vendor/autoload.php` atau `bootstrap/app.php` hilang, atau jika penanganan request mengalami error fatal sebelum exception handler Laravel siap.
- `artisan` (jalur CLI, scheduler, dan queue worker). Alurnya serupa tapi lebih ringkas: set `LARAVEL_START`, muat `vendor/autoload.php`, `require_once bootstrap/app.php`, lalu serahkan argumen terminal ke `$app->handleCommand(new ArgvInput)`. Semua perintah seperti `php artisan queue:listen`, `php artisan schedule:run`, sampai `php artisan abh:check-status` masuk lewat jalur ini.
- `tests/TestCase.php` (jalur automated testing). Class induknya di `Illuminate\Foundation\Testing\TestCase::createApplication()` mengeksekusi `require bootstrap/app.php` dan mem-bootstrap Console Kernel di setiap test case, sambil membaca override environment dari `phpunit.xml` (SQLite `:memory:`, cache/session `array`, queue `sync`).
- Command caching bawaan Laravel (`route:cache`, `config:cache`) dan hook `composer.json`. Saat `route:cache` dijalankan, command tersebut me-require ulang `bootstrap/app.php` untuk membuat instance aplikasi bersih agar daftar rute tidak tercampur sisa state runtime. Sementara di `composer.json`, script `post-autoload-dump` menjalankan `Illuminate\Foundation\ComposerScripts::postAutoloadDump` (menghapus `config.php`, `services.php`, dan `packages.php` lama) sebelum memanggil `@php artisan package:discover`.

### Folder dan komponen yang ditarik oleh `bootstrap/`

| Dari `bootstrap/` | Menyambung ke | Bentuk relasinya |
| --- | --- | --- |
| `app.php` (`withRouting`) | `routes/web.php`, `routes/api.php`, `routes/console.php`, endpoint `/up` | Memetakan file rute ke grup middleware `web`/`api`, command closure, dan 9 jadwal cron |
| `app.php` (`withMiddleware`) | `app/Http/Middleware/*` (4 file) & `app/Services/Auth/PortalRedirectResolver.php` | Mendaftarkan 4 alias middleware rute dan logika redirect login per portal (admin, penyewa, reservasi); pengecualian: `VerifyMidtransSignature` dipasang langsung per class di `routes/api.php` |
| `app.php` (`withMiddleware`) | `app/Http/Controllers/Api/GuestChatApiController.php` & `resources/js/components/guest-chat.js` | Pengecualian `encryptCookies` menjaga cookie `guest_chat_token` tetap terbaca konsisten di browser dan backend |
| `app.php` (`withEvents`) | `app/Listeners/` (11 listener + `NotifikasiKhususSubscriber`) & `app/Events/` (11 event) | Auto-discovery method `handle*` tanpa perlu menulis mapping manual |
| `app.php` (`withCommands` implisit) | `app/Console/Commands/` (11 file command) | Otomatis mendaftarkan semua command proyek ke Artisan |
| `providers.php` | `app/Providers/AppServiceProvider.php` | Berlanjut ke `DompdfGenerator`, 5 file `app/Observers/`, `LayoutSettingComposer` (9 pola view Blade), dan rate limiter `guest_chat_limiter` |
| Kernel bootstrappers | `.env`, 14 file di `config/*.php`, dan `bootstrap/cache/*.php` | Memuat konfigurasi aplikasi (atau langsung membaca cache kompilasi bila tersedia) serta manifest provider/package |

## Urutan proses saat aplikasi menyala

Saat satu request HTTP masuk atau satu command Artisan dijalankan, urutan kerjanya selalu melewati tujuh langkah berikut:

1. File pintu masuk (`public/index.php` atau `artisan`) memuat `vendor/autoload.php`. Khusus HTTP, `public/index.php` mengecek dulu apakah `storage/framework/maintenance.php` ada; jika mode maintenance aktif dengan template pre-render (`php artisan down --render=...`), halaman 503 langsung dikirim di sini sebelum menyentuh `bootstrap/app.php` (kecuali path yang dikecualikan seperti `/up`).
2. Berikutnya, `require_once bootstrap/app.php` dijalankan. Di sini `Application::configure()` membuat service container dan menyimpan seluruh resep konfigurasi dari `withRouting`, `withMiddleware`, `withEvents`, `withExceptions`, plus alamat `bootstrap/providers.php`.
3. Objek `$app` yang sudah jadi langsung menerima pemanggilan `$app->handleRequest(...)` atau `$app->handleCommand(...)`.
4. Container me-resolve HTTP Kernel (atau Console Kernel). Begitu kernel di-resolve, callback `afterResolving` yang tadi dipasang oleh `withMiddleware()` langsung menyuntikkan keempat alias middleware, aturan redirect portal, pengecualian CSRF Midtrans, pengecualian enkripsi cookie, dan `trustProxies` ke dalam kernel.
5. Kernel menjalankan daftar `$bootstrappers` secara berurutan:
   - `LoadEnvironmentVariables` membaca file `.env` (dilewati otomatis kalau `bootstrap/cache/config.php` sudah ada).
   - `LoadConfiguration` memuat `bootstrap/cache/config.php` jika tersedia, atau membaca seluruh 14 file di `config/*.php` lalu menyetel timezone PHP ke `Asia/Jakarta`.
   - `HandleExceptions` mengaktifkan `ExceptionHandler` beserta callback `withExceptions()` untuk status 419.
   - `RegisterFacades` mengaktifkan facade Laravel dan mendaftarkan alias dari `bootstrap/cache/packages.php` (termasuk `Socialite`).
   - Khusus jalur CLI, `SetRequestForConsole` berjalan di sini untuk membuat request tiruan dari `APP_URL` supaya helper `route()` dan `url()` di dalam cron maupun queue worker menghasilkan domain yang benar.
   - `RegisterProviders` menggabungkan daftar provider inti, `bootstrap/providers.php` (kecuali config sudah di-cache, karena daftarnya sudah ikut masuk di `config.php`), dan `bootstrap/cache/packages.php`. Lalu `ProviderRepository` mengecek `bootstrap/cache/services.php` (mengompilasinya bila belum ada atau daftarnya berubah), langsung menjalankan `register()` pada 15 provider `eager` termasuk `AppServiceProvider`, dan mencatat 17 provider lainnya sebagai `deferred`.
   - `BootProviders` memicu callback `booting` (yang mendaftarkan `RouteServiceProvider` dan `EventServiceProvider`), memanggil `boot()` di semua provider eager (mengaktifkan 5 observer, rate limiter `guest_chat_limiter`, dan `LayoutSettingComposer`), memuat rute (dari `bootstrap/cache/routes-v7.php` atau `routes/*.php`), memuat peta event (dari `bootstrap/cache/events.php` atau hasil scan `app/Listeners/`), lalu menjalankan callback `booted` (di jalur CLI, inilah momen `routes/console.php` dan 11 file di `app/Console/Commands/` dimuat ke Artisan).
6. Di jalur HTTP, request mengalir melewati middleware global (`TrustProxies`, maintenance guard dengan pengecualian `/up`, dst.), dicocokkan ke rute, melewati middleware grup dan alias, masuk ke controller, lalu mengirim response ke browser dan menjalankan `terminate()`.
7. Di jalur CLI, Console Kernel mengeksekusi command Artisan yang diminta, menjalankan `terminate()`, lalu mengembalikan exit code ke shell.

### Diagram alur booting

```mermaid
flowchart TD
    REQ["Request HTTP (Browser / Webhook Midtrans)"] --> IDX["public/index.php"]
    CLI["Terminal / Cron / Queue Worker"] --> ART["artisan"]
    TST["PHPUnit (composer test)"] --> TC["tests/TestCase.php"]

    IDX --> MAINT{"maintenance.php<br/>(mode pre-render)?"}
    MAINT -- "Ya (bukan /up)" --> DOWN["Respon 503 Maintenance"]
    MAINT -- "Tidak" --> AUTO["vendor/autoload.php"]
    ART --> AUTO
    TC --> AUTO

    AUTO --> BAPP["bootstrap/app.php"]

    BAPP --> CFG["Application::configure()<br/>+ withRouting / withMiddleware<br/>+ withEvents / withExceptions"]
    CFG --> KERNEL["HTTP Kernel atau Console Kernel"]

    KERNEL --> B1["1. LoadEnvironmentVariables & LoadConfiguration"]
    B1 --> C_CHK{"bootstrap/cache/config.php ada?"}
    C_CHK -- "Ya" --> CCACHE["Muat bootstrap/cache/config.php"]
    C_CHK -- "Tidak" --> CFGLIVE["Baca .env + 14 file config/*.php"]
    CCACHE --> B2["2. HandleExceptions & RegisterFacades"]
    CFGLIVE --> B2

    B2 --> B3["3. RegisterProviders"]
    B3 --> PFILE["bootstrap/providers.php<br/>(AppServiceProvider)"]
    B3 --> PKGC["bootstrap/cache/packages.php<br/>(8 package vendor)"]
    PFILE --> SRVC["bootstrap/cache/services.php<br/>(15 eager + 17 deferred)"]
    PKGC --> SRVC

    SRVC --> B4["4. BootProviders"]
    B4 --> APPSRV["AppServiceProvider::boot()<br/>5 Observer, Rate Limiter, View Composer"]
    B4 --> RT{"bootstrap/cache/routes-v7.php ada?"}
    RT -- "Ya" --> RCACHE["Muat routes-v7.php"]
    RT -- "Tidak" --> RLIVE["Muat routes/web.php, api.php, /up"]
    B4 --> EV{"bootstrap/cache/events.php ada?"}
    EV -- "Ya" --> ECACHE["Muat events.php"]
    EV -- "Tidak" --> ELIVE["Scan app/Listeners/ (12 class)"]
    B4 --> CON["Jalur CLI: muat routes/console.php<br/>+ 11 command app/Console/Commands/"]

    APPSRV --> RUN["Eksekusi Middleware -> Controller / Command"]
    RCACHE --> RUN
    RLIVE --> RUN
    ECACHE --> RUN
    ELIVE --> RUN
    CON --> RUN
```

## Development vs production dan troubleshooting

### Strategi cache di lokal dibanding server live

Cara memperlakukan `bootstrap/cache/` saat ngoding di XAMPP berbeda dengan saat deploy ke server production:

- `packages.php` dan `services.php` selalu dipakai di kedua lingkungan, tapi keduanya tidak boleh dipindahkan lintas mesin. Di laptop lokal, `packages.php` mencatat empat package `require-dev` (`laravel/breeze`, `laravel/pail`, `laravel/sail`, `nunomaduro/collision`). Di server production yang menjalankan `composer install --no-dev`, keempat package itu tidak ada di `vendor/`, sehingga `packages.php` dan `services.php` wajib dibangun ulang langsung di server target.
- `config.php`, `routes-v7.php`, dan `events.php` sebaiknya tetap bersih (tidak ada) selama development lokal. Kalau salah satunya terbentuk di lokal, perubahan pada `.env`, rute baru di `routes/web.php`, atau listener baru di `app/Listeners/` bakal dicuekin aplikasi sampai cache-nya dihapus.
- Di production, jalankan `php artisan optimize` setiap selesai deploy supaya `config.php`, `routes-v7.php`, `events.php`, dan kompilasi view Blade langsung terbentuk. Proses `route:cache` di Laravel 12 tetap aman meski `routes/web.php` (baris 234-236) dan `routes/api.php` (baris 19) memiliki route closure, karena Laravel 12 sudah menserialisasi closure lewat `laravel/serializable-closure`.
- Setelah menjalankan `php artisan optimize` di production, jalankan juga `php artisan queue:restart`. Worker antrean yang berjalan terus di background masih memegang konfigurasi dan instance container lama di memori sampai prosesnya diminta berhenti dan dinyalakan ulang oleh Supervisor.

Proyek ini sudah punya dua alat bantu bawaan untuk menjaga kebersihan cache:
- `php artisan abh:check-status` (`App\Console\Commands\CheckSystemHealthCommand`) memeriksa status `configurationIsCached()` dan `routesAreCached()` lalu mencocokkannya dengan environment aktif. Di `local`, command ini memberi peringatan kuning kalau cache config atau route terdeteksi nyala; di `production`, ia justru mengingatkan kalau keduanya mati.
- Script `composer test` di `composer.json` otomatis menjalankan `php artisan config:clear` sebelum `php artisan test` supaya cache `bootstrap/cache/config.php` tidak menimpa variabel database SQLite `:memory:` di `phpunit.xml`.

### Izin tulis folder (`writable permission`)

Laravel wajib bisa membuat, menimpa, dan menghapus file di `bootstrap/cache/` saat `package:discover`, `optimize`, atau kompilasi otomatis `services.php` berjalan. Di Windows dengan XAMPP, masalah permission jarang muncul karena Apache dan terminal biasanya berjalan di bawah akun Windows yang sama. Begitu pindah ke server Linux (Ubuntu/Debian dengan Nginx atau Apache), masalah permission hampir pasti jadi kendala pertama setelah deploy.

Pastikan folder `bootstrap/cache/` selalu ada (jangan pernah hapus `bootstrap/cache/.gitignore`) dan atur kepemilikan serta izinnya untuk user web server (misalnya `www-data`) bersama user deploy:

```bash
sudo chgrp -R www-data bootstrap/cache storage
sudo chmod -R ug+rwx bootstrap/cache storage
```

Hindari `chmod -R 777` di server publik. Jika proses deploy atau cron dijalankan memakai user lain (misalnya `root` atau `ubuntu`), hati-hati: file `services.php` atau `config.php` yang tercipta milik `root` kadang tidak bisa ditimpa ulang oleh proses PHP-FPM (`www-data`). Cara paling aman adalah menjalankan perintah `php artisan` di server menggunakan user web server yang sama (`sudo -u www-data php artisan optimize`).

### Masalah umum saat booting dan cara membereskannya

| Gejala atau pesan error | Penyebab yang biasa terjadi | Langkah perbaikan |
| --- | --- | --- |
| `The .../bootstrap/cache directory must be present and writable.` | Folder `bootstrap/cache/` belum ada atau tidak punya izin tulis untuk user PHP/web server. | Buat folder bila hilang (`mkdir -p bootstrap/cache`), lalu perbaiki kepemilikan dan izin ke `775` (`ug+rwx`). |
| `Class "Laravel\Pail\PailServiceProvider" not found` (atau `Collision` / `Breeze` / `Sail`) setelah deploy | File `bootstrap/cache/packages.php` atau `services.php` dari lokal ikut ter-upload ke production yang memakai `composer install --no-dev`. | Hapus semua file `.php` di `bootstrap/cache/` (sisakan `.gitignore`), lalu jalankan `php artisan package:discover`. |
| Edit `.env`, `config/*.php`, atau tambah provider di `bootstrap/providers.php` tidak berefek | File `bootstrap/cache/config.php` masih ada. Saat config di-cache, Laravel melewati `.env` dan `bootstrap/providers.php`. | Jalankan `php artisan config:clear` (lokal) atau `php artisan config:cache` lalu `php artisan queue:restart` (production). |
| Rute baru kena `404` atau listener baru di `app/Listeners/` tidak jalan | Ada `bootstrap/cache/routes-v7.php` atau `bootstrap/cache/events.php` versi lama yang masih dipakai, atau nama method listener tidak diawali `handle` / `__invoke`. | Jalankan `php artisan optimize:clear` di lokal (atau `php artisan optimize` di production). Cek daftar listener aktif dengan `php artisan event:list`. |
| Halaman menampilkan teks polos `Error: Composer autoloader not found` atau `Error: Laravel bootstrap file not found` | Guard di `public/index.php` mendeteksi `vendor/autoload.php` atau `bootstrap/app.php` tidak ada di server. | Jalankan `composer install` di root proyek dan pastikan document root web server mengarah ke folder `public/`. |
| Muncul `Fatal Error: Failed to handle the incoming request.` (HTTP 500) | Exception fatal terjadi saat bootstrap/request sebelum handler normal sempat merender respon (misalnya syntax error di `bootstrap/app.php` atau `config/`). | Cek log error PHP (`apache/logs/error.log` di XAMPP atau log PHP-FPM di Linux) karena `$terminateWithError` di `public/index.php` menulis detail exception ke `error_log()`. |
| Redirect login atau link `APP_URL` berubah ke `http://` saat situs sudah memakai HTTPS | Header proxy dari Nginx/Cloudflare tidak diteruskan dengan benar atau `APP_URL` / `SESSION_SECURE_COOKIE` di `.env` tidak cocok. | Verifikasi konfigurasi header `X-Forwarded-Proto` di reverse proxy, pastikan `trustProxies` di `bootstrap/app.php` aktif, dan sesuaikan `APP_URL` + `SESSION_SECURE_COOKIE=true`. |

Jika butuh reset total semua cache booting di mesin lokal tanpa harus menebak mana yang nyangkut, satu perintah ini membersihkan semuanya sekaligus (`config`, `cache`, `services.php` & `packages.php` lewat `clear-compiled`, `events`, `routes`, dan `views`):

```bash
php artisan optimize:clear
```

Setelah itu jalankan `php artisan package:discover` bila ingin membangun ulang `packages.php` secara langsung, lalu cek kesehatan konfigurasi booting dengan `php artisan abh:check-status`.

### Catatan kecil pada kode `bootstrap/` saat ini

Ada empat detail teknis di implementasi sekarang yang baiknya diketahui tim sebelum membawa aplikasi ke server production:

1. `trustProxies(at: '*')` di `bootstrap/app.php` baris 41 praktis saat pakai ngrok atau proxy dinamis, tetapi di production sebaiknya pastikan port PHP/Nginx tidak bisa diakses langsung dari luar tanpa melewati reverse proxy/Cloudflare. Kalau alamat IP reverse proxy-nya tetap, mengganti `'*'` ke daftar IP proxy tepercaya mencegah klien memalsukan header `X-Forwarded-For` (yang ikut dipakai rate limiter berbasis IP).
2. Handler HTTP `419` di `bootstrap/app.php` baris 47-53 selalu membalas dengan `redirect()->back()` dan pesan error pada field `email` yang menyebut tombol login. Kalau nanti error 419 terjadi di form non-login (misalnya form tambah kamar admin yang dibiarkan lama) atau di request AJAX/fetch, user mungkin tidak melihat pesannya karena form tersebut tidak merender `@error('email')` dan client JSON malah menerima respons redirect 302.
3. Di `GuestChatApiController::startThread()` baris 84, cookie `guest_chat_token` dikirim dari server dengan argumen ketujuh `true` (`httpOnly = true`), meskipun komentarnya menyebut readable by JS. Widget `resources/js/components/guest-chat.js` saat ini tetap jalan normal karena mengambil `token` dari body JSON lalu menulis ulang `document.cookie` dan `localStorage` di sisi browser, dan pengecualian `encryptCookies(except: ['guest_chat_token'])` di `bootstrap/app.php` memastikan nilai plain text dari browser itu tidak rusak saat dibaca kembali oleh Laravel.
4. Di `routes/api.php` baris 19 masih tertinggal satu rute bawaan template `Route::middleware('auth:sanctum')->get('/user', ...)`, padahal `laravel/sanctum` tidak ada di `composer.json`. Rute ini tidak mengganggu booting maupun `route:cache`, tetapi akan memicu error guard tidak ditemukan jika suatu saat endpoint `/api/user` dipanggil.
