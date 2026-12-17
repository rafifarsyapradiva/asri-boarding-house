# Bedah kode folder `routes/`

Folder `routes/` berisi peta lengkap seluruh alamat web, endpoint API, dan jadwal perintah Artisan otomatis di `asri-boarding-house`. Total ada 3 file di sini dengan gabungan 417 baris: `routes/web.php` (296 baris), `routes/api.php` (43 baris), dan `routes/console.php` (78 baris). Ketiganya didaftarkan langsung lewat blok `->withRouting(...)` di `bootstrap/app.php`.

---

## `routes/web.php` (296 baris)

**Konteks File**
File ini mendefinisikan semua rute berbasis sesi web dan proteksi CSRF untuk lima wilayah besar: halaman publik/landing, tiga portal login tamu, panel admin, portal penyewa, serta rute bersama bagi user yang sudah login (kelengkapan profil, ganti password, logout per portal, dan chat reservasi).

### Bedah Per Baris / Blok Kode

#### Baris 1-52: Import Facade `Route` dan seluruh controller web
```php
<?php

use Illuminate\Support\Facades\Route;

// Auth Controllers (Baris 5-16)
use App\Http\Controllers\Auth\ReservasiAuthController;
use App\Http\Controllers\Auth\AdminLoginController;
...
use App\Http\Controllers\Auth\EmailVerificationNotificationController;

// Application Controllers (Baris 18-22)
use App\Http\Controllers\ProfileController;
use App\Http\Controllers\Public\LandingController;
use App\Http\Controllers\ProfileCompletionController;
use App\Http\Controllers\DashboardRedirectController;

// Admin Controllers (Baris 24-43)
use App\Http\Controllers\Admin\ProfileController as AdminProfileController;
...
use App\Http\Controllers\Admin\NotifikasiKhususController as AdminNotifikasiKhususController;

// Tenant Controllers (Baris 45-52)
use App\Http\Controllers\Penyewa\DashboardController as PenyewaDashboardController;
use App\Http\Controllers\Penyewa\ReservasiController as PenyewaReservasiController;
use App\Http\Controllers\Penyewa\KeluhanController as PenyewaKeluhanController;
use App\Http\Controllers\Penyewa\NotifikasiController as PenyewaNotifikasiController;
use App\Http\Controllers\Penyewa\TagihanController as PenyewaTagihanController;
use App\Http\Controllers\Api\SnapTokenController;
use App\Http\Controllers\Api\ChatController;
```
- Arti: Mengimpor facade `Route` dan 42 controller yang menangani rute web, lengkap dengan alias (`as Admin...`, `as Penyewa...`) untuk class yang namanya sama di namespace berbeda seperti `DashboardController`, `ReservasiController`, `TagihanController`, `KeluhanController`, `NotifikasiController`, dan `ProfileController`.
- Fungsi: PHP memetakan setiap nama pendek ke class controller asli sehingga pendaftaran rute di bawahnya bersih tanpa bentrok nama. Perhatikan juga `SnapTokenController` dan `ChatController` dari folder `Api/` yang sengaja didaftarkan di `web.php` supaya tetap membawa session login dan token CSRF browser.
- Kegunaan: Menyiapkan seluruh handler untuk halaman promosi, autentikasi, operasional admin, portal penghuni, generate token Midtrans, dan obrolan reservasi.
- Manfaat & Dampak: Alias yang jelas mencegah kesalahan fatal seperti rute admin malah menunjuk controller penyewa. Kalau satu alias salah pasang atau tertukar, fitur antara admin dan penyewa bisa saling silang.

#### Baris 54-76: Rute publik landing page dan alias redirect login/register
```php
Route::controller(LandingController::class)->group(function () {
    Route::get('/', 'index')->name('landing.index');
    Route::get('/fasilitas', 'fasilitas')->name('landing.fasilitas');
    Route::get('/kamar', 'kamarList')->name('landing.kamar');
    Route::get('/cara-booking', 'caraBooking')->name('landing.caraBooking');
    Route::get('/testimoni', 'testimoni')->name('landing.testimoni');
    Route::get('/tentang-kami', 'tentangKami')->name('landing.tentangKami');
    Route::get('/faq', 'faq')->name('landing.faq');
    Route::get('/galeri', 'galeri')->name('landing.galeri');
    Route::get('/kamar/{kamar}', 'showKamar')->name('landing.show');
    Route::post('/kamar/{kamar}/hitung-harga', 'hitungHarga')->name('landing.hitungHarga');
    Route::post('/cek-ketersediaan', 'cekKetersediaan')->name('landing.cekKetersediaan');
    Route::post('/analytics/track-whatsapp', 'trackWhatsappClick')->name('analytics.track-whatsapp');
});

// Alias Redirects
Route::redirect('/login', '/reservasi/login')->name('login');
Route::redirect('/register', '/reservasi/register')->name('register');
```
- Arti: Baris 59-72 mengelompokkan 12 rute publik yang seluruhnya dilayani oleh `LandingController` (9 halaman GET termasuk detail kamar dengan route model binding `{kamar}`, serta 3 endpoint POST untuk kalkulator harga, cek jadwal kamar, dan pencatatan klik tombol WhatsApp). Baris 75-76 mengarahkan `/login` dan `/register` standar ke portal reservasi.
- Fungsi: Pengunjung tanpa akun bisa menjelajahi seluruh profil kos, menghitung harga sewa langsung di server (`hitungHarga`), memeriksa ketersediaan tanggal (`cekKetersediaan`), serta mengirim sinyal klik WA untuk analitik admin. Dua `Route::redirect` mengembalikan HTTP 302 ke portal reservasi sekaligus mendaftarkan nama rute `login` dan `register` yang dicari secara bawaan oleh helper/middleware Laravel.
- Kegunaan: Menjadi etalase utama promosi Asri Boarding House dan pintu masuk pendaftaran calon penghuni.
- Manfaat & Dampak: Memakai `Route::controller(...)` menghilangkan penulisan nama controller berulang kali. Nama rute `login` di baris 75 wajib tetap ada agar bagian bawaan framework atau redirect fallback tidak error `Route [login] not defined`.

