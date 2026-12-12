# Panduan folder `config/` Asri Boarding House

Folder `config/` di proyek Laravel 12 ini berisi 14 file PHP yang mengatur cara aplikasi jalan, mulai dari koneksi database dan sesi login sampai aturan DP reservasi, konten default landing page, dan kredensial layanan luar. Semua file di sini mengembalikan array PHP biasa, dan seluruh pembacaan `.env` di proyek ini terpusat penuh di dalam folder ini. Tidak ada satu pun pemanggilan `env()` di luar `config/`, jadi konfigurasi aman di-cache saat aplikasi masuk server produksi.

Kalau kamu baru pertama kali buka repositori ini, 14 file tersebut terbagi jadi tiga kelompok: 4 file buatan tim sendiri untuk kebutuhan bisnis dan integrasi proyek, 5 file bawaan Laravel yang sudah ditambah atau diubah sebagian opsinya, dan 5 file bawaan Laravel yang masih standar.

## Daftar isi folder `config/`

```text
config/
├── app.php           (bawaan, dimodifikasi) Identitas aplikasi, URL dasar, enkripsi, dan timezone WIB
├── auth.php          (bawaan, dimodifikasi) Guard login, reset password, dan daftar path redirect terlarang
├── cache.php         (bawaan standar)       Store cache aplikasi dan prefix key
├── database.php      (bawaan standar)       Koneksi SQLite/MySQL/PostgreSQL, migrasi, dan Redis
├── filesystems.php   (bawaan standar)       Disk penyimpanan lokal, publik, S3, dan symlink storage
├── fonnte.php        (kustom proyek)        Token dan parameter HTTP gateway WhatsApp Fonnte
├── logging.php       (bawaan standar)       Channel log Monolog dan lokasi file laravel.log
├── mail.php          (bawaan, dimodifikasi) Mailer SMTP/log, enkripsi TLS, dan alamat pengirim default
├── midtrans.php      (kustom proyek)        Key Midtrans, mode sandbox/produksi, URL Snap, dan fallback sync
├── queue.php         (bawaan, dimodifikasi) Antrean database, after_commit, retry job, dan stagger delay
├── reservasi.php     (kustom proyek)        Persentase DP, batas durasi sewa, WA admin, expiry, dan foto fallback
├── services.php      (bawaan, dimodifikasi) Google OAuth, kontak WA owner, dan batas rate limit guest chat
├── session.php       (bawaan standar)       Driver session, durasi login, dan kebijakan keamanan cookie
└── settings.php      (kustom proyek)        Nilai fallback CMS landing page, promo, rekening, dan Tentang Kami
```

## Konfigurasi kustom proyek

Empat file ini paling sering disentuh saat ada perubahan aturan bisnis, tampilan awal, atau integrasi pihak ketiga.

### `config/midtrans.php`

File ini memegang seluruh setelan payment gateway Midtrans, baik untuk pembayaran DP/pelunasan reservasi maupun tagihan bulanan penyewa.

| Key | Sumber `.env` | Fallback | Fungsi |
| --- | --- | --- | --- |
| `server_key` | `MIDTRANS_SERVER_KEY` | `null` | Autentikasi HTTP Basic ke Snap API dan verifikasi signature webhook SHA-512 |
| `client_key` | `MIDTRANS_CLIENT_KEY` | `null` | Key publik yang dipasang pada atribut `data-client-key` script Snap.js di browser |
| `is_production` | `MIDTRANS_IS_PRODUCTION` | `false` | Saklar pemilih endpoint sandbox atau production |
| `base_url` | `MIDTRANS_BASE_URL` | `app.midtrans.com/v2` atau `api.sandbox.midtrans.com/v2` | URL dasar API v2 Midtrans (lihat catatan di bagian bawah) |
| `snap_url` | `MIDTRANS_SNAP_URL` | `app.midtrans.com/snap/snap.js` atau versi sandbox | URL script popup pembayaran Snap di halaman Blade |
| `sync_fallback_enabled` | `MIDTRANS_SYNC_FALLBACK_ENABLED` | `true` | Mengaktifkan pengecekan status langsung ke API Midtrans saat webhook belum masuk |

Pemakaiannya tersebar dari sisi backend sampai halaman pembayaran. `App\Services\MidtransService` membaca `server_key` dan `is_production` untuk meminta Snap Token ke endpoint `/snap/v1/transactions`. Saat Midtrans menembak webhook ke `/api/midtrans/callback` atau `/api/midtrans/callback-reservasi` (terdaftar di `routes/api.php`), middleware `App\Http\Middleware\VerifyMidtransSignature`, `MidtransCallbackController`, dan `MidtransReservasiCallbackController` memakai `server_key` untuk menghitung ulang hash SHA-512 dan membandingkannya dengan `hash_equals()`.

