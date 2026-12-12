# Bedah folder `storage/` Asri Boarding House

Folder `storage/` adalah tempat kerja yang selalu ditulis ulang oleh Laravel 12 saat aplikasi berjalan, mulai dari file unggahan admin dan penyewa, hasil kompilasi template Blade, sampai catatan error di `laravel.log`. Kalau `app/`, `config/`, dan `routes/` berisi kode yang dibaca server, `storage/` menampung semua data runtime yang berubah setiap hari dan tidak ikut masuk ke Git.

Di salinan workspace lokal sekarang, ada 9 file `.gitignore` yang tercatat di Git, sementara sisanya berupa file runtime hasil pemakaian dan pengujian. Kalau kamu buka isinya hari ini, ada empat hal yang langsung kelihatan janggal: `storage/app/private/public/nota/` masih menyimpan 10 file PDF sisa fitur nota lama sebelum migrasi ke `html2pdf.js`, `storage/app/public/nota_pengeluaran/` terisi 6 file `.jpg` 0 byte dari test otomatis, folder `storage/framework/sessions/` justru tidak ada di disk, dan `storage/logs/laravel.log` sudah membengkak sampai 6,45 MB.

## Daftar isi folder `storage/`

Struktur fisik di `c:/xampp/htdocs/asri-boarding-house/storage` saat ini, termasuk beberapa subfolder dan file runtime yang baru muncul ketika fitur terkait aktif, terlihat seperti berikut:

```text
storage/
├── app/
│   ├── .gitignore                         (33 B, Git)       Abaikan semua isi kecuali private/ dan public/
│   ├── private/                           (disk `local`)    File privat, di luar jangkauan symlink web
│   │   ├── .gitignore                     (14 B, Git)       Abaikan seluruh file runtime
│   │   └── public/nota/                   (warisan lama)    10 file PDF nota lama (total 33.040 B, 19 Sep 2026)
│   └── public/                            (disk `public`)   Target symlink public/storage untuk aset unggahan
│       ├── .gitignore                     (14 B, Git)       Abaikan seluruh file unggahan lokal
│       ├── nota_pengeluaran/              (ada di disk)     6 file .jpg ukuran 0 B (jejak test checkout)
│       ├── [kamar/]                       (dibuat otomatis) Foto kamar unggahan Admin\KamarController
│       ├── [galleries/]                   (dibuat otomatis) Foto galeri unggahan Admin\GalleryController
│       ├── [reviews/]                     (dibuat otomatis) Foto testimoni Admin\CustomerReviewController
│       ├── [settings/]                    (dibuat otomatis) Gambar hero CMS dari Admin\SettingController
│       └── [keluhan/]                     (dibuat otomatis) Foto bukti keluhan Penyewa\KeluhanController
├── framework/
│   ├── .gitignore                         (119 B, Git)      Abaikan down, maintenance.php, schedule-*, dll.
│   ├── cache/
│   │   ├── .gitignore                     (21 B, Git)       Abaikan isi kecuali folder data/
│   │   └── data/
│   │       └── .gitignore                 (14 B, Git)       Kosong saat ini (CACHE_STORE memakai database)
│   ├── [sessions/]                        (hilang di repo)  Target SESSION_DRIVER=file; saat ini pakai database
│   ├── testing/
│   │   ├── .gitignore                     (14 B, Git)       Abaikan hasil fake disk pengujian
│   │   └── disks/
│   │       ├── local/                     (kosong)          Sandbox Storage::fake('local') PHPUnit
│   │       └── public/                    (kosong)          Sandbox Storage::fake('public') PHPUnit
│   ├── views/
│   │   ├── .gitignore                     (14 B, Git)       Abaikan hasil kompilasi Blade
│   │   └── *.php                          (41 file, 472 KB) Template Blade yang sudah dikompilasi ke PHP
│   ├── [down]                             (runtime)         Penanda maintenance mode saat `php artisan down`
│   └── [maintenance.php]                  (runtime)         Template pra-render maintenance untuk public/index.php
└── logs/
    ├── .gitignore                         (14 B, Git)       Abaikan seluruh berkas log
    └── laravel.log                        (6,45 MB)         35.878 baris, 1.044 entri log (3 Sep - 12 Des 2026)
```

Sembilan file `.gitignore` di dalam `storage/` punya pola yang seragam: isinya `*` lalu `!.gitignore` (ditambah pengecualian subfolder seperti `!private/`, `!public/`, dan `!data/`). Tujuannya supaya Git tetap menyertakan kerangka direktorinya waktu proyek di-clone ke mesin baru, tetapi tidak pernah mem-commit foto unggahan, file cache, atau `laravel.log`. Di `.gitignore` root proyek juga tertulis `/public/storage`, `/storage/*.key`, `/storage/pail`, dan `*.log` sebagai lapis pelindung tambahan.

## Fungsi dan peran tiap folder

### `storage/app/public/`

Semua file unggahan pengguna yang nantinya perlu dibuka oleh browser masuk ke sini lewat disk `public`. Laravel tidak pernah menaruh file unggahan langsung ke `public/`; file ditulis dulu ke `storage/app/public/`, lalu diakses lewat symlink `public/storage`.

