# Bedah folder `public/` Asri Boarding House

Folder `public/` adalah satu-satunya direktori di proyek Laravel 12 ini yang terbuka langsung ke browser. Semua kode inti seperti `app/`, `config/`, `routes/`, `vendor/`, sampai `.env` sengaja ditaruh satu tingkat di luar folder ini agar pengunjung tidak bisa mengakses file PHP mentah atau rahasia konfigurasi lewat URL.

Di workspace lokal sekarang, isi `public/` terbilang ringkas: ada 6 file yang tercatat di Git, 4 file hasil kompilasi Vite di dalam `public/build/`, dan dua artefak dinamis yang diatur di `.gitignore` (`public/hot` serta symlink `public/storage`). Kondisi menarik di salinan lokal saat ini, symlink `public/storage` sebenarnya belum terbentuk, padahal di `storage/app/public/nota_pengeluaran/` sudah ada 6 file foto nota `.jpg`.

## Daftar isi folder `public/`

Di mesin lokal sekarang, isi `public/` beserta dua entri runtime yang masuk `.gitignore` terlihat seperti ini:

```text
public/
├── .htaccess                        (25 baris, 740 B)     Aturan rewrite Apache/LiteSpeed dan header forwarding
├── index.php                        (61 baris, 1,7 KB)    Front controller pintu masuk seluruh request HTTP
├── favicon.ico                      (0 B)                 Placeholder ikon tab browser, masih kosong
├── robots.txt                       (2 baris, 24 B)       Aturan crawler bot (saat ini mengizinkan semua path)
├── build/                           (di-ignore Git)       Output produksi dari perintah `npm run build`
│   ├── manifest.json                (23 baris, 524 B)     Peta 3 entry point Vite ke nama file ber-hash
│   └── assets/
│       ├── app-BXhenl70.css         (135 KB)              Bundle Tailwind CSS + token Neo-Brutalisme
│       ├── app-DqpBXtgJ.js          (99 KB)               Bundle Alpine.js, Axios, themeToggle, guard OAuth
│       └── guest-chat-BWzbPxsw.js   (8,7 KB)              Script widget live chat tamu publik
├── images/
│   ├── hero-dummy.png               (1,01 MB, 1024x1024)  Background hero bawaan landing page
│   └── types/
│       └── .gitkeep                 (2 baris, 130 B)      Penanda folder foto lokal per tipe kamar
├── [hot]                            (runtime, di-ignore)  Muncul otomatis saat `npm run dev` aktif
└── [storage]                        (symlink, di-ignore)  Menunjuk ke `storage/app/public` (belum ada di lokal)
```

Cek `.gitignore` di root proyek kalau kamu penasaran kenapa `build/`, `hot`, dan `storage` tidak ikut masuk commit. Tiga baris ini ada di sana: `/public/build`, `/public/hot`, dan `/public/storage`. Tujuannya biar hasil build mesin satu orang, file penanda Vite dev server, dan symlink yang formatnya beda antara Windows dan Linux tidak bikin konflik di repositori.

## Fungsi dan peran tiap file

### `public/index.php`

Semua request halaman web, submit form, sampai webhook dari Midtrans yang tidak merujuk ke file statis pasti bermuara di `public/index.php`. Ukurannya cuma 61 baris, tapi tim sudah memodifikasinya dari template bawaan Laravel 12 dengan tambahan penjaga error.

Di awal eksekusi, file ini mendefinisikan konstanta `LARAVEL_START` memakai `microtime(true)` untuk catatan waktu booting. Tepat di bawahnya ada closure `$terminateWithError` (baris 17 sampai 29) yang bukan bawaan standar Laravel. Kalau terjadi crash sebelum exception handler Laravel sempat menyala, closure ini mencatat detail exception ke `error_log()`, menyetel status HTTP `500` dengan header `Content-Type: text/plain; charset=utf-8`, mencetak pesan singkat ke browser, lalu menghentikan script dengan `exit(1)`.

Setelah closure itu, `index.php` bekerja lewat empat tahap berurutan:

