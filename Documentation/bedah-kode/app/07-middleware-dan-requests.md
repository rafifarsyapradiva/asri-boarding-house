[Kembali ke indeks master app/](../kode-app.md)

# Klaster 07: Middleware dan Form Requests (`app/Http/Middleware` & `app/Http/Requests`)

Dokumen ini membedah 20 file di lapis gerbang HTTP aplikasi `asri-boarding-house`, terdiri dari 5 kelas middleware penyaring request dan 15 file Form Request (termasuk 1 trait sanitasi input). Setiap blok kode diurai berurutan dari baris pertama sampai baris penutup agar alur otorisasi, pengecekan webhook, sanitasi, dan validasi form kelihatan jelas tanpa tebak-tebakan.

## `app/Http/Middleware/EnsurePasswordChanged.php` (62 baris)

**Konteks File**
Middleware ini didaftarkan di `bootstrap/app.php` memakai alias `ensure.password.changed`, lalu dipasang pada grup rute portal admin dan portal penyewa di `routes/web.php`. Tugas utamanya menahan user yang masih membawa flag `require_password_change = true` di tabel `users` supaya mengganti kata sandi bawaan dulu sebelum bisa membuka fitur lain.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan impor kelas middleware
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;
```
- Arti: Baris pembuka PHP yang menaruh file ini ke namespace `App\Http\Middleware` sambil menarik tiga tipe kelas bawaan (`Closure`, `Request`, dan `Response`).
- Fungsi: Memberitahu autoloader PSR-4 lokasi kelas dan menyiapkan type-hint standar Laravel 12 untuk method `handle()`.
- Kegunaan: Dipakai sebagai fondasi kontrak pipeline middleware HTTP pada portal admin dan penyewa.
- Manfaat & Dampak: Type-hint `Symfony\Component\HttpFoundation\Response` mengizinkan middleware mengembalikan jenis respons apa pun seperti `RedirectResponse` atau `JsonResponse`. Kalau salah impor ke kelas Response yang sempit, PHP bisa melempar `TypeError` saat redirect dijalankan.

#### Baris 9-28: Deklarasi kelas dan pemetaan rute pengecualian per role
```php
class EnsurePasswordChanged
{
    /**
     * Pemetaan rute pengecualian berdasarkan role user (Open/Closed Principle).
     */
    protected const EXCLUDED_ROUTES = [
        'admin' => [
            'admin.force-change-password',
            'admin.force-change-password.update',
            'admin.logout',
            'logout',
        ],
        'penyewa' => [
            'profile.edit',
            'profile.update',
            'password.update',
            'penyewa.logout',
            'logout',
        ],
    ];
```
- Arti: Konstanta array asosiatif `EXCLUDED_ROUTES` yang mendaftar nama-nama route yang tetap boleh diakses meskipun user sedang kena wajib ganti password.
- Fungsi: Menyimpan daftar whitelist route secara statis per role (`admin` dan `penyewa`) di dalam kelas tanpa perlu query database atau hardcoded `if` berulang.
- Kegunaan: Mencegah redirect loop tak berujung ketika admin diarahkan ke halaman `admin.force-change-password` atau penyewa diarahkan ke `profile.edit`, sekaligus memberi jalan keluar agar mereka tetap bisa logout.
- Manfaat & Dampak: Menambah role baru atau route baru cukup menyunting satu peta konstanta. Jika satu nama route seperti `admin.force-change-password` terhapus atau typo, browser langsung kena error `ERR_TOO_MANY_REDIRECTS` begitu admin dengan flag aktif mencoba login.

#### Baris 30-40: Guard clause awal untuk tamu dan user yang bebas kewajiban ganti sandi
```php
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): Response
    {
        $user = $request->user();

        // Guard Clause: Lewati jika user tidak terautentikasi atau tidak wajib ganti password
        if (!$user || !$user->require_password_change) {
            return $next($request);
        }
```
- Arti: Method utama middleware mengambil user yang sedang login, lalu segera meloloskan request bila belum ada user atau kolom `require_password_change` bernilai falsy.
- Fungsi: Menjalankan early return ke `$next($request)` sehingga eksekusi tidak lanjut memeriksa whitelist route bagi mayoritas pengguna normal.
- Kegunaan: Menjaga rute tetap cepat bagi akun lama atau akun yang sudah memperbarui kata sandi awalnya.
- Manfaat & Dampak: Pengecekan `!$user` melindungi kode dari error mencoba baca properti pada `null` kalau middleware tidak sengaja dipakai tanpa middleware `auth` di depannya.

#### Baris 42-48: Pengambilan whitelist sesuai role dan pengecekan rute aktif
```php
        $role = $user->role;
        $excludedRoutes = self::EXCLUDED_ROUTES[$role] ?? [];

        // Guard Clause: Lewati jika rute saat ini ada dalam daftar pengecualian
        if ($request->routeIs($excludedRoutes)) {
            return $next($request);
        }
```
- Arti: Mengambil nilai `role` dari objek `$user`, mencari daftar rute pengecualiannya (fallback ke array kosong bila role tidak terdaftar), lalu mengecek kecocokan nama route saat ini dengan `$request->routeIs(...)`.
- Fungsi: Mengizinkan request lewat ke controller tujuan jika route saat ini cocok dengan salah satu nama di `EXCLUDED_ROUTES[$role]`.
- Kegunaan: Membiarkan form ganti password, aksi simpan password baru, dan tombol logout berjalan normal di tengah blokade middleware.
- Manfaat & Dampak: Operator null coalescing `?? []` mencegah warning undefined array key seandainya di masa depan ada nilai role baru di database yang belum masuk konstanta.

#### Baris 50-62: Pengalihan paksa berdasarkan role dan fallback akhir
```php
        // Pengalihan berdasarkan role
        if ($role === 'admin') {
            return redirect()->route('admin.force-change-password');
        }

        if ($role === 'penyewa') {
            return redirect()->route('profile.edit', ['tab' => 'password'])
                ->with('error', __('Anda wajib mengganti password default Anda terlebih dahulu sebelum dapat mengakses fitur portal.'));
        }

        return $next($request);
    }
}
```
- Arti: Jika user punya role `admin`, alihkan ke route `admin.force-change-password`; jika `penyewa`, arahkan ke `profile.edit` dengan query `?tab=password` plus flash session `error`; selain dua role itu, biarkan request lanjut.
- Fungsi: Memutus pipeline sebelum menyentuh controller portal dan membalas HTTP 302 Redirect ke halaman pembaruan sandi masing-masing portal.
- Kegunaan: Memaksa akun baru buatan admin atau akun hasil reset password default segera mengganti kredensialnya demi keamanan akun kos.
- Manfaat & Dampak: Pemisahan tujuan redirect cocok dengan UI portal yang berbeda antara admin dan penyewa. Baris 60 tetap mengembalikan `$next($request)` secara default, sehingga kalau suatu saat muncul role ketiga yang juga wajib ganti sandi tapi belum punya cabang `if`, user tersebut bisa lolos tanpa terblokir.

**Catatan Baris Kritis**
- Baris 14-28: Daftar `EXCLUDED_ROUTES` wajib sinkron dengan nama route di `routes/web.php`, karena satu perbedaan huruf saja akan memicu infinite redirect loop di browser.
- Baris 56: Penyewa dialihkan ke `profile.edit` (`GET /profile`) yang memakai `ensure.profile.complete`, sedangkan di `EXCLUDED_ROUTES` penyewa rute `penyewa.profile.edit` dan `penyewa.profile.update` belum terdaftar; jika link di UI mengarah ke alias `/penyewa/profile`, request akan ditarik balik ke `/profile?tab=password`.
- Baris 60: Fallback `return $next($request)` bersifat fail-open bagi role di luar `admin` dan `penyewa`.

## `app/Http/Middleware/EnsureProfileIsComplete.php` (44 baris)

**Konteks File**
Middleware ini memakai alias `ensure.profile.complete` di `bootstrap/app.php` dan aktif di grup portal admin, portal penyewa, grup `/profile`, serta `/dashboard` pada `routes/web.php`. Fungsinya memastikan setiap akun penyewa (termasuk yang mendaftar via Google OAuth lewat `SocialiteController`) sudah melengkapi data wajib seperti nomor HP non-sementara, NIK, nama wali, dan nomor wali sebelum masuk ke fitur utama.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Deklarasi namespace dan impor dasar
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;
```
- Arti: Menentukan lokasi kelas di `App\Http\Middleware` dan memuat tipe standar HTTP Laravel serta Symfony.
- Fungsi: Menyiapkan dependensi tipe argumen dan nilai kembalian untuk method `handle()`.
- Kegunaan: Menyamakan tanda tangan middleware dengan standar Laravel 12 di seluruh proyek.
- Manfaat & Dampak: Menjaga pemeriksaan tipe statis tetap konsisten dan menghindari kesalahan resolution saat container menjalankan stack middleware.

#### Baris 9-23: Daftar rute pengecualian kelengkapan profil
```php
class EnsureProfileIsComplete
{
    /**
     * Rute yang dikecualikan dari pemeriksaan kelengkapan profil.
     */
    protected const EXCLUDED_ROUTES = [
        'profil.complete',
        'profil.complete.store',
        'profile.edit',
        'profile.update',
        'penyewa.profile.edit',
        'penyewa.profile.update',
        'logout',
        'penyewa.logout',
    ];
```
- Arti: Konstanta daftar nama route yang bebas dari pengalihan paksa walaupun data profil penyewa belum lengkap.
- Fungsi: Menjadi patokan pengecekan `$request->routeIs(...)` agar form pengisian profil awal, halaman edit profil, dan endpoint logout tetap dapat dibuka.
- Kegunaan: Memberi akses ke halaman `/profil/complete` (`ProfileCompletionController`) dan jalur edit profil bagi user yang masih setengah jalan melengkapi biodata.
- Manfaat & Dampak: Tanpa `profil.complete` dan `profil.complete.store` di daftar ini, penyewa yang belum melengkapi NIK atau nomor HP akan mental terus-terusan saat halaman pengisian profil dimuat atau saat tombol simpan ditekan.

#### Baris 25-35: Filter autentikasi dan pembatasan khusus role penyewa
```php
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): Response
    {
        $user = $request->user();

        // Guard Clause: Hanya periksa user terautentikasi dengan role penyewa
        if (!$user || $user->role !== 'penyewa') {
            return $next($request);
        }
```
- Arti: Mengambil user aktif dari request, lalu langsung meloloskan jika belum login atau rolenya bukan `penyewa`.
- Fungsi: Membatasi efek middleware hanya ke pengguna berstatus `penyewa`, sehingga akun `admin` tidak pernah diminta mengisi NIK atau data wali walaupun middleware ini ikut dipasang di grup rute admin.
- Kegunaan: Mengizinkan admin mengelola sistem tanpa hambatan profil penyewa, sekalipun grup route admin memakai tumpukan middleware yang seragam.
- Manfaat & Dampak: Pengecekan ketat `!== 'penyewa'` menjaga agar nilai role tak terduga tidak memblokir login admin. Jika syarat ini dihapus, admin yang tidak punya kolom `nik` dan `nama_wali` bakal langsung terpental ke `/profil/complete`.

#### Baris 37-44: Cek kelengkapan profil lewat model User dan redirect
```php
        // Guard Clause: Lanjutkan jika profil lengkap atau mengakses rute pengecualian
        if ($user->isProfileComplete() || $request->routeIs(self::EXCLUDED_ROUTES)) {
            return $next($request);
        }

        return redirect()->route('profil.complete');
    }
}
```
- Arti: Memanggil method domain `$user->isProfileComplete()` (di `app/Models/User.php`) atau mengecek kecocokan route pengecualian; bila keduanya salah, browser diarahkan ke route `profil.complete`.
- Fungsi: Mengevaluasi apakah `no_hp` (bukan awalan `temp_`), `nik`, `nama_wali`, dan `no_wali` sudah terisi di model `User`. Kalau masih kosong, pipeline dihentikan dan membalas HTTP 302 ke form lengkapi profil.
- Kegunaan: Menutup celah agar penyewa baru dari registrasi reservasi atau login Google tidak bisa mengajukan reservasi lanjutan atau masuk portal tanpa identitas darurat dan nomor WhatsApp aktif.
- Manfaat & Dampak: Logika syarat kelengkapan dipusatkan di `User::isProfileComplete()`, jadi kalau nanti aturan profil berubah cukup ubah satu method di model. Sebaliknya, jika `isProfileComplete()` punya bug atau salah baca relasi, penyewa bisa terkunci di halaman `/profil/complete` terus-menerus.

**Catatan Baris Kritis**
- Baris 38: Bergantung penuh pada `User::isProfileComplete()` yang memeriksa `no_hp` (tidak boleh diawali `temp_`), `nik`, `nama_wali`, dan `no_wali`. Jika ada alur baru yang menyimpan data tersebut hanya di tabel `penyewa` tanpa menyinkronkan ke kolom/accessor di `User`, middleware ini akan terus me-redirect penyewa meski data tampak sudah ada.
- Baris 14-23: Rute `password.update` tidak masuk `EXCLUDED_ROUTES`; untungnya di `routes/web.php` urutan middleware menempatkan `ensure.profile.complete` sebelum `ensure.password.changed`, jadi penyewa diminta melengkapi profil dulu baru ganti password.

## `app/Http/Middleware/EnsureTenantIsActive.php` (36 baris)

**Konteks File**
Middleware ini beralias `ensure.tenant.active` di `bootstrap/app.php` dan dipakai di `routes/web.php` khusus untuk membungkus sub-grup fitur penghuni aktif di portal penyewa: `penyewa.dashboard`, `penyewa.tagihan.*`, `penyewa.nota.cetak`, dan `penyewa.pembayaran.token`. Tujuannya memisahkan calon penghuni yang baru punya reservasi dari penghuni resmi yang kamarnya sudah aktif ditempati.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan impor tipe standar
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;
```
- Arti: Mendefinisikan namespace `App\Http\Middleware` beserta kelas `Closure`, `Request`, dan `Response`.
- Fungsi: Menyediakan kontrak dasar agar kelas bisa dijalankan oleh kernel HTTP Laravel.
- Kegunaan: Menjadi bagian dari layer pengaman rute portal penyewa di `asri-boarding-house`.
- Manfaat & Dampak: Tidak ada logika ekstra di bagian ini; menjaga kompatibilitas standar middleware Laravel 12.

#### Baris 9-21: Deklarasi kelas dan guard clause role penyewa
```php
class EnsureTenantIsActive
{
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): Response
    {
        $user = $request->user();

        // Guard Clause: Hanya jalankan pengecekan untuk role penyewa
        if (!$user || $user->role !== 'penyewa') {
            return $next($request);
        }
```
- Arti: Mengecek apakah request punya user login dengan role persis `'penyewa'`; kalau tidak, biarkan lewat begitu saja.
- Fungsi: Melewati proses validasi status penyewa untuk tamu atau role lain seperti admin.
- Kegunaan: Mengisolasi aturan khusus penghuni kos agar tidak mengganggu peran pengguna lain jika suatu saat middleware dipasang di rute bersama.
- Manfaat & Dampak: Pola guard clause ini membuat indentasi method tetap datar dan mudah dibaca, sekaligus mencegah pemanggilan method pada objek `null`.

#### Baris 23-26: Loloskan penyewa berstatus aktif
```php
        // Guard Clause: Lanjutkan jika penyewa berstatus aktif
        if ($user->isActiveTenant()) {
            return $next($request);
        }
```
- Arti: Memanggil `$user->isActiveTenant()` yang memeriksa apakah relasi `$user->penyewa` ada dan kolom `status` bernilai `'aktif'`.
- Fungsi: Melanjutkan eksekusi ke controller dashboard penghuni, tagihan bulanan, cetak nota, atau pembuatan Snap token pembayaran.
- Kegunaan: Memberi akses penuh ke portal penghuni hanya bagi penyewa yang sudah dikonfirmasi admin atau check-in.
- Manfaat & Dampak: Pengecekan terpusat di model `User` menjamin definisi "penyewa aktif" konsisten dengan menu navigasi dan logika redirect lain. Tanpa baris ini, semua penyewa termasuk penghuni aktif akan terpental ke dashboard reservasi.

#### Baris 28-36: Pengalihan ke dashboard reservasi bagi calon atau mantan penyewa
```php
        // Alihkan ke dashboard reservasi jika memiliki proses yang sedang berlangsung (pending/DP)
        if ($user->hasActiveReservations()) {
            return redirect()->route('penyewa.reservasi.dashboard');
        }

        return redirect()->route('penyewa.reservasi.dashboard')
            ->with('error', __('Akses ditolak. Halaman ini khusus untuk penyewa aktif.'));
    }
}
```
- Arti: Kalau penyewa belum aktif tapi masih punya reservasi berstatus `pending`, `dp`, atau `lunas` (`hasActiveReservations()`), alihkan diam-diam ke `penyewa.reservasi.dashboard`; kalau tidak punya reservasi berjalan, alihkan ke rute yang sama sambil menyisipkan flash pesan error penolakan akses.
- Fungsi: Membedakan pengalaman redirect antara calon penghuni yang memang sedang dalam alur booking dengan mantan penghuni/akun tanpa booking yang mencoba mengakses URL tagihan atau dashboard penghuni secara manual.
- Kegunaan: Menjaga agar calon penghuni tidak kaget melihat banner merah "Akses ditolak" saat tidak sengaja membuka `/penyewa/dashboard`, sementara akun nonaktif tanpa reservasi mendapat penjelasan jelas kenapa halamannya ditolak.
- Manfaat & Dampak: Kedua cabang menuju rute yang sama (`penyewa.reservasi.dashboard`) yang memang berada di luar grup `ensure.tenant.active`, jadi tidak mungkin menimbulkan redirect loop. Catatan kecil: pemanggilan `hasActiveReservations()` menjalankan 1 query `EXISTS` ke tabel `reservasi` hanya untuk penyewa nonaktif yang menyentuh rute terproteksi ini.

**Catatan Baris Kritis**
- Baris 24: Relasi `$user->penyewa` dipanggil tanpa eager loading di middleware, sehingga setiap request ke rute aktif memicu query ke tabel `penyewa` bila relasi belum dimuat.
- Baris 29-34: Rute tujuan redirect (`penyewa.reservasi.dashboard`) harus selalu tetap berada di luar middleware `ensure.tenant.active`; memindahkannya ke dalam grup tersebut akan langsung memicu redirect loop bagi seluruh calon penyewa.

## `app/Http/Middleware/RoleMiddleware.php` (41 baris)

**Konteks File**
Middleware otorisasi berbasis peran ini didaftarkan dengan alias `role` di `bootstrap/app.php` dan dipakai di `routes/web.php` dengan parameter seperti `role:admin` dan `role:penyewa`. Ia bertindak sebagai pagar pemisah utama antara portal pengelola kos dan portal penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan impor HTTP
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;
```
- Arti: Deklarasi namespace `App\Http\Middleware` dan impor tiga tipe standar untuk kontrak middleware Laravel.
- Fungsi: Memungkinkan kelas didaftarkan sebagai alias middleware di `bootstrap/app.php`.
- Kegunaan: Menopang seluruh sistem pemisahan hak akses rute di aplikasi.
- Manfaat & Dampak: Standar bersih tanpa dependensi tambahan, sehingga ringan dieksekusi di setiap request rute terproteksi.