Dalam kode aplikasi sekarang, ada enam subfolder tujuan di dalam `storage/app/public/`: `kamar/`, `galleries/`, `reviews/`, `nota_pengeluaran/`, `settings/`, dan `keluhan/`. Lima di antaranya belum kelihatan di disk lokal karena Laravel memang baru membuat subfoldernya otomatis saat pertama kali ada file yang diunggah ke sana.

Satu-satunya subfolder yang sudah ada isinya di lokal sekarang adalah `nota_pengeluaran/` dengan 6 file `.jpg` berhash 40 karakter (`1TKL2xdM...jpg`, `Kw5Udz2p...jpg`, dan empat file lainnya). Keenam file itu ukurannya persis 0 byte karena datang dari `tests/Feature/BusinessPolicyEnforcementTest.php` baris 819-835 (`test_tenant_checkout_with_deposit_deduction_and_expense_recording`). Test tersebut mengirim `UploadedFile::fake()->create('nota.jpg', 100, 'image/jpeg')` tanpa memanggil `Storage::fake('public')` dulu, sehingga tiap kali suite test dijalankan, controller menulis file palsu langsung ke disk lokal asli.

Sekadar meluruskan komentar pohon folder di `README.md` baris 257 yang menulis `# Upload bukti transfer, dokumen KTP, dan log sistem`: di kode aplikasi sekarang belum ada fitur unggah foto KTP maupun bukti transfer manual. NIK penyewa disimpan sebagai angka 16 digit di tabel `users`, sedangkan pembayaran berjalan lewat Midtrans Snap atau konfirmasi tunai admin.

### `storage/app/private/`

Mulai Laravel 11 dan 12, root bawaan disk `local` di `config/filesystems.php` pindah dari `storage/app` ke `storage/app/private`. Folder ini sengaja dipisahkan di luar jangkauan symlink `public/storage` supaya dokumen internal, bukti sensitif, atau file hasil proses backend tidak bisa diakses publik lewat URL langsung.

Kalau seluruh kode aktif Asri Boarding House dicek sekarang, sebenarnya belum ada satu pun fitur yang menulis ke `storage/app/private/`. Meski begitu, di salinan lokal sekarang ada folder `storage/app/private/public/nota/` berisi 10 file PDF tertanggal 19 September 2026 (9 file memakai nama UUID dan 1 file bernama `PAY-RSV-1-1788429022.pdf`, masing-masing sekitar 3,2 sampai 3,3 KB, total 33.040 byte).

Kenapa bisa ada path `private/public/nota/` yang terkesan saling bertolak belakang? Jejaknya ada di riwayat Git sebelum commit `919470d` (23 September 2026). Dulu proyek memakai `App\Services\PdfNotaService` bersama `GeneratePdfNotaListener` dan `GeneratePdfNotaJob` untuk mencetak PDF nota ke disk memakai `Storage::put('public/' . $filename, $pdfOutput)` tanpa `->disk('public')`. Karena disk default-nya `local` yang root-nya `storage/app/private`, Laravel menaruh semua PDF itu ke `storage/app/private/public/nota/`. Sejak commit `919470d`, seluruh mekanisme simpan PDF nota di server sudah dihapus dan diganti cetak nota di sisi browser memakai `html2pdf.js`. Jadi 10 file PDF tersebut cuma arsip lama di mesin lokal yang aman dibersihkan kapan saja.

### `storage/framework/`

Semua file kerja sementara milik framework dikumpulkan di sini. Bedanya dengan `bootstrap/cache/` cukup jelas: `bootstrap/cache/` menyimpan metadata bootstrapping seperti `packages.php`, `services.php`, serta hasil `config:cache` atau `route:cache`, sedangkan `storage/framework/` mengurus artefak yang terus dipakai dan diperbarui selama request maupun pengujian berjalan.

Di dalam `storage/framework/` ada lima bagian yang cara kerjanya beda-beda:

1. `storage/framework/views/` menyimpan hasil kompilasi seluruh file `.blade.php` dari `resources/views/` menjadi script PHP biasa dengan nama hash acak. Di lokal sekarang ada 41 file `.php` dengan total ukuran 483.662 byte (~472 KB), dan di bagian bawah setiap file selalu ada komentar penanda asal template seperti `/**PATH C:\xampp\htdocs\asri-boarding-house\resources\views/... ENDPATH**/`. Setiap kali Blade sumber diubah, Laravel membandingkan timestamp modifikasinya lalu mengompilasi ulang file PHP di sini secara otomatis.
2. `storage/framework/cache/data/` dipakai kalau `CACHE_STORE` disetel ke `file`. Di proyek ini, `config/cache.php` maupun `.env.example` memakai default `database` (menyimpan entri cache dan lock ke tabel `cache` dan `cache_locks` di MySQL), sementara `phpunit.xml` memakai `array` di memori. Itu sebabnya folder `cache/data/` saat ini kosong melompong selain `.gitignore`.
3. `storage/framework/sessions/` disiapkan di `config/session.php` baris 63 (`'files' => storage_path('framework/sessions')`) untuk driver `file`. Sama seperti cache, proyek ini menjalankan `SESSION_DRIVER=database` di `.env` (tabel `sessions` di MySQL) dan `array` saat testing, jadi folder ini tidak tersentuh di operasional normal. Namun ada catatan khusus di repositori sekarang: folder `storage/framework/sessions/` sama sekali tidak ada di disk karena file `.gitignore`-nya ikut terhapus di commit `f9fb86d` (18 September 2026). Kalau kamu sewaktu-waktu mengganti `SESSION_DRIVER=file`, `Illuminate\Session\FileSessionHandler::write()` langsung memanggil `file_put_contents()` tanpa membuat direktori otomatis, sehingga aplikasi akan error sebelum foldernya dibuat manual.
4. `storage/framework/testing/disks/` muncul saat kamu menjalankan `php artisan test`. Setiap test yang memanggil `Storage::fake('public')` atau `Storage::fake('local')` membelokkan operasi baca-tulisnya ke `storage/framework/testing/disks/public` dan `storage/framework/testing/disks/local` (diatur di `Illuminate\Support\Facades\Storage::getRootPath()`), sehingga file unggahan asli di `storage/app/` tidak tercampur dengan data uji.
5. File maintenance di root `storage/framework/` (`down` dan `maintenance.php`) baru muncul ketika `php artisan down` dijalankan, karena `config/app.php` baris 121-124 menyetel `maintenance.driver` ke `file`. Begitu `php artisan up` dijalankan, file tersebut otomatis dihapus lagi.

### `storage/logs/`

Semua exception PHP yang tertangkap handler Laravel, peringatan keamanan webhook, kegagalan kirim email/WhatsApp, sampai catatan jalannya cron scheduler bermuara di `storage/logs/laravel.log`. Di file lokal sekarang, ukurannya sudah mencapai 6.761.444 byte (~6,45 MB) dengan 35.878 baris atau 1.044 entri dari 3 September 2026 sampai 12 Desember 2026.

Rincian 1.044 entri di `laravel.log` sekarang langsung menunjukkan sumber bengkaknya file ini:

| Kategori di `laravel.log` | Jumlah entri | Sumber paling dominan |
| --- | --- | --- |
| `testing.ERROR` | 454 | Error cipher/key selama rangkaian uji otomatis (416 entri) dan skenario negatif test |
| `testing.INFO` | 285 | Jejak `TransisiPenyewaService`, `BillingService`, dan console commands yang dipanggil test |
| `local.ERROR` | 179 | MySQL mati (`SQLSTATE[HY000] [2002]`), path lama Laragon, serta Pail yang butuh ekstensi `pcntl` di Windows |
| `testing.WARNING` | 62 | Peringatan validasi signature Midtrans, nomor WA kosong, dan skenario gagal di unit/feature test |
| `local.INFO` | 53 | Dry-run WhatsApp `FonnteService` dan aktivitas lokal |
| `local.WARNING` | 7 | Peringatan ringan di lingkungan pengembangan |
| `production.ERROR` | 4 | Gagal koneksi MySQL lokal saat `.env` lokal sedang memakai `APP_ENV=production` |

Perlu dibedakan juga antara `storage/logs/laravel.log` dengan tabel `log_notifikasis` di database. File `laravel.log` mencatat error teknis, stack trace, dan jejak proses backend bagi developer, sedangkan tabel `log_notifikasis` menyimpan audit pengiriman WA dan email per penyewa untuk kebutuhan bisnis (dan dibersihkan terpisah lewat command `log-notifikasi:clear`).

## Nyambung ke mana saja

### Konfigurasi di `config/` dan `.env`

Enam sumber konfigurasi menentukan ke mana setiap operasi file, cache, sesi, tampilan, dan log diarahkan:

| File konfigurasi | Key dan path tujuan di `storage/` | Driver aktif proyek sekarang |
| --- | --- | --- |
| `config/filesystems.php` | Disk `local` ke `storage/app/private` (`'serve' => true`), disk `public` ke `storage/app/public` (`url` dari `APP_URL` + `/storage`), `links` memetakan `public/storage` ke `storage/app/public` | `FILESYSTEM_DISK` default `local`, seluruh upload eksplisit ke disk `public` |
| `config/logging.php` | Channel `single`, `daily` (retensi default 14 hari), dan `emergency` mengarah ke `storage/logs/laravel.log` | `LOG_CHANNEL=stack`, `LOG_STACK=single`, `LOG_LEVEL=debug` |
| `config/cache.php` | Store `file` menunjuk `storage/framework/cache/data` (untuk data sekaligus lock) | Default `database` (tabel `cache` dan `cache_locks`); `array` saat testing |
| `config/session.php` | Key `files` menunjuk `storage/framework/sessions` | `SESSION_DRIVER=database` di `.env` (tabel `sessions`); `array` saat testing |
| `config/app.php` | `maintenance.driver` default `file`, menulis penanda ke `storage/framework/down` dan `storage/framework/maintenance.php` | `file` (bisa dipindah ke `cache` via `APP_MAINTENANCE_DRIVER`) |
| `vendor/laravel/framework/config/view.php` | Key `compiled` menunjuk `realpath(storage_path('framework/views'))`, bisa ditimpa lewat `VIEW_COMPILED_PATH` | File `config/view.php` tidak di-publish di proyek ini, sehingga memakai bawaan vendor |

