# Bedah konfigurasi root dan alur build Asri Boarding House

Kalau kamu baru membuka repositori `asri-boarding-house`, lima file konfigurasi di direktori root ini yang sebenarnya mengatur hampir seluruh pondasi proyek sebelum satu baris pun kode controller atau Blade sempat jalan: `composer.json`, `package.json`, `postcss.config.js`, `tailwind.config.js`, dan `vite.config.js`. Kelimanya menangani dua jalur besar yang saling bertemu di folder `public/`: ekosistem PHP/Laravel di sisi backend dan pipeline bundling aset CSS/JS di sisi frontend.

Beberapa hal di proyek ini baru kelihatan waktu kelima file itu dibandingkan langsung dengan kode di `app/` dan `resources/`. Misalnya, `composer run dev` ternyata memanggil `concurrently` dari `node_modules/` untuk menyalakan server Laravel, queue worker, dan Vite sekaligus. Lalu `package.json` memuat `tailwindcss` v3 berdampingan dengan `@tailwindcss/vite` v4, padahal pipeline aktifnya masih jalan di jalur PostCSS Tailwind v3. Ada juga beberapa kelas warna Tailwind di folder `app/` yang diam-diam terbuang dari hasil build karena `tailwind.config.js` belum memindai direktori `app/`.

## Daftar file dan peran singkatnya

Kelima file di root proyek ini berpasangan dengan dua lockfile (`composer.lock` dan `package-lock.json`) yang mengunci versi persis seluruh paket agar hasil instalasi di laptop satu developer sama dengan mesin lain.

| File di root | Ukuran | Peran utama di proyek |
| --- | --- | --- |
| `composer.json` | 95 baris | Daftar dependensi PHP (88 paket produksi dan 36 paket dev di `composer.lock`), pemetaan autoload PSR-4, skrip CLI (`setup`, `dev`, `test`, seeder), dan hook auto-discovery paket Laravel. |
| `package.json` | 23 baris | Daftar 11 devDependencies JavaScript/CSS (terkunci menjadi 426 paket di `package-lock.json`), deklarasi format ES Module (`"type": "module"`), serta skrip `dev`, `build`, dan `prod`. |
| `postcss.config.js` | 6 baris | Pengatur urutan transformasi CSS saat Vite memproses stylesheet: menjalankan Tailwind CSS lebih dulu, lalu meneruskannya ke Autoprefixer. |
| `tailwind.config.js` | 23 baris | Pengaturan mesin Tailwind CSS v3: strategi dark mode berbasis kelas `.dark`, pola file yang dipindai (`content`), tambahan font `Plus Jakarta Sans` dan `Space Grotesk`, serta plugin `@tailwindcss/forms`. |
| `vite.config.js` | 11 baris | Konfigurasi bundler frontend Vite dan `laravel-vite-plugin`: mendaftarkan tiga entry point (`app.css`, `app.js`, dan `guest-chat.js`) plus fitur auto-refresh browser saat template Blade atau route berubah. |

## Isi dan pengaturan penting tiap file

### `composer.json`

Pada bagian identitas di baris 1 sampai 7, nama proyek masih dibiarkan memakai nilai bawaan skeleton Laravel (`"name": "laravel/laravel"`, `"type": "project"`, lisensi `"MIT"`). Bagian ini tidak memengaruhi jalannya aplikasi, tetapi langsung menunjukkan bahwa struktur awalnya diturunkan dari starter resmi Laravel 12.

Masuk ke blok `require` (baris 8 sampai 14), cuma ada lima entri utama yang wajib terpasang di server produksi:
- `php: ^8.2` sebagai syarat minimum runtime PHP.
- `laravel/framework: ^12.0` (terkunci di `v12.61.0` pada `composer.lock`), yang membawa inti framework sekaligus dependensi transitif penting seperti `guzzlehttp/guzzle` (`7.11.0`) untuk panggilan HTTP client dan `symfony/mailer` (`v7.4.12`) untuk pengiriman email.
- `dompdf/dompdf: ^3.1` (terkunci `v3.1.5`) untuk merender HTML menjadi file PDF di sisi server. Proyek ini memakai Dompdf secara langsung tanpa paket wrapper tambahan seperti `barryvdh/laravel-dompdf`.
- `laravel/socialite: ^5.27` (terkunci `v5.27.0`) untuk autentikasi OAuth 2.0 lewat akun Google.
- `laravel/tinker: ^2.10.1` (terkunci `v2.11.1`) untuk konsol REPL interaktif lewat `php artisan tinker`.

Di blok `require-dev` (baris 15 sampai 24), terdapat delapan paket pendukung kerja lokal dan pengujian yang tidak perlu dipasang di server produksi: `fakerphp/faker` (`v1.24.1`) untuk data dummy factory dan seeder, `laravel/breeze` (`v2.4.2`) yang dulunya dipakai sebagai scaffolding awal autentikasi dan Blade, `laravel/pail` (`v1.2.7`) untuk memantau log secara real-time di terminal, `laravel/pint` (`v1.29.1`) sebagai code formatter PHP (belum ada file `pint.json`, jadi ia memakai preset default Laravel), serta `laravel/sail` (`v1.61.0`) untuk lingkungan Docker meskipun di root proyek belum ada `compose.yaml` atau `docker-compose.yml`. Tiga paket terakhir khusus untuk testing dan pelaporan error CLI: `mockery/mockery` (`1.6.12`), `nunomaduro/collision` (`v8.9.4`), dan `phpunit/phpunit` (`11.5.55`).

Pemetaan autoload PSR-4 diatur di blok `autoload` dan `autoload-dev` (baris 25 sampai 36):

