# Bedah kode file konfigurasi root proyek

Di akar proyek `asri-boarding-house` ada 5 file konfigurasi yang mengatur dependensi backend PHP, paket frontend Node.js, pipeline CSS PostCSS/Tailwind, dan bundler aset Vite: `composer.json` (95 baris), `package.json` (23 baris), `postcss.config.js` (6 baris), `tailwind.config.js` (23 baris), dan `vite.config.js` (11 baris). Kelimanya menentukan bagaimana aplikasi dibangun, dijalankan di lokal, dan diuji.

---

## `composer.json` (95 baris)

**Konteks File**
File manifes utama Composer untuk sisi backend PHP. Di sini tercatat versi PHP dan seluruh library Laravel/pihak ketiga yang dibutuhkan saat production maupun testing, pemetaan namespace PSR-4, serta pintasan skrip setup, development, testing, dan seeding database.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Metadata dasar paket Composer
```json
{
    "$schema": "https://getcomposer.org/schema.json",
    "name": "laravel/laravel",
    "type": "project",
    "description": "The skeleton application for the Laravel framework.",
    "keywords": ["laravel", "framework"],
    "license": "MIT",
```
- Arti: Mendefinisikan skema validasi JSON Composer dan informasi identitas standar proyek Laravel (nama, tipe proyek, deskripsi, kata kunci, lisensi MIT).
- Fungsi: Membantu editor seperti VS Code memberikan autocomplete dan validasi struktur pada `composer.json`, serta memberi tahu Composer bahwa ini adalah aplikasi proyek (bukan library untuk dipublikasikan ke Packagist).
- Kegunaan: Metadata standar bawaan proyek `asri-boarding-house`.
- Manfaat & Dampak: Tidak mengubah jalannya aplikasi di runtime, tetapi `$schema` memudahkan deteksi typo properti JSON saat mengedit konfigurasi Composer.

#### Baris 8-14: Dependensi runtime production (`require`)
```json
    "require": {
        "php": "^8.2",
        "dompdf/dompdf": "^3.1",
        "laravel/framework": "^12.0",
        "laravel/socialite": "^5.27",
        "laravel/tinker": "^2.10.1"
    },
```
- Arti: Menentukan syarat minimal PHP 8.2 dan empat paket inti yang wajib terpasang saat aplikasi berjalan di server: `dompdf/dompdf` untuk cetak PDF, `laravel/framework` versi 12, `laravel/socialite` untuk login OAuth Google, dan `laravel/tinker` untuk REPL interaktif Artisan.
- Fungsi: Saat `composer install` atau `composer update` dijalankan, Composer mengunci versi kompatibel dari empat library tersebut beserta seluruh dependensi transitifnya ke dalam `composer.lock` dan `vendor/`.
- Kegunaan: `dompdf/dompdf` menggerakkan cetak nota pembayaran dan ekspor PDF laporan keuangan/pengeluaran/penyewa lewat `DompdfGenerator`; `laravel/socialite` menggerakkan login Google di `SocialiteController`. Perlu diperhatikan bahwa proyek ini tidak memasang SDK PHP Midtrans maupun Fonnte karena keduanya ditembak langsung lewat `Illuminate\Support\Facades\Http`.
- Manfaat & Dampak: Daftar `require` tetap ramping sehingga waktu deploy dan jejak memori lebih ringan. Jika `dompdf/dompdf` atau `laravel/socialite` dihapus, fitur cetak PDF atau login Google langsung fatal error saat dipanggil.