### Controller, FormRequest, Model, dan Blade untuk file unggahan

Enam fitur upload di aplikasi ini semuanya menyimpan file dengan `->store(<subfolder>, 'public')` (otomatis mengganti nama file asli menjadi hash acak 40 karakter) dan menghapus file lama lewat `Storage::disk('public')->delete(...)`:

| Subfolder `storage/app/public/` | Controller & aturan validasi | Pembersihan file lama | Pembaca / penampil di Blade & Model |
| --- | --- | --- | --- |
| `kamar/` | `Admin\KamarController` (`StoreKamarRequest`, `UpdateKamarRequest`: `image`, `jpg/jpeg/png/webp`, maks 2 MB) | Dihapus saat `update()` foto baru dan saat `destroy()` kamar | `Kamar::getFotoUrlAttribute()` memakai `asset('storage/' . $this->foto)` dengan fallback Unsplash di `config/reservasi.php`; dipakai di `landing/show`, `kamar-card`, dan `admin/kamar/*` |
| `galleries/` | `Admin\GalleryController` (`image`, `jpeg/png/jpg/webp`, maks 2 MB, atau opsi URL eksternal) | Dihapus saat `update()` foto/URL baru dan `destroy()`, selama path bukan berawalan `http` | `Gallery::fotoUrl` memakai `asset('storage/' . $this->foto)` (atau URL langsung); tampil di `landing/index`, `landing/galeri`, dan `admin/gallery/*` |
| `reviews/` | `Admin\CustomerReviewController` (`image`, `jpeg/png/jpg/webp`, maks 2 MB) | Dihapus saat `update()` foto baru dan saat `destroy()` | `CustomerReview::fotoUrl` memanggil `Storage::url($this->foto)`; kartu landing memakai `asset('storage/' . $foto)`; tampil di `review-card` dan `admin/reviews/*` |
| `nota_pengeluaran/` | `Admin\PengeluaranController` (`StorePengeluaranRequest`, `UpdatePengeluaranRequest`) dan `Admin\PenyewaController::processCheckout()` (`image`, `jpg/jpeg/png`, maks 2 MB) | `PengeluaranController` menghapus saat `update()` dan `destroy()`; `processCheckout()` hanya mengunggah saat ada klaim kerusakan deposit | Langsung `asset('storage/' . $bukti_nota)` di `admin/pengeluaran/{index,show,_form}` dan `admin/laporan/index` |
| `settings/` | `Admin\SettingController::update()` (`hero_image`: `image`, `jpg/jpeg/png`, maks 2 MB) | Menghapus `$oldPath` di disk `public` jika bukan URL `http` sebelum menyimpan gambar baru | `landing/index.blade.php` mengecek `http`, `images/`, lalu `storage/`; `admin/settings/index.blade.php` menampilkan preview dari `storage/` |
| `keluhan/` | `Penyewa\KeluhanController::store()` (`StoreKeluhanRequest`: `image`, `jpeg/png/jpg/webp`, maks 2 MB) | Dihapus di blok `catch` jika transaksi `DB::transaction()` gagal agar tidak jadi file yatim | Langsung `asset('storage/' . $keluhan->foto_bukti)` di `penyewa/keluhan/show` dan `admin/keluhan/show` |

Saat ngoprek kode upload di atas, ada tiga kebiasaan kode yang sering luput:
- `Penyewa\KeluhanController::store()` sudah punya pengaman pembersihan file kalau query database gagal, tetapi `Admin\PenyewaController::processCheckout()` (baris 481-512) menyimpan bukti nota di dalam `DB::transaction()` tanpa menghapus `$pathNota` pada blok `catch` seandainya transaksi di-rollback. `Admin\KeluhanController` juga tidak punya endpoint hapus keluhan, jadi foto keluhan yang sudah diunggah akan menetap di `storage/app/public/keluhan/`.
- Di `app/Models/CustomerReview.php` baris 34, accessor `fotoUrl` menulis `Storage::url($this->foto)` tanpa `->disk('public')`. Karena disk default-nya `local` tanpa key `url`, Laravel jatuh ke path relatif `/storage/...` yang aman di root domain tetapi bisa melenceng kalau proyek dibuka lewat subdirektori seperti `http://localhost/asri-boarding-house/public`.
- Di `resources/views/admin/settings/index.blade.php` baris 102, preview `hero_image` selalu menempelkan prefix `storage/` untuk path non-HTTP, jadi selama nilai default `'images/hero-dummy.png'` belum diganti unggahan baru, gambar hero di landing page tampil normal tetapi preview di halaman pengaturan admin mencari `/storage/images/hero-dummy.png`.

### Symlink `public/storage` dan pintu masuk `public/index.php`

Browser tidak bisa mengakses `storage/app/public/` secara langsung karena folder `storage/` berada di luar `DocumentRoot`. Jembatannya adalah symlink `public/storage -> storage/app/public` yang diatur di `config/filesystems.php` baris 76-78 dan dibuat lewat `php artisan storage:link`. Di workspace lokal saat ini, symlink `public/storage` belum dibuat (script `composer run setup` di `composer.json` juga belum menyertakannya), padahal langkah ke-7 di `README.md` memintanya.

