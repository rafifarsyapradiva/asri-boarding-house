# Panduan folder `routes/` Asri Boarding House

Folder `routes/` di proyek Laravel 12 ini cuma berisi tiga file PHP: `web.php`, `api.php`, dan `console.php`. Dari tiga file itu, `web.php` memegang 187 route HTTP berbasis sesi, `api.php` memegang 7 endpoint stateless ber-prefix `/api`, sementara `console.php` mengatur 1 command bawaan plus 9 jadwal cron otomatis. Kalau kamu menjalankan `php artisan route:list`, total route aktif yang muncul adalah 197 karena Laravel 12 ikut mendaftarkan 3 route bawaan di luar folder ini: `GET /up` (health check dari `bootstrap/app.php`), serta `GET /storage/{path}` (`storage.local`) dan `PUT /storage/{path}` (`storage.local.upload`) untuk disk `local`.

Arsitektur routing di sini memisahkan lalu lintas pengunjung publik, calon penyewa yang baru mau reservasi, penyewa aktif yang sudah menghuni kamar, sampai admin pengelola kost ke jalur dan portal login masing-masing.

## Daftar isi folder `routes/`

```text
routes/
├── web.php      (187 route)  Halaman landing publik, 3 portal login tamu, portal admin (/admin),
│                             portal penyewa (/penyewa), fitur akun bersama, dan chat reservasi
├── api.php      (7 route)    Webhook server-to-server Midtrans, cek ketersediaan stateless,
│                             live chat pengunjung publik (/api/guest-chat), dan /api/user
└── console.php  (10 tugas)   Command closure `inspire` dan 9 jadwal cron (penagihan, denda,
                              pengingat kontrak, pembatalan reservasi, bersih-bersih log/sesi)
```

Di dalam `web.php`, route dibagi jadi lima blok berurutan memakai komentar penanda, ditambah beberapa grup `prefix`, `name`, dan `middleware`:

1. Blok 1 (Publik & Landing): dibungkus `Route::controller(LandingController::class)` tanpa prefix untuk 12 route, diikuti 2 `Route::redirect` untuk `/login` dan `/register`.
2. Blok 2 (Portal Autentikasi Tamu): dibungkus `Route::middleware('guest')` berisi 22 route untuk pintu masuk reservasi, Google OAuth, admin, penyewa aktif, dan masing-masing alur reset password.
3. Blok 3 (Portal Admin): dibungkus `middleware(['auth', 'role:admin', 'ensure.profile.complete', 'ensure.password.changed'])`, `prefix('admin')`, dan `name('admin.')` yang menghasilkan 100 route (sebagian besar lewat `Route::resource`).
4. Blok 4 (Portal Penyewa): dibungkus `middleware(['auth', 'role:penyewa', 'ensure.profile.complete', 'ensure.password.changed'])`, `prefix('penyewa')`, dan `name('penyewa.')` dengan 21 route (5 di antaranya masuk sub-grup `middleware('ensure.tenant.active')`), lalu diikuti 3 route redirect GET lama di luar grup itu yang cuma memakai `middleware(['auth', 'role:penyewa'])`.
5. Blok 5 (Rute User Login Bersama): dibungkus `Route::middleware('auth')` berisi 27 route untuk kelengkapan profil, manajemen profil (termasuk sub-grup `ensure.profile.complete`), pengarah `/dashboard`, verifikasi email dan ganti password bawaan Breeze, empat tombol logout per portal, grup `prefix('chat-box/{reservasi}')`, serta 4 alias URL reservasi lama.

Sementara `api.php` punya dua grup utama di bawah prefix otomatis `/api`: grup webhook Midtrans dengan `VerifyMidtransSignature`, dan grup `prefix('guest-chat')` sekaligus `name('guest-chat.')` untuk live chat pengunjung tanpa login.

## Fungsi dan isi tiap file

### `routes/web.php`

File ini paling padat (hampir 300 baris) karena semua tampilan Blade, form HTML, sampai endpoint AJAX yang butuh session dan token CSRF berkumpul di sini.

#### 1. Halaman publik, katalog kamar, dan AJAX landing

Dua belas route pertama masuk ke `App\Http\Controllers\Public\LandingController`. Sembilan di antaranya memakai `GET` untuk menampilkan halaman statis dan katalog: `/` (`landing.index`), `/fasilitas`, `/kamar`, `/cara-booking`, `/testimoni`, `/tentang-kami`, `/faq`, `/galeri`, dan halaman detail `/kamar/{kamar}` (`landing.show`). Khusus saat pengunjung yang belum login membuka `/kamar/{kamar}`, controller menyimpan URL penuh halaman itu ke `session('url.intended')` kalau belum ada, supaya sehabis login mereka bisa langsung balik ke kamar yang tadi dilihat.

Tiga sisanya adalah endpoint `POST` untuk interaksi AJAX dari browser:
- `POST /kamar/{kamar}/hitung-harga` (`landing.hitungHarga`) menghitung estimasi total sewa dan DP minimal 30% di halaman detail kamar lewat `ReservasiService::hitungHarga()`.
- `POST /cek-ketersediaan` (`landing.cekKetersediaan`) memeriksa kamar mana saja yang kosong pada rentang tanggal pilihan pengunjung di halaman depan.
- `POST /analytics/track-whatsapp` (`analytics.track-whatsapp`) mencatat klik tombol WhatsApp ke tabel `whatsapp_clicks` beserta asal tombol, `kamar_id` opsional, IP, dan user agent.

Tepat di bawah blok landing, ada dua pengalih jalan pintas di luar middleware `guest`: `Route::redirect('/login', '/reservasi/login')->name('login')` dan `Route::redirect('/register', '/reservasi/register')->name('register')`. Nama `'login'` sengaja dipertahankan sebagai fallback standar Laravel apabila ada kode yang memanggil `route('login')`.

#### 2. Tiga pintu autentikasi tamu (`middleware('guest')`)

Aplikasi ini tidak menumpuk semua jenis user di satu form login. Di dalam blok `guest`, ada tiga jalur terpisah supaya calon penghuni baru, penghuni aktif, dan pengelola tidak saling campur:

| Jalur portal | Endpoint dan metode HTTP | Controller | Catatan alur |
| --- | --- | --- | --- |
| Calon penyewa / reservasi | `GET`/`POST` `/reservasi/login`, `GET`/`POST` `/reservasi/register` | `ReservasiAuthController` | `POST` dibatasi `throttle:5,1`; `login()` mengunci query hanya ke `role = 'penyewa'` dan menyimpan `tipe_sewa`/`durasi` ke session |
| Google OAuth | `GET` `/auth/google`, `GET` `/auth/google/callback` | `SocialiteController` | Menolak akun `admin`; membaca query `?from=penyewa` atau `?from=reservasi`; otomatis mendaftarkan user baru dengan `no_hp` sementara `temp_*` |
| Reset password calon penyewa | `GET`/`POST` `/forgot-password`, `GET` `/reset-password/{token}`, `POST` `/reset-password` | `PenyewaPasswordResetController` | Memakai view `auth.forgot-password` dan `auth.reset-password`; sehabis reset diarahkan ke `reservasi.login` |
| Admin | `GET`/`POST` `/admin/login`, `GET`/`POST` `/admin/forgot-password`, `GET` `/admin/reset-password/{token}`, `POST` `/admin/reset-password` | `AdminLoginController`, `AdminPasswordResetController` | `POST` login dibatasi `throttle:5,1`; hanya meloloskan `role = 'admin'`; redirect pasca-login hanya mengizinkan `url.intended` yang mengandung `/admin` |
| Penyewa aktif langsung | `GET`/`POST` `/penyewa/login`, `GET`/`POST` `/penyewa/forgot-password`, `GET` `/penyewa/reset-password/{token}`, `POST` `/penyewa/reset-password` | `PenyewaLoginController`, `PenyewaPasswordResetController` | `POST` login dibatasi `throttle:5,1`; menerima email atau nomor HP (`08`, `62`, `+62`); menolak penyewa yang belum berstatus `aktif`; punya fallback password awal lewat `PenyewaAuthService` |

`PenyewaPasswordResetController` melayani dua set URL sekaligus (`/forgot-password` dan `/penyewa/forgot-password`). Controller mengecek `request()->is('penyewa/*')` untuk memilih tampilan Blade dan tujuan redirect sesudah kata sandi berhasil diganti. Email reset yang dikirim oleh `PenyewaResetPasswordNotification` pun mengikuti pola yang sama: penyewa aktif mendapat tautan `penyewa.password.reset`, sedangkan calon penyewa non-aktif mendapat tautan `password.reset`.

#### 3. Portal admin (`/admin`, nama `admin.*`)

Seluruh 100 route di blok ini berada di bawah `prefix('admin')` dan `name('admin.')`, yang terbagi ke beberapa area kerja operasional:

- Dashboard, keamanan, dan CMS landing: `GET /admin/dashboard`, pasangan `GET`/`POST /admin/force-change-password` untuk paksa ganti password awal, `GET`/`PATCH /admin/profil`, dan `GET`/`POST /admin/pengaturan-konten` (`AdminSettingController`).
- Master data kost: `Route::resource('kamar')` (7 metode CRUD penuh: `GET`, `POST`, `PUT`/`PATCH`, `DELETE`) ditambah `PATCH /admin/kamar/{kamar}/status` untuk ubah status kamar cepat dan `POST /admin/kamar/{id}/restore` untuk memulihkan kamar dari soft delete. Fasilitas memakai `Route::resource('fasilitas')->except(['create', 'show', 'edit'])` karena CRUD-nya berjalan lewat modal, ditemani `GET /admin/fasilitas-list` (`admin.fasilitas.listHtml`) yang mengembalikan potongan HTML untuk me-refresh daftar fasilitas di form kamar. Empat master data lain (`reviews`, `peraturan`, `gallery`, `faq`) masing-masing memakai `Route::resource(...)->except(['show'])`.
- Penyewa dan reservasi: di atas `Route::resource('penyewa')`, ada empat route ekspor (`GET /admin/penyewa/export-pdf`, `export-csv`, serta alias camelCase `exportPdf` dan `exportCsv`). Di bawahnya ada aksi siklus hidup penghuni: `GET`/`POST /admin/penyewa/{penyewa}/checkout`, `POST /admin/penyewa/{penyewa}/perpanjang`, dan `POST /admin/penyewa/{id}/restore`. Untuk reservasi, `Route::resource('reservasi')->only(['index', 'show', 'destroy'])` ditambah tiga `POST`: `konfirmasi` (mengubah calon penyewa jadi penyewa aktif), `batal`, dan `restore`.
- Keuangan, keluhan, kalender, dan laporan: `tagihan` hanya membuka `index` dan `show`, lalu ditambah `POST /admin/tagihan/{tagihan}/konfirmasi-cash` untuk pelunasan tunai dan `GET /admin/nota/{pembayaran}/cetak` untuk unduh PDF nota. `pengeluaran` membuka 7 route resource penuh ditambah `GET /admin/pengeluaran/export-pdf` dan `export-excel`. `keluhan` hanya membuka `index`, `show`, dan `update` (`PUT`/`PATCH`). Kalender memakai `GET /admin/kalender` untuk halaman utama dan `GET /admin/kalender/events` sebagai endpoint JSON data survei, check-in, check-out, dan tagihan. Laporan membuka `GET /admin/laporan`, `export-pdf`, dan `export-excel`.
- Live chat tamu dan notifikasi: `GET /admin/guest-chats` menampilkan halaman inbox admin, sementara interaksi kotak pesannya berjalan lewat 5 endpoint JSON (`GET /admin/guest-chats/threads`, `GET /admin/guest-chats/{thread}/messages`, `POST .../send`, `POST .../close`, dan `DELETE /admin/guest-chats/{thread}`). Bagian notifikasi menyediakan `GET /admin/notifikasi`, `POST /admin/notifikasi/broadcast`, `POST /admin/notifikasi/{log}/retry`, `DELETE /admin/notifikasi/pengumuman/{pengumuman}`, serta log notifikasi khusus di `GET /admin/notifikasi-khusus`, `DELETE /admin/notifikasi-khusus/clear`, dan `DELETE /admin/notifikasi-khusus/{notifikasi}`.