#### Baris 9-29: Signature variadik role dan guard clause autentikasi
```php
class RoleMiddleware
{
    /**
     * Handle an incoming request.
     *
     * @param  \Illuminate\Http\Request  $request
     * @param  \Closure  $next
     * @param  string  ...$roles
     * @return \Symfony\Component\HttpFoundation\Response
     */
    public function handle(Request $request, Closure $next, string ...$roles): Response
    {
        $user = $request->user();

        // Guard Clause: User belum terautentikasi
        if (!$user) {
            if ($request->expectsJson()) {
                return response()->json(['message' => __('Unauthenticated.')], 401);
            }
            return redirect()->route('login');
        }
```
- Arti: Parameter variadik `string ...$roles` menerima satu atau beberapa nama role dari definisi route (contoh `role:admin` atau `role:admin,penyewa`). Sebelum mengecek role, kode memastikan `$user` tidak `null`; bila kosong, kembalikan JSON 401 untuk request API/AJAX atau redirect ke route `login` untuk request web biasa.
- Fungsi: Menangani kondisi pengguna belum login dengan format respons yang menyesuaikan header `Accept` klien (`expectsJson()`).
- Kegunaan: Memberi lapis pengaman kedua kalau ada rute yang memakai `role:...` tanpa middleware `auth`, sekaligus memastikan request AJAX/fetch menerima kode status 401 bukan HTML halaman login.
- Manfaat & Dampak: Variadic parameter `...$roles` jauh lebih luwes daripada satu parameter string tunggal saat suatu rute perlu dibuka untuk lebih dari satu peran. Jika nama route `login` sampai dihapus atau diubah di `routes/web.php`, baris 28 akan melempar `RouteNotFoundException`.

#### Baris 31-41: Pencocokan role ketat dan penolakan 403
```php
        // Guard Clause: Role user tidak sesuai dengan hak akses rute
        if (!in_array($user->role, $roles, true)) {
            if ($request->expectsJson()) {
                return response()->json(['message' => __('Akses ditolak.')], 403);
            }
            abort(403, __('Akses ditolak'));
        }

        return $next($request);
    }
}
```
- Arti: Mengecek apakah `$user->role` ada di dalam array `$roles` memakai perbandingan ketat (`true` sebagai argumen ketiga `in_array`). Bila tidak cocok, tolak request dengan JSON HTTP 403 atau `abort(403)`. Bila cocok, teruskan ke `$next($request)`.
- Fungsi: Memblokir akses lintas portal, misalnya penyewa yang nekat mengetik `/admin/dashboard` atau admin yang membuka rute khusus penyewa.
- Kegunaan: Melindungi seluruh operasi sensitif seperti manajemen kamar, pengeluaran, konfirmasi reservasi, hingga broadcast notifikasi dari akses peran yang keliru.
- Manfaat & Dampak: Parameter ketiga `true` (strict comparison) mencegah bug PHP klasik pada loose comparison (misalnya `0 == 'admin'` di versi lama atau nilai boolean/null). Menghapus pengecekan ini akan membuka total seluruh fitur admin ke sembarang akun penyewa yang sudah login.

**Catatan Baris Kritis**
- Baris 32: Garis pertahanan utama kontrol akses (authorization) lintas peran; perbandingan ketat `in_array($user->role, $roles, true)` wajib dipertahankan dan tidak boleh dilonggarkan.
- Baris 28: Mengarah ke route bernama `login`, bukan `admin.login` atau `penyewa.login`, jadi pastikan alias/redirect route `login` selalu terdefinisi di `routes/web.php`.

## `app/Http/Middleware/VerifyMidtransSignature.php` (79 baris)

**Konteks File**
Middleware keamanan webhook ini dipasang langsung pada grup rute server-to-server di `routes/api.php` untuk dua endpoint: `POST /api/midtrans/callback` (`MidtransCallbackController::handle`) dan `POST /api/midtrans/callback-reservasi` (`MidtransReservasiCallbackController::handle`). Kedua endpoint ini dikecualikan dari CSRF di `bootstrap/app.php` karena dipanggil langsung oleh server Midtrans, sehingga verifikasi tanda tangan kriptografi di file inilah yang membuktikan keaslian notifikasi pembayaran.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Namespace dan impor termasuk facade Log
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use Symfony\Component\HttpFoundation\Response;
```
- Arti: Memuat kelas middleware dasar ditambah `Illuminate\Support\Facades\Log` untuk mencatat anomali keamanan webhook ke file log Laravel.
- Fungsi: Menyiapkan sarana pencatatan error konfigurasi maupun upaya pemalsuan webhook dari IP asing.
- Kegunaan: Membantu proses audit dan debugging insiden pembayaran Midtrans di produksi.
- Manfaat & Dampak: Tanpa logging di middleware ini, gagalnya verifikasi webhook (misalnya salah `MIDTRANS_SERVER_KEY` di `.env`) bakal susah sekali dilacak karena Midtrans hanya menampilkan kode status HTTP di dashboard mereka.

#### Baris 10-29: Baca server key dan short-circuit untuk ping test Midtrans
```php
class VerifyMidtransSignature
{
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): Response
    {
        $serverKey = config('midtrans.server_key');

        // Bypass validasi signature untuk ping "Test Notification URL" dari dashboard Midtrans.
        // Midtrans mengirim dummy payload dengan signature yang TIDAK bisa diverifikasi
        // karena dihitung menggunakan server key internal Midtrans, bukan server key kita.
        $orderId = (string) $request->input('order_id', '');
        if (
            str_starts_with($orderId, 'payment_notif_test_') ||
            str_starts_with($orderId, 'test_') ||
            str_contains($orderId, 'notif_test')
        ) {
            return response()->json(['message' => 'Test notification received successfully'], 200);
        }
```
- Arti: Mengambil kunci rahasia dari `config('midtrans.server_key')`, membaca `order_id` sebagai string, lalu langsung mengembalikan respons JSON 200 jika `order_id` mengandung pola test ping dari tombol "Test Notification URL" di dashboard Midtrans.
- Fungsi: Melakukan short-circuit (mengembalikan response langsung tanpa memanggil `$next($request)`) khusus untuk dummy payload pengujian URL dari dashboard Midtrans.
- Kegunaan: Memastikan tombol verifikasi URL webhook di dashboard Midtrans mendapat balasan HTTP 200 OK meskipun dummy payload mereka memakai server key internal yang berbeda.
- Manfaat & Dampak: Karena langsung `return response()->json(...)` dan tidak meneruskan ke controller, penyerang yang mengirim `order_id=test_999` tetap tidak bisa menyentuh database atau melunasi tagihan fiktif. Hanya saja, generator `order_id` produksi di aplikasi tidak boleh memakai awalan `test_` atau potongan `notif_test` supaya transaksi asli tidak pernah tertahan di sini.

#### Baris 31-43: Validasi konfigurasi server key dan kelengkapan field wajib
```php
        // Validasi prasyarat: Pastikan konfigurasi server key sudah terisi
        if (empty($serverKey)) {
            Log::error('VerifyMidtransSignature: Midtrans server key is not configured.');
            return response()->json(['message' => 'Internal Server Error'], 500);
        }

        // Validasi prasyarat payload
        if (!$request->has(['order_id', 'status_code', 'gross_amount', 'signature_key'])) {
            Log::warning('VerifyMidtransSignature: Missing required signature payload fields.', [
                'ip' => $request->ip(),
            ]);
            return response()->json(['message' => 'Bad Request'], 400);
        }
```
- Arti: Dua lapis pengecekan prasyarat: pertama menolak dengan HTTP 500 bila `config('midtrans.server_key')` kosong, kedua menolak dengan HTTP 400 bila salah satu dari empat field pembentuk signature (`order_id`, `status_code`, `gross_amount`, `signature_key`) tidak ada di request.
- Fungsi: Fail-closed ketika `.env` lupa diisi dan langsung menyaring request acak/bot sebelum masuk proses hashing SHA-512, sambil mencatat IP pengirim di log.
- Kegunaan: Menjaga endpoint pembayaran agar tidak memproses payload tidak lengkap atau beroperasi dalam kondisi server key kosong.
- Manfaat & Dampak: Mengembalikan 500 saat `server_key` kosong penting sekali; kalau dibiarkan string kosong, penyerang bisa menghitung hash SHA-512 sendiri tanpa kunci rahasia lalu melunasi tagihan kos secara palsu! Selain itu, Midtrans akan otomatis mencoba ulang (retry) webhook jika menerima HTTP 500, jadi pembayaran tetap bisa pulih setelah konfigurasi diperbaiki.

#### Baris 45-57: Eksekusi verifikasi tanda tangan dan penolakan HTTP 403
```php
        $signatureKey = (string) $request->signature_key;

        // Verifikasi keabsahan signature
        if (!$this->isValidSignature($request, $serverKey, $signatureKey)) {
            Log::warning('VerifyMidtransSignature: Signature mismatch detected', [
                'order_id' => $request->order_id,
                'ip'       => $request->ip(),
            ]);
            return response()->json(['message' => 'Unauthorized'], 403);
        }

        return $next($request);
    }
```
- Arti: Mengonversi `signature_key` dari request menjadi string, memanggil `isValidSignature()`, lalu mencatat peringatan beserta `order_id` dan IP serta membalas HTTP 403 kalau tidak cocok. Jika cocok, request diteruskan ke controller callback.
- Fungsi: Menjadi gerbang terakhir sebelum callback controller mengubah status pembayaran tagihan atau reservasi di database.
- Kegunaan: Memblokir webhook palsu yang mencoba menandai tagihan bulanan atau DP reservasi sebagai `lunas` tanpa pembayaran nyata di Midtrans.
- Manfaat & Dampak: Casting `(string)` mencegah `TypeError` di `hash_equals()` seandainya penyerang mengirim payload JSON berbentuk array atau integer untuk field `signature_key`.

#### Baris 59-79: Method isValidSignature dengan hash SHA-512 ganda dan hash_equals
```php
    /**
     * Memeriksa keabsahan signature Midtrans (mencegah timing attack via hash_equals).
     */
    protected function isValidSignature(Request $request, string $serverKey, string $signatureKey): bool
    {
        $orderId     = $request->order_id;
        $statusCode  = $request->status_code;
        $grossAmount = $request->gross_amount;

        // Format 1: Format desimal 2 angka di belakang koma (standar Midtrans notification)
        $formattedAmount = is_numeric($grossAmount)
            ? number_format((float) $grossAmount, 2, '.', '')
            : $grossAmount;
        $expected1 = hash('sha512', $orderId . $statusCode . $formattedAmount . $serverKey);

        // Format 2: Raw amount (fallback format tanpa pemformatan desimal)
        $expected2 = hash('sha512', $orderId . $statusCode . $grossAmount . $serverKey);

        return hash_equals($expected1, $signatureKey) || hash_equals($expected2, $signatureKey);
    }
}
```
- Arti: Menghitung dua kandidat hash SHA-512 dari gabungan `order_id . status_code . gross_amount . server_key` (satu dengan `gross_amount` diformat dua desimal seperti `500000.00`, satu lagi memakai nilai mentah dari request), lalu membandingkan keduanya dengan `$signatureKey` memakai `hash_equals()`.
- Fungsi: Memverifikasi keaslian tanda tangan sesuai spesifikasi Midtrans sambil tetap toleran terhadap perbedaan format angka desimal dari JSON payload.
- Kegunaan: Menjaga callback pembayaran tidak gagal hanya karena parser JSON atau environment sandbox mengirim `500000` alih-alih `"500000.00"`, sekaligus menutup celah timing attack.
- Manfaat & Dampak: Fungsi `hash_equals()` membandingkan string dalam waktu konstan (constant-time), berbeda dari operator `===` yang berhenti di byte pertama yang beda. Di baris 64-66, jika pengirim mengirim array untuk `order_id`, `status_code`, atau `gross_amount`, konkatenasi string PHP bisa memicu `Array to string conversion` (di Laravel berubah jadi error 500), walaupun tidak sampai membobol validasi karena eksekusi langsung terhenti.

**Catatan Baris Kritis**
- Baris 22-29: Short-circuit ping test aman karena tidak memanggil `$next($request)`, namun pastikan format `order_id` transaksi nyata tidak pernah diawali `test_` atau memuat `notif_test`.
- Baris 32-35: Pengecekan `empty($serverKey)` adalah pengaman vital; tanpanya, kunci kosong di server akan mempermudah pemalsuan signature SHA-512.
- Baris 72-77: Perhitungan SHA-512 dan pembandingan `hash_equals()` melindungi integritas finansial seluruh pembayaran Midtrans (tagihan bulanan maupun DP/pelunasan reservasi).

## `app/Http/Requests/Traits/HasSanitizedInput.php` (87 baris)

**Konteks File**
Trait ini adalah perkakas pembersih input sebelum validasi yang dipasang pada empat Form Request: `ProfileCompletionRequest`, `ProfileUpdateRequest`, `StorePenyewaRequest`, dan `UpdatePenyewaRequest`. Alih-alih menulis ulang logika pembersihan rupiah, nomor WhatsApp, dan email di tiap Form Request, trait ini membungkus utilitas statis `App\Support\Sanitizer` menjadi method `sanitizeInputs()` yang ringkas untuk dipanggil dari `prepareForValidation()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, impor Sanitizer, dan deklarasi trait
```php
<?php

namespace App\Http\Requests\Traits;

use App\Support\Sanitizer;

/**
 * Trait HasSanitizedInput
 * 
 * Menyediakan helper sanitasi input yang bersih, deklaratif, dan aman untuk Laravel FormRequest.
 */
trait HasSanitizedInput
{
```
- Arti: Mendeklarasikan trait `HasSanitizedInput` di namespace `App\Http\Requests\Traits` dan mengimpor kelas pembantu `App\Support\Sanitizer`.
- Fungsi: Menjadi wadah mixin yang bisa ditarik ke kelas `FormRequest` mana pun dengan perintah `use HasSanitizedInput;`.
- Kegunaan: Menyatukan standar normalisasi data form seperti format angka rupiah frontend (`"Rp 1.500.000"`), nomor HP Indonesia (`08xx` ke `628xx`), serta email di satu tempat.
- Manfaat & Dampak: Karena semua konversi sebenarnya dikerjakan oleh `App\Support\Sanitizer`, perbaikan bug parser mata uang atau awalan nomor HP langsung terasa di semua Form Request pemakai trait ini.

