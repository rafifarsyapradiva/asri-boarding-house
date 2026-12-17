[Kembali ke indeks master app/](../kode-app.md)

# Bedah kode klaster 08: controllers root, publik, dan autentikasi

Dokumen ini membedah 16 controller di bawah `app/Http/Controllers/` yang menangani fondasi controller, pengarahan dashboard, pengelolaan profil, halaman publik beserta endpoint AJAX katalog kamar, serta seluruh alur autentikasi untuk tiga pintu masuk (admin, penyewa aktif, dan calon penyewa reservasi). Pembahasan disusun urut dari kelas dasar di root, lalu controller publik, dan ditutup sebelas controller autentikasi di folder `Auth/`.

---

## `app/Http/Controllers/Controller.php` (10 baris)

**Konteks File**
File ini adalah kelas induk abstrak untuk hampir semua HTTP controller di proyek `asri-boarding-house`. Seluruh controller di folder root, `Public/`, `Auth/`, `Admin/`, `Penyewa/`, dan `Api/` mewarisi kelas ini supaya punya fondasi otorisasi yang seragam dari Laravel.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Deklarasi kelas induk controller dan trait otorisasi
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Foundation\Auth\Access\AuthorizesRequests;

abstract class Controller
{
    use AuthorizesRequests;
}
```
- Arti: Baris 1 sampai 5 membuka file PHP, menetapkan namespace `App\Http\Controllers`, lalu mengimpor trait `AuthorizesRequests` milik framework Laravel. Baris 7 sampai 10 mendefinisikan kelas abstrak `Controller` yang langsung memasang trait tersebut di dalam tubuh kelas.
- Fungsi: Karena memakai kata kunci `abstract`, PHP melarang pembuatan objek `new Controller()` secara langsung dan mewajibkan kelas lain menurunkannya lewat `extends Controller`. Begitu sebuah controller turunan mewarisi kelas ini, method helper seperti `$this->authorize()`, `$this->authorizeForUser()`, dan `$this->authorizeResource()` otomatis tersedia di dalam controller anak.
- Kegunaan: Memberi kemampuan pengecekan policy atau gate secara ringkas di controller aplikasi tanpa perlu menulis `use AuthorizesRequests;` berulang kali di puluhan file controller.
- Manfaat & Dampak: Menyimpan trait di satu kelas induk menjaga kode controller tetap rapi. Kalau `use AuthorizesRequests;` dihapus dari sini, setiap pemanggilan `$this->authorize(...)` di controller turunan (misalnya saat mengecek hak akses data reservasi atau tagihan) akan langsung gagal dengan `BadMethodCallException`.

**Catatan Baris Kritis**
- File ini murni kelas dasar minimalis dari template Laravel 12 tanpa logika bisnis atau percabangan keamanan langsung, meski penghapusan trait `AuthorizesRequests` pada baris 9 akan mematahkan pemanggilan policy di controller turunan.

---

## `app/Http/Controllers/DashboardRedirectController.php` (24 baris)

**Konteks File**
Controller tunggal ini dipasang pada rute `GET /dashboard` (nama rute `dashboard`) di `routes/web.php` dengan middleware `auth` dan `ensure.profile.complete`. Tugasnya jadi persimpangan lalu lintas ketika sistem atau user mengakses `/dashboard` secara generik, lalu melempar user ke dashboard yang sesuai dengan perannya lewat helper milik model `App\Models\User`.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Namespace dan impor tipe HTTP
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
```
- Arti: Mendeklarasikan namespace root controller dan mengimpor dua kelas standar Laravel: `RedirectResponse` untuk return type pengalihan halaman, serta `Request` untuk mengakses data permintaan HTTP masuk.
- Fungsi: Memberi tahu PHP tipe kelas yang dipakai pada signature method `redirect()` supaya type-hinting dan dependency injection dari service container Laravel berjalan tepat.
- Kegunaan: Memastikan controller hanya mengembalikan respons redirect HTTP dan bisa membaca informasi user yang sedang login langsung dari objek request.
- Manfaat & Dampak: Return type `RedirectResponse` mencegah developer tidak sengaja mengembalikan view atau string dari method yang memang dirancang khusus untuk pengalihan rute.

#### Baris 8-24: Pengalihan dashboard berdasarkan peran dan status penyewa
```php
class DashboardRedirectController extends Controller
{
    /**
     * Redirect the user based on their role and active tenant status.
     */
    public function redirect(Request $request): RedirectResponse
    {
        $user = $request->user();
        
        if (!$user) {
            return redirect()->route('login');
        }

        // CLEAN ARCHITECTURE: Menggunakan method enkapsulasi dari Model User
        return redirect()->route($user->getDashboardRouteName());
    }
}
```
- Arti: Method `redirect()` mengambil objek user yang terautentikasi lewat `$request->user()`, mengecek apakah nilainya kosong, lalu mengalihkan browser ke nama rute hasil pemanggilan `$user->getDashboardRouteName()`.
- Fungsi: Laravel menyuntikkan instance `Request` saat rute `/dashboard` diakses. Jika somehow `$user` bernilai `null`, respons 302 diarahkan ke rute `login` (yang di `routes/web.php` di-redirect lagi ke `/reservasi/login`). Kalau user ada, model `User::getDashboardRouteName()` mengevaluasi apakah user ini admin (`admin.dashboard`), penyewa aktif (`penyewa.dashboard`), calon penyewa (`penyewa.reservasi.dashboard`), atau fallback ke `landing.index`.
- Kegunaan: Menjadi tujuan aman bagi tautan atau alur bawaan Laravel (seperti `EmailVerificationPromptController` dan `EmailVerificationNotificationController`) yang masih mengarah ke rute generik `dashboard`, sementara aplikasi `asri-boarding-house` memisahkan dashboard admin, penyewa aktif, dan penyewa pending.
- Manfaat & Dampak: Memindahkan logika pemilihan rute ke `User::getDashboardRouteName()` membuat controller tetap tipis dan mencegah duplikasi `if ($user->role === ...)` di banyak tempat. Kalau baris 22 diubah jadi hardcode ke `penyewa.dashboard`, akun admin yang mengakses `/dashboard` bakal kena blokir middleware role dan penyewa pending akan ditolak oleh middleware `ensure.tenant.active`.

**Catatan Baris Kritis**
- Baris 17-19: Guard `if (!$user)` tetap dipakai sebagai pengaman lapis kedua jika suatu saat middleware `auth` tidak sengaja terlepas dari definisi rute `/dashboard`, supaya pemanggilan `$user->getDashboardRouteName()` di baris 22 tidak melempar error `Attempt to read property / call method on null`.

---

## `app/Http/Controllers/ProfileCompletionController.php` (79 baris)

**Konteks File**
Controller ini menangani alur wajib melengkapi profil di rute `GET /profil/complete` (`profil.complete`) dan `POST /profil/complete` (`profil.complete.store`) dalam grup middleware `auth`. Biasanya user mendarat di sini setelah daftar lewat Google OAuth (yang memberi nomor HP sementara `temp_*`) atau saat dicegat middleware `ensure.profile.complete` karena data `no_hp`, `nik`, `nama_wali`, atau `no_wali` belum terisi.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Namespace dan impor dependensi
```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\ProfileCompletionRequest;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Illuminate\View\View;
```
- Arti: Mengimpor FormRequest khusus `ProfileCompletionRequest` untuk validasi, facade `DB` untuk transaksi database, helper string `Str`, serta return type `RedirectResponse` dan `View`.
- Fungsi: Menyiapkan seluruh kelas yang dibutuhkan selama menampilkan form dan menyimpan kelengkapan profil dalam satu transaksi yang aman.
- Kegunaan: Memisahkan aturan validasi input (seperti regex nomor WhatsApp Indonesia dan 16 digit NIK) ke dalam `ProfileCompletionRequest`, sementara controller fokus pada alur simpan dan redirect.
- Manfaat & Dampak: Dengan union return type `View|RedirectResponse` yang disiapkan lewat impor ini, IDE maupun PHP runtime langsung tahu method `showForm()` bisa menampilkan halaman atau melempar redirect.

#### Baris 11-26: Menampilkan halaman lengkapi profil atau melewati jika sudah lengkap
```php
class ProfileCompletionController extends Controller
{
    /**
     * Show the profile completion form.
     */
    public function showForm(): View|RedirectResponse
    {
        $user = auth()->user();

        // CLEAN CODE: Menggunakan method model isProfileComplete() dan getDashboardRouteName()
        if ($user && $user->isProfileComplete()) {
            return redirect()->route($user->getDashboardRouteName());
        }

        return view('auth.complete-profile');
    }
```
- Arti: Method `showForm()` mengambil user yang sedang login lewat helper `auth()->user()`. Jika profilnya ternyata sudah lengkap menurut `$user->isProfileComplete()`, browser langsung dialihkan ke dashboard sesuai perannya; jika belum, tampilkan view Blade `auth.complete-profile`.
- Fungsi: Method `isProfileComplete()` di model `User` mengecek lima syarat sekaligus: `no_hp` tidak kosong, tidak diawali `temp_`, serta `nik`, `nama_wali`, dan `no_wali` semuanya terisi. Jika lolos semua, controller mengembalikan 302 redirect tanpa merender form.
- Kegunaan: Mencegah user yang profilnya sudah beres membuka kembali form onboarding `/profil/complete` secara manual lewat URL browser.
- Manfaat & Dampak: Menghindarkan user dari kebingungan melihat form wajib isi ulang saat menekan tombol Back browser. Kalau pengecekan baris 21 dihapus, user lama yang mengetik `/profil/complete` masih bisa menimpa data profilnya lewat jalur onboarding.

#### Baris 28-35: Signature penyimpanan dan pengambilan input tervalidasi
```php
    /**
     * Store the completed profile information.
     */
    public function store(ProfileCompletionRequest $request): RedirectResponse
    {
        $user = $request->user();
        $validated = $request->validated();
```
- Arti: Menerima permintaan `POST` melalui `ProfileCompletionRequest`, lalu mengambil objek user aktif dan array data yang sudah lolos validasi.
- Fungsi: Sebelum kode di dalam `store()` dijalankan, Laravel otomatis menjalankan `authorize()`, `prepareForValidation()` (yang mengisi fallback dari relasi `$user->penyewa` bila ada), dan `rules()` milik `ProfileCompletionRequest` (mengecek format `no_hp`, `nik` 16 digit unik di tabel `penyewa`, `nama_wali` maksimal 100 karakter, dan format `no_wali`).
- Kegunaan: Memastikan hanya data identitas dan kontak darurat yang valid dan unik yang masuk ke proses penyimpanan database.
- Manfaat & Dampak: Menggunakan `$request->validated()` alih-alih `$request->all()` menutup celah mass-assignment dari field tak terduga seperti `role` atau `is_active` yang coba disisipkan lewat form.

#### Baris 36-53: Transaksi database untuk sinkronisasi tabel users dan penyewa
```php
        // CLEAN LOGIC: Transaksi database untuk integritas pembaruan multi-tabel
        DB::transaction(function () use ($user, $validated) {
            $user->update([
                'no_hp'     => $validated['no_hp'],
                'nik'       => $validated['nik'],
                'nama_wali' => $validated['nama_wali'],
                'no_wali'   => $validated['no_wali'],
            ]);

            // Sinkronisasikan data penting ke model Penyewa jika relasi sudah ada
            if ($user->penyewa) {
                $user->penyewa->update([
                    'nik'       => $validated['nik'],
                    'nama_wali' => $validated['nama_wali'],
                    'no_wali'   => $validated['no_wali'],
                ]);
            }
        });
```
- Arti: Membungkus dua operasi `UPDATE` (ke tabel `users` dan secara opsional ke tabel `penyewa`) di dalam satu `DB::transaction`.
- Fungsi: MySQL menjalankan `BEGIN`, lalu memperbarui kolom `no_hp`, `nik`, `nama_wali`, dan `no_wali` di tabel `users`. Bila user sudah punya record relasi di tabel `penyewa`, kolom `nik`, `nama_wali`, dan `no_wali` di tabel `penyewa` ikut diperbarui, lalu transaksi di-`COMMIT`. Jika salah satu query gagal (misalnya terbentur unique constraint `nik` akibat race condition), seluruh perubahan di-`ROLLBACK`.
- Kegunaan: Di `asri-boarding-house`, informasi wali dan NIK disimpan di `users` sekaligus diduplikasi di `penyewa` untuk kebutuhan data penghuni dan cetak laporan. Transaksi ini menjaga kedua tabel tetap sinkron sejak tahap melengkapi profil.
- Manfaat & Dampak: Tanpa `DB::transaction`, kegagalan saat update tabel `penyewa` bisa meninggalkan tabel `users` sudah berubah sementara data di `penyewa` masih kosong atau usang. Data penghuni jadi tidak konsisten di halaman admin.

#### Baris 55-73: Penanganan URL tujuan sebelumnya dan penyambungan parameter reservasi
```php
        // CLEAN ARCHITECTURE: Mengelola URL asal (intended)
        $intended = session()->pull('url.intended');
        if ($intended) {
            $isAdminRoute = Str::contains($intended, '/admin');
            $isActiveTenantRoute = Str::contains($intended, '/penyewa') && !Str::contains($intended, '/penyewa/reservasi');
            
            if (!$isAdminRoute && !$isActiveTenantRoute) {
                if (session()->has('reservasi_tipe_sewa') && session()->has('reservasi_durasi')) {
                    $queryParams = http_build_query([
                        'tipe_sewa' => session()->pull('reservasi_tipe_sewa'),
                        'durasi'    => session()->pull('reservasi_durasi'),
                    ]);
                    $intended .= (str_contains($intended, '?') ? '&' : '?') . $queryParams;
                }

                return redirect()->to($intended)
                    ->with('success', 'Profil Anda telah berhasil dilengkapi!');
            }
        }
```
- Arti: Mengambil sekaligus menghapus nilai `url.intended` dari sesi. Jika nilainya bukan rute khusus admin (`/admin`) dan bukan rute khusus penyewa aktif (`/penyewa` selain `/penyewa/reservasi`), sistem mengecek apakah ada pilihan `reservasi_tipe_sewa` dan `reservasi_durasi` di sesi, menempelkannya sebagai query string ke `$intended`, lalu mengarahkan user ke URL tersebut dengan flash message sukses.
- Fungsi: `session()->pull()` membaca nilai lalu langsung menghapus key dari sesi agar tidak terbawa ke redirect berikutnya. Pengecekan `str_contains($intended, '?')` memilih pemisah `&` jika URL tujuan sudah punya query string, atau `?` jika belum, lalu `http_build_query()` melakukan URL-encoding pada parameter `tipe_sewa` dan `durasi`.
- Kegunaan: Calon penyewa yang datang dari halaman detail kamar (`/kamar/{id}`), memilih tipe sewa dan durasi, lalu login lewat Google dan dipaksa melengkapi profil dulu, akan langsung balik ke halaman kamar yang sama lengkap dengan pilihan tipe sewa dan durasinya tanpa perlu memilih ulang.
- Manfaat & Dampak: Filter `!$isAdminRoute && !$isActiveTenantRoute` mencegah user yang baru saja melengkapi profil dialihkan ke halaman yang tidak berhak ia akses (misalnya sisa sesi admin di browser yang sama atau dashboard penyewa aktif padahal ia masih berstatus calon penyewa). Jika blok ini dihapus, calon penyewa harus mencari ulang kamarnya setelah melengkapi profil, dan itu bisa menurunkan tingkat penyelesaian booking.

#### Baris 75-79: Pengalihan fallback ke dashboard sesuai peran
```php
        // CLEAN ARCHITECTURE: Arahkan langsung ke dashboard menggunakan model helper
        return redirect()->route($user->getDashboardRouteName())
            ->with('success', 'Profil Anda telah berhasil dilengkapi!');
    }
}
```
- Arti: Jika tidak ada `url.intended` yang lolos syarat di atas, arahkan user ke rute dashboard bawaannya lewat `$user->getDashboardRouteName()` disertai pesan sukses di flash session.
- Fungsi: Mengembalikan HTTP 302 redirect ke `admin.dashboard`, `penyewa.dashboard`, `penyewa.reservasi.dashboard`, atau `landing.index` tergantung hasil evaluasi model `User`.
- Kegunaan: Memberi titik mendarat yang pasti bagi user yang membuka form lengkapi profil secara langsung tanpa riwayat halaman kamar sebelumnya.
- Manfaat & Dampak: Menutup alur method `store()` sehingga setiap jalur eksekusi pasti mengembalikan `RedirectResponse` yang sah.

**Catatan Baris Kritis**
- Baris 37-53: Pembaruan dua tabel (`users` dan `penyewa`) wajib berada dalam `DB::transaction` agar gagal di tengah jalan tidak memicu ketidaksinkronan data NIK dan kontak wali.
- Baris 56-70: Pemakaian `redirect()->to($intended)` bergantung pada keabsahan sumber `url.intended` di sesi (yang sebelumnya divalidasi host/port-nya di `HandlesReservationSession` atau middleware Laravel). Bila ada bagian lain aplikasi yang menulis input mentah user ke `url.intended`, baris 70 berpotensi jadi jalur open redirect.

---

## `app/Http/Controllers/ProfileController.php` (95 baris)

**Konteks File**
Controller ini melayani pengelolaan profil akun untuk pengguna yang sudah login dan profilnya sudah lengkap (`middleware('auth')` + `ensure.profile.complete`). Menariknya, di `routes/web.php`, controller yang sama dipakai oleh dua set rute sekaligus: rute umum `/profile` (`profile.edit`, `profile.update`, `profile.destroy`) dan alias khusus penyewa `/penyewa/profile` (`penyewa.profile.edit`, `penyewa.profile.update`, `penyewa.profile.destroy`).

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace dan impor kelas
```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\ProfileUpdateRequest;
use App\Models\User;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;
use Illuminate\View\View;
```
- Arti: Mengimpor FormRequest `ProfileUpdateRequest`, model `User` (dipakai untuk membaca konstanta peran `User::ROLE_PENYEWA`), facade `Auth` dan `DB`, serta kelas HTTP/View standar Laravel.
- Fungsi: Menyediakan utilitas validasi profil, otentikasi logout saat hapus akun, dan transaksi database dalam satu file controller.
- Kegunaan: Mendukung tiga aksi CRUD profil akun (tampil form, ubah data, hapus akun mandiri) yang berbagi satu controller untuk penyewa dan non-penyewa.
- Manfaat & Dampak: Memakai konstanta `User::ROLE_PENYEWA` yang diimpor dari model menghindari penulisan string mentah `'penyewa'` yang rawan salah ketik.