1. Mengecek keberadaan `storage/framework/maintenance.php`. Kalau kamu baru saja menjalankan `php artisan down` (terutama dengan opsi `--render`), file tersebut langsung di-`require` di sini supaya pengunjung langsung dapat halaman maintenance 503 tanpa perlu membangunkan Composer atau kernel Laravel. Saat ini file tersebut tidak ada di `storage/framework/`.
2. Memastikan `vendor/autoload.php` ada sebelum memuatnya. Kalau folder `vendor/` hilang (misalnya habis clone repo atau gagal deploy), `$terminateWithError` langsung membalas pesan polos `Error: Composer autoloader not found. Please run "composer install".` ketimbang memuntahkan PHP fatal error yang membuka path internal server.
3. Memastikan `bootstrap/app.php` tersedia, lalu memuatnya lewat `require_once` untuk mendapatkan instance `Illuminate\Foundation\Application`.
4. Memanggil `$app->handleRequest(Request::capture())` di dalam blok `try / catch (\Throwable $e)`. Apabila ada error fatal di fase booting yang lolos dari handler Laravel, blok `catch` menangkapnya dan memanggil `$terminateWithError('Fatal Error: Failed to handle the incoming request.', $e)`.

### `public/.htaccess`

File ini dibaca otomatis oleh Apache (termasuk XAMPP di lokal) dan LiteSpeed Enterprise Web Server di hosting produksi, selama modul `mod_rewrite` aktif dan `AllowOverride` mengizinkannya. Nginx tidak membaca `.htaccess`; kalau suatu saat pindah ke VPS Nginx, seluruh aturan di file ini harus ditulis ulang ke blok `server {}`.

Isi 25 baris di `public/.htaccess` masih memakai standar Laravel 12 dan menjalankan lima tugas:

- `Options -MultiViews -Indexes` (di dalam `<IfModule mod_negotiation.c>`): `-Indexes` mematikan tampilan daftar direktori, sehingga orang yang membuka `/images/` atau `/build/assets/` bakal kena 403 daripada melihat isi folder. Sementara `-MultiViews` mencegah Apache menebak-nebak nama file berdasarkan negosiasi konten sebelum URL sampai ke router Laravel.
- Meneruskan header `Authorization` ke variabel server `HTTP_AUTHORIZATION` (`RewriteCond %{HTTP:Authorization} .`). Beberapa konfigurasi PHP-CGI, FastCGI, atau LiteSpeed suka membuang header otorisasi sebelum sampai ke PHP, sehingga baris ini menjaganya tetap utuh.
- Meneruskan header `X-XSRF-Token` ke `HTTP_X_XSRF_TOKEN` supaya permintaan AJAX lewat Axios tetap membawa token proteksi CSRF dengan aman.
- Menghapus garis miring di ujung URL (`RewriteCond %{REQUEST_FILENAME} !-d` dan `(.+)/$` menuju redirect permanen `301`). URL seperti `/galeri/` otomatis diarahkan ke `/galeri`, kecuali kalau path itu memang direktori fisik di `public/`.
- Melempar semua request non-file dan non-folder ke `index.php` (`RewriteCond %{REQUEST_FILENAME} !-d` dan `!-f`, lalu `RewriteRule ^ index.php [L]`). Berkat dua syarat ini, file fisik seperti CSS, JS, gambar hero, dan foto di symlink `storage/` dilayani langsung oleh web server tanpa pernah menjalankan PHP.

### `public/build/` dan `public/hot`

Folder `public/build/` adalah hasil akhir dari perintah `npm run build` (`vite build`) berdasarkan konfigurasi di `vite.config.js`. Di sana terdaftar tiga entry point sumber, dan semuanya tercatat di `public/build/manifest.json`:

| Sumber di `resources/` | Hasil di `public/build/assets/` | Ukuran sekarang | Isi utama |
| --- | --- | --- | --- |
| `resources/css/app.css` | `app-BXhenl70.css` | 134.970 byte | Tailwind CSS 3 (`tailwind.config.js`, `@tailwindcss/forms`), font `Plus Jakarta Sans` & `Space Grotesk`, variabel tema Neo-Brutalisme (`--neo-border-color`, `.admin-card`, `.admin-btn-*`, `.admin-table-*`), dan aturan `prefers-reduced-motion` |
| `resources/js/app.js` | `app-DqpBXtgJ.js` | 99.324 byte | Setup Axios (`resources/js/bootstrap.js`, header `X-Requested-With: XMLHttpRequest`, diekspos ke `window.axios`), inisialisasi Alpine.js (`window.Alpine`), komponen `themeToggle` dengan helper `localStorage` aman, dan `initOAuthProtection` untuk mencegah klik ganda pada link `/auth/google` |
| `resources/js/components/guest-chat.js` | `guest-chat-BWzbPxsw.js` | 8.658 byte | Logika widget live chat tamu: buka-tutup panel, sinkronisasi token `guest_chat_token` antara cookie dan `localStorage`, kirim pesan, serta polling pesan baru tiap 4 sampai 8 detik |

