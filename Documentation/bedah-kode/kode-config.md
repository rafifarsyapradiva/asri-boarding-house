# Bedah kode folder `config/` pada proyek asri-boarding-house

Dokumen ini membedah 14 file konfigurasi di direktori `config/` milik proyek Laravel 12 `asri-boarding-house`. Empat file pertama adalah konfigurasi buatan proyek untuk pembayaran Midtrans, gateway WhatsApp Fonnte, aturan bisnis reservasi, serta nilai bawaan profil kost. Sepuluh file sisanya adalah konfigurasi inti Laravel, dengan sorotan khusus pada kustomisasi yang ditambahkan tim proyek seperti zona waktu `Asia/Jakarta`, pengecualian redirect login, kebijakan retry dan stagger antrean, Google OAuth, sampai batas rate limit chat tamu.

## Bagian 1 - Konfigurasi kustom proyek

## `config/midtrans.php` (20 baris)

**Konteks File**
File ini menjadi pusat konfigurasi integrasi payment gateway Midtrans untuk dua alur pembayaran utama di `asri-boarding-house`, yaitu pembayaran tagihan sewa rutin dan pembayaran reservasi kamar (baik DP maupun pelunasan penuh). Nilainya dibaca oleh `App\Services\MidtransService`, middleware `App\Http\Middleware\VerifyMidtransSignature`, dua controller webhook (`MidtransCallbackController` dan `MidtransReservasiCallbackController`), controller penyewa (`App\Http\Controllers\Penyewa\ReservasiController`), serta view Blade yang memuat skrip Snap JS (`penyewa/dashboard.blade.php`, `penyewa/tagihan/show.blade.php`, dan `reservasi/show.blade.php`).

### Bedah Per Baris / Blok Kode

#### Baris 1-3: Pembuka skrip PHP dan array konfigurasi
```php
<?php

return [
```
- Arti: Membuka file PHP dan langsung mengembalikan sebuah associative array agar Laravel bisa mendaftarkannya ke repository konfigurasi di bawah namespace `midtrans`.
- Fungsi: Saat aplikasi melakukan bootstrapping atau saat `php artisan config:cache` dijalankan, Laravel memanggil file ini dengan `require` lalu menyimpan array kembaliannya sehingga bisa diakses lewat helper `config('midtrans.*')`.
- Kegunaan: Memisahkan seluruh pengaturan Midtrans ke dalam satu file khusus supaya kredensial dan URL pembayaran tidak tersebar atau di-hardcode di banyak service.
- Manfaat & Dampak: Kalau baris `return [` dihapus atau tidak mengembalikan array, seluruh pemanggilan `config('midtrans.*')` akan menghasilkan `null` dan fitur transaksi langsung mogok saat memanggil API Midtrans.

#### Baris 4-5: Pengambilan kunci server dan kunci client
```php
    'server_key' => env('MIDTRANS_SERVER_KEY'),
    'client_key' => env('MIDTRANS_CLIENT_KEY'),
```
- Arti: Mengambil dua kunci API Midtrans dari variabel environment `.env`, yakni `MIDTRANS_SERVER_KEY` (rahasia di sisi backend) dan `MIDTRANS_CLIENT_KEY` (publik untuk frontend Snap).
- Fungsi: Fungsi `env()` membaca nilai dari environment server tanpa memberi nilai fallback, jadi hasilnya otomatis `null` bila variabel belum dipasang di `.env`.
- Kegunaan: `midtrans.server_key` dipakai di `MidtransService` sebagai username HTTP Basic Auth ke endpoint Snap, di `ReservasiController::syncStatusFromMidtrans()` untuk mengecek status transaksi, serta di `VerifyMidtransSignature` dan kedua callback controller untuk menghitung hash SHA-512 tanda tangan webhook. Sementara itu `midtrans.client_key` disisipkan ke atribut HTML `data-client-key` di view dashboard penyewa, halaman detail tagihan, dan halaman detail reservasi.
- Manfaat & Dampak: Menyimpan kunci di `.env` mencegah kredensial produksi ikut ter-commit ke repositori Git. Kalau sampai `server_key` kosong atau salah ketik, pembuatan Snap Token pasti gagal 401 dan semua webhook dari Midtrans akan ditolak karena signature tidak cocok.

#### Baris 6: Sakelar mode produksi atau sandbox
```php
    'is_production' => (bool) env('MIDTRANS_IS_PRODUCTION', false),
```
- Arti: Menentukan apakah transaksi diarahkan ke server Midtrans sungguhan (`true`) atau server uji coba sandbox (`false`), lalu nilainya dipaksa bertipe boolean lewat casting `(bool)`.
- Fungsi: Mengevaluasi `MIDTRANS_IS_PRODUCTION` dari `.env` dengan bawaan `false`. Pada Laravel, `env()` sudah mengonversi string `'false'` menjadi boolean `false`, lalu `(bool)` memberi jaminan tipe akhir selalu boolean murni.
- Kegunaan: Dicek langsung oleh `MidtransService::createSnapToken()`, `MidtransService::createSnapTokenReservasi()`, `ReservasiController::syncStatusFromMidtrans()`, dan `resources/views/reservasi/show.blade.php` untuk memilih domain endpoint produksi atau sandbox.
- Manfaat & Dampak: Default `false` membuat developer yang baru menyalin proyek di komputer lokal tidak sengaja menembak server produksi. Sebaliknya, lupa menyetelnya ke `true` saat deploy ke server asli akan membuat penyewa selalu diarahkan ke mode simulasi sandbox.

#### Baris 7-12: Penentuan base URL Core API Midtrans
```php
    'base_url' => env(
        'MIDTRANS_BASE_URL',
        env('MIDTRANS_IS_PRODUCTION', false)
            ? 'https://app.midtrans.com/v2'
            : 'https://api.sandbox.midtrans.com/v2'
    ),
```
- Arti: Menyiapkan alamat dasar API v2 Midtrans yang bisa ditimpa manual lewat `MIDTRANS_BASE_URL`, atau dipilih otomatis memakai operator ternary berdasarkan `MIDTRANS_IS_PRODUCTION`.
- Fungsi: Jika `MIDTRANS_BASE_URL` tidak diisi di `.env`, PHP mengevaluasi kondisi `env('MIDTRANS_IS_PRODUCTION', false)`. Hasil `true` memilih `'https://app.midtrans.com/v2'`, sedangkan `false` memilih `'https://api.sandbox.midtrans.com/v2'`.
- Kegunaan: Disiapkan sebagai konfigurasi sentral alamat Core API v2. Pada kode proyek saat ini, `ReservasiController::syncStatusFromMidtrans()` sebenarnya belum membaca key `midtrans.base_url` dan memilih menyusun string `https://api.midtrans.com/v2/{$orderId}/status` serta `https://api.sandbox.midtrans.com/v2/{$orderId}/status` langsung berdasarkan `midtrans.is_production`.
- Manfaat & Dampak: Mempunyai override `MIDTRANS_BASE_URL` memudahkan pemakaian mock server saat pengujian. Namun perhatikan subdomain produksi di baris 10 tertulis `app.midtrans.com/v2`, padahal Core API produksi Midtrans umumnya berada di `api.midtrans.com/v2`. Jika suatu saat kode beralih membaca `config('midtrans.base_url')` di mode produksi tanpa mengisi `MIDTRANS_BASE_URL`, request cek status berisiko gagal sampai subdomain itu dikoreksi.

#### Baris 13-18: Penentuan URL skrip Snap JS
```php
    'snap_url' => env(
        'MIDTRANS_SNAP_URL',
        env('MIDTRANS_IS_PRODUCTION', false)
            ? 'https://app.midtrans.com/snap/snap.js'
            : 'https://app.sandbox.midtrans.com/snap/snap.js'
    ),
```
- Arti: Mendefinisikan URL file JavaScript Snap Midtrans yang menampilkan popup metode pembayaran di browser penyewa.
- Fungsi: Membaca `MIDTRANS_SNAP_URL` bila tersedia; kalau kosong, memilih URL produksi `https://app.midtrans.com/snap/snap.js` saat mode produksi aktif atau versi sandbox bila sedang tidak di produksi.
- Kegunaan: Dipakai langsung di tag `<script src="{{ config('midtrans.snap_url') }}">` pada `resources/views/penyewa/dashboard.blade.php` dan `resources/views/penyewa/tagihan/show.blade.php` supaya tombol bayar bisa memanggil `window.snap.pay()`.
- Manfaat & Dampak: View Blade tidak perlu mengulang logika `if/else` produksi vs sandbox di setiap halaman pembayaran. Jika URL ini tidak sinkron dengan `is_production` (misalnya token dibuat di sandbox tetapi skrip yang dimuat versi produksi), popup pembayaran Snap akan menolak token dan menampilkan galat ke penyewa.

#### Baris 19-20: Toggle fallback sinkronisasi status dan penutup array
```php
    'sync_fallback_enabled' => (bool) env('MIDTRANS_SYNC_FALLBACK_ENABLED', true),
];
```
- Arti: Menyediakan sakelar boolean untuk mengaktifkan atau mematikan pengecekan status pembayaran langsung ke Midtrans saat halaman detail reservasi dibuka, lalu menutup array konfigurasi.
- Fungsi: Membaca `MIDTRANS_SYNC_FALLBACK_ENABLED` dari `.env` dengan nilai bawaan `true` dan mengonversinya menjadi boolean.
- Kegunaan: Dibaca oleh `App\Http\Controllers\Penyewa\ReservasiController::show()` (baris 111). Selama reservasi masih berstatus `pending`, sudah memiliki `order_id`, dan key ini bernilai `true`, controller akan menembak API cek status Midtrans secara langsung ketika penyewa membuka ulang halaman reservasinya.
- Manfaat & Dampak: Mekanisme ini menyelamatkan alur bisnis saat webhook Midtrans telat atau gagal masuk ke server lokal (contohnya saat tunnel ngrok terputus). Opsi mematikannya lewat `.env` juga berguna ketika tim ingin menguji endpoint webhook secara murni tanpa terbantu jalur fallback.

**Catatan Baris Kritis**
- Baris 4 (`server_key`): Kredensial paling sensitif di file ini karena menjadi kunci otentikasi pembuatan transaksi sekaligus rahasia verifikasi signature SHA-512 pada `VerifyMidtransSignature`, `MidtransCallbackController`, dan `MidtransReservasiCallbackController`. Jangan pernah menuliskan nilai mentahnya di file ini atau membocorkannya ke respons frontend.
- Baris 6 (`is_production`): Kesalahan konfigurasi di server produksi membuat transaksi tidak memproses uang sungguhan, sedangkan mengaktifkannya di lingkungan lokal berisiko mencampur data uji coba dengan dashboard Midtrans produksi.
- Baris 10 (`https://app.midtrans.com/v2`): Terdapat perbedaan subdomain dengan Core API resmi Midtrans (`api.midtrans.com/v2`) yang dipakai secara manual di `ReservasiController.php`. Wajib diverifikasi sebelum key `midtrans.base_url` digunakan di jalur produksi.

---

## `config/fonnte.php` (8 baris)

**Konteks File**
File ringkas ini menyimpan parameter koneksi untuk layanan WhatsApp gateway pihak ketiga Fonnte yang dipakai mengirim notifikasi tagihan, pengingat jatuh tempo, status reservasi, dan konfirmasi pembayaran kepada penyewa maupun admin. Konsumen utamanya adalah `App\Services\FonnteService`.

### Bedah Per Baris / Blok Kode

#### Baris 1-3: Pembuka PHP dan definisi array konfigurasi
```php
<?php

return [
```
- Arti: Mendeklarasikan file konfigurasi PHP yang mengembalikan array di bawah namespace `fonnte`.
- Fungsi: Dimuat oleh Laravel Config Repository sehingga seluruh nilai dapat diakses memakai `config('fonnte.*')`.
- Kegunaan: Memberi tempat terpusat untuk seluruh kredensial dan parameter HTTP client layanan WhatsApp Fonnte.
- Manfaat & Dampak: Struktur terpisah seperti ini memudahkan penyesuaian integrasi WhatsApp tanpa perlu mengutak-atik file konfigurasi bawaan Laravel.

#### Baris 4: Token otorisasi Fonnte
```php
    'token' => env('FONNTE_TOKEN'),
```
- Arti: Mengambil token perangkat/API milik akun Fonnte dari variabel environment `FONNTE_TOKEN` tanpa nilai default.
- Fungsi: Mengembalikan string token jika diisi di `.env`, atau `null` jika tidak disetel.
- Kegunaan: Dibaca oleh `App\Services\FonnteService::kirimPesan()` di dua titik. Pertama sebagai pemeriksaan dry-run (jika kosong atau masih bernilai placeholder `'fonnte-token'` di luar environment testing, pesan hanya dicatat ke log lokal dan mengembalikan `true`). Kedua sebagai nilai header HTTP `Authorization` saat mengirim POST request ke API Fonnte.
- Manfaat & Dampak: Menjaga token tetap di luar kode sumber menghindari penyalahgunaan kuota WhatsApp oleh pihak luar. Mekanisme dry-run berbasis nilai kosong ini juga membuat development lokal tidak perlu repot mendaftarkan nomor WhatsApp aktif hanya untuk mencoba alur reservasi.

#### Baris 5: Alamat endpoint pengiriman pesan Fonnte
```php
    'url' => env('FONNTE_URL', 'https://api.fonnte.com/send'),
```
- Arti: Menyimpan URL endpoint REST API Fonnte untuk mengirim pesan WhatsApp, dengan bawaan `https://api.fonnte.com/send`.
- Fungsi: Memungkinkan alamat endpoint diganti lewat variabel `FONNTE_URL` di `.env` tanpa menyentuh kode PHP.
- Kegunaan: Disediakan bagi layanan pengirim WhatsApp apabila suatu saat endpoint Fonnte berubah atau diarahkan ke server mock internal. Pada implementasi `FonnteService.php` baris 48 saat ini, string `'https://api.fonnte.com/send'` masih ditulis langsung alih-alih membaca `config('fonnte.url')`.
- Manfaat & Dampak: Karena belum dihubungkan ke `FonnteService`, mengubah `FONNTE_URL` di `.env` belum akan mengubah target pengiriman sebelum service-nya diubah untuk memakai `config('fonnte.url')`.

#### Baris 6-8: Batas timeout HTTP dan penutup array
```php
    'timeout' => (int) env('FONNTE_TIMEOUT', 15),
    'connect_timeout' => (int) env('FONNTE_CONNECT_TIMEOUT', 5),
];
```
- Arti: Mengatur batas waktu tunggu total request (`timeout` bawaan 15 detik) dan batas waktu pembentukan koneksi TCP/TLS (`connect_timeout` bawaan 5 detik), keduanya di-cast menjadi integer.
- Fungsi: Menyediakan angka integer siap pakai bagi HTTP client agar tidak terjadi error tipe data ketika membaca string dari `.env`.
- Kegunaan: Dimaksudkan sebagai konfigurasi timeout pengiriman WhatsApp agar worker queue tidak menggantung terlalu lama saat server Fonnte lambat. Sama seperti key `url`, `FonnteService.php` baris 44-45 saat ini masih menanam angka tetap `Http::timeout(5)->connectTimeout(3)` sehingga kedua key ini belum benar-benar terpakai di runtime.
- Manfaat & Dampak: Menyediakan konfigurasi timeout terpisah adalah praktik yang sehat agar tim ops bisa menaikkan batas tunggu tanpa rilis kode baru. Namun developer perlu menyadari bahwa mengubah `FONNTE_TIMEOUT` atau `FONNTE_CONNECT_TIMEOUT` di `.env` saat ini belum berpengaruh sampai `FonnteService` beralih membacanya lewat `config()`.

**Catatan Baris Kritis**
- Baris 4 (`token`): Rahasia akses ke akun WhatsApp Fonnte; kebocoran token ini memungkinkan pihak lain mengirim pesan WhatsApp atas nama nomor kost. Selain itu, bila nilai di server produksi tidak sengaja kosong atau tertinggal sebagai `'fonnte-token'`, `FonnteService` akan masuk mode dry-run diam-diam sehingga pesan penyewa tidak benar-benar terkirim meski log tampak sukses.
- Baris 5-7 (`url`, `timeout`, `connect_timeout`): Ada ketidaksinkronan antara konfigurasi yang didefinisikan di sini dan pemakaian aktual di `App\Services\FonnteService` yang masih menuliskan nilai statis.

---

## `config/reservasi.php` (22 baris)

**Konteks File**
File ini menyimpan aturan main inti untuk domain bisnis penyewaan kamar di `asri-boarding-house`: persentase uang muka (DP), batas durasi sewa harian/mingguan/bulanan, nomor WhatsApp admin fallback, masa kedaluwarsa pembayaran reservasi, serta gambar cadangan kamar per kategori. Nilai-nilainya dipakai lintas lapisan aplikasi, mulai dari model `Kamar`, service `ReservasiService` dan `NotifikasiService`, command `CancelExpiredReservations`, form request (`StoreReservasiRequest`, `StorePenyewaRequest`, `UpdatePenyewaRequest`), controller (`LandingController`, `Admin\SettingController`), `LayoutSettingComposer`, sampai berbagai Blade template.

### Bedah Per Baris / Blok Kode

#### Baris 1-4: Pembuka file dan persentase DP reservasi
```php
<?php

return [
    'dp_percentage' => (float) env('RESERVASI_DP_PERCENTAGE', 0.30),
```
- Arti: Mengembalikan array konfigurasi dengan key pertama `dp_percentage` yang menyatakan porsi uang muka sebesar 30% (`0.30`) dalam format pecahan desimal `float`.
- Fungsi: Membaca `RESERVASI_DP_PERCENTAGE` dari `.env`, mengonversinya menjadi bilangan pecahan `(float)`, atau memakai `0.30` jika tidak ditentukan.
- Kegunaan: Dibaca oleh `App\Services\ReservasiService` saat menghitung nominal tagihan DP reservasi baru dan oleh `App\Models\Kamar` (baris 130) untuk menghitung estimasi DP kamar di halaman publik.
- Manfaat & Dampak: Menaruh angka DP di konfigurasi membuat pengelola kost bisa mengubah kebijakan uang muka (misalnya naik ke `0.50`) secara konsisten di semua perhitungan kalkulator harga dan tagihan. Kalau nilai ini keliru diisi angka bulat `30` alih-alih `0.30`, tagihan DP yang dikirim ke Midtrans bisa melonjak 30 kali lipat dari harga sewa asli.

#### Baris 5-14: Batas minimum dan maksimum durasi per tipe sewa
```php
    'min_durasi' => [
        'harian' => 1,
        'mingguan' => 1,
        'bulanan' => 1,
    ],
    'max_durasi' => [
        'harian' => 30,
        'mingguan' => 8,
        'bulanan' => 12,
    ],
```
- Arti: Mendefinisikan batas bawah (`min_durasi`) dan batas atas (`max_durasi`) lama sewa untuk ketiga skema sewa: harian (1 sampai 30 hari), mingguan (1 sampai 8 minggu), dan bulanan (1 sampai 12 bulan).
- Fungsi: Menyediakan array bersarang statis yang bisa diakses memakai dot notation dinamis seperti `config("reservasi.max_durasi.{$tipeSewa}")`.
- Kegunaan: Dipakai langsung untuk validasi backend di `StoreReservasiRequest`, `StorePenyewaRequest`, `UpdatePenyewaRequest`, `Admin\SettingController` (saat memvalidasi durasi paket promo), dan `Public\LandingController` (simulasi harga). Batas atasnya juga dicetak ke skrip JavaScript pada `resources/views/admin/settings/index.blade.php` baris 366-368 agar input form admin selalu serasi dengan aturan validasi server.
- Manfaat & Dampak: Sumber kebenaran tunggal ini mencegah selisih aturan antara form frontend, panel admin, dan validasi request. Menghapus salah satu key tipe sewa atau mengubah batasnya jadi nol dapat menyebabkan validasi menolak pesanan sah atau malah meloloskan input durasi ekstrem yang merusak perhitungan tanggal jatuh tempo.