#### Baris 78-115: Grup portal autentikasi tamu (`guest`)
```php
Route::middleware('guest')->group(function () {
    // Guest Portal: Reservasi User (Baris 84-88)
    Route::get('/reservasi/login', [ReservasiAuthController::class, 'showLogin'])->name('reservasi.login');
    Route::post('/reservasi/login', [ReservasiAuthController::class, 'login'])->middleware('throttle:5,1');
    Route::get('/reservasi/register', [ReservasiAuthController::class, 'showRegister'])->name('reservasi.register');
    Route::post('/reservasi/register', [ReservasiAuthController::class, 'register'])->middleware('throttle:5,1');

    // Google OAuth (Baris 90-92)
    Route::get('/auth/google', [SocialiteController::class, 'redirectToGoogle'])->name('auth.google');
    Route::get('/auth/google/callback', [SocialiteController::class, 'handleGoogleCallback'])->name('auth.google.callback');

    // Password Reset: User/Penyewa (Baris 94-98)
    Route::get('/forgot-password', [PenyewaPasswordResetController::class, 'showForgotPassword'])->name('password.request');
    Route::post('/forgot-password', [PenyewaPasswordResetController::class, 'sendResetLinkEmail'])->name('password.email');
    Route::get('/reset-password/{token}', [PenyewaPasswordResetController::class, 'showResetPassword'])->name('password.reset');
    Route::post('/reset-password', [PenyewaPasswordResetController::class, 'resetPassword'])->name('password.store');

    // Guest Portal: Admin (Baris 100-106)
    Route::get('/admin/login', [AdminLoginController::class, 'showLogin'])->name('admin.login');
    Route::post('/admin/login', [AdminLoginController::class, 'login'])->middleware('throttle:5,1');
    Route::get('/admin/forgot-password', [AdminPasswordResetController::class, 'showForgotPassword'])->name('admin.password.request');
    Route::post('/admin/forgot-password', [AdminPasswordResetController::class, 'sendResetLinkEmail'])->name('admin.password.email');
    Route::get('/admin/reset-password/{token}', [AdminPasswordResetController::class, 'showResetPassword'])->name('admin.password.reset');
    Route::post('/admin/reset-password', [AdminPasswordResetController::class, 'resetPassword'])->name('admin.password.update');

    // Guest Portal: Penyewa Login Direct (Baris 108-114)
    Route::get('/penyewa/login', [PenyewaLoginController::class, 'showLogin'])->name('penyewa.login');
    Route::post('/penyewa/login', [PenyewaLoginController::class, 'login'])->middleware('throttle:5,1');
    Route::get('/penyewa/forgot-password', [PenyewaPasswordResetController::class, 'showForgotPassword'])->name('penyewa.password.request');
    Route::post('/penyewa/forgot-password', [PenyewaPasswordResetController::class, 'sendResetLinkEmail'])->name('penyewa.password.email');
    Route::get('/penyewa/reset-password/{token}', [PenyewaPasswordResetController::class, 'showResetPassword'])->name('penyewa.password.reset');
    Route::post('/penyewa/reset-password', [PenyewaPasswordResetController::class, 'resetPassword'])->name('penyewa.password.update');
});
```
- Arti: Membungkus seluruh form login, registrasi, OAuth Google, dan lupa/reset password untuk tiga portal berbeda (`reservasi`, `admin`, `penyewa`) di dalam middleware `guest`. Semua aksi POST login dan register dipasangi batas `throttle:5,1` (maksimal 5 percobaan per menit).
- Fungsi: Middleware `guest` memanggil `PortalRedirectResolver::resolveAuthenticatedRedirect()` jika pengunjung sudah login. Untuk tamu asli, Laravel merender form portal yang sesuai atau memproses kredensial sambil membatasi serangan tebak password (brute force) lewat `throttle:5,1`. Rute reset password penyewa dibuatkan dua pasang URL (`/forgot-password` dan `/penyewa/forgot-password`) agar kompatibel dengan nama rute standar Laravel (`password.request`, `password.reset`) maupun tautan khusus portal penyewa.
- Kegunaan: Memisahkan jalur masuk calon penyewa/Google OAuth, admin kos, dan penghuni lama (termasuk akun yang dibuat manual oleh admin dan login pakai nomor HP/email) supaya tampilan dan pesan error masing-masing portal terarah.
- Manfaat & Dampak: Pembatasan `throttle:5,1` memperlambat percobaan brute force di keempat endpoint POST autentikasi. Jika `throttle:5,1` dilepas, bot bisa menembak ribuan kombinasi password per menit ke `/admin/login` atau `/penyewa/login`. Kalau `/auth/google/callback` berubah path tanpa memperbarui Google Cloud Console, login Google langsung gagal.