Kode acak di belakang nama file (`BXhenl70`, `DqpBXtgJ`, `BWzbPxsw`) adalah content hash dari Vite. Setiap kali kamu mengubah CSS atau JS lalu menjalankan `npm run build` lagi, hash-nya berubah dan `manifest.json` ikut diperbarui. Browser pun otomatis mengunduh versi terbaru tanpa terjebak cache lama.

Sementara itu, `public/hot` cuma muncul ketika server pengembangan Vite (`npm run dev` atau `composer run dev`) sedang berjalan. Isinya hanya satu baris alamat dev server Vite (biasanya `http://[::1]:5173` atau `http://127.0.0.1:5173`). Begitu Laravel mendeteksi file `public/hot` ada, directive `@vite` langsung mengabaikan `public/build/manifest.json` dan menyuruh browser mengambil aset langsung dari Vite dev server agar fitur Hot Module Replacement (HMR) berjalan. Kalau dev server dimatikan dengan benar (`Ctrl+C`), `laravel-vite-plugin` menghapus file `public/hot` secara otomatis.

### `public/images/`

Saat ini hanya ada satu file gambar sungguhan di dalam folder ini, yakni `public/images/hero-dummy.png` berdimensi 1024x1024 piksel dengan ukuran 1,01 MB (1.009.015 byte). Gambar ini jadi latar belakang hero bawaan pada landing page sebelum admin mengunggah foto sendiri lewat halaman Pengaturan. Nilai default `'images/hero-dummy.png'` dipasang di `config/settings.php` (baris 24, bisa ditimpa env `SETTING_HERO_IMAGE`) sekaligus diisi oleh `database/seeders/SettingSeeder.php` (baris 22).

Di bawahnya ada folder `public/images/types/` yang baru berisi file `.gitkeep` (130 byte). Isinya dua baris komentar:

```text
# Placeholder to keep the folder structure for local room type images.
# You can place vip.jpg, deluxe.jpg, and standar.jpg here.
```

Folder itu belum diisi foto apa pun dan belum dipanggil oleh kode aplikasi. Saat sebuah kamar tidak punya foto unggahan, accessor `Kamar::getFotoUrlAttribute()` di `app/Models/Kamar.php` masih mengambil gambar cadangan dari tiga URL Unsplash yang disetel di `config/reservasi.php` (`fallback_images` untuk `vip`, `deluxe`, dan `standar`).

Ada juga dua path gambar di luar `public/` yang mungkin sempat kamu lihat saat membaca kode atau README, tapi filenya memang tidak ada di `public/images/`:
- `resources/views/components/landing/kamar-card.blade.php` baris 12 memasang cadangan `asset('images/default-room.jpg')` bila properti `foto_url` tidak ada. Dalam pemakaian normal nilai itu tidak tersentuh karena model `Kamar` selalu mengembalikan `foto_url` (entah foto storage atau fallback Unsplash).
- `README.md` baris 5 mereferensikan `public/images/logo/logo-asri.png`, yang di repositori sekarang belum dibuat (HTML-nya langsung jatuh ke atribut `onerror` yang memuat logo Laravel).

### `public/favicon.ico` dan `public/robots.txt`

Ukuran `public/favicon.ico` sekarang 0 byte alias kosong melompong. Di seluruh layout Blade (`layouts/landing.blade.php`, `layouts/app.blade.php`, dan `layouts/guest.blade.php`) juga belum ada tag `<link rel="icon">`. Karena browser tetap menembak `GET /favicon.ico` secara otomatis setiap kali membuka halaman, keberadaan file kosong ini setidaknya mencegah Apache dan Laravel mencatat 404 terus-menerus, walaupun tab browser belum menampilkan ikon kost.

File `public/robots.txt` cuma berisi dua baris standar Laravel:

```text
User-agent: *
Disallow:
```

Artinya semua crawler mesin pencari diizinkan merayapi seluruh situs. Halaman `/admin/*` dan `/penyewa/*` sendiri tetap terhalang middleware login yang mengarahkan tamu ke halaman login, tetapi menuliskan larangan eksplisit untuk path internal tetap lebih rapi untuk lingkungan produksi.

### `public/storage` (symlink unggahan pengguna)