Di sisi penyewa, `App\Http\Controllers\Penyewa\ReservasiController::show()` mengecek `sync_fallback_enabled`. Kalau reservasi masih `pending` dan fitur ini aktif, controller langsung bertanya ke endpoint status Midtrans (`/v2/{order_id}/status`) dengan timeout 5 detik supaya status pembayaran tetap sinkron walau webhook telat atau terputus di lokal. Kalau kamu sedang mengetes alur webhook murni, ubah `MIDTRANS_SYNC_FALLBACK_ENABLED=false` di `.env` agar fallback ini diam dulu. Sementara di tampilan, `resources/views/penyewa/dashboard.blade.php` dan `resources/views/penyewa/tagihan/show.blade.php` memuat script dari `config('midtrans.snap_url')` beserta `config('midtrans.client_key')`, sedangkan `resources/views/reservasi/show.blade.php` memilih URL `snap.js` sendiri berdasarkan `config('midtrans.is_production')`.

### `config/fonnte.php`

Isinya cuma empat key: `token` (`FONNTE_TOKEN`), `url` (default `https://api.fonnte.com/send`), `timeout` (default `15` detik), dan `connect_timeout` (default `5` detik).

File ini dipakai oleh `App\Services\FonnteService::kirimPesan()` sebagai jembatan pengiriman notifikasi WhatsApp untuk tagihan, denda, pengingat jatuh tempo, reservasi, sampai pesan selamat datang penyewa baru. Nilai `fonnte.token` dikirim di header `Authorization`. Ada pengaman lokal yang berguna di dalam service itu: kalau aplikasi tidak sedang berjalan di environment `testing`, lalu `fonnte.token` kosong atau masih berisi placeholder `'fonnte-token'`, pengiriman otomatis masuk mode dry-run. Pesan hanya ditulis ke `storage/logs/laravel.log` dan method tetap mengembalikan `true` agar alur antrean tidak dianggap gagal saat pengembangan lokal.

Saat ini `FonnteService.php` baru membaca `config('fonnte.token')`. Endpoint `https://api.fonnte.com/send`, `timeout(5)`, dan `connectTimeout(3)` masih ditulis langsung di dalam service, jadi mengubah `FONNTE_URL`, `FONNTE_TIMEOUT`, atau `FONNTE_CONNECT_TIMEOUT` di `.env` belum berpengaruh sebelum service tersebut ikut membaca ketiga key itu.

### `config/reservasi.php`

Semua angka aturan main booking dan tampilan kamar dikumpulkan di sini agar tidak tercecer sebagai angka mati di controller maupun model.

- `dp_percentage` (`RESERVASI_DP_PERCENTAGE`, default `0.30`): menentukan porsi minimal uang muka 30% dari total sewa. Dibaca oleh `App\Models\Kamar::kalkulasiMinimalDp()` dan `App\Services\ReservasiService::hitungHarga()`.
- `min_durasi` dan `max_durasi`: batas bawah dan batas atas lama sewa per tipe, yaitu harian `1` sampai `30` hari, mingguan `1` sampai `8` minggu, dan bulanan `1` sampai `12` bulan. Dipakai untuk validasi di `StoreReservasiRequest`, `StorePenyewaRequest`, `UpdatePenyewaRequest`, kalkulasi harga di `Public\LandingController::hitungHarga()`, validasi paket promo di `Admin\SettingController`, serta batas input JavaScript di `resources/views/admin/settings/index.blade.php`.
- `admin_wa` (`ADMIN_WA_NUMBER`, fallback `62895330031313`): nomor WhatsApp tujuan saat `NotifikasiService` mengabarkan reservasi baru ke admin. Nomor ini juga menjadi cadangan bagi tombol WhatsApp di `LayoutSettingComposer`, `LandingController`, `landing/show.blade.php`, `layouts/landing.blade.php`, `components/landing/cta-whatsapp.blade.php`, dan `components/landing/kamar-card.blade.php` kalau pengaturan `contact_whatsapp` di database sedang kosong.
- `expire_hours` (`RESERVASI_EXPIRE_HOURS`, default `24`): batas jam sebelum reservasi berstatus `pending` dibatalkan otomatis. Dibaca oleh command `App\Console\Commands\CancelExpiredReservations` (`reservasi:cancel-expired`) yang dijadwalkan berjalan tiap jam di `routes/console.php`.
- `fallback_images`: tiga URL gambar Unsplash untuk tipe kamar `vip`, `deluxe`, dan `standar` (bisa ditimpa lewat `FALLBACK_IMG_VIP`, `FALLBACK_IMG_DELUXE`, `FALLBACK_IMG_STANDAR`). Accessor `Kamar::getFotoUrlAttribute()` mengambil gambar dari sini kalau kamar belum punya foto unggahan di storage.

### `config/settings.php`

File `config/settings.php` menyimpan nilai bawaan sekaligus daftar key yang sah untuk CMS landing page dan profil kost. Seluruh isinya berada di bawah key `defaults`, mencakup branding (`logo_text`, `logo_icon`), bagian hero (`hero_tagline`, `hero_title`, `hero_description`, `hero_image`), info kontak dan embed Google Maps (`contact_address`, `contact_whatsapp`, `contact_email`, `google_maps_url`, `google_maps_embed`), rekening transfer (`bank_name`, `bank_account_number`, `bank_account_owner`), serta `durasi_sewa_default` (default `'12'` bulan).