Selain symlink, `public/index.php` baris 32-38 menyambung langsung ke `storage/framework/maintenance.php`. Setiap request yang bukan file statis dicek dulu terhadap file ini sebelum `vendor/autoload.php` dan `bootstrap/app.php` dimuat, sehingga mode maintenance bisa langsung membalas HTTP 503 dengan beban seminimal mungkin.

### Pembuatan dokumen PDF dan laporan

Walaupun di lokal masih ada 10 PDF warisan di `storage/app/private/public/nota/`, kode aktif aplikasi sekarang tidak lagi menulis satu pun file PDF permanen ke `storage/app/`:

- Cetak nota pembayaran (`GET /admin/nota/{pembayaran}/cetak` di `Admin\TagihanController::cetakNota()` dan `GET /penyewa/nota/{pembayaran}/cetak` di `Penyewa\TagihanController::cetakNota()` dengan otorisasi `PembayaranPolicy::downloadNota`) merender halaman HTML `resources/views/nota/cetak.blade.php`, lalu browser pengguna yang mengubahnya menjadi PDF lewat library `html2pdf.js`. Server tidak menyentuh `storage/app/` sama sekali. (Template lama `resources/views/pdf/nota-pembayaran.blade.php` masih tersisa untuk `PdfViewTest`, dan komentar baris 354 serta 427 di `BillingService.php` masih menyebut "Dompdf cetak PDF nota" meski listener-nya sudah dihapus di commit `919470d`.)
- Ekspor laporan PDF (`Admin\LaporanController::exportPdf()`, `Admin\PenyewaController::exportPdf()` lewat binding `PdfGeneratorInterface -> DompdfGenerator` di `AppServiceProvider`, serta `Admin\PengeluaranController::exportPdf()` yang langsung memanggil `\Dompdf\Dompdf`) tetap memakai Dompdf 3.1 di sisi server dengan template di `resources/views/pdf/`. Bedanya, ketiga controller itu langsung mengalirkan output biner `$dompdf->output()` ke browser lewat `response()->streamDownload()` dari memori, tanpa menulis file apa pun ke `storage/app/`. Ekspor CSV/Excel (`exportExcel` dan `exportCsv`) pun streaming langsung lewat `php://output`. Satu-satunya bagian `storage/` yang terlibat saat ekspor PDF adalah `storage/framework/views/` untuk kompilasi template Blade laporan.

### Logging, Artisan commands, dan scheduler

Hampir seluruh lapisan backend menulis jejak ke `storage/logs/laravel.log` lewat facade `Log`. Dari jalur pembayaran dan autentikasi, catatannya datang dari `MidtransCallbackController`, `MidtransReservasiCallbackController`, `VerifyMidtransSignature`, `Penyewa\ReservasiController` (saat menjalankan sinkronisasi fallback status Midtrans), `SnapTokenController`, `SocialiteController`, serta `AdminPasswordResetController` dan `PenyewaPasswordResetController`. Di lapisan proses bisnis dan notifikasi, `BillingService`, `TransisiPenyewaService`, `NotifikasiService`, `Admin\PenyewaController`, dan 8 class job di `app/Jobs/Kirim*Job.php` (pada method `failed()` ketika seluruh percobaan habis) ikut mencatat error maupun status penting. Khusus `FonnteService`, kalau `FONNTE_TOKEN` kosong atau masih `'fonnte-token'` di lingkungan non-testing, service otomatis masuk mode dry-run dan mencetak isi pesan WhatsApp ke `laravel.log` tanpa menembak API Fonnte. Dari sisi CLI, 9 command terjadwal di `app/Console/Commands/` (dari total 11 file command) bersama callback `onSuccess` dan `onFailure` di `routes/console.php` juga menuliskan status mulai, selesai, dan error tiap jadwal cron ke file yang sama.

Di antara command Artisan kustom, ada dua yang berinteraksi langsung dengan struktur fisik `storage/`:
- `php artisan log:truncate` (`App\Console\Commands\TruncateLogFile`, dijadwalkan mingguan di `routes/console.php` baris 67-71): mengosongkan isi `storage/logs/laravel.log` dengan `File::put($logPath, '')` tanpa menghapus file fisiknya. Nama file yang masuk divalidasi dengan `basename()` dan pengecekan prefix `realpath()` supaya tidak bisa keluar dari direktori `storage/logs/`.
- `php artisan abh:check-status` (`App\Console\Commands\CheckSystemHealthCommand`): menghitung jumlah file `*.php` di `storage/framework/views/` (baris 35-37) berdampingan dengan pemeriksaan `config:cache`, `route:cache`, dan integritas rute ekspor.

## Alur penyimpanan dan hubungan antar-bagian

Setiap request web, eksekusi cron, maupun proses pengujian menyentuh `storage/` lewat empat mekanisme yang berjalan paralel.