#### Baris 117-146: Pembukaan grup Panel Admin, profil/pengaturan, dan master data
```php
Route::middleware(['auth', 'role:admin', 'ensure.profile.complete', 'ensure.password.changed'])
    ->prefix('admin')
    ->name('admin.')
    ->group(function () {
        Route::get('/dashboard', [AdminDashboardController::class, 'index'])->name('dashboard');

        // Security & Profile (Baris 128-134)
        Route::get('/force-change-password', [AdminProfileController::class, 'showForceChangePassword'])->name('force-change-password');
        Route::post('/force-change-password', [AdminProfileController::class, 'updateForcePassword'])->name('force-change-password.update');
        Route::get('/profil', [AdminProfileController::class, 'edit'])->name('profile.edit');
        Route::patch('/profil', [AdminProfileController::class, 'update'])->name('profile.update');
        Route::get('/pengaturan-konten', [AdminSettingController::class, 'edit'])->name('settings.edit');
        Route::post('/pengaturan-konten', [AdminSettingController::class, 'update'])->name('settings.update');

        // Master Data Management (Baris 136-145)
        Route::resource('kamar', AdminKamarController::class);
        Route::patch('/kamar/{kamar}/status', [AdminKamarController::class, 'updateStatus'])->name('kamar.updateStatus');
        Route::post('/kamar/{id}/restore', [AdminKamarController::class, 'restore'])->name('kamar.restore');
        Route::get('/fasilitas-list', [AdminFasilitasController::class, 'listHtml'])->name('fasilitas.listHtml');
        Route::resource('fasilitas', AdminFasilitasController::class)->except(['create', 'show', 'edit']);
        Route::resource('reviews', AdminCustomerReviewController::class)->except(['show']);
        Route::resource('peraturan', AdminPeraturanController::class)->except(['show']);
        Route::resource('gallery', AdminGalleryController::class)->except(['show']);
        Route::resource('faq', AdminFaqController::class)->except(['show']);
```
- Arti: Membuka grup URL berawalan `/admin` dan nama rute berawalan `admin.` dengan empat middleware pengaman sekaligus (`auth`, `role:admin`, `ensure.profile.complete`, `ensure.password.changed`). Di dalamnya terdaftar dashboard admin, ganti password paksa, profil admin, CMS pengaturan konten, serta CRUD seluruh data master (kamar, fasilitas, ulasan, peraturan, galeri, FAQ).
- Fungsi: Setiap request ke `/admin/*` harus melewati verifikasi login, role wajib `admin`, kelengkapan profil, dan status password sudah diganti (dengan pengecualian rute `admin.force-change-password*` di dalam middleware `EnsurePasswordChanged`). `Route::resource(...)` otomatis membangkitkan rute RESTful (index, create, store, show, edit, update, destroy), dan `->except([...])` membuang halaman yang memang tidak dipakai (misalnya fasilitas dikelola lewat modal di halaman index sehingga tidak butuh halaman `create`/`edit` terpisah). Parameter `{id}` pada `kamar.restore` sengaja tidak memakai model binding `{kamar}` karena record yang sudah di-soft-delete akan gagal ditemukan oleh binding default dan membalas 404.
- Kegunaan: Menyediakan seluruh modul pengelolaan profil bisnis kos, kamar beserta ubah status cepat dan restore sampah, hingga fasilitas berbasis HTML partial (`fasilitas.listHtml`).
- Manfaat & Dampak: Pemakaian `{id}` (bukan `{kamar}`) pada rute restore mencegah error 404 saat memulihkan kamar yang terhapus sementara. Jika middleware `role:admin` dicabut dari grup ini, akun penyewa bisa mengakses seluruh panel admin.

#### Baris 147-178: Rute operasional penyewa, reservasi, keuangan, keluhan, kalender, dan laporan admin
```php
        // Tenant & Reservation Operations (Baris 147-161)
        Route::get('/penyewa/export-pdf', [AdminPenyewaController::class, 'exportPdf'])->name('penyewa.exportPdf');
        Route::get('/penyewa/export-csv', [AdminPenyewaController::class, 'exportCsv'])->name('penyewa.exportCsv');
        Route::get('/penyewa/exportPdf', [AdminPenyewaController::class, 'exportPdf']);
        Route::get('/penyewa/exportCsv', [AdminPenyewaController::class, 'exportCsv']);
        Route::resource('penyewa', AdminPenyewaController::class);
        Route::get('/penyewa/{penyewa}/checkout', [AdminPenyewaController::class, 'checkoutForm'])->name('penyewa.checkout.form');
        Route::post('/penyewa/{penyewa}/checkout', [AdminPenyewaController::class, 'processCheckout'])->name('penyewa.checkout.process');
        Route::post('/penyewa/{penyewa}/perpanjang', [AdminPenyewaController::class, 'perpanjang'])->name('penyewa.perpanjang');
        Route::post('/penyewa/{id}/restore', [AdminPenyewaController::class, 'restore'])->name('penyewa.restore');

        Route::resource('reservasi', AdminReservasiController::class)->only(['index', 'show', 'destroy']);
        Route::post('/reservasi/{reservasi}/konfirmasi', [AdminReservasiController::class, 'konfirmasi'])->name('reservasi.konfirmasi');
        Route::post('/reservasi/{reservasi}/batal', [AdminReservasiController::class, 'batal'])->name('reservasi.batal');
        Route::post('/reservasi/{id}/restore', [AdminReservasiController::class, 'restore'])->name('reservasi.restore');

        // Financial & Complaints (Baris 163-170)
        Route::resource('tagihan', AdminTagihanController::class)->only(['index', 'show']);
        Route::post('/tagihan/{tagihan}/konfirmasi-cash', [AdminTagihanController::class, 'konfirmasiCash'])->name('tagihan.konfirmasiCash');
        Route::get('/nota/{pembayaran}/cetak', [AdminTagihanController::class, 'cetakNota'])->name('nota.cetak');
        Route::get('/pengeluaran/export-pdf', [AdminPengeluaranController::class, 'exportPdf'])->name('pengeluaran.exportPdf');
        Route::get('/pengeluaran/export-excel', [AdminPengeluaranController::class, 'exportExcel'])->name('pengeluaran.exportExcel');
        Route::resource('pengeluaran', AdminPengeluaranController::class);
        Route::resource('keluhan', AdminKeluhanController::class)->only(['index', 'show', 'update']);

        // Calendar & Reports (Baris 172-177)
        Route::get('/kalender', [AdminCalendarController::class, 'index'])->name('calendar.index');
        Route::get('/kalender/events', [AdminCalendarController::class, 'getEvents'])->name('calendar.events');
        Route::get('/laporan', [AdminLaporanController::class, 'index'])->name('laporan.index');
        Route::get('/laporan/export-pdf', [AdminLaporanController::class, 'exportPdf'])->name('laporan.exportPdf');
        Route::get('/laporan/export-excel', [AdminLaporanController::class, 'exportExcel'])->name('laporan.exportExcel');
```
- Arti: Mendaftarkan rute ekspor dan CRUD penyewa (termasuk checkout, perpanjang sewa, dan restore), pengelolaan reservasi (konfirmasi jadi penyewa aktif, batal, restore), penagihan & konfirmasi bayar tunai, cetak nota, pengeluaran beserta ekspor PDF/Excel, penanganan keluhan, kalender okupansi, serta laporan keuangan.
- Fungsi: Perhatikan urutan deklarasi: rute statis `/penyewa/export-pdf`, `/penyewa/export-csv` (plus alias camelCase `exportPdf`/`exportCsv` untuk kompatibilitas link lama) serta `/pengeluaran/export-pdf` dan `/pengeluaran/export-excel` ditaruh DI ATAS `Route::resource(...)`. Urutan ini membuat router mencocokkan path statis lebih dulu sebelum menangkapnya sebagai parameter wildcard `show` (`/penyewa/{penyewa}` atau `/pengeluaran/{pengeluaran}`).
- Kegunaan: Menggerakkan seluruh siklus operasional harian pengelola kos: mulai dari terima booking, konfirmasi masuk, terima pembayaran tunai, cetak kuitansi, catat pengeluaran, tanggapi komplain, lihat jadwal kalender, sampai unduh laporan bulanan.
- Manfaat & Dampak: Kalau baris export dipindah ke bawah `Route::resource('penyewa', ...)` atau `Route::resource('pengeluaran', ...)`, Laravel akan mengira string `"export-pdf"` adalah ID model lalu melempar 404 ModelNotFoundException.