#### Baris 13-33: Menampilkan form profil yang menyesuaikan peran user
```php
class ProfileController extends Controller
{
    /**
     * Display the user's profile form.
     */
    public function edit(Request $request): View
    {
        $user = $request->user();
        $isPenyewa = $user->role === User::ROLE_PENYEWA;
        
        $viewName = $isPenyewa ? 'penyewa.kelola-akun' : 'profile.edit';
        $updateRoute = route($isPenyewa ? 'penyewa.profile.update' : 'profile.update');
        $deleteRoute = route($isPenyewa ? 'penyewa.profile.destroy' : 'profile.destroy');

        return view($viewName, [
            'user'        => $user,
            'isDeletable' => $user->isDeletable(), // CLEAN ARCHITECTURE: Menggunakan method model
            'updateRoute' => $updateRoute,
            'deleteRoute' => $deleteRoute,
        ]);
    }
```
- Arti: Method `edit()` mengecek apakah user saat ini punya peran `penyewa`. Jika ya, controller memilih view `penyewa.kelola-akun` dan URL aksi `penyewa.profile.*`; jika bukan penyewa, controller memakai view bawaan Breeze `profile.edit` dan rute `profile.*`. Status boleh tidaknya akun dihapus (`$user->isDeletable()`) ikut dikirim ke view.
- Fungsi: `route(...)` membangun URL lengkap untuk atribut `action` pada form edit profil dan form hapus akun. Sementara `$user->isDeletable()` menjalankan dua query `exists()` ringan ke relasi `penyewa()` dan `reservasi()` untuk mengecek apakah user punya riwayat sewa atau reservasi.
- Kegunaan: Memberikan tampilan layout portal penyewa (`penyewa.kelola-akun`) yang konsisten bagi penghuni atau calon penyewa, sekaligus tetap menjaga kompatibilitas tampilan profil standar di rute `/profile`.
- Manfaat & Dampak: Menyuntikkan `$updateRoute` dan `$deleteRoute` dari controller membuat view tidak perlu menebak-nebak rute tujuannya. Mengirim `$isDeletable` ke view juga memungkinkan antarmuka menonaktifkan atau menyembunyikan tombol hapus akun sejak awal bagi user yang sudah punya riwayat transaksi.

#### Baris 35-59: Menyimpan perubahan profil dan sinkronisasi opsional ke tabel penyewa
```php
    /**
     * Update the user's profile information.
     */
    public function update(ProfileUpdateRequest $request): RedirectResponse
    {
        $user = $request->user();
        $validated = $request->validated();

        // CLEAN LOGIC: Menjaga konsistensi data antara User dan Penyewa jika data wali/nik diubah
        DB::transaction(function () use ($user, $validated) {
            $user->fill($validated);
            $user->save();

            if ($user->penyewa) {
                $penyewaData = array_filter([
                    'nik'       => $validated['nik'] ?? null,
                    'nama_wali' => $validated['nama_wali'] ?? null,
                    'no_wali'   => $validated['no_wali'] ?? null,
                ], fn($val) => !is_null($val));

                if (!empty($penyewaData)) {
                    $user->penyewa->update($penyewaData);
                }
            }
        });
```
- Arti: Memvalidasi input lewat `ProfileUpdateRequest`, mengisi atribut model `$user` dengan `$user->fill($validated)`, menyimpannya, lalu mengecek apakah ada perubahan `nik`, `nama_wali`, atau `no_wali` yang perlu disinkronkan ke tabel `penyewa` di dalam satu `DB::transaction`.
- Fungsi: `array_filter(..., fn($val) => !is_null($val))` menyaring hanya field yang nilainya bukan `null` supaya kolom yang tidak dikirim dari form tidak menimpa data lama di tabel `penyewa` dengan nilai kosong. Kalau array `$penyewaData` tidak kosong, barulah `$user->penyewa->update(...)` dijalankan.
- Kegunaan: Menjaga agar perubahan nama, email, dan nomor WhatsApp di halaman kelola akun tersimpan bersih, dan menyediakan jalur sinkronisasi siap pakai kalau kelak field NIK dan wali dibuka untuk diedit dari form profil.
- Manfaat & Dampak: Ada catatan teknis menarik saat dicocokkan dengan `ProfileUpdateRequest.php` saat ini: `ProfileUpdateRequest::rules()` baru memvalidasi `nama`, `name`, `email`, dan `no_hp` (belum memasukkan `nik`, `nama_wali`, dan `no_wali`). Artinya, untuk kondisi kode saat ini, `$penyewaData` akan selalu kosong sehingga blok `if (!empty($penyewaData))` belum pernah tereksekusi sampai aturan validasi tiga field tersebut ditambahkan di `ProfileUpdateRequest`.

#### Baris 61-66: Redirect kembali ke halaman edit profil sesuai grup rute
```php
        $redirectRoute = $request->route()->named('penyewa.*') 
            ? 'penyewa.profile.edit' 
            : 'profile.edit';

        return redirect()->route($redirectRoute)->with('status', 'profile-updated');
    }
```
- Arti: Mengecek apakah nama rute yang sedang dieksekusi diawali `penyewa.` menggunakan `$request->route()->named('penyewa.*')`, lalu mengarahkan balik ke halaman edit profil yang sesuai sambil membawa flash status `profile-updated`.
- Fungsi: Mengembalikan HTTP 302 redirect beserta key sesi `status` bernilai `'profile-updated'`, yang biasa dibaca Blade untuk memunculkan notifikasi bahwa profil sudah disimpan.
- Kegunaan: Menjaga konsistensi URL di address bar: jika penyewa submit dari `/penyewa/profile`, ia tetap balik ke `/penyewa/profile`, bukannya terlempar ke `/profile`.
- Manfaat & Dampak: Mempertahankan konteks navigasi menu aktif (sidebar/navbar) yang sering mengandalkan pencocokan nama rute `penyewa.*`.

#### Baris 68-85: Validasi password dan penolakan hapus akun jika masih punya riwayat
```php
    /**
     * Delete the user's account.
     */
    public function destroy(Request $request): RedirectResponse
    {
        $request->validateWithBag('userDeletion', [
            'password' => ['required', 'current_password'],
        ]);

        $user = $request->user();

        // CLEAN ARCHITECTURE: Pengecekan status hapus akun menggunakan method model User
        if (!$user->isDeletable()) {
            return back()->withErrors([
                'password' => 'Akun Anda tidak dapat dihapus secara mandiri karena memiliki riwayat sewa atau reservasi di Asri Boarding House.'
            ], 'userDeletion');
        }
```
- Arti: Memvalidasi bahwa user memasukkan kata sandi akunnya saat ini (disimpan ke error bag bernama `userDeletion`), lalu mengecek ulang di sisi server apakah akun benar-benar boleh dihapus lewat `$user->isDeletable()`.
- Fungsi: Rule `current_password` memverifikasi password input terhadap hash password user aktif di guard `web`. Jika validasi lolos tetapi `$user->isDeletable()` bernilai `false` (karena ada data di tabel `penyewa` atau `reservasi`), controller membatalkan penghapusan dan mengembalikan pesan error ke error bag `userDeletion` agar modal konfirmasi hapus akun di frontend langsung terbuka kembali menampilkan alasan penolakannya.
- Kegunaan: Melindungi integritas catatan keuangan dan riwayat hunian kos di `asri-boarding-house` agar penyewa yang pernah atau sedang menyewa tidak bisa menghapus akunnya seenaknya.
- Manfaat & Dampak: Pengecekan `$user->isDeletable()` di sini adalah batas keamanan server-side. Tanpa baris 80-84, user yang paham DevTools cukup mengirim request `DELETE /penyewa/profile` langsung meski tombol hapus di UI sudah disembunyikan, dan data akuntansi kos bisa kehilangan relasi akun penghuninya.

#### Baris 86-95: Logout, anonimisasi data sensitif, pembersihan sesi, dan redirect beranda
```php
        Auth::logout();

        $user->anonymizeAndDelete();

        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return redirect()->to('/');
    }
}
```
- Arti: Mengeluarkan user dari sesi login, menjalankan anonimisasi plus soft delete melalui `$user->anonymizeAndDelete()`, menghancurkan sesi lama, membuat ulang token CSRF, lalu mengalihkan browser ke beranda `/`.
- Fungsi: Di dalam `User::anonymizeAndDelete()`, Laravel membuka transaksi database untuk menambahkan akhiran `_deleted_<timestamp>` pada kolom `email`, `no_hp`, dan `nik`, lalu memanggil `$this->delete()` (soft delete karena model `User` memakai trait `SoftDeletes`). Setelah itu sesi di server dihapus dan token CSRF diperbarui.
- Kegunaan: Memberi hak hapus akun mandiri bagi akun baru yang belum punya riwayat transaksi, sekaligus membebaskan alamat email, nomor HP, dan NIK asli agar tetap bisa dipakai mendaftar ulang di kemudian hari tanpa kena bentrok unique index database.
- Manfaat & Dampak: Urutan `Auth::logout()` sebelum `anonymizeAndDelete()` dan dilanjutkan `invalidate()` + `regenerateToken()` mencegah sesi usang dipakai lagi setelah akun dihapus. Jika anonimisasi dilewati dan hanya memakai `$user->delete()` biasa, user yang suatu hari ingin daftar lagi memakai email atau nomor HP yang sama akan selalu gagal validasi `unique:users` karena baris soft-deleted masih menyimpan nilai aslinya.

**Catatan Baris Kritis**
- Baris 48-58: Blok sinkronisasi `nik`, `nama_wali`, dan `no_wali` ke tabel `penyewa` saat ini tidak pernah menerima nilai karena `ProfileUpdateRequest::rules()` belum menyertakan ketiga field tersebut; bila suatu saat form kelola akun mengizinkan edit data wali/NIK, `ProfileUpdateRequest` wajib diperbarui agar tidak diam-diam diabaikan.
- Baris 73-84: Validasi `current_password` dan guard server-side `!$user->isDeletable()` wajib dipertahankan bersamaan untuk mencegah penghapusan akun yang terikat riwayat reservasi atau kontrak sewa aktif.
- Baris 86-91: Penanganan hapus akun disertai anonimisasi kolom unik (`email`, `no_hp`, `nik`) dan invalidasi sesi untuk mencegah error bentrok unique constraint di masa depan serta mencegah session hijacking dari sesi sisa.

---

## `app/Http/Controllers/Public/LandingController.php` (326 baris)

**Konteks File**
Controller ini adalah pintu depan aplikasi `asri-boarding-house` yang melayani seluruh rute publik di grup `Route::controller(LandingController::class)` pada `routes/web.php` (mulai dari beranda `/`, katalog `/kamar`, detail `/kamar/{kamar}`, fasilitas, FAQ, galeri, testimoni, sampai tiga endpoint AJAX `POST`: simulasi harga, cek ketersediaan tanggal, dan pelacakan klik WhatsApp). Controller ini bekerja sama erat dengan `App\Services\ReservasiService` untuk perhitungan harga terpusat, `CekKetersediaanRequest` untuk validasi jadwal, serta cache Laravel untuk meringankan beban query halaman publik.

### Bedah Per Baris / Blok Kode

#### Baris 1-22: Namespace dan impor seluruh dependensi publik
```php
<?php

namespace App\Http\Controllers\Public;

use App\Http\Controllers\Controller;
use App\Http\Requests\CekKetersediaanRequest;
use App\Models\CustomerReview;
use App\Models\Faq;
use App\Models\Fasilitas;
use App\Models\Gallery;
use App\Models\Kamar;
use App\Models\Penyewa;
use App\Models\Reservasi;
use App\Models\Setting;
use App\Models\WhatsappClick;
use App\Services\ReservasiService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Cache;
use Illuminate\View\View;
```
- Arti: Mendefinisikan namespace `App\Http\Controllers\Public` dan mengimpor sembilan model Eloquent, FormRequest `CekKetersediaanRequest`, service `ReservasiService`, serta utilitas HTTP, tanggal (`Carbon`), dan `Cache`.
- Fungsi: Menyiapkan seluruh kelas yang dipakai halaman depan publik tanpa harus menulis nama kelas dengan namespace penuh di dalam method.
- Kegunaan: Menggabungkan kebutuhan tampil data katalog kos (kamar, fasilitas, galeri, ulasan, FAQ, setting kontak) dengan kebutuhan interaktif calon penyewa (simulasi harga, cek tanggal kosong, dan catat klik WA).
- Manfaat & Dampak: Semua ketergantungan controller langsung terlihat jelas di bagian atas file, sehingga mudah melacak model apa saja yang disentuh oleh halaman publik.

#### Baris 23-40: Konstanta konfigurasi internal dan constructor injection
```php
class LandingController extends Controller
{
    // Extracted Constants (Clean Code - Magic Numbers Elimination)
    private const CACHE_TTL = 3600; // 1 jam
    private const DEFAULT_WA_NUMBER = '62895330031313';
    private const LANDING_REVIEW_LIMIT = 6;
    private const LANDING_FAQ_LIMIT = 5;
    private const LANDING_GALLERY_LIMIT = 3;
    private const TESTIMONI_PAGINATION_LIMIT = 10;
    private const KAMAR_PAGINATION_LIMIT = 12;

    /**
     * Dependency Injection via Constructor (Clean Architecture)
     */
    public function __construct(
        protected ReservasiService $reservasiService
    ) {}
```
- Arti: Menyimpan angka-angka batas tampilan dan durasi cache (3600 detik alias 1 jam) serta nomor WhatsApp cadangan ke dalam konstanta privat, lalu menyuntikkan `ReservasiService` lewat constructor property promotion PHP 8.
- Fungsi: Setiap kali Laravel membuat instance `LandingController`, service container otomatis membuat atau mengambil `ReservasiService` dan menyimpannya ke properti `$this->reservasiService`. Konstanta privat memastikan angka seperti batas 12 kamar per halaman atau 6 testimoni di beranda terpusat di satu lokasi.
- Kegunaan: Menghilangkan angka mentah yang tersebar di dalam query dan memastikan perhitungan simulasi harga di halaman publik memakai engine yang sama persis dengan proses buat reservasi asli.
- Manfaat & Dampak: Kalau suatu saat pemilik kos ingin menampilkan 9 ulasan di beranda atau mengubah durasi cache jadi 15 menit, developer cukup mengedit satu baris konstanta di atas. Tanpa constructor injection ke `ReservasiService`, rumus hitung DP dan diskon bisa berbeda antara tampilan simulasi dengan tagihan asli saat checkout.

#### Baris 41-68: Halaman utama beranda dengan cache kamar dan fasilitas
```php
    /**
     * Display the landing page with facilities and available rooms.
     */
    public function index(): View
    {
        $fasilitas = $this->getCachedFasilitas();

        $kamarList = Cache::remember('kamar_aktif_landing', self::CACHE_TTL, function () {
            return Kamar::whereIn('status', ['tersedia', 'terisi'])
                ->orderBy('tipe')
                ->orderBy('nomor_kamar')
                ->with('fasilitas')
                ->get();
        });

        $waData = $this->getWhatsappMetadata();
        $reviews = CustomerReview::latest()->take(self::LANDING_REVIEW_LIMIT)->get();
        $faqs = Faq::aktif()->take(self::LANDING_FAQ_LIMIT)->get();
        $galleries = Gallery::aktif()->take(self::LANDING_GALLERY_LIMIT)->get();

        return view('landing.index', array_merge([
            'fasilitas' => $fasilitas,
            'kamarList' => $kamarList,
            'reviews'   => $reviews,
            'faqs'      => $faqs,
            'galleries' => $galleries,
        ], $waData));
    }
```
- Arti: Mengambil data fasilitas dan daftar kamar aktif (yang berstatus `tersedia` atau `terisi`, mengecualikan kamar `perbaikan`/nonaktif) dari cache berdurasi satu jam, melengkapi dengan metadata WhatsApp, 6 ulasan terbaru, 5 FAQ aktif, dan 3 galeri aktif, lalu melempar semuanya ke view `landing.index`.
- Fungsi: `Cache::remember('kamar_aktif_landing', ...)` mengecek apakah hasil query sudah tersimpan di cache driver; jika belum, closure dijalankan dengan eager loading `with('fasilitas')` agar tidak terjadi N+1 query saat Blade meloop fasilitas tiap kamar. `array_merge` menggabungkan array data halaman dengan tiga key WhatsApp (`cleanWa`, `waOwner`, `waPesan`) yang dihasilkan `$this->getWhatsappMetadata()`.
- Kegunaan: Merender halaman beranda utama `GET /` dengan waktu respons cepat meski ramai pengunjung, karena data kamar dan fasilitas yang jarang berubah tidak selalu memukul database di setiap kunjungan.
- Manfaat & Dampak: Pemakaian `with('fasilitas')` mencegah puluhan query tambahan di dalam loop kartu kamar. Perlu diingat, karena memakai key cache `'kamar_aktif_landing'` dan `'fasilitas_aktif_landing'` selama 3600 detik, controller admin yang mengubah data kamar atau fasilitas wajib melakukan `Cache::forget(...)` untuk kedua key ini agar perubahan langsung terlihat di beranda tanpa menunggu satu jam.

#### Baris 70-78: Halaman daftar fasilitas kos
```php
    /**
     * Display the facilities page.
     */
    public function fasilitas(): View
    {
        return view('landing.fasilitas', [
            'fasilitas' => $this->getCachedFasilitas(),
        ]);
    }
```
- Arti: Merender halaman `GET /fasilitas` menggunakan data fasilitas yang sama dari helper cache `getCachedFasilitas()`.
- Fungsi: Mengambil koleksi fasilitas aktif dari cache (atau dari database bila cache kosong) dan meneruskannya ke view `landing.fasilitas`.
- Kegunaan: Menampilkan rincian fasilitas umum dan kamar di `asri-boarding-house` pada halaman tersendiri.
- Manfaat & Dampak: Berbagi satu cache key dengan halaman beranda menghemat query database dan menjaga konsistensi daftar fasilitas antar halaman.

#### Baris 80-111: Katalog kamar dengan filter tipe, pencarian kata kunci, dan paginasi
```php
    /**
     * Display the room catalog page.
     */
    public function kamarList(Request $request): View
    {
        $tipeKamar = $request->input('tipe_kamar', 'all');
        $q = trim((string) $request->input('q', ''));

        $query = Kamar::whereIn('status', ['tersedia', 'terisi'])
            ->with('fasilitas');

        if ($tipeKamar !== 'all') {
            $query->where('tipe', $tipeKamar);
        }

        if ($q !== '') {
            $query->where(function ($sub) use ($q) {
                $sub->where('nomor_kamar', 'like', "%{$q}%")
                    ->orWhere('tipe', 'like', "%{$q}%")
                    ->orWhere('deskripsi', 'like', "%{$q}%");
            });
        }

        $kamarList = $query->orderBy('tipe')
            ->orderBy('nomor_kamar')
            ->paginate(self::KAMAR_PAGINATION_LIMIT)
            ->withQueryString();

        $waData = $this->getWhatsappMetadata();

        return view('landing.kamar-list', array_merge(['kamarList' => $kamarList], $waData));
    }
```
- Arti: Membaca parameter query `tipe_kamar` (default `'all'`) dan kata kunci pencarian `q`, menyusun query dinamis ke model `Kamar` yang berstatus `tersedia` atau `terisi`, lalu membagi hasilnya 12 kamar per halaman dengan membawa serta query string aktif.
- Fungsi: Closure `where(function ($sub) ...)` pada baris 96-100 membungkus tiga klausa `LIKE` (`nomor_kamar`, `tipe`, `deskripsi`) di dalam tanda kurung SQL `AND (nomor_kamar LIKE ? OR tipe LIKE ? OR deskripsi LIKE ?)`. Query builder Eloquent memakai prepared statement sehingga parameter `$q` aman dari SQL injection. Method `withQueryString()` memastikan link tombol halaman 2, 3, dan seterusnya tetap membawa parameter `tipe_kamar` dan `q`.
- Kegunaan: Menyediakan halaman katalog interaktif `GET /kamar` agar calon penyewa bisa menyaring tipe kamar atau mencari nomor/deskripsi tertentu.
- Manfaat & Dampak: Pembungkusan `orWhere` di dalam closure `where(function ($sub) ...)` sangat penting. Jika ditulis sejajar tanpa closure, `OR tipe LIKE ?` akan mengabaikan filter `whereIn('status', ['tersedia', 'terisi'])` dan `where('tipe', $tipeKamar)` di atasnya, sehingga kamar berstatus `perbaikan` bisa bocor muncul di hasil pencarian.