Bagian promo dan Tentang Kami sengaja disimpan dalam dua bentuk. Bentuk flat (`promo_pkg1_name` sampai `promo_pkg3_desc`, `promo_section_title`, `promo_section_subtitle`, `about_title`, `about_description`, `about_visi`, `about_misi_1` sampai `about_misi_4`) dipakai untuk kompatibilitas langsung dengan baris key-value di tabel `settings` dan form admin. Bentuk terstruktur (`promo_section` dan `about`) menyediakan susunan array bertingkat sebagai fallback jika data flat belum diisi.

Kode proyek memanfaatkan file ini di dua tempat. Di `App\Models\Setting::booted()`, seluruh isi `config('settings.defaults')` disalin ke properti statis `Setting::$defaults`, lalu `Admin\SettingController::update()` mengiterasi `array_keys(Setting::$defaults)` sebagai daftar putih saat menyimpan form pengaturan. Kalau kamu menambah input baru di halaman pengaturan admin tanpa mendaftarkan key-nya di `config/settings.php`, input itu akan dilewati begitu saja saat disubmit. Selain jadi daftar putih, file ini juga dipakai sebagai lapis cadangan terakhir oleh `Setting::get()`, `Setting::getDiscountForDuration()`, `LayoutSettingComposer`, `PenyewaObserver::creating()` (untuk `durasi_sewa_default`), dan `resources/views/landing/index.blade.php`.

## File bawaan Laravel dengan modifikasi proyek

Lima file bawaan ini tetap membawa struktur asli Laravel 12, tetapi tim sudah menambahkan beberapa key kustom dan mengubah nilai default tertentu supaya cocok dengan kebutuhan operasional Asri Boarding House.

### `config/app.php`

File ini memegang identitas aplikasi, mode lingkungan, URL root, lokal bahasa, enkripsi, dan mode maintenance. Satu penyesuaian penting di sini ada di baris `timezone`: bawaan Laravel yang aslinya `UTC` sudah diganti menjadi `env('APP_TIMEZONE', 'Asia/Jakarta')` supaya seluruh pencatatan tanggal tagihan, jatuh tempo, dan denda otomatis mengikuti WIB.

Pemakaian key utamanya cukup menyebar:
- `app.name` dipakai pada judul halaman (`welcome.blade.php`, `layouts/app.blade.php`), teks default `components/wa-float-button.blade.php`, dan subjek email reset password di `BaseResetPasswordNotification`.
- `app.url` menjadi dasar pembuatan tautan penuh di dalam pesan WA (`NotificationTemplateBuilder`), link dashboard/nota/tagihan pada email (`NotifikasiService`), serta header `X-Override-Notification` di `MidtransService` supaya webhook Midtrans diarahkan ke `/api/midtrans/callback` dan `/api/midtrans/callback-reservasi`.
- `app.env` dan `app.debug` dibaca framework dan dicek lewat `app()->environment()` oleh `FonnteService`, `QueueConfiguration`, serta command diagnostik `CheckSystemHealthCommand` (`abh:check-status`).
- `app.key`, `app.cipher` (`AES-256-CBC`), dan `app.previous_keys` dipakai layanan enkripsi cookie, session, dan payload terenkripsi Laravel. Pengecualiannya ada di `bootstrap/app.php`: cookie `guest_chat_token` dibiarkan tidak terenkripsi agar bisa dibaca konsisten di sesi live chat pengunjung.

### `config/auth.php`

Urusan login dan reset password diatur lewat guard default `web` (berbasis `session`), provider pengguna Eloquent (`App\Models\User`), masa berlaku token reset password `60` menit dengan throttle `60` detik di tabel `password_reset_tokens`, serta batas waktu konfirmasi password `10800` detik (3 jam). Di `BaseResetPasswordNotification`, nilai `auth.passwords.users.expire` dibaca langsung agar durasi kedaluwarsa link yang tertulis di email selalu cocok dengan aturan broker.

Tambahan kustom proyek berada di bagian paling bawah lewat key `excluded_intended_paths`, berisi enam pola path: `/login`, `/register`, `/forgot-password`, `/reset-password`, `/auth/`, dan `/logout`. Trait `App\Traits\HandlesReservationSession` (dipasang di `ReservasiAuthController` dan `SocialiteController`) membaca daftar ini saat menyimpan `url.intended` ke session, supaya setelah login pengguna tidak pernah dilempar balik ke halaman autentikasi sendiri.

### `config/mail.php`

Di file ini tersedia definisi mailer `smtp`, `ses`, `postmark`, `resend`, `sendmail`, `log`, `array`, `failover`, dan `roundrobin`, lengkap dengan alamat pengirim global (`from.address` dan `from.name`). Default di dalam file adalah `log`, sedangkan di `.env` proyek diaktifkan sebagai `smtp`. Penyesuaian kecil proyek ada pada blok `mailers.smtp` yang menambahkan `'encryption' => env('MAIL_ENCRYPTION', 'tls')` agar kompatibel dengan variabel enkripsi SMTP klasik selain `MAIL_SCHEME`.

Seluruh pengiriman email lewat `NotifikasiService` (`Mail::to(...)->send(...)`) memakai konfigurasi ini bersama dua Mailable, `App\Mail\TagihanBulanMail` dan `App\Mail\NotificationMail`. Email reset password dari `BaseResetPasswordNotification` beserta turunannya untuk admin dan penyewa juga lewat jalur yang sama.