#### Baris 14-52: Method batch sanitizeInputs() dengan match dan merge()
```php
    /**
     * Sanitasi batch untuk daftar field pada FormRequest.
     * 
     * Contoh penggunaan di prepareForValidation():
     * 
     * $this->sanitizeInputs([
     *     'deposit'    => 'currency',
     *     'harga_sewa' => 'currency',
     *     'no_hp'      => 'phone',
     *     'email'      => 'email',
     *     'catatan'    => 'trim',
     * ]);
     * 
     * @param array<string, string|callable> $sanitizers
     */
    protected function sanitizeInputs(array $sanitizers): void
    {
        $merged = [];

        foreach ($sanitizers as $field => $type) {
            if (!$this->has($field)) {
                continue;
            }

            $value = $this->input($field);

            $merged[$field] = match ($type) {
                'currency' => $this->sanitizeCurrency($value),
                'phone'    => $this->sanitizePhoneNumber(is_string($value) ? $value : null),
                'email'    => $this->sanitizeEmail(is_string($value) ? $value : null),
                'trim'     => is_string($value) ? trim($value) : $value,
                default    => is_callable($type) ? $type($value) : $value,
            };
        }

        if (!empty($merged)) {
            $this->merge($merged);
        }
    }
```
- Arti: Menerima peta `nama_field => tipe_sanitasi` (atau fungsi callable kustom), mengecek keberadaan setiap field di request lewat `$this->has($field)`, lalu memproses nilainya via ekspresi `match` dan menimpa input request memakai `$this->merge($merged)`.
- Fungsi: Mengubah payload mentah di dalam objek `FormRequest` sebelum Laravel menjalankan aturan di `rules()`. Pengecekan `is_string($value)` untuk tipe `phone`, `email`, dan `trim` mencegah `TypeError` bila klien mengirim array atau tipe tak terduga.
- Kegunaan: Mempermudah Form Request seperti `StorePenyewaRequest` dan `UpdatePenyewaRequest` membersihkan lima field sekaligus (email, dua nomor telepon, deposit, dan harga sewa) hanya dalam satu panggilan.
- Manfaat & Dampak: Syarat `if (!$this->has($field))` menjaga agar field opsional yang memang tidak dikirim form tidak mendadak muncul sebagai string kosong lalu gagal aturan `nullable`. Namun hati-hati: jika klien mengirim field bernilai `null` atau string kosong untuk `phone`/`email`, `$this->has($field)` tetap `true` dan hasilnya jadi `''` (di-trim oleh middleware `ConvertEmptyStringsToNull` sudah berjalan sebelumnya, sehingga `null` pada `phone` berubah dari `null` menjadi `''` sebelum masuk validasi!).

#### Baris 54-76: Helper individual currency, phone, dan email
```php
    /**
     * Memformat string rupiah visual frontend menjadi nilai decimal database standar.
     */
    protected function sanitizeCurrency(mixed $value): mixed
    {
        return Sanitizer::currency($value);
    }

    /**
     * Membersihkan dan menormalisasi nomor HP agar siap dikirim via Fonnte (Format: 628xxx).
     */
    protected function sanitizePhoneNumber(?string $nomor): string
    {
        return Sanitizer::phoneNumber($nomor);
    }

    /**
     * Membersihkan string email (trim dan lowercasing).
     */
    protected function sanitizeEmail(?string $email): string
    {
        return Sanitizer::email($email);
    }
```
- Arti: Tiga method wrapper `protected` yang meneruskan argumen secara langsung ke method statis `Sanitizer::currency()`, `Sanitizer::phoneNumber()`, dan `Sanitizer::email()`.
- Fungsi: Menyediakan titik panggil yang lebih rapi jika sebuah Form Request ingin men-sanitasi satu nilai secara manual atau menimpa perilaku satu sanitizer di subclass tertentu.
- Kegunaan: Menormalisasi input nominal rupiah menjadi float numerik (misalnya `"1.500.000"` ke `1500000.0`), nomor telepon ke awalan `628xxx` agar siap dipakai API WhatsApp Fonnte, serta email menjadi huruf kecil tanpa spasi pinggir.
- Manfaat & Dampak: Pemisahan wrapper dari kelas `Sanitizer` memudahkan pengujian unit dan menghindari duplikasi regex di berbagai Request.

#### Baris 78-87: Alias deprecated bersihkanNomorHp()
```php
    /**
     * Membersihkan dan menormalisasi nomor HP agar siap dikirim via Fonnte (Format: 628xxx).
     * 
     * @deprecated Gunakan sanitizePhoneNumber() atau $this->sanitizeInputs(['no_hp' => 'phone'])
     */
    protected function bersihkanNomorHp(?string $nomor): string
    {
        return $this->sanitizePhoneNumber($nomor);
    }
}
```
- Arti: Method lama berbahasa Indonesia yang cuma meneruskan panggilan ke `sanitizePhoneNumber()` dan diberi anotasi `@deprecated`.
- Fungsi: Menjaga kompatibilitas mundur apabila masih ada kode lama atau branch lain yang memanggil `$this->bersihkanNomorHp(...)`.
- Kegunaan: Memberi masa transisi aman selama refactoring penamaan method ke bahasa Inggris.
- Manfaat & Dampak: Tidak berbahaya jika dipertahankan, tetapi aman dihapus begitu seluruh basis kode dipastikan sudah beralih ke `sanitizeInputs()` atau `sanitizePhoneNumber()`.

**Catatan Baris Kritis**
- Baris 34-46: Jika suatu field opsional bertipe `phone` atau `email` dikirim sebagai `null` (bukan absen total), `$this->has($field)` mengembalikan `true` dan `Sanitizer::phoneNumber(null)` menghasilkan string kosong `''` alih-alih `null`, yang dapat memengaruhi aturan `nullable` bila suatu saat dipakai pada field non-wajib.
- Baris 45: Cabang `default` mengeksekusi `$type($value)` jika `is_callable($type)` bernilai benar; hati-hati memberi nama tipe string yang kebetulan sama dengan nama fungsi global PHP (seperti `'date'` atau `'count'`), karena PHP akan menganggap string tersebut callable!

## `app/Http/Requests/CekKetersediaanRequest.php` (60 baris)

**Konteks File**
Form Request ini di-inject langsung ke `Public\LandingController::cekKetersediaan()` yang melayani rute `POST /api/cek-ketersediaan` di `routes/api.php`. Endpoint tersebut dipanggil secara asinkron (AJAX/fetch) dari kalkulator cek ketersediaan kamar pada halaman landing publik tanpa mengharuskan pengunjung login.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, deklarasi kelas, dan otorisasi publik
```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class CekKetersediaanRequest extends FormRequest
{
    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return true;
    }
```
- Arti: Menurunkan kelas dari `FormRequest` dan mengembalikan `true` di `authorize()` agar siapa saja bisa mengirim request cek ketersediaan kamar.
- Fungsi: Mengizinkan tamu publik maupun user login melewati fase otorisasi tanpa memerlukan sesi autentikasi.
- Kegunaan: Mendukung widget cek kamar kosong di halaman depan sebelum pengunjung membuat akun atau melakukan reservasi.
- Manfaat & Dampak: Jika diubah menjadi `false` atau mewajibkan login, tombol cek ketersediaan di landing page langsung gagal dengan status 403 bagi seluruh calon penghuni baru.

#### Baris 17-27: Aturan validasi tanggal masuk, durasi, dan tipe sewa
```php
    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        return [
            'tanggal_masuk' => ['required', 'date_format:Y-m-d', 'after_or_equal:today'],
            'durasi'        => ['required', 'integer', 'min:1'],
            'tipe_sewa'     => ['sometimes', 'nullable', 'string', 'in:harian,mingguan,bulanan'],
        ];
    }
```
- Arti: Memastikan `tanggal_masuk` wajib berformat `YYYY-MM-DD` dan tidak mundur ke masa lalu, `durasi` berupa bilangan bulat minimal 1, serta `tipe_sewa` (jika dikirim dan tidak null) hanya boleh salah satu dari `harian`, `mingguan`, atau `bulanan`.
- Fungsi: Menyaring input jadwal sewa sebelum `LandingController` menghitung rentang tanggal bentrok dan mengecek stok kamar yang tersedia.
- Kegunaan: Mencegah query perhitungan tanggal melempar exception `InvalidFormatException` dari Carbon atau mengizinkan pencarian tanggal yang sudah lewat.
- Manfaat & Dampak: Di sini `durasi` belum memasang batas `max` seperti di `StoreReservasiRequest`, jadi pengunjung bisa mengirim angka durasi besar seperti `99999` yang berpotensi memicu tanggal akhir ekstrem di Carbon jika controller tidak membatasinya.

#### Baris 29-41: Pesan error kustom bahasa Indonesia
```php
    /**
     * Get custom error messages for validator failures.
     */
    public function messages(): array
    {
        return [
            'tanggal_masuk.required'       => 'Tanggal masuk wajib diisi.',
            'tanggal_masuk.date_format'    => 'Format tanggal masuk harus YYYY-MM-DD.',
            'tanggal_masuk.after_or_equal' => 'Tanggal masuk tidak boleh sebelum hari ini.',
            'durasi.min'                   => 'Durasi minimal adalah 1.',
            'tipe_sewa.in'                 => 'Tipe sewa harus berupa harian, mingguan, atau bulanan.',
        ];
    }
```
- Arti: Menentukan pesan balasan berbahasa Indonesia untuk lima kegagalan validasi yang paling sering terjadi di widget landing page.
- Fungsi: Menggantikan pesan bawaan Laravel ketika validator mendeteksi aturan terkait tidak terpenuhi.
- Kegunaan: Ditampilkan langsung ke pengunjung lewat alert atau teks error di bawah input form cek ketersediaan.
- Manfaat & Dampak: Pesan untuk `durasi.required` dan `durasi.integer` belum ditulis di sini sehingga jatuh ke pesan default Laravel (`lang/`), sementara lima kasus utama sudah rapi berbahasa Indonesia.

#### Baris 43-60: Override failedValidation() untuk respons JSON terstruktur
```php
    /**
     * Handle a failed validation attempt for JSON requests.
     */
    protected function failedValidation(\Illuminate\Contracts\Validation\Validator $validator)
    {
        if ($this->expectsJson()) {
            $response = response()->json([
                'success' => false,
                'message' => $validator->errors()->first(),
                'errors'  => $validator->errors()->toArray(),
            ], 422);

            throw new \Illuminate\Validation\ValidationException($validator, $response);
        }

        parent::failedValidation($validator);
    }
}
```
- Arti: Menimpa penanganan gagal validasi bawaan: bila klien meminta JSON (`expectsJson()`), bungkus error ke payload `{ success: false, message: ..., errors: ... }` berstatus HTTP 422 lalu lempar `ValidationException` dengan response kustom tersebut; selain itu serahkan ke perilaku parent (redirect dengan error session).
- Fungsi: Menyeragamkan struktur respons API agar JavaScript frontend selalu menemukan kunci boolean `success` dan satu pesan ringkas di `message` (error pertama), plus rincian field di `errors`.
- Kegunaan: Mempermudah handler `fetch` di landing page menampilkan pesan kesalahan pertama tanpa harus mem-parsing objek `errors` secara manual.
- Manfaat & Dampak: Kalau override ini dihapus, Laravel tetap mengembalikan 422 untuk JSON, tetapi tanpa properti `success: false`, yang bisa membuat pengecekan `if (!data.success)` di sisi frontend meleset atau menghasilkan pesan tidak konsisten.

**Catatan Baris Kritis**
- Baris 24: Tidak ada aturan batas maksimum (`max:...`) untuk `durasi`; jika ada pengguna mengirim nilai integer sangat besar, kalkulasi penambahan bulan/hari pada Carbon di controller bisa meluap atau tidak realistis.
- Baris 48: Format kustom `{ success: false, message, errors }` hanya aktif bila header request memenuhi `$this->expectsJson()` (misalnya `Accept: application/json`).

## `app/Http/Requests/KonfirmasiCashRequest.php` (36 baris)

**Konteks File**
Form Request ini digunakan pada `Admin\TagihanController::konfirmasiCash()` untuk rute `POST /admin/tagihan/{tagihan}/konfirmasi-cash` di `routes/web.php`. Tugasnya memverifikasi izin admin dan memvalidasi catatan opsional ketika pengelola kos mengonfirmasi pembayaran tagihan bulanan secara tunai.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Deklarasi kelas dan otorisasi khusus admin
```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class KonfirmasiCashRequest extends FormRequest
{
    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return $this->user()?->role === 'admin';
    }
```
- Arti: Memeriksa apakah user yang sedang login punya properti `role` persis `'admin'`, dengan null-safe operator `?->` supaya aman saat tidak ada user terautentikasi.
- Fungsi: Memberikan pertahanan lapis kedua (defense-in-depth) di dalam Form Request selain middleware `role:admin` pada grup rute.
- Kegunaan: Mengunci aksi pelunasan tagihan tunai agar tidak pernah bisa dijalankan oleh penyewa atau panggilan controller yang lolos dari middleware rute.
- Manfaat & Dampak: Karena aksi ini langsung mengubah status pembayaran uang sewa menjadi lunas di database, validasi peran ganda di middleware dan Form Request meminimalkan risiko eskalasi hak akses jika definisi rute keliru diedit.

#### Baris 17-36: Aturan validasi catatan dan pesan batas karakter
```php
    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        return [
            'catatan' => ['nullable', 'string', 'max:500'],
        ];
    }

    /**
     * Get custom messages for validator errors.
     */
    public function messages(): array
    {
        return [
            'catatan.max' => 'Catatan konfirmasi maksimal 500 karakter.',
        ];
    }
}
```
- Arti: Membolehkan field `catatan` kosong (`nullable`), dan jika diisi harus bertipe string maksimal 500 karakter dengan pesan khusus saat melebihi batas.
- Fungsi: Menjaga panjang keterangan pembayaran tunai (seperti nama penerima atau nomor kuitansi fisik) agar muat di kolom database dan tidak membebani penyimpanan.
- Kegunaan: Dipakai di modal konfirmasi cash pada daftar/detail tagihan admin.
- Manfaat & Dampak: Tanpa `max:500`, input teks raksasa bisa memicu SQL truncation error atau merusak tata letak riwayat pembayaran di UI nota.

**Catatan Baris Kritis**
- Baris 14: Pengecekan `$this->user()?->role === 'admin'` menjaga integritas aksi finansial pelunasan tunai di level request secara mandiri dari konfigurasi rute.

## `app/Http/Requests/ProfileCompletionRequest.php` (75 baris)

**Konteks File**
Form Request ini menjadi parameter `ProfileCompletionController::store()` untuk rute `POST /profil/complete` (`profil.complete.store`) di `routes/web.php`. Penyewa yang baru login (terutama dari Google OAuth atau registrasi cepat dengan `no_hp` sementara berawalan `temp_`) akan diarahkan oleh middleware `EnsureProfileIsComplete` ke form ini sampai keempat data identitas dasarnya valid.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Namespace, trait HasSanitizedInput, dan otorisasi user login
```php
<?php

namespace App\Http\Requests;

use App\Http\Requests\Traits\HasSanitizedInput;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class ProfileCompletionRequest extends FormRequest
{
    use HasSanitizedInput;

    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return $this->user() !== null;
    }
```
- Arti: Mengimpor trait `HasSanitizedInput` serta builder `Rule`, lalu menetapkan `authorize()` hanya meloloskan pengguna yang sudah terautentikasi (`$this->user() !== null`).
- Fungsi: Menolak request anonim yang tidak punya sesi login dengan HTTP 403 sebelum menyentuh `prepareForValidation()` atau `rules()`.
- Kegunaan: Memastikan hanya pemilik sesi aktif yang dapat mengirim form pelengkapan profil akunnya sendiri.
- Manfaat & Dampak: Menjaga asumsi `$this->user()` selalu valid saat mengambil `$userId` dan `$penyewaId` di method validasi berikutnya.