#### Baris 179-195: Rute komunikasi tamu, notifikasi broadcast, dan audit log khusus admin
```php
        // Communication & Log Management
        Route::get('/guest-chats', [AdminGuestChatController::class, 'index'])->name('guest-chats.index');
        Route::get('/guest-chats/threads', [AdminGuestChatController::class, 'listThreads'])->name('guest-chats.threads');
        Route::get('/guest-chats/{thread}/messages', [AdminGuestChatController::class, 'fetchMessages'])->name('guest-chats.messages');
        Route::post('/guest-chats/{thread}/send', [AdminGuestChatController::class, 'sendMessage'])->name('guest-chats.send');
        Route::post('/guest-chats/{thread}/close', [AdminGuestChatController::class, 'closeThread'])->name('guest-chats.close');
        Route::delete('/guest-chats/{thread}', [AdminGuestChatController::class, 'destroy'])->name('guest-chats.destroy');

        Route::get('/notifikasi', [AdminNotifikasiController::class, 'index'])->name('notifikasi.index');
        Route::post('/notifikasi/broadcast', [AdminNotifikasiController::class, 'broadcast'])->name('notifikasi.broadcast');
        Route::post('/notifikasi/{log}/retry', [AdminNotifikasiController::class, 'retry'])->name('notifikasi.retry');
        Route::delete('/notifikasi/pengumuman/{pengumuman}', [AdminNotifikasiController::class, 'destroyPengumuman'])->name('notifikasi.destroyPengumuman');

        Route::get('/notifikasi-khusus', [AdminNotifikasiKhususController::class, 'index'])->name('notifikasi-khusus.index');
        Route::delete('/notifikasi-khusus/clear', [AdminNotifikasiKhususController::class, 'clearAll'])->name('notifikasi-khusus.clear');
        Route::delete('/notifikasi-khusus/{notifikasi}', [AdminNotifikasiKhususController::class, 'destroy'])->name('notifikasi-khusus.destroy');
    });
```
- Arti: Mendaftarkan panel balas live chat pengunjung (daftar thread, ambil pesan, kirim balasan, tutup thread, hapus thread), pusat notifikasi/broadcast WA-Email beserta tombol retry log gagal dan hapus pengumuman, serta halaman audit log `notifikasi-khusus` (tampil, hapus semua, hapus satuan).
- Fungsi: `guest-chats/threads` ditaruh sebelum `{thread}` agar tidak dianggap parameter ID. Demikian juga `DELETE /notifikasi-khusus/clear` diletakkan sebelum `DELETE /notifikasi-khusus/{notifikasi}` supaya permintaan bersihkan semua tidak salah masuk ke method `destroy()`.
- Kegunaan: Memungkinkan admin membalas pertanyaan calon penyewa dari widget landing secara real-time, mengirim pengumuman massal ke penghuni, mencoba ulang kiriman WA/Email yang sempat gagal, dan memantau log aktivitas sistem.
- Manfaat & Dampak: Urutan rute yang rapi menghindari tabrakan wildcard pada aksi massal (`clear`). Jika `clear` berada di bawah `{notifikasi}`, fitur bersihkan log akan selalu gagal dengan 404.