#### Baris 113-128: Halaman panduan booking dan testimoni berpaginasi
```php
    /**
     * Display the booking guide page.
     */
    public function caraBooking(): View
    {
        return view('landing.cara-booking');
    }

    /**
     * Display the customer reviews page.
     */
    public function testimoni(): View
    {
        $reviews = CustomerReview::latest()->paginate(self::TESTIMONI_PAGINATION_LIMIT);
        return view('landing.testimoni', compact('reviews'));
    }
```
- Arti: `caraBooking()` langsung mengembalikan view panduan statis `landing.cara-booking`, sedangkan `testimoni()` mengambil seluruh ulasan penghuni terbaru dengan paginasi 10 item per halaman lalu mengirimnya ke `landing.testimoni`.
- Fungsi: `CustomerReview::latest()` mengurutkan berdasarkan `created_at DESC`, dan `paginate(10)` otomatis membaca parameter `?page=` dari URL serta menyiapkan tautan navigasi halaman.
- Kegunaan: Memberi halaman panduan langkah pemesanan kamar (`GET /cara-booking`) dan halaman arsip lengkap ulasan penghuni (`GET /testimoni`).
- Manfaat & Dampak: Memakai paginasi pada halaman testimoni mencegah halaman ikut melambat ketika jumlah ulasan sudah mencapai ratusan baris di database.

#### Baris 130-142: Detail kamar dan penyimpanan URL tujuan untuk tamu
```php
    /**
     * Display details of a specific room.
     */
    public function showKamar(Kamar $kamar): View
    {
        $kamar->load('fasilitas');

        if (!auth()->check() && !session()->has('url.intended')) {
            session()->put('url.intended', url()->full());
        }

        return view('landing.show', compact('kamar'));
    }
```
- Arti: Menerima model `Kamar` lewat route model binding (`/kamar/{kamar}`), memuat relasi fasilitasnya, lalu bila pengunjung belum login dan belum punya `url.intended` di sesi, URL lengkap halaman kamar ini (termasuk query string bila ada) disimpan ke `url.intended`.
- Fungsi: Jika ID kamar tidak ditemukan di database, Laravel otomatis mengembalikan respons 404 sebelum masuk ke baris 135. `$kamar->load('fasilitas')` melakukan lazy eager loading satu kali. Penyimpanan `url.intended` hanya dilakukan ketika `!session()->has('url.intended')` supaya tidak menimpa URL tujuan yang sudah lebih dulu diset.
- Kegunaan: Mengingat kamar spesifik yang sedang dilihat tamu sebelum mereka mengeklik tombol "Pesan Sekarang" dan diarahkan ke halaman login atau registrasi.
- Manfaat & Dampak: Setelah login atau daftar (baik lewat form biasa maupun Google OAuth), `AuthRedirectService` atau `ProfileCompletionController` membaca `url.intended` ini agar tamu langsung kembali ke kamar yang sama, bukan terdampar di halaman beranda.

#### Baris 144-181: Endpoint AJAX simulasi perhitungan harga dan DP
```php
    /**
     * AJAX endpoint to calculate dynamic pricing for booking simulation.
     */
    public function hitungHarga(Request $request, Kamar $kamar): JsonResponse
    {
        $data = $request->validate([
            'tipe_sewa' => 'required|string|in:harian,mingguan,bulanan',
            'durasi'    => 'required|integer|min:1',
        ], [
            'tipe_sewa.required' => 'Tipe sewa wajib dipilih.',
            'tipe_sewa.in'       => 'Tipe sewa harus berupa harian, mingguan, atau bulanan.',
            'durasi.required'    => 'Durasi wajib diisi.',
            'durasi.integer'     => 'Durasi harus berupa angka.',
            'durasi.min'         => 'Durasi minimal adalah 1.',
        ]);

        $tipeSewa = $data['tipe_sewa'];
        $durasi = (int) $data['durasi'];

        $min = config("reservasi.min_durasi.{$tipeSewa}", 1);
        $max = config("reservasi.max_durasi.{$tipeSewa}", 999);

        if ($durasi < $min || $durasi > $max) {
            return response()->json([
                'success' => false,
                'message' => "Durasi sewa untuk tipe {$tipeSewa} harus antara {$min} dan {$max}."
            ], 422);
        }

        // Clean Architecture: Gunakan ReservasiService terpusat
        $rincian = $this->reservasiService->hitungHarga($kamar, $tipeSewa, $durasi);

        return response()->json([
            'success'     => true,
            'total_harga' => $rincian['total_harga'],
            'dp_minimal'  => $rincian['nominal_dp'],
        ]);
    }
```
- Arti: Memvalidasi `tipe_sewa` (`harian`, `mingguan`, `bulanan`) dan `durasi` (bilangan bulat minimal 1), mengecek rentang batas minimum dan maksimum dari `config/reservasi.php`, lalu menghitung total harga dan nominal DP minimal lewat `ReservasiService::hitungHarga()` dan mengembalikannya sebagai JSON.
- Fungsi: Jika validasi awal gagal pada request AJAX (`Accept: application/json`), Laravel merespons HTTP 422 dengan detail pesan berbahasa Indonesia. Jika lolos validasi awal tetapi durasi di luar batas `min_durasi` atau `max_durasi` sesuai tipe sewa, controller secara manual merespons JSON status 422. Jika valid, controller meneruskan ke service dan mengembalikan `total_harga` serta `dp_minimal`.
- Kegunaan: Dipanggil secara real-time oleh skrip frontend di halaman detail kamar (`POST /kamar/{kamar}/hitung-harga`) saat calon penyewa mengubah pilihan durasi atau paket sewa sebelum memutuskan booking.
- Manfaat & Dampak: Semua aturan batas durasi dan rumus harga tetap dikontrol di server, bukan dihitung manual di JavaScript browser yang mudah meleset atau dimanipulasi. Kalau validasi `$min`/`$max` di baris 166 dihapus, pengunjung bisa memasukkan durasi ribuan bulan dan membuat angka simulasi meluap atau tidak sesuai aturan sewa kos.

#### Baris 183-224: Endpoint AJAX pengecekan ketersediaan kamar pada rentang tanggal
```php
    /**
     * AJAX endpoint to check availability for all rooms on a specific date range.
     */
    public function cekKetersediaan(CekKetersediaanRequest $request): JsonResponse
    {
        $tanggalMulai = Carbon::parse($request->input('tanggal_masuk'));
        $durasi = (int) $request->input('durasi');
        $tipeSewa = $request->input('tipe_sewa', 'bulanan');

        // Clean Logic: Perbaikan hitung tanggal berdasarkan tipe sewa
        $tanggalSelesai = match ($tipeSewa) {
            'harian'   => $tanggalMulai->copy()->addDays($durasi),
            'mingguan' => $tanggalMulai->copy()->addWeeks($durasi),
            'bulanan'  => $tanggalMulai->copy()->addMonths($durasi),
            default    => $tanggalMulai->copy()->addMonths($durasi),
        };

        $mulaiStr = $tanggalMulai->toDateString();
        $selesaiStr = $tanggalSelesai->toDateString();

        // Delegasi / Query ringan ID Kamar terisi
        $unavailableKamarIds = $this->getUnavailableKamarIds($mulaiStr, $selesaiStr);

        // Hanya select ID dan status dari database (Efisiensi memori)
        $kamarList = Kamar::whereIn('status', ['tersedia', 'terisi'])->get(['id', 'status']);
        $availability = [];

        foreach ($kamarList as $kamar) {
            $isBookedOrOccupied = in_array($kamar->id, $unavailableKamarIds, true);
            $isAvailable = !$isBookedOrOccupied;

            $availability[$kamar->id] = [
                'is_available' => $isAvailable,
                'status'       => $isAvailable ? 'tersedia' : 'terisi',
            ];
        }

        return response()->json([
            'success'      => true,
            'availability' => $availability,
        ]);
    }
```
- Arti: Menerima input tanggal masuk, durasi, dan tipe sewa yang sudah divalidasi oleh `CekKetersediaanRequest` (format `Y-m-d` dan minimal hari ini), menghitung tanggal keluar menggunakan `match`, mencari daftar ID kamar yang bentrok jadwal lewat `getUnavailableKamarIds()`, lalu memetakan status `tersedia` atau `terisi` untuk setiap kamar ke dalam JSON.
- Fungsi: Pemanggilan `$tanggalMulai->copy()` sebelum `addDays`/`addWeeks`/`addMonths` menjaga objek `$tanggalMulai` asli tidak ikut berubah (karena `Carbon` bersifat mutable). Query `Kamar::whereIn(...)->get(['id', 'status'])` hanya menarik dua kolom ringan tanpa kolom teks deskripsi atau foto. Pengecekan `in_array(..., true)` memakai perbandingan ketat tipe data.
- Kegunaan: Memberi status ketersediaan dinamis di katalog kamar (`POST /cek-ketersediaan`) saat calon penyewa memilih rencana tanggal masuk tertentu, karena kamar yang hari ini `terisi` bisa saja kosong dua bulan lagi, atau sebaliknya kamar yang hari ini `tersedia` sudah di-booking orang lain untuk tanggal tersebut.
- Manfaat & Dampak: Tanpa `copy()` pada baris 194-197, `$mulaiStr` akan berubah menjadi sama dengan `$selesaiStr` sehingga pengecekan bentrok tanggal jadi salah total. Perhatikan juga bahwa `CekKetersediaanRequest` mengizinkan `tipe_sewa` bernilai `nullable`; jika client mengirim `null`, cabang `default` pada `match` menyelamatkannya agar tetap dihitung sebagai sewa bulanan.

#### Baris 226-252: Halaman informasi Tentang Kami, FAQ, dan Galeri
```php
    /**
     * Display the About Us page.
     */
    public function tentangKami(): View
    {
        return view('landing.tentang-kami');
    }

    /**
     * Display the FAQ page.
     */
    public function faq(): View
    {
        return view('landing.faq', [
            'faqs' => Faq::aktif()->get(),
        ]);
    }

    /**
     * Display the gallery page.
     */
    public function galeri(): View
    {
        return view('landing.galeri', [
            'galleries' => Gallery::aktif()->get(),
        ]);
    }
```
- Arti: Tiga method ringkas untuk menampilkan halaman profil kos (`landing.tentang-kami`), seluruh pertanyaan FAQ yang aktif (`landing.faq`), dan seluruh foto galeri yang aktif (`landing.galeri`).
- Fungsi: `Faq::aktif()` dan `Gallery::aktif()` memanggil local query scope pada masing-masing model agar item yang disembunyikan admin tidak ikut tampil ke publik.
- Kegunaan: Melayani rute informasi pendukung `/tentang-kami`, `/faq`, dan `/galeri` di menu navigasi utama website.
- Manfaat & Dampak: Memakai scope `aktif()` memusatkan definisi konten aktif di model, jadi jika struktur kolom status atau urutan tampilan berubah, controller publik tidak perlu ikut dirombak.

#### Baris 254-275: Endpoint analitik pencatatan klik tombol WhatsApp
```php
    /**
     * AJAX endpoint to track outgoing WhatsApp clicks.
     */
    public function trackWhatsappClick(Request $request): JsonResponse
    {
        $data = $request->validate([
            'source'   => 'required|string|max:50',
            'kamar_id' => 'nullable|integer|exists:kamar,id',
        ]);

        WhatsappClick::create([
            'source'     => $data['source'],
            'kamar_id'   => $data['kamar_id'] ?? null,
            'ip_address' => $request->ip(),
            'user_agent' => $request->userAgent(),
        ]);

        return response()->json([
            'success' => true,
            'message' => 'WhatsApp click registered successfully.',
        ]);
    }
```
- Arti: Memvalidasi sumber klik (`source`, maksimal 50 karakter) dan opsional `kamar_id` yang harus benar-benar ada di tabel `kamar`, lalu menyimpannya ke tabel `whatsapp_clicks` bersama alamat IP dan user-agent pengunjung.
- Fungsi: Dipicu lewat `fetch` atau `navigator.sendBeacon` di frontend ketika pengunjung mengeklik tombol chat WhatsApp (`POST /analytics/track-whatsapp`). Mengembalikan JSON sederhana status 200.
- Kegunaan: Memberi data ke dashboard admin mengenai halaman atau kamar mana yang paling sering memicu calon penghuni menghubungi pengelola lewat WhatsApp.
- Manfaat & Dampak: Rule `exists:kamar,id` mencegah foreign key error atau data sampah saat ada request liar yang mengirim `kamar_id` palsu.

#### Baris 277-300: Helper privat metadata WhatsApp dan cache fasilitas
```php
    /**
     * Helper DRY: Ambil informasi WhatsApp terpusat.
     */
    private function getWhatsappMetadata(): array
    {
        $rawWa = Setting::get('contact_whatsapp', config('reservasi.admin_wa', self::DEFAULT_WA_NUMBER));
        $cleanWa = Setting::formatWhatsapp($rawWa);

        return [
            'cleanWa' => $cleanWa,
            'waOwner' => $cleanWa,
            'waPesan' => rawurlencode('Halo Admin Asri Boarding House, saya tertarik untuk menanyakan ketersediaan kamar dan informasi lebih lanjut mengenai hunian kost. Terima kasih.'),
        ];
    }

    /**
     * Helper DRY: Data fasilitas aktif dengan cache.
     */
    private function getCachedFasilitas()
    {
        return Cache::remember('fasilitas_aktif_landing', self::CACHE_TTL, function () {
            return Fasilitas::aktif()->get();
        });
    }
```
- Arti: `getWhatsappMetadata()` mengambil nomor WA admin dengan tiga lapis fallback (dari tabel `settings`, lalu `config('reservasi.admin_wa')`, terakhir konstanta `DEFAULT_WA_NUMBER`), memformatnya lewat `Setting::formatWhatsapp()`, dan menyiapkan teks sapaan yang sudah di-encode untuk tautan `wa.me`. `getCachedFasilitas()` membungkus query fasilitas aktif ke dalam cache berdurasi satu jam.
- Fungsi: `rawurlencode()` mengubah spasi menjadi `%20` (bukan `+`) sehingga teks pesan pembuka tampil rapi di aplikasi WhatsApp desktop maupun seluler. Kunci `cleanWa` dan `waOwner` diisi nilai yang sama agar kompatibel dengan variabel yang dipakai di beberapa file Blade berbeda.
- Kegunaan: Menghindari pengulangan kode pengambilan nomor WhatsApp dan query fasilitas di method `index()`, `fasilitas()`, dan `kamarList()`.
- Manfaat & Dampak: Bila admin mengganti nomor WhatsApp lewat menu Pengaturan Konten, seluruh tombol WA di beranda dan katalog otomatis berubah tanpa menyentuh kode PHP.

#### Baris 302-326: Helper query deteksi kamar yang sedang bentrok jadwal
```php
    /**
     * Helper Query: Ambil ID kamar yang tidak tersedia pada rentang tanggal.
     */
    private function getUnavailableKamarIds(string $mulaiStr, string $selesaiStr): array
    {
        $booked = Reservasi::query()
            ->aktif()
            ->where('tanggal_mulai', '<=', $selesaiStr)
            ->where('tanggal_selesai', '>=', $mulaiStr)
            ->pluck('kamar_id')
            ->toArray();

        $occupied = Penyewa::query()
            ->where('status', 'aktif')
            ->where('tanggal_masuk', '<=', $selesaiStr)
            ->where(function ($sub) use ($mulaiStr) {
                $sub->where('tanggal_keluar', '>=', $mulaiStr)
                    ->orWhereNull('tanggal_keluar');
            })
            ->pluck('kamar_id')
            ->toArray();

        return array_unique(array_merge($booked, $occupied));
    }
}
```
- Arti: Mengumpulkan seluruh `kamar_id` yang tidak bisa ditempati pada rentang `$mulaiStr` sampai `$selesaiStr` dari dua sumber: reservasi aktif yang tanggalnya tumpang tindih, dan penghuni aktif yang masa tinggalnya tumpang tindih (termasuk penghuni tanpa tanggal keluar pasti alias `tanggal_keluar IS NULL`). Hasil keduanya digabung dan dihilangkan duplikatnya.
- Fungsi: Formula interval overlap `startA <= endB AND endA >= startB` mendeteksi segala bentuk irisan tanggal (mulai sebelum dan selesai di tengah, berada sepenuhnya di dalam rentang, atau mencakup seluruh rentang). Pemakaian `pluck('kamar_id')` hanya menarik array integer ID, jauh lebih hemat memori dibanding memuat model penuh.
- Kegunaan: Menjadi sumber kebenaran cek bentrok jadwal pada fitur cek ketersediaan katalog kamar.
- Manfaat & Dampak: Memeriksa kedua tabel (`reservasi` dan `penyewa`) sekaligus mencegah kasus double-booking semu di katalog, baik dari tamu yang baru membayar DP maupun penghuni lama yang belum checkout. Perhatikan bahwa kondisi `orWhereNull('tanggal_keluar')` dibungkus dalam closure agar tetap terikat pada `status = 'aktif'` dan `tanggal_masuk <= $selesaiStr`.

**Catatan Baris Kritis**
- Baris 95-101 dan 317-320: Kedua blok memakai closure `where(function ($sub) ...)` untuk membungkus operator `OR`; bila tanda kurung logika ini dihapus, filter `status` akan bocor dan kamar dalam perbaikan atau penyewa nonaktif bisa terbaca keliru.
- Baris 193-198: Pemanggilan `$tanggalMulai->copy()` wajib dipertahankan agar tanggal mulai tidak ikut termutasi oleh `addDays`/`addWeeks`/`addMonths`.
- Baris 257-275: Rute `POST /analytics/track-whatsapp` di `routes/web.php` saat ini tidak memasang middleware `throttle`, sehingga rentan dibanjiri request spam ke tabel `whatsapp_clicks` bila tidak dibatasi di level rute atau web server.
- Baris 307-324: `cekKetersediaan()` hanya menandai kamar tidak tersedia dari overlap tanggal reservasi/penyewa; jika kamar di tabel `kamar` berstatus `perbaikan`, kamar itu sudah disaring di baris 207 (`whereIn('status', ['tersedia', 'terisi'])`).

---

## `app/Http/Controllers/Auth/AdminLoginController.php` (61 baris)