#### Baris 21-38: Persiapan fallback data penyewa lama dan pemanggilan sanitizeInputs
```php
    /**
     * Prepare the data for validation.
     */
    protected function prepareForValidation(): void
    {
        $user = $this->user();
        if ($user && $penyewa = $user->penyewa) {
            $this->merge([
                'nik'       => $this->input('nik') ?: $penyewa->nik,
                'nama_wali' => $this->input('nama_wali') ?: $penyewa->nama_wali,
                'no_wali'   => $this->input('no_wali') ?: $penyewa->no_wali,
            ]);
        }

        // Sanitasi nomor HP/Wali secara konsisten menggunakan Trait
        $this->sanitizeInputs([
        ]);
    }
```
- Arti: Jika user sudah punya record di relasi `$user->penyewa`, field `nik`, `nama_wali`, dan `no_wali` yang kosong di input form otomatis diisi memakai nilai lama dari tabel `penyewa` lewat operator Elvis `?:`. Setelah itu dipanggil `$this->sanitizeInputs([])` dengan array kosong.
- Fungsi: Membantu kasus ketika user hanya perlu melengkapi `no_hp` sementara data penyewa lain sebenarnya sudah pernah tersimpan di database, sehingga form yang menyembunyikan atau mengosongkan kolom lama tidak gagal aturan `required`.
- Kegunaan: Mengakomodasi skenario sinkronisasi data antara tabel `users` dan `penyewa` pada halaman `/profil/complete`.
- Manfaat & Dampak: Perhatikan baris 36-37: array yang dilempar ke `sanitizeInputs()` ternyata kosong! Akibatnya komentar di baris 35 tidak berjalan, jadi `no_hp` dan `no_wali` tetap divalidasi dalam format mentah (misal `0812...` atau `+628...`) tanpa dibersihkan dulu menjadi `628...` di tahap request ini. Hal ini juga berarti aturan `unique` pada `no_hp` tidak akan mendeteksi duplikat kalau satu akun menyimpan `08123456789` dan akun lain memasukkan `628123456789`!

#### Baris 40-55: Aturan validasi kontak, NIK 16 digit, dan data wali
```php
    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        $user = $this->user();
        $userId = $user?->id;
        $penyewaId = $user?->penyewa?->id;

        return [
            'no_hp'     => ['required', 'string', 'regex:/^(08|628|\+628)[0-9]{8,13}$/', Rule::unique('users', 'no_hp')->ignore($userId)],
            'nik'       => ['required', 'numeric', 'digits:16', Rule::unique('penyewa', 'nik')->ignore($penyewaId)],
            'nama_wali' => ['required', 'string', 'max:100'],
            'no_wali'   => ['required', 'string', 'regex:/^(08|628|\+628)[0-9]{8,13}$/'],
        ];
    }
```
- Arti: Menentukan empat field wajib: `no_hp` (harus cocok regex nomor Indonesia dan unik di tabel `users` kecuali milik `$userId`), `nik` (wajib 16 digit angka dan unik di tabel `penyewa` kecuali milik `$penyewaId`), `nama_wali` (teks maks 100 karakter), dan `no_wali` (cocok regex nomor Indonesia).
- Fungsi: Memastikan seluruh kolom syarat yang dicek oleh `User::isProfileComplete()` terisi dengan format valid dan bebas duplikasi antar penghuni.
- Kegunaan: Mencegah nomor WhatsApp dan NIK ganda sekaligus menjamin nomor wali valid untuk kontak darurat pengelola kos.
- Manfaat & Dampak: Pemakaian `->ignore($userId)` dan `->ignore($penyewaId)` membuat user tetap bisa menyimpan ulang form tanpa bentrok dengan datanya sendiri. Kalau `ignore()` lupa dipasang, penyewa yang cuma mengubah `no_wali` akan langsung ditolak karena `nik` dan `no_hp`-nya dianggap sudah dipakai orang lain.

#### Baris 57-75: Pesan error kustom bahasa Indonesia
```php
    /**
     * Get the custom validation messages.
     */
    public function messages(): array
    {
        return [
            'no_hp.required'     => 'Nomor WhatsApp wajib diisi.',
            'no_hp.regex'        => 'Format nomor WhatsApp tidak valid (gunakan format Indonesia seperti 0812xxx atau 62812xxx).',
            'no_hp.unique'       => 'Nomor WhatsApp sudah terdaftar pada akun lain.',
            'nik.required'       => 'NIK wajib diisi.',
            'nik.numeric'        => 'NIK harus berupa angka.',
            'nik.digits'         => 'NIK harus tepat 16 digit.',
            'nik.unique'         => 'NIK sudah terdaftar pada penyewa lain.',
            'nama_wali.required' => 'Nama wali wajib diisi.',
            'no_wali.required'   => 'Nomor HP wali wajib diisi.',
            'no_wali.regex'      => 'Format nomor HP wali tidak valid (gunakan format Indonesia seperti 0812xxx atau 62812xxx).',
        ];
    }
}
```
- Arti: Daftar pesan validasi berbahasa Indonesia yang menjelaskan format nomor Indonesia (`0812xxx` / `62812xxx`), panjang NIK 16 digit, dan konflik data unik.
- Fungsi: Menggantikan pesan error regex atau unique bawaan Laravel yang terlalu teknis bagi pengguna awam.
- Kegunaan: Ditampilkan tepat di bawah input form lengkapi profil agar calon penyewa tahu persis bagian mana yang perlu diperbaiki.
- Manfaat & Dampak: Memberi contoh konkret format nomor HP mengurangi kebingungan pengguna yang biasanya mengetik tanda hubung (`0812-3456-...`) atau spasi.

**Catatan Baris Kritis**
- Baris 36-37: Panggilan `$this->sanitizeInputs([]);` masih kosong meskipun komentarnya menyebut sanitasi nomor HP/Wali; karena tidak dinormalisasi sebelum cek `Rule::unique('users', 'no_hp')`, dua format berbeda dari nomor yang sama (`0812...` vs `62812...`) bisa lolos validasi unique jika belum dinormalisasi seragam di database.
- Baris 51: Aturan `Rule::unique('penyewa', 'nik')->ignore($penyewaId)` tidak memanggil `->withoutTrashed()`, sehingga NIK milik record `penyewa` yang sudah di-soft-delete masih berpotensi memblokir penyewa yang mendaftar kembali (berbeda dengan `Admin\KonfirmasiReservasiRequest` yang memakai `withoutTrashed()`).

## `app/Http/Requests/ProfileUpdateRequest.php` (78 baris)

**Konteks File**
Form Request ini dipakai oleh `ProfileController::update()` untuk menangani rute `PATCH /profile` (`profile.update`) dan alias `PATCH /penyewa/profile` (`penyewa.profile.update`) di `routes/web.php`. Selain memvalidasi pembaruan nama, email, dan nomor WhatsApp, kelas ini juga merawat kompatibilitas antara field `name` bawaan Laravel Breeze dan field `nama` yang dipakai database proyek.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace, impor dependensi, dan trait sanitasi
```php
<?php

namespace App\Http\Requests;

use App\Models\User;
use App\Http\Requests\Traits\HasSanitizedInput;
use Illuminate\Contracts\Validation\ValidationRule;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class ProfileUpdateRequest extends FormRequest
{
    use HasSanitizedInput;
```
- Arti: Mendefinisikan kelas `ProfileUpdateRequest`, mengimpor model `User`, trait `HasSanitizedInput`, `ValidationRule` (untuk PHPDoc), serta `Rule`, lalu mengaktifkan trait sanitasi di dalam kelas.
- Fungsi: Menyiapkan kemampuan `sanitizeInputs()` dan pemetaan tabel otomatis dari model `User` saat membuat aturan `Rule::unique(User::class)`.
- Kegunaan: Menjadi validator terpusat untuk pembaruan profil akun admin maupun penyewa.
- Manfaat & Dampak: Perhatikan kelas ini tidak mendeklarasikan method `authorize()`; secara default di Laravel `FormRequest::passesAuthorization()` otomatis mengembalikan `true` bila `authorize()` tidak didefinisikan, karena proteksi autentikasi sudah dipegang middleware `auth` di `routes/web.php`.

#### Baris 15-30: Sinkronisasi field name/nama dan sanitasi email
```php
    /**
     * Prepare the data for validation.
     */
    protected function prepareForValidation(): void
    {
        if ($this->has('name') && !$this->has('nama')) {
            $this->merge(['nama' => $this->input('name')]);
        }
        if ($this->has('nama') && !$this->has('name')) {
            $this->merge(['name' => $this->input('nama')]);
        }

        $this->sanitizeInputs([
            'email' => 'email',
        ]);
    }
```
- Arti: Sebelum validasi jalan, jika request cuma membawa `name` maka nilainya disalin ke `nama`, dan sebaliknya jika cuma membawa `nama` maka disalin ke `name`. Setelah itu field `email` di-trim dan diubah ke huruf kecil melalui trait `sanitizeInputs()`.
- Fungsi: Menyamakan nama payload dari view baru (yang memakai `nama`) dengan test atau form bawaan Laravel Breeze (yang memakai `name`), sekaligus memastikan email selalu lowercase sebelum kena aturan `lowercase` dan `unique`.
- Kegunaan: Mencegah pecahnya test Breeze lama atau form profil antar portal saat nama kolom di tabel `users` menggunakan bahasa Indonesia (`nama`).
- Manfaat & Dampak: Tanpa blok sinkronisasi baris 20-25, submit form yang hanya mengirim `name` akan membuat `$request->validated()['nama']` tidak ada, atau memicu error pada controller yang membaca `$request->nama`. Sementara sanitasi email di sini mencegah error konyol saat pengguna mengetik huruf kapital di awal email (`Budi@gmail.com`) yang bakal ditolak oleh aturan `'lowercase'` di baris 47.

#### Baris 32-59: Aturan validasi nama, email, dan nomor WhatsApp
```php
    /**
     * Get the validation rules that apply to the request.
     *
     * @return array<string, ValidationRule|array<mixed>|string>
     */
    public function rules(): array
    {
        $userId = $this->user()?->id;

        return [
            'nama' => ['required_without:name', 'nullable', 'string', 'max:255'],
            'name' => ['required_without:nama', 'nullable', 'string', 'max:255'],
            'email' => [
                'required',
                'string',
                'lowercase',
                'email',
                'max:255',
                Rule::unique(User::class)->ignore($userId),
            ],
            'no_hp' => [
                'required',
                'string',
                'regex:/^(08|628|\+628)[0-9]{8,13}$/',
                Rule::unique(User::class)->ignore($userId),
            ],
        ];
    }
```
- Arti: Memastikan minimal salah satu dari `nama` atau `name` terisi (maks 255 karakter), `email` wajib huruf kecil berformat email valid dan unik di tabel `users` (kecuali ID sendiri), serta `no_hp` wajib cocok regex nomor Indonesia dan unik di tabel `users` (kecuali ID sendiri).
- Fungsi: Menjaga integritas kolom unik `email` dan `no_hp` di tabel `users` setiap kali pengguna mengubah profilnya.
- Kegunaan: Dipakai saat admin atau penyewa memperbarui nama, alamat email login, atau nomor WhatsApp penerima notifikasi tagihan.
- Manfaat & Dampak: Pemakaian `Rule::unique(User::class)->ignore($userId)` secara otomatis memakai nama kolom yang sama dengan kunci field (`email` dan `no_hp`) pada tabel model `User`. Karena `no_hp` tidak disanitasi menjadi `628xxx` di `prepareForValidation()`, pengecekan unique masih sensitif terhadap beda awalan `08` vs `628`, sama persis dengan kondisi di `ProfileCompletionRequest`.

#### Baris 61-78: Pesan kesalahan kustom bahasa Indonesia
```php
    /**
     * Get the validation error messages.
     */
    public function messages(): array
    {
        return [
            'nama.required'         => 'Nama lengkap wajib diisi.',
            'nama.required_without' => 'Nama lengkap wajib diisi.',
            'name.required'         => 'Nama lengkap wajib diisi.',
            'name.required_without' => 'Nama lengkap wajib diisi.',
            'email.required'        => 'Alamat email wajib diisi.',
            'email.unique'          => 'Alamat email sudah terdaftar pada akun lain.',
            'no_hp.required'        => 'Nomor WhatsApp wajib diisi.',
            'no_hp.regex'           => 'Format nomor WhatsApp tidak valid (gunakan format Indonesia seperti 0812xxx atau 62812xxx).',
            'no_hp.unique'          => 'Nomor WhatsApp sudah terdaftar pada akun lain.',
        ];
    }
}
```
- Arti: Memetakan pesan error ramah pengguna untuk kegagalan `nama`/`name`, `email`, dan `no_hp`.
- Fungsi: Menyediakan pesan seragam ("Nama lengkap wajib diisi.") baik validasi gagal di kunci `nama` maupun `name`.
- Kegunaan: Tampil pada form pengaturan profil di halaman `/profile` saat user mengosongkan kolom atau memasukkan email/nomor HP milik akun lain.
- Manfaat & Dampak: Karena aturan `nama` dan `name` memakai `required_without`, penyediaan kunci `nama.required_without` dan `name.required_without` di sini memastikan pesan default Inggris Laravel seperti *"The nama field is required when name is not present"* tidak bocor ke layar pengguna.

**Catatan Baris Kritis**
- Baris 27-29: Hanya `email` yang masuk ke `$this->sanitizeInputs(...)`, sedangkan `no_hp` tidak ikut disanitasi ke format `628xxx` sebelum dicek `Rule::unique(User::class)->ignore($userId)`; akibatnya dua format awalan berbeda dari nomor yang sama berisiko lolos validasi unique.
- Baris 50 & 56: Jika kelas ini suatu saat dipanggil tanpa middleware `auth` sehingga `$userId` bernilai `null`, `ignore(null)` tidak mengabaikan baris mana pun dan akan menolak seluruh pembaruan profil.

## `app/Http/Requests/StoreKamarRequest.php` (50 baris)

**Konteks File**
Form Request ini dipasang pada `Admin\KamarController::store()` yang melayani `POST /admin/kamar` (dari `Route::resource('kamar', ...)` di `routes/web.php`). Admin menggunakannya saat menambahkan unit kamar baru beserta tarif bulanan, tipe kamar, dan foto unggahan.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Namespace, deklarasi kelas, dan otorisasi
```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StoreKamarRequest extends FormRequest
{
    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return true;
    }
```
- Arti: Mendeklarasikan `StoreKamarRequest` dengan mengimpor `Rule`, lalu mengembalikan `true` langsung di `authorize()`.
- Fungsi: Meloloskan fase otorisasi di level Form Request karena pemeriksaan login dan hak akses admin diserahkan penuh ke middleware `['auth', 'role:admin', ...]` pada grup rute admin.
- Kegunaan: Menyiapkan jalur validasi tambah kamar di panel admin kos.
- Manfaat & Dampak: Desain ini mengandalkan konfigurasi rute agar selalu terlindungi. Jika suatu saat method `store()` dipanggil lewat rute baru yang lupa dipasang `role:admin`, Form Request ini tidak akan mencegat user non-admin.

#### Baris 18-33: Aturan validasi data master kamar dan unggahan foto
```php
    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        return [
            'nomor_kamar' => ['required', 'string', 'max:10', Rule::unique('kamar', 'nomor_kamar')],
            'lantai'      => ['required', 'integer', 'min:1'],
            'tipe'        => ['required', Rule::in(['standar', 'deluxe', 'vip'])],
            'luas_m2'     => ['required', 'numeric', 'min:0'],
            'harga_bulan' => ['required', 'numeric', 'min:0'],
            'deskripsi'   => ['nullable', 'string'],
            'foto'        => ['nullable', 'image', 'mimes:jpg,jpeg,png,webp', 'max:2048'],
            'status'      => ['nullable', Rule::in(['tersedia', 'terisi', 'maintenance'])],
        ];
    }
```
- Arti: Memvalidasi 8 field kamar: `nomor_kamar` unik maks 10 karakter di tabel `kamar`, `lantai` bilangan bulat minimal 1, `tipe` terbatas pada `standar`/`deluxe`/`vip`, `luas_m2` dan `harga_bulan` angka tidak negatif, `deskripsi` teks bebas opsional, `foto` gambar `jpg`/`jpeg`/`png`/`webp` maksimal 2048 KB (2 MB), serta `status` opsional dari tiga pilihan status kamar.
- Fungsi: Menjaga kualitas data master kamar sekaligus membatasi jenis dan ukuran file gambar yang boleh masuk ke storage server.
- Kegunaan: Mencegah dua kamar memakai nomor yang sama (misal dua kamar `"A01"`), harga sewa negatif, atau unggahan file berbahaya seperti `.php`/`.svg` lewat input foto.
- Manfaat & Dampak: Kombinasi `'image'` dan `'mimes:jpg,jpeg,png,webp'` memeriksa MIME type asli berkas (bukan hanya ekstensi teks) sehingga file non-gambar yang diganti ekstensinya akan ditolak. Namun karena `StoreKamarRequest` tidak memakai trait sanitasi mata uang, form admin harus mengirim `harga_bulan` sebagai angka bersih (misalnya `1500000`, bukan `"Rp 1.500.000"`).