```json
"autoload": {
    "psr-4": {
        "App\\": "app/",
        "Database\\Factories\\": "database/factories/",
        "Database\\Seeders\\": "database/seeders/"
    }
},
"autoload-dev": {
    "psr-4": {
        "Tests\\": "tests/"
    }
}
```

Berkat aturan itu, Composer membangun `vendor/autoload.php` sehingga class di `app/`, 1 factory di `database/factories/`, 12 seeder di `database/seeders/`, dan 135 file pengujian di `tests/` bisa langsung dipanggil lewat namespace tanpa `require` manual.

Blok `scripts` (baris 37 sampai 78) berisi kombinasi skrip pintasan harian tim dan hook otomatis Composer. Skrip pintasan yang bisa kamu jalankan lewat `composer run <nama>` (atau singkatnya `composer <nama>`) meliputi:

| Skrip Composer | Perintah yang dijalankan | Catatan pemakaian |
| --- | --- | --- |
| `setup` | `composer install`, salin `.env.example` ke `.env` bila belum ada, `artisan key:generate`, `artisan migrate --force`, `npm install`, `npm run build` | Inisialisasi cepat proyek baru. Belum menyertakan `php artisan storage:link` dan belum mengisi data seeder, jadi dua perintah itu tetap perlu dijalankan terpisah. |
| `dev` | `Composer\Config::disableProcessTimeout` lalu `npx concurrently` menyalakan `php artisan serve`, `php artisan queue:listen --tries=1 --timeout=0`, dan `npm run dev` dengan `--kill-others` | Satu terminal untuk menjalankan web server lokal, worker antrean email/WA, dan Vite HMR sekaligus. Mematikan satu proses otomatis menghentikan dua proses lainnya. |
| `test` | `php artisan config:clear --ansi` diikuti `php artisan test` | Sengaja membersihkan cache konfigurasi dulu agar file `bootstrap/cache/config.php` tidak menimpa pengaturan database SQLite `:memory:` dari `phpunit.xml`. |
| `db:fresh-seed` | `php artisan migrate:fresh --seed --ansi` | Mereset seluruh tabel database dan mengisi ulang data awal seeder. |
| `db:seed` | `php artisan db:seed --ansi` | Menjalankan seeder tanpa menghapus tabel. |

Di bawah skrip pintasan itu ada lima hook siklus hidup Composer: `post-autoload-dump` memicu `Illuminate\Foundation\ComposerScripts::postAutoloadDump` dan `php artisan package:discover` agar daftar service provider paket di `bootstrap/cache/packages.php` selalu sinkron; `post-update-cmd` menerbitkan ulang aset vendor lewat `vendor:publish --tag=laravel-assets --force`; `post-root-package-install` dan `post-create-project-cmd` merupakan peninggalan instalasi awal Laravel (membuat `.env`, `APP_KEY`, file SQLite fallback, dan migrasi); lalu `pre-package-uninstall` membersihkan cache sebelum paket dicopot.

Sisanya di baris 79 sampai 95 mengatur perilaku resolver Composer. Opsi `"dont-discover": []` di blok `extra.laravel` mengizinkan semua paket Laravel mendaftarkan provider secara otomatis. Di blok `config`, `"optimize-autoloader": true` menyuruh Composer selalu membentuk classmap yang cepat di `vendor/composer/autoload_classmap.php` setiap autoload di-dump, `"preferred-install": "dist"` mengambil arsip rilis terkompresi daripada clone Git, `"sort-packages": true` merapikan urutan alfabet saat menambah paket baru, dan `allow-plugins` mengizinkan `pestphp/pest-plugin` (meski suite test proyek ini memakai PHPUnit) serta `php-http/discovery`. Dua baris terakhir (`"minimum-stability": "stable"` dan `"prefer-stable": true`) memastikan Composer hanya menarik versi rilis stabil.

### `package.json`

Ukurannya cuma 23 baris. Setelah `$schema`, dua baris awal langsung menyetel `"private": true` (mencegah proyek tak sengaja terpublikasi ke registry NPM) dan `"type": "module"`. Pengaturan `"type": "module"` ini alasan kenapa `postcss.config.js`, `tailwind.config.js`, dan `vite.config.js` ditulis memakai sintaks ES Module (`import` dan `export default`) alih-alih `require()` dan `module.exports`.

Pada blok `scripts` (baris 5 sampai 9) tersedia tiga perintah:
- `npm run dev` menjalankan `vite` untuk menyalakan server pengembangan lokal dengan Hot Module Replacement (HMR) dan menulis file penanda `public/hot`.
- `npm run build` menjalankan `vite build` untuk mengompilasi CSS dan JS menjadi bundle statis ter-minify dan ber-hash di dalam `public/build/`.
- `npm run prod` menjalankan `npx concurrently` untuk `php artisan serve` dan `php artisan queue:listen --tries=1 --timeout=0` tanpa Vite dev server. Meski namanya `prod`, skrip ini sebenarnya alat bantu simulasi di laptop lokal setelah `npm run build` agar kamu bisa mengetes aplikasi memakai aset produksi hasil kompilasi, bukan perintah untuk menjalankan server live sungguhan.

Seluruh 11 paket NPM di baris 10 sampai 22 masuk ke `devDependencies` tanpa blok `dependencies` sama sekali. Polanya wajar di proyek Laravel tradisional karena server produksi tidak menjalankan proses Node.js di runtime; semua paket JS/CSS cuma dibutuhkan waktu proses build untuk menghasilkan file statis.