### `config/queue.php`

Antrean background proyek ini berjalan di atas koneksi default `database` (tabel `jobs`), ditemani tabel `job_batches` untuk batch dan `failed_jobs` (driver `database-uuids`) untuk job yang gagal. Ada beberapa ubahan dan blok tambahan proyek di sini.

Pada koneksi `database`, `beanstalkd`, `sqs`, dan `redis`, opsi `after_commit` diganti ke `env('QUEUE_AFTER_COMMIT', true)` dengan default `true` (bawaan Laravel aslinya `false`). Tujuannya mencegah race condition: saat `AdminPenyewaService`, `TransisiPenyewaService`, atau `ReservasiService` melempar event di dalam `DB::transaction()`, queue worker baru akan melihat dan mengeksekusi job setelah transaksi database benar-benar selesai di-commit.

Di bagian bawah file ada blok kustom `queue.jobs` yang menyimpan `tries` (`QUEUE_JOBS_TRIES`, default `3`), `timeout` (`QUEUE_JOBS_TIMEOUT`, default `60` detik), dan `backoff` (`QUEUE_JOBS_BACKOFF`, default `[30, 60, 120]` detik). Trait `App\Jobs\Traits\QueueConfiguration` membaca ketiga nilai ini untuk semua 8 job notifikasi (`KirimNotifikasiTagihanJob`, `KirimNotifikasiPembayaranJob`, `KirimReminderJatuhTempoJob`, `KirimNotifikasiWaliJob`, `KirimWelcomeMessageJob`, `KirimNotifikasiAdminReservasiJob`, `KirimNotifikasiUserReservasiJob`, dan `KirimNotifikasiKustomJob`). Saat unit test berjalan, trait ini otomatis menurunkan `backoff()` ke `0` supaya test tidak tertahan waktu tunggu. Sementara itu, `TagihanBulanMail` dan `NotificationMail` juga mengimplementasikan `ShouldQueue`, tapi keduanya memasang `$tries = 3` dan `$backoff = 30` langsung di class tanpa memakai trait `QueueConfiguration`.

Tepat di bawahnya, blok `queue.stagger` mengatur `step` (`QUEUE_STAGGER_STEP`, default `3` detik), `max_delay` (`QUEUE_STAGGER_MAX_DELAY`, default `1800` detik atau 30 menit), dan `reset_threshold` (`QUEUE_STAGGER_RESET_THRESHOLD`, default `5.0` detik). Trait `App\Listeners\Traits\StaggersJobs` memakainya pada empat listener (`HandleTagihanDibuat`, `HandleReminderPenyewa`, `HandleDendaDikenakan`, dan `HandleNotifikasiWali`). Saat cron penagihan bulanan menghasilkan banyak tagihan sekaligus, jeda pengiriman WA dan email dibagi bertahap (0 detik, 3 detik, 6 detik, dan seterusnya) agar server SMTP maupun API Fonnte tidak dibanjiri request serentak.

### `config/services.php`

Selain placeholder bawaan Laravel (`postmark`, `resend`, `ses`, `slack`) yang belum dipakai, file ini memuat tiga integrasi kustom proyek:

| Key | Sumber `.env` | Fallback | Pemakaian di kode |
| --- | --- | --- | --- |
| `google.client_id`, `client_secret`, `redirect` | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `APP_URL` | `redirect` otomatis ke `{APP_URL}/auth/google/callback` | Dibaca otomatis oleh `laravel/socialite` lewat `SocialiteController` pada rute `/auth/google` dan `/auth/google/callback` di `routes/web.php` |
| `whatsapp.owner_number`, `owner_name`, serta `wa_owner`, `wa_owner_name` | `WA_OWNER_NUMBER`, `ADMIN_WA_NUMBER`, `WA_OWNER_NAME` | `62895330031313` dan `Admin Asri Boarding House` | `services.wa_owner` dipakai sebagai fallback nomor WA CS di `resources/views/penyewa/dashboard-pending.blade.php` dan `resources/views/penyewa/tagihan/show.blade.php` (sementara `services.whatsapp.*` dan `services.wa_owner_name` baru disiapkan dan belum dipanggil langsung) |
| `chat.guest_limit` | `CHAT_GUEST_LIMIT` | `30` | Dibaca `AppServiceProvider::registerRateLimiters()` untuk rate limiter `guest_chat_limiter` (request per menit per hash SHA-256 token atau IP) yang menjaga rute `/api/guest-chat/messages` dan `/api/guest-chat/send` di `routes/api.php` |

## File bawaan Laravel standar

Lima file ini masih sama persis seperti bawaan Laravel 12, tapi hampir semua request harian dan jadwal cron bergantung ke sini.

### `config/database.php`

Di dalam file ini ada definisi koneksi `sqlite`, `mysql`, `mariadb`, `pgsql`, `sqlsrv`, tabel `migrations`, plus konfigurasi `redis` (`default` di DB 0 dan `cache` di DB 1). Default koneksi di dalam file adalah `sqlite`, namun `.env` proyek memindahkan koneksi aktif ke `mysql`, sedangkan `phpunit.xml` mengembalikannya ke `sqlite` dengan database `:memory:` agar seluruh test berjalan cepat tanpa menyentuh database XAMPP.