`public/storage` adalah tautan simbolik sistem operasi yang menunjuk ke `storage/app/public`. Peta tautannya didefinisikan di `config/filesystems.php` baris 76 sampai 78:

```php
'links' => [
    public_path('storage') => storage_path('app/public'),
],
```

Ketika kamu menjalankan `php artisan storage:link`, Laravel membuat tautan tersebut sehingga file yang diunggah admin atau penyewa ke `storage/app/public/...` bisa diakses browser lewat URL `/storage/...`. Script `composer run setup` di `composer.json` belum menyertakan `php artisan storage:link`, jadi setelah clone baru kamu tetap harus menjalankannya sendiri (sesuai langkah 7 di `README.md`).

## Nyambung ke mana saja

Folder `public/` duduk di ujung paling depan aplikasi, sehingga hampir semua lapisan sistem bertemu di sini: bootstrapping PHP, build frontend Vite, penyimpanan unggahan, tampilan Blade, sampai konfigurasi web server.

### Jalur aplikasi (`bootstrap/app.php`, `routes/`, dan `storage/framework/`)

Saat `public/index.php` berjalan, ia menyambung langsung ke tiga lokasi di luar `public/`: `storage/framework/maintenance.php` untuk mode perbaikan, `vendor/autoload.php` untuk autoloading PSR-4 dan library Composer, serta `bootstrap/app.php` untuk merakit aplikasi.

Dari `bootstrap/app.php`, request diteruskan ke:
- `routes/web.php` (296 baris) yang menangani landing page publik, portal login (admin, penyewa, reservasi, Google OAuth), panel manajemen admin, dan portal penghuni.
- `routes/api.php` (43 baris) untuk webhook Midtrans (`/api/midtrans/callback` dan `/api/midtrans/callback-reservasi`), cek ketersediaan kamar (`/api/cek-ketersediaan`), dan tiga endpoint live chat tamu (`/api/guest-chat/start`, `/messages`, `/send`).
- Endpoint health check bawaan `GET /up`.

Ada satu ikatan langsung antara `bootstrap/app.php` dan bundle di `public/build/`: baris 37 sampai 39 `bootstrap/app.php` mengecualikan cookie `guest_chat_token` dari enkripsi Laravel. Tujuannya supaya `public/build/assets/guest-chat-*.js` (dari `resources/js/components/guest-chat.js`) bisa membaca dan menyinkronkan token UUID yang sama dengan `GuestChatApiController` serta rate limiter `guest_chat_limiter`.

### Jalur build frontend Vite dan template Blade

Perintah `npm run build` mengompilasi file dari `resources/` dengan bantuan `vite.config.js`, `tailwind.config.js`, dan `postcss.config.js`, lalu menaruh hasilnya ke `public/build/`. Dari sisi Blade, helper `@vite(...)` membaca `public/hot` (saat dev) atau `public/build/manifest.json` (saat build) di lima tempat:

| File Blade | Entry point yang dimuat `@vite` | Halaman yang memakai |
| --- | --- | --- |
| `resources/views/layouts/landing.blade.php` (baris 38) | `resources/css/app.css`, `resources/js/app.js` | Seluruh halaman publik (beranda, detail kamar, galeri, testimoni, FAQ, peraturan) |
| `resources/views/layouts/app.blade.php` (baris 19) | `resources/css/app.css`, `resources/js/app.js` | Seluruh halaman panel admin dan portal penyewa |
| `resources/views/layouts/guest.blade.php` (baris 16) | `resources/css/app.css`, `resources/js/app.js` | Halaman login, register, lupa sandi, dan reset sandi |
| `resources/views/components/guest-chat-widget.blade.php` (baris 95) | `resources/js/components/guest-chat.js` | Dimuat di `layouts/landing.blade.php` baris 443 untuk widget live chat tamu |
| `resources/views/welcome.blade.php` (baris 14-15) | `resources/css/app.css`, `resources/js/app.js` | Sisa template bawaan Laravel (tidak dipetakan di `routes/web.php`); mengecek `public_path('build/manifest.json')` atau `public_path('hot')` dulu |

Cara kerja dev vs build juga tercermin di script proyek. `composer run dev` menyalakan `php artisan serve`, `queue:listen`, dan `npm run dev` sekaligus sehingga `public/hot` aktif. Sebaliknya, script `npm run prod` di `package.json` hanya menjalankan `php artisan serve` dan `queue:listen` tanpa Vite dev server, jadi browser bergantung penuh pada isi `public/build/`.