**Konteks File**
Controller ini mengatur pintu masuk dan keluar khusus pengelola kos pada rute `GET /admin/login` (`admin.login`), `POST /admin/login` (dengan middleware `guest` dan `throttle:5,1`), serta `POST /admin/logout` (`admin.logout`, middleware `auth`). Dengan memisahkan controller login admin dari penyewa dan tamu reservasi, akun biasa tidak bisa masuk ke panel admin meski mereka tahu URL `/admin/login`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan impor kelas
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
```
- Arti: Menetapkan namespace `App\Http\Controllers\Auth` lalu mengimpor kelas induk `Controller`, `Request`, dan facade `Auth`.
- Fungsi: Menyiapkan mekanisme autentikasi guard bawaan (`web`) dan akses objek request di dalam controller login admin.
- Kegunaan: Menjadi fondasi kelas controller autentikasi portal admin.
- Manfaat & Dampak: Tetap ringkas karena tidak membawa dependensi yang tidak dipakai (catatan kecil: `Str` dipanggil lewat FQN `\Illuminate\Support\Str` di baris 39 alih-alih diimpor di sini).

#### Baris 9-17: Menampilkan halaman login admin
```php
class AdminLoginController extends Controller
{
    /**
     * Display the login view for Administrator.
     */
    public function showLogin()
    {
        return view('auth.admin-login');
    }
```
- Arti: Merender tampilan form login khusus admin di `resources/views/auth/admin-login.blade.php`.
- Fungsi: Dipanggil saat tamu (guest) mengakses `GET /admin/login`. Kalau user sudah login, middleware `guest` di `routes/web.php` akan mencegat sebelum method ini sempat berjalan.
- Kegunaan: Menyediakan antarmuka masuk yang terpisah secara visual dari halaman login penyewa dan tamu reservasi.
- Manfaat & Dampak: Pemisahan view login membuat pengelola tidak tercampur dengan tombol Google OAuth atau tautan daftar penyewa baru.

#### Baris 19-33: Validasi kredensial, normalisasi email, dan penguncian peran admin
```php
    /**
     * Handle an incoming authentication request.
     */
    public function login(Request $request)
    {
        $credentials = $request->validate([
            'email' => ['required', 'string', 'email'],
            'password' => ['required', 'string'],
        ]);

        $credentials['email'] = trim(strtolower($credentials['email']));
        
        // Membatasi query otentikasi hanya untuk pengguna dengan peran admin
        $credentials['role'] = 'admin';
```
- Arti: Memvalidasi `email` dan `password`, membuang spasi di pinggir sekaligus mengubah email ke huruf kecil, lalu menyuntikkan syarat tambahan `'role' => 'admin'` ke dalam array `$credentials`.
- Fungsi: Ketika array `$credentials` dilempar ke `Auth::attempt()`, Eloquent user provider akan menyusun query `WHERE email = ? AND role = 'admin'` terlebih dahulu sebelum memverifikasi hash bcrypt password.
- Kegunaan: Memastikan hanya akun dengan peran administrator yang dapat lolos lewat portal `/admin/login`.
- Manfaat & Dampak: Menambahkan `'role' => 'admin'` di dalam `$credentials` langsung menghindari dua masalah sekaligus: penyewa tidak pernah sempat terautentikasi lalu ditendang di middleware, dan penyerang tidak bisa membedakan apakah password akun penyewa benar atau salah lewat portal admin.

#### Baris 34-49: Percobaan login, proteksi session fixation, dan redirect khusus area admin
```php
        if (Auth::attempt($credentials, $request->boolean('remember'))) {
            // Session Fixation Protection
            $request->session()->regenerate();

            $intended = session()->pull('url.intended', route('admin.dashboard'));
            if (\Illuminate\Support\Str::contains($intended, '/admin')) {
                return redirect()->to($intended);
            }

            return redirect()->route('admin.dashboard');
        }

        return back()->withErrors([
            'email' => __('auth.failed'),
        ])->onlyInput('email');
    }
```
- Arti: Mencoba autentikasi dengan opsi remember-me. Jika berhasil, ID sesi diregenerasi, lalu `url.intended` ditarik dari sesi; jika URL itu mengandung `/admin`, browser dialihkan ke sana, selain itu langsung ke `admin.dashboard`. Jika gagal, balik ke halaman form dengan pesan generik `__('auth.failed')` dan hanya menyimpan kembali input `email`.
- Fungsi: `$request->session()->regenerate()` mengganti session ID baru setelah status berubah dari tamu menjadi admin. `$request->boolean('remember')` meneruskan status centang remember-me (meski pada model `User` proyek ini, method remember token di-override nonaktif karena tabel `users` tidak punya kolom `remember_token`). `onlyInput('email')` memastikan field password tidak pernah di-flash ulang ke sesi.
- Kegunaan: Mengembalikan admin langsung ke halaman target di panel admin (misalnya halaman detail tagihan yang tadinya ia buka saat sesi habis), sambil menolak redirect ke rute non-admin.
- Manfaat & Dampak: Regenerasi sesi menutup celah session fixation. Jika filter `Str::contains($intended, '/admin')` tidak ada, admin yang sebelumnya iseng membuka halaman publik atau rute penyewa saat belum login bisa langsung terlempar keluar dari panel admin sesaat setelah login.

#### Baris 51-61: Logout admin dan pembersihan sesi total
```php
    /**
     * Log the admin out of the session.
     */
    public function logout(Request $request)
    {
        Auth::guard('web')->logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();
        return redirect()->route('admin.login');
    }
}
```
- Arti: Menghapus status autentikasi dari guard `web`, menghancurkan seluruh isi sesi lama, membuat token CSRF baru, dan mengarahkan browser kembali ke `admin.login`.
- Fungsi: `invalidate()` membuang semua data sesi dan mengganti session ID, sementara `regenerateToken()` mencegah request form lama memakai token CSRF sebelum logout.
- Kegunaan: Menutup sesi kerja pengelola secara aman pada rute `POST /admin/logout`.
- Manfaat & Dampak: Tanpa `invalidate()` dan `regenerateToken()`, data sementara di sesi (seperti `url.intended` atau filter tersimpan) masih tersisa di browser yang sama jika orang lain langsung login setelahnya.

**Catatan Baris Kritis**
- Baris 32: Penyuntikan `$credentials['role'] = 'admin'` sebelum `Auth::attempt()` adalah batas isolasi portal; jangan sampai dipindahkan menjadi pengecekan setelah login berhasil.
- Baris 36: `$request->session()->regenerate()` wajib tetap ada untuk mencegah serangan session fixation pada akun berhak akses tinggi.
- Baris 38-40: Pengecekan `Str::contains($intended, '/admin')` hanya memeriksa substring `/admin` tanpa memvalidasi ulang host URL; selama semua penulis `url.intended` (middleware Laravel dan `HandlesReservationSession`) menjaga agar URL tetap lokal, ini aman, tetapi validasi host eksplisit akan lebih kebal jika suatu saat ada kode lain yang menulis ke `url.intended`.

---

## `app/Http/Controllers/Auth/AdminPasswordResetController.php` (153 baris)

**Konteks File**
Controller ini menangani siklus lupa dan atur ulang kata sandi khusus administrator melalui empat rute tamu di `routes/web.php`: `GET/POST /admin/forgot-password` (`admin.password.request`, `admin.password.email`) dan `GET/POST /admin/reset-password` (`admin.password.reset`, `admin.password.update`). Saat `Password::sendResetLink()` dipanggil, model `User::sendPasswordResetNotification()` akan memilih notifikasi `AdminResetPasswordNotification` karena peran user adalah `admin`.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Namespace dan impor dependensi reset kata sandi
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Auth\Events\PasswordReset;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Password;
use Illuminate\Validation\Rules;
use Illuminate\View\View;
```
- Arti: Mengimpor model `User`, event `PasswordReset`, facade `Hash` dan `Password` (Password Broker Laravel), aturan kekuatan password `Rules`, serta tipe HTTP dan View.
- Fungsi: Memberi akses ke mekanisme pembuatan dan validasi token reset kata sandi bawaan Laravel (`password_reset_tokens`) sekaligus event standar pasca reset.
- Kegunaan: Mendukung seluruh alur kirim email reset dan simpan kata sandi baru untuk akun admin.
- Manfaat & Dampak: Menggunakan broker `Password` bawaan Laravel membuat pembuatan token terenkripsi, masa kedaluwarsa token, dan pembatasan throttle antar pengiriman tidak perlu ditulis manual dari nol.

#### Baris 15-23: Menampilkan form permintaan link reset admin
```php
class AdminPasswordResetController extends Controller
{
    /**
     * Display the password reset link request view for Administrator.
     */
    public function showForgotPassword(): View
    {
        return view('auth.admin-forgot-password');
    }
```
- Arti: Merender tampilan `auth.admin-forgot-password` untuk menerima alamat email admin yang lupa kata sandi.
- Fungsi: Mengembalikan halaman HTML form lupa password khusus portal administrator.
- Kegunaan: Dipanggil oleh rute `GET /admin/forgot-password` saat admin mengeklik tautan "Lupa Password" di halaman login admin.
- Manfaat & Dampak: Memisahkan tampilan lupa password admin dari penyewa agar URL form action dan instruksinya sesuai konteks pengelola.

#### Baris 25-41: Normalisasi dan validasi input email pada permintaan reset
```php
    /**
     * Handle an incoming password reset link request for Administrator.
     */
    public function sendResetLinkEmail(Request $request): RedirectResponse
    {
        if ($request->has('email')) {
            $request->merge([
                'email' => trim(strtolower($request->input('email'))),
            ]);
        }

        $request->validate([
            'email' => ['required', 'email'],
        ], [
            'email.required' => 'Alamat email wajib diisi.',
            'email.email' => 'Format alamat email tidak valid.',
        ]);
```
- Arti: Jika input `email` ada di request, spasi awal-akhir dibuang dan hurufnya dikecilkan lewat `$request->merge()`, lalu divalidasi wajib diisi dan berformat email valid dengan pesan error berbahasa Indonesia.
- Fungsi: Menyamakan format email sebelum masuk validasi dan pencarian database agar input seperti `" Admin@Mail.com "` tidak gagal gara-gara spasi atau huruf kapital.
- Kegunaan: Menjaga pengalaman admin di form lupa password tetap ramah terhadap kesalahan ketik huruf besar/spasi.
- Manfaat & Dampak: Tanpa `trim()` sebelum `validate(['email' => 'email'])`, spasi tak sengaja yang ter-copy dari clipboard bisa memicu error format email tidak valid.

#### Baris 43-50: Validasi peran administrator sebelum mengirim email reset
```php
        // Validate that user exists and has role 'admin'
        $user = User::where('email', $request->email)->first();

        if (!$user || $user->role !== 'admin') {
            return back()
                ->withInput($request->only('email'))
                ->withErrors(['email' => 'Akses ditolak. Email tidak terdaftar sebagai administrator.']);
        }
```
- Arti: Mencari akun berdasarkan email di tabel `users`. Jika user tidak ditemukan atau kolom `role`-nya bukan `'admin'`, permintaan langsung ditolak dan dikembalikan ke form dengan pesan error eksplisit.
- Fungsi: Mencegah email penyewa atau alamat email sembarangan memicu proses pengiriman email reset melalui endpoint portal admin.
- Kegunaan: Membatasi fitur lupa password `/admin/forgot-password` hanya untuk akun administrator.
- Manfaat & Dampak: Menghemat kuota SMTP agar tidak mengirim email reset untuk akun non-admin, tetapi ada konsekuensi keamanan yang perlu disadari: pesan penolakan spesifik ini membuka celah *account enumeration*, karena siapa pun bisa menebak apakah suatu alamat email terdaftar sebagai admin di sistem atau tidak.

#### Baris 52-75: Pengiriman token reset lewat Password Broker dan penanganan error SMTP
```php
        // Send reset link using default broker
        try {
            $status = Password::sendResetLink(
                $request->only('email')
            );
        } catch (\Symfony\Component\Mailer\Exception\TransportException $e) {
            \Illuminate\Support\Facades\Log::error('SMTP Error during admin password reset: ' . $e->getMessage(), [
                'email' => $request->input('email')
            ]);
            return back()->withInput($request->only('email'))
                ->withErrors(['email' => 'Gagal menghubungi server email (SMTP). Silakan coba lagi nanti atau hubungi pengembang sistem.']);
        } catch (\Exception $e) {
            \Illuminate\Support\Facades\Log::error('System Error during admin password reset: ' . $e->getMessage(), [
                'email' => $request->input('email')
            ]);
            return back()->withInput($request->only('email'))
                ->withErrors(['email' => 'Terjadi kesalahan sistem saat memproses permintaan reset password.']);
        }

        return $status == Password::RESET_LINK_SENT
            ? back()->with('status', $this->getTranslation($status))
            : back()->withInput($request->only('email'))
                ->withErrors(['email' => $this->getTranslation($status)]);
    }
```
- Arti: Memanggil `Password::sendResetLink()` di dalam blok `try-catch` yang memisahkan gangguan koneksi SMTP (`TransportException`) dari kesalahan umum lain (`\Exception`), mencatat detailnya ke log aplikasi, lalu mengembalikan pesan status atau error yang sudah diterjemahkan ke bahasa Indonesia.
- Fungsi: Laravel membuat token acak, menyimpan hash token tersebut di tabel `password_reset_tokens`, lalu memicu `$user->sendPasswordResetNotification($token)` untuk mengirim email. Jika server SMTP sedang down atau kredensial mail salah, aplikasi tidak menampilkan layar 500 mentah ke browser, melainkan mencatat error ke `storage/logs/laravel.log` dan mengembalikan pesan informatif di form.
- Kegunaan: Menjaga ketersediaan antarmuka reset password meski layanan email pihak ketiga sedang bermasalah.
- Manfaat & Dampak: Pemisahan `catch (TransportException)` mempercepat diagnosa ketika email tidak terkirim (langsung ketahuan masalahnya di SMTP, bukan bug query atau view).

#### Baris 77-86: Menampilkan form input kata sandi baru
```php
    /**
     * Display the password reset view for Administrator.
     */
    public function showResetPassword(Request $request, $token = null): View
    {
        return view('auth.admin-reset-password', [
            'token' => $token,
            'email' => $request->email
        ]);
    }
```
- Arti: Membaca parameter rute `{token}` dan query string `?email=...` dari tautan yang diklik admin di emailnya, lalu meneruskan keduanya ke view `auth.admin-reset-password`.
- Fungsi: Mengisi otomatis input tersembunyi `token` dan kolom `email` di form reset kata sandi baru.
- Kegunaan: Melayani rute `GET /admin/reset-password/{token}` yang menjadi tujuan tautan di email `AdminResetPasswordNotification`.
- Manfaat & Dampak: Admin tidak perlu menyalin token panjang atau mengetik ulang alamat emailnya secara manual.

#### Baris 88-119: Validasi token, kata sandi baru, dan verifikasi peran admin
```php
    /**
     * Handle an incoming new password request for Administrator.
     */
    public function resetPassword(Request $request): RedirectResponse
    {
        if ($request->has('email')) {
            $request->merge([
                'email' => trim(strtolower($request->input('email'))),
            ]);
        }

        $request->validate([
            'token' => ['required'],
            'email' => ['required', 'email'],
            'password' => ['required', 'confirmed', Rules\Password::defaults()],
        ], [
            'token.required' => 'Token reset wajib dilampirkan.',
            'email.required' => 'Alamat email wajib diisi.',
            'email.email' => 'Format email tidak valid.',
            'password.required' => 'Kata sandi baru wajib diisi.',
            'password.confirmed' => 'Konfirmasi kata sandi tidak cocok.',
            'password.min' => 'Kata sandi minimal harus :min karakter.',
        ]);

        // Validate that user exists and has role 'admin'
        $user = User::where('email', $request->email)->first();

        if (!$user || $user->role !== 'admin') {
            return back()
                ->withInput($request->only('email'))
                ->withErrors(['email' => 'Akses ditolak. Email tidak terdaftar sebagai administrator.']);
        }
```
- Arti: Menormalisasi email, memvalidasi `token`, `email`, dan `password` (harus sama dengan `password_confirmation` serta memenuhi standar `Rules\Password::defaults()`), lalu memastikan ulang bahwa email tersebut memang milik user ber-role `admin`.
- Fungsi: Mencegah submit form dengan kata sandi lemah, konfirmasi tidak cocok, atau percobaan menyalahgunakan endpoint reset admin untuk mengubah password akun penyewa.
- Kegunaan: Menjadi tahap verifikasi awal ketika admin mengirim form atur ulang password di `POST /admin/reset-password`.
- Manfaat & Dampak: Pengecekan ulang peran `admin` di `resetPassword()` menutup celah bagi penyewa yang punya token reset valid dari portal penyewa agar tidak bisa menukarkannya melalui endpoint admin.

#### Baris 121-136: Eksekusi penggantian kata sandi dan pelepasan flag wajib ganti password
```php
        $status = Password::reset(
            $request->only('email', 'password', 'password_confirmation', 'token'),
            function (User $user) use ($request) {
                $user->password = Hash::make($request->password);
                $user->require_password_change = false; // reset flag if exists
                $user->save();

                event(new PasswordReset($user));
            }
        );

        return $status == Password::PASSWORD_RESET
            ? redirect()->route('admin.login')->with('status', $this->getTranslation($status))
            : back()->withInput($request->only('email'))
                ->withErrors(['email' => $this->getTranslation($status)]);
    }
```
- Arti: Meminta Password Broker memverifikasi kecocokan token dengan email di database. Jika cocok dan belum kedaluwarsa, closure dijalankan untuk mengganti hash password, mematikan flag `require_password_change`, menyimpan model `User`, dan memicu event `PasswordReset`. Broker kemudian menghapus token agar tidak bisa dipakai dua kali, lalu controller mengalihkan ke `admin.login` jika sukses atau kembali ke form jika gagal.
- Fungsi: `Hash::make()` mengenkripsi password baru (meski model `User` juga memasang cast `'password' => 'hashed'`, Laravel 12 mengenali string hash yang sudah jadi sehingga tidak melakukan double-hash). Mengubah `require_password_change = false` memastikan admin yang baru mereset kata sandi tidak langsung dicegat lagi oleh middleware `ensure.password.changed` saat masuk ke panel admin.
- Kegunaan: Menyelesaikan proses reset password administrator secara utuh hingga siap login kembali.
- Manfaat & Dampak: Jika `$user->require_password_change = false` lupa disetel di sini, admin yang akunnya baru dibuat dengan flag wajib ganti password lalu lupa sandi awal akan tetap dipaksa mengganti password sekali lagi setelah susah payah melakukan reset via email.

#### Baris 138-153: Penerjemah konstanta status Password Broker ke bahasa Indonesia
```php
    /**
     * Get the translated message for the password reset status.
     */
    private function getTranslation(string $status): string
    {
        $messages = [
            Password::RESET_LINK_SENT => 'Tautan atur ulang kata sandi telah dikirim ke email Anda.',
            Password::PASSWORD_RESET => 'Kata sandi Anda telah berhasil diatur ulang.',
            Password::INVALID_TOKEN => 'Token atur ulang kata sandi ini tidak valid.',
            Password::INVALID_USER => 'Kami tidak dapat menemukan administrator dengan alamat email tersebut.',
            Password::RESET_THROTTLED => 'Harap tunggu beberapa saat sebelum mencoba kembali.',
        ];

        return $messages[$status] ?? __($status);
    }
}
```
- Arti: Memetakan lima konstanta status standar `Illuminate\Support\Facades\Password` ke kalimat bahasa Indonesia yang rapi, dengan fallback ke helper terjemahan `__($status)` bila muncul status lain.
- Fungsi: Mengubah key bahasa bawaan Laravel (seperti `'passwords.sent'` atau `'passwords.throttled'`) menjadi pesan lokal tanpa bergantung pada keberadaan file `lang/id/passwords.php`.
- Kegunaan: Dipakai di akhir `sendResetLinkEmail()` dan `resetPassword()` untuk mengisi flash `status` atau pesan validasi `email`.
- Manfaat & Dampak: Menghindari munculnya key mentah seperti `passwords.token` di layar admin jika file lokalisasi Laravel belum dilengkapi.

**Catatan Baris Kritis**
- Baris 46-50 dan 115-119: Pesan error eksplisit `"Email tidak terdaftar sebagai administrator."` memungkinkan pihak luar mengecek email admin mana yang eksis (user enumeration). Selain itu, rute `POST /admin/forgot-password` dan `POST /admin/reset-password` di `routes/web.php` tidak memasang middleware `throttle` di tingkat rute (hanya mengandalkan throttle bawaan broker untuk email yang valid), sehingga endpoint ini bisa dipakai menguji banyak alamat email secara cepat jika tidak dibatasi rate limit.
- Baris 124-126: Penyimpanan password baru sekaligus menonaktifkan `require_password_change`; pengubahan struktur kolom ini di tabel `users` akan langsung berdampak di sini.

---

## `app/Http/Controllers/Auth/PenyewaLoginController.php` (120 baris)