#### Baris 15: Nomor WhatsApp admin utama
```php
    'admin_wa' => env('ADMIN_WA_NUMBER', '62895330031313'),
```
- Arti: Menyimpan nomor WhatsApp admin dalam format kode negara Indonesia (`62...`), diambil dari `ADMIN_WA_NUMBER` dengan nilai bawaan `62895330031313`.
- Fungsi: Memberikan string nomor tujuan WhatsApp yang siap dipakai baik untuk pengiriman API Fonnte maupun pembuatan tautan `https://wa.me/...`.
- Kegunaan: Digunakan oleh `NotifikasiService` saat mengirim notifikasi masuk ke pihak admin (misalnya ketika ada reservasi baru atau keluhan masuk), serta menjadi fallback di `LayoutSettingComposer`, `LandingController`, `layouts/landing.blade.php`, `landing/show.blade.php`, `cta-whatsapp.blade.php`, dan `kamar-card.blade.php` bila pengaturan `contact_whatsapp` di tabel database `settings` masih kosong.
- Manfaat & Dampak: Memastikan tombol hubungi admin dan notifikasi sistem tetap berjalan sekalipun tabel `settings` belum diisi admin. Jika nomor fallback ini lupa diperbarui saat proyek dipakai untuk properti kost lain, pesan calon penyewa bisa nyasar ke nomor bawaan.

#### Baris 16: Masa kedaluwarsa reservasi belum dibayar
```php
    'expire_hours' => (int) env('RESERVASI_EXPIRE_HOURS', 24),
```
- Arti: Menentukan berapa jam reservasi berstatus `pending` dibiarkan menunggu pembayaran sebelum dibatalkan otomatis, defaultnya 24 jam.
- Fungsi: Membaca `RESERVASI_EXPIRE_HOURS` dan mengubahnya ke integer.
- Kegunaan: Dibaca oleh perintah terjadwal `App\Console\Commands\CancelExpiredReservations` (`reservasi:cancel-expired` yang berjalan setiap jam via `routes/console.php`). Command tersebut membatalkan reservasi yang melewati batas jam ini agar kamar kembali tersedia bagi penyewa lain.
- Manfaat & Dampak: Menjaga stok kamar tidak terkunci selamanya oleh calon penyewa yang batal membayar. Perhatikan juga relasinya dengan `MidtransService::createSnapTokenReservasi()` yang menyetel expiry Snap sebesar 24 jam: kalau `RESERVASI_EXPIRE_HOURS` diubah terlalu singkat (misal 1 jam) tanpa menyelaraskan durasi expiry di `MidtransService`, penyewa bisa saja terlanjur membayar di Midtrans setelah sistem lokal membatalkan reservasinya.

#### Baris 17-22: Gambar cadangan kamar per tipe dan penutup array
```php
    'fallback_images' => [
        'vip' => env('FALLBACK_IMG_VIP', 'https://images.unsplash.com/photo-1618773928121-c32242e63f39?auto=format&fit=crop&w=600&q=80'),
        'deluxe' => env('FALLBACK_IMG_DELUXE', 'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=600&q=80'),
        'standar' => env('FALLBACK_IMG_STANDAR', 'https://images.unsplash.com/photo-1598928506311-c55ded91a20c?auto=format&fit=crop&w=600&q=80'),
    ],
];
```
- Arti: Memetakan tiga kelas kamar (`vip`, `deluxe`, `standar`) ke URL foto cadangan Unsplash yang bisa diganti via variabel `.env`, lalu menutup array konfigurasi.
- Fungsi: Mengembalikan array URL gambar default sehingga model bisa langsung memilih foto berdasarkan tipe kamar tanpa query tambahan.
- Kegunaan: Dipakai di accessor model `App\Models\Kamar` (baris 143) ketika kolom `foto` kamar belum diunggah admin atau file fisiknya tidak ditemukan di storage publik.
- Manfaat & Dampak: Tampilan katalog landing page tetap terlihat rapi tanpa ikon gambar rusak walau admin baru menambahkan data kamar tanpa foto. Karena URL bawaannya mengarah ke layanan eksternal Unsplash, pada lingkungan tanpa internet atau bila URL Unsplash kedaluwarsa, admin sebaiknya mengganti ketiga variabel `FALLBACK_IMG_*` ke aset lokal.

**Catatan Baris Kritis**
- Baris 4 (`dp_percentage`): Langsung menentukan nominal uang yang ditagihkan ke Midtrans. Nilai harus tetap berupa desimal antara `0` dan `1` (misal `0.30` untuk 30%), bukan persentase bulat.
- Baris 16 (`expire_hours`): Harus selaras dengan durasi kedaluwarsa Snap Token (24 jam) di `MidtransService` agar tidak memicu kondisi di mana reservasi sudah dibatalkan cron lokal namun pembayaran Midtrans masih terbuka dan berhasil dibayar.

---

## `config/settings.php` (116 baris)

**Konteks File**
File ini menjadi kamus nilai bawaan (default fallback) bagi seluruh konten dinamis situs yang dikelola admin melalui tabel `settings` di database. Model `App\Models\Setting` memuat seluruh isi `settings.defaults` saat booting dan menggunakannya apabila baris setting di database belum ada atau kosong. Selain itu, `App\Http\View\Composers\LayoutSettingComposer` dan `resources/views/landing/index.blade.php` membaca key-key di file ini agar landing page, halaman login, panel penyewa, dan sidebar admin tetap tampil utuh bahkan pada instalasi baru sebelum admin mengisi pengaturan.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Pembuka file, komentar dokumentasi, dan root key `defaults`
```php
<?php

return [

    /*
    |--------------------------------------------------------------------------
    | Default Setting Values
    |--------------------------------------------------------------------------
    |
    | Default configurations for the landing page, contact information,
    | marketing promo packages, and about us section.
    |
    */

    'defaults' => [
```
- Arti: Membuka array konfigurasi `settings` dengan satu grup utama bernama `defaults` yang merangkum seluruh nilai bawaan tampilan, kontak, promo, dan profil kost.
- Fungsi: Membentuk struktur `config('settings.defaults.<nama_key>')` yang kemudian disalin ke properti statis `Setting::$defaults` pada metode `Setting::booted()`.
- Kegunaan: Menjaga batas yang rapi antara nilai default berbasis file konfigurasi dan nilai dinamis yang disimpan admin di tabel `settings`.
- Manfaat & Dampak: Jika key `defaults` diubah namanya tanpa memperbarui `App\Models\Setting` dan `LayoutSettingComposer`, seluruh fallback konten halaman depan akan mengembalikan `null`.

#### Baris 16-24: Identitas merek dan konten bagian hero landing page
```php
        'logo_text' => env('SETTING_LOGO_TEXT', 'Asri Boarding House'),
        'logo_icon' => env('SETTING_LOGO_ICON', '🏡'),
        'hero_tagline' => env('SETTING_HERO_TAGLINE', '✨ Hunian Terpopuler & Modern: Asri Boarding House'),
        'hero_title' => env('SETTING_HERO_TITLE', 'Kost Eksklusif Bebas Ribet di Semarang'),
        'hero_description' => env(
            'SETTING_HERO_DESC',
            'Solusi kost eksklusif bebas ribet untuk mahasiswa dan pekerja di Semarang. Satu harga sudah mencakup semua kenyamanan: Internet Super Cepat tanpa kuota, Listrik Gratis, serta lingkungan yang Aman & Tenteram. Tersedia 32 unit kamar eksklusif yang siap menjadi tempat terbaikmu untuk produktif sekaligus beristirahat setelah seharian beraktivitas.'
        ),
        'hero_image' => env('SETTING_HERO_IMAGE', 'images/hero-dummy.png'),
```
- Arti: Menetapkan nama brand, ikon emoji logo, tagline, judul utama, paragraf deskripsi, serta path gambar hero untuk halaman depan, semuanya bisa ditimpa via `.env`.
- Fungsi: Menyediakan nilai teks dan path relatif gambar (`images/hero-dummy.png`) yang dibaca ketika `Setting::get()` tidak menemukan entri berisi di database.
- Kegunaan: Disuntikkan oleh `LayoutSettingComposer` ke `layouts.landing`, `layouts.navigation-landing`, `layouts.guest`, `layouts.admin-sidebar`, serta semua view di bawah `landing.*`, `penyewa.*`, dan `auth.*`. Khusus `hero_image` juga dicek ulang di `resources/views/landing/index.blade.php` baris 6.
- Manfaat & Dampak: Memudahkan rebranding cepat untuk cabang kost baru hanya lewat `.env` atau halaman Admin Settings tanpa menyunting banyak file Blade. Kalau path default `images/hero-dummy.png` tidak tersedia di direktori `public/`, gambar hero pada instalasi baru akan kosong sampai admin mengunggah gambar lewat menu pengaturan.

#### Baris 26-30: Informasi kontak dan sematan Google Maps
```php
        'contact_address' => env('SETTING_CONTACT_ADDRESS', 'Jl. Maera Sari No.1/no.12, Tembalang, Kec. Tembalang, Kota Semarang, Jawa Tengah 50275'),
        'contact_whatsapp' => env('ADMIN_WA_NUMBER', '0895330031313'),
        'contact_email' => env('SETTING_CONTACT_EMAIL', 'info@asriboardinghouse.com'),
        'google_maps_url' => env('SETTING_MAPS_URL', 'https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3959.6052329388147!2d110.4357388!3d-7.0555541!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2e708c3ea3f605a1%3A0x6338b7e289bf6560!2sJl.%20Maera%20Sari%2C%20Tembalang%2C%20Kec.%20Tembalang%2C%20Kota%20Semarang%2C%20Jawa%20Tengah!5e0!3m2!1sid!2sid!4v1717460000000!5m2!1sid!2sid'),
        'google_maps_embed' => '<iframe src="' . env('SETTING_MAPS_URL', 'https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3959.6052329388147!2d110.4357388!3d-7.0555541!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2e708c3ea3f605a1%3A0x6338b7e289bf6560!2sJl.%20Maera%20Sari%2C%20Tembalang%2C%20Kec.%20Tembalang%2C%20Kota%20Semarang%2C%20Jawa%20Tengah!5e0!3m2!1sid!2sid!4v1717460000000!5m2!1sid!2sid') . '" width="100%" height="450" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>',
```
- Arti: Menyimpan alamat fisik kost di Tembalang Semarang, nomor WhatsApp kontak, alamat email, URL embed Google Maps, serta potongan HTML `<iframe>` siap tampil yang dirakit dari `SETTING_MAPS_URL`.
- Fungsi: `contact_whatsapp` memakai variabel environment yang sama dengan `config/reservasi.php` (`ADMIN_WA_NUMBER`), meskipun fallback lokalnya ditulis berawalan `0` (`0895330031313`) yang nanti dinormalisasi ke `62...` oleh `Setting::formatWhatsapp()`. Baris 30 menggabungkan `SETTING_MAPS_URL` langsung ke dalam atribut `src="..."` sebuah tag `<iframe>` dengan `loading="lazy"`.
- Kegunaan: Ditampilkan pada footer, bagian lokasi landing page, tombol WhatsApp, dan formulir edit pengaturan admin.
- Manfaat & Dampak: Calon penyewa langsung melihat lokasi peta interaktif dan kontak aktif sejak halaman pertama kali dibuka. Namun baris 30 melakukan konkatenasi langsung nilai `env('SETTING_MAPS_URL')` ke dalam HTML `<iframe>` tanpa escaping, sehingga `SETTING_MAPS_URL` di `.env` harus selalu berisi URL embed Google Maps yang bersih dari tanda kutip atau karakter HTML berbahaya.

#### Baris 32-37: Rekening bank manual dan durasi sewa default sistem
```php
        'bank_name' => env('SETTING_BANK_NAME', 'Bank Mandiri'),
        'bank_account_number' => env('SETTING_BANK_ACCOUNT', '123-456-7890'),
        'bank_account_owner' => env('SETTING_BANK_OWNER', 'Asri Boarding House'),

        // System Settings
        'durasi_sewa_default' => (string) env('SETTING_DURASI_SEWA_DEFAULT', '12'),
```
- Arti: Menentukan detail rekening bank bawaan (nama bank, nomor rekening, atas nama) serta durasi sewa default sistem sebanyak 12 bulan dalam bentuk string.
- Fungsi: Nilai rekening dapat diganti dari `.env` atau dari menu pengaturan admin. Khusus `durasi_sewa_default` di-cast secara eksplisit menjadi `(string)` agar selaras dengan kolom `value` bertipe teks di tabel `settings`.
- Kegunaan: Informasi bank ditampilkan pada panduan transfer atau nota bila diperlukan, sedangkan `durasi_sewa_default` menjadi rujukan awal kontrak sewa jangka panjang.
- Manfaat & Dampak: Nomor rekening bawaan `'123-456-7890'` jelas hanyalah placeholder pengembangan; membiarkannya tampil di produksi akan membingungkan penyewa yang ingin transfer manual.

#### Baris 39-59: Key promo datar (kompatibilitas mundur)
```php
        // Backward-compatible Flat Promo Keys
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

        'promo_section_title' => 'Paket Promo Spesial',
        'promo_section_subtitle' => 'Pilih paket sewa terbaik untuk hemat lebih banyak!',
```
- Arti: Menyimpan tiga paket promo (1 bulan diskon 0%, 3 bulan diskon 5%, 12 bulan diskon 8.33%) plus judul dan subjudul seksinya dalam format key datar (`promo_pkg1_*` sampai `promo_pkg3_*`).
- Fungsi: Karena tabel database `settings` menyimpan pasangan `key => value` sederhana (satu baris per key teks), format datar ini cocok satu-banding-satu dengan kolom database dan loop `for ($i = 1; $i <= 3; $i++)`.
- Kegunaan: Dibaca langsung oleh `Setting::getDiscountForDuration()` untuk mencari persentase diskon saat penyewa memilih tipe sewa dan durasi tertentu, serta oleh `LayoutSettingComposer` untuk menampilkan judul seksi promo di landing page.
- Manfaat & Dampak: Menghitung diskon 8.33% untuk sewa 12 bulan setara potongan sekitar 1 bulan gratis (`1 / 12 = 8.33%`). Jika salah satu angka `promo_pkg*_discount` atau `promo_pkg*_duration` diubah di sini, perhatikan pula array terstruktur di baris 62-91 supaya keduanya tidak saling bertentangan.

#### Baris 61-91: Struktur paket promo dinamis (`promo_section`)
```php
        // Structured Dynamic Marketing Packages
        'promo_section' => [
            'title' => env('SETTING_PROMO_TITLE', 'Paket Promo Spesial'),
            'subtitle' => env('SETTING_PROMO_SUBTITLE', 'Pilih paket sewa terbaik untuk hemat lebih banyak!'),
            'packages' => [
                [
                    'id' => 'pkg1',
                    'name' => 'Paket Fleksibel Bulanan',
                    'type' => 'bulanan',
                    'duration' => 1,
                    'discount_percentage' => 0.0,
                    'description' => 'Sewa bulanan standar tanpa komitmen panjang, bayar per bulan sesuai kebutuhan.',
                ],
                [
                    'id' => 'pkg2',
                    'name' => 'Paket Hemat Triwulan',
                    'type' => 'bulanan',
                    'duration' => 3,
                    'discount_percentage' => 5.0,
                    'description' => 'Pilihan cerdas sewa 3 bulan sekaligus dengan harga promo lebih terjangkau.',
                ],
                [
                    'id' => 'pkg3',
                    'name' => 'Paket Tahunan Super Promo',
                    'type' => 'bulanan',
                    'duration' => 12,
                    'discount_percentage' => 8.33,
                    'description' => 'Hemat maksimal! Sewa 12 bulan penuh, diskon spesial setara GRATIS 1 bulan sewa.',
                ],
            ],
        ],
```
- Arti: Merepresentasikan kembali judul seksi promo dan ketiga paket promo sebelumnya ke dalam bentuk array bersarang yang rapi dengan tipe angka asli (`int` untuk `duration` dan `float` untuk `discount_percentage`).
- Fungsi: Menyediakan struktur list paket yang mudah diiterasi menggunakan `foreach` tanpa perlu menyusun nama key dinamis `promo_pkg{$i}_*`.
- Kegunaan: Dipakai sebagai jalur fallback kedua di `Setting::getDiscountForDuration()` (baris 85 `App\Models\Setting`) apabila pencarian lewat key datar `promo_pkg1..3` tidak menemukan kombinasi tipe dan durasi yang cocok.
- Manfaat & Dampak: Memudahkan pengembangan fitur promo yang lebih fleksibel di masa depan (misalnya menambah paket ke-4 atau ke-5). Kekurangannya adalah duplikasi data dengan blok baris 39-59, jadi pengembang harus selalu memperbarui kedua blok jika mengubah skema diskon bawaan.

#### Baris 93-100: Konten "Tentang Kami" format datar
```php
        // Tentang Kami Settings
        'about_title' => 'Tentang Kami',
        'about_description' => 'Kost Asri Boarding House adalah hunian eksklusif modern yang didesain secara khusus untuk memenuhi kebutuhan tempat tinggal mahasiswa dan profesional muda di kawasan Semarang. Berkomitmen menghadirkan keseimbangan antara kenyamanan, fungsionalitas, keamanan, serta kemudahan transaksi digital.',
        'about_visi' => 'Menjadi pelopor hunian kost modern terintegrasi yang paling tepercaya dengan mengedepankan kualitas layanan, kelengkapan fasilitas, serta integrasi teknologi untuk memberikan pengalaman tinggal terbaik bagi mahasiswa dan pekerja.',
        'about_misi_1' => 'Konsisten memelihara kebersihan, ketertiban, dan keindahan lingkungan hunian.',
        'about_misi_2' => 'Menyediakan fasilitas premium modern demi kemudahan belajar dan produktivitas bekerja.',
        'about_misi_3' => 'Menerapkan sistem administrasi reservasi dan pembayaran digital yang aman, transparan, dan realtime.',
        'about_misi_4' => 'Membangun komunikasi dan hubungan kekeluargaan yang baik dengan seluruh penghuni.',
```
- Arti: Berisi teks bawaan judul, deskripsi profil, visi, dan empat poin misi kost dalam bentuk key datar.
- Fungsi: Menjadi pasangan 1-ke-1 dengan kolom `key` pada tabel `settings` yang diisi lewat formulir halaman pengaturan admin.
- Kegunaan: Dibaca oleh `LayoutSettingComposer` (baris 35-41) untuk mengoper variabel `$aboutTitle`, `$aboutDescription`, `$aboutVisi`, serta `$aboutMisi1` hingga `$aboutMisi4` ke tampilan landing page.
- Manfaat & Dampak: Admin dapat langsung menyunting profil, visi, dan keempat misi lewat dashboard tanpa mengubah kode, sementara jika dikosongkan halaman publik tetap punya narasi profil yang lengkap.