#### Baris 197-237: Portal Penyewa (`penyewa.*`) dan redirect kompatibilitas URL lama
```php
Route::middleware(['auth', 'role:penyewa', 'ensure.profile.complete', 'ensure.password.changed'])
    ->prefix('penyewa')
    ->name('penyewa.')
    ->group(function () {
        // Pending Tenant Access (Baris 206-211)
        Route::get('/reservasi-dashboard', [PenyewaDashboardController::class, 'dashboardPending'])->name('reservasi.dashboard');
        Route::post('/reservasi', [PenyewaReservasiController::class, 'store'])->name('reservasi.store');
        Route::resource('keluhan', PenyewaKeluhanController::class)->only(['index', 'create', 'store', 'show']);
        Route::get('/peraturan', [PenyewaDashboardController::class, 'peraturan'])->name('peraturan');
        Route::get('/notifikasi', [PenyewaNotifikasiController::class, 'index'])->name('notifikasi.index');

        // Reservasi & Chat Detail Routes (Baris 213-221)
        Route::get('/reservasi/pemesanan', [PenyewaReservasiController::class, 'index'])->name('reservasi.index');
        Route::get('/reservasi/pembayaran', [PenyewaReservasiController::class, 'riwayatPembayaran'])->name('pembayaran');
        Route::get('/reservasi/riwayat-chat', [PenyewaReservasiController::class, 'riwayatChat'])->name('chat.history');
        Route::get('/reservasi/{reservasi}', [PenyewaReservasiController::class, 'show'])->name('reservasi.show');
        Route::get('/reservasi/{reservasi}/pembayaran', [PenyewaReservasiController::class, 'show'])->name('reservasi.pembayaran');
        Route::post('/reservasi/{reservasi}/token', [SnapTokenController::class, 'generateReservasi'])->middleware('throttle:15,1')->name('reservasi.pembayaran.token');
        Route::post('/reservasi/{reservasi}/batal', [PenyewaReservasiController::class, 'batal'])->name('reservasi.batal');
        Route::get('/reservasi/{reservasi}/chat', [PenyewaReservasiController::class, 'chat'])->name('reservasi.chat');

        // Active Tenant Restricted Access (Baris 223-229)
        Route::middleware('ensure.tenant.active')->group(function () {
            Route::get('/dashboard', [PenyewaDashboardController::class, 'index'])->name('dashboard');
            Route::resource('tagihan', PenyewaTagihanController::class)->only(['index', 'show']);
            Route::get('/nota/{pembayaran}/cetak', [PenyewaTagihanController::class, 'cetakNota'])->name('nota.cetak');
            Route::post('/pembayaran/{tagihan}/token', [SnapTokenController::class, 'generate'])->middleware('throttle:15,1')->name('pembayaran.token');
        });
    });

// Compatibility Redirects for legacy tenant URLs (GET only) (Baris 232-237)
Route::middleware(['auth', 'role:penyewa'])->group(function () {
    Route::get('/penyewa/reservasi', fn() => redirect('/penyewa/reservasi/pemesanan'));
    Route::get('/penyewa/pembayaran', fn() => redirect('/penyewa/reservasi/pembayaran'));
    Route::get('/penyewa/riwayat-chat', fn() => redirect('/penyewa/reservasi/riwayat-chat'));
});
```
- Arti: Membuka portal khusus role `penyewa` dengan prefiks `/penyewa` dan nama `penyewa.`. Di dalamnya ada dua tingkat akses: akses untuk calon penghuni/penyewa pending (buat reservasi, bayar DP/lunas via Midtrans, chat, lihat peraturan, keluhan, notifikasi) dan sub-grup berpagar `ensure.tenant.active` khusus penghuni yang kontraknya sudah aktif (dashboard penghuni, daftar/detail tagihan bulanan, cetak nota, buat token bayar tagihan). Baris 233-237 menjaga 3 URL lama agar dialihkan rapi ke struktur URL baru.
- Fungsi: Tiga rute statis `/reservasi/pemesanan`, `/reservasi/pembayaran`, dan `/reservasi/riwayat-chat` ditaruh sebelum `/reservasi/{reservasi}` supaya tidak tertangkap sebagai ID reservasi. Dua endpoint pembangkit Snap Token Midtrans (`generateReservasi` dan `generate`) diberi rate limit `throttle:15,1` (maksimal 15 kali per menit).
- Kegunaan: Memisahkan pengalaman calon penghuni yang baru memesan kamar dengan penghuni aktif yang sudah punya tagihan bulanan, sambil membatasi spam permintaan token ke API Midtrans.
- Manfaat & Dampak: Pemisahan `ensure.tenant.active` memastikan user yang baru daftar akun belum bisa membuka halaman tagihan atau dashboard penghuni aktif. Tanpa `throttle:15,1` pada endpoint token Midtrans, pengguna atau skrip iseng bisa membanjiri API Midtrans dan memicu limit dari penyedia pembayaran.

#### Baris 239-296: Rute bersama user terautentikasi, chat-box, dan alias reservasi lama
```php
Route::middleware('auth')->group(function () {
    // Profile Completion Workflow (Baris 245-247)
    Route::get('/profil/complete', [ProfileCompletionController::class, 'showForm'])->name('profil.complete');
    Route::post('/profil/complete', [ProfileCompletionController::class, 'store'])->name('profil.complete.store');

    // Profile Management (Baris 249-259)
    Route::middleware('ensure.profile.complete')->group(function () {
        Route::get('/profile', [ProfileController::class, 'edit'])->name('profile.edit');
        Route::patch('/profile', [ProfileController::class, 'update'])->name('profile.update');
        Route::delete('/profile', [ProfileController::class, 'destroy'])->name('profile.destroy');

        // Aliases for Tenant Profile Routes
        Route::get('/penyewa/profile', [ProfileController::class, 'edit'])->name('penyewa.profile.edit');
        Route::patch('/penyewa/profile', [ProfileController::class, 'update'])->name('penyewa.profile.update');
        Route::delete('/penyewa/profile', [ProfileController::class, 'destroy'])->name('penyewa.profile.destroy');
    });

    Route::get('/dashboard', [DashboardRedirectController::class, 'redirect'])
        ->middleware('ensure.profile.complete')
        ->name('dashboard');

    // Email Verification & Password Confirmation (Baris 265-271)
    Route::get('verify-email', EmailVerificationPromptController::class)->name('verification.notice');
    Route::get('verify-email/{id}/{hash}', VerifyEmailController::class)->middleware(['signed', 'throttle:6,1'])->name('verification.verify');
    Route::post('email/verification-notification', [EmailVerificationNotificationController::class, 'store'])->middleware('throttle:6,1')->name('verification.send');
    Route::get('confirm-password', [ConfirmablePasswordController::class, 'show'])->name('password.confirm');
    Route::post('confirm-password', [ConfirmablePasswordController::class, 'store']);
    Route::put('password', [PasswordController::class, 'update'])->name('password.update');

    // Portal Dedicated Logouts (Baris 273-277)
    Route::post('/reservasi/logout', [ReservasiAuthController::class, 'logout'])->name('reservasi.logout');
    Route::post('/admin/logout', [AdminLoginController::class, 'logout'])->name('admin.logout');
    Route::post('/penyewa/logout', [PenyewaLoginController::class, 'logout'])->name('penyewa.logout');
    Route::post('/logout', [ReservasiAuthController::class, 'logout'])->name('logout');

    // Authenticated Realtime Chat Web Endpoint (Baris 279-285)
    Route::prefix('chat-box/{reservasi}')->group(function () {
        Route::get('/', [ChatController::class, 'fetch'])->middleware('throttle:120,1')->name('api.chat.fetch');
        Route::post('/', [ChatController::class, 'send'])->middleware('throttle:30,1')->name('api.chat.send');
        Route::get('/fetch', [ChatController::class, 'fetch'])->middleware('throttle:120,1')->name('chat.fetch');
        Route::post('/send', [ChatController::class, 'send'])->middleware('throttle:30,1')->name('chat.send');
    });

    // Legacy Route Aliases for Reservation (Baris 287-291)
    Route::get('/penyewa/reservasi-alias/{reservasi}', [PenyewaReservasiController::class, 'show'])->name('reservasi.show');
    Route::get('/penyewa/reservasi-alias/{reservasi}/pembayaran', [PenyewaReservasiController::class, 'show'])->name('reservasi.pembayaran');
    Route::get('/penyewa/reservasi-alias/{reservasi}/chat', [PenyewaReservasiController::class, 'chat'])->name('reservasi.chat');
    Route::post('/penyewa/reservasi-alias/{reservasi}/token', [SnapTokenController::class, 'generateReservasi'])->middleware('throttle:15,1')->name('reservasi.pembayaran.token');
});
```
- Arti: Membungkus seluruh rute yang butuh login tetapi berlaku lintas role atau sebelum profil selesai diisi: form lengkapi profil, halaman edit/hapus profil (beserta alias `/penyewa/profile`), pengarah `/dashboard`, verifikasi email & ganti password Breeze, empat endpoint POST logout agar tiap portal balik ke halaman login masing-masing, endpoint polling & kirim pesan `chat-box/{reservasi}`, dan 4 alias rute reservasi lama tanpa prefiks `penyewa.`.
- Fungsi: Rute `/profil/complete` sengaja berada di luar middleware `ensure.profile.complete` agar tidak terjadi infinite redirect saat user baru (misalnya dari Google OAuth) diminta melengkapi NIK dan nomor HP. Pada `chat-box/{reservasi}`, polling `GET` diizinkan sampai 120 kali/menit agar chat tetap responsif, sedangkan `POST` kirim pesan dibatasi 30 kali/menit untuk meredam spam. Verifikasi email memakai middleware `signed` untuk memastikan tautan verifikasi tidak dimodifikasi.
- Kegunaan: Menjaga konsistensi alur pasca-login (redirect `/dashboard` ke portal sesuai role/status), logout yang tidak nyasar portal, obrolan dua arah antara admin dan calon penyewa pada satu reservasi, serta kompatibilitas nama rute lama (`reservasi.show`, `reservasi.chat`, `reservasi.pembayaran.token`) yang mungkin masih dipanggil di view atau test.
- Manfaat & Dampak: Menaruh `chat-box/{reservasi}` di `web.php` (bukan `api.php`) membuat autentikasi session cookie dan CSRF otomatis aktif tanpa perlu token API tambahan, sementara otorisasi siapa yang boleh mengakses `{reservasi}` tetap dijaga di dalam `ChatController`. Catatan penting: empat rute alias di baris 288-291 hanya diproteksi `auth` (tanpa `role:penyewa`), sehingga penjagaan kepemilikan di dalam `PenyewaReservasiController` dan `SnapTokenController` (`ReservasiPolicy`) sangat menentukan agar user lain tidak bisa mengintip reservasi orang lain.