#### 4. Portal penyewa (`/penyewa`, nama `penyewa.*`)

Di dalam portal penyewa, hak akses dibelah dua supaya calon penyewa yang baru booking belum bisa melihat menu tagihan bulanan, tetapi tetap bisa memantau proses reservasinya.

Enam belas route pertama terbuka untuk semua user ber-role `penyewa` (baik masih pending/DP maupun sudah aktif): `GET /penyewa/reservasi-dashboard`, `POST /penyewa/reservasi` (membuat booking baru), `Route::resource('keluhan')->only(['index', 'create', 'store', 'show'])`, `GET /penyewa/peraturan`, dan `GET /penyewa/notifikasi`. Di bawahnya ada jalur manajemen booking: daftar `GET /penyewa/reservasi/pemesanan`, riwayat `GET /penyewa/reservasi/pembayaran`, riwayat obrolan `GET /penyewa/reservasi/riwayat-chat`, halaman detail/bayar `GET /penyewa/reservasi/{reservasi}` dan `GET /penyewa/reservasi/{reservasi}/pembayaran` (keduanya menuju `PenyewaReservasiController@show`), `POST /penyewa/reservasi/{reservasi}/token` (`SnapTokenController@generateReservasi`, dibatasi `throttle:15,1`), `POST /penyewa/reservasi/{reservasi}/batal`, dan `GET /penyewa/reservasi/{reservasi}/chat`.

Lima route sisanya masuk ke sub-grup `middleware('ensure.tenant.active')`, jadi cuma penyewa dengan record `penyewa.status === 'aktif'` yang boleh masuk:
- `GET /penyewa/dashboard` (`penyewa.dashboard`)
- `GET /penyewa/tagihan` dan `GET /penyewa/tagihan/{tagihan}` (`penyewa.tagihan.index` dan `penyewa.tagihan.show`)
- `GET /penyewa/nota/{pembayaran}/cetak` (`penyewa.nota.cetak`)
- `POST /penyewa/pembayaran/{tagihan}/token` (`penyewa.pembayaran.token`, dibatasi `throttle:15,1`)

Di luar grup utama penyewa, ada tiga route redirect `GET` untuk menjaga link lama agar tidak mati: `/penyewa/reservasi`, `/penyewa/pembayaran`, dan `/penyewa/riwayat-chat` masing-masing dilempar ke versi `/penyewa/reservasi/...`.

#### 5. Rute bersama user yang sudah login (`middleware('auth')`)

Blok terakhir menampung 27 route yang bisa diakses lintas role atau jadi jembatan sebelum masuk portal:

- Pelengkapan profil (`GET` & `POST /profil/complete`): berada di luar `ensure.profile.complete` supaya user baru (terutama yang daftar lewat Google OAuth dengan `no_hp` bernilai `temp_*`) bisa mengisi nomor WA, NIK, nama wali, dan nomor wali terlebih dulu.
- Pengaturan profil (`middleware('ensure.profile.complete')`): `GET`/`PATCH`/`DELETE /profile` plus tiga alias identik `/penyewa/profile` yang sama-sama memanggil `ProfileController`. Form di `resources/views/profile/partials/` memilih salah satu berdasarkan `request()->routeIs('penyewa.*')`.
- Pengarah dashboard (`GET /dashboard`): memanggil `DashboardRedirectController@redirect`, yang membaca `User::getDashboardRouteName()` untuk mengarahkan admin ke `admin.dashboard`, penyewa aktif ke `penyewa.dashboard`, dan calon penyewa ke `penyewa.reservasi.dashboard`.
- Bawaan Breeze: `GET /verify-email`, `GET /verify-email/{id}/{hash}` (`signed`, `throttle:6,1`), `POST /email/verification-notification` (`throttle:6,1`), `GET`/`POST /confirm-password`, dan `PUT /password` (`password.update`). Karena model `App\Models\User` mengomentari `MustVerifyEmail`, tiga route verifikasi email saat ini tidak mewajibkan verifikasi saat login, sedangkan `PUT /password` aktif dipakai untuk ganti kata sandi.
- Logout per portal: empat endpoint `POST` terpisah (`/reservasi/logout`, `/admin/logout`, `/penyewa/logout`, dan `/logout`). `AdminLoginController::logout()` mengarahkan ke `admin.login`, `PenyewaLoginController::logout()` ke `penyewa.login`, sedangkan `ReservasiAuthController::logout()` mengecek role dan status aktif user dulu sebelum menentukan halaman login tujuan.
- Chat reservasi real-time (`prefix('chat-box/{reservasi}')`): menyediakan dua pasang nama route untuk `ChatController` yang sengaja ditaruh di `web.php` (bukan `api.php`) agar ikut membawa cookie session dan proteksi CSRF. `GET /chat-box/{reservasi}` (`api.chat.fetch`) dan `GET /chat-box/{reservasi}/fetch` (`chat.fetch`) dibatasi `throttle:120,1` untuk polling; `POST /chat-box/{reservasi}` (`api.chat.send`) dan `POST /chat-box/{reservasi}/send` (`chat.send`) dibatasi `throttle:30,1` untuk kirim pesan. Di view `reservasi/chat-box.blade.php`, frontend memakai pasangan `api.chat.fetch` dan `api.chat.send`.
- Alias reservasi legacy: empat route di `/penyewa/reservasi-alias/{reservasi}` (`show`, `pembayaran`, `chat`, dan `POST token` dengan `throttle:15,1`) mempertahankan nama lama tanpa prefix `penyewa.` (`reservasi.show`, `reservasi.pembayaran`, `reservasi.chat`, `reservasi.pembayaran.token`).

### `routes/api.php`

File ini otomatis mendapat prefix `/api` dan middleware grup `api` (stateless, tanpa session dan tanpa verifikasi CSRF) lewat `bootstrap/app.php`. Isinya cuma 7 route:

| Metode | URI lengkap | Nama route | Middleware | Controller & fungsi |
| --- | --- | --- | --- | --- |
| `GET` | `/api/user` | (tidak bernama) | `api`, `auth:sanctum` | Closure bawaan template API Laravel (lihat catatan di bagian troubleshooting; Sanctum belum terpasang) |
| `POST` | `/api/midtrans/callback` | `api.midtrans.callback` | `api`, `VerifyMidtransSignature` | `MidtransCallbackController@handle`: menerima status pembayaran tagihan bulanan, memverifikasi signature dan `gross_amount`, menangani waiving denda bulan berjalan, lalu memicu event `PembayaranBerhasil` |
| `POST` | `/api/midtrans/callback-reservasi` | `api.midtrans.callback-reservasi` | `api`, `VerifyMidtransSignature` | `MidtransReservasiCallbackController@handle`: menerima status pembayaran DP/pelunasan reservasi, mengecek double-booking dengan `lockForUpdate()`, lalu memicu event `ReservasiDibayar` |
| `POST` | `/api/cek-ketersediaan` | `api.cekKetersediaan` | `api` | `LandingController@cekKetersediaan`: versi API stateless dari cek ketersediaan kamar |
| `POST` | `/api/guest-chat/start` | `guest-chat.start` | `api`, `throttle:5,1` | `GuestChatApiController@startThread`: membuat thread live chat tamu baru, mengembalikan UUID token, dan menanam cookie `guest_chat_token` (30 hari, `httpOnly`) |
| `GET` | `/api/guest-chat/messages` | `guest-chat.messages` | `api`, `throttle:guest_chat_limiter` | `GuestChatApiController@fetchMessages`: polling pesan baru (`?after={id}`), menandai pesan admin terbaca, dan men-cache thread tertutup selama 8 detik |
| `POST` | `/api/guest-chat/send` | `guest-chat.send` | `api`, `throttle:guest_chat_limiter` | `GuestChatApiController@sendMessage`: mengirim pesan pengunjung dengan `lockForUpdate()` pada baris thread |

### `routes/console.php`

File ini mendaftarkan command closure Artisan dan seluruh jadwal cron yang dieksekusi saat server menjalankan `php artisan schedule:run` setiap menit.

Di baris paling atas ada command closure bawaan `inspire`. Sisanya adalah 9 jadwal `Schedule::command(...)` yang seluruhnya sudah diseragamkan memakai `timezone('Asia/Jakarta')`, `withoutOverlapping()` (mengunci di cache store database agar dua proses identik tidak tabrakan), dan `runInBackground()`:

| Jadwal (WIB) | Command | Class di `app/Console/Commands/` | Tugas |
| --- | --- | --- | --- |
| Tgl 1, 00:05 | `tagihan:generate-bulanan` | `GenerateBulananTagihan` | Membuat tagihan bulanan otomatis semua penyewa aktif; mencatat `Log::info` saat sukses |
| Harian, 01:00 | `tagihan:proses-keterlambatan` | `ProsesKeterlambatanTagihan` | Menghitung keterlambatan dan denda bertahap; mencatat `Log::info`/`Log::error` |
| Harian, 01:30 | `session:cleanup` | `DatabaseSessionCleanup` | Menyapu baris kedaluwarsa di tabel `sessions` (punya deskripsi `session-cleanup`) |
| Harian, 02:00 | `log-notifikasi:clear` | `ClearOldNotificationLogs` | Menghapus catatan `log_notifikasi` yang lebih tua dari 90 hari |
| Harian, 03:00 | `chat-guest:prune` | `PruneClosedGuestChats` | Membersihkan thread dan pesan guest chat tertutup yang melewati retensi 90 hari |
| Harian, 08:00 | `kontrak:reminder-habis` | `ReminderHabisKontrakCommand` | Mengirim pengingat WhatsApp & Email untuk kontrak yang akan habis (H-14 dan H-7) |
| Tiap jam | `reservasi:cancel-expired` | `CancelExpiredReservations` | Membatalkan reservasi `pending` yang melewati `config('reservasi.expire_hours')` (default 24 jam) |
| Mingguan | `log:truncate` | `TruncateLogFile` | Mengosongkan isi `storage/logs/laravel.log` tanpa menghapus file fisiknya |
| Bulanan | `abh:purge-trash` | `AbhPurgeTrash` | Menghapus permanen data soft-deleted (>90 hari) untuk Kamar, Penyewa, User, dan Reservasi |

Di folder `app/Console/Commands/` masih ada dua command lain yang sengaja tidak dijadwalkan di `routes/console.php` karena dipanggil manual: `abh:check-status` (`CheckSystemHealthCommand`) untuk memeriksa kesehatan cache dan tabrakan route ekspor, serta `abh:proses-keterlambatan` (`ProsesKeterlambatanCommand`) yang hanya menjadi wrapper delegasi ke `tagihan:proses-keterlambatan`.

## Nyambung ke mana saja

Begitu request cocok dengan satu baris di `routes/`, eksekusinya langsung pindah ke lapisan middleware, controller, tampilan Blade, atau layanan luar.

### Koneksi ke `bootstrap/app.php` dan `AppServiceProvider`

Titik masuk seluruh folder ini ada di `bootstrap/app.php` lewat blok `withRouting(web: ..., api: ..., commands: ..., health: '/up')`. File yang sama mengikat beberapa aturan penting yang langsung mengubah perilaku route:
- Mendaftarkan 4 alias middleware kustom: `ensure.profile.complete`, `role`, `ensure.tenant.active`, dan `ensure.password.changed`.
- Mengalihkan perilaku default `auth` dan `guest` ke `App\Services\Auth\PortalRedirectResolver`. Tamu yang belum login lalu mengetik `/admin/*` dilempar ke `admin.login`, `/penyewa/*` ke `penyewa.login`, dan sisanya ke `reservasi.login`.
- Mengecualikan `api/midtrans/callback` dan `api/midtrans/callback-reservasi` dari `validateCsrfTokens`.
- Mengecualikan cookie `guest_chat_token` dari enkripsi cookie (`encryptCookies(except: ...)`) supaya token live chat pengunjung terbaca konsisten oleh `GuestChatApiController` maupun rate limiter.
- Memasang `trustProxies(at: '*')` agar header proxy (HTTPS, host, dan IP klien saat lewat ngrok atau reverse proxy hosting) terbaca akurat untuk rate limit dan URL bertanda tangan (`signed`).
- Menangkap status HTTP `419` (CSRF token kedaluwarsa) di `withExceptions()` dan mengembalikan user ke halaman sebelumnya bersama input form lama (kecuali `_token`) dan pesan error berbahasa Indonesia.