Semua 21 model Eloquent, blok transaksi `DB::transaction()` beserta `lockForUpdate()`, serta tabel infrastruktur (`sessions`, `cache`, `jobs`, `failed_jobs`, `job_batches`) bergantung pada file ini. `App\Services\DashboardAnalyticsService` juga mengecek driver database aktif karena beberapa kueri agregasi bulanan memakai cabang SQL berbeda antara MySQL (`YEAR`/`MONTH`) dan SQLite (`strftime`).

### `config/session.php`

Penyimpanan sesi login dan flash data memakai driver `database` (tabel `sessions`) dengan masa aktif idle `120` menit (`SESSION_LIFETIME`), `expire_on_close = false`, `encrypt = false`, `http_only = true`, `same_site = lax`, serta `secure` yang dikendalikan lewat `SESSION_SECURE_COOKIE`. Nama cookie otomatis dibentuk dari `Str::slug(env('APP_NAME', 'laravel')) . '-session'` kecuali ditimpa `SESSION_COOKIE`.

Selain dipakai guard `web`, `HandlesReservationSession` (menyimpan pilihan tipe sewa, durasi, dan `url.intended`), serta `SocialiteController` (menyimpan asal portal `socialite_login_from`), file ini dibaca langsung oleh command `App\Console\Commands\DatabaseSessionCleanup` (`session:cleanup`). Command tersebut dijadwalkan setiap hari pukul 01:30 WIB di `routes/console.php` untuk menyapu baris kedaluwarsa di tabel `config('session.table', 'sessions')` memakai batas `config('session.lifetime') * 60` bila driver aktifnya `database`.

### `config/cache.php`

Store bawaan cache mengarah ke `database` (tabel `cache` dengan dukungan lock), meski driver lain seperti `array`, `file`, `memcached`, `redis`, `dynamodb`, `octane`, dan `failover` tetap tersedia. Prefix setiap key cache dibentuk dari `CACHE_PREFIX` atau `Str::slug(env('APP_NAME', 'laravel')) . '-cache-'`.

Lapisan cache di proyek ini bekerja cukup padat:
- `Setting::get()` menyimpan nilai CMS dengan key `setting:{key}` selama 24 jam (86400 detik), dan dibersihkan otomatis oleh `SettingObserver` maupun hook model `Setting`.
- `Public\LandingController` menyimpan daftar kamar (`kamar_aktif_landing`) dan fasilitas (`fasilitas_aktif_landing`), yang dihapus oleh `KamarObserver`, `FasilitasObserver`, `Admin\KamarController`, dan `Admin\FasilitasController` (beserta `fasilitas_all`).
- `Api\SnapTokenController` menyimpan token Midtrans sementara agar timer 24 jam pembayaran tidak ter-reset setiap kali user me-refresh halaman.
- `Api\ChatController` men-cache status reservasi (`reservasi_status_{id}`, 60 detik; dihapus oleh `Reservasi::booted()`), sementara `Api\GuestChatApiController` dan `Admin\GuestChatController` men-cache status serta isi pesan live chat publik selama 8 detik untuk menahan lonjakan polling.
- Seluruh rate limiter (`guest_chat_limiter` di `AppServiceProvider`, `throttle:5,1`, `throttle:15,1`, dan lainnya) memakai store cache default ini untuk menghitung jatah request.

### `config/filesystems.php`

Ada tiga disk yang terdaftar di file ini: `local` (root di `storage/app/private`, dipakai kalau `FILESYSTEM_DISK` dibiarkan default), `public` (root di `storage/app/public` dengan URL dasar `{APP_URL}/storage`), dan `s3`. Bagian `links` memetakan symlink `public/storage` ke `storage/app/public` saat kamu menjalankan `php artisan storage:link`.

Seluruh fitur unggah file di aplikasi ini menulis langsung ke disk `public` memakai `->store(..., 'public')` dan menghapus file lama lewat `Storage::disk('public')->delete(...)`. Persebaran foldernya: `kamar/` (`Admin\KamarController`), `galleries/` (`Admin\GalleryController`), `reviews/` (`Admin\CustomerReviewController`), `nota_pengeluaran/` (`Admin\PengeluaranController` dan `Admin\PenyewaController`), `settings/` (`Admin\SettingController` untuk gambar hero), serta `keluhan/` (`Penyewa\KeluhanController`).

### `config/logging.php`

Laravel memakai Monolog lewat channel default `stack` yang meneruskan log ke channel `single` di `storage/logs/laravel.log` pada level `debug`. Pilihan lain seperti `daily` (retensi default 14 hari), `slack`, `papertrail`, `stderr`, `syslog`, `errorlog`, `null`, dan `emergency` sudah siap dipakai lewat variabel `LOG_CHANNEL` atau `LOG_STACK`.