**Catatan Baris Kritis**
- Baris 86, 88, 102, 110: Rate limit `throttle:5,1` adalah tameng utama terhadap brute-force login/register di semua portal.
- Baris 148-152 & 167-169 & 192-194: Urutan rute statis (`export-pdf`, `export-csv`, `export-excel`, `clear`) wajib selalu di atas rute parameter wildcard `{penyewa}`, `{pengeluaran}`, `{notifikasi}`.
- Baris 219, 228, 291: Endpoint generate Snap Token Midtrans dibatasi `throttle:15,1` untuk mencegah penyalahgunaan kuota API Midtrans.
- Baris 288-291: Rute legacy alias ini tidak dibungkus `role:penyewa` maupun `ensure.profile.complete`, sehingga keamanan aksesnya sepenuhnya bergantung pada pemeriksaan Policy di `PenyewaReservasiController` dan `SnapTokenController`.

---

## `routes/api.php` (43 baris)

**Konteks File**
File ini memuat endpoint HTTP stateless yang otomatis mendapat prefiks `/api` dan grup middleware `api` dari `bootstrap/app.php`. Fokusnya ada pada webhook pembayaran Midtrans, pengecekan ketersediaan kamar publik, serta API widget live chat tamu tanpa akun.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Import request, facade, controller API, dan middleware signature Midtrans
```php
<?php

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\Api\MidtransCallbackController;
use App\Http\Controllers\Api\MidtransReservasiCallbackController;
use App\Http\Controllers\Api\GuestChatApiController;
use App\Http\Controllers\Api\ChatController;
use App\Http\Controllers\Public\LandingController;
use App\Http\Middleware\VerifyMidtransSignature;
```
- Arti: Mengimpor class yang dibutuhkan untuk seluruh endpoint API.
- Fungsi: Mendaftarkan alias class controller dan middleware `VerifyMidtransSignature`. (Sebagai catatan observasi langsung dari file, import `ChatController` pada baris 8 saat ini tidak dipakai di `api.php` karena endpoint chat reservasi sudah dipindahkan ke `routes/web.php`.)
- Kegunaan: Menyiapkan referensi class untuk webhook pembayaran, cek ketersediaan, dan live chat tamu.
- Manfaat & Dampak: Import yang tidak terpakai (`ChatController`) tidak menyebabkan error runtime, tetapi boleh dibersihkan nanti agar file tetap rapi.

#### Baris 18-21: Endpoint info user terautentikasi Sanctum
```php
// Authenticated User Info
Route::middleware('auth:sanctum')->get('/user', function (Request $request) {
    return $request->user();
});
```
- Arti: Membuka endpoint `GET /api/user` yang dijaga guard `auth:sanctum` dan langsung mengembalikan objek JSON user yang sedang terautentikasi.
- Fungsi: Jika klien mengirim token Sanctum/session yang valid, Laravel menyerialisasi model `User` (dengan field `$hidden` seperti `password` otomatis disembunyikan) menjadi JSON.
- Kegunaan: Endpoint bawaan skeleton Laravel API yang siap dipakai bila aplikasi kelak diintegrasikan dengan klien mobile atau SPA berbasis token.
- Manfaat & Dampak: Guard `auth:sanctum` mencegah kebocoran data user ke pengunjung anonim (membalas 401 jika tidak ada kredensial sah).