#### Baris 35-50: Pesan error kustom bahasa Indonesia
```php
    /**
     * Get custom messages for validator errors.
     */
    public function messages(): array
    {
        return [
            'nomor_kamar.required' => 'Nomor kamar wajib diisi.',
            'nomor_kamar.unique'   => 'Nomor kamar sudah terdaftar.',
            'lantai.required'      => 'Posisi lantai wajib diisi.',
            'tipe.required'        => 'Tipe kamar wajib dipilih.',
            'harga_bulan.required' => 'Harga sewa per bulan wajib diisi.',
            'foto.image'           => 'Berkas foto harus berupa gambar.',
            'foto.max'             => 'Ukuran foto maksimal 2MB.',
        ];
    }
}
```
- Arti: Kumpulan tujuh pesan error kustom berbahasa Indonesia untuk field wajib utama dan kesalahan berkas foto.
- Fungsi: Menampilkan alasan gagal simpan yang langsung dimengerti admin di form tambah kamar.
- Kegunaan: Memberi umpan balik cepat saat admin lupa mengisi nomor kamar, mengetik nomor duplikat, atau mengunggah foto di atas 2 MB.
- Manfaat & Dampak: Pesan untuk `foto.mimes` dan `luas_m2` belum didefinisikan secara eksplisit sehingga akan jatuh ke terjemahan bawaan Laravel, tetapi kasus salah unggah tersering sudah tertangani rapi.

**Catatan Baris Kritis**
- Baris 15: `authorize()` selalu mengembalikan `true` tanpa cek `$this->user()?->role === 'admin'`, jadi keamanan akses bergantung mutlak pada middleware grup rute `/admin`.
- Baris 24: `Rule::unique('kamar', 'nomor_kamar')` tidak memakai `->withoutTrashed()`; jika ada kamar lama yang sudah soft-deleted dengan nomor `"101"`, admin harus me-restore kamar tersebut (via route `admin.kamar.restore`) daripada membuat kamar baru bernomor sama.
- Baris 30: Aturan `image`, `mimes:jpg,jpeg,png,webp`, dan `max:2048` adalah pagar keamanan unggahan berkas agar server tidak menerima file eksekusi atau gambar berukuran masif.

## `app/Http/Requests/StorePenyewaRequest.php` (82 baris)

**Konteks File**
Form Request ini digunakan oleh `Admin\PenyewaController::store()` pada rute `POST /admin/penyewa`. Ketika admin mendaftarkan penghuni secara manual (walk-in atau tanpa alur reservasi online), satu form sekaligus membuat record akun di tabel `users` dan kontrak hunian di tabel `penyewa`, lengkap dengan pengecekan ketersediaan kamar secara real-time melalui `App\Rules\KamarTersediaRule`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Namespace, impor trait dan custom rule, serta otorisasi
```php
<?php

namespace App\Http\Requests;

use App\Http\Requests\Traits\HasSanitizedInput;
use App\Rules\KamarTersediaRule;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StorePenyewaRequest extends FormRequest
{
    use HasSanitizedInput;

    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return true;
    }
```
- Arti: Mengaktifkan trait `HasSanitizedInput` dan mengimpor custom validation rule `KamarTersediaRule`, dengan `authorize()` mengembalikan `true`.
- Fungsi: Menghubungkan proses sanitasi input dan pemeriksaan status kamar ke siklus hidup validasi Laravel sebelum controller mengeksekusi transaksi pembuatan penyewa.
- Kegunaan: Melayani form input penyewa baru di portal admin.
- Manfaat & Dampak: Sama seperti `StoreKamarRequest`, keamanan peran ditumpukan sepenuhnya pada middleware `role:admin` di `routes/web.php`.

#### Baris 22-34: Sanitasi lima input sekaligus di prepareForValidation()
```php
    /**
     * Prepare the data for validation.
     */
    protected function prepareForValidation(): void
    {
        $this->sanitizeInputs([
            'email'      => 'email',
            'no_hp'      => 'phone',
            'no_wali'    => 'phone',
            'deposit'    => 'currency',
            'harga_sewa' => 'currency',
        ]);
    }
```
- Arti: Sebelum validasi dijalankan, email dibersihkan menjadi huruf kecil tanpa spasi, `no_hp` dan `no_wali` dinormalisasi ke format `628xxx`, sedangkan `deposit` dan `harga_sewa` diubah dari format string rupiah (misalnya `"Rp 1.250.000"`) menjadi angka float standar.
- Fungsi: Memastikan data masuk ke validator dan ke database sudah seragam, termasuk pengecekan keunikan `email` dan `no_hp` di tabel `users`.
- Kegunaan: Membolehkan admin mengetik nomor HP pakai format `0812-3456-7890` dan nominal pakai titik ribuan tanpa memicu error validasi `numeric` atau gagal pengiriman pesan WhatsApp via Fonnte.
- Manfaat & Dampak: Berbeda dari `ProfileCompletionRequest` dan `ProfileUpdateRequest`, di sini `no_hp` benar-benar dinormalisasi ke `628xxx` dulu sebelum dicek `Rule::unique('users', 'no_hp')`, sehingga duplikasi antar variasi awalan nomor (`08` vs `628`) jauh lebih sulit lolos.

#### Baris 36-64: Aturan validasi gabungan tabel users, penyewa, dan batas durasi dinamis
```php
    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        $maxDurasi = config('reservasi.max_durasi.' . $this->input('tipe_sewa'), 12);

        return [
            // Field untuk tabel users
            'nama'          => ['required', 'string', 'max:100'],
            'email'         => ['required', 'email', 'max:150', Rule::unique('users', 'email')],
            'no_hp'         => ['required', 'string', 'regex:/^(08|628|\+628)[0-9]{8,13}$/', Rule::unique('users', 'no_hp')],

            // Field untuk tabel penyewa
            'nik'           => ['required', 'numeric', 'digits:16', Rule::unique('penyewa', 'nik')],
            'kamar_id'      => [
                'required',
                new KamarTersediaRule(),
            ],
            'tanggal_masuk' => ['required', 'date'],
            'deposit'       => ['nullable', 'numeric', 'min:0'],
            'harga_sewa'    => ['nullable', 'numeric', 'min:0'],
            'nama_wali'     => ['required', 'string', 'max:100'],
            'no_wali'       => ['required', 'string', 'regex:/^(08|628|\+628)[0-9]{8,13}$/'],
            'catatan'       => ['nullable', 'string'],
            'tipe_sewa'     => ['required', 'string', Rule::in(['harian', 'mingguan', 'bulanan'])],
            'durasi'        => ['required', 'integer', 'min:1', 'max:' . $maxDurasi],
        ];
    }
```
- Arti: Membaca batas maksimal durasi dari `config/reservasi.php` sesuai `tipe_sewa` (`harian` => 30, `mingguan` => 8, `bulanan` => 12, default fallback 12), lalu memvalidasi 13 field untuk dua tabel sekaligus. Khusus `kamar_id`, validasi memakai `new KamarTersediaRule()` tanpa argumen agar hanya kamar berstatus `'tersedia'` yang bisa dipilih.
- Fungsi: Menolak pendaftaran bila email/no HP/NIK sudah dipakai, kamar sedang terisi atau maintenance, nomor HP tidak cocok pola Indonesia, atau durasi sewa melebihi kebijakan bisnis.
- Kegunaan: Mencegah kondisi double-booking kamar pada input manual admin dan menjamin semua kolom wajib pembuatan akun serta tagihan awal tersedia.
- Manfaat & Dampak: Menarik nilai `$maxDurasi` dari file konfigurasi menjaga keseragaman aturan antara reservasi online dan input manual admin. Jika `new KamarTersediaRule()` dihapus lalu diganti sekadar `exists:kamar,id`, admin bisa tanpa sengaja memasukkan penghuni baru ke kamar yang sudah terisi orang lain!

#### Baris 66-82: Pesan error kustom bahasa Indonesia
```php
    /**
     * Get custom messages for validator errors.
     */
    public function messages(): array
    {
        return [
            'kamar_id.required' => 'Kamar harus dipilih.',
            'no_hp.regex'       => 'Format nomor WhatsApp tidak valid (gunakan format Indonesia seperti 0812xxx atau 62812xxx).',
            'no_hp.unique'      => 'Nomor WhatsApp sudah terdaftar pada akun lain.',
            'no_wali.regex'     => 'Format nomor HP wali tidak valid.',
            'nik.digits'        => 'NIK harus berupa bilangan tepat 16 digit.',
            'nik.numeric'       => 'NIK hanya boleh diisi oleh karakter angka.',
            'nik.unique'        => 'NIK ini sudah terdaftar untuk penyewa lain.',
            'durasi.max'        => 'Durasi sewa ' . ($this->input('tipe_sewa') ?: 'bulanan') . ' maksimal :max bulan.',
        ];
    }
}
```
- Arti: Daftar delapan pesan kesalahan spesifik untuk pemilihan kamar, format/duplikasi nomor HP, NIK 16 digit, serta kelebihan batas durasi.
- Fungsi: Menyediakan feedback error langsung di form tambah penyewa saat data identitas atau durasi gagal lolos validasi.
- Kegunaan: Memandu admin memperbaiki input form tanpa harus menebak arti kode validasi Laravel.
- Manfaat & Dampak: Lihat baris 79: satuan di akhir kalimat ditulis keras sebagai `bulan.` meskipun `$this->input('tipe_sewa')` bisa bernilai `harian` atau `mingguan`, sehingga jika admin memasukkan durasi harian `40`, pesannya bakal berbunyi janggal: *"Durasi sewa harian maksimal 30 bulan."* (Bandingkan dengan `StoreReservasiRequest` dan `UpdatePenyewaRequest` yang lebih netral tanpa kata `bulan`).

**Catatan Baris Kritis**
- Baris 51-54: `new KamarTersediaRule()` bertugas mencegah kamar yang sudah `terisi` atau `maintenance` ditempati penyewa baru; jangan sampai dilepas dari aturan `kamar_id`.
- Baris 50: `Rule::unique('penyewa', 'nik')` tidak mengecualikan data soft-deleted (`withoutTrashed()`), jadi mendaftarkan ulang eks penyewa yang pernah dihapus lembut dengan NIK sama akan ditolak di sini.
- Baris 79: Pesan `durasi.max` menulis satuan `bulan.` secara hardcoded untuk semua `tipe_sewa`, yang bisa membingungkan admin saat mengisi sewa `harian` atau `mingguan`.

## `app/Http/Requests/StoreReservasiRequest.php` (55 baris)

**Konteks File**
Form Request ini diterima oleh `Penyewa\ReservasiController::store()` pada rute `POST /penyewa/reservasi` (`penyewa.reservasi.store`) di `routes/web.php`. Calon penghuni yang sudah login dan melengkapi profil menggunakan endpoint ini saat mengajukan pemesanan kamar beserta pilihan tipe sewa, tanggal mulai, durasi, dan opsi pembayaran uang muka (DP).

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Namespace, deklarasi kelas, dan otorisasi user login
```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StoreReservasiRequest extends FormRequest
{
    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return $this->user() !== null;
    }
```
- Arti: Mendeklarasikan `StoreReservasiRequest` dan mewajibkan request datang dari pengguna yang sudah memiliki sesi login (`$this->user() !== null`).
- Fungsi: Mencegah request tak terautentikasi membuat reservasi kamar baru di level Form Request.
- Kegunaan: Menjadi lapis proteksi tambahan selain middleware `['auth', 'role:penyewa', 'ensure.profile.complete', 'ensure.password.changed']` pada grup rute penyewa.
- Manfaat & Dampak: Pengecekan ini memastikan controller bisa langsung memakai `$request->user()` untuk mengaitkan `user_id` reservasi tanpa risiko null pointer.

#### Baris 18-32: Aturan validasi kamar, jadwal, durasi dinamis, dan opsi DP
```php
    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        $maxDurasi = config('reservasi.max_durasi.' . $this->input('tipe_sewa'), 12);

        return [
            'kamar_id'      => ['required', 'integer', Rule::exists('kamar', 'id')],
            'tipe_sewa'     => ['required', 'string', Rule::in(['harian', 'mingguan', 'bulanan'])],
            'tanggal_mulai' => ['required', 'date_format:Y-m-d', 'after_or_equal:today'],
            'durasi'        => ['required', 'integer', 'min:1', 'max:' . $maxDurasi],
            'is_dp'         => ['nullable', 'boolean'],
        ];
    }
```
- Arti: Mengambil batas durasi sesuai `tipe_sewa` dari `config/reservasi.php`, lalu mengecek bahwa `kamar_id` benar ada di tabel `kamar`, `tipe_sewa` salah satu dari tiga opsi resmi, `tanggal_mulai` berformat `Y-m-d` dan minimal hari ini, `durasi` antara `1` sampai `$maxDurasi`, serta `is_dp` opsional bertipe boolean.
- Fungsi: Menyaring payload booking dari form reservasi sebelum service reservasi menghitung total biaya, nominal DP 30%, dan memeriksa bentrok jadwal kamar.
- Kegunaan: Mencegah manipulasi ID kamar fiktif, pemesanan mundur ke tanggal lampau, atau input durasi berlebihan dari inspeksi elemen browser.
- Manfaat & Dampak: Aturan `Rule::exists('kamar', 'id')` di sini hanya memastikan baris kamar ada di database (termasuk yang statusnya belum dicek bentroknya), sehingga pengecekan ketersediaan kamar aktual dan lock concurrency tetap wajib dilakukan oleh controller/service reservasi di dalam transaksi database.

#### Baris 34-55: Pesan kesalahan lengkap untuk seluruh aturan reservasi
```php
    /**
     * Get custom error messages for validator failures.
     */
    public function messages(): array
    {
        return [
            'kamar_id.required'          => 'Kamar harus dipilih.',
            'kamar_id.integer'           => 'ID Kamar harus berupa angka.',
            'kamar_id.exists'            => 'Kamar yang dipilih tidak valid.',
            'tipe_sewa.required'         => 'Tipe sewa wajib dipilih.',
            'tipe_sewa.in'               => 'Tipe sewa harus berupa harian, mingguan, atau bulanan.',
            'tanggal_mulai.required'     => 'Tanggal mulai sewa wajib diisi.',
            'tanggal_mulai.date_format'  => 'Format tanggal mulai sewa harus YYYY-MM-DD.',
            'tanggal_mulai.after_or_equal' => 'Tanggal mulai sewa tidak boleh sebelum hari ini.',
            'durasi.required'            => 'Durasi sewa wajib diisi.',
            'durasi.integer'             => 'Durasi sewa harus berupa angka.',
            'durasi.min'                 => 'Durasi sewa minimal adalah :min.',
            'durasi.max'                 => 'Durasi sewa melebihi batas maksimal untuk tipe sewa yang dipilih (maksimal :max).',
            'is_dp.boolean'              => 'Pilihan pembayaran DP harus valid.',
        ];
    }
}
```
- Arti: Memetakan 13 pesan error bahasa Indonesia yang mencakup semua aturan validasi di method `rules()`, memakai placeholder `:min` dan `:max` dari Laravel untuk menampilkan angka batas dinamis secara akurat.
- Fungsi: Menampilkan penjelasan gagal validasi yang konsisten dan mudah dibaca calon penghuni di halaman pemesanan kamar.
- Kegunaan: Mengurangi kebingungan pengguna saat mengisi tanggal masuk atau memilih durasi di luar rentang yang diizinkan (30 hari, 8 minggu, atau 12 bulan).
- Manfaat & Dampak: Penulisan kalimat `maksimal :max` tanpa menempelkan satuan `bulan` membuat pesan tetap benar untuk semua pilihan `tipe_sewa`, baik harian, mingguan, maupun bulanan.

**Catatan Baris Kritis**
- Baris 26: `Rule::exists('kamar', 'id')` tidak menyaring `deleted_at IS NULL` maupun `status = 'tersedia'`; keamanan agar kamar yang sudah dihapus lembut atau bentrok jadwal tidak bisa di-booking bergantung sepenuhnya pada logika di `Penyewa\ReservasiController` dan service reservasi.
- Baris 28: `after_or_equal:today` menggunakan zona waktu aplikasi (`config('app.timezone')`); pastikan timezone server/app diset ke `Asia/Jakarta` agar penyewa tidak ditolak saat memesan sekitar tengah malam WIB.

## `app/Http/Requests/UpdateKamarRequest.php` (54 baris)