Semua error dan jejak diagnostik dari `MidtransCallbackController`, `VerifyMidtransSignature`, `FonnteService` (termasuk output mode dry-run), `SocialiteController`, serta callback `onSuccess`/`onFailure` di `routes/console.php` bermuara ke sini. Karena default-nya memakai satu file tunggal (`laravel.log`), proyek menambahkan command mingguan `App\Console\Commands\TruncateLogFile` (`log:truncate`) di `routes/console.php` untuk mengosongkan isi file tanpa menghapus file fisiknya.

## Hubungan antar-file dan alur pembacaan

File-file di dalam `config/` tidak pernah memanggil `config()` satu sama lain secara langsung, karena saat proses bootstrapping berlangsung array konfigurasinya baru saja sedang disusun. Keterhubungan antar-file justru muncul lewat dua jalur: pemakaian variabel `.env` yang sama di beberapa file sekaligus, dan ketergantungan layanan saat aplikasi berjalan.

### Variabel `.env` yang memengaruhi lebih dari satu file

| Variabel `.env` | File config yang membaca | Dampak kalau nilainya diubah |
| --- | --- | --- |
| `APP_NAME` | `app.php`, `cache.php`, `database.php` (Redis), `logging.php` (Slack), `mail.php` (`from.name`), `session.php` (`cookie`) | Nama cookie session dan prefix cache ikut berubah; user yang sedang login akan ter-logout dan cache lama tidak terbaca lagi |
| `APP_URL` | `app.php`, `filesystems.php` (`disks.public.url`), `mail.php` (`smtp.local_domain`), `services.php` (`google.redirect`) | Mengubah URL callback Google OAuth, URL publik `/storage`, link di WA/Email, serta URL webhook `X-Override-Notification` ke Midtrans |
| `ADMIN_WA_NUMBER` | `reservasi.php` (`admin_wa`), `settings.php` (`contact_whatsapp`), `services.php` (fallback `whatsapp.owner_number` dan `wa_owner`) | Menjadi nomor fallback bersama di notifikasi admin, landing page, dan portal penyewa kalau `WA_OWNER_NUMBER` dan tabel `settings` kosong |
| `DB_CONNECTION` | `database.php`, `queue.php` (`batching` dan `failed`), serta secara tidak langsung `cache.php` dan `session.php` | Mengganti mesin database utama sekaligus tempat penyimpanan tabel session, cache, antrean, dan failed jobs saat koneksi khusus tidak diisi |
| `AWS_*` | `filesystems.php` (`s3`), `queue.php` (`sqs`), `cache.php` (`dynamodb`), `services.php` (`ses`) | Kredensial AWS tunggal yang dibagi untuk layanan cloud jika suatu saat proyek berpindah dari lokal/MySQL |

### Ketergantungan saat aplikasi berjalan

Dalam konfigurasi harian proyek ini, `database.php` menopang tiga komponen lain sekaligus karena `SESSION_DRIVER`, `CACHE_STORE`, dan `QUEUE_CONNECTION` sama-sama memakai driver `database`. Kalau server MySQL down, data kamar dan tagihan langsung berhenti bersamaan dengan sesi login, rate limiter, cache CMS, dan antrean notifikasi.

Di jalur konten dan kontak publik, `settings.php`, `reservasi.php`, `cache.php`, dan `database.php` membentuk rantai fallback empat tahap. Saat `LayoutSettingComposer` (didaftarkan di `AppServiceProvider::registerViewComposers()` untuk 9 pola view Blade) meminta data seperti nomor WA atau judul hero, `Setting::get()` mengecek memori per-request dulu (`$requestCache`), lalu Laravel Cache (`setting:{key}`), lalu tabel `settings` di MySQL, dan baru jatuh ke `config/settings.php` (atau `config/reservasi.php` khusus nomor WA).

Di jalur notifikasi, `queue.php`, `fonnte.php`, `mail.php`, dan `app.php` bekerja berurutan. Saat sebuah event terpicu (misalnya tagihan bulanan baru), listener membaca `queue.stagger` untuk memberi jeda antar-job, transaksi DB menunggu commit karena `queue.connections.database.after_commit` bernilai `true`, lalu worker menjalankan job sesuai batas `queue.jobs` (`tries`, `timeout`, `backoff`). Di dalam job, `NotifikasiService` menembak WhatsApp memakai `fonnte.token` dan mengirim email memakai `mail.mailers.smtp`, sambil merangkai tautan menuju portal dari `app.url`.

### Diagram alur pembacaan dan pemetaan konfigurasi