| Paket di `devDependencies` | Rentang di `package.json` | Versi di `package-lock.json` | Fungsinya di proyek |
| --- | --- | --- | --- |
| `vite` | `^7.0.7` | `7.3.5` | Dev server (HMR) dan bundler produksi berbasis Rollup untuk CSS dan JS. |
| `laravel-vite-plugin` | `^2.0.0` | `2.1.0` | Penghubung Vite dengan Laravel: membuat `public/hot`, mengatur `public/build/manifest.json`, dan menangani auto-refresh file Blade/route. |
| `tailwindcss` | `^3.1.0` | `3.4.19` | Engine utilitas CSS utama yang benar-benar dipakai saat build lewat PostCSS. |
| `@tailwindcss/forms` | `^0.5.2` | `0.5.11` | Plugin reset gaya elemen form (`input`, `select`, `textarea`, `checkbox`) yang didaftarkan di `tailwind.config.js`. |
| `postcss` | `^8.4.31` | `8.5.26` | Pengolah pipeline CSS yang memanggil plugin Tailwind dan Autoprefixer. |
| `autoprefixer` | `^10.4.2` | `10.5.0` | Menambahkan prefix vendor CSS (`-webkit-`, dll.) secara otomatis pada hasil kompilasi. |
| `alpinejs` | `^3.4.2` | `3.15.12` | Framework JS reaktif ringan untuk dropdown, modal, toast, akordeon FAQ, tab akun, dan toggle tema gelap/terang. |
| `axios` | `^1.11.0` | `1.20.0` | HTTP client yang dikonfigurasi di `resources/js/bootstrap.js` dan diekspos ke `window.axios`. |
| `concurrently` | `^9.0.1` | `9.2.4` | Menjalankan beberapa proses CLI sekaligus pada `composer run dev` dan `npm run prod`. |
| `@tailwindcss/vite` | `^4.0.0` | `4.3.0` | Plugin Vite untuk Tailwind v4 (bawaan template Laravel 12). Saat ini tidak diimpor di `vite.config.js` dan tidak aktif di pipeline build. |
| `@mermaid-js/mermaid-cli` | `^11.15.0` | `11.17.0` | Utilitas CLI (`mmdc`) untuk merender 167 file diagram `.mmd` di folder `Blueprint/` menjadi gambar. Tidak dipakai saat aplikasi web berjalan. |

Perhatikan keberadaan `@tailwindcss/vite` (`4.3.0`) di tabel itu. Karena tetap tercantum di `package.json`, `package-lock.json` ikut menarik dependensi internal Tailwind v4 (`@tailwindcss/node`, `@tailwindcss/oxide`, dan salinan nested `tailwindcss@4.3.0`), padahal CSS aplikasi masih sepenuhnya dibangun oleh `tailwindcss@3.4.19` via PostCSS.

### `postcss.config.js`

Isinya hanya enam baris dan bekerja diam-diam di belakang Vite:

```js
export default {
    plugins: {
        tailwindcss: {},
        autoprefixer: {},
    },
};
```

Vite punya dukungan bawaan untuk PostCSS, jadi setiap kali Vite memproses file CSS (`resources/css/app.css`), ia otomatis mencari `postcss.config.js` di root proyek. Urutan dua plugin di sini sengaja dibuat begitu. Plugin `tailwindcss` berjalan pertama untuk membaca `tailwind.config.js`, memindai file sumber, dan mengekspansi direktif `@tailwind base`, `@tailwind components`, `@tailwind utilities`, `@apply`, `@layer`, serta `@screen` menjadi CSS standar. Setelah semua aturan CSS selesai dibentuk, barulah `autoprefixer` menyisir hasilnya dan menambahkan prefix browser yang diperlukan.

### `tailwind.config.js`

File 23 baris ini mengatur perilaku Tailwind CSS v3 yang dipanggil oleh PostCSS. Ada empat blok konfigurasi di dalamnya:

1. Strategi dark mode: `darkMode: 'class'` (baris 6). Semua utilitas berawalan `dark:` (seperti `dark:bg-slate-800` atau `dark:text-slate-100`) aktif ketika elemen `<html>` memiliki kelas `dark`. Penambahan dan penghapusan kelas itu ditangani oleh skrip inline anti-flicker di tiga layout utama (`layouts/app.blade.php`, `layouts/guest.blade.php`, dan `layouts/landing.blade.php`) agar layar tidak sempat berkedip putih saat halaman dimuat, lalu dilanjutkan oleh komponen Alpine `themeToggle` di `resources/js/app.js` (baris 40 sampai 60) saat pengguna menekan tombol ganti tema di topbar.
2. Jalur pemindaian kelas (`content`, baris 7 sampai 11):
   - `./vendor/laravel/framework/src/Illuminate/Pagination/resources/views/*.blade.php` supaya tombol pagination bawaan Laravel (`$items->links()`) tetap mendapat styling Tailwind.
   - `./resources/views/**/*.blade.php` untuk memindai seluruh 143 template Blade.
   - `./resources/js/**/*.js` karena kode JavaScript ikut menempelkan kelas utilitas secara dinamis; contohnya `resources/js/app.js` menambahkan `opacity-50`, `cursor-not-allowed`, `pointer-events-none` pada tautan Google OAuth, dan `resources/js/components/guest-chat.js` membangun elemen gelembung chat lengkap dengan kelas seperti `bg-yellow-400`, `shadow-[2px_2px_0px_0px_#000000]`, dan `text-[9px]`.
   Satu celah yang terlihat jelas: `./app/**/*.php` tidak terdaftar di array `content`, padahal ada empat class PHP di `app/` yang mengembalikan string kelas Tailwind untuk badge dan kalender. Akibatnya, beberapa kelas warna yang hanya ditulis di sana ikut hilang dari hasil build.