Saat admin atau penyewa mengirim form `multipart/form-data` berisi foto, FormRequest atau validasi controller mengecek tipe gambar, ekstensi MIME, dan batas 2 MB terlebih dulu. Setelah lolos, `$file->store(<subfolder>, 'public')` menulis file dengan nama hash 40 karakter ke `storage/app/public/<subfolder>/` dan menyimpan path relatifnya ke kolom MySQL. Waktu halaman dibuka, Blade membentuk URL `/storage/...` memakai `asset('storage/...')` atau `Storage::url()`, sehingga web server langsung mengirim gambar melalui symlink `public/storage` tanpa perlu membangunkan PHP. Begitu data diedit dengan gambar pengganti atau dihapus, controller memanggil `Storage::disk('public')->delete(...)` supaya file lama tidak menumpuk.

Setiap kali controller memanggil `view(...)`, termasuk saat Dompdf merender template laporan di `resources/views/pdf/`, Blade engine memeriksa `storage/framework/views/`. Kalau versi PHP hasil kompilasinya belum ada atau file `.blade.php` sumber baru saja diedit, Blade langsung mengompilasi ulang dan menyimpan hasilnya ke folder tersebut. Untuk membersihkan seluruh hasil kompilasi, jalankan `php artisan view:clear`; saat deploy ke server produksi, jalankan `php artisan view:cache` agar server tidak perlu mengompilasi saat request pertama masuk.

Sesi login, cache aplikasi, rate limiter, dan lock scheduler di proyek ini disimpan di tabel MySQL `sessions`, `cache`, dan `cache_locks`. Layanan yang memakainya cukup padat: guard login `web`, `HandlesReservationSession`, cache CMS `Setting::get()`, daftar kamar dan fasilitas di `LandingController`, token Snap Midtrans, cache polling 8 detik live chat tamu, `guest_chat_limiter`, sampai pengunci `withoutOverlapping()` pada 9 jadwal di `routes/console.php`. Pembersihan datanya ditangani `session:cleanup` setiap pukul 01:30 WIB, `Cache::forget()` dari Observer (`SettingObserver`, `KamarObserver`, `FasilitasObserver`), dan `php artisan cache:clear`. File di `storage/framework/sessions/` serta `storage/framework/cache/data/` baru ikut bekerja apabila `SESSION_DRIVER` atau `CACHE_STORE` diubah ke `file`.

Untuk pencatatan error dan aktivitas, setiap exception tak tertangani dan pemanggilan `Log::info/warning/error` diteruskan Monolog (channel `stack -> single`) ke baris terakhir `storage/logs/laravel.log`. Seminggu sekali, scheduler mengeksekusi `php artisan log:truncate` untuk mengosongkan isi file tersebut tanpa menghapus inode maupun mengubah izin akses file fisiknya.

```mermaid
flowchart TD
    REQ["Browser / Webhook / CLI Cron"] --> IDX["public/index.php"]
    IDX --> MNT{"storage/framework/maintenance.php ada?"}
    MNT -- "Ya" --> R503["Respon 503 Maintenance"]
    MNT -- "Tidak" --> APP["Laravel Kernel, Middleware, Controller, Services"]

    APP -- "Form upload valid (maks 2 MB)" --> PUBDISK["Disk public: storage/app/public/kamar, galleries, reviews, nota_pengeluaran, settings, keluhan"]
    PUBDISK -. "Symlink public/storage" .-> STATIC["Web server kirim gambar langsung ke browser"]
    APP -- "Update / Hapus record" --> DEL["Storage::disk('public')->delete()"]
    DEL --> PUBDISK

    APP -- "Render Blade & template PDF" --> BLADE["Blade Compiler"]
    BLADE --> VIEWS["storage/framework/views/*.php"]
    VIEWS -. "Dibersihkan view:clear" .-> BLADE
    APP -- "Dompdf / html2pdf.js" --> MEMPDF["Stream PDF dari memori atau render browser (tidak simpan ke storage/app)"]

    APP -- "Log::info/warning/error & exception" --> MONO["Monolog channel stack/single"]
    MONO --> LOGFILE["storage/logs/laravel.log"]
    CRON["Scheduler mingguan: log:truncate"] -- "Kosongkan isi file" --> LOGFILE

    APP -- "Session, Cache, Rate Limiter, Lock Cron" --> DRV{"Driver aktif"}
    DRV -- "Default proyek: database" --> DB[("MySQL: sessions, cache, cache_locks")]
    DRV -- "Jika diubah ke file" --> FWFILE["storage/framework/cache/data & sessions"]

    TEST["PHPUnit + Storage::fake()"] --> FAKE["storage/framework/testing/disks/local & public"]
```

## Development vs production, keamanan file, dan troubleshooting

### Perbedaan penanganan di lokal, testing, dan production