Di `app/Providers/AppServiceProvider.php`, method `registerRateLimiters()` mendaftarkan limiter bernama `guest_chat_limiter` yang langsung dipakai di `routes/api.php`. Limiter ini membebaskan admin (`Limit::none()`), sedangkan untuk pengunjung biasa menghitung jatah request per menit berdasarkan `config('services.chat.guest_limit', 30)` memakai kunci hash SHA-256 dari `guest_chat_token` (cookie, header `X-Guest-Chat-Token`, atau input `session_token`), lalu jatuh ke alamat IP jika token tidak ada.

### Koneksi ke `app/` (Controllers, Services, Policies)

Sebanyak 44 class controller unik terpanggil dari `web.php` dan `api.php`: 19 di `Admin/`, 11 di `Auth/`, 5 di `Api/`, 5 di `Penyewa/`, 1 di `Public/` (`LandingController`), dan 3 di root `app/Http/Controllers/` (`ProfileController`, `ProfileCompletionController`, `DashboardRedirectController`).

Beberapa service ikut mengendalikan perpindahan antar-route secara langsung. `PortalRedirectResolver` mengatur lemparan middleware `auth` dan `guest`; `HandlesReservationSession` (dipakai di `ReservasiAuthController` dan `SocialiteController`) merekam pilihan `tipe_sewa`, `durasi`, dan `url.intended` sebelum login; `AuthRedirectService` memutuskan tujuan pasca-login (`profil.complete`, `url.intended` lengkap dengan query booking, `penyewa.dashboard`, `penyewa.reservasi.dashboard`, atau `landing.index`). Di lapis otorisasi record, empat Policy (`ReservasiPolicy`, `TagihanPolicy`, `PembayaranPolicy`, `KeluhanPolicy`) menjaga route berparameter seperti `{reservasi}`, `{tagihan}`, `{pembayaran}`, dan `{keluhan}` supaya penyewa tidak bisa mengintip atau membayar ID milik orang lain (anti-IDOR).

### Koneksi ke `resources/` (Blade dan JavaScript)

Sembilan folder tampilan di `resources/views/` (`admin/`, `layouts/`, `auth/`, `landing/`, `penyewa/`, `reservasi/`, `components/`, `profile/`, `emails/`) memanggil nama-nama route lewat helper `route(...)`, sementara `nota/` dan `pdf/` menjadi template cetak Dompdf bagi route `nota.cetak` dan `exportPdf`:
- `resources/views/landing/index.blade.php` dan `show.blade.php` menembak `landing.cekKetersediaan` dan `landing.hitungHarga` via `fetch()`, sementara `layouts/landing.blade.php` menembak `analytics.track-whatsapp`.
- `resources/views/components/guest-chat-widget.blade.php` menyuntikkan URL `guest-chat.start`, `guest-chat.messages`, dan `guest-chat.send` ke atribut `data-*`, lalu `resources/js/components/guest-chat.js` mengambilnya dan mengirim header `X-Guest-Chat-Token`.
- `resources/views/reservasi/chat-box.blade.php` (yang di-include oleh `reservasi/show.blade.php` dan `penyewa/chat.blade.php`) menyuntikkan URL `api.chat.fetch` dan `api.chat.send` ke `#chat-box-app`.
- Halaman admin tertentu punya pasangan AJAX sendiri: `admin/calendar/index.blade.php` memanggil `admin.calendar.events`, `admin/kamar/partials/facility-modal.blade.php` memanggil `admin.fasilitas.listHtml`, dan `admin/guest-chats/index.blade.php` memanggil seluruh `admin.guest-chats.*`.
- Halaman login (`auth/reservasi-login.blade.php`, `auth/penyewa-login.blade.php`, `auth/reservasi-register.blade.php`) memanggil `route('auth.google', ['from' => '...'])` untuk mengirim konteks asal portal ke Google OAuth.

### Koneksi ke layanan eksternal

Tiga layanan pihak ketiga tersambung langsung ke endpoint di folder `routes/`:
- Midtrans: saat `App\Services\MidtransService` meminta Snap Token ke API Midtrans, service ikut mengirim header `X-Override-Notification` berisi `{APP_URL}/api/midtrans/callback` (untuk tagihan) atau `{APP_URL}/api/midtrans/callback-reservasi` (untuk reservasi). Begitu transaksi berubah status, server Midtrans menembak `POST` ke dua endpoint di `routes/api.php` tersebut. Kalau webhook gagal masuk (misalnya saat testing lokal dengan ngrok putus), `Penyewa\ReservasiController@show` punya fallback pengecekan langsung ke `https://api(.sandbox).midtrans.com/v2/{order_id}/status` selama `config('midtrans.sync_fallback_enabled')` bernilai `true`.
- Google OAuth: `GET /auth/google` melempar browser ke halaman persetujuan akun Google, lalu Google me-redirect balik ke `GET /auth/google/callback`. URL ini dirakit di `config/services.php` dari `APP_URL`, jadi alamat yang terdaftar di Google Cloud Console wajib sama persis dengan `{APP_URL}/auth/google/callback`.
- WhatsApp (Fonnte & tracking klik): pesan keluar dari `NotifikasiService` dan `NotificationTemplateBuilder` (dikirim lewat `FonnteService` serta email) menyisipkan tautan balik ke `/penyewa/login`, `/penyewa/dashboard`, `/penyewa/tagihan`, `/penyewa/keluhan/{id}`, `/admin/keluhan/{id}`, dan `/admin/reservasi/{id}`. Di sisi landing page, klik tombol WA pengunjung dicatat lewat `POST /analytics/track-whatsapp`.

## Urutan pencocokan dan hubungan antar-route

Router Laravel membaca definisi route dari atas ke bawah sesuai metode HTTP-nya. Begitu satu pola URI cocok, router langsung berhenti dan tidak mengecek baris di bawahnya.

Di proyek ini tidak ada satu pun model yang meng-override `getRouteKeyName()`, sehingga semua implicit route model binding (`{kamar}`, `{penyewa}`, `{reservasi}`, `{tagihan}`, `{pembayaran}`, `{thread}`, `{log}`, `{pengumuman}`, `{notifikasi}`) dicocokkan terhadap kolom primary key `id`. Masalah muncul kalau route statis dengan jumlah segmen yang sama ditulis di bawah route berparameter dinamis atau di bawah `Route::resource()`.