**Konteks File**
Controller ini melayani portal login khusus penghuni kos yang sudah aktif menempati kamar (`GET /penyewa/login` bernama `penyewa.login`, `POST /penyewa/login` dengan `throttle:5,1`, dan `POST /penyewa/logout` bernama `penyewa.logout`). Berbeda dari `ReservasiAuthController` yang mengizinkan calon penyewa login dengan email, controller ini menerima login memakai email atau nomor HP dalam berbagai format Indonesia, menolak akun yang tidak berstatus penyewa aktif sejak awal, dan menggandeng `App\Services\PenyewaAuthService` untuk fallback password awal berbasis nomor HP.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Namespace dan impor kelas
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Services\PenyewaAuthService;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
```
- Arti: Mengimpor kelas induk `Controller`, service khusus `PenyewaAuthService`, `Request`, dan facade `Auth`.
- Fungsi: Menyiapkan dependensi untuk pencocokan password fallback nomor HP dan proses login/logout guard `web`.
- Kegunaan: Menghubungkan controller portal penyewa aktif dengan logika domain di `PenyewaAuthService`.
- Manfaat & Dampak: Memisahkan logika variasi hash password nomor HP ke service menjaga controller ini tetap fokus pada alur HTTP dan sesi.

#### Baris 10-18: Menampilkan halaman login penyewa aktif
```php
class PenyewaLoginController extends Controller
{
    /**
     * Display the login view for Penyewa.
     */
    public function showLogin()
    {
        return view('auth.penyewa-login');
    }
```
- Arti: Merender view `auth.penyewa-login` untuk form masuk khusus penghuni kos.
- Fungsi: Menampilkan halaman dengan input tunggal bernama `login` (yang bisa diisi email atau nomor WhatsApp/HP) dan `password`.
- Kegunaan: Melayani rute `GET /penyewa/login` bagi penyewa aktif yang ingin mengecek tagihan bulanan, nota, atau melapor keluhan.
- Manfaat & Dampak: Memisahkan portal penghuni aktif dari portal reservasi tamu membuat alur dan pesan error lebih terarah.

#### Baris 20-31: Validasi input login dan inisialisasi variabel
```php
    /**
     * Handle an incoming authentication request.
     */
    public function login(Request $request, PenyewaAuthService $authService)
    {
        $request->validate([
            'login' => ['required', 'string'],
            'password' => ['required', 'string'],
        ]);

        $loginValue = $request->input('login');
        $user = null;
```
- Arti: Menyuntikkan `Request` dan `PenyewaAuthService` langsung lewat method injection, memvalidasi bahwa field `login` dan `password` terisi string, lalu menyimpan nilai input ke `$loginValue` dan menginisialisasi `$user = null`.
- Fungsi: Field `login` tidak diberi rule `email` karena user dibolehkan memasukkan nomor HP seperti `0812...`, `62812...`, atau `+62 812-...`.
- Kegunaan: Menerima fleksibilitas identitas login bagi penghuni yang sering lebih hafal nomor WhatsApp ketimbang alamat email yang didaftarkan admin.
- Manfaat & Dampak: Jika seseorang salah memasang rule `'email'` di baris 26, seluruh penyewa yang login memakai nomor HP akan langsung ditolak di tahap validasi.

#### Baris 33-48: Resolusi akun penyewa berdasarkan email atau tiga varian prefix nomor HP
```php
        // RESOLUSI USER DI AWAL: Memastikan validasi role dan status penyewa aktif dilakukan sebelum attempt
        if (filter_var($loginValue, FILTER_VALIDATE_EMAIL)) {
            $user = \App\Models\User::where('email', trim(strtolower($loginValue)))
                ->where('role', 'penyewa')
                ->first();
        } else {
            $numberPart = $this->normalizePhoneNumber($loginValue);
            if ($numberPart !== null) {
                $user = \App\Models\User::where('role', 'penyewa')
                    ->where(function($query) use ($numberPart) {
                        $query->where('no_hp', '0' . $numberPart)
                              ->orWhere('no_hp', '62' . $numberPart)
                              ->orWhere('no_hp', '+62' . $numberPart);
                    })->first();
            }
        }
```
- Arti: Mengecek apakah `$loginValue` berformat email valid dengan `filter_var(..., FILTER_VALIDATE_EMAIL)`. Jika ya, cari user ber-role `penyewa` berdasarkan email huruf kecil. Jika bukan email, normalkan nomor HP untuk mengambil inti nomornya tanpa awalan `0`/`62`/`+62`, lalu cari user ber-role `penyewa` yang kolom `no_hp`-nya cocok dengan salah satu dari tiga format (`0...`, `62...`, atau `+62...`).
- Fungsi: Membungkus ketiga `orWhere` di dalam closure `where(function($query) ...)` agar tetap berada di dalam filter `role = 'penyewa'`.
- Kegunaan: Menjembatani perbedaan format simpan nomor HP di database (sebagian diinput admin sebagai `08...`, sebagian hasil format `628...` atau `+628...`) dengan kebiasaan ketik penghuni saat login.
- Manfaat & Dampak: Penghuni tidak gagal login cuma karena di database nomornya tersimpan sebagai `628123...` sementara ia mengetik `08123...`. Perlu diperhatikan bahwa bila user mengetik spasi sebelum/sesudah email (misalnya `" user@mail.com "`), `filter_var($loginValue, FILTER_VALIDATE_EMAIL)` di baris 34 bisa mengembalikan `false` karena `trim()` baru dilakukan di baris 35, lalu masuk cabang nomor HP dan gagal menemukan user.

#### Baris 50-55: Validasi status penghuni aktif sebelum membuat sesi
```php
        // VALIDASI STATUS: Tolak di awal tanpa membuat session atau trigger login hooks jika status tidak aktif
        if (!$user || !$user->penyewa || $user->penyewa->status !== 'aktif') {
            return back()->withErrors([
                'login' => __('auth.failed'),
            ])->onlyInput('login');
        }
```
- Arti: Sebelum menguji password, controller memastikan tiga hal terpenuhi: objek `$user` ditemukan, relasi `$user->penyewa` ada, dan status penghuninya tepat `'aktif'`. Bila satu saja tidak terpenuhi, langsung tolak dengan pesan gagal generik `__('auth.failed')`.
- Fungsi: Mencegah calon penyewa (yang belum punya record `penyewa`) atau mantan penghuni (yang statusnya sudah `keluar`/`nonaktif`) sempat terautentikasi lalu baru dicegat di middleware.
- Kegunaan: Menjaga portal `/penyewa/login` tetap eksklusif bagi penghuni aktif saat ini.
- Manfaat & Dampak: Menggunakan pesan generik `__('auth.failed')` di sini sekaligus mencegah kebocoran informasi status ke pihak luar (penyerang tidak tahu apakah akun itu tidak ada, sudah checkout, atau passwordnya salah).

#### Baris 57-69: Autentikasi standar dan fallback password awal nomor HP
```php
        // Lakukan otentikasi berdasarkan kredensial user yang sudah valid secara peran & status
        $credentials = [
            'email' => $user->email,
            'password' => $request->password,
        ];

        $authenticated = Auth::attempt($credentials, $request->boolean('remember'));

        // Fallback untuk pencocokan password default (08... <-> 62...) jika user masih menggunakan password awal
        if (!$authenticated && $authService->attemptInitialPasswordFallback($user, $request->password)) {
            Auth::login($user, $request->boolean('remember'));
            $authenticated = true;
        }
```
- Arti: Mencoba autentikasi normal memakai `$user->email` hasil resolusi di atas dan `$request->password`. Jika gagal, controller memanggil `$authService->attemptInitialPasswordFallback($user, $request->password)`. Bila fallback cocok, user langsung diloginkan lewat `Auth::login()` dan `$authenticated` diset `true`.
- Fungsi: Di dalam `PenyewaAuthService::attemptInitialPasswordFallback()`, fallback hanya diaktifkan kalau user masih memiliki flag `require_password_change = true` atau hash password di database memang cocok dengan variasi nomor HP milik user sendiri. Service menguji apakah variasi format input password (`08...` vs `62...`) cocok dengan hash di database.
- Kegunaan: Saat admin membuatkan akun penghuni secara manual, password awal sering memakai nomor HP penghuni. Kalau admin menyimpannya berawalan `628...` sementara penghuni mengetik `08...` sebagai password pertamanya, mekanisme fallback ini menolong penghuni tetap bisa masuk (untuk selanjutnya diarahkan ganti password oleh middleware `ensure.password.changed`).
- Manfaat & Dampak: Mengurangi keluhan penghuni baru yang tidak bisa login pertama kali gara-gara perbedaan awalan `08` dan `628`. Karena `PenyewaAuthService` mengecek syarat default password secara ketat, fallback ini tidak memperlonggar keamanan akun yang sudah mengganti passwordnya dengan sandi kustom.

#### Baris 71-85: Regenerasi sesi, redirect khusus portal penyewa, dan penanganan gagal
```php
        if ($authenticated) {
            $request->session()->regenerate();

            $intended = session()->pull('url.intended', route('penyewa.dashboard'));
            if (\Illuminate\Support\Str::contains($intended, '/penyewa')) {
                return redirect()->to($intended);
            }

            return redirect()->route('penyewa.dashboard');
        }

        return back()->withErrors([
            'login' => __('auth.failed'),
        ])->onlyInput('login');
    }
```
- Arti: Jika `$authenticated` bernilai `true`, sesi diregenerasi, lalu `url.intended` ditarik; kalau mengarah ke rute yang mengandung `/penyewa`, redirect ke sana, selain itu arahkan ke `penyewa.dashboard`. Jika autentikasi tetap gagal, kembali ke form dengan pesan `__('auth.failed')` dan pertahankan input `login`.
- Fungsi: Mengamankan sesi dari session fixation dan mengembalikan penyewa ke halaman internalnya (seperti detail tagihan `/penyewa/tagihan/{id}`) apabila sebelumnya sesi sempat habis saat membuka tautan tersebut.
- Kegunaan: Menutup proses login penyewa aktif dengan arah redirect yang tepat ke ekosistem portal penyewa.
- Manfaat & Dampak: Menyaring `$intended` dengan `/penyewa` memastikan penghuni aktif yang login lewat portal penyewa tidak salah mendarat ke rute `/admin` atau halaman lain di luar konteks portalnya.

#### Baris 87-108: Helper normalisasi nomor telepon
```php
    /**
     * Helper normalisasi input no HP untuk mereduksi kompleksitas kognitif.
     */
    private function normalizePhoneNumber(string $phone): ?string
    {
        $cleaned = preg_replace('/[^0-9+]/', '', $phone);
        $cleanNoHp = ltrim($cleaned, '+');
        
        if ($cleanNoHp === '') {
            return null;
        } 
        
        if (str_starts_with($cleanNoHp, '62')) {
            return substr($cleanNoHp, 2);
        } 
        
        if (str_starts_with($cleanNoHp, '0')) {
            return substr($cleanNoHp, 1);
        }
        
        return $cleanNoHp;
    }
```
- Arti: Membuang seluruh karakter selain angka dan `+` (seperti spasi, strip `-`, atau tanda kurung), menghilangkan tanda `+` di depan, mengembalikan `null` jika tidak ada angka tersisa, lalu memotong awalan `62` atau `0` agar hanya tersisa badan nomor telepon (misalnya `8123456789`).
- Fungsi: Menghasilkan string inti `$numberPart` yang kemudian digabungkan kembali dengan `'0'`, `'62'`, dan `'+62'` pada query di baris 43-45.
- Kegunaan: Memungkinkan penyewa mengetik `+62 812-3456-7890`, `0812 3456 7890`, maupun `81234567890` dan tetap ditemukan di database.
- Manfaat & Dampak: Memecah logika pembersihan string ke method privat menjaga method `login()` tetap enak dibaca. Pengecekan `$cleanNoHp === ''` di baris 95 mencegah query mencari nomor palsu `'0'`, `'62'`, atau `'+62'` saat seseorang mengetik teks acak tanpa angka di kolom login.

#### Baris 110-120: Logout penyewa aktif
```php
    /**
     * Log the tenant out of the session.
     */
    public function logout(Request $request)
    {
        Auth::guard('web')->logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();
        return redirect()->route('penyewa.login');
    }
}
```
- Arti: Menghapus autentikasi guard `web`, menghancurkan sesi, membuat ulang token CSRF, lalu mengalihkan browser ke rute `penyewa.login`.
- Fungsi: Menutup sesi aktif penghuni kos pada rute `POST /penyewa/logout`.
- Kegunaan: Memberikan tombol keluar yang bersih dan mengembalikan penyewa ke halaman login portal penghuni.
- Manfaat & Dampak: Pembersihan sesi dan token CSRF penuh mencegah penyalahgunaan sesi di perangkat bersama.

**Catatan Baris Kritis**
- Baris 34: `filter_var($loginValue, FILTER_VALIDATE_EMAIL)` belum memanggil `trim($loginValue)` sebelumnya; jika user tidak sengaja menyertakan spasi di awal/akhir email, pengecekan email gagal dan jatuh ke cabang pencarian nomor HP.
- Baris 51-55: Pengecekan `!$user->penyewa || $user->penyewa->status !== 'aktif'` sebelum `Auth::attempt()` adalah pengaman akses portal penyewa aktif; memindahkannya setelah login akan menciptakan sesi valid sementara untuk akun mantan penghuni.
- Baris 66-69: Jalur `Auth::login($user, ...)` melewati verifikasi standar `Auth::attempt()`, sehingga keamanan login di jalur ini sepenuhnya bergantung pada guard `isDefaultPassword` di dalam `PenyewaAuthService::attemptInitialPasswordFallback()`.
- Baris 72: Regenerasi sesi setelah login berhasil wajib tetap ada baik dari jalur `Auth::attempt()` maupun jalur fallback `Auth::login()`.

---

## `app/Http/Controllers/Auth/PenyewaPasswordResetController.php` (166 baris)

**Konteks File**
Controller ini melayani alur lupa dan reset kata sandi untuk dua pintu masuk yang sama-sama ber-role `penyewa` di `routes/web.php`: jalur umum/reservasi (`/forgot-password`, `/reset-password/{token}`) dan jalur khusus portal penghuni aktif (`/penyewa/forgot-password`, `/penyewa/reset-password/{token}`). Perbedaan tampilan dan rute redirect pasca reset diatur dinamis dengan mengecek apakah URL request saat ini cocok dengan pola `penyewa/*`.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace dan impor dependensi
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Auth\Events\PasswordReset;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Password;
use Illuminate\Validation\Rules;
use Illuminate\Validation\ValidationException;
use Illuminate\View\View;
```
- Arti: Mengimpor model `User`, event `PasswordReset`, facade `Hash` dan `Password`, aturan kekuatan password `Rules`, kelas `ValidationException`, serta return type `RedirectResponse` dan `View`.
- Fungsi: Menyiapkan dependensi standar broker reset kata sandi Laravel di namespace `App\Http\Controllers\Auth`.
- Kegunaan: Mendukung proses kirim tautan reset email dan pembaruan kata sandi bagi penyewa aktif maupun calon penyewa reservasi.
- Manfaat & Dampak: Baris 13 (`use Illuminate\Validation\ValidationException;`) sebenarnya impor sisa yang tidak pernah dipakai di dalam tubuh kelas dan bisa dibersihkan saat refactor tanpa mengubah perilaku aplikasi.

#### Baris 16-27: Menampilkan halaman lupa kata sandi sesuai konteks portal
```php
class PenyewaPasswordResetController extends Controller
{
    /**
     * Display the password reset link request view for Penyewa.
     */
    public function showForgotPassword(): View
    {
        if (request()->is('penyewa/*')) {
            return view('auth.penyewa-forgot-password');
        }
        return view('auth.forgot-password');
    }
```
- Arti: Memeriksa path URL saat ini dengan `request()->is('penyewa/*')`. Jika user datang dari `/penyewa/forgot-password`, controller merender `auth.penyewa-forgot-password`; jika datang dari `/forgot-password`, yang dirender adalah `auth.forgot-password`.
- Fungsi: Mengembalikan view Blade yang berbeda dari satu method controller yang sama berdasarkan prefix URL rute.
- Kegunaan: Memberi tema halaman dan tautan balik login yang pas (ke `penyewa.login` untuk penghuni aktif, atau ke `reservasi.login` untuk tamu reservasi) tanpa harus menduplikasi seluruh kelas controller.
- Manfaat & Dampak: Mengurangi duplikasi kode untuk dua portal yang logika resetnya sama persis.

#### Baris 29-54: Normalisasi email, validasi format, dan pembatasan peran penyewa
```php
    /**
     * Handle an incoming password reset link request for Penyewa.
     */
    public function sendResetLinkEmail(Request $request): RedirectResponse
    {
        if ($request->has('email')) {
            $request->merge([
                'email' => trim(strtolower($request->input('email'))),
            ]);
        }

        $request->validate([
            'email' => ['required', 'email'],
        ], [
            'email.required' => 'Alamat email wajib diisi.',
            'email.email' => 'Format alamat email tidak valid.',
        ]);

        // Validate that user exists and has role 'penyewa'
        $user = User::where('email', $request->email)->first();

        if (!$user || $user->role !== 'penyewa') {
            return back()
                ->withInput($request->only('email'))
                ->withErrors(['email' => 'Akses ditolak. Alamat email tidak terdaftar sebagai penyewa.']);
        }
```
- Arti: Memangkas spasi dan mengecilkan huruf email input, memvalidasi format email, lalu memastikan alamat tersebut terdaftar di tabel `users` dengan kolom `role === 'penyewa'`. Bila bukan, permintaan ditolak dengan pesan error pada field `email`.
- Fungsi: Mencegah akun admin memicu pengiriman email reset lewat jalur publik `/forgot-password` atau `/penyewa/forgot-password`.
- Kegunaan: Memisahkan alur pemulihan akun penyewa dari akun administrator sesuai isolasi portal di `asri-boarding-house`.
- Manfaat & Dampak: Sama seperti pada `AdminPasswordResetController`, pesan spesifik `"Alamat email tidak terdaftar sebagai penyewa."` memudahkan diagnosa user yang salah portal, tetapi di sisi keamanan memungkinkan pihak luar mengecek alamat email mana yang terdaftar sebagai penyewa (email enumeration).

#### Baris 56-79: Pengiriman tautan reset dan penanganan gangguan SMTP
```php
        // Send reset link using default broker (configured in auth.php)
        try {
            $status = Password::sendResetLink(
                $request->only('email')
            );
        } catch (\Symfony\Component\Mailer\Exception\TransportException $e) {
            \Illuminate\Support\Facades\Log::error('SMTP Error during tenant password reset: ' . $e->getMessage(), [
                'email' => $request->input('email')
            ]);
            return back()->withInput($request->only('email'))
                ->withErrors(['email' => 'Gagal menghubungi server email (SMTP). Silakan coba lagi nanti atau hubungi pengelola kost.']);
        } catch (\Exception $e) {
            \Illuminate\Support\Facades\Log::error('System Error during tenant password reset: ' . $e->getMessage(), [
                'email' => $request->input('email')
            ]);
            return back()->withInput($request->only('email'))
                ->withErrors(['email' => 'Terjadi kesalahan sistem saat memproses permintaan reset password.']);
        }

        return $status == Password::RESET_LINK_SENT
            ? back()->with('status', $this->getTranslation($status))
            : back()->withInput($request->only('email'))
                ->withErrors(['email' => $this->getTranslation($status)]);
    }