#### Baris 102-116: Konten "Tentang Kami" format terstruktur dan penutup file
```php
        // Structured About Us Section
        'about' => [
            'title' => env('SETTING_ABOUT_TITLE', 'Tentang Kami'),
            'description' => env('SETTING_ABOUT_DESC', 'Kost Asri Boarding House adalah hunian eksklusif modern yang didesain secara khusus untuk memenuhi kebutuhan tempat tinggal mahasiswa dan profesional muda di kawasan Semarang. Berkomitmen menghadirkan keseimbangan antara kenyamanan, fungsionalitas, keamanan, serta kemudahan transaksi digital.'),
            'visi' => env('SETTING_ABOUT_VISI', 'Menjadi pelopor hunian kost modern terintegrasi yang paling tepercaya dengan mengedepankan kualitas layanan, kelengkapan fasilitas, serta integrasi teknologi untuk memberikan pengalaman tinggal terbaik bagi mahasiswa dan pekerja.'),
            'misi' => [
                'Konsisten memelihara kebersihan, ketertiban, dan keindahan lingkungan hunian.',
                'Menyediakan fasilitas premium modern demi kemudahan belajar dan produktivitas bekerja.',
                'Menerapkan sistem administrasi reservasi dan pembayaran digital yang aman, transparan, dan realtime.',
                'Membangun komunikasi dan hubungan kekeluargaan yang baik dengan seluruh penghuni.',
            ],
        ],
    ],

];
```
- Arti: Versi terstruktur dari bagian "Tentang Kami" yang mengelompokkan empat misi ke dalam satu array `misi` dan membuka opsi override lewat variabel `.env` (`SETTING_ABOUT_TITLE`, `SETTING_ABOUT_DESC`, `SETTING_ABOUT_VISI`), lalu menutup `defaults` dan array root.
- Fungsi: Memungkinkan pengambilan seluruh blok profil sekaligus melalui `config('settings.defaults.about')`.
- Kegunaan: Menjadi struktur alternatif yang rapi bagi komponen atau API yang membutuhkan data profil terkelompok. Di proyek saat ini, `LayoutSettingComposer` tetap memakai key datar (`about_title`, `about_misi_1`, dan seterusnya) agar langsung sinkron dengan tabel database `settings`.
- Manfaat & Dampak: Memberikan dukungan override dari `.env`, tetapi sama seperti bagian promo, adanya dua representasi datar dan bersarang menuntut kehati-hatian agar teks profil tidak berbeda antara keduanya saat ada revisi konten.

**Catatan Baris Kritis**
- Baris 30 (`google_maps_embed`): String HTML `<iframe>` disusun langsung dari `env('SETTING_MAPS_URL')` tanpa sanitasi di level config. Apabila variabel `.env` tersebut diubah dengan input sembarangan atau mengandung tanda kutip, atribut HTML dapat rusak atau memicu injeksi markup di halaman publik (meskipun input dari form admin disaring lewat `SanitizerService::sanitizeGoogleMapsEmbed`).
- Baris 32-34 (`bank_*`): Nilai bawaan nomor rekening (`123-456-7890`) adalah data dummy; wajib diisi nilai asli melalui database `settings` atau `.env` sebelum aplikasi dipakai operasional.
- Baris 40-56 dan 65-90 (promo diskon): Nilai diskon di sini langsung memengaruhi nominal pembayaran lewat `Setting::getDiscountForDuration()`, sehingga ketidaksinkronan antara key datar dan struktur `promo_section.packages` dapat menimbulkan selisih harga bila tabel `settings` kosong.

---

## Bagian 2 - Konfigurasi inti Laravel

## `config/app.php` (127 baris)

**Konteks File**
File ini adalah pusat konfigurasi identitas dan runtime dasar Laravel 12 bagi `asri-boarding-house`. Kustomisasi utama proyek terletak pada baris 68 yang mengubah zona waktu bawaan dari `UTC` menjadi `Asia/Jakarta` agar penanggalan tagihan, denda keterlambatan, batas waktu reservasi, dan penjadwalan cron selaras dengan waktu Indonesia Barat. Selain dipakai internal oleh framework, `app.name` dan `app.url` dipanggil secara luas oleh `MidtransService` (untuk header `X-Override-Notification`), `NotifikasiService`, `NotificationTemplateBuilder`, `BaseResetPasswordNotification`, `layouts/app.blade.php`, dan `wa-float-button.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Pembuka file dan nama aplikasi
```php
<?php