### Posisi statis vs parameter dinamis yang wajib dijaga

Ada lima titik di `routes/web.php` yang urutannya sensitif dan jangan sampai dibalik:

1. `GET /admin/penyewa/export-pdf`, `export-csv`, `exportPdf`, `exportCsv` (baris 148-151) wajib berada di atas `Route::resource('penyewa', ...)` (baris 152). `Route::resource` otomatis mendaftarkan `GET /admin/penyewa/{penyewa}` (`show`); kalau route ekspor dipindah ke bawahnya, kata `"export-pdf"` akan dianggap ID penyewa dan berakhir 404. Command `php artisan abh:check-status` bahkan menjalankan simulasi `Route::getRoutes()->match(...)` khusus untuk memastikan route ekspor ini tidak ketelan wildcard.
2. `GET /admin/pengeluaran/export-pdf` dan `export-excel` (baris 167-168) wajib di atas `Route::resource('pengeluaran', ...)` (baris 169) dengan alasan yang sama.
3. `DELETE /admin/notifikasi-khusus/clear` (baris 193) wajib di atas `DELETE /admin/notifikasi-khusus/{notifikasi}` (baris 194); kalau terbalik, `"clear"` akan dicari sebagai ID notifikasi.
4. `GET /penyewa/reservasi/pemesanan`, `pembayaran`, dan `riwayat-chat` (baris 214-216) wajib di atas `GET /penyewa/reservasi/{reservasi}` (baris 217).
5. `GET /admin/guest-chats/threads` (baris 181) diletakkan di atas grup `{thread}/*` (baris 182-185) supaya struktur pembacaannya tetap aman bila suatu saat ditambahkan `GET /admin/guest-chats/{thread}`.

Satu detail kecil lain pada parameter dinamis: tiga endpoint `restore` (`POST /admin/kamar/{id}/restore`, `POST /admin/penyewa/{id}/restore`, `POST /admin/reservasi/{id}/restore`) sengaja memakai `{id}` biasa dan menerima `int $id` di controller, bukan `{kamar}`, `{penyewa}`, atau `{reservasi}`. Alasannya sederhana: ketiga model tersebut memakai trait `SoftDeletes`. Kalau memakai implicit model binding tanpa merangkai `->withTrashed()`, Laravel langsung melempar 404 sebelum controller sempat memanggil `withTrashed()->findOrFail($id)`.

### Alur navigasi antar-halaman dan jalur pembayaran

Perjalanan pengunjung dari halaman katalog sampai jadi penyewa aktif melewati dua webhook Midtrans dan beberapa pengalihan middleware:

```mermaid
flowchart TD
    GUEST["Pengunjung Publik: GET / dan /kamar/{kamar}"]
    GCHAT["Widget Live Chat: POST /api/guest-chat/start, GET messages, POST send"]
    GUEST --> GCHAT
    GUEST -->|"AJAX cek harga & tanggal"| LANDAJAX["POST /kamar/{kamar}/hitung-harga & /cek-ketersediaan"]
    GUEST -->|"Klik Booking / Login"| AUTHPORTAL{"Portal Masuk (middleware: guest)"}

    AUTHPORTAL -->|"/reservasi/login, /register, /auth/google"| RESAUTH["ReservasiAuthController / SocialiteController"]
    AUTHPORTAL -->|"/penyewa/login"| PENAUTH["PenyewaLoginController (wajib status aktif)"]
    AUTHPORTAL -->|"/admin/login"| ADMAUTH["AdminLoginController (wajib role admin)"]

    RESAUTH --> PROFCHK{"no_hp lengkap & bukan temp_*?"}
    PROFCHK -- "Belum" --> COMPLETE["GET/POST /profil/complete"]
    COMPLETE --> RESDASH["GET /penyewa/reservasi-dashboard atau balik ke /kamar/{kamar}"]
    PROFCHK -- "Sudah" --> RESDASH

    RESDASH -->|"Submit booking"| BOOK["POST /penyewa/reservasi"]
    BOOK --> PAYPAGE["GET /penyewa/reservasi/{reservasi}/pembayaran"]
    PAYPAGE -->|"Minta Snap Token"| SNAPRES["POST /penyewa/reservasi/{reservasi}/token"]
    PAYPAGE -->|"Obrolan reservasi"| CHATBOX["GET/POST /chat-box/{reservasi}"]
    SNAPRES -->|"Midtrans webhook"| WHRES["POST /api/midtrans/callback-reservasi"]
    WHRES -->|"Status jadi dp/lunas"| ADMKONF["Admin: POST /admin/reservasi/{reservasi}/konfirmasi"]

    ADMAUTH --> ADMDASH["Portal Admin: /admin/* (role:admin)"]
    ADMDASH --> ADMKONF
    ADMDASH -->|"Balas live chat publik"| ADMGCHAT["GET/POST /admin/guest-chats/*"]
    GCHAT -.->|"Thread masuk inbox"| ADMGCHAT

    ADMKONF -->|"Penyewa jadi aktif"| PENDASH["Portal Penyewa Aktif: /penyewa/dashboard (ensure.tenant.active)"]
    PENAUTH --> PENDASH
    PENDASH --> TAGIHAN["GET /penyewa/tagihan & /penyewa/nota/{pembayaran}/cetak"]
    TAGIHAN -->|"Bayar tagihan bulanan"| SNAPTAG["POST /penyewa/pembayaran/{tagihan}/token"]
    SNAPTAG -->|"Midtrans webhook"| WHTAG["POST /api/midtrans/callback"]
```

## Pembagian akses, keamanan, dan troubleshooting

### Lapisan middleware dan pembagian hak akses

Setiap request yang masuk ke portal melewati beberapa lapisan pemeriksaan sebelum menyentuh controller:

1. Penjaga gerbang lintas portal (`guest` + `PortalRedirectResolver`): kalau user yang sedang login sebagai `admin` tiba-tiba membuka `/reservasi/login`, `/reservasi/register`, `/forgot-password`, `/auth/google`, atau `/penyewa/login`, `PortalRedirectResolver::resolveAuthenticatedRedirect()` sengaja menjalankan `logoutAndGetRedirectUrl()` yang memutus sesi lama dan mereload halaman login tersebut. Begitu juga kalau penyewa belum aktif membuka `/admin/login` atau `/penyewa/login`. Cara ini mencegah sesi satu portal terbawa ke portal lain.
2. Penjaga peran (`role:admin` dan `role:penyewa`): `RoleMiddleware` memeriksa kecocokan persis `$user->role` dengan argumen middleware. Jika tidak cocok, request biasa langsung diputus dengan `403` dan request AJAX/JSON menerima respons `403` JSON.
3. Penjaga kelengkapan profil (`ensure.profile.complete`): hanya berlaku bagi `role === 'penyewa'`. Kalau `no_hp` masih kosong atau berawalan `temp_` (hasil daftar Google OAuth), middleware mengarahkan user ke `profil.complete`. Daftar `EXCLUDED_ROUTES` di `EnsureProfileIsComplete` mengecualikan `profil.complete`, `profil.complete.store`, `profile.edit`, `profile.update`, `penyewa.profile.edit`, `penyewa.profile.update`, `logout`, dan `penyewa.logout` supaya tidak terjadi redirect berputar.
4. Penjaga ganti password wajib (`ensure.password.changed`): aktif kalau kolom `require_password_change` bernilai `true`. Admin langsung ditarik ke `admin.force-change-password`, sedangkan penyewa ditarik ke `profile.edit?tab=password`. Daftar pengecualiannya dipisah per role di `EnsurePasswordChanged::EXCLUDED_ROUTES`.
5. Penjaga status hunian (`ensure.tenant.active`): khusus untuk 5 route di sub-grup penyewa aktif (`/penyewa/dashboard`, `tagihan.index`, `tagihan.show`, `nota.cetak`, `pembayaran.token`). Calon penyewa yang statusnya masih pending/DP langsung dilempar balik ke `penyewa.reservasi.dashboard`.
6. Otorisasi level record (Policies): middleware hanya mengecek role `penyewa` di level grup, jadi pemeriksaan agar penyewa tidak bisa mengintip atau membayar ID milik orang lain ditangani lewat `Gate::authorize(...)` / `$this->authorize(...)` pada `ReservasiPolicy` (`view`, `chat`, `pay`, `update`), `TagihanPolicy` (`view`, `pay`), `PembayaranPolicy` (`downloadNota`), dan `KeluhanPolicy` (`view`).

### Proteksi CSRF, rate limit, anti-open redirect, dan webhook

Semua permintaan pengubah data (`POST`, `PUT`, `PATCH`, `DELETE`) di `routes/web.php` dilindungi token CSRF secara default, termasuk endpoint AJAX `/chat-box/{reservasi}`, `/kamar/{kamar}/hitung-harga`, `/cek-ketersediaan`, dan `/analytics/track-whatsapp`. Jika sesi form habis, handler `419` di `bootstrap/app.php` mengembalikan user ke form secara halus tanpa menampilkan halaman error Laravel.

Route di `routes/api.php` berjalan di grup middleware `api` yang memang stateless dan tidak menyertakan validasi CSRF, ditambah `bootstrap/app.php` juga mendaftarkan `api/midtrans/callback` dan `api/midtrans/callback-reservasi` secara eksplisit di `validateCsrfTokens(except: ...)`. Sebagai pengganti CSRF, webhook Midtrans diverifikasi berlapis dengan hash SHA-512 memakai `hash_equals()` (tahan timing attack) baik di middleware `VerifyMidtransSignature` maupun di dalam `MidtransCallbackController` dan `MidtransReservasiCallbackController`. Middleware juga punya bypass khusus mengembalikan `200 OK` untuk ping uji coba dari dashboard Midtrans (`order_id` berawalan `payment_notif_test_`, `test_`, atau mengandung `notif_test`) karena ping test Midtrans tidak di-sign dengan server key merchant.

Pembatasan trafik (`throttle`) dipasang di titik-titik rawan brute force dan spam:
- `throttle:5,1` (5 request/menit): semua `POST` login & register (reservasi, admin, penyewa) serta `POST /api/guest-chat/start`.
- `throttle:6,1`: verifikasi email (`verify-email/{id}/{hash}` juga membawa middleware `signed` untuk validasi tanda tangan HMAC URL) dan kirim ulang email verifikasi.
- `throttle:15,1`: pembuatan Snap Token Midtrans (`penyewa.reservasi.pembayaran.token`, `penyewa.pembayaran.token`, dan alias `reservasi.pembayaran.token`).
- `throttle:30,1` & `throttle:120,1`: masing-masing untuk kirim pesan (`POST`) dan polling (`GET`) di `/chat-box/{reservasi}`.
- `throttle:guest_chat_limiter`: polling dan kirim pesan di `/api/guest-chat/messages` dan `/api/guest-chat/send` (default 30/menit per hash token atau IP, tanpa batas untuk admin).

Untuk mencegah serangan open redirect saat login, `HandlesReservationSession::shouldSaveIntendedUrl()` memvalidasi host dan port `url()->previous()` secara ketat terhadap request aktif, serta menolak semua path yang cocok dengan `config('auth.excluded_intended_paths')` (`/login`, `/register`, `/forgot-password`, `/reset-password`, `/auth/`, `/logout`).

### Masalah umum dan cara mengatasinya

#### 404 Not Found padahal route sudah ditulis

Empat penyebab yang paling sering kejadian di repositori ini:
- Urutan route ketimpa wildcard: misalnya menambahkan `GET /admin/kamar/arsip` di bawah `Route::resource('kamar', ...)`. Pindahkan selalu route statis ke atas `Route::resource(...)` atau ke atas route berparameter `{...}`, lalu cek ulang dengan `php artisan route:list --path=admin/kamar`.
- Record berstatus soft-deleted: kalau membuat aksi baru untuk data `Kamar`, `Penyewa`, `Reservasi`, atau `User` yang sudah masuk sampah, pakai parameter `{id}` biasa lalu query `Model::withTrashed()->findOrFail($id)`, atau tambahkan `->withTrashed()` di definisi route.
- Lupa awalan `/api`: semua route di `routes/api.php` otomatis dipasangi prefix `/api`. Menembak `POST /midtrans/callback` tanpa `/api` pasti menghasilkan 404.
- Route cache lama nyangkut di lokal: kalau kamu pernah menjalankan `php artisan route:cache` atau `php artisan optimize` di laptop, edit di `routes/web.php` tidak akan terbaca. Jalankan `php artisan route:clear` dan verifikasi lewat `php artisan abh:check-status`.