**Konteks File**
Form Request ini menjadi parameter `Admin\KamarController::update()` untuk rute `PUT/PATCH /admin/kamar/{kamar}` di `routes/web.php`. Polanya hampir kembar dengan `StoreKamarRequest`, dengan satu pembeda utama: pengecualian ID kamar yang sedang disunting pada aturan keunikan `nomor_kamar`.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace, impor model Kamar, dan otorisasi
```php
<?php

namespace App\Http\Requests;

use App\Models\Kamar;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class UpdateKamarRequest extends FormRequest
{
    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return true;
    }
```
- Arti: Mengimpor model `App\Models\Kamar` agar bisa memeriksa tipe parameter route lewat `instanceof Kamar`, lalu meloloskan `authorize()` secara langsung.
- Fungsi: Menyiapkan kelas untuk membaca ID kamar dari route model binding sekaligus memvalidasi payload edit kamar.
- Kegunaan: Dipakai saat admin memperbarui harga, tipe, deskripsi, foto, atau status unit kamar yang sudah ada.
- Manfaat & Dampak: Seperti `StoreKamarRequest`, verifikasi role admin hanya dikawal oleh middleware rute.

#### Baris 19-37: Resolusi parameter route kamar dan aturan validasi pembaruan
```php
    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        $kamar = $this->route('kamar');
        $kamarId = $kamar instanceof Kamar ? $kamar->id : $kamar;

        return [
            'nomor_kamar' => ['required', 'string', 'max:10', Rule::unique('kamar', 'nomor_kamar')->ignore($kamarId)],
            'lantai'      => ['required', 'integer', 'min:1'],
            'tipe'        => ['required', Rule::in(['standar', 'deluxe', 'vip'])],
            'luas_m2'     => ['required', 'numeric', 'min:0'],
            'harga_bulan' => ['required', 'numeric', 'min:0'],
            'deskripsi'   => ['nullable', 'string'],
            'foto'        => ['nullable', 'image', 'mimes:jpg,jpeg,png,webp', 'max:2048'],
            'status'      => ['nullable', Rule::in(['tersedia', 'terisi', 'maintenance'])],
        ];
    }
```
- Arti: Mengambil parameter `{kamar}` dari URL rute; jika Laravel sudah mengikatnya menjadi objek `Kamar` maka diambil `$kamar->id`, sedangkan kalau masih berupa angka/string ID mentah (misal saat unit test) dipakai langsung sebagai `$kamarId`. Nilai ini kemudian dimasukkan ke `Rule::unique('kamar', 'nomor_kamar')->ignore($kamarId)`. Tujuh aturan field sisanya sama persis dengan `StoreKamarRequest`.
- Fungsi: Membolehkan admin menyimpan perubahan harga atau foto kamar tanpa ditolak gara-gara `nomor_kamar` yang tidak berubah dianggap duplikat dengan dirinya sendiri.
- Kegunaan: Mengamankan proses edit master kamar dari tabrakan nomor kamar sambil tetap menjaga format data dan batas foto 2 MB.
- Manfaat & Dampak: Pengecekan ternary `$kamar instanceof Kamar ? $kamar->id : $kamar` sangat praktis karena mencegah error saat request diuji langsung tanpa route model binding penuh.

#### Baris 39-54: Pesan error kustom bahasa Indonesia
```php
    /**
     * Get custom messages for validator errors.
     */
    public function messages(): array
    {
        return [
            'nomor_kamar.required' => 'Nomor kamar wajib diisi.',
            'nomor_kamar.unique'   => 'Nomor kamar sudah terdaftar.',
            'lantai.required'      => 'Posisi lantai wajib diisi.',
            'tipe.required'        => 'Tipe kamar wajib dipilih.',
            'harga_bulan.required' => 'Harga sewa per bulan wajib diisi.',
            'foto.image'           => 'Berkas foto harus berupa gambar.',
            'foto.max'             => 'Ukuran foto maksimal 2MB.',
        ];
    }
}
```
- Arti: Menyediakan tujuh pesan validasi berbahasa Indonesia yang identik dengan `StoreKamarRequest`.
- Fungsi: Menjaga pesan error di halaman edit kamar tetap konsisten dengan halaman tambah kamar.
- Kegunaan: Muncul pada form edit kamar admin saat input wajib dikosongkan, nomor bentrok dengan kamar lain, atau berkas foto terlalu besar.
- Manfaat & Dampak: Memudahkan admin langsung mengenali kolom mana yang salah isi saat melakukan pembaruan massal tarif kamar.

**Catatan Baris Kritis**
- Baris 24-28: Nama parameter `$this->route('kamar')` wajib cocok persis dengan nama parameter rute `{kamar}` di `Route::resource('kamar', ...)`; bila suatu saat diubah, `$kamarId` menjadi `null` dan setiap penyimpanan edit kamar tanpa ganti nomor akan gagal validasi `unique`.
- Baris 16: Tidak ada pengecekan role admin di `authorize()`, bergantung penuh pada middleware grup admin.

## `app/Http/Requests/UpdatePenyewaRequest.php` (92 baris)

**Konteks File**
Form Request ini dipasang pada `Admin\PenyewaController::update()` untuk rute `PUT/PATCH /admin/penyewa/{penyewa}` di `routes/web.php`. Ini salah satu validator paling padat aturan bisnisnya di proyek karena pembaruan data penyewa bisa mencakup pindah kamar, perubahan status aktif/nonaktif, reaktivasi eks penyewa, serta perubahan email, nomor HP, NIK, deposit, dan harga sewa sekaligus.

### Bedah Per Baris / Blok Kode

#### Baris 1-22: Namespace, impor dependensi, trait sanitasi, dan otorisasi
```php
<?php

namespace App\Http\Requests;

use App\Http\Requests\Traits\HasSanitizedInput;
use App\Models\Penyewa;
use App\Rules\KamarTersediaRule;
use App\Rules\TanpaPenyewaAktifLainRule;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class UpdatePenyewaRequest extends FormRequest
{
    use HasSanitizedInput;

    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return true;
    }
```
- Arti: Mengimpor trait `HasSanitizedInput`, model `Penyewa`, dan dua custom validation rule (`KamarTersediaRule` serta `TanpaPenyewaAktifLainRule`), lalu meloloskan `authorize()` ke middleware rute.
- Fungsi: Menyiapkan perangkat sanitasi input dan validasi domain hunian kamar sebelum data perubahan penyewa disimpan.
- Kegunaan: Melayani form edit data penyewa pada panel admin.
- Manfaat & Dampak: Menaruh kedua aturan bisnis berat di kelas `App\Rules\*` membuat Form Request ini tetap enak dibaca meski logika bentrok kamar dan reaktivasi penghuni cukup rumit.

#### Baris 24-36: Normalisasi input di prepareForValidation()
```php
    /**
     * Prepare the data for validation.
     */
    protected function prepareForValidation(): void
    {
        $this->sanitizeInputs([
            'email'      => 'email',
            'no_hp'      => 'phone',
            'no_wali'    => 'phone',
            'deposit'    => 'currency',
            'harga_sewa' => 'currency',
        ]);
    }
```
- Arti: Membersihkan lima input sensitif format (`email`, `no_hp`, `no_wali`, `deposit`, `harga_sewa`) melalui trait `HasSanitizedInput` sebelum validator berjalan.
- Fungsi: Mengubah format rupiah berpemisah ribuan menjadi angka float, menyamakan nomor HP ke `628xxx`, dan menormalkan huruf kecil email.
- Kegunaan: Memastikan admin bisa mengedit nominal deposit atau harga sewa dalam tampilan rupiah yang sudah terformat di UI tanpa gagal aturan `numeric`.
- Manfaat & Dampak: Normalisasi ini juga menjaga hasil `Rule::unique('users', 'no_hp')->ignore($userId)` akurat terhadap format standar database.

#### Baris 38-50: Resolusi model Penyewa dari route dan batas durasi dinamis
```php
    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        $penyewa = $this->route('penyewa');
        $penyewaModel = $penyewa instanceof Penyewa ? $penyewa : ($penyewa ? Penyewa::find($penyewa) : null);

        $userId = $penyewaModel ? $penyewaModel->user_id : null;
        $penyewaId = $penyewaModel ? $penyewaModel->id : null;

        $maxDurasi = config('reservasi.max_durasi.' . $this->input('tipe_sewa'), 12);
```
- Arti: Mengambil parameter `{penyewa}` dari route; jika sudah berupa model `Penyewa` langsung dipakai, kalau masih berupa ID mentah dicari ke database lewat `Penyewa::find($penyewa)`. Dari model tersebut diambil `$userId` (untuk mengecualikan unique di tabel `users`) dan `$penyewaId` (untuk mengecualikan unique NIK di tabel `penyewa` dan cek penghuni lain), plus menghitung `$maxDurasi` dari `config/reservasi.php`.
- Fungsi: Menyiapkan konteks identitas penyewa lama agar validasi unique dan aturan perpindahan/reaktivasi kamar tahu persis record mana yang sedang diedit.
- Kegunaan: Memungkinkan penyewa tetap menyimpan kamar yang sama saat statusnya tetap `aktif`, sekaligus tahu kalau penyewa lama berstatus `nonaktif` sedang coba diaktifkan kembali.
- Manfaat & Dampak: Penanganan fallback `Penyewa::find($penyewa)` menjaga Form Request tetap berfungsi bahkan bila dipanggil lewat rute tanpa implicit model binding.

#### Baris 51-75: Aturan validasi lengkap termasuk dua custom rule domain kamar
```php
        return [
            'nama'          => ['required', 'string', 'max:100'],
            'email'         => ['required', 'email', 'max:150', Rule::unique('users', 'email')->ignore($userId)],
            'no_hp'         => ['required', 'string', 'regex:/^(08|628|\+628)[0-9]{8,13}$/', Rule::unique('users', 'no_hp')->ignore($userId)],
            'nik'           => ['required', 'numeric', 'digits:16', Rule::unique('penyewa', 'nik')->ignore($penyewaId)],
            'kamar_id'      => [
                'required',
                new KamarTersediaRule($penyewaModel, $this->input('status')),
            ],
            'tanggal_masuk' => ['required', 'date'],
            'nama_wali'     => ['required', 'string', 'max:100'],
            'no_wali'       => ['required', 'string', 'regex:/^(08|628|\+628)[0-9]{8,13}$/'],
            'catatan'       => ['nullable', 'string'],
            'tipe_sewa'     => ['required', 'string', Rule::in(['harian', 'mingguan', 'bulanan'])],
            'durasi'        => ['required', 'integer', 'min:1', 'max:' . $maxDurasi],
            'deposit'       => ['required', 'numeric', 'min:0'],
            'harga_sewa'    => ['required', 'numeric', 'min:0'],
            'status'        => [
                'required',
                'string',
                Rule::in(['aktif', 'nonaktif']),
                new TanpaPenyewaAktifLainRule($this->input('kamar_id'), $penyewaId),
            ],
        ];
    }
```
- Arti: Memvalidasi 14 field pembaruan penyewa. Bedanya dari `StorePenyewaRequest`: `deposit` dan `harga_sewa` di sini wajib (`required`, bukan `nullable`), ada field `status` (`aktif`/`nonaktif`), `kamar_id` membawa `$penyewaModel` dan `$this->input('status')` ke `KamarTersediaRule`, lalu `status` sendiri dikawal oleh `TanpaPenyewaAktifLainRule($this->input('kamar_id'), $penyewaId)`.
- Fungsi: Menjamin dua aturan integritas hunian berjalan bersamaan:
  1. `KamarTersediaRule`: mengizinkan penyewa aktif bertahan di kamarnya sendiri meski status kamar sedang `terisi`, tetapi menolak pindah ke kamar lain yang tidak `tersedia` dan menolak reaktivasi penyewa `nonaktif` ke kamar lamanya apabila kamar itu tidak berstatus `tersedia`.
  2. `TanpaPenyewaAktifLainRule`: saat status baru adalah `aktif`, melakukan query ke tabel `penyewa` guna memastikan tidak ada penyewa aktif lain (selain `$penyewaId`) di `kamar_id` tujuan.
- Kegunaan: Mencegah konflik satu kamar ditempati dua penyewa aktif sekaligus saat admin memindahkan kamar atau mengaktifkan ulang eks penyewa.
- Manfaat & Dampak: Kedua rule saling melengkapi; `KamarTersediaRule` mengecek kolom `status` pada tabel `kamar`, sedangkan `TanpaPenyewaAktifLainRule` langsung mengecek tabel `penyewa` sehingga inkonsistensi status kamar di database tetap tidak bisa melahirkan double-occupancy.

#### Baris 77-92: Pesan kesalahan kustom bahasa Indonesia
```php
    /**
     * Get custom messages for validator errors.
     */
    public function messages(): array
    {
        return [
            'no_hp.regex'   => 'Format nomor WhatsApp tidak valid (gunakan format Indonesia seperti 0812xxx atau 62812xxx).',
            'no_hp.unique'  => 'Nomor WhatsApp sudah terdaftar pada akun lain.',
            'no_wali.regex' => 'Format nomor HP wali tidak valid.',
            'nik.digits'    => 'NIK harus berupa bilangan tepat 16 digit.',
            'nik.numeric'   => 'NIK hanya boleh diisi oleh karakter angka.',
            'nik.unique'    => 'NIK ini sudah terdaftar untuk penyewa lain.',
            'durasi.max'    => 'Durasi sewa melebihi batas maksimal untuk tipe sewa yang dipilih (maksimal :max).',
        ];
    }
}
```
- Arti: Tujuh pesan error berbahasa Indonesia untuk kontak, NIK, dan batas maksimal durasi (dengan kalimat netral `maksimal :max` tanpa menempelkan kata `bulan`).
- Fungsi: Melengkapi pesan gagal dari `KamarTersediaRule` dan `TanpaPenyewaAktifLainRule` (yang membawa pesan bahasanya sendiri lewat closure `$fail(...)`).
- Kegunaan: Memberi arahan perbaikan yang spesifik di form edit penyewa admin.
- Manfaat & Dampak: Semua error unik dan durasi muncul dengan bahasa seragam di UI tanpa membocorkan istilah teknis database.

**Catatan Baris Kritis**
- Baris 58 & 72: Kombinasi `KamarTersediaRule($penyewaModel, $this->input('status'))` dan `TanpaPenyewaAktifLainRule($this->input('kamar_id'), $penyewaId)` adalah pengaman inti anti double-occupancy di seluruh manajemen hunian kos.
- Baris 43-47: Jika parameter route tidak bernama `penyewa`, `$userId` dan `$penyewaId` jatuh ke `null`, yang membuat `ignore(null)` gagal mengecualikan data milik penyewa itu sendiri saat update.
- Baris 66-67: `deposit` dan `harga_sewa` bersifat `required` di sini (berbeda dari `StorePenyewaRequest` yang `nullable`), jadi form edit harus selalu mengirimkan nilai angka (minimal `0`).

## `app/Http/Requests/Admin/KonfirmasiReservasiRequest.php` (82 baris)

**Konteks File**
Form Request ini diterima oleh `Admin\ReservasiController::konfirmasi()` pada rute `POST /admin/reservasi/{reservasi}/konfirmasi` di `routes/web.php`. Saat admin mengonfirmasi pemesanan calon penghuni menjadi penyewa resmi di tabel `penyewa`, kelas ini memvalidasi NIK, data wali, nominal deposit, dan catatan admin, dengan pengecualian unik yang cermat bagi eks penyewa yang melakukan reservasi ulang.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Namespace Admin, trait SanitizesCurrency, dan otorisasi admin
```php
<?php

namespace App\Http\Requests\Admin;

use App\Traits\SanitizesCurrency;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class KonfirmasiReservasiRequest extends FormRequest
{
    use SanitizesCurrency;

    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return $this->user()?->role === 'admin';
    }
```
- Arti: Memakai trait `App\Traits\SanitizesCurrency` (trait khusus currency yang terpisah dari `HasSanitizedInput`, namun keduanya sama-sama memanggil `App\Support\Sanitizer::currency()`), lalu mengunci `authorize()` hanya bagi akun ber-role `'admin'`.
- Fungsi: Menjaga proses konversi reservasi menjadi penghuni aktif agar hanya bisa dieksekusi oleh admin di lapisan Form Request maupun middleware rute.
- Kegunaan: Mengamankan endpoint konfirmasi check-in/aktivasi reservasi pada panel admin.
- Manfaat & Dampak: Pengecekan peran eksplisit di sini melindungi transaksi pembuatan record `penyewa` dan pengubahan status kamar seandainya suatu saat rute admin berubah.

#### Baris 21-31: Sanitasi nominal deposit di prepareForValidation()
```php
    /**
     * Prepare data for validation by sanitizing currency input.
     */
    protected function prepareForValidation(): void
    {
        if ($this->has('deposit') && $this->input('deposit') !== null) {
            $this->merge([
                'deposit' => $this->sanitizeCurrency($this->input('deposit')),
            ]);
        }
    }
```
- Arti: Bila request menyertakan field `deposit` dan nilainya tidak `null`, nilainya dibersihkan lewat `$this->sanitizeCurrency(...)` lalu digabungkan kembali ke request.
- Fungsi: Mengubah string format rupiah dari modal konfirmasi (misal `"Rp 500.000"` atau `"500.000"`) menjadi nilai numerik float sebelum kena aturan `numeric` dan `min:0`.
- Kegunaan: Mempermudah admin memasukkan uang jaminan dengan format rupiah yang umum dipakai di form frontend.
- Manfaat & Dampak: Pengecekan `$this->input('deposit') !== null` memastikan deposit kosong tetap dibiarkan `null` agar cocok dengan aturan `'nullable'` di baris 59.