#### Baris 15-24: Dependensi khusus pengembangan dan pengujian (`require-dev`)
```json
    "require-dev": {
        "fakerphp/faker": "^1.23",
        "laravel/breeze": "^2.4",
        "laravel/pail": "^1.2.2",
        "laravel/pint": "^1.24",
        "laravel/sail": "^1.41",
        "mockery/mockery": "^1.6",
        "nunomaduro/collision": "^8.6",
        "phpunit/phpunit": "^11.5.50"
    },
```
- Arti: Daftar 8 paket yang hanya dibutuhkan di mesin developer dan CI (tidak perlu dipasang di production saat memakai `composer install --no-dev`): Faker untuk data dummy factory/seeder, Breeze untuk scaffolding auth, Pail untuk tail log real-time, Pint untuk formatter kode PHP, Sail untuk Docker lokal, Mockery untuk mock test, Collision untuk tampilan error CLI yang enak dibaca, dan PHPUnit 11 sebagai test runner.
- Fungsi: Menjalankan seluruh 135 file test di folder `tests/` melalui PHPUnit + Mockery + Faker, serta memformat gaya penulisan PHP dengan Pint.
- Kegunaan: Mendukung siklus pengembangan, pengujian otomatis (`composer test` / `php artisan test`), dan seeding data dummy lokal `asri-boarding-house`.
- Manfaat & Dampak: Memisahkan paket dev di `require-dev` membuat image/server production jauh lebih bersih dan aman dari perkakas debug. Namun hati-hati: jika seeder yang memakai `fakerphp/faker` dijalankan di server yang memasang `--no-dev`, perintah seeder akan error karena Faker tidak terinstal.

#### Baris 25-36: Pemetaan autoload PSR-4 (`autoload` & `autoload-dev`)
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
    },
```
- Arti: Memetakan awalan namespace PHP ke folder fisik proyek: `App\` ke `app/`, `Database\Factories\` ke `database/factories/`, `Database\Seeders\` ke `database/seeders/`, dan `Tests\` (khusus dev) ke `tests/`.
- Fungsi: Saat `composer dump-autoload` berjalan, Composer membangkitkan peta class di `vendor/composer/` sehingga PHP otomatis tahu lokasi file fisik setiap kali sebuah class di-`use`.
- Kegunaan: Memungkinkan seluruh 172 file di `app/`, 13 file factory/seeder, dan 135 file test dimuat otomatis tanpa `require` manual satu per satu.
- Manfaat & Dampak: Kesalahan kecil pada huruf besar/kecil namespace bisa lolos di Windows (case-insensitive) tetapi meledak dengan `Class not found` di server Linux (case-sensitive). Menghapus salah satu baris mapping ini akan memutus pemuatan seluruh folder terkait.

#### Baris 37-78: Pintasan skrip dan lifecycle hooks Composer (`scripts`)
```json
    "scripts": {
        "setup": [
            "composer install",
            "@php -r \"file_exists('.env') || copy('.env.example', '.env');\"",
            "@php artisan key:generate",
            "@php artisan migrate --force",
            "npm install",
            "npm run build"
        ],
        "dev": [
            "Composer\\Config::disableProcessTimeout",
            "npx concurrently -c \"#93c5fd,#c4b5fd,#fdba74\" \"php artisan serve\" \"php artisan queue:listen --tries=1 --timeout=0\" \"npm run dev\" --names=server,queue,vite --kill-others"
        ],
        "test": [
            "@php artisan config:clear --ansi",
            "@php artisan test"
        ],
        "db:fresh-seed": [
            "@php artisan migrate:fresh --seed --ansi"
        ],
        "db:seed": [
            "@php artisan db:seed --ansi"
        ],
        "post-autoload-dump": [
            "Illuminate\\Foundation\\ComposerScripts::postAutoloadDump",
            "@php artisan package:discover --ansi"
        ],
        "post-update-cmd": [
            "@php artisan vendor:publish --tag=laravel-assets --ansi --force"
        ],
        "post-root-package-install": [
            "@php -r \"file_exists('.env') || copy('.env.example', '.env');\""
        ],
        "post-create-project-cmd": [
            "@php artisan key:generate --ansi",
            "@php -r \"file_exists('database/database.sqlite') || touch('database/database.sqlite');\"",
            "@php artisan migrate --graceful --ansi"
        ],
        "pre-package-uninstall": [
            "Illuminate\\Foundation\\ComposerScripts::prePackageUninstall"
        ]
    },