```
- Arti: Memicu broker `Password::sendResetLink()` di dalam blok `try-catch` yang mencatat kegagalan koneksi SMTP maupun exception lain ke log, lalu mengarahkan balik ke form dengan status sukses atau pesan error berbahasa Indonesia.
- Fungsi: Broker membuat token reset di tabel `password_reset_tokens` dan memanggil `User::sendPasswordResetNotification($token)`, yang untuk `role === 'penyewa'` akan mengirim email lewat `PenyewaResetPasswordNotification`.
- Kegunaan: Melindungi tampilan user dari halaman crash 500 bila server email SMTP sedang mengalami gangguan koneksi atau limit harian.
- Manfaat & Dampak: Memberi arahan jelas kepada penyewa untuk menghubungi pengelola kos saat pengiriman email gagal, sembari menyimpan jejak stack/pesan error lengkap di log untuk dicek developer.

#### Baris 81-96: Menampilkan form input kata sandi baru berdasarkan pola rute
```php
    /**
     * Display the password reset view for Penyewa.
     */
    public function showResetPassword(Request $request, $token = null): View
    {
        if (request()->is('penyewa/*')) {
            return view('auth.penyewa-reset-password', [
                'token' => $token,
                'email' => $request->email
            ]);
        }
        return view('auth.reset-password', [
            'token' => $token,
            'email' => $request->email
        ]);
    }
```
- Arti: Membaca `{token}` dari segmen URL dan `email` dari query string, lalu meneruskannya ke view `auth.penyewa-reset-password` (jika diakses lewat `/penyewa/reset-password/{token}`) atau `auth.reset-password` (jika lewat `/reset-password/{token}`).
- Fungsi: Menyiapkan halaman pengisian kata sandi baru lengkap dengan token tersembunyi untuk diverifikasi saat form dikirim.
- Kegunaan: Menjadi landing page dari tombol reset yang ada di dalam email notifikasi penyewa.
- Manfaat & Dampak: Menjaga agar tampilan reset password tetap konsisten dengan portal asal user.

#### Baris 98-129: Validasi token, sandi baru, dan cek ulang peran penyewa
```php
    /**
     * Handle an incoming new password request for Penyewa.
     */
    public function resetPassword(Request $request): RedirectResponse
    {
        if ($request->has('email')) {
            $request->merge([
                'email' => trim(strtolower($request->input('email'))),
            ]);
        }

        $request->validate([
            'token' => ['required'],
            'email' => ['required', 'email'],
            'password' => ['required', 'confirmed', Rules\Password::defaults()],
        ], [
            'token.required' => 'Token reset wajib dilampirkan.',
            'email.required' => 'Alamat email wajib diisi.',
            'email.email' => 'Format email tidak valid.',
            'password.required' => 'Kata sandi baru wajib diisi.',
            'password.confirmed' => 'Konfirmasi kata sandi tidak cocok.',
            'password.min' => 'Kata sandi minimal harus :min karakter.',
        ]);

        // Validate that user exists and has role 'penyewa'
        $user = User::where('email', $request->email)->first();

        if (!$user || $user->role !== 'penyewa') {
            return back()
                ->withInput($request->only('email'))
                ->withErrors(['email' => 'Akses ditolak. Alamat email tidak terdaftar sebagai penyewa.']);
        }
```
- Arti: Menormalisasi email, memvalidasi `token`, `email`, dan `password` beserta konfirmasinya, lalu mengecek ulang bahwa pemilik email memang ber-role `penyewa`.
- Fungsi: Mencegah perubahan password akun admin jika seseorang mencoba mengirimkan token reset milik admin ke endpoint `POST /reset-password` atau `POST /penyewa/reset-password`.
- Kegunaan: Memproses form simpan kata sandi baru dari kedua rute reset penyewa.
- Manfaat & Dampak: Isolasi role ikut dijaga pada tahap eksekusi akhir reset, sama ketatnya seperti saat permintaan tautan awal.

#### Baris 131-149: Penyimpanan sandi baru dan pengalihan ke halaman login yang tepat
```php
        $status = Password::reset(
            $request->only('email', 'password', 'password_confirmation', 'token'),
            function (User $user) use ($request) {
                $user->password = Hash::make($request->password);
                $user->require_password_change = false; // reset flag if exists
                $user->save();

                event(new PasswordReset($user));
            }
        );

        if ($status == Password::PASSWORD_RESET) {
            $redirectRoute = request()->is('penyewa/*') ? 'penyewa.login' : 'reservasi.login';
            return redirect()->route($redirectRoute)->with('status', $this->getTranslation($status));
        }

        return back()->withInput($request->only('email'))
            ->withErrors(['email' => $this->getTranslation($status)]);
    }
```
- Arti: Memverifikasi token lewat `Password::reset()`. Jika sah, closure menyimpan hash password baru, mengubah `require_password_change` menjadi `false`, memicu event `PasswordReset`, dan menghapus token terpakai. Bila hasil status sama dengan `Password::PASSWORD_RESET`, browser diarahkan ke `penyewa.login` (untuk rute `penyewa/*`) atau `reservasi.login` (untuk rute umum) sambil membawa flash status sukses; bila gagal, kembali ke form beserta pesan error.
- Fungsi: Memastikan penyewa yang baru mereset password tidak lagi dipaksa mengganti password awal saat login berikutnya, lalu mengantarkannya tepat ke formulir login portal yang sesuai.
- Kegunaan: Menutup siklus lupa kata sandi untuk dua kategori penyewa sekaligus (penghuni aktif dan calon penyewa reservasi).
- Manfaat & Dampak: Percabangan `$redirectRoute` di baris 143 menghindari kebingungan calon penyewa yang tadinya lupa sandi di halaman reservasi agar tidak terlempar ke `penyewa.login` (yang malah akan menolaknya karena belum berstatus penghuni aktif).

#### Baris 151-166: Helper translasi status reset password
```php
    /**
     * Get the translated message for the password reset status.
     */
    private function getTranslation(string $status): string
    {
        $messages = [
            Password::RESET_LINK_SENT => 'Tautan atur ulang kata sandi telah dikirim ke email Anda.',
            Password::PASSWORD_RESET => 'Kata sandi Anda telah berhasil diatur ulang.',
            Password::INVALID_TOKEN => 'Token atur ulang kata sandi ini tidak valid.',
            Password::INVALID_USER => 'Kami tidak dapat menemukan penyewa dengan alamat email tersebut.',
            Password::RESET_THROTTLED => 'Harap tunggu beberapa saat sebelum mencoba kembali.',
        ];

        return $messages[$status] ?? __($status);
    }
}
```
- Arti: Memetakan lima kode status broker Laravel ke kalimat pesan berbahasa Indonesia khusus konteks penyewa, dengan cadangan fungsi terjemahan `__($status)`.
- Fungsi: Mengembalikan string pesan siap tampil untuk flash `status` atau pesan validasi `email`.
- Kegunaan: Dipakai di `sendResetLinkEmail()` dan `resetPassword()` agar seluruh respons berbahasa Indonesia yang konsisten.
- Manfaat & Dampak: Mirip dengan helper di `AdminPasswordResetController`, pemetaan ini menjamin tidak ada string kunci bahasa Inggris yang bocor ke tampilan pengguna.

**Catatan Baris Kritis**
- Baris 50-54 dan 125-129: Pesan penolakan spesifik `"Alamat email tidak terdaftar sebagai penyewa."` membuka celah email enumeration, apalagi rute `POST /forgot-password`, `POST /penyewa/forgot-password`, `POST /reset-password`, dan `POST /penyewa/reset-password` di `routes/web.php` belum dibatasi middleware `throttle` pada level rute.
- Baris 135: Mengeset `$user->require_password_change = false` wajib dilakukan supaya penghuni baru yang akunnya dibuat admin lalu mereset sandi via email tidak terjebak loop paksa ganti password.

---

## `app/Http/Controllers/Auth/ReservasiAuthController.php` (140 baris)

**Konteks File**
Controller ini menjadi gerbang autentikasi utama bagi calon penyewa yang ingin memesan kamar (serta menjadi titik logout generik `/logout` dan `/reservasi/logout`). Rutenya di `routes/web.php` mencakup `GET/POST /reservasi/login`, `GET/POST /reservasi/register` (keduanya memakai middleware `guest` dan `throttle:5,1` pada `POST`), serta `POST /reservasi/logout` dan `POST /logout` di grup `auth`. Controller ini memakai trait `HandlesReservationSession` untuk mengingat pilihan kamar/durasi dari halaman publik, dan mendelegasikan penentuan arah redirect pasca login/daftar ke `App\Services\AuthRedirectService`.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace dan impor kelas
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Models\User;
use App\Services\AuthRedirectService;
use App\Traits\HandlesReservationSession;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\Rules;
use Illuminate\View\View;
```
- Arti: Mengimpor model `User`, service pengarah pasca-login `AuthRedirectService`, trait penyimpan sesi reservasi `HandlesReservationSession`, facade `Auth` dan `Hash`, serta aturan validasi `Rules` dan return type HTTP/View.
- Fungsi: Menghubungkan controller autentikasi tamu dengan mekanisme anti-open-redirect pada `HandlesReservationSession` dan logika pemilihan tujuan pada `AuthRedirectService`.
- Kegunaan: Mengonsolidasikan alur masuk, daftar, dan keluar pengguna reservasi dalam satu controller.
- Manfaat & Dampak: Pemakaian trait dan service yang sama dengan `SocialiteController` menjaga agar alur redirect pasca login email/password dan login Google berperilaku identik.

#### Baris 16-23: Pemasangan trait sesi reservasi dan constructor injection
```php
class ReservasiAuthController extends Controller
{
    use HandlesReservationSession;

    public function __construct(
        protected AuthRedirectService $redirectService
    ) {}
```
- Arti: Memasang trait `HandlesReservationSession` ke dalam kelas lalu menyuntikkan `AuthRedirectService` melalui constructor.
- Fungsi: Memberi method `storeReservationSessionState()` langsung di dalam `$this` sekaligus menyiapkan `$this->redirectService` yang diisi otomatis oleh Laravel container.
- Kegunaan: Memastikan setiap tamu yang masuk lewat form login atau registrasi membawa konteks kamar serta paket sewa yang sedang ia pilih sebelumnya.
- Manfaat & Dampak: Jika nanti aturan redirect pasca login berubah (misalnya ada halaman promosi atau status reservasi baru), pengubahan cukup dilakukan di `AuthRedirectService` dan otomatis berlaku untuk `ReservasiAuthController` maupun `SocialiteController`.

#### Baris 24-32: Menampilkan form login reservasi sekaligus merekam state sesi
```php
    /**
     * Display the login view for reservation users.
     */
    public function showLogin(Request $request): View
    {
        $this->storeReservationSessionState($request);

        return view('auth.reservasi-login');
    }
```
- Arti: Menyimpan parameter `tipe_sewa`, `durasi`, dan URL halaman sebelumnya (jika lolos validasi host lokal dan tidak masuk daftar blacklist) ke dalam sesi lewat `storeReservationSessionState($request)`, lalu menampilkan view `auth.reservasi-login`.
- Fungsi: Trait `HandlesReservationSession` mengecek host dan port `url()->previous()` untuk mencegah open redirect, tidak menimpa `url.intended` yang sudah ada, dan mengabaikan path autentikasi seperti `/login`, `/register`, atau `/auth/`.
- Kegunaan: Ketika tamu dari halaman `/kamar/5?tipe_sewa=bulanan&durasi=3` mengeklik masuk, pilihan sewa dan URL kamarnya tersimpan rapi di sesi sebelum form dikirim.
- Manfaat & Dampak: Menghilangkan gesekan dalam alur pemesanan sehingga tamu langsung balik ke kamar pilihannya usai login.

#### Baris 34-60: Memproses login pengguna reservasi dengan penguncian peran penyewa
```php
    /**
     * Handle an incoming authentication request.
     */
    public function login(Request $request): RedirectResponse
    {
        $credentials = $request->validate([
            'email' => ['required', 'string', 'email'],
            'password' => ['required', 'string'],
        ]);

        $credentials['email'] = trim(strtolower($credentials['email']));
        
        // Membatasi query otentikasi hanya untuk pengguna dengan peran penyewa
        // Tindakan ini mencegah password oracle vulnerability
        $credentials['role'] = 'penyewa';

        if (Auth::attempt($credentials, $request->boolean('remember'))) {
            // Session Fixation Protection
            $request->session()->regenerate();

            return $this->redirectService->resolvePostAuthRedirect(Auth::user());
        }

        return back()->withErrors([
            'email' => __('auth.failed'),
        ])->onlyInput('email');
    }
```
- Arti: Memvalidasi email dan password, menormalisasi email menjadi huruf kecil tanpa spasi pinggir, menambahkan `'role' => 'penyewa'` ke `$credentials`, lalu menjalankan `Auth::attempt()`. Bila cocok, sesi diregenerasi dan tujuan pengalihan ditentukan oleh `$this->redirectService->resolvePostAuthRedirect(Auth::user())`. Bila tidak cocok, kembalikan pesan gagal generik dengan mempertahankan input `email`.
- Fungsi: `AuthRedirectService` memeriksa secara berurutan: kelengkapan nomor HP (ke `profil.complete` jika masih kosong atau `temp_*`), `url.intended` yang aman (disambung `tipe_sewa` dan `durasi`), status penyewa aktif (`penyewa.dashboard`), reservasi yang masih berjalan (`penyewa.reservasi.dashboard`), dan fallback terakhir ke `landing.index`.
- Kegunaan: Memungkinkan baik calon penyewa maupun penyewa aktif login lewat `/reservasi/login` sambil tetap memblokir akun admin di sini.
- Manfaat & Dampak: Memasukkan `'role' => 'penyewa'` langsung di query `Auth::attempt()` menutup *password oracle vulnerability* (penyerang tidak bisa mengetes password akun admin lewat portal tamu lalu melihat pesan error berbeda).

#### Baris 62-70: Menampilkan halaman registrasi tamu reservasi
```php
    /**
     * Display the registration view.
     */
    public function showRegister(Request $request): View
    {
        $this->storeReservationSessionState($request);

        return view('auth.reservasi-register');
    }
```
- Arti: Sama seperti `showLogin()`, method ini merekam parameter reservasi dan URL asal ke sesi sebelum merender form pendaftaran `auth.reservasi-register`.
- Fungsi: Menjaga `url.intended`, `reservasi_tipe_sewa`, dan `reservasi_durasi` tetap utuh ketika tamu memilih mendaftar akun baru dari halaman kamar.
- Kegunaan: Melayani rute `GET /reservasi/register` (serta tujuan redirect dari alias `/register`).
- Manfaat & Dampak: Tamu yang baru daftar pertama kali langsung dibawa balik ke halaman kamar untuk melanjutkan transaksi, bukan kehilangan konteks halaman.

#### Baris 72-98: Sanitasi dan validasi pendaftaran akun baru
```php
    /**
     * Handle an incoming registration request.
     */
    public function register(Request $request): RedirectResponse
    {
        if ($request->has('email')) {
            $request->merge([
                'email' => trim(strtolower((string) $request->input('email'))),
            ]);
        }

        if ($request->has('no_hp') && is_string($request->input('no_hp'))) {
            $request->merge([
                'no_hp' => preg_replace('/[^0-9+]/', '', $request->input('no_hp')),
            ]);
        }

        $request->validate([
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'string', 'lowercase', 'email', 'max:255', 'unique:'.User::class],
            'password' => ['required', 'confirmed', Rules\Password::defaults()],
            'no_hp' => ['required', 'string', 'regex:/^(08|628|\+628)[0-9]{7,11}$/', 'unique:users,no_hp'],
        ], [
            'no_hp.required' => 'Nomor WhatsApp wajib diisi.',
            'no_hp.regex' => 'Format nomor WhatsApp tidak valid (gunakan format Indonesia seperti 0812xxx atau 62812xxx).',
            'no_hp.unique' => 'Nomor WhatsApp sudah terdaftar pada akun lain.',
        ]);
```
- Arti: Menormalisasi `email` (trim + huruf kecil) dan membersihkan `no_hp` dari spasi, strip, atau karakter non-angka selain `+`, lalu memvalidasi keempat field pendaftaran (`name`, `email`, `password` + konfirmasi, dan `no_hp`).
- Fungsi: Regex `/^(08|628|\+628)[0-9]{7,11}$/` memastikan nomor WhatsApp berawalan standar seluler Indonesia (`08`, `628`, atau `+628`) diikuti 7 sampai 11 digit angka, dan belum dipakai akun lain di tabel `users`. Catatan teknis: regex di sini mengizinkan 7-11 digit setelah awalan, sedikit berbeda dengan `ProfileCompletionRequest` dan `ProfileUpdateRequest` yang memakai 8-13 digit.
- Kegunaan: Menjamin data kontak calon penyewa bersih sejak registrasi sehingga pengiriman notifikasi WhatsApp Fonnte untuk pengingat pembayaran DP dan konfirmasi booking tidak gagal.
- Manfaat & Dampak: Pembersihan karakter non-digit sebelum validasi membuat input seperti `"0812-3456-7890"` tetap lolos dan tersimpan bersih di database, sekaligus menghindari duplikasi akun karena beda tanda hubung pada nomor yang sama.

#### Baris 100-117: Pembuatan akun penyewa baru, auto-login, dan redirect pasca daftar
```php
        $noHp = $request->no_hp ?: 'temp_' . time() . '_' . rand(1000, 9999);

        $user = User::create([
            'nama' => $request->name,
            'email' => $request->email,
            'password' => Hash::make($request->password),
            'no_hp' => $noHp,
            'role' => 'penyewa',
            'is_active' => 1,
        ]);

        Auth::login($user);

        // Session Fixation Protection
        $request->session()->regenerate();

        return $this->redirectService->resolvePostAuthRedirect($user);
    }
```
- Arti: Menyiapkan fallback nomor HP sementara jika kosong (pengaman defensif), memasukkan baris baru ke tabel `users` dengan kolom `nama`, `email`, password ter-hash, `no_hp`, `role` tetap `'penyewa'`, dan `is_active = 1`. Setelah itu user langsung diloginkan, ID sesi diregenerasi, dan diarahkan lewat `AuthRedirectService`.
- Fungsi: Peran `'penyewa'` dan status `'is_active' => 1` ditetapkan langsung di server, bukan diambil dari input request. Karena `User` baru belum mengisi `nik`, `nama_wali`, dan `no_wali`, saat user mencoba masuk ke halaman yang memasang middleware `ensure.profile.complete` (misalnya submit reservasi), ia akan diarahkan melengkapi profil lebih dulu, sedangkan untuk kembali ke halaman detail kamar publik ia tetap bisa langsung mendarat karena `no_hp`-nya sudah valid (tidak diawali `temp_`).
- Kegunaan: Mempercepat pengalaman pendaftaran tamu baru tanpa mewajibkan login ulang secara manual setelah register.
- Manfaat & Dampak: Penetapan `'role' => 'penyewa'` secara hardcode mencegah eskalasi hak akses (privilege escalation) menjadi `admin` lewat manipulasi payload registrasi. Regenerasi sesi di baris 114 melindungi akun baru dari session fixation.

#### Baris 119-140: Logout adaptif sesuai peran dan status akun
```php
    /**
     * Log the user out of the session and redirect appropriately.
     */
    public function logout(Request $request): RedirectResponse
    {
        $user = Auth::user();
        $redirectRoute = 'landing.index';

        if ($user) {
            $redirectRoute = match ($user->role) {
                'admin' => 'admin.login',
                default => ($user->penyewa && $user->penyewa->status === 'aktif') ? 'penyewa.login' : 'reservasi.login',
            };
        }

        Auth::guard('web')->logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return redirect()->route($redirectRoute);
    }
}
```
- Arti: Sebelum mengeluarkan user, controller membaca dulu peran dan status penghuninya untuk menentukan tujuan halaman login: admin diarahkan ke `admin.login`, penyewa aktif ke `penyewa.login`, calon penyewa/nonaktif ke `reservasi.login`, dan fallback `landing.index` bila `$user` kosong. Barulah sesi dibersihkan dan browser di-redirect.
- Fungsi: Karena rute generik `POST /logout` di `routes/web.php` juga diarahkan ke method ini, siapa pun yang menekan tombol logout global akan tetap diantar balik ke portal login yang sesuai dengan identitasnya.
- Kegunaan: Menyatukan logika logout generik (`/logout`) dan logout reservasi (`/reservasi/logout`) tanpa salah alamat setelah keluar.
- Manfaat & Dampak: Pembacaan `$user` wajib dilakukan sebelum `Auth::guard('web')->logout()` (baris 124 sebelum baris 134); kalau urutannya dibalik, `Auth::user()` akan bernilai `null` dan semua user selalu terlempar ke `landing.index`.