### Jalur unggahan file (`storage/app/public` ke `public/storage` dan Blade)

Seluruh fitur upload di proyek ini menulis ke disk `'public'` (`storage/app/public/`) lewat `->store(<subfolder>, 'public')` dan menghapus file lama memakai `Storage::disk('public')->delete(...)`. Hasilnya kemudian ditampilkan di Blade lewat `asset('storage/' . $path)` atau accessor model:

| Subfolder `storage/app/public/` | Controller & validasi unggah | Accessor / pembentuk URL | View Blade yang menampilkan |
| --- | --- | --- | --- |
| `kamar/` | `Admin\KamarController` (`StoreKamarRequest`, `UpdateKamarRequest`: `image`, `jpg/jpeg/png/webp`, maks 2 MB) | `Kamar::getFotoUrlAttribute()` memakai `asset('storage/' . $this->foto)` (fallback Unsplash di `config/reservasi.php`) | `landing/show.blade.php`, `components/landing/kamar-card.blade.php`, `admin/kamar/{index,show,edit}.blade.php` |
| `galleries/` | `Admin\GalleryController` (`image`, `jpeg/png/jpg/webp`, maks 2 MB, atau input URL eksternal) | `Gallery::fotoUrl` memakai `asset('storage/' . $this->foto)`; sebagian view mengecek `http` lalu `asset('storage/...')` langsung | `landing/index.blade.php`, `landing/galeri.blade.php`, `admin/gallery/{index,partials/form}.blade.php` |
| `reviews/` | `Admin\CustomerReviewController` (`image`, `jpeg/png/jpg/webp`, maks 2 MB) | `CustomerReview::fotoUrl` memakai `Storage::url($this->foto)`; kartu landing memakai `asset('storage/' . $foto)` | `components/landing/review-card.blade.php`, `admin/reviews/{index,partials/form}.blade.php` |
| `nota_pengeluaran/` | `Admin\PengeluaranController` (`StorePengeluaranRequest`) & `Admin\PenyewaController` (klaim kerusakan deposit saat checkout; `image`, `jpg/jpeg/png`, maks 2 MB) | Langsung `asset('storage/' . $bukti_nota)` | `admin/pengeluaran/{index,show,_form}.blade.php`, `admin/laporan/index.blade.php` |
| `settings/` | `Admin\SettingController` (`hero_image`: `image`, `jpg/jpeg/png`, maks 2 MB) | `landing/index.blade.php` (mengecek `http`, `images/`, lalu `storage/`) & `admin/settings/index.blade.php` | `landing/index.blade.php`, `admin/settings/index.blade.php` |
| `keluhan/` | `Penyewa\KeluhanController` (`StoreKeluhanRequest`: `image`, `jpeg/png/jpg/webp`, maks 2 MB) | Langsung `asset('storage/' . $keluhan->foto_bukti)` | `penyewa/keluhan/show.blade.php`, `admin/keluhan/show.blade.php` |

Di luar enam folder itu, `resources/views/layouts/admin-topbar.blade.php` (baris 49 dan 69) juga sudah menyiapkan render foto profil admin dengan logika cek `http` vs `asset('storage/' . Auth::user()->foto)`, meski sampai sekarang belum ada form upload yang mengisi kolom `users.foto`.

Dua detail di kode tampilan dan model sekarang kadang bikin bingung saat debugging URL gambar:
1. Di `resources/views/admin/settings/index.blade.php` baris 102, URL preview hero ditulis `$heroUrl = str_starts_with($heroImg, 'http') ? $heroImg : asset('storage/' . ltrim($heroImg, '/'))`. Beda dengan `landing/index.blade.php` baris 11-12 yang punya cabang khusus untuk prefix `images/`. Akibatnya, selama `hero_image` di database masih bernilai bawaan `'images/hero-dummy.png'`, gambar hero di landing page tampil mulus lewat `/images/hero-dummy.png`, tetapi thumbnail preview di halaman Pengaturan Admin mencari `/storage/images/hero-dummy.png` dan tampil pecah sampai admin mengunggah gambar baru.
2. Di `app/Models/CustomerReview.php` baris 34, accessor `fotoUrl` memanggil `Storage::url($this->foto)` tanpa `->disk('public')`. Karena `FILESYSTEM_DISK` default-nya `'local'` (yang di `config/filesystems.php` tidak punya key `'url'`), `FilesystemAdapter::getLocalUrl()` mengembalikan path relatif root `/storage/reviews/...`. Jalur ini aman selama situs berjalan di root domain (seperti `http://127.0.0.1:8000` atau domain produksi), tapi bakal meleset ke `http://localhost/storage/...` kalau suatu saat aplikasi dibuka lewat subdirektori XAMPP seperti `http://localhost/asri-boarding-house/public`.