#### Baris 33-62: Aturan validasi NIK lintas user dengan withoutTrashed() serta data wali dan deposit
```php
    /**
     * Get the validation rules that apply to the request.
     *
     * @return array<string, \Illuminate\Contracts\Validation\ValidationRule|array<mixed>|string>
     */
    public function rules(): array
    {
        return [
            // NIK harus unik, KECUALI jika NIK itu milik user yang sama (reservasi ulang oleh orang yang sama)
            'nik' => [
                'required',
                'numeric',
                'digits:16',
                Rule::unique('penyewa', 'nik')
                    ->where(function ($query) {
                        // Hanya tolak jika NIK tersebut dimiliki oleh user LAIN
                        // (bukan user yang sedang membuat reservasi ini)
                        $reservasiUserId = $this->route('reservasi')?->user_id;
                        if ($reservasiUserId) {
                            $query->where('user_id', '!=', $reservasiUserId);
                        }
                    })
                    ->withoutTrashed(), // abaikan record penyewa yang sudah soft-deleted
            ],
            'nama_wali' => ['required', 'string', 'max:100'],
            'no_wali' => ['required', 'string', 'regex:/^(08|628|\+628)[0-9]{8,13}$/'],
            'deposit' => ['nullable', 'numeric', 'min:0'],
            'catatan_admin' => ['nullable', 'string', 'max:500'],
        ];
    }
```
- Arti: Memvalidasi `nik` 16 digit dengan aturan keunikan yang dimodifikasi: query `unique` pada tabel `penyewa` mengecualikan baris milik `user_id` pemilik reservasi ini (`where('user_id', '!=', $reservasiUserId)`) sekaligus mengabaikan baris yang sudah soft-deleted (`withoutTrashed()`). Empat field lain memvalidasi `nama_wali`, `no_wali` berformat HP Indonesia, `deposit` opsional minimal 0, dan `catatan_admin` maks 500 karakter.
- Fungsi: Mengizinkan penyewa lama yang pernah check-out atau record lamanya di-soft-delete untuk memesan ulang dan dikonfirmasi lagi memakai NIK miliknya sendiri, sambil tetap memblokir jika NIK itu masih tercatat milik akun orang lain.
- Kegunaan: Menyelesaikan kasus bisnis nyata di rumah kos di mana penghuni yang pernah keluar balik menyewa kamar lagi beberapa bulan kemudian memakai akun yang sama.
- Manfaat & Dampak: Kalau closure `where('user_id', '!=', ...)` dan `withoutTrashed()` tidak ada, admin bakal gagal mengonfirmasi setiap repeat-customer karena NIK mereka sudah ada di tabel `penyewa`. Satu catatan kecil: `$this->route('reservasi')?->user_id` mengandalkan implicit route model binding (parameter sudah berupa objek `Reservasi`); jika dipanggil dengan ID angka mentah, `?->user_id` akan memicu warning atau menghasilkan `null` sehingga pengecualian user yang sama tidak berjalan.

#### Baris 64-82: Pesan validasi kustom bahasa Indonesia
```php
    /**
     * Get custom messages for validator errors.
     */
    public function messages(): array
    {
        return [
            'nik.required' => 'NIK wajib diisi.',
            'nik.numeric' => 'NIK harus berupa angka.',
            'nik.digits' => 'NIK harus tepat 16 digit.',
            'nik.unique' => 'NIK sudah terdaftar pada penyewa lain.',
            'nama_wali.required' => 'Nama wali wajib diisi.',
            'no_wali.required' => 'Nomor HP wali wajib diisi.',
            'no_wali.regex' => 'Format nomor HP wali tidak valid.',
            'deposit.numeric' => 'Deposit harus berupa angka.',
            'deposit.min' => 'Deposit tidak boleh kurang dari 0.',
            'catatan_admin.max' => 'Catatan admin maksimal 500 karakter.',
        ];
    }
}
```
- Arti: Sepuluh pesan error bahasa Indonesia yang memetakan seluruh kemungkinan kesalahan input pada modal konfirmasi reservasi.
- Fungsi: Memberi penjelasan yang presisi pada admin bila NIK kurang dari 16 digit, NIK bentrok dengan penyewa lain, atau catatan melebihi 500 karakter.
- Kegunaan: Mempercepat proses verifikasi data identitas saat check-in di portal admin.
- Manfaat & Dampak: Semua aturan utama sudah tertutup pesan lokal sehingga tampilan error di modal konfirmasi tetap rapi dan seragam.

**Catatan Baris Kritis**
- Baris 18: Otorisasi eksplisit `$this->user()?->role === 'admin'` menjaga agar pengubahan status reservasi menjadi penghuni aktif tidak bisa dibajak oleh akun penyewa.
- Baris 46-56: Query pengecualian NIK memakai `$this->route('reservasi')?->user_id` dan `->withoutTrashed()`; karena tidak ada pemeriksaan `instanceof Reservasi`, rute pemanggil wajib selalu memakai route model binding `Reservasi $reservasi` agar repeat-customer tidak salah ditolak.

## `app/Http/Requests/Admin/StorePengeluaranRequest.php` (65 baris)

**Konteks File**
Form Request ini menjadi parameter `Admin\PengeluaranController::store()` pada rute `POST /admin/pengeluaran` dan sekaligus menjadi kelas induk bagi `UpdatePengeluaranRequest`. File ini menyaring pencatatan biaya operasional kos seperti perbaikan kamar, tagihan utilitas, dan unggahan foto nota belanja.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace Admin, trait SanitizesCurrency, dan otorisasi admin
```php
<?php

namespace App\Http\Requests\Admin;

use App\Traits\SanitizesCurrency;
use Illuminate\Foundation\Http\FormRequest;

class StorePengeluaranRequest extends FormRequest
{
    use SanitizesCurrency;

    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return $this->user()?->role === 'admin';
    }
```
- Arti: Menurunkan kelas dari `FormRequest`, mengaktifkan trait `App\Traits\SanitizesCurrency`, dan membatasi izin eksekusi khusus untuk user dengan role `'admin'`.
- Fungsi: Melindungi pencatatan pembukuan pengeluaran keuangan kos dari akses pengguna di luar admin.
- Kegunaan: Dipakai pada form tambah pengeluaran baru (dan diwarisi untuk form edit pengeluaran) di panel admin.
- Manfaat & Dampak: Data pengeluaran langsung memengaruhi kalkulasi laba bersih di laporan keuangan kos (`Admin\LaporanController`), sehingga proteksi otorisasi ganda di level request sangat tepat dipasang di sini.

#### Baris 20-27: Sanitasi input nominal di prepareForValidation()
```php
    protected function prepareForValidation(): void
    {
        if ($this->has('nominal') && $this->input('nominal') !== null) {
            $this->merge([
                'nominal' => $this->sanitizeCurrency($this->input('nominal')),
            ]);
        }
    }
```
- Arti: Sebelum validasi berjalan, field `nominal` yang ada dan tidak `null` dikonversi oleh `sanitizeCurrency()` dari format teks rupiah ke nilai float numerik.
- Fungsi: Membersihkan simbol `"Rp"`, spasi, dan titik pemisah ribuan supaya aturan `'numeric'` dan `'min:0'` menerima inputan visual dari frontend.
- Kegunaan: Menghindarkan admin dari error validasi saat menyalin nominal rupiah dari struk atau mengetik angka dengan pemisah ribuan.
- Manfaat & Dampak: Jika blok ini dihapus sementara input UI mengirim `"Rp 250.000"`, setiap simpan pengeluaran akan mentok pada pesan `"Nominal harus berupa angka."`.

#### Baris 29-42: Aturan validasi data pengeluaran dan unggahan bukti nota
```php
    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        return [
            'nama_pengeluaran' => ['required', 'string', 'max:150'],
            'kategori' => ['required', 'in:maintenance,utilitas,operasional,lainnya'],
            'nominal' => ['required', 'numeric', 'min:0'],
            'tanggal_pengeluaran' => ['required', 'date'],
            'bukti_nota' => ['nullable', 'image', 'mimes:jpg,jpeg,png', 'max:2048'],
            'keterangan' => ['nullable', 'string'],
        ];
    }
```
- Arti: Memvalidasi 6 kolom pengeluaran: `nama_pengeluaran` maks 150 karakter, `kategori` terbatas pada empat nilai (`maintenance`, `utilitas`, `operasional`, `lainnya`), `nominal` wajib numerik minimal 0, `tanggal_pengeluaran` wajib berformat tanggal valid, `bukti_nota` opsional berupa gambar `jpg`/`jpeg`/`png` maksimal 2 MB, serta `keterangan` teks opsional.
- Fungsi: Menjaga konsistensi kategori laporan bulanan, mencegah nominal negatif yang merusak rekap keuangan, dan membatasi format berkas nota yang disimpan ke disk.
- Kegunaan: Memastikan semua transaksi biaya kos siap diolah saat ekspor PDF, ekspor Excel, maupun grafik ringkasan keuangan.
- Manfaat & Dampak: Berbeda dari `StoreKamarRequest` dan `StoreKeluhanRequest` yang menerima `webp`, `bukti_nota` di sini hanya mengizinkan `jpg,jpeg,png` (seringkali lebih aman bagi library generator PDF seperti DomPDF saat mencetak lampiran atau menghindari format yang belum didukung renderer tertentu).

#### Baris 44-65: Pesan error kustom bahasa Indonesia
```php
    /**
     * Get custom messages for validator errors.
     */
    public function messages(): array
    {
        return [
            'nama_pengeluaran.required' => 'Nama pengeluaran wajib diisi.',
            'nama_pengeluaran.max' => 'Nama pengeluaran maksimal 150 karakter.',
            'kategori.required' => 'Kategori wajib diisi.',
            'kategori.in' => 'Kategori tidak valid.',
            'nominal.required' => 'Nominal wajib diisi.',
            'nominal.numeric' => 'Nominal harus berupa angka.',
            'nominal.min' => 'Nominal tidak boleh kurang dari 0.',
            'tanggal_pengeluaran.required' => 'Tanggal pengeluaran wajib diisi.',
            'tanggal_pengeluaran.date' => 'Format tanggal pengeluaran tidak valid.',
            'bukti_nota.image' => 'Bukti nota harus berupa gambar.',
            'bukti_nota.mimes' => 'Format bukti nota harus jpg, jpeg, atau png.',
            'bukti_nota.max' => 'Ukuran bukti nota maksimal 2MB.',
        ];
    }
}
```
- Arti: Dua belas pesan error berbahasa Indonesia yang menutup hampir semua aturan validasi di method `rules()`.
- Fungsi: Memberi notifikasi error yang jelas pada form pengeluaran bila kategori dimanipulasi, nominal bernilai minus, atau foto nota berformat `webp`/`pdf` maupun di atas 2 MB.
- Kegunaan: Membantu admin langsung memperbaiki data pembukuan tanpa menebak aturan backend.
- Manfaat & Dampak: Karena kelas ini diwarisi penuh oleh `UpdatePengeluaranRequest`, pemeliharaan pesan error cukup dilakukan di satu file saja.

**Catatan Baris Kritis**
- Baris 17: Pengecekan `$this->user()?->role === 'admin'` mengamankan integritas catatan keuangan dari akses tidak sah.
- Baris 37: Aturan `min:0` mencegah entri nominal negatif yang bisa memanipulasi total pengeluaran dan menggelembungkan laba bersih secara keliru.
- Baris 39: Pembatasan `image`, `mimes:jpg,jpeg,png`, dan `max:2048` melindungi server dari unggahan skrip berbahaya lewat kolom bukti nota.

## `app/Http/Requests/Admin/UpdatePengeluaranRequest.php` (12 baris)

**Konteks File**
Form Request ini di-inject ke `Admin\PengeluaranController::update()` untuk rute `PUT/PATCH /admin/pengeluaran/{pengeluaran}` di `routes/web.php`. Karena tidak ada kolom unik pada tabel `pengeluaran` yang butuh `->ignore($id)`, seluruh logika otorisasi, sanitasi rupiah, validasi, dan pesan kesalahan mewarisi `StorePengeluaranRequest` sepenuhnya.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Kelas pewarisan dari StorePengeluaranRequest
```php
<?php

namespace App\Http\Requests\Admin;

class UpdatePengeluaranRequest extends StorePengeluaranRequest
{
    /**
     * UpdatePengeluaranRequest mewarisi seluruh aturan validasi,
     * otorisasi, sanitasi currency, dan pesan kesalahan dari StorePengeluaranRequest.
     */
}
```
- Arti: Mendeklarasikan kelas kosong `UpdatePengeluaranRequest` di namespace yang sama dengan induknya (`StorePengeluaranRequest`) sehingga tidak perlu statement `use` tambahan.
- Fungsi: Mewarisi langsung trait `SanitizesCurrency` serta method `authorize()`, `prepareForValidation()`, `rules()`, dan `messages()` dari `StorePengeluaranRequest`.
- Kegunaan: Memisahkan tipe Form Request antara aksi `store` dan `update` pada `PengeluaranController` tanpa menyalin-tempel 60 baris kode yang identik.
- Manfaat & Dampak: Mengikuti prinsip DRY sekaligus menyiapkan titik ekstensi bersih; kalau suatu saat aturan edit pengeluaran berbeda dari tambah baru (misalnya menambah alasan revisi atau larangan ubah tanggal lintas bulan), perubahan tinggal ditambahkan di kelas ini tanpa menyentuh `StorePengeluaranRequest`.

**Catatan Baris Kritis**
- File ini murni kelas pewarisan datar tanpa logika atau jalur keamanan tambahan; seluruh kontrol otorisasi admin, sanitasi nominal, dan keamanan unggahan file diwarisi dari `StorePengeluaranRequest.php`.

## `app/Http/Requests/Auth/LoginRequest.php` (115 baris)

**Konteks File**
Form Request autentikasi ini berasal dari pola Laravel Breeze yang sudah dikeraskan dengan sanitasi email anti-`TypeError` dan konfigurasi rate limiter yang rapi, serta diuji oleh `tests/Unit/Requests/LoginRequestTest.php`. Saat ini alur login produksi di `AdminLoginController` dan `PenyewaLoginController` memvalidasi input inline memakai `Illuminate\Http\Request` (karena admin mengunci `role = 'admin'` sedangkan penyewa mendukung login via email atau nomor HP), sehingga `LoginRequest` berfungsi sebagai komponen autentikasi standar yang siap pakai dan teruji unit test bila suatu saat alur login disatukan kembali.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Namespace Auth, impor dependensi, dan konfigurasi batas percobaan
```php
<?php

namespace App\Http\Requests\Auth;

use Illuminate\Auth\Events\Lockout;
use Illuminate\Contracts\Validation\ValidationRule;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Str;
use Illuminate\Validation\ValidationException;

class LoginRequest extends FormRequest
{
    /**
     * The maximum number of login attempts allowed before lockout.
     */
    protected int $maxAttempts = 5;

    /**
     * The decay time in seconds for login rate limiting (1 minute).
     */
    protected int $decaySeconds = 60;
```
- Arti: Mengimpor event `Lockout`, facade `Auth` dan `RateLimiter`, helper `Str`, serta `ValidationException`, lalu menetapkan dua properti kebijakan throttling: maksimal `5` kali gagal login (`$maxAttempts`) dengan masa jeda `60` detik (`$decaySeconds`).
- Fungsi: Menjadikan batas anti brute-force sebagai properti kelas `protected` yang mudah dibaca, diuji, atau ditimpa pada subclass daripada angka ajaib (magic numbers) yang tersebar di dalam method.
- Kegunaan: Mengatur ambang pemblokiran sementara untuk serangan tebak password pada alur autentikasi berbasis email.
- Manfaat & Dampak: Menyimpan angka 5 dan 60 di properti terpisah menghindari inkonsistensi ketika batas percobaan ingin disesuaikan di masa depan.

#### Baris 25-44: Otorisasi publik dan aturan validasi kredensial
```php
    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return true;
    }

    /**
     * Get the validation rules that apply to the request.
     *
     * @return array<string, ValidationRule|array<mixed>|string>
     */
    public function rules(): array
    {
        return [
            'email' => ['required', 'string', 'email'],
            'password' => ['required', 'string'],
        ];
    }
```
- Arti: Membuka akses untuk semua pengunjung (`authorize()` mengembalikan `true`), lalu mewajibkan `email` bertipe string dengan format email valid dan `password` bertipe string yang tidak kosong.
- Fungsi: Menyaring request login kosong atau payload bertipe non-string (seperti array `email[]=foo`) sebelum menyentuh `Auth::attempt()`.
- Kegunaan: Validasi awal formulir login standar berbasis email dan kata sandi.
- Manfaat & Dampak: Menyertakan aturan `'string'` pada `email` dan `password` mencegah peringatan atau perilaku tak terduga saat array dikirim ke query database autentikasi.