```mermaid
flowchart TD
    ENV[".env atau env server / phpunit.xml"] --> BOOT{"Config sudah di-cache?"}

    BOOT -- "Tidak (lokal / testing)" --> CFGFILES["14 file di config/*.php"]
    CFGFILES --> REPO["Config Repository di memori"]

    BOOT -- "Ya (production: config:cache)" --> CACHEFILE["bootstrap/cache/config.php"]
    CACHEFILE --> REPO

    REPO --> CORE["Infrastruktur inti: database, session, cache, queue, logging, filesystems"]
    REPO --> AUTH["Autentikasi: auth.php + services.google"]
    REPO --> BIZ["Aturan & konten: reservasi.php + settings.php"]
    REPO --> EXT["Gateway eksternal: midtrans.php, fonnte.php, mail.php"]

    CORE --> DB[("MySQL / SQLite: tabel bisnis, sessions, cache, jobs")]
    CORE --> DISK["storage/app/public & storage/logs/laravel.log"]

    AUTH --> SOCIALITE["SocialiteController -> Google OAuth"]
    AUTH --> TRAITAUTH["HandlesReservationSession & PortalRedirectResolver"]

    BIZ --> CMS["Model Setting + LayoutSettingComposer -> Blade Views"]
    BIZ --> RULES["Kamar, ReservasiService, FormRequest, CancelExpiredReservations"]

    EXT --> MIDTRANS["MidtransService, VerifyMidtransSignature, Snap.js -> Midtrans API"]
    EXT --> NOTIF["Queue Worker + NotifikasiService -> Fonnte WA & SMTP Mail"]
```

Saat `bootstrap/cache/config.php` ada, Laravel langsung memuat satu array PHP hasil kompilasi dan melewati pembacaan `.env` beserta 14 file di `config/*.php`. Itu sebabnya edit `.env` tidak akan langsung masuk sebelum cache-nya diperbarui atau dihapus.

## Pengaturan sensitif, perbedaan environment, dan caching

### Cara proyek menjaga kredensial tetap aman

Seluruh nilai rahasia (`APP_KEY`, `DB_PASSWORD`, `MIDTRANS_SERVER_KEY`, `MIDTRANS_CLIENT_KEY`, `FONNTE_TOKEN`, `GOOGLE_CLIENT_SECRET`, `MAIL_PASSWORD`) tidak pernah ditulis langsung di dalam folder `config/`. Setiap key menarik nilainya dari `env()` dengan fallback `null` atau nilai aman untuk mesin lokal. File `.env`, `.env.backup`, dan `.env.production` sudah tercatat di `.gitignore` agar kredensial tidak ikut terdorong ke repositori Git.

Nilai fallback di folder `config/` juga dipilih condong ke sisi aman seandainya variabel `.env` lupa diisi:
- `app.debug` default `false` supaya stack trace dan isi variabel tidak bocor ke browser publik.
- `midtrans.is_production` default `false` sehingga transaksi tidak sengaja masuk lingkungan pembayaran asli.
- `mail.default` default `log`, jadi aplikasi tidak mendadak mengirim email keluar kalau konfigurasi SMTP belum dipasang.
- `fonnte.token` yang kosong otomatis mengaktifkan mode dry-run di `FonnteService` (bukan mengirim pesan nyasar), sementara `midtrans.server_key` yang kosong langsung ditolak HTTP `500` oleh `VerifyMidtransSignature` agar webhook palsu tidak bisa lolos.
- Cookie session membawa `http_only = true` (tidak bisa dibaca JavaScript) dan `same_site = lax` untuk meredam CSRF.
- Di `bootstrap/app.php`, pengecualian validasi CSRF hanya dibuka untuk dua endpoint webhook Midtrans (`api/midtrans/callback` dan `api/midtrans/callback-reservasi`), yang keduanya dilindungi verifikasi tanda tangan SHA-512 di middleware maupun controller.

### Perbedaan pengaturan lokal, testing, dan production

Saat aplikasi pindah dari laptop lokal ke server live, variabel berikut yang paling sering berubah:

| Variabel | Lokal (XAMPP) | Testing (`phpunit.xml`) | Production |
| --- | --- | --- | --- |
| `APP_ENV` | `local` | `testing` | `production` |
| `APP_DEBUG` | `true` | `true` / `false` | `false` (wajib) |
| `APP_URL` | `http://localhost:8000` atau URL tunnel (ngrok) saat tes webhook/OAuth | `http://localhost` | `https://domain-resmi` (harus cocok dengan Google Console dan Midtrans) |
| `DB_CONNECTION` | `mysql` | `sqlite` (`:memory:`) | `mysql` (user DB dengan hak terbatas, password kuat) |
| `CACHE_STORE` & `SESSION_DRIVER` | `database` | `array` | `database` (atau `redis` jika trafik naik) |
| `QUEUE_CONNECTION` | `database` (jalankan `composer run dev` atau `queue:listen`) | `sync` | `database` (dijaga proses daemon seperti Supervisor) |
| `SESSION_SECURE_COOKIE` | kosong / `false` (HTTP lokal) | tidak relevan | `true` (wajib saat sudah HTTPS) |
| `MAIL_MAILER` | `log` atau Mailtrap | `array` | `smtp` dengan kredensial resmi |
| `MIDTRANS_IS_PRODUCTION` | `false` (Sandbox) | `false` | `true` (ganti `SERVER_KEY` dan `CLIENT_KEY` ke pasangan Production) |
| `MIDTRANS_SYNC_FALLBACK_ENABLED` | `true` (atau `false` saat menguji webhook murni) | sesuai test | `true` |
| `FONNTE_TOKEN` | kosong / `fonnte-token` agar dry-run ke log | di-mock di test | token produksi Fonnte |
| `LOG_CHANNEL` & `LOG_LEVEL` | `stack` (`single`) + `debug` | `stack` | `daily` atau `single` + `warning`/`error` |