### Jalur web server lokal dan produksi

Di mesin lokal Windows, ada dua cara yang umum dipakai tim: menjalankan `php artisan serve` (termasuk lewat `composer run dev`) yang otomatis menjadikan `public/` sebagai root di `http://127.0.0.1:8000`, atau memakai Apache XAMPP dengan VirtualHost yang `DocumentRoot`-nya diarahkan tepat ke `c:\xampp\htdocs\asri-boarding-house\public`.

Di server produksi (merujuk `Blueprint/Deployment_Diagram_Kost.md`), proyek ini dirancang berjalan di shared hosting dengan LiteSpeed Enterprise Web Server. LiteSpeed membaca `public/.htaccess` secara native layaknya Apache, tetapi struktur direktorinya dipisah demi keamanan: isi `public/` dipindahkan ke `public_html/`, sedangkan inti Laravel (`app/`, `bootstrap/`, `config/`, `storage/`, `vendor/`, `.env`) disimpan di folder terpisah `asri-core/` di luar `public_html/`.

## Alur request dan hubungan antar-file

Saat seseorang membuka halaman web Asri Boarding House, sebenarnya terjadi dua gelombang request ke `public/`: request pertama untuk HTML dinamis (atau JSON API), lalu request susulan dari browser untuk mengambil CSS, JS, dan gambar.

Pada request dinamis, misalnya pengunjung membuka `/kamar/101` atau Midtrans menembak `POST /api/midtrans/callback`, Apache atau LiteSpeed mengecek dulu aturan di `public/.htaccess`. Karena tidak ada file atau folder fisik bernama `kamar/101` maupun `api/midtrans/callback` di dalam `public/`, web server meneruskan header (`Authorization`, `X-XSRF-Token`) lalu melempar eksekusi ke `public/index.php`. Dari situ `index.php` mengecek mode maintenance, memuat autoloader Composer, mem-boot `bootstrap/app.php`, mencocokkan rute di `routes/web.php` atau `routes/api.php`, menjalankan controller, dan membalas HTML hasil render Blade (atau JSON).

Begitu HTML sampai di browser, tag `<link>`, `<script>`, dan `<img>` langsung memicu gelombang request statis berikutnya. Directive `@vite(...)` mengecek `public/hot` (kalau Vite dev aktif) atau membaca `public/build/manifest.json` untuk menghasilkan tag menuju `/build/assets/app-BXhenl70.css`, `/build/assets/app-DqpBXtgJ.js`, dan `/build/assets/guest-chat-BWzbPxsw.js`. Gambar bawaan seperti hero default dipanggil lewat `asset('images/hero-dummy.png')` menjadi `/images/hero-dummy.png`, sedangkan file unggahan kamar, galeri, testimoni, nota pengeluaran, setting hero, dan keluhan dipanggil lewat `asset('storage/...')` atau `Storage::url()` menjadi `/storage/...`.

Ketika request aset itu masuk kembali ke web server, `.htaccess` mendeteksi bahwa file fisiknya memang ada (`-f`), baik langsung di dalam `public/` maupun melewati symlink `public/storage` menuju `storage/app/public/`. Web server langsung mengirimkan file tersebut ke browser dengan kompresi tanpa perlu menyalakan PHP sama sekali.