#### Baris 46-60: Sanitasi email aman terhadap non-string di prepareForValidation()
```php
    /**
     * Prepare the data for validation.
     * Sanitizes email safely to prevent TypeError on non-string input
     * and rate limiter bypass via formatting variations.
     */
    protected function prepareForValidation(): void
    {
        $email = $this->input('email');

        if (is_string($email)) {
            $this->merge([
                'email' => Str::lower(trim($email)),
            ]);
        }
    }
```
- Arti: Mengambil nilai `email` mentah, mengecek `is_string($email)` dulu, baru memangkas spasi pinggir dan mengubah ke huruf kecil lewat `Str::lower(trim($email))` lalu menggabungkannya kembali ke request.
- Fungsi: Menutup dua celah sekaligus: mencegah crash `TypeError` jika bot mengirim `email` berupa array/null, dan menyamakan variasi huruf besar/spasi (seperti `"Admin@Kos.com "` vs `"admin@kos.com"`) agar tidak bisa dipakai mengakali pencocokan email atau rate limiter.
- Kegunaan: Menjaga konsistensi input autentikasi sebelum masuk ke aturan `rules()` maupun penghitungan `throttleKey()`.
- Manfaat & Dampak: Kalau `trim($email)` dipanggil langsung tanpa `if (is_string($email))`, payload JSON `{"email": ["a@b.com"]}` bakal langsung melempar HTTP 500 `TypeError` bukannya error validasi 422 yang bersih.

#### Baris 62-80: Method authenticate() dengan pencatatan gagal dan pembersihan hit
```php
    /**
     * Attempt to authenticate the request's credentials.
     *
     * @throws ValidationException
     */
    public function authenticate(): void
    {
        $this->ensureIsNotRateLimited();

        if (! Auth::attempt($this->only('email', 'password'), $this->boolean('remember'))) {
            RateLimiter::hit($this->throttleKey(), $this->decaySeconds);

            throw ValidationException::withMessages([
                'email' => trans('auth.failed'),
            ]);
        }

        RateLimiter::clear($this->throttleKey());
    }
```
- Arti: Pertama mengecek apakah kunci throttle sudah melewati batas (`ensureIsNotRateLimited()`). Jika belum, mencoba login lewat `Auth::attempt()` memakai `email`, `password`, dan checkbox `remember`. Bila gagal, tambahkan 1 hit ke `RateLimiter` dengan durasi simpan `$this->decaySeconds` (60 detik) lalu lempar `ValidationException` dengan pesan `auth.failed`. Bila berhasil, bersihkan hitungan gagal lewat `RateLimiter::clear(...)`.
- Fungsi: Menjalankan proses autentikasi sekaligus penalti bertahap terhadap percobaan gagal berulang dari pasangan email + IP yang sama.
- Kegunaan: Mencegah serangan brute-force kata sandi tanpa memberi tahu penyerang apakah email-nya terdaftar atau password-nya yang salah (pesan generik `trans('auth.failed')`).
- Manfaat & Dampak: Memanggil `RateLimiter::clear()` saat login sukses membuat pengguna asli yang sempat salah ketik 2-3 kali tidak langsung terkunci di sesi berikutnya.

#### Baris 82-103: Proteksi ensureIsNotRateLimited() dan pengiriman event Lockout
```php
    /**
     * Ensure the login request is not rate limited.
     *
     * @throws ValidationException
     */
    public function ensureIsNotRateLimited(): void
    {
        if (! RateLimiter::tooManyAttempts($this->throttleKey(), $this->maxAttempts)) {
            return;
        }

        event(new Lockout($this));

        $seconds = RateLimiter::availableIn($this->throttleKey());

        throw ValidationException::withMessages([
            'email' => trans('auth.throttle', [
                'seconds' => $seconds,
                'minutes' => ceil($seconds / 60),
            ]),
        ]);
    }
```
- Arti: Memeriksa apakah jumlah gagal untuk `$this->throttleKey()` sudah mencapai `$this->maxAttempts` (5 kali). Jika masih di bawah batas, langsung `return`. Jika sudah terlewati, kirim event `Lockout`, hitung sisa detik tunggu via `RateLimiter::availableIn()`, dan lempar `ValidationException` berisi pesan `auth.throttle`.
- Fungsi: Memblokir sementara proses pengecekan password (termasuk operasi hashing bcrypt yang mahal di CPU) begitu ambang gagal tercapai.
- Kegunaan: Meredam serangan brute-force otomatis dan memicu event `Lockout` apabila ada listener audit keamanan yang memantau percobaan masuk mencurigakan.
- Manfaat & Dampak: Karena `ensureIsNotRateLimited()` dipanggil sebelum `Auth::attempt()`, server tidak membuang resource memverifikasi hash bcrypt ketika alamat IP + email sudah dalam status lockout.

#### Baris 105-115: Pembentukan kunci unik throttleKey()
```php
    /**
     * Get the rate limiting throttle key for the request.
     */
    public function throttleKey(): string
    {
        $email = Str::lower(trim((string) $this->input('email')));
        $ip = $this->ip() ?? '127.0.0.1';

        return Str::transliterate($email.'|'.$ip);
    }
}
```
- Arti: Membangun string kunci unik dari gabungan email (yang dipaksa ke string, di-trim, dan di-lowercase) disambung tanda `|` dan alamat IP pengirim (dengan fallback `'127.0.0.1'` bila null), lalu ditransliterasikan ke karakter ASCII via `Str::transliterate()`.
- Fungsi: Menghasilkan identitas cache key yang deterministik dan aman untuk driver cache `RateLimiter` (file, database, atau Redis).
- Kegunaan: Mengikat pembatasan percobaan gagal ke kombinasi akun tujuan dan IP penyerang, sehingga salah satu pengguna yang terkunci tidak ikut memblokir pengguna lain di jaringan Wi-Fi kos yang sama.
- Manfaat & Dampak: Pemakaian `Str::transliterate()` mencegah variasi karakter Unicode/homoglyph pada email dipakai untuk menghasilkan cache key berbeda dan lolos dari rate limit. Selain itu, fallback `'127.0.0.1'` membuat method ini aman dipanggil pada unit test tanpa mock objek request HTTP penuh.

**Catatan Baris Kritis**
- Baris 69-79: Urutan `ensureIsNotRateLimited()`, `Auth::attempt()`, lalu `RateLimiter::hit()` adalah inti mekanisme anti brute-force; saat ini `AdminLoginController` dan `PenyewaLoginController` belum memakai `LoginRequest` ini, sehingga jika ingin menerapkan rate limiter serupa di portal admin/penyewa, kedua controller tersebut perlu diintegrasikan atau memakai middleware `throttle` pada rute login.
- Baris 110: Casting `(string) $this->input('email')` bisa memicu PHP warning `Array to string conversion` bila `throttleKey()` dipanggil langsung di luar alur validasi dengan payload array, meski dalam alur normal `rules()` sudah mencegat non-string lebih dulu.

## `app/Http/Requests/Penyewa/StoreKeluhanRequest.php` (93 baris)

**Konteks File**
Form Request ini di-inject ke `Penyewa\KeluhanController::store()` pada rute `POST /penyewa/keluhan` di `routes/web.php`. Di `routes/web.php`, rute `keluhan` berada di luar sub-grup `ensure.tenant.active` (hanya di dalam `['auth', 'role:penyewa', 'ensure.profile.complete', 'ensure.password.changed']`), jadi `StoreKeluhanRequest` memegang peran pagar otorisasi langsung yang memastikan hanya penyewa berstatus `'aktif'` yang bisa mengirim laporan keluhan baru.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Namespace Penyewa dan daftar whitelist kategori keluhan
```php
<?php

namespace App\Http\Requests\Penyewa;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StoreKeluhanRequest extends FormRequest
{
    /**
     * Daftar kategori keluhan yang valid.
     */
    public const KATEGORI_ALLOWED = [
        'kamar',
        'fasilitas_bersama',
        'kebersihan',
        'keamanan',
        'lainnya',
    ];
```
- Arti: Mendeklarasikan konstanta publik `KATEGORI_ALLOWED` berisi lima kategori keluhan sah (`kamar`, `fasilitas_bersama`, `kebersihan`, `keamanan`, `lainnya`).
- Fungsi: Menyimpan single source of truth untuk daftar kategori keluhan yang bisa dipakai ulang di aturan validasi, controller, view dropdown, maupun test.
- Kegunaan: Mengelompokkan laporan kerusakan atau masalah penghuni kos secara terstruktur agar admin mudah memfilter keluhan di dashboard.
- Manfaat & Dampak: Visibilitas `public const` memudahkan file lain mereferensikan `StoreKeluhanRequest::KATEGORI_ALLOWED` tanpa harus mengetik ulang array lima string tersebut.

#### Baris 21-43: Otorisasi penyewa aktif dan override failedAuthorization()
```php
    /**
     * Determine if the user is authorized to make this request.
     * Memastikan user terautentikasi dan memiliki profil penyewa dengan status 'aktif'.
     */
    public function authorize(): bool
    {
        $user = $this->user();

        return $user !== null 
            && $user->penyewa !== null 
            && $user->penyewa->status === 'aktif';
    }

    /**
     * Handle a failed authorization attempt.
     */
    protected function failedAuthorization(): void
    {
        throw new \Illuminate\Http\Exceptions\HttpResponseException(
            redirect()->route('penyewa.keluhan.index')
                ->with('error', 'Akses ditolak. Hanya penyewa aktif yang dapat membuat keluhan.')
        );
    }
```
- Arti: `authorize()` memeriksa tiga syarat sekaligus: user sudah login, punya relasi `$user->penyewa`, dan status penyewa tersebut persis `'aktif'`. Bila salah satu gagal, `failedAuthorization()` menimpa perilaku standar Laravel (yang biasanya melempar halaman 403 polos) menjadi lemparan `HttpResponseException` berisi redirect ke `penyewa.keluhan.index` dengan flash session error.
- Fungsi: Mencegah calon penyewa berstatus pending/DP maupun mantan penyewa yang sudah nonaktif membuat tiket keluhan baru, sambil tetap mengembalikan mereka ke halaman daftar keluhan secara halus.
- Kegunaan: Menutup celah otorisasi karena rute `keluhan` tidak dibungkus middleware `ensure.tenant.active` di `routes/web.php`.
- Manfaat & Dampak: Pengalaman pengguna jauh lebih nyaman dibanding layar 403 mentah, tetapi jika suatu saat endpoint ini dipanggil lewat AJAX/JSON, lemparan redirect ini akan mengembalikan 302 bukan JSON 403 karena tidak memeriksa `$this->expectsJson()`.

#### Baris 45-54: Pembersihan tag HTML di prepareForValidation()
```php
    /**
     * Sanitasi data sebelum masuk ke proses validasi.
     */
    protected function prepareForValidation(): void
    {
        $this->merge([
            'judul' => $this->judul ? trim(strip_tags($this->judul)) : null,
            'deskripsi' => $this->deskripsi ? trim(strip_tags($this->deskripsi)) : null,
        ]);
    }
```
- Arti: Memotong spasi pinggir dan melucuti seluruh tag HTML/XML dari `judul` dan `deskripsi` memakai `trim(strip_tags(...))` sebelum validator menghitung panjang minimal karakter.
- Fungsi: Mencegah input HTML/script mentah tersimpan di database sekaligus mencegah pengguna mengakali batas panjang `min:5` atau `min:10` dengan memasukkan tag kosong seperti `"<b>a</b>"` atau spasi panjang.
- Kegunaan: Melindungi panel keluhan admin dan penyewa dari teks ber-markup kotor atau percobaan XSS tersimpan (stored XSS) di luar escaping Blade.
- Manfaat & Dampak: Menjalankan `strip_tags()` di `prepareForValidation()` menjamin aturan `min:5` pada `judul` dan `min:10` pada `deskripsi` benar-benar menghitung teks bersih. Hati-hati terhadap tipe non-string: jika pengirim memaksa mengirim `judul` berupa array (`judul[]=abc`), `$this->judul` bernilai truthy dan `strip_tags($this->judul)` akan melempar `TypeError` karena belum dicek `is_string(...)`.

#### Baris 56-69: Aturan validasi konten keluhan dan foto bukti
```php
    /**
     * Get the validation rules that apply to the request.
     *
     * @return array<string, \Illuminate\Contracts\Validation\ValidationRule|array<mixed>|string>
     */
    public function rules(): array
    {
        return [
            'judul' => ['required', 'string', 'min:5', 'max:150'],
            'kategori' => ['required', 'string', Rule::in(self::KATEGORI_ALLOWED)],
            'deskripsi' => ['required', 'string', 'min:10', 'max:5000'],
            'foto_bukti' => ['nullable', 'image', 'mimes:jpeg,png,jpg,webp', 'max:2048'],
        ];
    }
```
- Arti: Memvalidasi `judul` (5 sampai 150 karakter), `kategori` (harus termasuk dalam `self::KATEGORI_ALLOWED`), `deskripsi` (10 sampai 5000 karakter), dan `foto_bukti` opsional berupa gambar `jpeg`/`png`/`jpg`/`webp` maksimal 2 MB.
- Fungsi: Menjamin setiap tiket keluhan yang masuk ke admin cukup informatif (tidak cuma tulisan `"rusak"` 1 kata tanpa rincian), tidak terlalu panjang hingga membebani database, dan hanya menerima lampiran gambar yang aman.
- Kegunaan: Memproses form pengajuan keluhan penghuni di portal penyewa.
- Manfaat & Dampak: Menggunakan `Rule::in(self::KATEGORI_ALLOWED)` memastikan daftar kategori di validasi selalu sinkron dengan konstanta kelas di baris 13-19.

#### Baris 71-93: Pesan error kustom bahasa Indonesia
```php
    /**
     * Get custom error messages for validator errors.
     *
     * @return array<string, string>
     */
    public function messages(): array
    {
        return [
            'judul.required' => 'Judul keluhan wajib diisi.',
            'judul.min' => 'Judul keluhan minimal 5 karakter.',
            'judul.max' => 'Judul keluhan maksimal 150 karakter.',
            'kategori.required' => 'Kategori keluhan wajib dipilih.',
            'kategori.in' => 'Kategori keluhan tidak valid.',
            'deskripsi.required' => 'Deskripsi keluhan wajib diisi.',
            'deskripsi.min' => 'Deskripsi keluhan minimal 10 karakter.',
            'deskripsi.max' => 'Deskripsi keluhan maksimal 5000 karakter.',
            'foto_bukti.image' => 'File bukti harus berupa gambar.',
            'foto_bukti.mimes' => 'Format gambar harus berupa jpeg, png, jpg, atau webp.',
            'foto_bukti.max' => 'Ukuran gambar maksimal 2MB.',
        ];
    }
}
```
- Arti: Sebelas pesan kesalahan bahasa Indonesia yang menuliskan batas angka persis untuk setiap field (`5`, `150`, `10`, `5000` karakter, serta format dan ukuran `2MB`).
- Fungsi: Memberi tahu penghuni dengan jelas penyebab gagal kirim laporan keluhan, terutama saat foto hasil kamera HP melebihi 2 MB atau deskripsi masih terlalu singkat.
- Kegunaan: Ditampilkan di bawah masing-masing field form buat keluhan pada portal penyewa.
- Manfaat & Dampak: Setiap aturan di `rules()` (kecuali tipe `string`) sudah memiliki pasangan pesan bahasa Indonesia sendiri sehingga hampir mustahil pengguna melihat pesan error berbahasa Inggris.

**Catatan Baris Kritis**
- Baris 25-32: Karena rute `keluhan` tidak berada di dalam grup middleware `ensure.tenant.active`, method `authorize()` di sini menjadi satu-satunya penghalang di level request agar calon penghuni atau mantan penghuni tidak dapat mengirim keluhan baru.
- Baris 51-52: Pemanggilan `strip_tags($this->judul)` dan `strip_tags($this->deskripsi)` tidak memeriksa `is_string(...)` lebih dulu, sehingga request termodifikasi yang mengirim `judul` atau `deskripsi` sebagai array akan melempar `TypeError` (HTTP 500) sebelum masuk ke validator.
- Baris 67: Aturan `image`, `mimes:jpeg,png,jpg,webp`, dan `max:2048` melindungi endpoint publik bagi penyewa dari unggahan file berbahaya atau pengisian disk berlebihan.