#### 405 Method Not Allowed

Biasanya terjadi karena dua hal: mengakses endpoint aksi `POST` (seperti `/logout`, `/admin/reservasi/1/konfirmasi`, `/penyewa/reservasi/1/batal`, atau webhook Midtrans) langsung dari address bar browser yang selalu mengirim `GET`, atau form Blade untuk route `PATCH`/`PUT`/`DELETE` (seperti `admin.profile.update`, `admin.kamar.updateStatus`, `password.update`, `destroy`) lupa menuliskan `@method('PATCH')`, `@method('PUT')`, atau `@method('DELETE')`.

#### 419 Page Expired pada form atau AJAX `web.php`

Kalau error 419 muncul pada pemanggilan `fetch()` ke `/chat-box/{reservasi}`, `/kamar/{kamar}/hitung-harga`, `/cek-ketersediaan`, atau `/analytics/track-whatsapp`, cek apakah header `X-CSRF-TOKEN` sudah dikirim dari `<meta name="csrf-token">`. Kalau 419 terus muncul saat login di XAMPP HTTP lokal, cek `.env` apakah `SESSION_SECURE_COOKIE` tidak sengaja disetel `true`, karena browser tidak akan mengirim balik cookie bertanda `Secure` di koneksi HTTP biasa.

#### 403 Forbidden atau 429 Too Many Requests

Status `403` di halaman portal biasanya datang dari tiga tempat: role tidak cocok di `RoleMiddleware`, gagal `Gate::authorize` di salah satu dari 4 Policy karena ID bukan milik user tersebut, atau (khusus webhook Midtrans) hash SHA-512 gagal cocok karena `MIDTRANS_SERVER_KEY` di `.env` tidak sama dengan dashboard Midtrans. Sedangkan `429` muncul saat melebihi jatah `throttle` (paling sering saat uji coba login gagal lebih dari 5 kali dalam semenit atau membuka terlalu banyak tab polling chat sekaligus); cukup tunggu 1 menit atau jalankan `php artisan cache:clear` di lingkungan lokal.

#### Redirect berputar atau mendadak logout sendiri

Kalau user terus mental balik ke halaman login atau browser melaporkan "too many redirects":
- Periksa `PortalRedirectResolver`: login sebagai admin lalu membuka `/penyewa/login` atau `/reservasi/login` memang dirancang otomatis memutus sesi. Gunakan jendela incognito/profil browser berbeda saat mengetes dua role bersamaan.
- Jika kamu menambahkan halaman baru yang harus tetap bisa dibuka sebelum user melengkapi profil atau mengganti password awal, daftarkan nama route-nya di `EnsureProfileIsComplete::EXCLUDED_ROUTES` atau `EnsurePasswordChanged::EXCLUDED_ROUTES`.

### Beberapa ketidaksinkronan kecil di kode saat ini

Ada enam ketidaksinkronan di kode sekarang yang sebaiknya dibereskan sebelum tim menyalakan `php artisan route:cache` di server produksi:

1. Ada empat Closure route yang akan menggagalkan `php artisan route:cache` karena Laravel tidak bisa men-serialize Closure. Tiga redirect legacy di `routes/web.php` baris 234-236 (`fn() => redirect(...)`) bisa langsung diganti ke `Route::redirect(...)` yang memakai `RedirectController` sehingga aman di-cache, sementara Closure `GET /api/user` di `routes/api.php` baris 19 sebaiknya dihapus atau dipindah ke controller kalau memang dipakai.
2. Endpoint `GET /api/user` di `routes/api.php` baris 19 memasang middleware `auth:sanctum`, padahal paket `laravel/sanctum` tidak terpasang di `composer.json`. Jika endpoint itu dipanggil, aplikasi akan langsung melempar exception karena guard `sanctum` tidak terdaftar di `config/auth.php`.
3. `routes/web.php` baris 150-151 (`GET /admin/penyewa/exportPdf` dan `GET /admin/penyewa/exportCsv`) ditulis di dalam grup `->name('admin.')` tanpa `->name(...)` sendiri, sehingga keduanya mewarisi nama yang identik yaitu `'admin.'`. Selain membuat nama route tersebut tidak terpakai, duplikasi nama juga bisa mengganggu proses `route:cache`. Beri nama unik (misalnya `penyewa.exportPdfLegacy` dan `penyewa.exportCsvLegacy`) atau hapus bila sudah tidak ada pemanggilnya.
4. `App\Services\NotifikasiService` (baris 539) dan `App\Services\Notifications\NotificationTemplateBuilder` (baris 53) menyusun URL manual `.../penyewa/nota/{id}/download`, padahal route yang terdaftar di `routes/web.php` baris 227 adalah `/penyewa/nota/{pembayaran}/cetak` (`penyewa.nota.cetak`). Mengubah kedua baris itu ke `/cetak` atau `route('penyewa.nota.cetak', $pembayaran->id)` langsung menutup error 404 pada link nota di pesan WA dan email.
5. `routes/api.php` baris 8 masih mengimpor `use App\Http\Controllers\Api\ChatController;` meskipun seluruh route `ChatController` (`/chat-box/{reservasi}`) sudah dipindahkan ke `routes/web.php`.
6. Empat alias reservasi lama di `routes/web.php` baris 288-291 (`/penyewa/reservasi-alias/{reservasi}*`) hanya berada di bawah `middleware('auth')` tanpa `role:penyewa`, `ensure.profile.complete`, dan `ensure.password.changed`. Otorisasi kepemilikan record memang tetap dijaga oleh `ReservasiPolicy`, tetapi user yang belum melengkapi profil atau belum mengganti password default masih bisa melewati jalur alias ini jika tahu URL-nya.