```mermaid
flowchart TD
    BR["Browser / Webhook Midtrans"] --> WS["Web Server (Apache XAMPP / LiteSpeed / artisan serve)"]
    WS --> HT["public/.htaccess"]

    HT --> CHK{"File fisik ada di public/<br/>atau symlink public/storage?"}

    CHK -- "Ya (-f)" --> STATIC["Kirim file langsung tanpa PHP"]
    STATIC --> BLD["public/build/assets/*.css, *.js"]
    STATIC --> IMG["public/images/hero-dummy.png<br/>favicon.ico, robots.txt"]
    STATIC --> STG["public/storage/* -> storage/app/public/*"]

    CHK -- "Tidak (!-f dan !-d)" --> IDX["public/index.php"]
    IDX --> MNT{"storage/framework/<br/>maintenance.php ada?"}
    MNT -- "Ya" --> R503["Respon 503 Maintenance"]
    MNT -- "Tidak" --> AUTO["vendor/autoload.php"]
    AUTO --> BOOT["bootstrap/app.php"]
    BOOT --> RT["routes/web.php, routes/api.php, /up"]
    RT --> CTRL["Middleware & Controller"]
    CTRL --> VIEW["Render Blade / Respon JSON"]

    VIEW --> VCHK{"public/hot ada?"}
    VCHK -- "Ya (mode dev)" --> HMR["@vite -> Vite Dev Server (HMR)"]
    VCHK -- "Tidak (mode build)" --> MAN["@vite -> public/build/manifest.json"]
    VIEW --> AST["asset() & Storage::url()<br/>-> /images/* dan /storage/*"]

    HMR --> BR
    MAN --> BR
    AST --> BR
```

## Development vs production, keamanan, dan troubleshooting

### Document root dan perbedaan path lokal vs production

Kesalahan paling fatal saat deploy Laravel adalah menaruh seluruh folder proyek di dalam `public_html/` (atau menjadikan root repo sebagai `DocumentRoot`). Kalau itu terjadi, siapa pun bisa membuka `https://domainkamu.com/.env` dari browser dan membaca password database, `APP_KEY`, `MIDTRANS_SERVER_KEY`, sampai `FONNTE_TOKEN`.

Di mesin lokal XAMPP (`c:\xampp\htdocs\asri-boarding-house`), biasakan menjalankan aplikasi lewat `php artisan serve` (`composer run dev`) atau buat Apache VirtualHost yang `DocumentRoot`-nya menunjuk langsung ke `c:\xampp\htdocs\asri-boarding-house\public`. Hindari mengakses lewat `http://localhost/asri-boarding-house/public/` karena path relatif root seperti `/storage/...` dari `CustomerReview::fotoUrl` dan aset tertentu bisa melenceng, plus folder root proyeknya sendiri masih berada di bawah `htdocs`.

Di shared hosting produksi yang memisahkan `public_html/` dan `asri-core/`, ada empat hal yang wajib dicek setelah upload:
1. Tiga path relatif di `public_html/index.php` (`$maintenancePath`, `$autoloadPath`, `$bootstrapPath`) harus diubah dari `/../` menjadi `/../asri-core/` agar menunjuk ke folder inti yang benar.
2. Symlink `public_html/storage` harus dibuat manual mengarah ke `../asri-core/storage/app/public` (lewat `ln -s` di SSH atau script symlink hosting), karena `php artisan storage:link` bawaan hanya membuat tautan di `public_path('storage')` milik `asri-core/public/storage`.
3. Nilai `APP_URL` di `.env` wajib sesuai domain HTTPS aktif (misalnya `https://asriboardinghouse.evory.id`), karena `config/filesystems.php` dan helper URL menggunakannya saat membentuk tautan penuh.
4. Pastikan file `public/hot` tidak ikut ter-upload ke `public_html/`, sementara isi `public/build/` sudah dibangun lewat `npm run build` agar browser tidak menembak port `5173`.

### Keamanan file statis dan file unggahan

Lapisan pertahanan pertama ada di `public/.htaccess` lewat `Options -Indexes` yang menutup akses browsing isi folder. Di sisi aplikasi, setiap form unggah sudah memvalidasi `image`, daftar ekstensi ketat (`mimes:jpg,jpeg,png` atau `webp`), dan batas ukuran `max:2048` (2 MB). Penyimpanan memakai `$file->store(..., 'public')` juga mengganti nama file asli menjadi hash acak 40 karakter sehingga nama file aneh atau upaya path traversal tidak lolos ke disk.

Hal yang sering luput adalah sifat akses di `storage/app/public/`: begitu symlink `public/storage` aktif, Apache atau LiteSpeed melayani setiap file di dalamnya langsung tanpa melewati middleware login Laravel. Untuk foto `kamar/`, `galleries/`, `reviews/`, dan `settings/` itu memang wajar karena tampil di landing page. Beda ceritanya untuk `nota_pengeluaran/` (struk kas keluar atau klaim kerusakan) dan `keluhan/` (foto keluhan penghuni), karena siapa pun yang tahu URL acaknya bisa membukanya tanpa login. Kalau nanti struk atau foto keluhan dianggap dokumen internal, pindahkan penyimpanannya ke disk `local` (`storage/app/private`) lalu layani lewat controller ber-middleware `auth` atau signed URL sementara (`'serve' => true` sudah aktif di disk `local` pada `config/filesystems.php`).