3. Perluasan tema (`theme.extend`, baris 13 sampai 20): hanya menambahkan dua definisi `fontFamily`, yaitu `sans` dengan `Plus Jakarta Sans` (menimpa urutan pertama dari `defaultTheme.fontFamily.sans`) dan `heading` dengan `Space Grotesk` (menghasilkan kelas utilitas `font-heading` yang dipakai di 14 tempat pada template Blade). Tidak ada palet warna atau ukuran shadow kustom di file ini karena tema Neo-Brutalisme proyek ditaruh di `resources/css/app.css` memakai CSS custom properties (`--neo-border-color`, `--neo-focus-ring-color`, `--neo-shadow-1` sampai `--neo-shadow-8`) dan kelas komponen `.admin-*` di dalam `@layer components` serta `@layer utilities`.
4. Plugin (`plugins: [forms]`, baris 22): mengaktifkan `@tailwindcss/forms` supaya elemen form bawaan browser punya gaya dasar seragam sebelum ditimpa aturan border tebal 4px dan sudut tajam (`rounded-none`) dari `resources/css/app.css`.

### `vite.config.js`

Konfigurasi Vite di proyek ini sangat ringkas (11 baris) karena hampir seluruh setelan konvensi Laravel sudah diurus oleh `laravel-vite-plugin`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: [
                'resources/css/app.css',
                'resources/js/app.js',
                'resources/js/components/guest-chat.js',
            ],
            refresh: true,
        }),
    ],
});
```

Tiga entry point pada `input` dipisah sesuai kebutuhan halaman. Entry `resources/css/app.css` dan `resources/js/app.js` menjadi aset inti yang dimuat hampir di seluruh aplikasi (portal admin, portal penyewa, halaman auth, dan landing page). Sementara itu, `resources/js/components/guest-chat.js` sengaja dijadikan entry point ketiga yang terpisah supaya skrip live chat tamu berukuran sekitar 8,7 KB itu cuma diunduh oleh pengunjung publik yang memuat komponen `guest-chat-widget.blade.php`, tidak membebani halaman login maupun panel admin.

Opsi `refresh: true` mengaktifkan daftar path pantauan bawaan `laravel-vite-plugin` (`app/Livewire/**`, `app/View/Components/**`, `lang/**`, `resources/lang/**`, `resources/views/**`, dan `routes/**`). Begitu kamu menyimpan perubahan di salah satu template Blade atau file route saat `npm run dev` menyala, Vite langsung me-reload tab browser tanpa perlu tekan `F5`. Karena opsi `buildDirectory` tidak diubah, hasil build otomatis jatuh ke `public/build/` bersama `public/build/manifest.json`.

## Nyambung ke mana saja

Tiap perubahan di lima file root langsung menyentuh autoload class PHP, tampilan Blade, artefak di `public/`, perintah CLI, hingga integrasi layanan eksternal.

### Folder inti proyek (`app/`, `resources/`, `public/`, `bootstrap/`, `database/`, `tests/`, dan `Blueprint/`)

- `app/`: seluruh class di sini dimuat lewat autoload `App\` di `composer.json`. Beberapa titik sambung utamanya: `app/Providers/AppServiceProvider.php` (baris 48 sampai 51) mengikat `PdfGeneratorInterface` ke `App\Services\DompdfGenerator` yang membungkus `dompdf/dompdf`; `app/Http/Controllers/Auth/SocialiteController.php` memanggil facade `Laravel\Socialite\Facades\Socialite`; `app/View/Components/AppLayout.php` dan `GuestLayout.php` ikut dipantau oleh `refresh: true` di `vite.config.js`. Di samping itu, `app/Models/NotifikasiKhusus.php`, `app/Models/Peraturan.php`, `app/Models/Tagihan.php`, dan `app/Services/CalendarStyleHelper.php` mengembalikan string kelas Tailwind yang dirender di Blade, meski belum masuk daftar `content` Tailwind.
- `resources/`: menjadi sumber mentah bagi Vite dan Tailwind. `resources/css/app.css` (352 baris) memanggil direktif Tailwind v3 dan mendefinisikan token Neo-Brutalisme plus kelas `.admin-*`. `resources/js/app.js` (132 baris) mengimpor `resources/js/bootstrap.js` (setup `window.axios` dengan header `X-Requested-With: XMLHttpRequest`) dan `alpinejs`, lalu mendaftarkan `window.Alpine`, komponen `themeToggle`, serta `initOAuthProtection` untuk mencegah klik ganda pada tautan `/auth/google`. `resources/js/components/guest-chat.js` (450 baris) mengatur widget live chat publik dengan `fetch()` dan polling 4 sampai 8 detik. Di sisi template, ada lima file Blade yang menembak directive `@vite`:
  - `resources/views/layouts/app.blade.php` (baris 19): memuat `app.css` dan `app.js`.
  - `resources/views/layouts/guest.blade.php` (baris 16): memuat `app.css` dan `app.js`.
  - `resources/views/layouts/landing.blade.php` (baris 38): memuat `app.css` dan `app.js`.
  - `resources/views/components/guest-chat-widget.blade.php` (baris 95): memuat `guest-chat.js` secara terpisah.
  - `resources/views/welcome.blade.php` (baris 15): sisa template bawaan Laravel yang tidak dipetakan di `routes/web.php`.
- `public/`: menjadi titik temu antara backend dan frontend. `public/index.php` memuat `vendor/autoload.php` hasil Composer sebelum mem-boot aplikasi. Di folder yang sama, Vite menulis `public/hot` saat mode dev atau `public/build/manifest.json` bersama tiga bundle di `public/build/assets/` (`app-BXhenl70.css` 135 KB, `app-DqpBXtgJ.js` 99 KB, `guest-chat-BWzbPxsw.js` 8,7 KB) saat mode build. Keduanya (`public/build` dan `public/hot`) masuk `.gitignore`.
- `bootstrap/`: setiap `composer install`, `composer update`, atau `composer dump-autoload` selesai, hook `post-autoload-dump` memanggil `php artisan package:discover` yang membangun ulang `bootstrap/cache/packages.php`. Saat ini file tersebut mencatat 8 paket ter-discover (`laravel/breeze`, `laravel/pail`, `laravel/sail`, `laravel/socialite`, `laravel/tinker`, `nesbot/carbon`, `nunomaduro/collision`, dan `nunomaduro/termwind`). Sementara `bootstrap/app.php` mengatur pengecualian enkripsi cookie `guest_chat_token` supaya bisa dibaca langsung oleh `guest-chat.js` di browser, serta membuka pengecualian CSRF untuk webhook Midtrans.
- `database/`, `tests/`, dan `Blueprint/`: `composer.json` memetakan namespace `Database\Factories\` (1 factory), `Database\Seeders\` (12 seeder untuk `composer db:seed` dan `composer db:fresh-seed`), dan `Tests\` (135 file test yang dijalankan `composer test` lewat `phpunit.xml` dengan bootstrap `vendor/autoload.php`). Sementara folder `Blueprint/` menyimpan 167 file diagram `.mmd` yang memakai `@mermaid-js/mermaid-cli` dari `package.json` saat dirender jadi gambar.

### Perintah CLI, `vendor/`, dan `node_modules/`

Dua folder besar yang sengaja masuk `.gitignore` adalah `vendor/` (dibentuk dari `composer.json` dan `composer.lock`) dan `node_modules/` (dibentuk dari `package.json` dan `package-lock.json`). Keduanya menjadi tempat tinggal seluruh binary dan pustaka yang dipakai perintah harian:
- Jalur PHP/Composer: `composer install`, `composer dump-autoload`, `composer run setup`, `composer run dev`, `composer test`, `composer db:fresh-seed`, `composer db:seed`, `vendor/bin/pint`, serta semua perintah `php artisan` (`serve`, `queue:listen`, `migrate`, `package:discover`, `tinker`, `pail`, `storage:link`).
- Jalur Node/NPM: `npm install`, `npm ci`, `npm run dev`, `npm run build`, `npm run prod`, plus binary di `node_modules/.bin/` seperti `vite`, `tailwindcss`, `concurrently`, dan `mmdc` (`@mermaid-js/mermaid-cli`).

### Layanan pihak ketiga, fitur proyek, dan aset yang lewat CDN

Tidak semua integrasi eksternal punya paket terpisah di `composer.json` atau `package.json`. Sebagian fitur memakai paket khusus, sementara lainnya cukup memanggil HTTP client bawaan Laravel atau memuat skrip CDN langsung di Blade.

| Fitur / layanan di proyek | Paket yang dipakai | Jalur pemakaian di kode |
| --- | --- | --- |
| Google OAuth 2.0 | `laravel/socialite` (`composer.json`) | Kredensial di `config/services.php` (`google.*`), proses login/callback di `app/Http/Controllers/Auth/SocialiteController.php`, plus proteksi klik ganda `initOAuthProtection` di `resources/js/app.js`. |
| Payment gateway Midtrans | Tidak ada SDK khusus; memakai `Http::` bawaan `laravel/framework` (`guzzlehttp/guzzle`) | `app/Services/MidtransService.php` menembak Snap API, `Penyewa\ReservasiController` memakai `Http::withBasicAuth()` untuk fallback cek status, webhook ditangani `MidtransCallbackController` dan `MidtransReservasiCallbackController`. Di sisi browser, `snap.js` dimuat langsung dari CDN Midtrans di `penyewa/dashboard.blade.php`, `penyewa/tagihan/show.blade.php` (via `config('midtrans.snap_url')`), dan `reservasi/show.blade.php`. |
| WhatsApp API Fonnte | Tidak ada SDK khusus; memakai `Http::` (`guzzlehttp/guzzle`) + Queue Laravel | `app/Services/FonnteService.php` mengirim POST ke `https://api.fonnte.com/send` memakai token di `config/fonnte.php`. Pengiriman massal atau event-driven lewat `NotifikasiService` dan `KirimNotifikasiKustomJob` diproses oleh `php artisan queue:listen` (lokal) atau worker produksi. |
| PDF laporan & kuitansi | `dompdf/dompdf` (`composer.json`) untuk server; `html2pdf.js` CDN untuk browser | `Admin\LaporanController` dan `Admin\PenyewaController` memanggil `PdfGeneratorInterface` (`DompdfGenerator`); `Admin\PengeluaranController` menginstansiasi `new \Dompdf\Dompdf()` langsung. Berbeda dengan kuitansi tagihan di `resources/views/nota/cetak.blade.php` yang merender PDF langsung di browser memakai `html2pdf.js` dari Cloudflare CDN agar beban server tetap nol. |
| Email notifikasi & reset password | `symfony/mailer` (transitif di `laravel/framework`) | `App\Mail\NotificationMail`, `App\Mail\TagihanBulanMail`, dan `BaseResetPasswordNotification` mengimplementasikan `ShouldQueue`, sehingga sangat bergantung pada proses queue worker yang ikut dinyalakan `composer run dev` atau `npm run prod`. |
| Font, grafik, dan animasi UI | CDN eksternal (tidak masuk `package.json` / Vite) | Font `Plus Jakarta Sans` dan `Space Grotesk` diambil dari Google Fonts di `layouts/app`, `guest`, `landing`, dan `email`. Grafik dashboard memakai Chart.js dari jsDelivr (`admin/dashboard.blade.php`, `penyewa/dashboard.blade.php`), sedangkan animasi scroll landing page memakai GSAP + ScrollTrigger dari jsDelivr (`layouts/landing.blade.php`). |

Satu catatan kecil soal `axios`: meskipun `package.json` memasang `axios` dan `resources/js/bootstrap.js` mengeksposnya ke `window.axios`, hampir semua panggilan AJAX di proyek saat ini (termasuk `guest-chat.js`, kalender admin, dan tracking klik WhatsApp) menggunakan API `fetch()` bawaan browser. `window.axios` tetap ikut ter-bundle di `app-DqpBXtgJ.js` dan siap dipakai kalau nanti ada fitur baru yang membutuhkannya.

## Hubungan antar-file dan alur build-nya

Kalau dilihat dari sudut pandang sehari-hari saat ngoding, `composer.json` dan `package.json` sebenarnya sudah disambungkan di satu pintu masuk. Ketika kamu mengetik `composer run dev`, Composer menonaktifkan batas waktu eksekusi prosesnya lalu memanggil `npx concurrently` milik `package.json`. Dari situ tiga proses berjalan paralel: `php artisan serve` (mengandalkan autoload `vendor/` dari `composer.json`), `php artisan queue:listen` (menangani job WA dan email), serta `npm run dev` yang mengeksekusi Vite.

Begitu Vite mulai bekerja (baik lewat `npm run dev` maupun `npm run build`), ia membaca `vite.config.js` dalam mode ES Module karena `"type": "module"` di `package.json`. Plugin `laravel-vite-plugin` lalu memberitahu Vite bahwa ada tiga titik masuk yang harus diproses: `resources/css/app.css`, `resources/js/app.js`, dan `resources/js/components/guest-chat.js`.

Pada jalur CSS, Vite mendeteksi keberadaan `postcss.config.js` di root lalu menyerahkan `resources/css/app.css` ke PostCSS. PostCSS memanggil plugin `tailwindcss` (v3.4.19), yang membaca `tailwind.config.js` untuk mengambil aturan `darkMode: 'class'`, font `Plus Jakarta Sans` dan `Space Grotesk`, plugin `@tailwindcss/forms`, serta memindai seluruh template Blade dan file JS sesuai daftar `content`. Mesin JIT Tailwind cuma membangkitkan kelas utilitas yang benar-benar ditemukan di file-file tersebut, lalu menggabungkannya dengan token Neo-Brutalisme dan kelas `.admin-*` dari `app.css`. Output CSS itu kemudian melewati `autoprefixer` untuk penambahan prefix browser, dan terakhir di-minify oleh Vite kalau sedang menjalankan `npm run build`.

Pada jalur JavaScript, Vite memproses `resources/js/app.js` (ikut menarik `resources/js/bootstrap.js`, `axios`, dan `alpinejs` dari `node_modules/`) serta memproses `resources/js/components/guest-chat.js` sebagai berkas terpisah.

Ujung dari proses Vite bercabang tergantung mode yang sedang dipakai:
- Saat `npm run dev` aktif, `laravel-vite-plugin` menulis file `public/hot` berisi URL dev server Vite (biasanya `http://[::1]:5173` atau `http://127.0.0.1:5173`). Setiap kali Blade merender `@vite(...)`, Laravel melihat `public/hot` ada, mengabaikan `public/build/manifest.json`, dan mencetak tag `<script>` / `<link>` yang menunjuk langsung ke port `5173` agar HMR dan auto-refresh jalan.
- Saat `npm run build` dijalankan, Vite mengompilasi ketiga entry point ke `public/build/assets/` dengan suffix content hash (`app-BXhenl70.css`, `app-DqpBXtgJ.js`, `guest-chat-BWzbPxsw.js`) dan mencatat pemetaannya di `public/build/manifest.json`. Karena tidak ada file `public/hot`, directive `@vite(...)` di `layouts/app.blade.php`, `layouts/guest.blade.php`, `layouts/landing.blade.php`, dan `components/guest-chat-widget.blade.php` membaca `manifest.json` lalu mengeluarkan tag statis menuju `/build/assets/...`. Begitu CSS atau JS berubah dan di-build ulang, hash nama file otomatis berganti sehingga cache browser langsung terlewati (cache busting).

```mermaid
flowchart TD
    CJ["composer.json + composer.lock"] --> VEND["vendor/autoload.php & 88+36 paket PHP"]
    CJ --> PKGDISC["post-autoload-dump: package:discover"]
    PKGDISC --> BPC["bootstrap/cache/packages.php"]
    VEND --> PUBIDX["public/index.php & artisan"]
    VEND --> SRV["Socialite, Dompdf, Guzzle Http, Mailer"]

    PJ["package.json + package-lock.json"] --> NM["node_modules/ (426 paket, ESM)"]
    CJ -. "composer run dev memanggil concurrently" .-> NM
    NM --> VITE["vite.config.js (3 entry point + refresh: true)"]

    RCSS["resources/css/app.css"] --> VITE
    RJS["resources/js/app.js + bootstrap.js"] --> VITE
    RCHAT["resources/js/components/guest-chat.js"] --> VITE

    VITE --> POSTCSS["postcss.config.js"]
    POSTCSS --> TWC["tailwind.config.js (darkMode, font, forms)"]
    TWC -. "scan content" .-> BLADE["Template Blade (resources/views/)"]
    TWC -. "scan content" .-> RJS
    TWC -. "scan content" .-> RCHAT
    TWC --> AUTO["autoprefixer"]
    AUTO --> MODE{"Mode Vite?"}
    VITE --> MODE

    MODE -- "npm run dev" --> HOT["public/hot (port 5173 HMR)"]
    MODE -- "npm run build" --> MAN["public/build/manifest.json + assets/*-hash"]

    PUBIDX --> BLADE
    BLADE --> DIR["Directive @vite di layout & guest-chat-widget"]
    HOT -. "prioritas jika ada" .-> DIR
    MAN -. "dipakai saat tidak ada public/hot" .-> DIR
    DIR --> BROWSER["Browser (HTML + CSS/JS + CDN Fonts/Chart/GSAP/Snap)"]
```

## Development vs production, kompatibilitas, dan troubleshooting

### Perbedaan menjalankan dependensi dan build di lokal vs production

Di laptop lokal, `composer install` biasa sudah cukup karena kamu butuh PHPUnit, Pint, Pail, Faker, dan Breeze untuk ngoding dan menjalankan tes. Begitu pindah ke server produksi, jalankan `composer install --no-dev --optimize-autoloader` supaya 36 paket dev tidak ikut naik ke server publik dan classmap autoload langsung terbentuk. File `bootstrap/cache/packages.php` juga wajib dibentuk ulang langsung di server target (jangan disalin dari lokal), sebab salinan lokal masih mencantumkan provider milik Breeze, Pail, Sail, dan Collision.

Perbedaan berikutnya ada di cara menyajikan aset Vite. Saat pengembangan lokal, `composer run dev` atau `npm run dev` menaruh file `public/hot` agar perubahan CSS dan Blade langsung muncul lewat HMR. Di server produksi, `npm run dev` tidak pernah dinyalakan; kamu cukup mengunggah hasil `npm run build` ke `public/build/` (atau `public_html/build/` pada shared hosting) dan memastikan tidak ada file `public/hot` yang ikut terbawa.

Ada satu jebakan yang sering terjadi di pipeline CI/CD atau server build: seluruh 11 paket di `package.json` diletakkan di `devDependencies`. Kalau kamu menyetel `NODE_ENV=production` sebelum `npm ci` atau menambah flag `--omit=dev`, NPM akan melewatkan `vite`, `tailwindcss`, `postcss`, `alpinejs`, dan `axios` sekaligus sehingga build langsung gagal. Polanya harus dibalik: pasang paket memakai `npm ci --include=dev` di tahap build, jalankan `npm run build`, lalu kirim folder `public/build/` saja ke server produksi tanpa perlu membawa `node_modules/`.

Jangan terkecoh juga dengan nama skrip `npm run prod` di `package.json`. Isinya menjalankan `php artisan serve` (server PHP single-threaded bawaan) bersama `queue:listen`. Skrip ini enak dipakai untuk simulasi aset produksi di komputer lokal setelah `npm run build`, tapi di server produksi traffic HTTP tetap harus lewat Apache, LiteSpeed, atau Nginx + PHP-FPM dengan Supervisor atau cron untuk menjaga queue worker. Lalu untuk onboarding proyek baru, ingat bahwa `composer run setup` belum menyertakan `php artisan storage:link` dan belum menjalankan `composer db:seed`, jadi keduanya tetap perlu dijalankan sendiri.

### Batasan versi dan catatan kompatibilitas

Beberapa batasan versi di proyek ini rawan bikin kaget anggota tim yang lingkungan lokalnya belum seragam:

- `vite` terkunci di `7.3.5` (dan `laravel-vite-plugin` `2.1.0` mensyaratkan `vite ^7.0.0`). Di metadata `package-lock.json`, `vite@7.3.5` menetapkan syarat `"engines": { "node": "^20.19.0 || >=22.12.0" }`, padahal `README.md` baris 273 masih menyebut "Node.js versi 18.x / 20.x". Kalau mesin lokal masih memakai Node 18 atau Node 20 di bawah `20.19.0`, `npm run dev` dan `npm run build` bisa gagal atau memunculkan error kompatibilitas ESM.
- `package.json` masih mencantumkan `tailwindcss: ^3.1.0` (`3.4.19`) sekaligus `@tailwindcss/vite: ^4.0.0` (`4.3.0`). Selama `resources/css/app.css` memakai `@tailwind base/components/utilities` plus `@screen sm`/`@screen md` dan konfigurasi tema masih ada di `tailwind.config.js`, hindari mengimpor `@tailwindcss/vite` ke dalam `vite.config.js` karena akan mematahkan build CSS. Kalau tim memang sepakat bertahan di Tailwind v3, paket `@tailwindcss/vite` aman dicopot dari `package.json` agar `node_modules/` tidak menyimpan dua versi Tailwind sekaligus.
- Selain `php >= 8.2`, `dompdf/dompdf` (`3.1.5`) butuh ekstensi PHP `dom`, `mbstring`, dan `gd` (khususnya saat merender gambar di PDF), di samping ekstensi standar Laravel dan database seperti `pdo_mysql`, `openssl`, `curl`, dan `fileinfo`.
- Karena `"type": "module"` aktif di `package.json`, seluruh file `.js` di root dibaca sebagai ES Module. Menulis `module.exports = ...` atau `require(...)` di `tailwind.config.js`, `postcss.config.js`, atau `vite.config.js` akan langsung ditolak Node.js.
- `@mermaid-js/mermaid-cli` menarik Puppeteer (peer `puppeteer ^23 || ^24 || ^25`) dan mengunduh binary Chromium headless waktu `npm install`. Di laptop biasa hal ini cuma memakan waktu dan kuota ekstra, tapi di server Linux minimal tanpa library grafis sistem, tahap post-install Puppeteer bisa ikut gagal kalau `npm install` dijalankan langsung di server produksi.

### Masalah umum dan cara membereskannya

| Gejala atau pesan error | Penyebab yang sering terjadi di proyek ini | Cara memperbaiki |
| --- | --- | --- |
| Warna badge atau border dari model/helper PHP hilang di tampilan (misalnya `text-indigo-950` di `app/Models/Peraturan.php`, `border-purple-400` dan `border-blue-400` di `app/Services/CalendarStyleHelper.php`, `bg-red-200` di `app/Models/Tagihan.php`, atau `text-purple-800` di `app/Models/NotifikasiKhusus.php`) | Daftar `content` di `tailwind.config.js` cuma memindai pagination vendor, `resources/views/**/*.blade.php`, dan `resources/js/**/*.js`; direktori `./app/**/*.php` tidak ikut dipindai. Kelas yang tidak kebetulan muncul juga di Blade langsung terbuang dari `public/build/assets/app-*.css`. Kasus serupa juga terjadi jika kelas dirakit dengan potongan string dinamis seperti `bg-${warna}-400`. | Tambahkan `'./app/**/*.php'` ke array `content` di `tailwind.config.js` (atau daftarkan kelas dinamis ke properti `safelist`), tulis nama kelas secara utuh tanpa konkatenasi variabel, lalu jalankan `npm run build` ulang. |
| `Vite manifest not found at: .../public/build/manifest.json` | Folder `public/build/` memang di-ignore Git (belum pernah di-build setelah clone/deploy) dan Vite dev server tidak sedang menyala. | Jalankan `npm install` lalu `npm run build`, atau nyalakan `npm run dev` / `composer run dev` bila sedang kerja di lokal. |
| Halaman tampil polos tanpa CSS/JS dan DevTools menampilkan `ERR_CONNECTION_REFUSED` ke port `5173` | File `public/hot` tertinggal karena proses Vite sebelumnya mati mendadak, atau file `public/hot` dari laptop tidak sengaja ikut ter-upload ke server produksi. | Hapus file `public/hot`. Pastikan `public/build/` berisi hasil `npm run build` terbaru. |
| Error `vite: not found` atau `Cannot find module 'tailwindcss'` saat menjalankan `npm run build` di CI/server | `npm install` atau `npm ci` berjalan dengan `NODE_ENV=production` atau `--omit=dev`, padahal seluruh paket proyek ada di `devDependencies`. | Jalankan `npm ci --include=dev` sebelum `npm run build`, atau lakukan kompilasi aset di mesin build/CI lalu unggah folder `public/build/` saja ke server runtime. |
| Error `SyntaxError` / engine warning atau gagal start saat `npm run dev` / `npm run build` | Versi Node.js di bawah syarat `vite@7.3.5` (`^20.19.0` atau `>=22.12.0`), atau terjadi konflik peer dependency saat `npm install`. | Perbarui Node.js ke versi `20.19+` atau `22.12+` LTS, lalu gunakan `npm ci` agar instalasi mengikuti `package-lock.json`. |
| Build CSS error setelah menyentuh `vite.config.js` atau `resources/css/app.css` | `@tailwindcss/vite` (v4) tidak sengaja diimpor di `vite.config.js` sambil tetap mempertahankan `postcss.config.js` dan sintaks v3 (`@tailwind`, `@screen`) di `app.css`. | Biarkan `vite.config.js` hanya memakai `laravel-vite-plugin` selama proyek masih di Tailwind v3, atau lakukan migrasi penuh ke v4 sekaligus (hapus `postcss.config.js` Tailwind v3 dan ubah direktif CSS). |
| `ReferenceError: module is not defined in ES module scope` saat menjalankan Vite | File konfigurasi `.js` di root ditulis memakai `module.exports` atau `require()`, bertabrakan dengan `"type": "module"` di `package.json`. | Ubah kembali ke sintaks ES Module (`import` dan `export default`), atau pakai ekstensi `.cjs` khusus untuk skrip CommonJS (seperti pola di `scratch/fix_mermaid_syntax.cjs`). |
| `composer run dev` langsung berhenti atau gagal menyala | `node_modules/` belum terpasang sehingga `npx concurrently` gagal, atau port `8000` / `5173` sudah terpakai proses lain sehingga flag `--kill-others` langsung mematikan dua proses sisanya. | Jalankan `npm install` lebih dulu, tutup proses lama di port `8000` dan `5173`, atau jalankan `php artisan serve`, `php artisan queue:listen`, dan `npm run dev` di terminal terpisah untuk melihat pesan error masing-masing. |
| `Class "Laravel\Pail\PailServiceProvider" not found` (atau `Breeze` / `Sail` / `Collision`) setelah deploy, atau konflik versi saat `composer install` | File `bootstrap/cache/packages.php` dari lokal ikut terbawa ke server yang memakai `--no-dev`, atau versi PHP CLI di bawah `8.2` / kurang ekstensi. | Di server produksi, pastikan PHP CLI `>= 8.2`, hapus file `.php` di `bootstrap/cache/` (sisakan `.gitignore`), lalu jalankan `composer install --no-dev --optimize-autoloader` dan `php artisan package:discover`. |