**Catatan Baris Kritis**
- Baris 48 dan 107: Penetapan eksplisit `'role' => 'penyewa'` pada `login()` dan `register()` menjaga batas keamanan antara akun tamu/penyewa dengan administrator.
- Baris 93: Pola regex `no_hp` di sini (`{7,11}` digit setelah prefix) sedikit berbeda batas atas/bawahnya dengan `ProfileCompletionRequest` dan `ProfileUpdateRequest` (`{8,13}` digit); jika ada nomor dengan total panjang batas ekstrem (misalnya `08` + 7 digit = 9 digit), user bisa lolos register tetapi tertahan ketika nanti mengubah profil.
- Baris 52 dan 114: Regenerasi sesi setelah autentikasi/registrasi wajib dipertahankan untuk mencegah session fixation.

---

## `app/Http/Controllers/Auth/SocialiteController.php` (151 baris)

**Konteks File**
Controller ini mengelola autentikasi Google OAuth 2.0 melalui paket `laravel/socialite` pada dua rute tamu di `routes/web.php`: `GET /auth/google` (`auth.google`) untuk melempar user ke layar persetujuan Google, dan `GET /auth/google/callback` (`auth.google.callback`) untuk menerima kode balikan dari Google. Controller ini membawa dua pagar keamanan peran (melarang admin login via Google, dan mewajibkan penyewa aktif jika datang dari portal penyewa), menangani auto-registrasi tamu baru secara atomik agar tahan race condition, serta bekerja sama dengan `HandlesReservationSession` dan `AuthRedirectService`.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace dan impor dependensi OAuth dan transaksi
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Models\User;
use App\Services\AuthRedirectService;
use App\Traits\HandlesReservationSession;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;
use Laravel\Socialite\Facades\Socialite;
```
- Arti: Mengimpor facade `Socialite`, exception `UniqueConstraintViolationException` untuk menangani bentrok email saat registrasi paralel, `DB` dan `Log`, trait `HandlesReservationSession`, serta `AuthRedirectService`.
- Fungsi: Menyiapkan seluruh perkakas untuk alur redirect OAuth, pembuatan akun atomik dalam transaksi database, dan pelaporan error ke log.
- Kegunaan: Mendukung fitur "Masuk dengan Google" yang dipakai baik di halaman login/register reservasi maupun halaman login penyewa aktif.
- Manfaat & Dampak: Penangkapan spesifik `UniqueConstraintViolationException` memungkinkan penanganan double-click callback OAuth tanpa menampilkan error 500 ke layar user.

#### Baris 18-25: Kelas, trait sesi reservasi, dan constructor injection
```php
class SocialiteController extends Controller
{
    use HandlesReservationSession;

    public function __construct(
        protected AuthRedirectService $redirectService
    ) {}
```
- Arti: Mengaktifkan trait `HandlesReservationSession` dan menyuntikkan `AuthRedirectService` melalui constructor.
- Fungsi: Menyamakan penyimpanan state reservasi dan strategi redirect pasca login antara autentikasi Google OAuth dengan autentikasi form biasa di `ReservasiAuthController`.
- Kegunaan: Memastikan calon penyewa yang login lewat Google dari halaman kamar tetap kembali ke kamar atau diarahkan ke `profil.complete` bila nomor HP-nya masih sementara.
- Manfaat & Dampak: Tidak ada duplikasi kode pengarah pasca login di dua controller autentikasi berbeda.

#### Baris 26-41: Mengarahkan pengunjung ke halaman autentikasi Google
```php
    /**
     * Redirect the user to the Google authentication page.
     */
    public function redirectToGoogle(Request $request): RedirectResponse
    {
        $previousUrl = $this->storeReservationSessionState($request);

        if ($request->has('from')) {
            session(['socialite_login_from' => $request->query('from')]);
        } else {
            $from = ($previousUrl && Str::contains($previousUrl, '/penyewa')) ? 'penyewa' : 'reservasi';
            session(['socialite_login_from' => $from]);
        }

        return Socialite::driver('google')->redirect();
    }
```
- Arti: Merekam state reservasi dan URL asal ke sesi, lalu mencatat di sesi key `socialite_login_from` apakah user mengeklik tombol Google dari portal `'penyewa'` atau `'reservasi'` (baik dari query string `?from=` maupun deteksi URL sebelumnya), kemudian mengarahkan browser ke halaman OAuth Google.
- Fungsi: `Socialite::driver('google')->redirect()` membangun URL otorisasi Google memakai `client_id`, `redirect_uri`, dan `scope` dari `config/services.php`.
- Kegunaan: Melayani tombol "Lanjutkan dengan Google" pada rute `GET /auth/google` sembari mengingat dari portal mana user berangkat supaya pesan error atau syarat guardrail di callback nanti tepat sasaran.
- Manfaat & Dampak: Karena sesi mencatat asal portal (`penyewa` vs `reservasi`), ketika tamu biasa mencoba klik login Google di `/penyewa/login`, callback tahu harus menolaknya dan memulangkannya ke `penyewa.login` alih-alih mendaftarkannya secara otomatis.

#### Baris 43-58: Menerima callback dari Google dan mengambil alamat email
```php
    /**
     * Obtain the user information from Google.
     */
    public function handleGoogleCallback(): RedirectResponse
    {
        try {
            $googleUser = Socialite::driver('google')->stateless()->user();
            
            $rawEmail = $googleUser->getEmail();
            if (empty($rawEmail)) {
                return $this->redirectWithError('Gagal mendapatkan data email dari akun Google Anda. Pastikan izin berbagi email telah diaktifkan.');
            }
            
            $email = trim(strtolower($rawEmail));
            $from = session('socialite_login_from', 'reservasi');
```
- Arti: Menukar authorization code dari Google menjadi objek `$googleUser` menggunakan mode `stateless()`, memverifikasi bahwa email benar-benar dikembalikan oleh Google, menormalisasi email menjadi huruf kecil tanpa spasi, dan mengambil konteks portal asal `socialite_login_from` (default `'reservasi'`).
- Fungsi: `Socialite::driver('google')->stateless()->user()` melakukan panggilan HTTP server-to-server ke endpoint token dan profil Google tanpa memverifikasi parameter OAuth `state` yang tersimpan di sesi lokal.
- Kegunaan: Mengambil identitas email tepercaya dari Google pada rute `GET /auth/google/callback`.
- Manfaat & Dampak: Pemakaian `stateless()` memang menghindari kegagalan `InvalidStateException` pada environment dengan cookie lintas-domain atau reverse proxy yang tidak konsisten, tetapi ada sisi negatif keamanan yang penting: tanpa pengecekan `state`, OAuth callback jadi rentan terhadap *login CSRF* (pihak lain bisa memaksa browser korban mengeksekusi callback dengan kode milik penyerang). Selain itu, blok `catch (InvalidStateException)` di baris 90 jadi praktis tidak pernah terpicu selama `stateless()` masih dipasang.

#### Baris 59-76: Dua guardrail pembatasan peran dan status penghuni aktif
```php
            // Guardrail 1: Non-penyewa MUST NOT be allowed to log in via Google OAuth
            $existingUser = User::where('email', $email)->first();
            if ($existingUser && $existingUser->role !== 'penyewa') {
                $errorMessage = $existingUser->role === 'admin'
                    ? 'Akses ditolak. Administrator tidak diperbolehkan login menggunakan Google OAuth.'
                    : 'Akses ditolak. Akun Anda tidak terdaftar sebagai penyewa.';
                return $this->redirectWithError($errorMessage);
            }

            // Guardrail 2: Tenant portal requires an active tenant profile
            if ($from === 'penyewa') {
                $isActiveTenant = $existingUser && $existingUser->penyewa && ($existingUser->penyewa->status === 'aktif');
                if (!$existingUser || $existingUser->role !== 'penyewa' || !$isActiveTenant) {
                    return redirect()->route('penyewa.login')->withErrors([
                        'email' => 'Akses ditolak. Portal ini khusus untuk Penyewa Aktif yang terdaftar.',
                    ]);
                }
            }
```
- Arti: Guardrail 1 mencari apakah email Google itu sudah terdaftar di tabel `users`; jika ada dan perannya bukan `'penyewa'` (terutama `'admin'`), login langsung ditolak. Guardrail 2 berlaku saat user datang dari portal penyewa (`$from === 'penyewa'`): sistem mewajibkan user sudah terdaftar, ber-role `'penyewa'`, dan punya relasi `penyewa` berstatus `'aktif'`.
- Fungsi: Menutup kemungkinan pengambilalihan akun admin lewat akun Google yang memakai alamat email sama, dan mencegah tamu asing yang klik tombol Google di `/penyewa/login` malah ter-registrasi otomatis lalu masuk ke portal penghuni.
- Kegunaan: Menjaga kebijakan keamanan bahwa akun admin hanya boleh masuk lewat form `/admin/login` dengan email+password, sedangkan auto-register Google hanya berlaku di jalur reservasi.
- Manfaat & Dampak: Jika Guardrail 1 dihapus, siapa pun yang berhasil mengambil alih atau mengklaim email yang sama di Google bisa langsung masuk sebagai administrator. Jika Guardrail 2 dihapus, setiap pengunjung baru dari `/penyewa/login` akan otomatis dibuatkan akun lalu langsung ditolak middleware aktif, membuang baris sampah di tabel `users`.

#### Baris 78-88: Auto-registrasi atau pakai user lama, lalu login dan redirect
```php
            // Auto-registration for new guests or retrieve existing user
            if (!$existingUser) {
                $user = $this->registerGoogleUserAtomically($googleUser, $email);
            } else {
                $user = $existingUser;
            }

            Auth::login($user, true);
            request()->session()->regenerate();

            return $this->redirectService->resolvePostAuthRedirect($user);
```
- Arti: Jika `$existingUser` belum ada (hanya mungkin terjadi saat `$from !== 'penyewa'` karena sudah disaring Guardrail 2), buat akun baru lewat `registerGoogleUserAtomically()`; jika sudah ada, pakai `$existingUser`. Lalu loginkan user dengan parameter remember `true`, regenerasi session ID, dan serahkan pengalihan akhir ke `AuthRedirectService`.
- Fungsi: Untuk pengguna baru yang dibuat lewat Google OAuth, kolom `no_hp` awalnya diisi `'temp_' . Str::random(15)`. Begitu `resolvePostAuthRedirect($user)` berjalan, `AuthRedirectService` langsung melihat awalan `temp_` dan mengalihkan user baru tersebut ke `profil.complete` agar mengisi nomor WhatsApp asli, NIK, dan data wali sebelum memesan kamar.
- Kegunaan: Memberi pendaftaran satu klik bagi tamu baru tanpa mengorbankan kelengkapan data WhatsApp dan NIK yang dibutuhkan proses reservasi kos.
- Manfaat & Dampak: Parameter `true` pada `Auth::login($user, true)` meminta remember-me (walau model `User` menonaktifkan remember token di database). Regenerasi sesi di baris 86 tetap menjaga perlindungan dari session fixation.

#### Baris 90-98: Penanganan error callback OAuth
```php
        } catch (\Laravel\Socialite\Two\InvalidStateException $e) {
            return $this->redirectWithError('Sesi masuk dengan Google telah kedaluwarsa atau tidak valid. Silakan coba kembali.');
        } catch (\InvalidArgumentException $e) {
            return $this->redirectWithError('Permintaan otentikasi tidak valid. Silakan coba kembali.');
        } catch (\Throwable $e) {
            Log::error('Google Socialite callback exception: ' . $e->getMessage(), ['exception' => $e]);
            return $this->redirectWithError('Gagal melakukan login dengan akun Google. Silakan coba beberapa saat lagi.');
        }
    }
```
- Arti: Menangkap tiga tingkat kesalahan saat berinteraksi dengan Google: state sesi kedaluwarsa (`InvalidStateException`), argumen/konfigurasi tidak valid (`InvalidArgumentException`), dan semua error tak terduga lainnya (`\Throwable`) yang dicatat lengkap ke file log sebelum mengembalikan pesan aman ke halaman login.
- Fungsi: Mencegah layar error 500 atau kebocoran pesan exception internal Google (seperti kredensial client secret atau detail HTTP Guzzle) tampil ke pengguna akhir ketika user menekan tombol "Cancel" di layar izin Google atau jaringan terputus.
- Kegunaan: Menjaga alur fallback tetap rapi saat callback OAuth gagal di tengah jalan.
- Manfaat & Dampak: Mencatat `['exception' => $e]` pada baris 95 menyimpan stack trace lengkap di `laravel.log` agar developer mudah melacak apakah masalah berasal dari `GOOGLE_CLIENT_ID`, `redirect_uri` yang tidak cocok, atau masalah koneksi server.

#### Baris 100-137: Registrasi atomik pengguna Google dengan perlindungan concurrency
```php
    /**
     * Registrasi pengguna baru dari Google OAuth secara atomik dengan penanganan concurrency.
     */
    private function registerGoogleUserAtomically($googleUser, string $email): User
    {
        try {
            return DB::transaction(function () use ($googleUser, $email) {
                $userInside = User::where('email', $email)->lockForUpdate()->first();
                if ($userInside) {
                    return $userInside;
                }

                $googleName = trim($googleUser->getName() ?? '');
                if ($googleName === '') {
                    $emailParts = explode('@', $email);
                    $googleName = $emailParts[0] ?? 'Penyewa Baru';
                }
                $formattedName = ucwords(str_replace(['.', '-', '_'], ' ', $googleName));
                $tempPhone = 'temp_' . Str::random(15);

                return User::create([
                    'nama' => $formattedName,
                    'email' => $email,
                    'password' => bcrypt(Str::random(16)),
                    'no_hp' => $tempPhone,
                    'role' => 'penyewa',
                    'is_active' => 1,
                ]);
            });
        } catch (UniqueConstraintViolationException $e) {
            return User::where('email', $email)->firstOrFail();
        } catch (\Illuminate\Database\QueryException $e) {
            if ($e->getCode() === '23000' || str_contains($e->getMessage(), '1062 Duplicate entry')) {
                return User::where('email', $email)->firstOrFail();
            }
            throw $e;
        }
    }
```
- Arti: Membuat user baru di dalam `DB::transaction` dengan pengecekan ulang memakai `lockForUpdate()`. Nama diambil dari profil Google (atau bagian depan email jika nama Google kosong) lalu dirapikan dengan mengganti `.`, `-`, `_` menjadi spasi dan kapitalisasi awal kata (`ucwords`). Password diisi hash acak 16 karakter, `no_hp` diberi penanda `'temp_' . Str::random(15)`, dan `role` dikunci `'penyewa'`. Jika tetap terjadi bentrok unique constraint (dua request callback bersamaan lolos sebelum baris tersimpan), exception ditangkap dan method mengambil baris user yang baru saja dibuat oleh request saingannya.
- Fungsi: Melindungi proses auto-register dari *race condition* saat user mengeklik dua kali atau browser mengirim ulang callback Google secara paralel. Penangkapan `UniqueConstraintViolationException` (Laravel 11/12) sekaligus `QueryException` kode SQLSTATE `23000` / MySQL `1062` mencakup berbagai versi driver database.
- Kegunaan: Memastikan tidak pernah muncul error "Duplicate entry for key users_email_unique" saat tamu baru login pertama kali memakai Google.
- Manfaat & Dampak: Pengisian `no_hp` berawalan `temp_` (bukan string kosong atau `null`) memenuhi constraint `NOT NULL` + `UNIQUE` di tabel `users`, sekaligus menjadi sinyal otomatis bagi `AuthRedirectService` dan `User::isProfileComplete()` untuk mengarahkan user ke halaman lengkapi profil. Password acak 16 karakter membuat akun baru tidak memiliki password kosong yang bisa ditebak.

#### Baris 139-151: Helper pengalihan error berdasarkan portal asal
```php
    /**
     * Helper redirect dengan pesan kesalahan berdasarkan konteks sesi portal.
     */
    private function redirectWithError(string $errorMessage): RedirectResponse
    {
        $from = session('socialite_login_from', 'reservasi');
        $redirectRoute = ($from === 'penyewa') ? 'penyewa.login' : 'reservasi.login';

        return redirect()->route($redirectRoute)->withErrors([
            'email' => $errorMessage,
        ]);
    }
}
```
- Arti: Membaca asal portal dari sesi `socialite_login_from`, memilih antara rute `penyewa.login` atau `reservasi.login`, lalu mengalihkan ke sana sambil membawa pesan kesalahan pada field `email`.
- Fungsi: Memusatkan pola respons kegagalan OAuth yang dipanggil di lima titik berbeda dalam `handleGoogleCallback()`.
- Kegunaan: Mengembalikan user ke halaman login tempat ia tadinya mengeklik tombol Google sambil menampilkan banner error.
- Manfaat & Dampak: Mencegah duplikasi kode redirect error di setiap cabang `if` dan `catch`.

**Catatan Baris Kritis**
- Baris 49: Pemakaian `->stateless()` menonaktifkan verifikasi OAuth `state` CSRF bawaan Socialite; ini membuka risiko login CSRF dan membuat blok `catch (InvalidStateException)` pada baris 90 praktis tidak pernah aktif. Bila sesi cookie di server sudah berjalan stabil (same-site `lax`), melepas `stateless()` jauh lebih aman.
- Baris 60-76: Kedua guardrail ini adalah pertahanan utama agar akun admin tidak bisa dibobol melalui Google OAuth dan portal penyewa tidak membuka auto-register liar.
- Baris 106-136: Pola `DB::transaction` + `lockForUpdate()` + penangkapan error `23000`/`1062` penting dipertahankan agar registrasi paralel lewat OAuth tidak memicu crash 500. Note tambahan: pada baris 130 dan 133, jika ternyata yang memicu duplicate entry adalah kebetulan langka bentrok `tempPhone` (bukan `email`), `firstOrFail()` tetap aman karena hanya mencari berdasarkan `$email`, meski akan melempar `ModelNotFoundException` yang lalu tertangkap `\Throwable` di baris 94.

---

## `app/Http/Controllers/Auth/ConfirmablePasswordController.php` (43 baris)

**Konteks File**
Controller ini merupakan komponen autentikasi turunan Laravel Breeze yang dipasang pada rute `GET /confirm-password` (`password.confirm`) dan `POST /confirm-password` di grup middleware `auth` pada `routes/web.php`. Fungsinya menjadi layar konfirmasi kata sandi ulang ketika sebuah rute dilindungi middleware `password.confirm`, dengan penyesuaian kecil pada tujuan fallback redirect agar membedakan akun `admin` dan `penyewa`.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Namespace dan impor kelas
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Validation\ValidationException;
use Illuminate\View\View;
```
- Arti: Mengimpor facade `Auth`, `ValidationException` untuk melempar error validasi secara manual, serta tipe HTTP dan View.
- Fungsi: Menyiapkan mekanisme verifikasi password langsung ke guard `web` tanpa mengubah status login user saat ini.
- Kegunaan: Mendukung konfirmasi ulang kata sandi sebelum aksi sensitif dijalankan.
- Manfaat & Dampak: Menggunakan `ValidationException::withMessages()` membuat respons kegagalan otomatis mengikuti format error Laravel (baik redirect ke form web maupun JSON 422 bila diminta via AJAX).