return [

    /*
    |--------------------------------------------------------------------------
    | Application Name
    |--------------------------------------------------------------------------
    |
    | This value is the name of your application, which will be used when the
    | framework needs to place the application's name in a notification or
    | other UI elements where an application name needs to be displayed.
    |
    */

    'name' => env('APP_NAME', 'Laravel'),
```
- Arti: Membuka array konfigurasi `app` dan membaca nama aplikasi dari variabel `APP_NAME` dengan fallback `'Laravel'`.
- Fungsi: Laravel menyuplai nilai ini ke judul halaman, nama pengirim email default di `config/mail.php`, serta pembentuk slug prefix cookie session, cache, dan Redis.
- Kegunaan: Dibaca oleh `BaseResetPasswordNotification` (judul email reset password), `layouts/app.blade.php`, `welcome.blade.php`, dan `components/wa-float-button.blade.php`.
- Manfaat & Dampak: Mengubah `APP_NAME` di `.env` (misalnya menjadi `"Asri Boarding House"`) langsung memperbarui identitas aplikasi di email maupun nama cookie tanpa mengubah kode sumber. Catatan tambahan: `components/wa-float-button.blade.php` baris 2 sempat memanggil `config('app.whatsapp_number')`, tetapi key tersebut tidak didefinisikan di `config/app.php` sehingga komponen tersebut selalu jatuh ke nilai fallback-nya sendiri.

#### Baris 18-42: Mode lingkungan (`env`) dan mode debug (`debug`)
```php
    'env' => env('APP_ENV', 'production'),

    /*
    |--------------------------------------------------------------------------
    | Application Debug Mode
    |--------------------------------------------------------------------------
    |
    | When your application is in debug mode, detailed error messages with
    | stack traces will be shown on every error that occurs within your
    | application. If disabled, a simple generic error page is shown.
    |
    */

    'debug' => (bool) env('APP_DEBUG', false),
```
- Arti: Menentukan nama environment berjalan (`local`, `testing`, `staging`, `production`) dengan default aman `production`, serta menyalakan atau mematikan tampilan stack trace galat lewat `debug` yang default-nya `false`.
- Fungsi: Nilai `app.env` dibaca saat kode memanggil `app()->environment(...)`. Sementara itu `app.debug` mengatur apakah exception ditampilkan secara rinci lengkap dengan potongan kode dan variabel request atau hanya halaman error generik.
- Kegunaan: Di `asri-boarding-house`, `app()->environment('testing')` dipakai oleh `FonnteService` (untuk mematikan dry-run dan melempar ulang exception), `QueueConfiguration` (menjadikan backoff 0 detik saat unit test), serta `CheckSystemHealthCommand` (`abh:check-status`) untuk menilai apakah config/route cache seharusnya aktif.
- Manfaat & Dampak: Default `production` dan `false` memberi jaring pengaman bila file `.env` hilang di server. Menyalakan `APP_DEBUG=true` di server produksi sangat berbahaya karena pesan galat bisa membocorkan kredensial database, struktur tabel, hingga potongan token.

#### Baris 44-55: URL dasar aplikasi (`url`)
```php
    /*
    |--------------------------------------------------------------------------
    | Application URL
    |--------------------------------------------------------------------------
    |
    | This URL is used by the console to properly generate URLs when using
    | the Artisan command line tool. You should set this to the root of the
    | application so that it's available within Artisan commands.
    |
    */

    'url' => env('APP_URL', 'http://localhost'),
```
- Arti: Mendefinisikan alamat root publik aplikasi, dengan bawaan `http://localhost`.
- Fungsi: Menjadi dasar pembuatan tautan absolut ketika aplikasi berjalan dari CLI/queue worker (yang tidak punya konteks HTTP request) dan dipakai ulang oleh config lain seperti `filesystems.php`, `mail.php`, dan `services.php`.
- Kegunaan: Sangat sering dipakai di proyek ini: `MidtransService` menyusun endpoint webhook `/api/midtrans/callback` dan `/api/midtrans/callback-reservasi` dari `config('app.url')`; `NotifikasiService` dan `NotificationTemplateBuilder` membangun link dashboard penyewa, halaman tagihan, dan link unduh nota PDF untuk dikirim via WhatsApp/email; `config/services.php` juga memakainya membentuk callback Google OAuth.
- Manfaat & Dampak: Jika `APP_URL` di `.env` dibiarkan `http://localhost` pada server produksi, semua tombol tautan di WhatsApp/email penyewa tidak bisa diklik, callback Google OAuth ditolak, dan header `X-Override-Notification` ke Midtrans tidak akan pernah mencapai server.

#### Baris 57-68: Zona waktu aplikasi (kustomisasi proyek: `Asia/Jakarta`)
```php
    /*
    |--------------------------------------------------------------------------
    | Application Timezone
    |--------------------------------------------------------------------------
    |
    | Here you may specify the default timezone for your application, which
    | will be used by the PHP date and date-time functions. The timezone
    | is set to "UTC" by default as it is suitable for most use cases.
    |
    */

    'timezone' => env('APP_TIMEZONE', 'Asia/Jakarta'),
```
- Arti: Mengatur zona waktu default PHP dan Carbon ke `Asia/Jakarta` (WIB, UTC+7), dengan tetap memberi opsi override lewat `APP_TIMEZONE`.
- Fungsi: Laravel memanggil `date_default_timezone_set()` memakai nilai ini saat booting sehingga fungsi `now()`, `Carbon::now()`, timestamp database Eloquent, serta waktu log semuanya berada di WIB.
- Kegunaan: Menjaga konsistensi waktu untuk seluruh siklus bisnis kost di Semarang, mulai dari stempel waktu `expiry.start_time` di `MidtransService`, batas 24 jam `CancelExpiredReservations`, perhitungan hari keterlambatan denda, hingga sinkronisasi jadwal task di `routes/console.php` yang juga memakai `Asia/Jakarta`.
- Manfaat & Dampak: Kustomisasi dari bawaan Laravel (`UTC`) ke `Asia/Jakarta` menghindarkan selisih 7 jam yang sering membuat tagihan bulanan dianggap telat sehari lebih cepat atau tanggal pembayaran bergeser ke hari sebelumnya. Perlu diketahui, teks komentar bawaan di baris 64 masih menyebut `"UTC" by default`, padahal nilai kode aktual di baris 68 sudah diubah proyek ke `'Asia/Jakarta'`.

#### Baris 70-85: Bahasa aplikasi, fallback locale, dan locale Faker
```php
    /*
    |--------------------------------------------------------------------------
    | Application Locale Configuration
    |--------------------------------------------------------------------------
    |
    | The application locale determines the default locale that will be used
    | by Laravel's translation / localization methods. This option can be
    | set to any locale for which you plan to have translation strings.
    |
    */

    'locale' => env('APP_LOCALE', 'en'),

    'fallback_locale' => env('APP_FALLBACK_LOCALE', 'en'),

    'faker_locale' => env('APP_FAKER_LOCALE', 'en_US'),
```
- Arti: Mengatur bahasa utama terjemahan (`locale`), bahasa cadangan saat key terjemahan tidak ditemukan (`fallback_locale`), dan format lokal generator data dummy Faker (`faker_locale`).
- Fungsi: Memilih folder bahasa di `lang/` untuk pesan validasi dan helper `__()`/`trans()`, serta memformat nama/alamat palsu ketika Factory atau Seeder memakai `fake()`.
- Kegunaan: Menjadi standar lokalisasi framework saat merender pesan validasi bawaan Laravel dan saat menjalankan factory pada pengujian otomatis.
- Manfaat & Dampak: Tetap mempertahankan fallback `'en'` mencegah key mentah seperti `validation.required` tampil ke pengguna bila file bahasa kustom Indonesia tidak melengkapi semua entri.

#### Baris 87-106: Algoritma enkripsi, kunci aplikasi, dan rotasi kunci lama
```php
    /*
    |--------------------------------------------------------------------------
    | Encryption Key
    |--------------------------------------------------------------------------
    |
    | This key is utilized by Laravel's encryption services and should be set
    | to a random, 32 character string to ensure that all encrypted values
    | are secure. You should do this prior to deploying the application.
    |
    */

    'cipher' => 'AES-256-CBC',

    'key' => env('APP_KEY'),

    'previous_keys' => [
        ...array_filter(
            explode(',', (string) env('APP_PREVIOUS_KEYS', ''))
        ),
    ],
```
- Arti: Menetapkan algoritma enkripsi simetris `AES-256-CBC`, mengambil kunci utama dari `APP_KEY`, serta memecah daftar kunci lama dari `APP_PREVIOUS_KEYS` (dipisahkan koma) menjadi array bersih tanpa string kosong.
- Fungsi: Dipakai oleh `Encrypter` Laravel untuk mengenkripsi cookie session, token CSRF, signed URL, serta nilai yang dipanggil lewat `Crypt::encrypt()`. Operator spread `...` bersama `array_filter()` memastikan string kosong `''` menghasilkan array `[]` yang rapi.
- Kegunaan: Melindungi integritas cookie sesi login admin/penyewa dan cookie `guest_chat_token` agar tidak bisa dipalsukan di sisi browser.
- Manfaat & Dampak: Dukungan `previous_keys` (fitur modern Laravel 11/12) memungkinkan rotasi `APP_KEY` secara berkala tanpa langsung memutus seluruh sesi login pengguna atau gagal mendekripsi data lama. Tanpa `APP_KEY` yang valid, aplikasi akan langsung melempar `MissingAppKeyException` pada setiap request web.

#### Baris 108-127: Driver mode pemeliharaan (`maintenance`) dan penutup file
```php
    /*
    |--------------------------------------------------------------------------
    | Maintenance Mode Driver
    |--------------------------------------------------------------------------
    |
    | These configuration options determine the driver used to determine and
    | manage Laravel's "maintenance mode" status. The "cache" driver will
    | allow maintenance mode to be controlled across multiple machines.
    |
    | Supported drivers: "file", "cache"
    |
    */

    'maintenance' => [
        'driver' => env('APP_MAINTENANCE_DRIVER', 'file'),
        'store' => env('APP_MAINTENANCE_STORE', 'database'),
    ],

];
```
- Arti: Mengatur mekanisme penyimpanan status saat perintah `php artisan down` dijalankan, default-nya berbasis file (`storage/framework/down`), dengan opsi alternatif `cache` yang menunjuk ke store `database`.
- Fungsi: Sebelum memproses rute aplikasi, middleware `PreventRequestsDuringMaintenance` memeriksa penanda di driver ini untuk memutuskan apakah pengunjung ditampilkan halaman 503.
- Kegunaan: Memungkinkan administrator menutup sementara akses aplikasi saat migrasi skema besar atau pemeliharaan server.
- Manfaat & Dampak: Driver `file` sudah cukup ringan untuk deployment satu server (seperti VPS tunggal atau XAMPP lokal). Jika nanti aplikasi diskalakan ke beberapa server web sekaligus di balik load balancer, mengganti `APP_MAINTENANCE_DRIVER=cache` membuat semua node serempak masuk mode pemeliharaan tanpa perlu menjalankan `artisan down` di tiap mesin.

**Catatan Baris Kritis**
- Baris 42 (`debug`): Harus selalu `false` di server produksi agar stack trace dan isi variabel server tidak terekspos ke publik.
- Baris 55 (`url`): Memengaruhi URL callback Midtrans (`X-Override-Notification`), Google OAuth redirect, dan semua tautan dalam notifikasi WhatsApp/email. Salah isi di produksi akan memutus alur pembayaran dan login Google.
- Baris 68 (`timezone`): Kustomisasi `Asia/Jakarta` mengikat logika denda harian, jadwal cron, dan expiry transaksi; mengubahnya kembali ke `UTC` di tengah jalan akan membuat data timestamp lama dan baru tercampur dua zona waktu berbeda.
- Baris 98-106 (`cipher`, `key`, `previous_keys`): Kunci keamanan seluruh enkripsi dan cookie aplikasi; jangan pernah mengekspos `APP_KEY` ke repositori publik.

---

## `config/auth.php` (137 baris)

**Konteks File**
File ini mengatur bagaimana `asri-boarding-house` memverifikasi identitas admin maupun penyewa memakai guard `web` berbasis sesi dan model Eloquent `App\Models\User`, serta mekanisme reset kata sandi. Di luar pengaturan standar Laravel, proyek menambahkan blok kustom `excluded_intended_paths` (baris 127-134) yang dipakai oleh trait `App\Traits\HandlesReservationSession` (di controller login dan `SocialiteController`) agar redirect pasca login tidak pernah terjebak mengarah balik ke halaman otentikasi.

### Bedah Per Baris / Blok Kode

#### Baris 1-5: Pembuka file dan import model `User`
```php
<?php

use App\Models\User;

return [
```
- Arti: Mengimpor kelas `App\Models\User` sebelum mengembalikan array konfigurasi otentikasi.
- Fungsi: Memungkinkan referensi `User::class` ditulis secara singkat dan aman terhadap typo pada blok `providers`.
- Kegunaan: Menghubungkan sistem autentikasi Laravel ke model `User` milik proyek yang menyimpan kolom `role` (`admin` atau `penyewa`), `nama`, `email`, `no_hp`, dan `is_active`.
- Manfaat & Dampak: Pemakaian `User::class` jauh lebih aman dibanding menulis string mentah karena IDE dan analisis statis bisa mendeteksi langsung jika namespace model berubah.

#### Baris 7-21: Guard dan password broker bawaan (`defaults`)
```php
    'defaults' => [
        'guard' => env('AUTH_GUARD', 'web'),
        'passwords' => env('AUTH_PASSWORD_BROKER', 'users'),
    ],
```
- Arti: Menetapkan guard autentikasi utama bernama `web` dan broker reset password utama bernama `users`.
- Fungsi: Setiap kali kode memanggil `Auth::user()`, `auth()->check()`, atau `Password::sendResetLink()` tanpa menyebutkan nama guard/broker secara eksplisit, Laravel merujuk ke dua nilai ini.
- Kegunaan: Menggerakkan seluruh proteksi login di portal admin, portal penyewa, dan alur reservasi online.
- Manfaat & Dampak: Semua pengguna (admin maupun penyewa) dilayani lewat satu guard tunggal dengan pembedaan hak akses berbasis kolom `role` dan middleware role, sehingga alur sesi tetap konsisten tanpa duplikasi konfigurasi guard.

#### Baris 23-45: Definisi guard autentikasi (`guards`)
```php
    'guards' => [
        'web' => [
            'driver' => 'session',
            'provider' => 'users',
        ],
    ],
```
- Arti: Mendefinisikan guard `web` yang menyimpan status login memakai driver `session` dan mengambil data akun dari provider `users`.
- Fungsi: Laravel membaca ID pengguna dari penyimpanan sesi (dikontrol `config/session.php`), memuat record `User` melalui provider `users`, lalu menyimpannya sepanjang siklus hidup HTTP request.
- Kegunaan: Dipakai di semua login konvensional email-password maupun setelah callback Google OAuth di `SocialiteController::handleGoogleCallback()` saat memanggil `Auth::login($user, true)`.
- Manfaat & Dampak: Penggunaan driver `session` terintegrasi langsung dengan perlindungan CSRF dan regenerasi ID sesi (`session()->regenerate()`). Menghapus atau mengganti nama key `'web'` tanpa mengubah middleware `auth` akan memicu `InvalidArgumentException` pada setiap rute terproteksi.

#### Baris 47-74: Penyedia data pengguna (`providers`)
```php
    'providers' => [
        'users' => [
            'driver' => 'eloquent',
            'model' => env('AUTH_MODEL', User::class),
        ],

        // 'users' => [
        //     'driver' => 'database',
        //     'table' => 'users',
        // ],
    ],
```
- Arti: Mengonfigurasi provider `users` dengan driver `eloquent` yang menunjuk ke model `App\Models\User` (bisa dioverride via `AUTH_MODEL`), disertai contoh komentar driver `database` mentah yang dinonaktifkan.
- Fungsi: Saat autentikasi berjalan, Laravel memanggil Eloquent ORM pada model `User` untuk mencari akun berdasarkan email dan memverifikasi hash password.
- Kegunaan: Karena memakai driver `eloquent`, objek hasil `Auth::user()` adalah instance `App\Models\User` utuh yang langsung punya method relasi dan helper seperti `$user->isAdmin()` (dipakai di `AppServiceProvider` untuk membebaskan admin dari rate limit chat) dan `$user->penyewa` (dicek di `SocialiteController`).
- Manfaat & Dampak: Kalau diganti ke driver `database`, `$request->user()` hanya mengembalikan `GenericUser` polos sehingga pemanggilan `$user->isAdmin()` atau relasi Eloquent di seluruh aplikasi akan langsung error.

#### Baris 76-102: Pengaturan reset kata sandi (`passwords`)
```php
    'passwords' => [
        'users' => [
            'provider' => 'users',
            'table' => env('AUTH_PASSWORD_RESET_TOKEN_TABLE', 'password_reset_tokens'),
            'expire' => 60,
            'throttle' => 60,
        ],
    ],
```
- Arti: Mengatur fitur lupa kata sandi bagi provider `users`: token disimpan di tabel `password_reset_tokens`, masa berlaku token 60 menit, dan jeda tunggu antar permintaan reset ulang 60 detik.
- Fungsi: Saat pengguna meminta reset password, Laravel membuat token acak, menyimpan hash-nya ke tabel `password_reset_tokens`, menolak permintaan baru dalam 60 detik (`throttle`), dan menolak token yang usianya melewati 60 menit (`expire`).
- Kegunaan: Selain dipakai sistem broker bawaan Laravel, nilai `expire` dibaca langsung oleh `App\Notifications\BaseResetPasswordNotification` baris 71 (`config("auth.passwords.{$broker}.expire", 60)`) untuk mencetak informasi masa berlaku tautan di badan email reset password.
- Manfaat & Dampak: Masa berlaku 60 menit membatasi jendela risiko jika tautan reset bocor di kotak masuk, sedangkan `throttle` 60 detik menahan spam email dari form lupa password.

#### Baris 104-115: Durasi konfirmasi ulang kata sandi (`password_timeout`)
```php
    'password_timeout' => env('AUTH_PASSWORD_TIMEOUT', 10800),
```
- Arti: Menetapkan batas waktu 10.800 detik (3 jam) sejak pengguna terakhir mengonfirmasi kata sandi sebelum middleware `password.confirm` memintanya mengetik ulang password.
- Fungsi: Laravel mencatat timestamp konfirmasi di sesi pengguna dan membandingkannya dengan selisih waktu sekarang terhadap nilai detik ini.
- Kegunaan: Mendukung halaman-halaman sensitif yang memakai middleware konfirmasi password dari starter kit autentikasi Laravel.
- Manfaat & Dampak: Memberi keseimbangan antara kenyamanan (pengguna tidak diminta mengetik password berulang kali dalam rentang pendek) dan keamanan bila komputer ditinggal dalam keadaan terbuka berjam-jam.

#### Baris 117-137: Daftar path pengecualian `url.intended` (kustomisasi proyek) dan penutup file
```php
    /*
    |--------------------------------------------------------------------------
    | Excluded Intended Paths
    |--------------------------------------------------------------------------
    |
    | Path URL yang dikecualikan dari perekaman URL tujuan (url.intended)
    | saat pengguna mengakses alur otentikasi/reservasi.
    |
    */

    'excluded_intended_paths' => [
        '/login',
        '/register',
        '/forgot-password',
        '/reset-password',
        '/auth/',
        '/logout',
    ],

];
```
- Arti: Menambahkan array kustom berisi enam pola path URL yang dilarang direkam sebagai tujuan redirect (`url.intended`) ke dalam sesi, lalu menutup array konfigurasi `auth`.
- Fungsi: Trait `App\Traits\HandlesReservationSession::getExcludedIntendedPaths()` membaca daftar ini dan mengeceknya lewat `Str::contains($path, ...)` di dalam `shouldSaveIntendedUrl()` sebelum menyimpan `url()->previous()` ke `session(['url.intended' => ...])`.
- Kegunaan: Ketika calon penyewa melihat halaman detail kamar lalu klik pesan/login (termasuk lewat Google OAuth di `SocialiteController::redirectToGoogle()`), aplikasi ingin mengembalikannya ke halaman kamar tadi setelah login selesai. Daftar hitam ini menyaring agar halaman seperti `/login`, `/register`, `/auth/google`, atau `/logout` tidak pernah terekam sebagai tujuan akhir.
- Manfaat & Dampak: Mencegah bug redirect loop yang menjengkelkan (misal pengguna sudah sukses login tetapi malah dilempar lagi ke `/logout` atau `/login`). Kalau daftar ini dikosongkan atau salah satu path otentikasi baru lupa dimasukkan, pengguna yang bolak-balik antar tab login dan Google OAuth bisa mengalami siklus redirect tak berujung.

**Catatan Baris Kritis**
- Baris 65-68 (`providers.users`): Mengubah driver ke `database` atau mengganti model akan merusak pengecekan role (`isAdmin()`), relasi penyewa, dan logika login Google OAuth.
- Baris 99-100 (`expire` dan `throttle`): Mengubah `expire` jadi terlalu lama memperlebar risiko pembajakan akun via email, sedangkan menurunkan `throttle` ke `0` membuka celah bom email (mail flooding) lewat fitur lupa password.
- Baris 127-134 (`excluded_intended_paths`): Harus selalu mencakup seluruh prefix rute otentikasi termasuk `/auth/` (Google OAuth) dan `/logout`; bila terhapus, fitur `HandlesReservationSession` bisa menjebak pengguna ke rute keluar/login segera setelah berhasil masuk.

---

## `config/database.php` (184 baris)

**Konteks File**
File ini mendefinisikan semua koneksi basis data relasional (SQLite, MySQL, MariaDB, PostgreSQL, SQL Server), tabel riwayat migrasi, serta koneksi Redis untuk `asri-boarding-house`. Di produksi/lokal XAMPP proyek lazim diarahkan ke MySQL/MariaDB lewat `.env`, sedangkan saat menjalankan suite test PHPUnit (`phpunit.xml`), `DB_CONNECTION` otomatis diganti ke `sqlite` dengan database `:memory:` agar puluhan pengujian berjalan cepat tanpa menyentuh database lokal. File ini masih mempertahankan struktur standar Laravel 12 lengkap dengan kompatibilitas konstanta SSL PDO untuk PHP 8.5+.

### Bedah Per Baris / Blok Kode

#### Baris 1-6: Pembuka file dan import helper
```php
<?php

use Illuminate\Support\Str;
use Pdo\Mysql;

return [
```
- Arti: Mengimpor `Illuminate\Support\Str` (untuk membuat slug prefix Redis) dan kelas `Pdo\Mysql` (standar baru ekstensi PDO MySQL mulai PHP 8.5), lalu memulai array konfigurasi `database`.
- Fungsi: Memastikan referensi kelas `Str` dan `Mysql` dikenali tanpa perlu menulis namespace lengkap di dalam array.
- Kegunaan: `Str::slug()` dipakai di baris 152, sedangkan `Mysql::ATTR_SSL_CA` disiapkan di baris 63 dan 83 untuk kompatibilitas lintas versi PHP.
- Manfaat & Dampak: PHP tidak melakukan autoload terhadap `Pdo\Mysql` sampai ekspresi kondisional `PHP_VERSION_ID >= 80500` bernilai true, jadi kode tetap berjalan lancar di PHP 8.2/8.3/8.4 sambil siap naik ke PHP 8.5 tanpa deprecation warning.

#### Baris 8-20: Nama koneksi database default (`default`)
```php
    'default' => env('DB_CONNECTION', 'sqlite'),
```
- Arti: Menentukan koneksi mana di dalam array `connections` yang otomatis dipakai oleh Query Builder, Eloquent, migrasi, dan transaksi `DB::transaction()`.
- Fungsi: Membaca `DB_CONNECTION` dari `.env`, atau jatuh ke `'sqlite'` bila variabel tidak disetel.
- Kegunaan: Di lingkungan XAMPP/produksi biasanya diisi `mysql`, sedangkan di `phpunit.xml` secara eksplisit di-set `sqlite`.
- Manfaat & Dampak: Perubahan satu variabel di `.env` memindahkan seluruh aplikasi ke mesin database berbeda tanpa menyentuh model maupun controller.

#### Baris 22-45: Koneksi `sqlite`
```php
    'connections' => [

        'sqlite' => [
            'driver' => 'sqlite',
            'url' => env('DB_URL'),
            'database' => env('DB_DATABASE', database_path('database.sqlite')),
            'prefix' => '',
            'foreign_key_constraints' => env('DB_FOREIGN_KEYS', true),
            'busy_timeout' => null,
            'journal_mode' => null,
            'synchronous' => null,
            'transaction_mode' => 'DEFERRED',
        ],
```
- Arti: Mengonfigurasi driver SQLite berbasis berkas lokal (`database/database.sqlite` atau `:memory:`), dengan penegakan foreign key menyala (`true`) dan mode transaksi bawaan `DEFERRED`.
- Fungsi: SQLite membaca seluruh data dari satu file atau memori RAM. Opsi `foreign_key_constraints => true` memerintahkan Laravel mengirim `PRAGMA foreign_keys = ON` tiap kali koneksi terbuka, karena secara bawaan SQLite menonaktifkan cek relasi foreign key.
- Kegunaan: Menjadi tulang punggung seluruh test suite PHPUnit proyek (`DB_DATABASE=:memory:` di `phpunit.xml`).
- Manfaat & Dampak: Menyalakan `foreign_key_constraints` saat testing membuat pelanggaran relasi (misal menghapus kamar yang masih terhubung ke penyewa/reservasi) langsung ketahuan di unit/feature test persis seperti perilaku MySQL di produksi.

#### Baris 47-85: Koneksi `mysql` dan `mariadb`
```php
        'mysql' => [
            'driver' => 'mysql',
            'url' => env('DB_URL'),
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '3306'),
            'database' => env('DB_DATABASE', 'laravel'),
            'username' => env('DB_USERNAME', 'root'),
            'password' => env('DB_PASSWORD', ''),
            'unix_socket' => env('DB_SOCKET', ''),
            'charset' => env('DB_CHARSET', 'utf8mb4'),
            'collation' => env('DB_COLLATION', 'utf8mb4_unicode_ci'),
            'prefix' => '',
            'prefix_indexes' => true,
            'strict' => true,
            'engine' => null,
            'options' => extension_loaded('pdo_mysql') ? array_filter([
                (PHP_VERSION_ID >= 80500 ? Mysql::ATTR_SSL_CA : PDO::MYSQL_ATTR_SSL_CA) => env('MYSQL_ATTR_SSL_CA'),
            ]) : [],
        ],

        'mariadb' => [
            'driver' => 'mariadb',
            'url' => env('DB_URL'),
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '3306'),
            'database' => env('DB_DATABASE', 'laravel'),
            'username' => env('DB_USERNAME', 'root'),
            'password' => env('DB_PASSWORD', ''),
            'unix_socket' => env('DB_SOCKET', ''),
            'charset' => env('DB_CHARSET', 'utf8mb4'),
            'collation' => env('DB_COLLATION', 'utf8mb4_unicode_ci'),
            'prefix' => '',
            'prefix_indexes' => true,
            'strict' => true,
            'engine' => null,
            'options' => extension_loaded('pdo_mysql') ? array_filter([
                (PHP_VERSION_ID >= 80500 ? Mysql::ATTR_SSL_CA : PDO::MYSQL_ATTR_SSL_CA) => env('MYSQL_ATTR_SSL_CA'),
            ]) : [],
        ],
```
- Arti: Mendefinisikan dua koneksi hampir identik untuk MySQL dan MariaDB (berbeda di nama `driver`) dengan host default `127.0.0.1:3306`, encoding penuh `utf8mb4`, mode SQL ketat (`strict => true`), serta dukungan sertifikat SSL CA opsional via PDO.
- Fungsi: Laravel membuka koneksi PDO menggunakan kredensial dari `.env`, mengaktifkan mode `STRICT_TRANS_TABLES` dan aturan ketat lainnya, serta hanya meneruskan opsi `ATTR_SSL_CA` apabila ekstensi `pdo_mysql` terpasang dan `MYSQL_ATTR_SSL_CA` tidak kosong (disaring `array_filter`).
- Kegunaan: Menjadi konfigurasi utama proyek di XAMPP Windows maupun server produksi Linux untuk menyimpan tabel `users`, `kamar`, `penyewa`, `reservasi`, `tagihan`, `pembayaran`, `settings`, `sessions`, `jobs`, dan `cache`. Encoding `utf8mb4` sangat dibutuhkan di proyek ini karena `config/settings.php` dan pesan notifikasi memakai emoji seperti `'🏡'` dan `'✨'`.
- Manfaat & Dampak: Mode `strict => true` langsung menggagalkan insert data tidak valid (seperti tanggal `'0000-00-00'` atau string terlalu panjang) ketimbang memotong data diam-diam. Selain itu, dukungan transaksi InnoDB pada MySQL/MariaDB memungkinkan `lockForUpdate()` berjalan benar di `SocialiteController` dan `ReservasiController` untuk mencegah double-booking.

#### Baris 87-117: Koneksi `pgsql` dan `sqlsrv`
```php
        'pgsql' => [
            'driver' => 'pgsql',
            'url' => env('DB_URL'),
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '5432'),
            'database' => env('DB_DATABASE', 'laravel'),
            'username' => env('DB_USERNAME', 'root'),
            'password' => env('DB_PASSWORD', ''),
            'charset' => env('DB_CHARSET', 'utf8'),
            'prefix' => '',
            'prefix_indexes' => true,
            'search_path' => 'public',
            'sslmode' => env('DB_SSLMODE', 'prefer'),
        ],

        'sqlsrv' => [
            'driver' => 'sqlsrv',
            'url' => env('DB_URL'),
            'host' => env('DB_HOST', 'localhost'),
            'port' => env('DB_PORT', '1433'),
            'database' => env('DB_DATABASE', 'laravel'),
            'username' => env('DB_USERNAME', 'root'),
            'password' => env('DB_PASSWORD', ''),
            'charset' => env('DB_CHARSET', 'utf8'),
            'prefix' => '',
            'prefix_indexes' => true,
            // 'encrypt' => env('DB_ENCRYPT', 'yes'),
            // 'trust_server_certificate' => env('DB_TRUST_SERVER_CERTIFICATE', 'false'),
        ],

    ],
```
- Arti: Template koneksi bawaan Laravel untuk PostgreSQL (port 5432, schema `public`, `sslmode => prefer`) dan Microsoft SQL Server (port 1433), lalu menutup array `connections`.
- Fungsi: Tidak diaktifkan selama `DB_CONNECTION` bukan `pgsql` atau `sqlsrv`, jadi tidak menambah beban koneksi apa pun saat runtime.
- Kegunaan: Tetap disimpan sebagai opsi siap pakai bila suatu hari infrastruktur hosting beralih ke managed PostgreSQL (misalnya Supabase, Neon, atau RDS).
- Manfaat & Dampak: Tidak ada dampak pada operasional MySQL/SQLite saat ini, namun bila proyek benar-benar bermigrasi ke PostgreSQL nanti, query mentah yang memakai sintaks khusus MySQL atau kode error `'1062 Duplicate entry'` (seperti di `SocialiteController.php`) tetap perlu disesuaikan.

#### Baris 119-133: Repositori tabel migrasi (`migrations`)
```php
    'migrations' => [
        'table' => 'migrations',
        'update_date_on_publish' => true,
    ],
```
- Arti: Menentukan nama tabel pencatat riwayat migrasi (`migrations`) serta mengaktifkan pembaruan timestamp nama file saat memublikasikan migrasi dari paket vendor.
- Fungsi: Setiap kali `php artisan migrate` berjalan, Laravel mengecek tabel `migrations` agar file migrasi yang sudah dieksekusi tidak dijalankan ulang.
- Kegunaan: Menjaga konsistensi seluruh tabel database `asri-boarding-house` saat deploy pembaruan maupun saat `RefreshDatabase` berjalan di test.
- Manfaat & Dampak: Mengubah nama tabel ini di lingkungan yang sudah jalan akan membuat Laravel mengira database masih kosong dan mencoba membuat ulang semua tabel dari awal hingga error.

#### Baris 135-184: Konfigurasi Redis (`redis`) dan penutup file
```php
    'redis' => [

        'client' => env('REDIS_CLIENT', 'phpredis'),

        'options' => [
            'cluster' => env('REDIS_CLUSTER', 'redis'),
            'prefix' => env('REDIS_PREFIX', Str::slug((string) env('APP_NAME', 'laravel')).'-database-'),
            'persistent' => env('REDIS_PERSISTENT', false),
        ],

        'default' => [
            'url' => env('REDIS_URL'),
            'host' => env('REDIS_HOST', '127.0.0.1'),
            'username' => env('REDIS_USERNAME'),
            'password' => env('REDIS_PASSWORD'),
            'port' => env('REDIS_PORT', '6379'),
            'database' => env('REDIS_DB', '0'),
            'max_retries' => env('REDIS_MAX_RETRIES', 3),
            'backoff_algorithm' => env('REDIS_BACKOFF_ALGORITHM', 'decorrelated_jitter'),
            'backoff_base' => env('REDIS_BACKOFF_BASE', 100),
            'backoff_cap' => env('REDIS_BACKOFF_CAP', 1000),
        ],

        'cache' => [
            'url' => env('REDIS_URL'),
            'host' => env('REDIS_HOST', '127.0.0.1'),
            'username' => env('REDIS_USERNAME'),
            'password' => env('REDIS_PASSWORD'),
            'port' => env('REDIS_PORT', '6379'),
            'database' => env('REDIS_CACHE_DB', '1'),
            'max_retries' => env('REDIS_MAX_RETRIES', 3),
            'backoff_algorithm' => env('REDIS_BACKOFF_ALGORITHM', 'decorrelated_jitter'),
            'backoff_base' => env('REDIS_BACKOFF_BASE', 100),
            'backoff_cap' => env('REDIS_BACKOFF_CAP', 1000),
        ],

    ],

];
```
- Arti: Mengonfigurasi klien Redis (`phpredis` default), prefix key berbasis slug `APP_NAME`, serta dua database Redis terpisah: `default` (DB 0) untuk antrean/umum dan `cache` (DB 1) khusus cache, masing-masing dibekali retry maksimal 3 kali memakai algoritma `decorrelated_jitter` (jeda dasar 100 ms sampai plafon 1000 ms).
- Fungsi: Menyiapkan konfigurasi koneksi ke server Redis jika nanti driver cache, session, atau queue dialihkan dari `database` ke `redis`. Pemisahan DB 0 dan DB 1 mencegah perintah `Cache::flush()` menghapus data antrean atau lock yang ada di DB 0.
- Kegunaan: Saat ini `asri-boarding-house` memakai driver `database` secara default untuk cache, session, dan queue; blok Redis ini menjadi jalur upgrade performa siap pakai ketika trafik chat tamu dan notifikasi meningkat.
- Manfaat & Dampak: Prefix otomatis berbasis `APP_NAME` menghindari tabrakan key jika satu server Redis dipakai bersama proyek lain. Algoritma `decorrelated_jitter` mencegah gelombang retry serentak (*thundering herd*) saat server Redis mengalami gangguan sesaat.

**Catatan Baris Kritis**
- Baris 53-54 dan 73-74 (`username => 'root'`, `password => ''`): Fallback default MySQL/MariaDB tanpa kata sandi hanya cocok untuk XAMPP lokal; di server produksi wajib diisi user khusus berhak terbatas dan password kuat melalui `.env`.
- Baris 56-57 (`utf8mb4` dan `utf8mb4_unicode_ci`): Wajib dipertahankan agar karakter emoji di pengaturan landing page dan pesan notifikasi WhatsApp tidak gagal tersimpan atau berubah jadi tanda tanya.
- Baris 60 dan 80 (`strict => true`): Menjaga integritas data keuangan (tagihan, pembayaran, pengeluaran) agar MySQL menolak angka/tanggal cacat ketimbang menyimpannya secara diam-diam.

---

## `config/session.php` (217 baris)

**Konteks File**
File ini mengatur penyimpanan dan perilaku cookie sesi HTTP di `asri-boarding-house`, mulai dari status login admin/penyewa, token CSRF, sampai data sementara reservasi (`reservasi_tipe_sewa`, `reservasi_durasi`, `socialite_login_from`, dan `url.intended` yang dikelola `HandlesReservationSession`). Proyek memakai driver bawaan `database` (tabel `sessions`) dengan pembersihan rutin terjadwal setiap pukul 01:30 WIB melalui perintah kustom `App\Console\Commands\DatabaseSessionCleanup` (`session:cleanup`), sementara saat testing PHPUnit (`phpunit.xml`) driver diganti ke `array`.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Pembuka file, import `Str`, dan driver sesi default
```php
<?php

use Illuminate\Support\Str;

return [

    /*
    |--------------------------------------------------------------------------
    | Default Session Driver
    |--------------------------------------------------------------------------
    |
    | This option determines the default session driver that is utilized for
    | incoming requests. Laravel supports a variety of storage options to
    | persist session data. Database storage is a great default choice.
    |
    | Supported: "file", "cookie", "database", "memcached",
    |            "redis", "dynamodb", "array"
    |
    */

    'driver' => env('SESSION_DRIVER', 'database'),
```
- Arti: Mengimpor `Illuminate\Support\Str` untuk menamai cookie nanti, lalu menentukan driver penyimpanan sesi default ke `database`.
- Fungsi: Laravel menyimpan seluruh payload sesi pengguna ke tabel database (termasuk `user_id`, `ip_address`, `user_agent`, dan `last_activity`) alih-alih file datar di disk.
- Kegunaan: Selain menopang guard `web` di `config/auth.php`, driver ini dicek langsung oleh `DatabaseSessionCleanup::handle()` (baris 31) sebelum menjalankan penghapusan baris sesi kedaluwarsa.
- Manfaat & Dampak: Menyimpan sesi di tabel database mempermudah audit sesi aktif per pengguna dan langsung siap dipakai jika server web ditambah lebih dari satu node. Bila `SESSION_DRIVER=database` aktif tetapi migrasi tabel `sessions` belum dijalankan, halaman pertama yang dibuka akan langsung gagal dengan `QueryException`.

#### Baris 23-37: Masa berlaku sesi (`lifetime`) dan kedaluwarsa saat browser ditutup
```php
    'lifetime' => (int) env('SESSION_LIFETIME', 120),

    'expire_on_close' => env('SESSION_EXPIRE_ON_CLOSE', false),
```
- Arti: Mengatur sesi agar tetap aktif selama 120 menit (2 jam) tanpa aktivitas (`lifetime`), serta membiarkan sesi tetap bertahan saat jendela browser ditutup (`expire_on_close => false`).
- Fungsi: Laravel meneruskan `lifetime` ke atribut `Max-Age` cookie sesi dan ke kalkulasi batas idle server. `expire_on_close` bernilai `false` memberi cookie tanggal kedaluwarsa eksplisit, sedangkan `true` mengubahnya menjadi session cookie sementara.
- Kegunaan: `DatabaseSessionCleanup` baris 34 mengonversi `config('session.lifetime') * 60` ke satuan detik untuk menghapus record `sessions` yang kolom `last_activity`-nya sudah melewati batas idle.
- Manfaat & Dampak: Durasi 120 menit cukup lapang bagi calon penyewa yang sedang memilih kamar, mendaftar lewat Google, lalu menyelesaikan pembayaran DP di Midtrans tanpa mendadak kehilangan state sesi. Mengubah `lifetime` terlalu kecil (misalnya 5 menit) akan sering memicu error 419 (CSRF token expired) ketika admin mengisi form pengaturan atau data kamar yang panjang.

#### Baris 39-63: Enkripsi payload sesi dan lokasi fallback driver `file`
```php
    'encrypt' => env('SESSION_ENCRYPT', false),

    /*
    |--------------------------------------------------------------------------
    | Session File Location
    |--------------------------------------------------------------------------
    |
    | When utilizing the "file" session driver, the session files are placed
    | on disk. The default storage location is defined here; however, you
    | are free to provide another location where they should be stored.
    |
    */

    'files' => storage_path('framework/sessions'),
```
- Arti: Menentukan apakah isi data sesi di dalam penyimpanan backend ikut dienkripsi (`encrypt => false`), sekaligus menetapkan folder penyimpanan `storage/framework/sessions` apabila driver dialihkan ke `file`.
- Fungsi: Saat `encrypt` bernilai `false`, payload di kolom `payload` tabel `sessions` hanya diserialisasi dan di-encode base64; bila diaktifkan (`true`), Laravel mengenkripsinya memakai `APP_KEY` sebelum disimpan. Key `files` hanya terpakai kalau `SESSION_DRIVER=file`.
- Kegunaan: Menyediakan opsi pengerasan privasi data sesi dan jalur cadangan penyimpanan lokal bila sewaktu-waktu database ingin dikurangi bebannya.
- Manfaat & Dampak: Menyalakan `SESSION_ENCRYPT=true` di produksi melindungi isi sesi bila suatu saat salinan dump database bocor, dengan biaya CPU enkripsi yang kecil. Jika driver `file` dipakai, folder `storage/framework/sessions` wajib bisa ditulisi oleh user web server.

#### Baris 65-89: Koneksi dan nama tabel database sesi
```php
    'connection' => env('SESSION_CONNECTION'),

    /*
    |--------------------------------------------------------------------------
    | Session Database Table
    |--------------------------------------------------------------------------
    |
    | When using the "database" session driver, you may specify a table to
    | be used to store sessions. Of course, a sensible default is defined
    | for you; however, you're welcome to change this to another table.
    |
    */

    'table' => env('SESSION_TABLE', 'sessions'),
```
- Arti: Menunjuk koneksi database khusus sesi (jika `null`, otomatis memakai koneksi default di `config/database.php`) dan menetapkan nama tabel `sessions`.
- Fungsi: `DatabaseSessionHandler` membaca kedua nilai ini untuk melakukan operasi `SELECT`, `INSERT/UPDATE`, dan `DELETE` sesi pada setiap request web.
- Kegunaan: `DatabaseSessionCleanup` baris 35 memakai `DB::table(config('session.table', 'sessions'))` sehingga skrip pembersihan terjadwal otomatis mengikuti nama tabel apabila suatu saat diganti lewat `SESSION_TABLE`.
- Manfaat & Dampak: Memungkinkan pemisahan tabel sesi ke server database khusus jika trafik membesar tanpa mengubah kode aplikasi.

#### Baris 91-117: Cache store sesi dan probabilitas pembersihan otomatis (`lottery`)
```php
    'store' => env('SESSION_STORE'),

    /*
    |--------------------------------------------------------------------------
    | Session Sweeping Lottery
    |--------------------------------------------------------------------------
    |
    | Some session drivers must manually sweep their storage location to get
    | rid of old sessions from storage. Here are the chances that it will
    | happen on a given request. By default, the odds are 2 out of 100.
    |
    */

    'lottery' => [2, 100],
```
- Arti: Menentukan nama cache store untuk driver sesi berbasis cache (`redis`, `memcached`, `dynamodb`) dan mengatur peluang pembersihan sesi kedaluwarsa sebesar 2 banding 100 (2%) di setiap request masuk.
- Fungsi: Dengan `lottery => [2, 100]`, kira-kira 1 dari 50 request akan memicu garbage collector untuk menghapus record sesi lama dari database atau direktori file.
- Kegunaan: Bekerja berdampingan dengan jadwal cron `session:cleanup` di `routes/console.php` (tiap pukul 01:30 WIB) agar tabel `sessions` tidak membengkak oleh sesi pengunjung pasif maupun bot.
- Manfaat & Dampak: Menjaga probabilitas tetap rendah (2%) mencegah query `DELETE` tambahan membebani tiap halaman yang dibuka pengguna, sementara cron harian memastikan pembersihan tetap jalan pasti meski trafik sedang sepi.

#### Baris 119-159: Nama, path, dan domain cookie sesi
```php
    'cookie' => env(
        'SESSION_COOKIE',
        Str::slug((string) env('APP_NAME', 'laravel')).'-session'
    ),

    /*
    |--------------------------------------------------------------------------
    | Session Cookie Path
    |--------------------------------------------------------------------------
    |
    | The session cookie path determines the path for which the cookie will
    | be regarded as available. Typically, this will be the root path of
    | your application, but you're free to change this when necessary.
    |
    */

    'path' => env('SESSION_PATH', '/'),

    /*
    |--------------------------------------------------------------------------
    | Session Cookie Domain
    |--------------------------------------------------------------------------
    |
    | This value determines the domain and subdomains the session cookie is
    | available to. By default, the cookie will be available to the root
    | domain without subdomains. Typically, this shouldn't be changed.
    |
    */

    'domain' => env('SESSION_DOMAIN'),
```
- Arti: Membentuk nama cookie sesi otomatis dari slug `APP_NAME` ditambah akhiran `-session` (misal `asri-boarding-house-session`), membatasi ruang lingkup path ke root `'/'`, dan membiarkan `domain` kosong (`null`) agar cookie hanya berlaku untuk host persis tempat aplikasi dibuka.
- Fungsi: Nilai-nilai ini ditulis langsung ke header HTTP `Set-Cookie` pada respons ke browser.
- Kegunaan: Mencegah bentrok cookie apabila beberapa aplikasi Laravel berjalan pada domain lokal yang sama (misal di XAMPP `localhost`) selama `APP_NAME` masing-masing berbeda.
- Manfaat & Dampak: Membiarkan `SESSION_DOMAIN` bernilai `null` adalah pilihan paling aman karena subdomain lain tidak bisa membaca cookie sesi aplikasi utama. Salah mengisi `SESSION_DOMAIN` (misal masih menunjuk domain lama atau `localhost` saat pindah ke domain asli) akan membuat browser menolak menyimpan cookie sehingga pengguna selalu gagal login atau kena error 419.

#### Baris 161-185: Atribut keamanan cookie `secure` dan `http_only`
```php
    'secure' => env('SESSION_SECURE_COOKIE'),

    /*
    |--------------------------------------------------------------------------
    | HTTP Access Only
    |--------------------------------------------------------------------------
    |
    | Setting this value to true will prevent JavaScript from accessing the
    | value of the cookie and the cookie will only be accessible through
    | the HTTP protocol. It's unlikely you should disable this option.
    |
    */

    'http_only' => env('SESSION_HTTP_ONLY', true),
```
- Arti: Mengatur apakah cookie hanya boleh dikirim lewat koneksi HTTPS (`secure`, default `null` mengikuti skema request) dan mengunci cookie agar tidak dapat dibaca oleh `document.cookie` di JavaScript (`http_only => true`).
- Fungsi: Laravel menyertakan flag `Secure` dan `HttpOnly` pada header `Set-Cookie`.
- Kegunaan: Melindungi ID sesi admin dan penyewa dari pencurian lewat celah XSS (berkat `http_only`) dan dari penyadapan jaringan tidak terenkripsi saat produksi sudah HTTPS (bila `SESSION_SECURE_COOKIE=true`).
- Manfaat & Dampak: Jangan sekali-kali mengubah `http_only` menjadi `false` karena skrip pihak ketiga atau bug XSS bisa langsung mencuri sesi admin. Di server produksi ber-HTTPS, aktifkan `SESSION_SECURE_COOKIE=true` di `.env`, namun hindari mengaktifkannya di XAMPP lokal non-HTTPS karena browser tidak akan mengirim balik cookie sesi.

#### Baris 187-217: Kebijakan `same_site`, cookie `partitioned`, dan penutup file
```php
    'same_site' => env('SESSION_SAME_SITE', 'lax'),

    /*
    |--------------------------------------------------------------------------
    | Partitioned Cookies
    |--------------------------------------------------------------------------
    |
    | Setting this value to true will tie the cookie to the top-level site for
    | a cross-site context. Partitioned cookies are accepted by the browser
    | when flagged "secure" and the Same-Site attribute is set to "none".
    |
    */

    'partitioned' => env('SESSION_PARTITIONED_COOKIE', false),

];
```
- Arti: Menetapkan atribut `SameSite=Lax` sebagai perlindungan dasar CSRF lintas situs dan mematikan fitur CHIPS `Partitioned` cookie (`false`), lalu menutup array konfigurasi `session`.
- Fungsi: Dengan `same_site => 'lax'`, browser menahan pengiriman cookie sesi pada request POST lintas situs, tetapi tetap mengirimkannya pada navigasi GET tingkat atas (seperti klik link eksternal atau redirect dari penyedia login luar).
- Kegunaan: Sangat sesuai dengan alur `SocialiteController` pada `asri-boarding-house` yang menyimpan `socialite_login_from` dan `url.intended` di sesi sebelum mengarahkan pengguna ke halaman login Google lalu kembali lewat redirect GET ke `/auth/google/callback`.
- Manfaat & Dampak: Kalau `same_site` diubah jadi `'strict'`, cookie sesi tidak akan terbawa saat browser kembali dari Google OAuth sehingga `session('socialite_login_from')` dan `url.intended` ikut hilang (pengguna kehilangan konteks portal asal dan tujuan reservasi). Sebaliknya, menggantinya ke `'none'` tanpa alasan kuat melemahkan proteksi CSRF dan mewajibkan `secure => true`.

**Catatan Baris Kritis**
- Baris 21 (`driver`): Harus tetap serasi dengan tabel `sessions` di database dan perintah `session:cleanup`.
- Baris 172 (`secure`): Pada server produksi HTTPS wajib disetel `SESSION_SECURE_COOKIE=true` di `.env` agar cookie tidak pernah terkirim lewat HTTP biasa.
- Baris 185 (`http_only`): Wajib tetap `true` untuk mencegah pencurian sesi melalui JavaScript.
- Baris 202 (`same_site`): Nilai `'lax'` diperlukan agar redirect balik dari Google OAuth tetap membawa state sesi (`socialite_login_from` dan `url.intended`) sambil tetap memblokir CSRF berbasis POST lintas situs.

---

## `config/queue.php` (164 baris)

**Konteks File**
File ini menjadi salah satu konfigurasi inti Laravel yang paling banyak dikustomisasi di `asri-boarding-house`. Selain menetapkan driver antrean `database` agar pengiriman email dan WhatsApp tidak memblokir respons web, proyek mengaktifkan `'after_commit' => env('QUEUE_AFTER_COMMIT', true)` di semua driver antrean asinkron serta menambahkan dua blok konfigurasi buatan sendiri: `queue.jobs` (dibaca oleh trait `App\Jobs\Traits\QueueConfiguration`) untuk standarisasi retry/timeout/backoff, dan `queue.stagger` (dibaca oleh trait `App\Listeners\Traits\StaggersJobs`) untuk memberi jeda bertahap saat event listener mengirim banyak job beruntun. Saat testing di `phpunit.xml`, `QUEUE_CONNECTION` disetel ke `sync`.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Pembuka file dan koneksi antrean bawaan (`default`)
```php
<?php

return [

    /*
    |--------------------------------------------------------------------------
    | Default Queue Connection Name
    |--------------------------------------------------------------------------
    |
    | Laravel's queue supports a variety of backends via a single, unified
    | API, giving you convenient access to each backend using identical
    | syntax for each. The default queue connection is defined below.
    |
    */

    'default' => env('QUEUE_CONNECTION', 'database'),
```
- Arti: Membuka array konfigurasi `queue` dan menunjuk koneksi `'database'` sebagai antrean bawaan setiap kali ada job atau queued listener yang di-dispatch.
- Fungsi: Job tidak langsung dieksekusi di dalam siklus request HTTP, melainkan ditulis dulu ke tabel `jobs` lalu diambil secara asinkron oleh proses `php artisan queue:work`.
- Kegunaan: Memisahkan kerja pengiriman notifikasi WhatsApp Fonnte dan email SMTP dari waktu muat halaman reservasi, verifikasi pembayaran, dan pembuatan tagihan bulanan.
- Manfaat & Dampak: Penyewa dan admin mendapat respons halaman jauh lebih cepat walau server Fonnte atau SMTP sedang lambat. Konsekuensinya, di server produksi maupun lokal yang memakai `QUEUE_CONNECTION=database`, worker `php artisan queue:work` harus terus hidup (biasanya lewat Supervisor); kalau mati, notifikasi akan menumpuk di tabel `jobs` tanpa pernah terkirim.

#### Baris 18-45: Koneksi `sync` dan `database` (kustomisasi `after_commit => true`)
```php
    'connections' => [

        'sync' => [
            'driver' => 'sync',
        ],

        'database' => [
            'driver' => 'database',
            'connection' => env('DB_QUEUE_CONNECTION'),
            'table' => env('DB_QUEUE_TABLE', 'jobs'),
            'queue' => env('DB_QUEUE', 'default'),
            'retry_after' => (int) env('DB_QUEUE_RETRY_AFTER', 90),
            'after_commit' => env('QUEUE_AFTER_COMMIT', true),
        ],
```
- Arti: Mendefinisikan koneksi `sync` (eksekusi langsung tanpa antrean, dipakai saat PHPUnit) dan koneksi `database` (tabel `jobs`, antrean `default`, batas lock pemrosesan `retry_after` 90 detik, serta kustomisasi `after_commit` default `true`).
- Fungsi: Opsi `retry_after => 90` berarti jika sebuah worker mengambil job dan tidak melapor selesai dalam 90 detik, job dilepas lagi agar worker lain bisa mencoba ulang. Kustomisasi `after_commit => true` (bawaan asli Laravel adalah `false`) memerintahkan Laravel menahan penulisan job ke tabel `jobs` sampai `DB::transaction()` yang membungkusnya benar-benar sukses di-commit.
- Kegunaan: Sangat vital di `asri-boarding-house` karena banyak operasi pembayaran, pendaftaran penyewa, dan reservasi berjalan di dalam `DB::transaction()`, sementara semua job memakai trait `QueueConfiguration` dengan `$deleteWhenMissingModels = true`.
- Manfaat & Dampak: Tanpa `after_commit => true`, worker yang sigap bisa saja menarik job sebelum transaksi selesai commit, gagal menemukan model `Reservasi` atau `Pembayaran` di database, lalu langsung menghapus job notifikasi tersebut diam-diam karena `$deleteWhenMissingModels = true`. Jika transaksi justru di-rollback karena galat, `after_commit => true` juga mencegah notifikasi palsu terkirim ke penyewa. Perhatikan juga bahwa `retry_after` (90 detik) harus selalu lebih besar dari `jobs.timeout` (60 detik) supaya satu job tidak diproses ganda oleh dua worker sekaligus.

#### Baris 47-74: Koneksi `beanstalkd`, `sqs`, dan `redis` (kustomisasi `after_commit => true`)
```php
        'beanstalkd' => [
            'driver' => 'beanstalkd',
            'host' => env('BEANSTALKD_QUEUE_HOST', 'localhost'),
            'queue' => env('BEANSTALKD_QUEUE', 'default'),
            'retry_after' => (int) env('BEANSTALKD_QUEUE_RETRY_AFTER', 90),
            'block_for' => 0,
            'after_commit' => env('QUEUE_AFTER_COMMIT', true),
        ],

        'sqs' => [
            'driver' => 'sqs',
            'key' => env('AWS_ACCESS_KEY_ID'),
            'secret' => env('AWS_SECRET_ACCESS_KEY'),
            'prefix' => env('SQS_PREFIX', 'https://sqs.us-east-1.amazonaws.com/your-account-id'),
            'queue' => env('SQS_QUEUE', 'default'),
            'suffix' => env('SQS_SUFFIX'),
            'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
            'after_commit' => env('QUEUE_AFTER_COMMIT', true),
        ],

        'redis' => [
            'driver' => 'redis',
            'connection' => env('REDIS_QUEUE_CONNECTION', 'default'),
            'queue' => env('REDIS_QUEUE', 'default'),
            'retry_after' => (int) env('REDIS_QUEUE_RETRY_AFTER', 90),
            'block_for' => null,
            'after_commit' => env('QUEUE_AFTER_COMMIT', true),
        ],
```
- Arti: Tiga driver antrean eksternal standar Laravel (`beanstalkd`, Amazon `sqs`, dan `redis`), yang semuanya telah diseragamkan proyek dengan `'after_commit' => env('QUEUE_AFTER_COMMIT', true)`.
- Fungsi: Menyediakan konfigurasi siap pakai bila di kemudian hari beban notifikasi dan antrean dipindahkan dari tabel MySQL ke broker memori seperti Redis (koneksi `default` DB 0 di `config/database.php`) atau cloud queue SQS.
- Kegunaan: Memberi jaminan bahwa perilaku transaksi-aman (`after_commit`) tetap identik saat infrastruktur antrean diganti lewat satu baris `QUEUE_CONNECTION` di `.env`.
- Manfaat & Dampak: Developer tidak akan terkena bug race condition tersembunyi saat naik kelas dari `database` queue ke `redis` queue di server produksi.

#### Baris 76-92: Koneksi `deferred`, `background`, dan `failover`
```php
        'deferred' => [
            'driver' => 'deferred',
        ],

        'background' => [
            'driver' => 'background',
        ],

        'failover' => [
            'driver' => 'failover',
            'connections' => [
                'database',
                'deferred',
            ],
        ],

    ],
```
- Arti: Mendefinisikan driver baru bawaan Laravel 12: `deferred` (menjalankan job setelah respons HTTP dikirim ke browser pada proses yang sama), `background` (menjalankan proses latar terpisah), dan `failover` yang mencoba koneksi `database` dulu lalu otomatis jatuh ke `deferred` bila koneksi pertama bermasalah, dilanjutkan penutup array `connections`.
- Fungsi: Menambah pilihan eksekusi antrean ringan bagi lingkungan hosting yang sulit menjalankan daemon `queue:work` penuh.
- Kegunaan: Tidak aktif secara default selama `QUEUE_CONNECTION=database`, namun siap dipakai pada deployment shared hosting dengan mengganti `QUEUE_CONNECTION=failover` atau `deferred`.
- Manfaat & Dampak: Opsi `failover` mencegah halaman gagal total jika backend antrean utama sedang terganggu, karena job masih bisa dieksekusi di akhir request lewat `deferred`.

#### Baris 94-127: Konfigurasi `batching` dan pencatatan job gagal (`failed`)
```php
    'batching' => [
        'database' => env('DB_CONNECTION', 'sqlite'),
        'table' => 'job_batches',
    ],

    /*
    |--------------------------------------------------------------------------
    | Failed Queue Jobs
    |--------------------------------------------------------------------------
    |
    | These options configure the behavior of failed queue job logging so you
    | can control how and where failed jobs are stored. Laravel ships with
    | support for storing failed jobs in a simple file or in a database.
    |
    | Supported drivers: "database-uuids", "dynamodb", "file", "null"
    |
    */

    'failed' => [
        'driver' => env('QUEUE_FAILED_DRIVER', 'database-uuids'),
        'database' => env('DB_CONNECTION', 'sqlite'),
        'table' => 'failed_jobs',
    ],
```
- Arti: Mengatur penyimpanan metadata `Bus::batch()` di tabel `job_batches`, serta pencatatan permanen job yang gagal setelah menghabiskan seluruh jatah percobaan ke tabel `failed_jobs` dengan pengenal unik UUID (`database-uuids`).
- Fungsi: Saat sebuah job melempar exception melampaui batas `tries`, Laravel memindahkannya dari `jobs` ke `failed_jobs` lengkap dengan payload dan stack trace agar bisa diperiksa dan dijalankan ulang via `php artisan queue:retry`.
- Kegunaan: Memudahkan admin atau developer melacak email/WhatsApp notifikasi tagihan yang gagal terkirim karena gangguan jaringan berkepanjangan.
- Manfaat & Dampak: Memakai `database-uuids` memudahkan identifikasi job gagal secara unik lintas batch dibanding nomor auto-increment biasa. Kalau driver `failed` diubah ke `null`, kegagalan job akan hilang tanpa jejak dan sangat sulit didiagnosis.

#### Baris 129-145: Konfigurasi terpusat retry, timeout, dan backoff job (kustomisasi proyek)
```php
    /*
    |--------------------------------------------------------------------------
    | Job Configurations
    |--------------------------------------------------------------------------
    |
    | Konfigurasi default untuk percobaan, batas waktu, dan delay retry
    | untuk semua Job yang menggunakan trait QueueConfiguration.
    |
    */

    'jobs' => [
        'tries' => (int) env('QUEUE_JOBS_TRIES', 3),
        'timeout' => (int) env('QUEUE_JOBS_TIMEOUT', 60),
        'backoff' => array_values(array_filter(
            array_map('intval', explode(',', (string) env('QUEUE_JOBS_BACKOFF', '30,60,120')))
        )) ?: [30, 60, 120],
    ],
```
- Arti: Menambahkan blok kustom `queue.jobs` berisi maksimal percobaan ulang (`tries => 3`), batas waktu eksekusi per job (`timeout => 60` detik), serta jeda retry bertingkat (`backoff => [30, 60, 120]` detik) yang di-parse dari string koma di `QUEUE_JOBS_BACKOFF`.
- Fungsi: Ekspresi `backoff` memecah string `'30,60,120'` dengan `explode()`, mengonversi tiap elemen ke integer lewat `array_map('intval', ...)`, membuang angka 0 atau elemen kosong dengan `array_filter()`, merapikan indeks array lewat `array_values()`, lalu menggunakan operator elvis `?: [30, 60, 120]` sebagai cadangan bila hasil saringannya kosong.
- Kegunaan: Dibaca langsung oleh trait `App\Jobs\Traits\QueueConfiguration` pada method `tries()` (baris 31), `timeout()` (baris 40), dan `backoff()` (baris 56) yang dipakai oleh seluruh job antrean di `asri-boarding-house`. Di lingkungan testing, `QueueConfiguration::backoff()` otomatis mengembalikan `0` agar pengujian tidak tertahan menunggu delay.
- Manfaat & Dampak: Strategi exponential backoff bertahap (30, 60, lalu 120 detik) memberi waktu bagi API Fonnte atau server SMTP yang sedang sibuk untuk pulih sebelum dicoba ulang, tanpa membanjiri layanan eksternal. Waspadai hubungan angka: pastikan `QUEUE_JOBS_TIMEOUT` selalu lebih kecil dari `DB_QUEUE_RETRY_AFTER` (90 detik), karena jika timeout lebih besar dari `retry_after`, worker kedua bisa menarik job yang sebenarnya masih dijalankan worker pertama.

#### Baris 147-164: Konfigurasi jeda bertahap dispatch job (`stagger`, kustomisasi proyek) dan penutup file
```php
    /*
    |--------------------------------------------------------------------------
    | Job Stagger Configurations
    |--------------------------------------------------------------------------
    |
    | Konfigurasi default untuk penundaan bertahap (stagger) saat listener
    | mendispatch job beruntun agar tidak membebani sistem.
    |
    */

    'stagger' => [
        'step' => (int) env('QUEUE_STAGGER_STEP', 3),
        'max_delay' => (int) env('QUEUE_STAGGER_MAX_DELAY', 1800),
        'reset_threshold' => (float) env('QUEUE_STAGGER_RESET_THRESHOLD', 5.0),
    ],

];
```
- Arti: Mendefinisikan tiga parameter pengatur jarak waktu (*stagger*) saat listener mendispatch banyak job sekaligus: kelipatan jeda `step` 3 detik per job, plafon maksimal `max_delay` 1.800 detik (30 menit), dan ambang reset `reset_threshold` 5,0 detik, lalu menutup array konfigurasi `queue`.
- Fungsi: Dibaca oleh trait `App\Listeners\Traits\StaggersJobs` (`getStaggerStep()`, `getStaggerMaxDelay()`, `getStaggerResetThreshold()`). Job pertama dikirim dengan delay 0 detik, job kedua +3 detik, job ketiga +6 detik, terus meningkat hingga mentok di 1.800 detik; apabila jeda antar pemanggilan dispatch melebihi 5 detik (`reset_threshold`), penghitung delay otomatis di-reset kembali ke 0.
- Kegunaan: Melindungi akun WhatsApp Fonnte dan server email SMTP dari pemblokiran spam/rate limit ketika sistem memicu banyak notifikasi sekaligus (contohnya saat cron `tagihan:generate-bulanan` menerbitkan tagihan untuk seluruh 32 penyewa kost pada tanggal 1 pukul 00:05 WIB).
- Manfaat & Dampak: Membuat ledakan pengiriman pesan berubah menjadi aliran halus tiap 3 detik sehingga nomor WhatsApp kost aman dari deteksi spam. Jika `step` diubah ke `0`, semua 32 pesan ditembakkan bersamaan dalam satu detik; sebaliknya jika `max_delay` disetel terlalu kecil saat penghuni ratusan orang, gelombang akhir akan menumpuk di detik yang sama.

**Catatan Baris Kritis**
- Baris 43 dan 141 (`retry_after => 90` vs `jobs.timeout => 60`): Nilai `retry_after` harus selalu melampaui `timeout` agar job yang berjalan lambat tidak dieksekusi ganda oleh dua worker (berisiko mengirim notifikasi WhatsApp/email dua kali ke penyewa).
- Baris 44, 53, 64, 73 (`after_commit => true`): Kustomisasi pengaman utama terhadap race condition transaksi database; mematikannya ke `false` dapat membuat job menghilang diam-diam karena `QueueConfiguration` mengaktifkan `$deleteWhenMissingModels = true`.
- Baris 157-161 (`stagger`): Penyesuaian nilai `step` berdampak langsung pada risiko pemblokiran nomor WhatsApp oleh pihak ketiga saat pengiriman massal awal bulan.

---

## `config/cache.php` (117 baris)

**Konteks File**
File ini mengatur sistem caching aplikasi dan atomic lock di `asri-boarding-house` dengan store bawaan `database` (tabel `cache` dan `cache_locks`). Cache dipakai cukup agresif di proyek ini untuk menekan beban query database: `App\Models\Setting` menyimpan setiap pengaturan selama 24 jam (`setting:{$key}`), `LandingController` meng-cache daftar kamar aktif (`kamar_aktif_landing`) dan fasilitas (`fasilitas_aktif_landing`), `SnapTokenController` meng-cache Snap Token Midtrans agar tidak berulang kali meminta token baru, `ChatController` serta `GuestChatApiController` meng-cache status percakapan untuk polling chat, dan `AppServiceProvider` memakainya untuk menyimpan hitungan rate limiter `guest_chat_limiter` serta lock `withoutOverlapping()` pada seluruh task di `routes/console.php`. Saat pengujian otomatis lewat `phpunit.xml`, `CACHE_STORE` dialihkan ke `array`.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Pembuka file, import `Str`, dan store cache bawaan (`default`)
```php
<?php

use Illuminate\Support\Str;

return [

    /*
    |--------------------------------------------------------------------------
    | Default Cache Store
    |--------------------------------------------------------------------------
    |
    | This option controls the default cache store that will be used by the
    | framework. This connection is utilized if another isn't explicitly
    | specified when running a cache operation inside the application.
    |
    */

    'default' => env('CACHE_STORE', 'database'),
```
- Arti: Mengimpor helper `Str` (untuk menyusun prefix key) dan menetapkan store cache utama ke `database`.
- Fungsi: Semua pemanggilan `Cache::get()`, `Cache::put()`, `Cache::remember()`, `Cache::forget()`, serta `RateLimiter` akan otomatis memakai store yang ditunjuk key ini.
- Kegunaan: Menjaga cache tetap persisten lintas proses PHP-FPM, Apache/XAMPP, dan CLI scheduler tanpa mewajibkan instalasi server Redis terpisah di tahap awal.
- Manfaat & Dampak: Karena worker queue, web request, dan cron `routes/console.php` membaca tabel database yang sama, invalidasi cache oleh `SettingObserver`, `KamarObserver`, dan `FasilitasObserver` langsung terasa oleh seluruh pengunjung situs.

#### Baris 20-54: Definisi store `array`, `database`, dan `file`
```php
    'stores' => [

        'array' => [
            'driver' => 'array',
            'serialize' => false,
        ],

        'database' => [
            'driver' => 'database',
            'connection' => env('DB_CACHE_CONNECTION'),
            'table' => env('DB_CACHE_TABLE', 'cache'),
            'lock_connection' => env('DB_CACHE_LOCK_CONNECTION'),
            'lock_table' => env('DB_CACHE_LOCK_TABLE'),
        ],

        'file' => [
            'driver' => 'file',
            'path' => storage_path('framework/cache/data'),
            'lock_path' => storage_path('framework/cache/data'),
        ],
```
- Arti: Mendefinisikan tiga store lokal paling umum: `array` (memori sementara untuk satu proses/testing tanpa serialisasi), `database` (tabel `cache` plus tabel lock `cache_locks` default Laravel), dan `file` (berkas di `storage/framework/cache/data`).
- Fungsi: Pada store `database`, saat `lock_table` bernilai `null`, Laravel otomatis menggunakan tabel `cache_locks` untuk fitur atomic lock (`Cache::lock()`). Store `array` dengan `serialize => false` menyimpan objek PHP apa adanya di RAM sehingga berjalan sangat cepat pada PHPUnit.
- Kegunaan: Store `database` melayani seluruh cache produksi/lokal termasuk kunci `withoutOverlapping()` pada 9 perintah terjadwal di `routes/console.php` (seperti `tagihan:generate-bulanan` dan `reservasi:cancel-expired`). Sementara store `array` dipakai langsung oleh `phpunit.xml`.
- Manfaat & Dampak: Atomic lock di tabel `cache_locks` mencegah dua proses cron mengeksekusi penagihan bulanan secara bersamaan bila server sempat melambat. Jika `CACHE_STORE=database` aktif namun tabel `cache` atau `cache_locks` belum dimigrasi, pemanggilan `Setting::get()` di landing page maupun scheduler akan langsung gagal.

#### Baris 56-88: Definisi store eksternal `memcached`, `redis`, dan `dynamodb`
```php
        'memcached' => [
            'driver' => 'memcached',
            'persistent_id' => env('MEMCACHED_PERSISTENT_ID'),
            'sasl' => [
                env('MEMCACHED_USERNAME'),
                env('MEMCACHED_PASSWORD'),
            ],
            'options' => [
                // Memcached::OPT_CONNECT_TIMEOUT => 2000,
            ],
            'servers' => [
                [
                    'host' => env('MEMCACHED_HOST', '127.0.0.1'),
                    'port' => env('MEMCACHED_PORT', 11211),
                    'weight' => 100,
                ],
            ],
        ],

        'redis' => [
            'driver' => 'redis',
            'connection' => env('REDIS_CACHE_CONNECTION', 'cache'),
            'lock_connection' => env('REDIS_CACHE_LOCK_CONNECTION', 'default'),
        ],

        'dynamodb' => [
            'driver' => 'dynamodb',
            'key' => env('AWS_ACCESS_KEY_ID'),
            'secret' => env('AWS_SECRET_ACCESS_KEY'),
            'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
            'table' => env('DYNAMODB_CACHE_TABLE', 'cache'),
            'endpoint' => env('DYNAMODB_ENDPOINT'),
        ],
```
- Arti: Konfigurasi standar Laravel untuk tiga backend cache terdistribusi: Memcached (port 11211), Redis (koneksi `cache` DB 1 untuk data dan koneksi `default` DB 0 untuk lock), serta AWS DynamoDB.
- Fungsi: Tidak aktif sebelum `CACHE_STORE` diarahkan ke salah satunya. Khusus `redis`, pemisahan `connection => 'cache'` dan `lock_connection => 'default'` mengacu ke dua blok Redis di `config/database.php`.
- Kegunaan: Menjadi opsi migrasi performa untuk fitur polling `GuestChatApiController` (yang sering membaca/menulis key cache ber-TTL 8 detik) dan rate limiter apabila trafik situs bertumbuh pesat.
- Manfaat & Dampak: Pemisahan `lock_connection` pada Redis menjaga agar pembersihan cache (`php artisan cache:clear`) di DB 1 tidak ikut menghapus kunci `withoutOverlapping()` yang sedang menahan jadwal cron di DB 0.

#### Baris 90-102: Store `octane` dan `failover`
```php
        'octane' => [
            'driver' => 'octane',
        ],

        'failover' => [
            'driver' => 'failover',
            'stores' => [
                'database',
                'array',
            ],
        ],

    ],
```
- Arti: Mendefinisikan store in-memory khusus Laravel Octane (`octane`) dan store berantai `failover` yang mencoba `database` terlebih dahulu lalu jatuh ke `array` jika database sedang tidak dapat dijangkau, diakhiri penutup blok `stores`.
- Fungsi: Driver `failover` menangkap kegagalan koneksi pada store pertama lalu otomatis beralih ke store cadangan berikutnya supaya request tidak langsung crash 500.
- Kegunaan: Menjadi opsi ketahanan tambahan apabila suatu saat ingin mencegah gangguan sementara tabel cache menghentikan tampilan halaman publik.
- Manfaat & Dampak: Karena store cadangannya `array` hanya hidup sepanjang satu request, bila failover terpicu maka rate limiter dan cache tidak berbagi state antar request, tetapi halaman tetap bisa merespons pengguna.

#### Baris 104-117: Prefix key cache (`prefix`) dan penutup file
```php
    /*
    |--------------------------------------------------------------------------
    | Cache Key Prefix
    |--------------------------------------------------------------------------
    |
    | When utilizing the APC, database, memcached, Redis, and DynamoDB cache
    | stores, there might be other applications using the same cache. For
    | that reason, you may prefix every cache key to avoid collisions.
    |
    */

    'prefix' => env('CACHE_PREFIX', Str::slug((string) env('APP_NAME', 'laravel')).'-cache-'),

];
```
- Arti: Menambahkan awalan otomatis di depan setiap key cache berdasarkan `CACHE_PREFIX`, atau slug dari `APP_NAME` ditambah `-cache-` (contoh: `asri-boarding-house-cache-setting:hero_title`), lalu menutup array konfigurasi `cache`.
- Fungsi: Laravel menempelkan string prefix ini sebelum membaca, menulis, atau menghapus key di store backend.
- Kegunaan: Menghindari tabrakan key seperti `setting:*`, `fasilitas_all`, atau `kamar_aktif_landing` apabila satu instance Redis atau Memcached dipakai bersama beberapa aplikasi atau lingkungan staging dan produksi sekaligus.
- Manfaat & Dampak: Mengubah `APP_NAME` di `.env` tanpa mengatur `CACHE_PREFIX` secara eksplisit akan otomatis menggeser seluruh ruang nama key cache sehingga cache lama terabaikan (terasa seperti cache baru kosong, sementara data lama di tabel `cache` masih tersisa sampai kedaluwarsa).

**Catatan Baris Kritis**
- Baris 18 (`default => 'database'`): Memengaruhi keamanan atomic lock (`withoutOverlapping()`) pada cron penagihan dan akurasi rate limiter `guest_chat_limiter`. Jangan mengalihkan ke `array` di produksi karena setiap request akan punya memori terpisah sehingga rate limit chat tamu tidak lagi bekerja.
- Baris 115 (`prefix`): Jika dua deployment (misal staging dan produksi) berbagi server Redis yang sama dengan `APP_NAME` identik, keduanya wajib diberi `CACHE_PREFIX` berbeda di `.env` agar data Snap Token dan setting tidak saling menimpa.

---

## `config/filesystems.php` (80 baris)

**Konteks File**
File ini mengatur lokasi penyimpanan berkas unggahan dan tautan simbolis (`storage:link`) untuk `asri-boarding-house`. Meskipun disk bawaannya tetap `local` (`storage/app/private`), hampir seluruh fitur upload file di proyek ini secara eksplisit memilih disk `public` (`storage/app/public`), yaitu foto kamar (`kamar/`), foto galeri (`galleries/`), foto testimoni (`reviews/`), gambar hero pengaturan (`settings/`), bukti nota pengeluaran (`nota_pengeluaran/`), dan foto bukti keluhan penyewa (`keluhan/`).

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Pembuka file dan disk bawaan (`default`)
```php
<?php

return [

    /*
    |--------------------------------------------------------------------------
    | Default Filesystem Disk
    |--------------------------------------------------------------------------
    |
    | Here you may specify the default filesystem disk that should be used
    | by the framework. The "local" disk, as well as a variety of cloud
    | based disks are available to your application for file storage.
    |
    */

    'default' => env('FILESYSTEM_DISK', 'local'),
```
- Arti: Mengembalikan array konfigurasi filesystem dengan disk bawaan `local`.
- Fungsi: Setiap panggilan `Storage::put(...)` atau `$file->store(...)` tanpa argumen nama disk akan diarahkan ke disk `local`.
- Kegunaan: Memberi jaring pengaman default privat agar berkas yang disimpan tanpa menyebut disk tidak langsung terbuka ke internet.
- Manfaat & Dampak: Berkas sementara atau dokumen sensitif yang nanti disimpan memakai disk default tidak akan bisa diakses lewat URL `/storage/...` tanpa kontrol akses dari controller.

#### Baris 18-39: Konfigurasi disk privat `local`
```php
    'disks' => [

        'local' => [
            'driver' => 'local',
            'root' => storage_path('app/private'),
            'serve' => true,
            'throw' => false,
            'report' => false,
        ],
```
- Arti: Mendefinisikan disk `local` yang menulis berkas ke `storage/app/private`, mengaktifkan dukungan penyajian berkas sementara terproteksi (`serve => true`, fitur Laravel 11/12 untuk `Storage::temporaryUrl()`), serta tidak melempar atau mencatat exception otomatis saat operasi gagal (`throw => false`, `report => false`).
- Fungsi: Menjadi tempat penyimpanan privat di luar direktori publik web server. Opsi `serve => true` memampukan Laravel membuat rute signed temporary URL secara otomatis untuk file privat bila fitur itu digunakan.
- Kegunaan: Siap menampung dokumen sensitif seperti ekspor laporan atau arsip internal yang tidak boleh diunduh publik tanpa izin.
- Manfaat & Dampak: Karena `throw => false`, jika penulisan berkas gagal akibat izin folder, method `Storage::put()` hanya mengembalikan `false` alih-alih melempar exception; developer yang memakai disk ini perlu memeriksa nilai kembaliannya.

#### Baris 41-48: Konfigurasi disk publik `public` (digunakan luas oleh fitur upload proyek)
```php
        'public' => [
            'driver' => 'local',
            'root' => storage_path('app/public'),
            'url' => rtrim(env('APP_URL', 'http://localhost'), '/').'/storage',
            'visibility' => 'public',
            'throw' => false,
            'report' => false,
        ],
```
- Arti: Mengonfigurasi disk `public` pada direktori `storage/app/public` dengan pembentuk URL publik `<APP_URL>/storage` (membersihkan garis miring ganda lewat `rtrim`) dan visibilitas berkas `public`.
- Fungsi: Saat controller memanggil `$file->store('kamar', 'public')` atau `Storage::disk('public')->delete(...)`, Laravel menulis dan menghapus file fisik di dalam `storage/app/public/...`, sementara `Storage::disk('public')->url($path)` menggabungkan `url` di baris 44 dengan path relatif berkas.
- Kegunaan: Menjadi disk aktif di tujuh controller `asri-boarding-house`:
  - `Admin\KamarController` ke folder `kamar`
  - `Admin\GalleryController` ke folder `galleries`
  - `Admin\CustomerReviewController` ke folder `reviews`
  - `Admin\SettingController` ke folder `settings`
  - `Admin\PengeluaranController` dan `Admin\PenyewaController` ke folder `nota_pengeluaran`
  - `Penyewa\KeluhanController` ke folder `keluhan`
- Manfaat & Dampak: Memisahkan aset unggahan pengguna di `storage/app/public` menjaga folder `public/` tetap bersih dari berkas biner saat deploy Git. Perlu diperhatikan bahwa bukti nota pengeluaran (`nota_pengeluaran`) dan foto keluhan penyewa (`keluhan`) saat ini ikut disimpan di disk `public`, yang berarti siapa pun yang mengetahui atau menebak URL `/storage/nota_pengeluaran/...` dapat membukanya tanpa login. Bila di masa depan nota keuangan atau foto keluhan ingin dibatasi hanya untuk admin dan penyewa terkait, keduanya sebaiknya dipindah ke disk `local` (`app/private`) dan dilayani lewat controller terotorisasi.

#### Baris 50-63: Konfigurasi penyimpanan objek cloud `s3`
```php
        's3' => [
            'driver' => 's3',
            'key' => env('AWS_ACCESS_KEY_ID'),
            'secret' => env('AWS_SECRET_ACCESS_KEY'),
            'region' => env('AWS_DEFAULT_REGION'),
            'bucket' => env('AWS_BUCKET'),
            'url' => env('AWS_URL'),
            'endpoint' => env('AWS_ENDPOINT'),
            'use_path_style_endpoint' => env('AWS_USE_PATH_STYLE_ENDPOINT', false),
            'throw' => false,
            'report' => false,
        ],

    ],
```
- Arti: Template disk untuk Amazon S3 atau object storage kompatibel S3 (seperti Cloudflare R2, DigitalOcean Spaces, atau MinIO lokal lewat `AWS_ENDPOINT` dan `AWS_USE_PATH_STYLE_ENDPOINT`), diikuti penutup blok `disks`.
- Fungsi: Memerlukan paket `league/flysystem-aws-s3-v3` jika ingin diaktifkan. Opsi `use_path_style_endpoint` mengontrol apakah nama bucket ditaruh di path URL (`endpoint/bucket/file`) ketimbang subdomain (`bucket.endpoint/file`).
- Kegunaan: Belum dipakai aktif di proyek saat ini, tetapi sudah siap bila foto kamar dan galeri kost suatu saat dipindahkan ke object storage cloud agar tidak terhapus saat container server di-rebuild.
- Manfaat & Dampak: Tidak menimbulkan beban apa pun selama tidak dipanggil, namun mengganti penyimpanan ke `s3` nanti tetap mengharuskan pembaruan kode controller yang masih memanggil `Storage::disk('public')` secara eksplisit.

#### Baris 65-80: Pemetaan symbolic link (`links`) dan penutup file
```php
    /*
    |--------------------------------------------------------------------------
    | Symbolic Links
    |--------------------------------------------------------------------------
    |
    | Here you may configure the symbolic links that will be created when the
    | `storage:link` Artisan command is executed. The array keys should be
    | the locations of the links and the values should be their targets.
    |
    */

    'links' => [
        public_path('storage') => storage_path('app/public'),
    ],

];
```
- Arti: Memetakan lokasi tautan simbolis `public/storage` agar menunjuk langsung ke `storage/app/public`, lalu menutup array konfigurasi `filesystems`.
- Fungsi: Dibaca oleh perintah `php artisan storage:link` saat setup awal proyek atau setelah deployment baru untuk membuat symlink sistem operasi.
- Kegunaan: Membuat seluruh gambar yang diunggah ke disk `public` (kamar, galeri, testimoni, hero, keluhan, nota) bisa disajikan langsung oleh web server Apache/Nginx di alamat `/storage/<folder>/<nama_file>`.
- Manfaat & Dampak: Jika `php artisan storage:link` lupa dijalankan setelah clone proyek atau deploy ke server baru (atau symlink Windows/Linux patah karena pindah folder), seluruh foto kamar dan hero unggahan admin akan tampil rusak (404) walaupun file fisiknya ada di `storage/app/public`.

**Catatan Baris Kritis**
- Baris 43-45 (`disks.public`): Selain memuat foto katalog publik, disk ini saat ini juga menampung `nota_pengeluaran` dan `keluhan` sehingga berkas tersebut dapat diakses langsung tanpa autentikasi bila URL-nya diketahui.
- Baris 44 (`url`): Bergantung pada `APP_URL`; URL yang salah di `.env` akan menghasilkan link gambar yang tidak dapat dimuat.
- Baris 77 (`links`): Symlink `public/storage` wajib aktif di setiap environment agar seluruh aset upload dari disk `public` tampil di browser.

---

## `config/logging.php` (132 baris)

**Konteks File**
File ini mengatur bagaimana `asri-boarding-house` mencatat informasi operasional, peringatan integrasi eksternal, dan galat aplikasi melalui library Monolog. Secara bawaan proyek menggunakan channel `stack` yang membungkus channel `single` ke berkas `storage/logs/laravel.log`. Di proyek ini log dipakai intensif oleh `FonnteService` (termasuk output mode dry-run WhatsApp), `SocialiteController`, `ReservasiController`, `DatabaseSessionCleanup`, serta callback `onSuccess`/`onFailure` di `routes/console.php`. Karena default-nya memakai satu file `single`, proyek menyediakan command terjadwal mingguan `App\Console\Commands\TruncateLogFile` (`log:truncate`) untuk mengosongkan `storage/logs/laravel.log` agar ukuran disk tidak membengkak.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Pembuka file dan import komponen Monolog
```php
<?php

use Monolog\Handler\NullHandler;
use Monolog\Handler\StreamHandler;
use Monolog\Handler\SyslogUdpHandler;
use Monolog\Processor\PsrLogMessageProcessor;

return [
```
- Arti: Mengimpor tiga handler Monolog (`NullHandler` pembuang log, `StreamHandler` penulis stream seperti `stderr`, `SyslogUdpHandler` pengirim UDP Papertrail) dan satu processor PSR-3 (`PsrLogMessageProcessor` untuk mengganti placeholder `{key}`), lalu membuka array konfigurasi `logging`.
- Fungsi: Menyediakan referensi kelas singkat untuk channel berbasis driver `monolog` di bagian bawah file.
- Kegunaan: Memungkinkan Laravel membangun instance Monolog dengan handler dan processor yang tepat ketika channel seperti `null`, `stderr`, atau `papertrail` diaktifkan.
- Manfaat & Dampak: Menghapus salah satu baris `use` ini akan menyebabkan error kelas tidak ditemukan ketika Laravel memuat konfigurasi `logging.php`.

#### Baris 10-37: Channel default (`default`) dan pencatatan peringatan deprecated (`deprecations`)
```php
    'default' => env('LOG_CHANNEL', 'stack'),

    /*
    |--------------------------------------------------------------------------
    | Deprecations Log Channel
    |--------------------------------------------------------------------------
    |
    | This option controls the log channel that should be used to log warnings
    | regarding deprecated PHP and library features. This allows you to get
    | your application ready for upcoming major versions of dependencies.
    |
    */

    'deprecations' => [
        'channel' => env('LOG_DEPRECATIONS_CHANNEL', 'null'),
        'trace' => env('LOG_DEPRECATIONS_TRACE', false),
    ],
```
- Arti: Menetapkan `stack` sebagai channel utama setiap pemanggilan `Log::info()`, `Log::warning()`, atau `Log::error()`, serta membuang log deprecation PHP/library ke channel `null` tanpa stack trace secara default.
- Fungsi: Laravel meneruskan semua log aplikasi ke `channels.stack`, sedangkan peringatan `E_DEPRECATED` dialihkan ke channel terpisah agar tidak memenuhi log error utama.
- Kegunaan: Menjaga `storage/logs/laravel.log` tetap fokus pada peristiwa bisnis kost (gagal kirim Fonnte, exception Midtrans, hasil cron tagihan/session).
- Manfaat & Dampak: Ketika tim nanti hendak menaikkan versi PHP (misalnya ke PHP 8.5) atau meng-upgrade paket composer, cukup ubah `LOG_DEPRECATIONS_CHANNEL=single` sementara di staging untuk melihat fitur lama mana yang perlu diperbaiki.

#### Baris 39-74: Channel `stack`, `single`, dan `daily`
```php
    'channels' => [

        'stack' => [
            'driver' => 'stack',
            'channels' => explode(',', (string) env('LOG_STACK', 'single')),
            'ignore_exceptions' => false,
        ],

        'single' => [
            'driver' => 'single',
            'path' => storage_path('logs/laravel.log'),
            'level' => env('LOG_LEVEL', 'debug'),
            'replace_placeholders' => true,
        ],

        'daily' => [
            'driver' => 'daily',
            'path' => storage_path('logs/laravel.log'),
            'level' => env('LOG_LEVEL', 'debug'),
            'days' => env('LOG_DAILY_DAYS', 14),
            'replace_placeholders' => true,
        ],
```
- Arti: Mendefinisikan tiga channel paling sering dipakai: `stack` (menggabungkan beberapa channel dari string koma `LOG_STACK`, default-nya hanya `single`), `single` (menulis ke satu file `storage/logs/laravel.log`), dan `daily` (merotasi file log per tanggal dan menyimpan maksimal 14 hari).
- Fungsi: `replace_placeholders => true` mengaktifkan interpolasi variabel kontekstual ala PSR-3. Opsi `level => env('LOG_LEVEL', 'debug')` menentukan ambang minimal keparahan log yang dicatat (`debug` mencatat semua level dari `debug` sampai `emergency`).
- Kegunaan: Dengan `LOG_STACK=single`, seluruh log proyek bermuara di `storage/logs/laravel.log`, cocok tepat dengan perintah `log:truncate` (`TruncateLogFile.php`) yang argumen bawaannya adalah `laravel.log` dan dijalankan mingguan oleh scheduler di `routes/console.php`.
- Manfaat & Dampak: Di lingkungan lokal, `single` plus level `debug` memudahkan pembacaan log secara langsung (misalnya mengecek dry-run pesan Fonnte). Di produksi, bila tim mengganti `LOG_STACK=daily` agar ada riwayat 14 hari terpisah per tanggal (seperti `laravel-2026-12-16.log`), ingat bahwa `log:truncate` default hanya mengosongkan file bernama persis `laravel.log` sehingga jadwal truncate tersebut menjadi tidak efektif untuk file harian (dan memang tidak dibutuhkan lagi karena `daily` sudah otomatis menghapus file di atas 14 hari).

#### Baris 76-106: Channel eksternal dan kontainer (`slack`, `papertrail`, `stderr`)
```php
        'slack' => [
            'driver' => 'slack',
            'url' => env('LOG_SLACK_WEBHOOK_URL'),
            'username' => env('LOG_SLACK_USERNAME', env('APP_NAME', 'Laravel')),
            'emoji' => env('LOG_SLACK_EMOJI', ':boom:'),
            'level' => env('LOG_LEVEL', 'critical'),
            'replace_placeholders' => true,
        ],

        'papertrail' => [
            'driver' => 'monolog',
            'level' => env('LOG_LEVEL', 'debug'),
            'handler' => env('LOG_PAPERTRAIL_HANDLER', SyslogUdpHandler::class),
            'handler_with' => [
                'host' => env('PAPERTRAIL_URL'),
                'port' => env('PAPERTRAIL_PORT'),
                'connectionString' => 'tls://'.env('PAPERTRAIL_URL').':'.env('PAPERTRAIL_PORT'),
            ],
            'processors' => [PsrLogMessageProcessor::class],
        ],

        'stderr' => [
            'driver' => 'monolog',
            'level' => env('LOG_LEVEL', 'debug'),
            'handler' => StreamHandler::class,
            'handler_with' => [
                'stream' => 'php://stderr',
            ],
            'formatter' => env('LOG_STDERR_FORMATTER'),
            'processors' => [PsrLogMessageProcessor::class],
        ],
```
- Arti: Tiga channel siap pakai untuk pemantauan produksi atau kontainer: `slack` (mengirim notifikasi ke webhook Slack, default level `critical`), `papertrail` (pengiriman syslog terpusat via UDP/TLS), dan `stderr` (menulis ke aliran error standar `php://stderr` untuk Docker/Kubernetes/cloud PaaS).
- Fungsi: Dapat digabungkan ke dalam `LOG_STACK` (misalnya `LOG_STACK=daily,slack`) agar error kritis tetap tercatat di disk sekaligus langsung berbunyi di Slack tim.
- Kegunaan: Memberi opsi observabilitas cepat bila proyek di-deploy menggunakan Docker (pakai `stderr`) atau ingin mendapat peringatan instan jika pembayaran Midtrans/database mengalami kegagalan kritis (`slack`).
- Manfaat & Dampak: Perhatikan baris 81 pada channel `slack`: `'level' => env('LOG_LEVEL', 'critical')`. Jika di `.env` terpasang `LOG_LEVEL=debug` lalu `slack` ikut dimasukkan ke `LOG_STACK`, setiap log `info`/`debug` akan ikut membanjiri channel Slack! Jadi kalau mengaktifkan Slack di produksi, atur level log khusus atau naikkan `LOG_LEVEL` minimal ke `warning`/`error`.

#### Baris 108-132: Channel sistem (`syslog`, `errorlog`, `null`, `emergency`) dan penutup file
```php
        'syslog' => [
            'driver' => 'syslog',
            'level' => env('LOG_LEVEL', 'debug'),
            'facility' => env('LOG_SYSLOG_FACILITY', LOG_USER),
            'replace_placeholders' => true,
        ],

        'errorlog' => [
            'driver' => 'errorlog',
            'level' => env('LOG_LEVEL', 'debug'),
            'replace_placeholders' => true,
        ],

        'null' => [
            'driver' => 'monolog',
            'handler' => NullHandler::class,
        ],

        'emergency' => [
            'path' => storage_path('logs/laravel.log'),
        ],

    ],

];
```
- Arti: Mendefinisikan empat channel terakhir: `syslog` (daemon log sistem operasi Linux), `errorlog` (fungsi bawaan `error_log()` PHP/Apache), `null` (membuang seluruh log secara diam-diam), serta `emergency` (jaring pengaman terakhir ke `storage/logs/laravel.log`), lalu menutup `channels` dan array root.
- Fungsi: Channel `emergency` dipakai otomatis oleh Laravel apabila channel utama gagal diinisialisasi (misalnya konfigurasi channel utama rusak atau koneksi logging eksternal putus), agar pesan error tetap punya tempat mendarat.
- Kegunaan: Channel `null` menjadi tujuan default `deprecations`, sementara `emergency` menjaga kegagalan fatal saat booting tidak hilang total.
- Manfaat & Dampak: Jangan pernah menghapus key `emergency` atau `null` dari daftar channel karena internal `LogManager` Laravel merujuk ke kedua nama tersebut sebagai fallback resmi.

**Catatan Baris Kritis**
- Baris 63 (`single.path`) dan 64 (`level => 'debug'`): Di produksi, membiarkan `LOG_LEVEL=debug` bersama driver `single` berisiko mencatat data mentah berlebih (seperti payload dry-run atau detail error) dan mempercepat penuhnya ruang disk, meskipun sudah dibantu cron mingguan `log:truncate`. Lebih aman menurunkan `LOG_LEVEL` ke `warning` atau `error` dan mempertimbangkan `LOG_STACK=daily` di produksi.
- Baris 81 (`slack.level`): Mengambil variabel `LOG_LEVEL` yang sama dengan channel file; mudah memicu banjir pesan ke Slack bila `LOG_LEVEL=debug` masih aktif di `.env`.

---

## `config/mail.php` (121 baris)

**Konteks File**
File ini mengatur transport pengiriman email untuk seluruh notifikasi berbasis surel di `asri-boarding-house`, seperti email tagihan bulanan (`TagihanBulanMail`), konfirmasi reservasi, bukti pembayaran, pengingat kontrak, dan tautan reset kata sandi (`BaseResetPasswordNotification`). Pengiriman dijalankan lewat `Mail::to(...)->send(...)` di `App\Services\NotifikasiService` (yang diantrekan melalui queue worker) serta notifikasi bawaan autentikasi. Selain struktur standar Laravel 12 dengan default mailer `log`, proyek menambahkan key `'encryption' => env('MAIL_ENCRYPTION', 'tls')` di konfigurasi `smtp` (baris 46) dan catatan pengenal di baris 121. Saat pengujian otomatis di `phpunit.xml`, `MAIL_MAILER` diubah ke `array`.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Pembuka file dan mailer bawaan (`default`)
```php
<?php

return [

    /*
    |--------------------------------------------------------------------------
    | Default Mailer
    |--------------------------------------------------------------------------
    |
    | This option controls the default mailer that is used to send all email
    | messages unless another mailer is explicitly specified when sending
    | the message. All additional mailers can be configured within the
    | "mailers" array. Examples of each type of mailer are provided.
    |
    */

    'default' => env('MAIL_MAILER', 'log'),
```
- Arti: Membuka array konfigurasi `mail` dan menetapkan `log` sebagai mailer bawaan apabila `MAIL_MAILER` tidak didefinisikan di `.env`.
- Fungsi: Setiap kali `Mail::to(...)` atau `Notification` mengirim email, Laravel memilih konfigurasi transport di bawah `mailers.<default>`.
- Kegunaan: Dengan default `log`, developer di lokal bisa melihat seluruh isi HTML/teks email tagihan dan tautan reset password di `storage/logs/laravel.log` tanpa butuh akun SMTP aktif, sedangkan di server produksi tinggal mengganti `MAIL_MAILER=smtp` (atau `failover`).
- Manfaat & Dampak: Mencegah email uji coba terkirim tidak sengaja ke alamat email asli saat pengembangan lokal. Sebaliknya, lupa mengganti `MAIL_MAILER` dari `log` ke `smtp` saat deploy produksi membuat penyewa tidak pernah menerima email tagihan maupun reset password walau job antrean tercatat sukses.

#### Baris 19-51: Konfigurasi mailer `smtp` (kustomisasi `encryption`)
```php
    'mailers' => [

        'smtp' => [
            'transport' => 'smtp',
            'scheme' => env('MAIL_SCHEME'),
            'url' => env('MAIL_URL'),
            'host' => env('MAIL_HOST', '127.0.0.1'),
            'port' => env('MAIL_PORT', 2525),
            'encryption' => env('MAIL_ENCRYPTION', 'tls'),
            'username' => env('MAIL_USERNAME'),
            'password' => env('MAIL_PASSWORD'),
            'timeout' => null,
            'local_domain' => env('MAIL_EHLO_DOMAIN', parse_url((string) env('APP_URL', 'http://localhost'), PHP_URL_HOST)),
        ],
```
- Arti: Mengonfigurasi koneksi server SMTP (seperti Gmail App Password, Mailtrap, Brevo, atau SMTP domain kost) lengkap dengan `scheme`, `url`, `host` (`127.0.0.1`), `port` (`2525`), tambahan eksplisit `encryption` (`tls`), kredensial `username`/`password`, `timeout`, dan `local_domain` yang otomatis diekstrak dari nama host `APP_URL`.
- Fungsi: Symfony Mailer di balik Laravel menggunakan parameter ini untuk membuka koneksi TCP/TLS ke server SMTP, melakukan perintah `EHLO` memakai `local_domain`, lalu mengirim email.
- Kegunaan: Menjadi transport utama pengiriman email tagihan, pengingat, nota, dan lupa kata sandi di server staging maupun produksi. Penambahan baris 46 (`'encryption' => env('MAIL_ENCRYPTION', 'tls')`) menjaga kompatibilitas dengan template `.env` gaya Laravel versi sebelumnya yang menyetel `MAIL_ENCRYPTION=tls` atau `ssl`, berdampingan dengan key baru Laravel 12 `'scheme' => env('MAIL_SCHEME')` (`smtp`/`smtps`).
- Manfaat & Dampak: Ekstraksi `local_domain` dari `APP_URL` membantu reputasi pengiriman email agar tidak mudah masuk folder spam saat server SMTP memeriksa identitas `EHLO`. Perhatikan pula bahwa `timeout` bernilai `null` (mengikuti bawaan Symfony Mailer); bila server SMTP macet, worker antrean tetap dilindungi oleh `queue.jobs.timeout` sebesar 60 detik.

#### Baris 53-81: Mailer API pihak ketiga dan mailer lokal (`ses`, `postmark`, `resend`, `sendmail`, `log`, `array`)
```php
        'ses' => [
            'transport' => 'ses',
        ],

        'postmark' => [
            'transport' => 'postmark',
            // 'message_stream_id' => env('POSTMARK_MESSAGE_STREAM_ID'),
            // 'client' => [
            //     'timeout' => 5,
            // ],
        ],

        'resend' => [
            'transport' => 'resend',
        ],

        'sendmail' => [
            'transport' => 'sendmail',
            'path' => env('MAIL_SENDMAIL_PATH', '/usr/sbin/sendmail -bs -i'),
        ],

        'log' => [
            'transport' => 'log',
            'channel' => env('MAIL_LOG_CHANNEL'),
        ],

        'array' => [
            'transport' => 'array',
        ],
```
- Arti: Mendefinisikan enam transport standar Laravel: tiga layanan transaksional berbasis API (`ses`, `postmark`, `resend` yang kredensialnya disimpan di `config/services.php`), binary sistem operasi (`sendmail`), penulis log (`log`), dan penyimpan memori sementara (`array`).
- Fungsi: Transport `log` menulis pesan mentah ke channel log tertentu (atau channel default jika `MAIL_LOG_CHANNEL` kosong). Transport `array` menahan email di memori PHP selama proses berlangsung tanpa mengirim apa pun ke jaringan.
- Kegunaan: `log` menjadi default lokal, `array` dipakai penuh oleh `phpunit.xml` agar suite pengujian bisa melakukan assertion terhadap email keluar tanpa akses internet, dan tiga mailer API disiapkan jika kelak pengiriman massal tagihan bulanan membutuhkan deliverability lebih tinggi dibanding SMTP biasa.
- Manfaat & Dampak: Membuka jalur pindah ke Resend, Postmark, atau Amazon SES hanya lewat perubahan variabel `.env` dan pemasangan SDK transportnya, tanpa mengubah satu baris pun kode `NotifikasiService`.

#### Baris 83-101: Mailer ketahanan tinggi (`failover` dan `roundrobin`)
```php
        'failover' => [
            'transport' => 'failover',
            'mailers' => [
                'smtp',
                'log',
            ],
            'retry_after' => 60,
        ],

        'roundrobin' => [
            'transport' => 'roundrobin',
            'mailers' => [
                'ses',
                'postmark',
            ],
            'retry_after' => 60,
        ],

    ],
```
- Arti: Mendefinisikan dua transport gabungan: `failover` (mencoba `smtp` dulu, lalu otomatis jatuh ke `log` bila SMTP gagal, dan mencoba `smtp` kembali setelah jeda 60 detik) serta `roundrobin` (membagi beban pengiriman secara bergiliran antara `ses` dan `postmark`), lalu menutup blok `mailers`.
- Fungsi: Symfony Mailer mengelola status kesehatan tiap sub-mailer di dalam daftar dan mengalihkan trafik saat salah satunya mengalami error transport.
- Kegunaan: Apabila di produksi `MAIL_MAILER` disetel ke `failover`, kegagalan server SMTP sementara tidak akan langsung melempar exception keras karena isi email tetap tersimpan di log untuk ditindaklanjuti.
- Manfaat & Dampak: Namun hati-hati sebelum mengaktifkan `failover` dengan fallback `log` pada job antrean: karena fallback ke `log` dianggap "sukses" oleh Mailer, job antrean tidak akan memicu mekanisme retry backoff `QueueConfiguration` (30/60/120 detik) untuk mencoba mengirim ulang ke SMTP asli.

#### Baris 103-121: Alamat pengirim global (`from`), penutup array, dan komentar catatan akhir
```php
    /*
    |--------------------------------------------------------------------------
    | Global "From" Address
    |--------------------------------------------------------------------------
    |
    | You may wish for all emails sent by your application to be sent from
    | the same address. Here you may specify a name and address that is
    | used globally for all emails that are sent by your application.
    |
    */

    'from' => [
        'address' => env('MAIL_FROM_ADDRESS', 'hello@example.com'),
        'name' => env('MAIL_FROM_NAME', env('APP_NAME', 'Laravel')),
    ],

];

    // Notification Dispatcher: SMTP configuration defaults for billing notifications.
```
- Arti: Menentukan alamat email (`address`) dan nama pengirim (`name`, fallback ke `APP_NAME`) global untuk seluruh email keluar, menutup array konfigurasi, dan diakhiri satu baris komentar penanda di baris 121.
- Fungsi: Semua Mailable dan Notification yang tidak memanggil method `->from(...)` secara eksplisit akan otomatis memakai alamat dan nama di blok ini. Komentar PHP di baris 121 diabaikan oleh interpreter setelah pernyataan `return [...];`.
- Kegunaan: Memberi identitas pengirim konsisten pada seluruh email tagihan bulanan, bukti bayar, dan reset password.
- Manfaat & Dampak: Alamat default `'hello@example.com'` hampir pasti akan ditolak oleh server SMTP sungguhan (misalnya Gmail/Brevo/Mailgun) karena tidak lolos verifikasi SPF/DKIM atau tidak sesuai akun autentikasi. Di produksi, `MAIL_FROM_ADDRESS` wajib diisi alamat email terverifikasi milik domain kost.

**Catatan Baris Kritis**
- Baris 17 (`default => 'log'`): Wajib diubah ke `smtp` (atau mailer produksi lain) di `.env` server produksi agar email tagihan dan reset kata sandi benar-benar sampai ke kotak masuk penyewa.
- Baris 46-48 (`encryption`, `username`, `password`): Kredensial autentikasi SMTP harus dijaga di `.env`, dan untuk Laravel 12 dengan Symfony Mailer pastikan skema TLS/SSL selaras dengan `MAIL_SCHEME` dan `MAIL_PORT` (misal port 587 untuk STARTTLS atau 465 dengan `MAIL_SCHEME=smtps`).
- Baris 115 (`from.address`): Fallback `hello@example.com` wajib diganti lewat `.env` supaya pengiriman tidak ditolak server SMTP atau dicap spam.

---

## `config/services.php` (60 baris)

**Konteks File**
File ini menyimpan kredensial layanan pihak ketiga standar Laravel (Postmark, Resend, AWS SES, Slack) sekaligus tiga blok kustomisasi penting bagi `asri-boarding-house`: konfigurasi Google OAuth untuk `Laravel\Socialite` yang dipakai `App\Http\Controllers\Auth\SocialiteController`, nomor dan nama WhatsApp pemilik kost (termasuk dua key kompatibilitas mundur `wa_owner` dan `wa_owner_name` yang dibaca view penyewa), serta batas rate limit chat tamu `services.chat.guest_limit` yang dipakai oleh `App\Providers\AppServiceProvider`.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Pembuka file dan dokumentasi header
```php
<?php

return [

    /*
    |--------------------------------------------------------------------------
    | Third Party Services
    |--------------------------------------------------------------------------
    |
    | This file is for storing the credentials for third party services such
    | as Mailgun, Postmark, AWS and more. This file provides the de facto
    | location for this type of information, allowing packages to have
    | a conventional file to locate the various service credentials.
    |
    */
```
- Arti: Membuka file konfigurasi `services` yang menjadi lokasi konvensi Laravel dan paket pihak ketiga (termasuk Socialite) untuk mencari kredensial integrasi eksternal.
- Fungsi: Seluruh array di dalam file ini dapat dibaca memakai `config('services.<nama_layanan>.*')`.
- Kegunaan: Paket resmi seperti `laravel/socialite` secara otomatis memanggil `config('services.google')` tanpa perlu didaftarkan manual di service provider.
- Manfaat & Dampak: Mengikuti konvensi ini membuat paket pihak ketiga langsung bekerja begitu variabel `.env` diisi.

#### Baris 17-36: Kredensial bawaan Laravel (`postmark`, `resend`, `ses`, `slack`)
```php
    'postmark' => [
        'key' => env('POSTMARK_API_KEY'),
    ],

    'resend' => [
        'key' => env('RESEND_API_KEY'),
    ],

    'ses' => [
        'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => env('AWS_SECRET_ACCESS_KEY'),
        'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    ],

    'slack' => [
        'notifications' => [
            'bot_user_oauth_token' => env('SLACK_BOT_USER_OAUTH_TOKEN'),
            'channel' => env('SLACK_BOT_USER_DEFAULT_CHANNEL'),
        ],
    ],
```
- Arti: Menyimpan tempat kredensial API bagi Postmark, Resend, Amazon SES (berpasangan dengan mailer di `config/mail.php`), serta Slack Bot OAuth untuk kanal notifikasi Slack.
- Fungsi: Selama layanan-layanan tersebut tidak diaktifkan di `.env`, seluruh nilainya tetap `null` (kecuali `ses.region` yang punya default `'us-east-1'`) dan tidak memicu koneksi keluar apa pun.
- Kegunaan: Memberi kesiapan langsung bila pengiriman email atau alert admin suatu saat dialihkan dari SMTP/WhatsApp ke layanan transaksional cloud tersebut.
- Manfaat & Dampak: Tidak memengaruhi operasional harian saat ini, tetapi sebaiknya tetap dipertahankan karena merupakan bagian dari struktur standar Laravel 12.

#### Baris 38-42: Konfigurasi Google OAuth untuk Socialite (kustomisasi proyek)
```php
    'google' => [
        'client_id' => env('GOOGLE_CLIENT_ID'),
        'client_secret' => env('GOOGLE_CLIENT_SECRET'),
        'redirect' => rtrim(env('APP_URL', 'http://localhost'), '/') . '/auth/google/callback',
    ],
```
- Arti: Mendefinisikan kredensial OAuth 2.0 Google (`client_id` dan `client_secret`) serta menyusun URL callback secara dinamis dari `APP_URL` ditambah path `/auth/google/callback` (dengan `rtrim` agar tidak ada garis miring ganda).
- Fungsi: Dibaca otomatis oleh `Laravel\Socialite\Facades\Socialite::driver('google')` saat mengirim pengguna ke halaman persetujuan Google dan saat menukar authorization code menjadi profil email pengguna.
- Kegunaan: Menggerakkan fitur login dan auto-registrasi penyewa memakai akun Google di `App\Http\Controllers\Auth\SocialiteController` (`redirectToGoogle()` baris 40 dan `handleGoogleCallback()` baris 49). Di controller tersebut, akun bertipe `admin` secara tegas diblokir agar tidak bisa login via Google OAuth, sedangkan tamu baru di alur reservasi otomatis dibuatkan akun penyewa secara atomik.
- Manfaat & Dampak: Menyusun `redirect` dari `APP_URL` menghilangkan kebutuhan menduplikasi variabel `GOOGLE_REDIRECT_URI` di `.env` saat pindah antara `http://localhost:8000` dan domain produksi. Namun perhatikan satu syarat ketat Google Cloud Console: alamat hasil ekspresi baris 41 (termasuk protokol `http`/`https`, port, dan tidak adanya trailing slash) harus terdaftar persis sama di daftar "Authorized redirect URIs" OAuth Client Google, kalau meleset satu karakter saja login Google langsung ditolak dengan error `redirect_uri_mismatch`.

#### Baris 44-52: Konfigurasi WhatsApp owner dan key kompatibilitas mundur (kustomisasi proyek)
```php
    // WhatsApp Owner / Admin Configuration
    'whatsapp' => [
        'owner_number' => env('WA_OWNER_NUMBER', env('ADMIN_WA_NUMBER', '62895330031313')),
        'owner_name' => env('WA_OWNER_NAME', 'Admin Asri Boarding House'),
    ],

    // Backward-compatible Top-level Keys
    'wa_owner' => env('WA_OWNER_NUMBER', env('ADMIN_WA_NUMBER', '62895330031313')),
    'wa_owner_name' => env('WA_OWNER_NAME', 'Admin Asri Boarding House'),
```
- Arti: Menyediakan nomor dan nama WhatsApp pemilik/admin kost dalam dua bentuk sekaligus: bentuk terstruktur (`services.whatsapp.owner_number` dan `owner_name`) serta bentuk datar lama di level atas (`services.wa_owner` dan `wa_owner_name`). Untuk nomornya, PHP mengecek `WA_OWNER_NUMBER` dulu, lalu jatuh ke `ADMIN_WA_NUMBER`, dan terakhir ke angka bawaan `'62895330031313'`.
- Fungsi: Menyatukan fallback variabel environment antara konfigurasi layanan dan `config/reservasi.php` (yang juga memakai `ADMIN_WA_NUMBER`) sehingga admin cukup mengatur satu variabel di `.env` bila nomor CS dan nomor pemilik sama.
- Kegunaan: Key datar `services.wa_owner` dipakai langsung oleh dua halaman penyewa, yaitu `resources/views/penyewa/dashboard-pending.blade.php` (baris 176, sebagai fallback tombol WhatsApp CS saat menunggu verifikasi) dan `resources/views/penyewa/tagihan/show.blade.php` (baris 141, untuk tombol konfirmasi pembayaran tagihan via `https://wa.me/...`).
- Manfaat & Dampak: Menjaga dua key top-level (`wa_owner` dan `wa_owner_name`) tetap ada mencegah tombol konfirmasi WhatsApp di portal penyewa rusak saat kode lama belum seluruhnya beralih ke `services.whatsapp.*`. Jika suatu saat key datar itu dihapus tanpa memperbarui kedua file Blade tersebut, tombol konfirmasi tagihan bisa kehilangan nomor tujuan ketika tabel `settings` kosong.

#### Baris 54-60: Batas rate limit chat tamu (`chat.guest_limit`, kustomisasi proyek), penutup array, dan komentar akhir
```php
    'chat' => [
        'guest_limit' => (int) env('CHAT_GUEST_LIMIT', 30),
    ],

];

    // Third-party Integration: Midtrans and WhatsApp webhook secret definitions.
```
- Arti: Menetapkan batas maksimal 30 permintaan per menit bagi fitur live chat tamu lewat `services.chat.guest_limit` (di-cast menjadi integer), menutup array konfigurasi `services`, dan menambahkan komentar penanda di baris 60.
- Fungsi: Dibaca oleh `App\Providers\AppServiceProvider::registerRateLimiters()` baris 103 (`config('services.chat.guest_limit', self::DEFAULT_GUEST_CHAT_LIMIT)`) untuk membentuk aturan `Limit::perMinute($limitAmount)->by($rateKey)` pada rate limiter bernama `guest_chat_limiter`, dengan `$rateKey` berupa hash SHA-256 token chat tamu atau alamat IP pengunjung (sementara admin dibebaskan lewat `Limit::none()`).
- Kegunaan: Melindungi endpoint API chat tamu (`GuestChatApiController`) dari spam pesan atau polling berlebihan yang bisa menguras kuota database/cache.
- Manfaat & Dampak: Karena angkanya ditaruh di config dan di-override lewat `.env`, tim mudah menaikkannya bila interval polling frontend dipercepat, atau menurunkannya bila terjadi serangan bot di halaman landing, sekaligus gampang diuji di automated test via `Config::set('services.chat.guest_limit', ...)`. Komentar penutup di baris 60 memang menyebut definisi secret Midtrans dan WhatsApp, padahal dalam praktiknya kredensial Midtrans proyek ditempatkan terpisah di `config/midtrans.php` dan token WhatsApp Fonnte di `config/fonnte.php`.

**Catatan Baris Kritis**
- Baris 39-40 (`google.client_id`, `google.client_secret`): Kredensial OAuth rahasia; jangan pernah menuliskannya langsung di file ini.
- Baris 41 (`google.redirect`): Bergantung langsung pada `APP_URL`; ketidakcocokan protokol (`http` vs `https`) atau domain dengan Google Cloud Console akan mematahkan seluruh login Google penyewa.
- Baris 55 (`chat.guest_limit`): Menjadi pertahanan utama anti-spam API chat tamu; jangan disetel ke `0` atau angka negatif karena dapat memblokir seluruh pengunjung sah untuk menghubungi admin lewat widget chat.