| Aspek `storage/` | Lokal (XAMPP / Windows) | Testing (`phpunit.xml`) | Production (Shared hosting LiteSpeed / Linux) |
| --- | --- | --- | --- |
| Izin tulis direktori | Windows umumnya langsung mengizinkan tulis oleh user aktif | Mengikuti akun terminal | `storage/` dan seluruh subfoldernya wajib writable oleh user PHP/web server dan user cron (`775` folder, `664` file; hindari `777`) |
| Symlink `public/storage` | `php artisan storage:link` (atau `mklink /J` jika tidak memakai admin shell) | Diisolasi `Storage::fake()` ke `storage/framework/testing/disks/` | Buat manual lewat SSH (`ln -s .../asri-core/storage/app/public .../public_html/storage`) karena folder inti dan `public_html/` dipisah |
| Cache view Blade | Kompilasi on-demand; jalankan `view:clear` bila tampilan terasa nyangkut | Kompilasi on-demand | Jalankan `php artisan view:cache` (atau `php artisan optimize`) setiap deploy baru |
| Penyimpanan sesi & cache | `database` (MySQL XAMPP) | `array` (di memori, tidak menyentuh disk maupun DB) | `database` (atau `redis` jika trafik meningkat); `session:cleanup` wajib aktif di cron |
| Konfigurasi log | `LOG_CHANNEL=stack` (`single`), `LOG_LEVEL=debug` | Belum di-override di `phpunit.xml`, jadi ikut menulis ke `storage/logs/laravel.log` | Disarankan `LOG_CHANNEL=daily` (`LOG_DAILY_DAYS=14`) dengan `LOG_LEVEL=warning` atau `error`, ditambah jadwal `log:truncate` bila tetap memakai `single` |

Cek juga `.env` di workspace lokal sekarang sebelum mulai ngoding fitur baru: saat ini isinya masih `APP_ENV=production`, `APP_DEBUG=false`, dan `APP_URL=https://asriboardinghouse.evory.id`, sedangkan `LOG_CHANNEL` dan `LOG_LEVEL` dibiarkan kosong sehingga jatuh ke `single` level `debug`. Untuk kerja harian di laptop, ubah dulu ke `APP_ENV=local`, `APP_DEBUG=true`, dan `APP_URL=http://127.0.0.1:8000` supaya `Storage::disk('public')->url()` dan tampilan error tidak bikin salah baca.

### Keamanan file dan pemisahan privat vs publik

Batas keamanan terpenting di `storage/` ada pada pembedaan disk `public` (`storage/app/public`) dan disk `local` (`storage/app/private`). Begitu symlink `public/storage` terpasang, setiap file di dalam `storage/app/public/` disajikan langsung oleh Apache atau LiteSpeed. Middleware `auth`, `role:admin`, maupun `PembayaranPolicy` tidak pernah dijalankan saat browser mengambil URL `/storage/...`.

Untuk foto `kamar/`, `galleries/`, `reviews/`, dan `settings/`, akses terbuka itu memang sesuai kebutuhan karena semuanya tampil di landing page publik. Kondisinya berbeda untuk dua folder lainnya:
- `nota_pengeluaran/` berisi struk belanja operasional dan bukti klaim kerusakan deposit penyewa.
- `keluhan/` berisi foto dokumentasi kerusakan atau masalah di kamar penghuni.

Keduanya memang memakai nama file hash 40 karakter dari `->store()` sehingga sulit ditebak, tetapi secara teknis tetap terbuka tanpa autentikasi bagi siapa pun yang memegang URL-nya. Jika suatu saat bukti pengeluaran atau foto keluhan diklasifikasikan sebagai dokumen internal yang wajib lewat login, pindahkan penyimpanannya ke disk `local` (`storage/app/private/`) lalu tampilkan melalui route controller ber-middleware `auth` dan Policy, atau manfaatkan temporary signed URL Laravel (opsi `'serve' => true` pada disk `local` di `config/filesystems.php` sudah aktif dan siap dipakai).

Selain pemisahan privat vs publik, ada empat kebiasaan pengamanan yang perlu dijaga:
1. Pertahankan validasi upload yang sudah ketat (`image`, daftar `mimes` eksplisit tanpa SVG/PHP, batas 2 MB) dan jangan pernah memakai nama file asli dari `$file->getClientOriginalName()` saat menyimpan ke disk.
2. Pasang `.htaccess` tambahan di dalam `storage/app/public/` pada server Apache/LiteSpeed untuk memblokir eksekusi script (`.php`, `.phtml`, `.phar`) sebagai pengaman lapis kedua seandainya ada file berbahaya lolos ke folder upload.
3. Jangan membuang pemeriksaan `basename()` dan `realpath()` pada `TruncateLogFile` agar argumen nama file tidak bisa dimanfaatkan untuk path traversal ke luar `storage/logs/`.
4. Hati-hati saat menulis konteks ke `Log::error()`: misalnya di `Admin\PenyewaController::processCheckout()` baris 518, seluruh `$request->all()` dicatat ke `laravel.log`. Untuk form yang membawa data sensitif atau input besar, lebih aman mencatat daftar field penting saja (ID entitas dan pesan error) daripada membuang seluruh payload request ke file log teks biasa.

### Perawatan berkala dan daftar bersih-bersih lokal sekarang