#### Baris 12-20: Menampilkan halaman konfirmasi kata sandi
```php
class ConfirmablePasswordController extends Controller
{
    /**
     * Show the confirm password view.
     */
    public function show(): View
    {
        return view('auth.confirm-password');
    }
```
- Arti: Merender halaman Blade `auth.confirm-password` yang berisi satu kolom input password untuk memverifikasi identitas user yang sedang aktif.
- Fungsi: Dipanggil otomatis saat middleware `password.confirm` mendeteksi bahwa konfirmasi password terakhir user sudah melewati batas `auth.password_timeout` (default 3 jam di Laravel).
- Kegunaan: Menyediakan gerbang verifikasi ulang pada rute `GET /confirm-password`.
- Manfaat & Dampak: User tidak perlu logout dulu hanya untuk membuktikan bahwa dialah pemilik akun yang sedang duduk di depan perangkat.

#### Baris 22-34: Validasi kecocokan kata sandi terhadap akun yang sedang login
```php
    /**
     * Confirm the user's password.
     */
    public function store(Request $request): RedirectResponse
    {
        if (! Auth::guard('web')->validate([
            'email' => $request->user()->email,
            'password' => $request->password,
        ])) {
            throw ValidationException::withMessages([
                'password' => __('auth.password'),
            ]);
        }
```
- Arti: Memeriksa kecocokan `$request->password` terhadap email milik user yang sedang login menggunakan `Auth::guard('web')->validate(...)`. Jika tidak cocok, lempar `ValidationException` pada field `password` dengan pesan lokalisasi `auth.password`.
- Fungsi: Berbeda dengan `Auth::attempt()`, method `validate()` hanya memverifikasi kredensial dan mengembalikan boolean tanpa menimpa sesi atau memicu ulang event login.
- Kegunaan: Memastikan orang yang mencoba mengakses halaman sensitif benar-benar mengetahui kata sandi akun aktif.
- Manfaat & Dampak: Alamat email diambil dari `$request->user()->email` di sisi server (bukan dari input form), sehingga mustahil mengelabui validasi memakai email milik akun lain.

#### Baris 36-43: Pencatatan stempel waktu konfirmasi dan pengalihan kembali
```php
        $request->session()->put('auth.password_confirmed_at', time());

        $user = $request->user();
        $targetRoute = ($user && $user->role === 'admin') ? 'admin.dashboard' : 'penyewa.dashboard';

        return redirect()->intended(route($targetRoute, absolute: false));
    }
}
```
- Arti: Menyimpan timestamp Unix saat ini ke key sesi `auth.password_confirmed_at`, menentukan rute cadangan berdasarkan peran (`admin.dashboard` untuk admin atau `penyewa.dashboard` untuk selainnya), lalu mengarahkan user kembali ke URL `intended` (atau ke rute cadangan jika tidak ada `url.intended`).
- Fungsi: Middleware `EnsurePasswordIsConfirmed` (`password.confirm`) membaca key `auth.password_confirmed_at` ini untuk meloloskan request ke halaman sensitif selama masa timeout belum habis. Parameter `absolute: false` menghasilkan path relatif yang ramah di balik reverse proxy.
- Kegunaan: Mengembalikan user langsung ke halaman sensitif yang tadi sempat tertahan oleh middleware `password.confirm`.
- Manfaat & Dampak: Penentuan `$targetRoute` mencegah admin terlempar ke `penyewa.dashboard` bila ia mengakses `/confirm-password` secara langsung. Catatan kecil: bila calon penyewa (yang belum punya status penghuni aktif) mengakses `/confirm-password` langsung tanpa `url.intended`, ia akan diarahkan ke `penyewa.dashboard` lalu dialihkan lagi oleh middleware `ensure.tenant.active`; memakai `$user->getDashboardRouteName()` akan lebih presisi.

**Catatan Baris Kritis**
- Baris 27-34: `POST /confirm-password` di `routes/web.php` belum diberi middleware `throttle`; jika suatu saat fitur sensitif aplikasi mulai aktif memakai middleware `password.confirm`, menambahkan pembatas percobaan pada endpoint ini berguna untuk mencegah brute-force password dari sesi yang tertinggal terbuka.
- Baris 36: Key sesi `auth.password_confirmed_at` adalah kunci tepat yang dibaca oleh middleware internal Laravel; jangan diubah namanya.

---

## `app/Http/Controllers/Auth/PasswordController.php` (33 baris)

**Konteks File**
Controller satu method ini dipasang pada rute `PUT /password` (`password.update`) di dalam grup middleware `auth` di `routes/web.php`. Fungsinya menangani perubahan kata sandi mandiri dari halaman profil akun (baik halaman profil Breeze maupun halaman kelola akun penyewa), sekaligus mematikan flag `require_password_change` setelah kata sandi diperbarui.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Namespace dan impor kelas
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\Rules\Password;
```
- Arti: Mengimpor `Hash` untuk enkripsi password baru, objek rule `Password` untuk kebijakan kekuatan sandi bawaan aplikasi, serta `Request` dan `RedirectResponse`.
- Fungsi: Menyiapkan perkakas validasi dan pembaruan kata sandi bagi user yang sudah login.
- Kegunaan: Dipakai di form "Ubah Kata Sandi" pada halaman manajemen akun.
- Manfaat & Dampak: Memakai `Password::defaults()` menyelaraskan syarat minimal karakter/kompleksitas password dengan seluruh controller reset password lainnya.

#### Baris 11-23: Validasi kata sandi lama dan baru di error bag terpisah
```php
class PasswordController extends Controller
{
    /**
     * Update the user's password.
     */
    public function update(Request $request): RedirectResponse
    {
        $validated = $request->validateWithBag('updatePassword', [
            'current_password' => ['required', 'current_password'],
            'password' => ['required', Password::defaults(), 'confirmed', 'different:current_password'],
        ], [
            'password.different' => 'Password baru tidak boleh sama dengan password saat ini.',
        ]);
```
- Arti: Memvalidasi input `current_password` (harus cocok dengan password user di database) dan `password` baru (harus memenuhi aturan `Password::defaults()`, cocok dengan `password_confirmation`, serta wajib berbeda dari `current_password`). Bila ada error, pesan dimasukkan ke error bag khusus bernama `updatePassword`.
- Fungsi: `validateWithBag('updatePassword', ...)` memisahkan pesan error form ganti password dari pesan error form update profil (`default` bag) dan form hapus akun (`userDeletion` bag) yang sering berada dalam satu halaman HTML yang sama. Rule `different:current_password` menolak perubahan jika user mengetik sandi yang sama persis dengan sandi lamanya.
- Kegunaan: Mencegah penyewa yang terkena paksa ganti sandi awal (atau pengguna yang sekadar ingin mengganti password) memasukkan ulang password lama yang lemah.
- Manfaat & Dampak: Jika hanya memakai `$request->validate()` biasa tanpa error bag, error validasi ganti password akan tercampur dengan input di form profil lain pada halaman `penyewa.kelola-akun` atau `profile.edit`.

#### Baris 25-33: Penyimpanan password baru dan pembersihan flag wajib ganti sandi
```php
        $user = $request->user();
        $user->update([
            'password' => Hash::make($validated['password']),
            'require_password_change' => false,
        ]);

        return back()->with('status', 'password-updated');
    }
}
```
- Arti: Memperbarui kolom `password` dengan hash dari kata sandi baru dan menyetel `require_password_change` menjadi `false`, lalu mengarahkan kembali ke halaman sebelumnya sambil membawa flash `status` bernilai `'password-updated'`.
- Fungsi: Menyimpan perubahan langsung ke baris user yang sedang login di tabel `users`. Setelah `require_password_change` menjadi `false`, middleware `ensure.password.changed` tidak lagi menahan user saat membuka menu lain.
- Kegunaan: Menjadi titik akhir proses ubah sandi mandiri, sekaligus jalur pelepasan flag wajib ganti password bagi penyewa baru yang mendaftar melalui admin.
- Manfaat & Dampak: Bila `'require_password_change' => false` dihapus, penghuni baru yang sudah mematuhi instruksi mengganti password awal tetap akan terus dicegat middleware `ensure.password.changed` tanpa bisa masuk ke dashboard.

**Catatan Baris Kritis**
- Baris 19-20: Kombinasi `current_password` dan `different:current_password` melindungi akun dari perubahan sandi tanpa otorisasi pemilik (seandainya perangkat tertinggal terbuka) sekaligus memaksa sandi baru benar-benar berbeda.
- Baris 28: Reset flag `'require_password_change' => false` sangat terikat dengan middleware `ensure.password.changed`; perubahan nama kolom harus diselaraskan di sini, di `AdminPasswordResetController`, dan di `PenyewaPasswordResetController`.

---

## `app/Http/Controllers/Auth/EmailVerificationPromptController.php` (21 baris)

**Konteks File**
Controller single-action bawaan Laravel Breeze ini terhubung ke rute `GET /verify-email` (`verification.notice`) dalam grup middleware `auth` di `routes/web.php`. Saat ini di `app/Models/User.php` kontrak `MustVerifyEmail` masih dalam status dikomentari (`// use Illuminate\Contracts\Auth\MustVerifyEmail;`), sehingga controller ini berfungsi sebagai jalur verifikasi email siap pakai yang langsung aktif jika suatu saat kewajiban verifikasi email diaktifkan kembali pada model `User` dan middleware `verified`.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Namespace dan impor kelas
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\View\View;
```
- Arti: Mendeklarasikan namespace `App\Http\Controllers\Auth` dan mengimpor kelas dasar `Controller`, `Request`, serta union return type `RedirectResponse` dan `View`.
- Fungsi: Menyiapkan tipe data untuk controller invokable yang mengembalikan redirect atau halaman Blade.
- Kegunaan: Struktur minimal standar controller prompt verifikasi email Laravel.
- Manfaat & Dampak: Tetap ringan tanpa impor tambahan yang tidak relevan.

#### Baris 10-21: Menampilkan prompt verifikasi email atau mengalihkan ke dashboard
```php
class EmailVerificationPromptController extends Controller
{
    /**
     * Display the email verification prompt.
     */
    public function __invoke(Request $request): RedirectResponse|View
    {
        return $request->user()->hasVerifiedEmail()
                    ? redirect()->intended(route('dashboard', absolute: false))
                    : view('auth.verify-email');
    }
}
```
- Arti: Karena hanya memakai magic method `__invoke()`, kelas ini bisa langsung didaftarkan di `routes/web.php` tanpa menyebut nama method (`Route::get('verify-email', EmailVerificationPromptController::class)`). Method ini mengecek `$request->user()->hasVerifiedEmail()`: bila sudah terverifikasi (`email_verified_at` terisi), user diarahkan ke `url.intended` atau rute `dashboard`; bila belum, tampilkan halaman `auth.verify-email`.
- Fungsi: Rute `dashboard` sendiri mengarah ke `DashboardRedirectController`, sehingga pengalihan akhir tetap dipilahkan otomatis berdasarkan peran admin, penyewa aktif, atau penyewa pending.
- Kegunaan: Memberi tahu user yang belum memverifikasi email agar memeriksa kotak masuk dan menawarkan tombol kirim ulang tautan verifikasi.
- Manfaat & Dampak: Pengecekan `hasVerifiedEmail()` mencegah user yang emailnya sudah terverifikasi tetap melihat layar peringatan verifikasi saat menekan tombol Back atau membuka `/verify-email` secara manual.

**Catatan Baris Kritis**
- File ini adalah boilerplate standar Laravel Breeze tanpa jalur query kustom; perhatikan saja bahwa fitur verifikasi email baru akan mencegat user secara otomatis apabila `User` mengimplementasikan `MustVerifyEmail` dan rute terkait dipasangi middleware `verified`.

---

## `app/Http/Controllers/Auth/VerifyEmailController.php` (30 baris)

**Konteks File**
Controller single-action ini terpasang pada rute `GET /verify-email/{id}/{hash}` (`verification.verify`) di `routes/web.php` yang diproteksi middleware `auth`, `signed` (validasi tanda tangan URL agar tidak bisa dipalsukan), dan `throttle:6,1`. Tugasnya menandai kolom `email_verified_at` pada user setelah tautan verifikasi dari email diklik, lalu mengarahkan user masuk ke dashboard sesuai perannya.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Namespace dan impor kelas verifikasi
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use Illuminate\Auth\Events\Verified;
use Illuminate\Foundation\Auth\EmailVerificationRequest;
use Illuminate\Http\RedirectResponse;
```
- Arti: Mengimpor event `Verified`, FormRequest bawaan framework `EmailVerificationRequest`, dan `RedirectResponse`.
- Fungsi: `EmailVerificationRequest` secara otomatis mengecek apakah parameter `{id}` cocok dengan ID user yang sedang login dan apakah `{hash}` cocok dengan `sha1` alamat email user sebelum eksekusi masuk ke tubuh `__invoke()`.
- Kegunaan: Melindungi endpoint verifikasi email dari manipulasi ID atau hash milik akun lain.
- Manfaat & Dampak: Tidak perlu menulis ulang validasi kecocokan ID dan hash secara manual di controller, karena sudah ditangani ketat oleh `EmailVerificationRequest::authorize()`.

#### Baris 10-22: Penentuan rute target dan pengecekan idempoten verifikasi
```php
class VerifyEmailController extends Controller
{
    /**
     * Mark the authenticated user's email address as verified.
     */
    public function __invoke(EmailVerificationRequest $request): RedirectResponse
    {
        $user = $request->user();
        $targetRoute = ($user && $user->role === 'admin') ? 'admin.dashboard' : 'penyewa.dashboard';

        if ($user->hasVerifiedEmail()) {
            return redirect()->intended(route($targetRoute, absolute: false).'?verified=1');
        }
```
- Arti: Mengambil user aktif, menentukan `$targetRoute` (`admin.dashboard` bila `role === 'admin'`, selain itu `penyewa.dashboard`), lalu mengecek apakah email sudah terverifikasi sebelumnya. Jika sudah, langsung redirect tanpa memicu ulang penulisan database maupun event `Verified`.
- Fungsi: Menjaga operasi verifikasi bersifat idempoten saat user mengeklik tautan email yang sama dua kali.
- Kegunaan: Mencegah event `Verified` terpicu berkali-kali atau kolom `email_verified_at` terus berubah setiap kali tautan lama dibuka ulang.
- Manfaat & Dampak: Ada hal kecil yang patut diperhatikan pada baris 18: untuk akun calon penyewa (yang ber-role `penyewa` tetapi belum berstatus penghuni aktif), mengarahkannya ke `penyewa.dashboard` akan membuatnya langsung dicegat middleware `ensure.tenant.active`; memanggil `$user->getDashboardRouteName()` seperti di `DashboardRedirectController` akan jauh lebih konsisten dengan arsitektur proyek ini.

#### Baris 24-30: Pembaruan status verifikasi, pemancaran event, dan pengalihan akhir
```php
        if ($user->markEmailAsVerified()) {
            event(new Verified($user));
        }

        return redirect()->intended(route($targetRoute, absolute: false).'?verified=1');
    }
}
```
- Arti: Memanggil `$user->markEmailAsVerified()` untuk mengisi `email_verified_at` dengan waktu sekarang di database. Jika berhasil tersimpan, pancarkan event `Verified($user)`, lalu arahkan browser ke URL `intended` (atau rute `$targetRoute`) dengan tambahan query string `?verified=1`.
- Fungsi: Query parameter `?verified=1` dipakai frontend (bila perlu) untuk menampilkan banner ucapan bahwa email berhasil diverifikasi. Event `Verified` memberi titik ekstensi bagi listener jika kelak ada aksi lanjutan pasca verifikasi.
- Kegunaan: Menyelesaikan tahap aktivasi alamat email user di database.
- Manfaat & Dampak: Tanpa middleware `signed` di `routes/web.php` dan validasi `EmailVerificationRequest`, baris 24 bisa dipanggil sembarangan untuk memverifikasi email palsu; kombinasi ketiganya menjaga integritas verifikasi.

**Catatan Baris Kritis**
- Baris 15: Type-hint `EmailVerificationRequest` wajib dipertahankan (jangan diganti menjadi `Request` biasa) karena validasi kecocokan `{id}` dan `{hash}` berada di kelas FormRequest tersebut.
- Baris 18: Hardcode fallback ke `penyewa.dashboard` untuk non-admin kurang cocok bagi penyewa berstatus pending/calon reservasi dibandingkan memanggil `$user->getDashboardRouteName()`.

---

## `app/Http/Controllers/Auth/EmailVerificationNotificationController.php` (24 baris)

**Konteks File**
Controller ini melayani pengiriman ulang tautan verifikasi email lewat rute `POST /email/verification-notification` (`verification.send`) yang diproteksi middleware `auth` dan `throttle:6,1` di `routes/web.php`. Bersama `EmailVerificationPromptController` dan `VerifyEmailController`, ketiganya melengkapi paket standar verifikasi email Laravel Breeze di proyek ini.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Namespace dan impor kelas
```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
```
- Arti: Menetapkan namespace `App\Http\Controllers\Auth` dan mengimpor `Controller`, `RedirectResponse`, serta `Request`.
- Fungsi: Menyiapkan kerangka controller minimal untuk menangani submit tombol kirim ulang email verifikasi.
- Kegunaan: Mendukung endpoint `POST /email/verification-notification`.
- Manfaat & Dampak: Bersih dan bebas dependensi berlebih.

#### Baris 9-24: Pengecekan status verifikasi dan pengiriman ulang email
```php
class EmailVerificationNotificationController extends Controller
{
    /**
     * Send a new email verification notification.
     */
    public function store(Request $request): RedirectResponse
    {
        if ($request->user()->hasVerifiedEmail()) {
            return redirect()->intended(route('dashboard', absolute: false));
        }

        $request->user()->sendEmailVerificationNotification();

        return back()->with('status', 'verification-link-sent');
    }
}
```
- Arti: Mengecek dulu apakah email user saat ini sebenarnya sudah terverifikasi; jika sudah, jangan kirim email lagi dan langsung alihkan ke `url.intended` atau rute `dashboard`. Jika belum, panggil `$request->user()->sendEmailVerificationNotification()`, lalu kembali ke halaman sebelumnya dengan flash `status` bernilai `'verification-link-sent'`.
- Fungsi: `sendEmailVerificationNotification()` membuat URL bertanda tangan sementara menuju rute `verification.verify` lalu mengirimkannya via mail notification bawaan Laravel. Di sisi rute, middleware `throttle:6,1` membatasi pengiriman maksimal 6 kali per menit per user agar fitur ini tidak disalahgunakan untuk membombardir server SMTP.
- Kegunaan: Memberi solusi bagi user yang tidak menerima atau tidak sengaja menghapus email verifikasi pertamanya.
- Manfaat & Dampak: Pengecekan awal `hasVerifiedEmail()` menghemat kuota pengiriman email SMTP bila user yang sudah terverifikasi iseng mengirim ulang request ke endpoint ini. Flash status `'verification-link-sent'` dipakai view `auth.verify-email` untuk memberi umpan balik visual bahwa email baru telah meluncur.

**Catatan Baris Kritis**
- Baris 20: Pemanggilan `sendEmailVerificationNotification()` memicu pengiriman email keluar lewat SMTP; karena itu middleware `throttle:6,1` pada rute `verification.send` di `routes/web.php` wajib tetap terpasang untuk mencegah spam email dan pemborosan kuota mail server.