Perhatian ekstra buat `APP_URL` dan `MIDTRANS_IS_PRODUCTION`: jangan mencampur `MIDTRANS_IS_PRODUCTION=true` dengan key sandbox (atau sebaliknya), karena Snap Token akan langsung ditolak API Midtrans. Begitu juga saat mengetes Google OAuth atau webhook Midtrans di lokal, `APP_URL` harus sama persis dengan domain publik yang didaftarkan di Google Cloud Console karena `config/services.php` merakit URL `google.redirect` langsung dari `APP_URL`.

### Aturan main saat mengubah config dan melakukan `config:cache`

Menjalankan `php artisan config:cache` menggabungkan seluruh 14 file konfigurasi ke satu file `bootstrap/cache/config.php` sehingga aplikasi tidak perlu mem-parsing `.env` pada tiap request. Ini menguntungkan di production, tapi punya beberapa jebakan klasik kalau tidak hati-hati:

1. Di lingkungan lokal, biarkan config tidak di-cache. Kalau suatu saat kamu pernah menjalankan `config:cache` di lokal lalu edit `.env` dan merasa perubahannya tidak masuk, jalankan `php artisan config:clear`.
2. Jangan pernah menulis `env()` di luar folder `config/` (misalnya di controller, model, service, atau Blade). Begitu `bootstrap/cache/config.php` aktif, `env()` di luar `config/` selalu mengembalikan `null`. Selalu baca lewat `config('nama_file.key')`.
3. Di server production, setiap kali kamu mengubah `.env` atau men-deploy perubahan di folder `config/`, jalankan ulang `php artisan config:cache` (atau `php artisan optimize`). Setelah itu, jalankan juga `php artisan queue:restart` karena queue worker yang berjalan lama di background masih menyimpan nilai konfigurasi lama di memorinya sampai prosesnya di-restart.
4. Sebelum menjalankan unit test, pastikan tidak ada cache config yang nyangkut; script `composer test` di `composer.json` sudah otomatis memanggil `php artisan config:clear` sebelum `php artisan test` agar override di `phpunit.xml` tidak tertimpa cache.
5. Proyek ini sudah menyediakan command diagnostik `php artisan abh:check-status` (`App\Console\Commands\CheckSystemHealthCommand`). Jalankan perintah ini kapan saja untuk mengecek apakah status cache config dan route sudah cocok dengan environment aktif (memperingatkan jika cache aktif di `local` atau justru mati di `production`).

### Beberapa ketidaksinkronan kecil di kode saat ini

Ada lima ketidaksinkronan kecil di kode sekarang yang layak masuk daftar beres-beres tim supaya tidak bikin bingung nanti:

1. File `.env.example` masih berisi template bawaan Laravel dan belum mencantumkan variabel kustom proyek (`MIDTRANS_*`, `FONNTE_TOKEN`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `ADMIN_WA_NUMBER`, `WA_OWNER_NUMBER`, `WA_OWNER_NAME`, `RESERVASI_DP_PERCENTAGE`, `RESERVASI_EXPIRE_HOURS`, `APP_TIMEZONE`, `MAIL_ENCRYPTION`, `SESSION_SECURE_COOKIE`). Menambahkannya ke `.env.example` dengan nilai kosong atau contoh aman akan mempermudah setup developer baru.
2. `config/fonnte.php` sudah mendefinisikan `url`, `timeout`, dan `connect_timeout`, tetapi `App\Services\FonnteService` masih meng-hardcode endpoint `https://api.fonnte.com/send`, `timeout(5)`, dan `connectTimeout(3)`. Kalau ingin timeout bisa diatur lewat `.env`, ubah service-nya agar membaca ketiga key tersebut.
3. `config/midtrans.php` menuliskan fallback production `base_url` sebagai `https://app.midtrans.com/v2`, padahal domain API v2 Midtrans production yang benar adalah `https://api.midtrans.com/v2` (seperti yang sudah dipakai di `ReservasiController::syncStatusFromMidtrans()`). Key `base_url` saat ini belum dipanggil kode mana pun, tetapi sebaiknya tetap dibetulkan agar tidak menjebak ketika nanti dipakai. Di file yang sama, kondisi ternary pada `base_url` dan `snap_url` juga sebaiknya memakai `(bool)` seperti baris `is_production`.
4. Komponen `resources/views/components/wa-float-button.blade.php` memakai default prop `config('app.whatsapp_number', '62895330031313')`, padahal key `whatsapp_number` tidak ada di `config/app.php`. Selama prop `$waNumber` dipasok oleh `LayoutSettingComposer`, tombol tetap memakai nomor dari database, tetapi lebih konsisten kalau fallback-nya diarahkan ke `config('reservasi.admin_wa')`.
5. Pada `App\Models\CustomerReview`, accessor `foto_url` memanggil `Storage::url($this->foto)` tanpa `disk('public')`, padahal `Admin\CustomerReviewController` mengunggah dan menghapus foto testimoni di disk `public`. Jika `FILESYSTEM_DISK` dibiarkan default `local`, URL yang dihasilkan berisiko tidak mengarah ke `/storage/...` seperti foto kamar dan galeri.