```
- Arti: Kumpulan perintah pintasan yang bisa dipanggil dengan `composer <nama>` plus hook otomatis Composer:
  - `setup` (baris 38-45): sekali jalan untuk install backend/frontend, buat `.env`, generate `APP_KEY`, migrasi DB, dan build Vite.
  - `dev` (baris 46-49): matikan timeout proses Composer lalu jalankan tiga proses paralel (server Laravel, queue worker untuk job WA/Email, dan Vite dev server) dengan `--kill-others`.
  - `test` (baris 50-53): bersihkan cache config dulu lalu jalankan PHPUnit.
  - `db:fresh-seed` dan `db:seed` (baris 54-59): reset total + isi ulang data contoh, atau isi data tanpa menghapus tabel.
  - `post-autoload-dump` sampai `pre-package-uninstall` (baris 60-77): hook otomatis Laravel untuk meregenerasi `bootstrap/cache/packages.php`, mempublikasi aset vendor, dan menjaga file `.env` saat inisialisasi proyek.
- Fungsi: Menyatukan langkah berulang developer ke satu perintah pendek dan memastikan cache manifest package selalu mutakhir setiap kali paket Composer ditambah atau dihapus.
- Kegunaan: `composer dev` sangat praktis saat mengerjakan `asri-boarding-house` lokal karena antrean notifikasi WA/Email (`queue:listen`) langsung jalan bareng server web dan hot-reload Vite. `composer test` mencegah bug klasik di mana test memakai config production yang masih ter-cache.
- Manfaat & Dampak: Jika `post-autoload-dump` dihapus, package baru seperti Socialite tidak otomatis terdaftar ke `bootstrap/cache/packages.php`. Peringatan keras pada `db:fresh-seed`: perintah ini menjatuhkan seluruh tabel DB, jadi hanya boleh dipakai di lokal/staging, tidak pernah di production.

#### Baris 79-95: Konfigurasi auto-discovery, optimasi autoloader, dan stabilitas paket
```json
    "extra": {
        "laravel": {
            "dont-discover": []
        }
    },
    "config": {
        "optimize-autoloader": true,
        "preferred-install": "dist",
        "sort-packages": true,
        "allow-plugins": {
            "pestphp/pest-plugin": true,
            "php-http/discovery": true
        }
    },
    "minimum-stability": "stable",
    "prefer-stable": true
}
```
- Arti: Baris 79-83 mengizinkan semua package Laravel terdeteksi otomatis (`dont-discover` kosong). Baris 84-92 menyalakan classmap autoloader cepat, mengutamakan unduhan arsip `dist` daripada clone git penuh, merapikan urutan paket otomatis, dan memberi izin dua plugin Composer. Baris 93-94 mengunci pemilihan versi paket pada rilis stabil saja.
- Fungsi: `optimize-autoloader: true` mengubah pencarian PSR-4 menjadi lookup array classmap langsung sehingga lebih cepat di runtime. `preferred-install: dist` mempercepat `composer install`.
- Kegunaan: Menjaga performa booting PHP di XAMPP maupun server production dan mencegah masuknya rilis beta/dev yang tidak stabil saat menjalankan `composer update`.
- Manfaat & Dampak: Jika `minimum-stability` diubah ke `dev`, update Composer bisa menarik versi percobaan yang merusak kompatibilitas Laravel 12.

**Catatan Baris Kritis**
- Baris 42 & 55: Skrip `setup` memakai `migrate --force` dan `db:fresh-seed` memakai `migrate:fresh --seed` yang menghapus seluruh isi tabel. Jangan pernah menjalankan `composer db:fresh-seed` di database production.
- Baris 48: Skrip `dev` menyalakan `php artisan queue:listen --tries=1`; di server production sebaiknya gunakan `queue:work` di bawah Supervisor, bukan `queue:listen` yang lebih boros memori.

---

## `package.json` (23 baris)

**Konteks File**
Manifes Node.js/npm untuk seluruh toolchain frontend `asri-boarding-house` (Vite, Tailwind CSS, Alpine.js, Axios, dan Concurrently) serta utilitas pendukung pembuatan diagram Mermaid.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Identitas modul ESM dan skrip npm
```json
{
    "$schema": "https://www.schemastore.org/package.json",
    "private": true,
    "type": "module",
    "scripts": {
        "build": "vite build",
        "dev": "vite",
        "prod": "npx concurrently -c \"#93c5fd,#c4b5fd\" \"php artisan serve\" \"php artisan queue:listen --tries=1 --timeout=0\" --names=server,queue --kill-others"
    },
```
- Arti: Menandai paket ini bersifat privat (tidak boleh terpublikasi ke registry npm), menggunakan sintaks ES Module (`import`/`export`), serta menyediakan tiga skrip npm: `build` untuk kompilasi aset produksi ke `public/build/`, `dev` untuk Vite HMR, dan `prod` untuk menjalankan server Artisan + queue listener secara paralel tanpa Vite dev server.
- Fungsi: `"type": "module"` membuat file `.js` seperti `vite.config.js`, `tailwind.config.js`, dan `postcss.config.js` bisa langsung memakai `import ...` dan `export default` di Node.js tanpa ekstensi `.mjs`.
- Kegunaan: Menjadi perintah baku setiap kali ada perubahan di `resources/css/`, `resources/js/`, atau class Tailwind di Blade views (`npm run dev` saat ngoding, `npm run build` sebelum deploy).
- Manfaat & Dampak: Jika `"type": "module"` dihapus, Vite dan PostCSS akan langsung error `SyntaxError: Cannot use import statement outside a module` saat membaca `vite.config.js` dan `postcss.config.js`.

#### Baris 10-23: Daftar paket frontend (`devDependencies`)
```json
    "devDependencies": {
        "@mermaid-js/mermaid-cli": "^11.15.0",
        "@tailwindcss/forms": "^0.5.2",
        "@tailwindcss/vite": "^4.0.0",
        "alpinejs": "^3.4.2",
        "autoprefixer": "^10.4.2",
        "axios": "^1.11.0",
        "concurrently": "^9.0.1",
        "laravel-vite-plugin": "^2.0.0",
        "postcss": "^8.4.31",
        "tailwindcss": "^3.1.0",
        "vite": "^7.0.7"
    }
}
```
- Arti: Daftar 11 library yang dipasang lewat npm untuk kebutuhan kompilasi frontend dan tooling proyek: `alpinejs` untuk interaktivitas UI ringan di Blade, `axios` untuk request HTTP/AJAX, `tailwindcss` v3 + `@tailwindcss/forms` + `postcss` + `autoprefixer` untuk kompilasi CSS, `vite` + `laravel-vite-plugin` untuk bundling aset, `concurrently` untuk menjalankan beberapa command paralel, plus `@mermaid-js/mermaid-cli` untuk merender diagram dokumentasi/skripsi dan `@tailwindcss/vite` v4.
- Fungsi: Saat `npm run build` dijalankan, Vite membundel `alpinejs` dan `axios` ke aset JS di `public/build/` sementara PostCSS menjalankan `tailwindcss` v3 dan `autoprefixer` pada `resources/css/app.css`.
- Kegunaan: Menopang seluruh UI neo-brutalist dan komponen interaktif (modal, dropdown, toast, live chat tamu, dark mode toggle, form) di `resources/`.
- Manfaat & Dampak: Perlu dicermati adanya dua versi paket Tailwind sekaligus (`tailwindcss: ^3.1.0` dan `@tailwindcss/vite: ^4.0.0`). Karena `vite.config.js` tidak mengimpor `@tailwindcss/vite` dan `postcss.config.js` memuat `tailwindcss` v3, aplikasi sebenarnya berjalan dengan Tailwind v3. Membiarkan `@tailwindcss/vite` terpasang tidak merusak build saat ini, tetapi sebaiknya tidak mengaktifkan keduanya bersamaan supaya tidak terjadi konflik konfigurasi CSS.

**Catatan Baris Kritis**
- Baris 13 & 20: Ada dua paket Tailwind lintas generasi (`@tailwindcss/vite ^4.0.0` dan `tailwindcss ^3.1.0`). Jangan asal mengaktifkan plugin Tailwind v4 di `vite.config.js` sebelum memigrasi `tailwind.config.js` dan directive `@tailwind` di `resources/css/app.css`.
- Baris 8: Skrip `npm run prod` menjalankan `php artisan serve` (server dev single-thread PHP), jadi penamaannya agak menipu; skrip ini cocok untuk simulasi lokal hasil build, bukan untuk trafik server production sungguhan.

---

## `postcss.config.js` (6 baris)

**Konteks File**
File konfigurasi otomatis yang dibaca Vite setiap kali memproses berkas CSS (`resources/css/app.css`).

### Bedah Per Baris / Blok Kode

#### Baris 1-6: Pendaftaran plugin PostCSS Tailwind dan Autoprefixer
```js
export default {
    plugins: {
        tailwindcss: {},
        autoprefixer: {},
    },
};
```
- Arti: Mengekspor konfigurasi PostCSS yang mengaktifkan dua plugin secara berurutan: `tailwindcss` terlebih dahulu, lalu `autoprefixer`.
- Fungsi: Saat Vite mengolah `resources/css/app.css`, `tailwindcss` mengubah directive `@tailwind base/components/utilities` dan `@apply` menjadi aturan CSS nyata sesuai isi `tailwind.config.js`. Setelah itu, `autoprefixer` otomatis menyisipkan vendor prefix (seperti `-webkit-`) untuk properti CSS yang butuh dukungan lintas browser.
- Kegunaan: Menghasilkan CSS final untuk seluruh layout publik, portal penyewa, dan panel admin Asri Boarding House.
- Manfaat & Dampak: Kalau file ini dihapus atau urutan plugin dibalik, directive `@tailwind` di `resources/css/app.css` tidak akan terkompilasi dan seluruh tampilan halaman langsung berantakan kehilangan styling.

**Catatan Baris Kritis**
- File ini murni konfigurasi pipeline CSS dua plugin tanpa jalur keamanan kritis, tetapi wajib ada selama proyek memakai Tailwind CSS v3 via PostCSS.

---

## `tailwind.config.js` (23 baris)

**Konteks File**
Pusat konfigurasi tema, strategi dark mode, daftar file yang dipindai untuk purging class CSS, dan plugin tambahan Tailwind CSS v3.

### Bedah Per Baris / Blok Kode

#### Baris 1-6: Import tema bawaan, plugin forms, dan aktivasi dark mode berbasis class
```js
import defaultTheme from 'tailwindcss/defaultTheme';
import forms from '@tailwindcss/forms';