Sebagai pengaman tambahan di Apache atau LiteSpeed bila suatu saat ada file berbahaya menyelinap ke folder unggahan, taruh `.htaccess` khusus di dalam `storage/app/public/` untuk menolak eksekusi `.php`, `.phtml`, dan `.phar` (misalnya `<FilesMatch "\.(php|phtml|phar)$"> Require all denied </FilesMatch>`). Sebelum rilis luas, tambahkan juga `Disallow: /admin`, `Disallow: /penyewa`, dan `Disallow: /api` di `public/robots.txt` supaya bot tidak membuang kuota crawl di rute terproteksi, lalu ganti `public/favicon.ico` yang masih 0 byte dengan ikon asli Asri Boarding House.

### Masalah umum dan cara membereskannya

| Gejala di browser atau log | Penyebab yang paling sering terjadi | Cara memperbaiki |
| --- | --- | --- |
| Halaman utama (`/`) terbuka, tapi semua rute lain (`/login`, `/admin`, `/galeri`) kena Apache 404 | Modul `mod_rewrite` mati atau `AllowOverride None` di konfigurasi Apache/VirtualHost sehingga `public/.htaccess` diabaikan. | Aktifkan `mod_rewrite` di `httpd.conf` XAMPP dan setel `AllowOverride All` pada blok `<Directory ".../public">`, lalu restart Apache. |
| Muncul 403 Forbidden saat membuka situs atau membuka foto di `/storage/...` | `DocumentRoot` salah mengarah ke folder tanpa `index.php`, `Options +FollowSymLinks` nonaktif, atau di server Linux izin direktori induk `storage/` kekurangan bit eksekusi (`+x`). | Arahkan `DocumentRoot` ke `public/` (atau `public_html/`), aktifkan `FollowSymLinks`, dan setel izin folder ke `755`/`775` serta file ke `644`. |
| Error `Vite manifest not found at: .../public/build/manifest.json` | Folder `public/build/` belum ada (karena di-ignore Git) dan Vite dev server tidak sedang menyala. | Jalankan `npm install` lalu `npm run build`, atau nyalakan `npm run dev` / `composer run dev` saat pengembangan lokal. |
| Tampilan polos tanpa CSS/JS dan DevTools menampilkan `ERR_CONNECTION_REFUSED` ke port `5173` | File `public/hot` tertinggal setelah Vite dev server tertutup mendadak atau tidak sengaja ikut ter-upload ke server produksi. | Hapus file `public/hot`, lalu jalankan `npm run build` kalau aset produksi di `public/build/` belum ter-update. |
| Foto kamar, galeri, keluhan, atau bukti nota di `/storage/...` pecah (404) | Symlink `public/storage` belum dibuat (seperti kondisi workspace lokal sekarang) atau target symlink patah setelah folder proyek dipindah. | Hapus symlink lama bila ada, lalu jalankan `php artisan storage:link`. Di Windows tanpa hak admin, buka PowerShell sebagai Administrator atau buat junction `mklink /J public\storage storage\app\public`; di shared hosting gunakan `ln -s` ke `asri-core/storage/app/public`. |
| Preview gambar hero di Pengaturan Admin pecah, padahal hero di landing page tampil normal | `hero_image` masih memakai nilai default `'images/hero-dummy.png'`, sedangkan `resources/views/admin/settings/index.blade.php` baris 102 selalu menempelkan prefix `storage/` untuk path non-HTTP. | Unggah gambar hero baru dari form Pengaturan Admin (akan tersimpan di `settings/`), atau samakan logika cek `str_starts_with($heroImg, 'images/')` di view tersebut seperti `resources/views/landing/index.blade.php`. |
| Browser menampilkan teks polos `Error: Composer autoloader not found` atau `Fatal Error: Failed to handle the incoming request.` (HTTP 500) | Penjaga `$terminateWithError` di `public/index.php` mendeteksi `vendor/autoload.php` hilang, `bootstrap/app.php` tidak ditemukan (path salah saat split `public_html/`), atau terjadi crash fatal saat booting. | Jalankan `composer install`, cocokkan tiga path relatif di `index.php`, dan cek detail exception-nya di `apache/logs/error.log` (XAMPP) atau log error PHP server. |