Supaya ukuran disk di shared hosting tetap lega dan workspace lokal rapi, ada beberapa tindakan konkret yang langsung bisa diterapkan pada kondisi repositori saat ini:
- Hapus folder warisan `storage/app/private/public/nota/` (10 PDF dari 19 September 2026) karena fitur nota sudah pindah penuh ke `html2pdf.js`.
- Tambahkan `Storage::fake('public');` di awal `test_tenant_checkout_with_deposit_deduction_and_expense_recording()` pada `tests/Feature/BusinessPolicyEnforcementTest.php`, lalu hapus 6 file `.jpg` 0 byte di `storage/app/public/nota_pengeluaran/`.
- Tambahkan `<env name="LOG_CHANNEL" value="null"/>` (atau channel khusus `testing`) di `phpunit.xml` supaya 801 entri `testing.*` dari eksekusi PHPUnit tidak terus memenuhi `storage/logs/laravel.log`.
- Kembalikan folder kosong `storage/framework/sessions/` lengkap dengan file `.gitignore` (`*` dan `!.gitignore`) ke Git sebagai pengaman kalau suatu saat ada yang butuh berpindah sementara ke `SESSION_DRIVER=file`.
- Tambahkan pembersihan `$pathNota` pada blok `catch` di `Admin\PenyewaController::processCheckout()` (meniru pola `Penyewa\KeluhanController::store()`) agar transaksi checkout yang gagal tidak meninggalkan file bukti yatim di `nota_pengeluaran/`.

### Masalah umum dan cara membereskannya

| Gejala atau pesan error | Penyebab yang paling sering terjadi | Cara memperbaiki |
| --- | --- | --- |
| `Permission denied` saat menulis ke `storage/logs/laravel.log` atau `storage/framework/views/` | Izin folder di Linux belum writable, atau file `laravel.log` terlanjur dibuat oleh cron/CLI milik `root` sehingga user web server (`www-data` / user cPanel) tidak bisa menulis ke file yang sama | Samakan pemilik file ke user web server (`chown -R user:group storage bootstrap/cache`), setel izin `775` untuk folder dan `664` untuk file, lalu pastikan cron scheduler dijalankan atas nama user yang sama dengan web server |
| Foto kamar, galeri, nota, atau keluhan tidak tampil di browser (404) | Symlink `public/storage` belum ada (seperti di workspace lokal sekarang) atau target symlink patah setelah folder proyek dipindah | Hapus symlink lama bila rusak, lalu jalankan `php artisan storage:link`. Di Windows tanpa hak admin gunakan `mklink /J public\storage storage\app\public`; di shared hosting split-folder buat `ln -s /home/.../asri-core/storage/app/public /home/.../public_html/storage` |
| Error `file_put_contents(.../storage/framework/sessions/...): Failed to open stream: No such file or directory` | `SESSION_DRIVER` diganti ke `file`, sedangkan folder `storage/framework/sessions/` belum ada karena `.gitignore`-nya terhapus dari repo | Buat direktori `storage/framework/sessions/` secara manual (dan taruh `.gitignore` di dalamnya), atau kembalikan `SESSION_DRIVER=database` |
| Perubahan pada file `.blade.php` tidak muncul, atau data kamar/pengaturan landing page tetap menampilkan data lama | File kompilasi lama masih tersimpan di `storage/framework/views/` atau entri lama di tabel `cache` belum dibersihkan | Jalankan `php artisan view:clear` dan `php artisan cache:clear`, lalu cek status cache lewat `php artisan abh:check-status` |
| `storage/logs/laravel.log` cepat membengkak sampai puluhan atau ratusan MB | Channel masih `single` dengan `LOG_LEVEL=debug`, cron `log:truncate` tidak jalan, atau rangkaian PHPUnit ikut menulis ke `laravel.log` | Jalankan `php artisan log:truncate` untuk mengosongkan isi tanpa merusak izin file; pastikan cron `schedule:run` aktif di server; di production pertimbangkan `LOG_CHANNEL=daily` + `LOG_LEVEL=warning` dan arahkan log PHPUnit ke `null` |
| Muncul error `SQLSTATE[HY000] [2002]` pada `cache_locks` di `laravel.log` saat scheduler jalan | Sembilan jadwal di `routes/console.php` memakai `->withoutOverlapping()`, yang menyimpan lock di cache default (`database`), sementara layanan MySQL sedang mati | Nyalakan layanan MySQL di XAMPP atau cek kredensial DB di `.env`; jika suatu saat ingin memisahkan lock dari DB, ubah `CACHE_STORE` sesuai infrastruktur yang aktif |
| Folder `storage/app/public/nota_pengeluaran/` terus bertambah file `.jpg` 0 byte setelah menjalankan `php artisan test` | `BusinessPolicyEnforcementTest::test_tenant_checkout_with_deposit_deduction_and_expense_recording()` mengirim file palsu tanpa memanggil `Storage::fake('public')` | Panggil `Storage::fake('public')` di awal test tersebut lalu hapus file `.jpg` 0 byte sisa pengujian sebelumnya |
| Perintah `php artisan pail` gagal dan mencatat `The [pcntl] extension is required to run Pail` di `laravel.log` | Ekstensi PHP `pcntl` tidak tersedia di PHP Windows (XAMPP/Laragon) | Di Windows baca log langsung lewat PowerShell (`Get-Content storage/logs/laravel.log -Wait -Tail 50`) ketimbang `php artisan pail` |