/** @type {import('tailwindcss').Config} */
export default {
    darkMode: 'class',
```
- Arti: Mengimpor konstanta tema standar Tailwind (khususnya daftar font sans bawaan) dan plugin `@tailwindcss/forms`, lalu menyetel mode gelap (`darkMode`) agar dikendalikan oleh keberadaan class `.dark` di elemen `<html>`.
- Fungsi: Dengan `darkMode: 'class'`, semua utility `dark:*` di Blade hanya aktif saat skrip toggle tema menambahkan class `dark` ke tag `<html>`, tidak sekadar mengikuti preferensi sistem operasi browser.
- Kegunaan: Mendukung tombol switch tema terang/gelap manual yang dipakai di layout aplikasi `asri-boarding-house` dan tersimpan di `localStorage`.
- Manfaat & Dampak: Kalau baris `darkMode: 'class'` diubah atau dihapus (kembali ke default `media`), tombol toggle dark mode di antarmuka tidak akan berefek sama sekali.

#### Baris 7-11: Daftar pola file sumber yang dipindai Tailwind (`content`)
```js
    content: [
        './vendor/laravel/framework/src/Illuminate/Pagination/resources/views/*.blade.php',
        './resources/views/**/*.blade.php',
        './resources/js/**/*.js',
    ],
```
- Arti: Memberi tahu Tailwind daftar direktori yang harus dibaca isinya untuk mencari nama class utility yang terpakai.
- Fungsi: Tailwind JIT compiler memindai seluruh template Blade pagination bawaan Laravel, semua 143 file Blade di `resources/views/`, serta seluruh skrip JS di `resources/js/` (termasuk class dinamis yang disusun oleh `guest-chat.js`). Hanya class yang ditemukan di jalur ini yang akan dimasukkan ke berkas CSS final.
- Kegunaan: Memastikan class Tailwind yang ditulis di template PHP maupun string template JS benar-benar masuk ke hasil `npm run build` tanpa membuat file CSS bengkak ber-megabyte.
- Manfaat & Dampak: Jika `./resources/js/**/*.js` dihapus dari array ini, class warna/layout gelembung obrolan yang di-render dari `guest-chat.js` akan hilang saat build produksi. Perhatikan juga apabila ada class Tailwind yang disimpan di dalam file PHP di `app/` (misalnya accessor `status_badge_class` di Model `Keluhan` atau `Peraturan`), class tersebut bisa luput dari purge bila belum muncul di Blade atau safelist.

#### Baris 13-23: Kustomisasi font keluarga (`theme.extend`) dan plugin `forms`
```js
    theme: {
        extend: {
            fontFamily: {
                sans: ['Plus Jakarta Sans', ...defaultTheme.fontFamily.sans],
                heading: ['Space Grotesk', ...defaultTheme.fontFamily.sans],
            },
        },
    },

    plugins: [forms],
};
```
- Arti: Memperluas konfigurasi `fontFamily` Tailwind dengan mengganti font utama `font-sans` menjadi `Plus Jakarta Sans` dan menambah utility baru `font-heading` memakai `Space Grotesk`, masing-masing dengan fallback font sistem bawaan. Baris 22 mengaktifkan plugin `@tailwindcss/forms`.
- Fungsi: Memakai `extend` (bukan menimpa `theme.fontFamily` langsung) menjaga utility font lain seperti `font-mono` dan `font-serif` tetap tersedia. Plugin `forms` mereset tampilan bawaan `<input>`, `<select>`, `<textarea>`, dan `<checkbox>` agar seragam lintas browser dan mudah diwarnai dengan class Tailwind.
- Kegunaan: Memberikan identitas tipografi neo-brutalist khas Asri Boarding House (`Space Grotesk` untuk judul tegas, `Plus Jakarta Sans` untuk teks isi yang enak dibaca) sekaligus membuat seluruh form login, CRUD admin, dan form keluhan tampak rapi.
- Manfaat & Dampak: Jika `font-heading` dihapus, seluruh judul di landing page dan dashboard yang memakai class `font-heading` akan kembali ke font standar browser. Jika plugin `forms` dicabut, tampilan checkbox, select, dan border input di Chrome/Firefox/Safari akan berubah jadi style OS mentah.

**Catatan Baris Kritis**
- Baris 7-11: Karena `./app/**/*.php` tidak terdaftar di array `content`, pastikan setiap class warna dinamis yang dikembalikan dari model PHP (seperti `Keluhan::getStatusBadgeClassAttribute` atau `Peraturan::getBadgeColorClassAttribute`) juga hadir di Blade atau di-safelist jika sewaktu-waktu tidak tampil di build produksi.

---

## `vite.config.js` (11 baris)

**Konteks File**
File konfigurasi bundler Vite yang menghubungkan entry point CSS dan JS di `resources/` dengan directive `@vite(...)` di template Blade Laravel.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Definisi plugin Laravel Vite dan daftar entry point aset
```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js', 'resources/js/components/guest-chat.js'],
            refresh: true,
        }),
    ],
});
```
- Arti: Mengimpor helper `defineConfig` milik Vite dan plugin resmi `laravel-vite-plugin`, lalu mendaftarkan tiga berkas entry point utama serta menyalakan fitur auto-refresh halaman saat file Blade/rute berubah.
- Fungsi: Saat `npm run dev` berjalan, Vite menyajikan ketiga file ini via HMR dan menulis file penanda `public/hot`. Saat `npm run build` berjalan, Vite memproses, meminifikasi, menambahkan hash versi pada nama file, lalu menulis `public/build/manifest.json` beserta bundel hasil kompilasi untuk dibaca directive `@vite([...])` di Blade. Opsi `refresh: true` otomatis memicu reload browser setiap kali file di `resources/views/**` atau `routes/**` disimpan.
- Kegunaan: Memisahkan bundel global (`app.css`, `app.js`) dari modul live chat pengunjung (`guest-chat.js`) sehingga skrip widget chat tamu hanya dimuat di halaman yang membutuhkannya (halaman publik/landing), tidak membebani panel admin maupun halaman login.
- Manfaat & Dampak: Pemecahan entry point ini mengurangi ukuran JavaScript yang diunduh halaman non-publik. Jika salah satu dari tiga path di array `input` dihapus sementara ada Blade yang masih memanggil `@vite('resources/js/components/guest-chat.js')`, halaman tersebut akan langsung melempar `ViteException: Unable to locate file in Vite manifest` di mode produksi.

**Catatan Baris Kritis**
- Baris 7: Setiap penambahan file entry point `@vite(...)` baru di Blade wajib didaftarkan juga ke array `input` di sini dan diikuti `npm run build`, jika tidak halaman produksi akan langsung error 500 `ViteException`.