#### Baris 23-30: Endpoint webhook pembayaran Midtrans (server-to-server)
```php
// Midtrans Webhooks (Server-to-Server)
Route::middleware(VerifyMidtransSignature::class)->group(function () {
    Route::post('/midtrans/callback', [MidtransCallbackController::class, 'handle'])
        ->name('api.midtrans.callback');

    Route::post('/midtrans/callback-reservasi', [MidtransReservasiCallbackController::class, 'handle'])
        ->name('api.midtrans.callback-reservasi');
});
```
- Arti: Membuka dua rute POST untuk menerima notifikasi status transaksi dari server Midtrans: satu untuk pembayaran tagihan bulanan (`/api/midtrans/callback`) dan satu untuk pembayaran DP/lunas reservasi (`/api/midtrans/callback-reservasi`), keduanya dijaga middleware `VerifyMidtransSignature`.
- Fungsi: Sebelum masuk ke controller, `VerifyMidtransSignature` menghitung ulang hash SHA-512 dari `order_id + status_code + gross_amount + server_key` lalu membandingkannya secara konstan (`hash_equals`) dengan `signature_key` di payload Midtrans. Hanya payload asli dari Midtrans yang lolos ke method `handle()`.
- Kegunaan: Mengubah status tagihan atau reservasi menjadi `dp`/`lunas` otomatis begitu penyewa menyelesaikan pembayaran QRIS, Virtual Account, atau e-wallet, lalu memicu pencatatan `Pembayaran` dan notifikasi lunas.
- Manfaat & Dampak: Ini adalah titik paling sensitif pada alur uang aplikasi. Jika middleware `VerifyMidtransSignature` sampai terlepas dari grup ini, pihak luar bisa mengirim JSON palsu berstatus `settlement` untuk melunasi tagihan atau reservasi tanpa membayar sepeser pun.

#### Baris 32-34: API publik cek ketersediaan kamar
```php
// Public Availability Check API
Route::post('/cek-ketersediaan', [LandingController::class, 'cekKetersediaan'])
    ->name('api.cekKetersediaan');
```
- Arti: Membuka `POST /api/cek-ketersediaan` yang memanggil `LandingController::cekKetersediaan()`.
- Fungsi: Menerima ID kamar, tanggal masuk, dan durasi sewa lalu mengembalikan respons JSON apakah kamar bebas bentrok jadwal pada rentang tersebut.
- Kegunaan: Dipakai oleh halaman publik dan skrip pengecekan cepat tanpa perlu melewati form submit penuh halaman web.
- Manfaat & Dampak: Memudahkan integrasi AJAX stateless; validasi input tetap dijalankan di `CekKetersediaanRequest` pada controller.

#### Baris 36-41: Grup API live chat tamu tanpa login (`guest-chat`)
```php
// Public Guest Chat API Routes
Route::controller(GuestChatApiController::class)->prefix('guest-chat')->name('guest-chat.')->group(function () {
    Route::post('/start', 'startThread')->middleware('throttle:5,1')->name('start');
    Route::get('/messages', 'fetchMessages')->middleware('throttle:guest_chat_limiter')->name('messages');
    Route::post('/send', 'sendMessage')->middleware('throttle:guest_chat_limiter')->name('send');
});
```
- Arti: Mengelompokkan tiga endpoint untuk widget live chat pengunjung di bawah awalan `/api/guest-chat` dan nama `guest-chat.*`: mulai percakapan baru (`POST /start`), ambil daftar pesan (`GET /messages`), dan kirim pesan (`POST /send`).
- Fungsi: Pembuatan thread baru dibatasi ketat maksimal 5 kali per menit (`throttle:5,1`) agar database tidak dibanjiri thread spam. Sementara `fetchMessages` dan `sendMessage` memakai rate limiter kustom `guest_chat_limiter` yang didefinisikan di `AppServiceProvider` (membatasi berdasarkan hash SHA-256 token chat atau IP, sambil meloloskan admin).
- Kegunaan: Menjadi backend utama untuk widget `resources/js/components/guest-chat.js` di halaman landing agar calon penyewa bisa bertanya langsung ke admin sebelum membuat akun.
- Manfaat & Dampak: Tanpa dua lapis rate limit ini, bot dapat memenuhi tabel `guest_chat_threads` dan `guest_chat_messages` dalam hitungan detik.

**Catatan Baris Kritis**
- Baris 24-30: `VerifyMidtransSignature` adalah gerbang keamanan finansial utama. Jangan pernah mengubah path atau mencabut middleware ini tanpa menyesuaikan konfigurasi `X-Override-Notification` di `MidtransService` dan pengecualian CSRF di `bootstrap/app.php`.
- Baris 38-40: Rate limit `throttle:5,1` dan `guest_chat_limiter` melindungi endpoint publik tanpa autentikasi dari spam database.

---

## `routes/console.php` (78 baris)

**Konteks File**
File ini mendefinisikan command closure Artisan bawaan (`inspire`) sekaligus seluruh 9 tugas terjadwal (cron scheduler) operasional `asri-boarding-house` yang dieksekusi oleh `php artisan schedule:run` setiap menit di server.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Import facade dan command contoh `inspire`
```php
<?php

use Illuminate\Foundation\Inspiring;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Schedule;
use Illuminate\Support\Facades\Log;

Artisan::command('inspire', function () {
    $this->comment(Inspiring::quote());
})->purpose('Display an inspiring quote');
```
- Arti: Mengimpor class pendukung CLI/scheduler lalu mendaftarkan command bawaan Laravel `php artisan inspire` yang mencetak satu kutipan motivasi ke terminal.
- Fungsi: `Artisan::command(...)` mendaftarkan perintah berbasis closure langsung tanpa perlu membuat file class di `app/Console/Commands/`.
- Kegunaan: Perintah standar bawaan instalasi Laravel, sering dipakai sekadar tes cepat apakah `php artisan` berjalan normal di server.
- Manfaat & Dampak: Tidak berdampak ke fitur bisnis kos apabila dihapus, namun dibiarkan tetap ada sebagai utilitas ringan.

#### Baris 18-32: Jadwal otomasi penagihan bulanan dan pemrosesan keterlambatan/denda
```php
// Billing & Payment Automation
Schedule::command('tagihan:generate-bulanan')
    ->monthlyOn(1, '00:05')
    ->timezone('Asia/Jakarta')
    ->withoutOverlapping()
    ->runInBackground()
    ->onSuccess(fn() => Log::info("Tagihan bulanan berhasil dibuat otomatis."));

Schedule::command('tagihan:proses-keterlambatan')
    ->dailyAt('01:00')
    ->timezone('Asia/Jakarta')
    ->withoutOverlapping()
    ->runInBackground()
    ->onSuccess(fn() => Log::info("Proses keterlambatan berhasil dijalankan."))
    ->onFailure(fn() => Log::error("Proses keterlambatan gagal dijalankan."));
```
- Arti: Menjadwalkan pembuatan tagihan bulanan setiap tanggal 1 pukul 00:05 WIB, dan pengecekan keterlambatan plus denda setiap hari pukul 01:00 WIB. Keduanya dipasang anti-tumpuk (`withoutOverlapping`), berjalan paralel di latar belakang (`runInBackground`), dan menulis hasil sukses/gagal ke log Laravel.
- Fungsi: Setiap kali cron server memanggil `schedule:run`, Laravel mengecek apakah jam WIB saat ini cocok dengan jadwal. `withoutOverlapping()` memasang mutex lock di cache agar proses yang sama tidak berjalan dua kali bersamaan jika eksekusi sebelumnya masih berlangsung. `runInBackground()` membuat perintah tidak memblokir jadwal cron lain yang jatuh pada menit yang sama.
- Kegunaan: Mengotomatiskan siklus penagihan penghuni aktif (`BillingService::generateTagihanBulanan()`) di awal bulan dan eskalasi status terlambat, reminder WA/Email, serta denda 5% (`BillingService::prosesKeterlambatan()`).
- Manfaat & Dampak: Jam `00:05` (bukan `00:00` tepat) dan `01:00` memberi jeda aman antar pergantian tanggal dan antara pembuatan tagihan dengan pengecekan keterlambatan. Tanpa `timezone('Asia/Jakarta')`, jadwal akan mengikuti UTC (meleset 7 jam). Tanpa `withoutOverlapping()`, potensi race condition pembuatan tagihan atau pemrosesan denda ganda bisa muncul saat beban server tinggi.

#### Baris 34-45: Jadwal pengingat habis kontrak dan pembatalan reservasi kedaluwarsa
```php
// Contract & Reservation Lifecycle
Schedule::command('kontrak:reminder-habis')
    ->dailyAt('08:00')
    ->timezone('Asia/Jakarta')
    ->withoutOverlapping()
    ->runInBackground();

Schedule::command('reservasi:cancel-expired')
    ->hourly()
    ->timezone('Asia/Jakarta')
    ->withoutOverlapping()
    ->runInBackground();
```
- Arti: Menjalankan pengingat masa sewa akan habis setiap pagi pukul 08:00 WIB, dan pengecekan pembatalan reservasi yang belum dibayar melewati batas waktu setiap satu jam sekali.
- Fungsi: `kontrak:reminder-habis` memicu pengecekan kontrak H-14 dan H-7 di jam kerja pagi yang sopan untuk mengirim WhatsApp/Email ke penghuni. `reservasi:cancel-expired` memeriksa reservasi berstatus `pending` yang sudah lewat `config('reservasi.expire_hours', 24)` jam lalu menandainya batal.
- Kegunaan: Membantu admin mengingatkan perpanjangan kontrak tepat waktu sekaligus melepaskan kembali slot kamar yang di-booking calon penyewa tetapi tidak kunjung dibayar.
- Manfaat & Dampak: Kalau `reservasi:cancel-expired` berhenti jalan, kamar bisa terkunci selamanya oleh booking pending yang ditinggal pergi pengunjung. Jam `08:00` WIB pada reminder menghindari pesan WA terkirim tengah malam yang mengganggu penghuni.

#### Baris 47-77: Lima jadwal pemeliharaan dan bersih-bersih data berkala
```php
// Maintenance & System Cleanup Tasks
Schedule::command('log-notifikasi:clear')
    ->dailyAt('02:00')
    ->timezone('Asia/Jakarta')
    ->withoutOverlapping()
    ->runInBackground();

Schedule::command('chat-guest:prune')
    ->dailyAt('03:00')
    ->timezone('Asia/Jakarta')
    ->withoutOverlapping()
    ->runInBackground();

Schedule::command('session:cleanup')
    ->dailyAt('01:30')
    ->timezone('Asia/Jakarta')
    ->withoutOverlapping()
    ->runInBackground()
    ->description('session-cleanup');

Schedule::command('log:truncate')
    ->weekly()
    ->timezone('Asia/Jakarta')
    ->withoutOverlapping()
    ->runInBackground();

Schedule::command('abh:purge-trash')
    ->monthly()
    ->timezone('Asia/Jakarta')
    ->withoutOverlapping()
    ->runInBackground();
```
- Arti: Menjadwalkan lima pekerjaan rumah tangga sistem pada jam sepi dini hari: bersihkan sesi kedaluwarsa di DB jam 01:30 WIB, hapus log notifikasi lawas jam 02:00 WIB, pangkas guest chat yang sudah ditutup jam 03:00 WIB, potong file `laravel.log` mingguan, dan bersihkan permanen data soft-delete lama (`abh:purge-trash`) setiap bulan.
- Fungsi: Tiap jadwal ditempatkan di jam dini hari berbeda (`01:00`, `01:30`, `02:00`, `03:00`) agar beban I/O database tidak menumpuk di satu menit yang sama. Pada `session:cleanup`, ditambah `->description('session-cleanup')` agar nama mutex/tampilan di `php artisan schedule:list` langsung terbaca jelas.
- Kegunaan: Menjaga ukuran tabel `sessions`, `log_notifikasi`, `guest_chat_threads`, file log disk, serta sampah `deleted_at` pada tabel `kamar`/`penyewa`/`reservasi`/`users` tidak membengkak seiring waktu operasional kos.
- Manfaat & Dampak: Mencegah disk penuh dan query melambat di hosting. Khusus `abh:purge-trash`, karena menghapus data soft-delete secara permanen (`forceDelete`), retensi di dalam command-nya wajib selalu terjaga agar riwayat transaksi aktif tidak ikut terhapus.

**Catatan Baris Kritis**
- Baris 19-32: Dua jadwal billing ini berhubungan langsung dengan uang dan denda. Pastikan cron server benar-benar menjalankan `* * * * * php artisan schedule:run` dan cache driver mendukung lock untuk `withoutOverlapping()`.
- Baris 73-77: `abh:purge-trash` melakukan penghapusan permanen data soft-delete bulanan; pastikan retensi hari di `app/Console/Commands/AbhPurgeTrash.php` selalu sesuai kebijakan audit keuangan kos.
