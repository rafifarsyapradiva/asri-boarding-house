[Kembali ke indeks master resources/](../kode-resources.md)

# Bedah kode Klaster 04: Views auth dan profile

Dokumen ini membedah 20 file Blade di `resources/views/auth/` dan `resources/views/profile/` secara urut dari baris pertama sampai penutup file. Kelompok pertama berisi 16 tampilan autentikasi yang terbagi ke portal administrator, portal penyewa aktif, portal reservasi calon penyewa, pelengkapan profil, verifikasi email, dan konfirmasi kata sandi. Kelompok kedua membedah 4 file pengelolaan profil akun yang dipakai ulang di halaman akun umum maupun tab akun penyewa.

---

## `resources/views/auth/admin-login.blade.php` (127 baris)

**Konteks File**
File ini menjadi gerbang masuk khusus administrator di rute `GET /admin/login` (`admin.login`) yang dirender oleh `AdminLoginController::showLogin()`. Form di dalamnya mengirimkan kredensial ke `POST /admin/login` (dilindungi middleware `guest` dan `throttle:5,1`), lalu menautkan halaman lupa sandi admin (`admin.password.request`) sambil memakai layout `<x-guest-layout size="lg">` serta komponen `<x-auth-session-status>`, `<x-input-error>`, dan `<x-auth.password-input>`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Pembuka layout split dan lencana branding panel kiri
```blade
<x-guest-layout size="lg">
    @section('title', 'Portal Administrator')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black dark:border-white">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black dark:border-white">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    🛡️ {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Baris awal ini membungkus halaman login dalam komponen layout tamu berukuran lebar (`size="lg"`), menetapkan judul tab browser, lalu membuka struktur dua kolom bergaya Neo-Brutalism dengan panel branding di sisi kiri.
- Fungsi: Blade menyuntikkan teks `'Portal Administrator'` ke `@yield('title')` milik `layouts/guest.blade.php`, mengeksekusi query/cache `\App\Models\Setting::get('logo_text', 'Asri Boarding House')` untuk nama kost, dan menyembunyikan panel kiri di layar kecil lewat `hidden lg:flex`.
- Kegunaan: Menampilkan identitas visual portal pengelola kost agar admin langsung sadar sedang masuk ke area manajemen, sekaligus membaca nama properti secara dinamis dari tabel pengaturan.
- Manfaat & Dampak: Ukuran `size="lg"` membuat layout tamu melebarkan kontainer menjadi `lg:max-w-4xl` dan menghilangkan padding luarnya. Kalau `size="lg"` dihapus, kontainer menyempit ke `sm:max-w-md` dan grid 12 kolom ini akan tampak terhimpit di layar desktop.

#### Baris 14-40: Informasi sambutan, sorotan fitur, dan catatan keamanan panel kiri
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Portal Manajemen <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Administrator.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Gunakan portal ini untuk memantau status kamar, menyetujui reservasi baru, melacak pembayaran Midtrans, dan mengelola tagihan bulanan penyewa secara terpusat.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">📊</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Dashboard Statistik Real-time</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🔐</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Akses Terisolasi & Terenkripsi</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                Authorized Personnel Only • All Activities Logged
            </div>
        </div>
```
- Arti: Blok HTML statis ini berisi heading utama, deskripsi singkat tugas admin, dua poin keunggulan portal, dan peringatan akses terbatas di bagian bawah panel hitam.
- Fungsi: Browser merender teks informatif ini hanya pada viewport `lg` ke atas dengan posisi vertikal rata tengah (`my-auto`) di antara lencana atas dan catatan kaki.
- Kegunaan: Membedakan portal admin secara visual dari portal penyewa atau reservasi supaya calon penyewa yang tersesat ke `/admin/login` segera tahu halaman ini khusus pengelola.
- Manfaat & Dampak: Tidak ada logika server di sini; menghapus atau mengubah teks hanya berdampak pada tampilan sisi kiri desktop dan tidak mengganggu proses autentikasi.

#### Baris 42-49: Pembungkus panel kanan dan judul form login
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white dark:bg-slate-900">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black dark:text-white uppercase tracking-tight">Admin Login</h2>
                    <p class="text-xs text-gray-600 dark:text-gray-400 mt-1.5 font-bold uppercase tracking-wide">Portal khusus Administrator Asri Boarding House.</p>
                </div>
```
- Arti: Kolom kanan selebar 7 dari 12 bagian (penuh di ponsel) yang menampung area form autentikasi beserta judul dan subjudulnya.
- Fungsi: Menata lebar form maksimal `max-w-md` di tengah panel serta mendukung mode gelap lewat kelas `dark:bg-slate-900` dan `dark:text-white`.
- Kegunaan: Memberi ruang baca yang lega untuk input email dan kata sandi admin di berbagai ukuran layar.
- Manfaat & Dampak: Tanpa pembatas `max-w-md mx-auto`, input login akan melar terlalu lebar di layar tablet atau monitor besar.

#### Baris 51-71: Blok alert validasi global dan status sesi
```blade
                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition cursor-pointer">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif

                <!-- Session Status -->
                <x-auth-session-status class="mb-4" :status="session('status')" />
```
- Arti: Jika validasi gagal atau login ditolak, blok kuning di atas form menampilkan seluruh daftar pesan galat beserta tombol silang untuk menutupnya; di bawahnya ada banner status sesi.
- Fungsi: Blade memeriksa `ViewErrorBag` lewat `$errors->any()`, melakukan iterasi semua pesan dengan escaping otomatis `{{ $error }}`, lalu menempelkan handler DOM inline `document.getElementById('alertError').remove()` pada tombol tutup. Komponen `<x-auth-session-status>` membaca flash session `status` (misalnya pesan sukses seusai reset kata sandi dari `AdminPasswordResetController`).
- Kegunaan: Memberi umpan balik instan ketika kombinasi email/password salah, terkena batas percobaan login (`throttle:5,1`), atau saat admin baru diarahkan kembali setelah berhasil mengatur ulang kata sandi.
- Manfaat & Dampak: Menggunakan `type="button"` pada tombol tutup mencegah klik tombol silang malah men-submit form. Jika `<x-auth-session-status>` dihapus, admin tidak akan melihat konfirmasi sukses setelah proses reset password selesai.

#### Baris 73-88: Pembukaan form login, token CSRF, dan input email administrator
```blade
                <form method="POST" action="{{ route('admin.login') }}" class="space-y-5" id="loginForm" data-testid="form-admin-login">
                    @csrf

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Email Administrator</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email') }}" required autofocus autocomplete="username" placeholder="admin@example.com"
                                class="w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]"
                                data-testid="input-admin-email">
                        </div>
                        <x-input-error :messages="$errors->get('email')" class="mt-1.5" />
                    </div>
```
- Arti: Form mengirim data via HTTP POST ke rute `admin.login` sambil menyertakan token CSRF dan satu kolom teks khusus alamat email admin.
- Fungsi: `@csrf` merender input tersembunyi `_token` untuk lolos verifikasi middleware CSRF Laravel. `old('email')` mengisi ulang alamat email terakhir dari flash session saat login gagal (sejalan dengan `->onlyInput('email')` di `AdminLoginController::login()`), dan `<x-input-error>` menampilkan pesan error spesifik kolom `email`.
- Kegunaan: Menangkap email administrator yang nanti dinormalisasi huruf kecil dan dipadukan dengan syarat `role = 'admin'` saat `Auth::attempt()` berjalan. Atribut `data-testid="form-admin-login"` dan `data-testid="input-admin-email"` dipakai sebagai selector stabil untuk pengujian otomatis (E2E/Playwright).
- Manfaat & Dampak: Kalau `@csrf` terhapus, setiap percobaan login langsung diblokir server dengan error `419 Page Expired`. Mengubah atribut `name="email"` juga mematahkan validasi controller yang membaca `$request->validate(['email' => ...])`.

#### Baris 90-107: Header kata sandi, tautan lupa sandi, dan komponen input password
```blade
                    <!-- Password Component -->
                    <div>
                        <div class="flex justify-between items-center mb-2">
                            <span class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white">Kata Sandi</span>
                            @if (Route::has('admin.password.request'))
                                <a class="text-[10px] font-black uppercase tracking-wider text-black dark:text-yellow-400 hover:underline" href="{{ route('admin.password.request') }}">
                                    Lupa Kata Sandi?
                                </a>
                            @endif
                        </div>
                        <x-auth.password-input 
                            id="password" 
                            name="password" 
                            label="" 
                            placeholder="••••••••"
                            autocomplete="current-password"
                        />
                    </div>
```
- Arti: Baris judul kata sandi yang dipasangkan dengan tautan "Lupa Kata Sandi?" di sebelah kanan, diikuti komponen input kata sandi yang punya tombol intip/sembunyikan.
- Fungsi: `Route::has('admin.password.request')` mengecek registrasi rute reset sandi admin sebelum merender tautan. Komponen `<x-auth.password-input>` menerima `label=""` agar tidak menggandakan label (karena label sudah dibuat manual di baris 93), menggunakan tema bawaan `neobrutalism`, mengelola state Alpine `show` untuk toggle tipe `password`/`text`, dan sudah menyertakan `<x-input-error>` untuk kolom `password`.
- Kegunaan: Memudahkan admin mengetik kata sandi dengan verifikasi visual serta menyediakan jalan pintas menuju pemulihan akun jika lupa sandi.
- Manfaat & Dampak: Pengecekan `Route::has()` mencegah `RouteNotFoundException` apabila fitur reset password admin suatu saat dimatikan di `routes/web.php`. Catatan kecil aksesibilitas: baris 93 memakai `<span>` alih-alih `<label for="password">`, sehingga mengklik tulisan "Kata Sandi" tidak memindahkan fokus ke input.

#### Baris 109-127: Checkbox ingat saya, tombol masuk, dan penutup view
```blade
                    <!-- Remember Me -->
                    <div class="flex items-center justify-between pt-1">
                        <label for="remember_me" class="inline-flex items-center cursor-pointer group">
                            <input id="remember_me" type="checkbox" name="remember" class="w-4 h-4 border-2 border-black text-black focus:ring-yellow-400 focus:ring-2 shadow-sm transition cursor-pointer" data-testid="input-remember">
                            <span class="ms-2 text-xs text-black dark:text-white font-black uppercase tracking-wider group-hover:text-yellow-600 transition">Ingat Saya</span>
                        </label>
                    </div>

                    <!-- Login Button -->
                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-admin-login" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                            <span>Masuk Administrator →</span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Opsi centang agar sesi login admin bertahan lebih lama lewat cookie remember-me, diikuti tombol kirim form kuning bergaya tombol tekan Neo-Brutalism.
- Fungsi: Saat dicentang, input `name="remember"` mengirim nilai truthy yang dibaca oleh `$request->boolean('remember')` di `AdminLoginController::login()` sebagai argumen kedua `Auth::attempt()`. Klik tombol `type="submit"` mengirim seluruh payload form via POST.
- Kegunaan: Menjaga admin tidak perlu berulang kali mengetik email dan password ketika bekerja dari perangkat kantor pribadi, serta menyediakan selector `data-testid="btn-submit-admin-login"` untuk pengujian otomatis.
- Manfaat & Dampak: Jika `name="remember"` diubah, fitur sesi persisten diam-diam berhenti bekerja karena `$request->boolean('remember')` akan selalu mengembalikan `false`.

**Catatan Baris Kritis**
- Baris 73-74: `action="{{ route('admin.login') }}"` dan `@csrf` menjadi jalur utama pengiriman kredensial admin; hilangnya `@csrf` memblokir semua login dengan status 419, sedangkan kesalahan nama rute mengarahkan kredensial ke endpoint yang salah.
- Baris 52-68 dan 87: Error untuk kolom `email` muncul di dua tempat sekaligus (di blok alert global atas dan di bawah input email lewat `<x-input-error>`). Ini disengaja untuk visibilitas tinggi, tetapi perlu diingat saat mengubah gaya pesan error agar tidak membingungkan pengguna.

---

## `resources/views/auth/admin-force-change-password.blade.php` (102 baris)

**Konteks File**
View ini dirender oleh `App\Http\Controllers\Admin\ProfileController::showForceChangePassword()` pada rute terproteksi `GET /admin/force-change-password` (`admin.force-change-password`). Middleware `ensure.password.changed` akan memaksa admin masuk ke halaman ini jika flag `require_password_change` di akunnya masih bernilai true, misalnya saat login perdana memakai kata sandi bawaan dari seeder.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Layout split, latar gradasi gelap, dan header branding
```blade
<x-guest-layout size="lg">
    @section('title', 'Wajib Ganti Password Pertama Kali')

    <div class="grid grid-cols-12 min-h-[580px] w-full">
        <!-- Left panel: Security Alert & Info -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-gradient-to-br from-amber-800 via-slate-900 to-zinc-950 text-white relative overflow-hidden">
            <!-- Decorative Blobs inside left panel -->
            <div class="absolute -top-12 -left-12 w-48 h-48 bg-white/5 rounded-full blur-2xl pointer-events-none"></div>
            <div class="absolute -bottom-16 -right-16 w-64 h-64 bg-zinc-700/10 rounded-full blur-3xl pointer-events-none"></div>
            
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="w-10 h-10 bg-white/10 backdrop-blur-md rounded-xl flex items-center justify-center text-lg border border-white/20">
                    ⚠️
                </div>
                <div>
                    <h3 class="font-extrabold text-white tracking-tight leading-none text-sm">Asri Boarding House</h3>
                    <span class="text-[9px] text-amber-400 font-bold tracking-widest uppercase mt-1 block">Proteksi Keamanan</span>
                </div>
            </div>
```
- Arti: Membungkus layar ganti password wajib dalam `<x-guest-layout size="lg">`, lalu membentuk panel kiri bergaya gradasi gelap dengan efek blur dekoratif dan label "Proteksi Keamanan".
- Fungsi: Menyisipkan judul halaman `'Wajib Ganti Password Pertama Kali'` ke layout tamu dan merender blok visual peringatan di sisi kiri layar desktop (`hidden lg:flex`).
- Kegunaan: Memberi sinyal visual bernuansa amber/gelap bahwa akses dashboard admin sedang ditahan sementara demi mengganti password default.
- Manfaat & Dampak: Berbeda dari view auth lain, file ini masih memakai desain lama (gradasi dan sudut membulat) dan menuliskan teks `'Asri Boarding House'` secara statis, bukan mengambil dari `\App\Models\Setting::get('logo_text')`. Jika pemilik kost mengganti nama kost di pengaturan, teks di baris 17 tidak ikut berubah.

#### Baris 22-47: Penjelasan kebijakan keamanan dan syarat kata sandi baru
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-2xl font-black leading-tight tracking-tight text-white">
                    Ganti Kata Sandi <br>Pertama Kali.
                </h1>
                <p class="text-xs text-zinc-400 leading-relaxed font-medium">
                    Demi keamanan sistem manajemen "Antigravity", Anda diwajibkan untuk mengganti kata sandi bawaan (default) saat pertama kali login.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3">
                        <div class="w-7 h-7 rounded-lg bg-white/5 flex items-center justify-center text-xs border border-white/10 shrink-0">🔑</div>
                        <span class="text-xs font-semibold text-zinc-300">Min. 8 Karakter & Kombinasi</span>
                    </div>
                    <div class="flex items-center gap-3">
                        <div class="w-7 h-7 rounded-lg bg-white/5 flex items-center justify-center text-xs border border-white/10 shrink-0">🛡️</div>
                        <span class="text-xs font-semibold text-zinc-300">Mencegah Akses Tidak Sah</span>
                    </div>
                </div>
            </div>

            <!-- Bottom Note -->
            <div class="text-[10px] text-zinc-500 font-semibold relative z-10">
                Langkah ini wajib diselesaikan untuk membuka akses penuh ke dashboard.
            </div>
        </div>
```
- Arti: Konten informasi di sisi kiri yang menjelaskan mengapa admin tertahan di halaman ini dan apa syarat minimal password baru.
- Fungsi: Menampilkan teks petunjuk aturan validasi (`Password::min(8)->letters()->numbers()` yang diterapkan di `Admin\ProfileController::updateForcePassword()`).
- Kegunaan: Mengurangi kebingungan admin saat pertama kali masuk agar langsung tahu bahwa dashboard belum bisa dibuka sebelum password bawaan diganti dengan kombinasi huruf dan angka minimal 8 karakter.
- Manfaat & Dampak: Perhatikan baris 28 masih menyertakan string `"Antigravity"` di teks antarmuka; jika ingin konsisten dengan branding kost di produksi, kalimat tersebut layak diperbarui tanpa memengaruhi logika backend.

#### Baris 49-78: Panel kanan, form ganti password, dan dua input kata sandi
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 lg:p-12 flex flex-col justify-center bg-white/95">
            <div>
                <!-- Form Header -->
                <div class="mb-8">
                    <h2 class="text-2xl font-black text-slate-900 leading-tight">Pengaturan Kata Sandi Baru</h2>
                    <p class="text-xs text-slate-400 mt-1.5 font-medium">Silakan tentukan kata sandi baru untuk akun administrator Anda.</p>
                </div>

                <form method="POST" action="{{ route('admin.force-change-password.update') }}" class="space-y-4" data-testid="form-force-change-password">
                    @csrf

                    <!-- Password Component -->
                    <x-auth.password-input 
                        id="password" 
                        name="password" 
                        label="Kata Sandi Baru" 
                        placeholder="Min. 8 karakter, huruf & angka"
                        autocomplete="new-password"
                    />

                    <!-- Confirm Password Component -->
                    <x-auth.password-input 
                        id="password_confirmation" 
                        name="password_confirmation" 
                        label="Konfirmasi Kata Sandi Baru" 
                        placeholder="Ulangi kata sandi baru"
                        autocomplete="new-password"
                    />
```
- Arti: Bagian form di panel kanan yang meminta kata sandi baru beserta konfirmasinya untuk dikirim lewat POST ke `admin.force-change-password.update`.
- Fungsi: `@csrf` menyertakan token proteksi CSRF, lalu dua tag `<x-auth.password-input>` merender kolom `password` dan `password_confirmation` lengkap dengan ikon mata Alpine.js dan pesan error per field (`$errors->get($name)`). Atribut `autocomplete="new-password"` memberi tahu pengelola sandi browser agar tidak otomatis mengisi kata sandi lama.
- Kegunaan: Menangkap input password baru yang kemudian divalidasi oleh `Admin\ProfileController::updateForcePassword()` (termasuk cek `Hash::check` agar password baru tidak sama dengan password default lama) sebelum mengubah `require_password_change` menjadi `false`.
- Manfaat & Dampak: Nama field `password_confirmation` wajib persis seperti itu karena aturan validasi `'confirmed'` Laravel mencocokkan `{field}_confirmation`. Selain itu, view ini tidak memasang blok `@if ($errors->any())`, jadi semua kegagalan validasi sepenuhnya bergantung pada `<x-input-error>` di dalam komponen `<x-auth.password-input>`. Karena komponen ini tidak diberi prop `theme="modern"`, tampilannya otomatis memakai border tebal `neobrutalism` di dalam panel bergaya modern.

#### Baris 79-102: Tombol simpan, form logout terpisah, dan penutup layout
```blade
                    <!-- Submit Button -->
                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-force-change-password" class="w-full bg-slate-900 hover:bg-slate-800 text-white font-bold py-3 px-4 rounded-xl shadow-lg transition duration-200 text-xs uppercase tracking-wider flex items-center justify-center gap-2">
                            <span>Simpan & Lanjutkan</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                            </svg>
                        </button>
                    </div>
                </form>

                <!-- Logout option -->
                <div class="mt-6 text-center">
                    <form method="POST" action="{{ route('admin.logout') }}" class="inline">
                        @csrf
                        <button type="submit" class="text-xs text-slate-400 hover:text-slate-600 underline font-semibold transition">
                            Keluar (Logout)
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Tombol submit utama untuk menyimpan sandi baru, disusul form kedua yang berdiri sendiri khusus untuk keluar dari sesi admin.
- Fungsi: Tombol pertama mengirim form ganti sandi ke controller; form kedua mengirim POST bertoken CSRF ke `route('admin.logout')` sehingga sesi admin dihancurkan dengan aman jika pengguna ingin batal mengganti sandi sekarang.
- Kegunaan: Memberi jalan keluar bagi admin yang sedang tertahan di halaman paksa ganti sandi (misalnya keliru masuk memakai akun admin lain) tanpa harus menghapus cookie browser secara manual.
- Manfaat & Dampak: Pemisahan `<form>` logout di luar `<form>` ganti sandi mengikuti standar HTML yang melarang form bersarang. Jika form logout ditempatkan di dalam form pertama, tombol logout justru memicu submit form ganti password atau diabaikan browser.

**Catatan Baris Kritis**
- Baris 58-59: Form POST ke `route('admin.force-change-password.update')` dengan `@csrf` menjadi satu-satunya pintu bagi admin untuk melepas flag `require_password_change` dan membuka akses dashboard.
- Baris 92-93: Logout harus tetap menggunakan `method="POST"` dan `@csrf` agar terhindar dari serangan CSRF logout paksa oleh situs pihak ketiga.
- Baris 50: Kelas `bg-white/95` tidak memiliki pasangan `dark:bg-...`, berbeda dengan auth view lain, sehingga dalam mode gelap teks `text-slate-900` tetap berada di latar putih terang.

---

## `resources/views/auth/admin-forgot-password.blade.php` (107 baris)

**Konteks File**
Halaman ini diakses lewat `GET /admin/forgot-password` (`admin.password.request`) melalui `AdminPasswordResetController::showForgotPassword()`. Admin yang lupa kata sandi memasukkan alamat emailnya di sini agar `AdminPasswordResetController::sendResetLinkEmail()` memverifikasi peran `admin` lalu mengirim tautan token reset via SMTP.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Pembuka layout dan lencana branding portal admin
```blade
<x-guest-layout size="lg">
    @section('title', 'Lupa Kata Sandi Portal Administrator')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black dark:border-white">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black dark:border-white">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    🛡️ {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Membuka layout split Neo-Brutalism selebar 12 kolom dengan judul tab khusus lupa sandi admin dan lencana nama kost berikon perisai.
- Fungsi: Menetapkan section `title` dan mengambil nama brand dari `\App\Models\Setting::get('logo_text', 'Asri Boarding House')` dengan fallback string jika setting belum diisi di database.
- Kegunaan: Menjaga konsistensi visual dengan `admin-login.blade.php` sehingga admin yakin masih berada di alur pemulihan akun pengelola, bukan portal penyewa.
- Manfaat & Dampak: Konsistensi ikon perisai dan warna hitam-kuning membantu memisahkan alur admin dari alur publik secara visual.

#### Baris 14-40: Penjelasan alur pengiriman tautan reset di panel kiri
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Lupa <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Kata Sandi.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Masukkan alamat email administrator Anda yang terdaftar. Kami akan mengirimkan email berisi tautan token untuk mengatur ulang kata sandi Anda.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">✉️</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Tautan Reset Dikirim ke Email</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🔐</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Akses Terisolasi & Terenkripsi</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                Authorized Personnel Only • All Activities Logged
            </div>
        </div>
```
- Arti: Panel kiri berisi judul besar, ringkasan cara kerja pengiriman token reset, dua poin singkat, dan catatan footer audit.
- Fungsi: Merender konten edukasi statis hanya pada ukuran layar `lg` ke atas.
- Kegunaan: Memberi tahu admin bahwa proses reset berjalan lewat tautan email (bukan reset instan di halaman ini) dan hanya berlaku bagi email administrator yang terdaftar.
- Manfaat & Dampak: Hanya berisi markup statis; perubahan salinan teks di sini tidak menyentuh logika pengiriman email di controller.

#### Baris 42-49: Pembuka panel kanan dan header form lupa kata sandi
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white dark:bg-slate-900">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black dark:text-white uppercase tracking-tight">Lupa Kata Sandi Admin</h2>
                    <p class="text-xs text-gray-600 dark:text-gray-400 mt-1.5 font-bold uppercase tracking-wide">Masukkan email administrator terdaftar untuk mendapatkan tautan reset.</p>
                </div>
```
- Arti: Area utama kanan yang memusatkan form secara vertikal dan horizontal dengan judul "Lupa Kata Sandi Admin".
- Fungsi: Menyediakan kontainer responsif yang mendukung tema terang maupun gelap (`dark:bg-slate-900`).
- Kegunaan: Menjadi titik fokus pengguna mobile maupun desktop saat meminta tautan pemulihan akun admin.
- Manfaat & Dampak: Kelas `text-center lg:text-left` membuat judul seimbang di layar HP ketika panel kiri disembunyikan, lalu rata kiri di desktop.

#### Baris 51-71: Alert error global dan komponen status sesi
```blade
                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition cursor-pointer">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif

                <!-- Session Status -->
                <x-auth-session-status class="mb-4" :status="session('status')" />
```
- Arti: Kotak kuning untuk daftar galat validasi/SMTP yang bisa ditutup lewat klik, ditambah kotak hijau `<x-auth-session-status>` bila tautan reset berhasil terkirim.
- Fungsi: Membaca `$errors->all()` jika server mengembalikan error (misalnya email bukan milik admin, format tidak valid, atau server SMTP gagal dihubungi) dan membaca `session('status')` saat `Password::sendResetLink()` sukses.
- Kegunaan: Menyampaikan status permintaan reset kata sandi secara jelas ke admin, termasuk saat terjadi gangguan pengiriman email yang ditangkap oleh blok `catch (TransportException)` di controller.
- Manfaat & Dampak: Tanpa `<x-auth-session-status>`, admin tidak akan tahu bahwa email reset sebenarnya sudah terkirim dan bisa saja menekan tombol submit berulang kali sampai terkena throttle.

#### Baris 73-88: Form permintaan tautan reset dan input email
```blade
                <form method="POST" action="{{ route('admin.password.email') }}" class="space-y-5" id="forgotForm" data-testid="form-admin-forgot-password">
                    @csrf

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Email Administrator</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email') }}" required autofocus placeholder="admin@example.com"
                                class="w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]"
                                data-testid="input-email">
                        </div>
                        <x-input-error :messages="$errors->get('email')" class="mt-1.5" />
                    </div>
```
- Arti: Form POST yang mengarah ke `admin.password.email` dengan satu kolom input email wajib diisi plus tampilan galat khusus kolom tersebut.
- Fungsi: Mengirim `_token` dan nilai `email` ke `AdminPasswordResetController::sendResetLinkEmail()`. Jika ditolak, `old('email')` mengembalikan input terakhir supaya admin tidak perlu mengetik ulang, sedangkan `<x-input-error>` mencetak error untuk key `'email'`.
- Kegunaan: Mengumpulkan email target yang akan dicek perannya (`$user->role === 'admin'`) sebelum token reset dibuat di tabel `password_reset_tokens`.
- Manfaat & Dampak: Atribut `type="email"` dan `required` memberi validasi cepat di sisi browser sebelum membebani server, sementara atribut `data-testid="form-admin-forgot-password"` dan `data-testid="input-email"` menjaga kestabilan tes otomatis.

#### Baris 90-107: Tombol kirim, tautan kembali ke login, dan penutup view
```blade
                    <!-- Submit Button -->
                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-admin-forgot-password" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                            <span>Kirim Tautan Reset →</span>
                        </button>
                    </div>

                    <!-- Back to Login Link -->
                    <div class="text-center pt-2">
                        <a href="{{ route('admin.login') }}" class="text-xs font-black uppercase tracking-wider text-black dark:text-yellow-400 hover:underline">
                            Kembali ke Halaman Login
                        </a>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Tombol kuning untuk mengirim permintaan email reset serta tautan teks balik ke layar login admin.
- Fungsi: Men-submit form ke backend atau menavigasi browser ke URL hasil `route('admin.login')`.
- Kegunaan: Menutup alur permintaan reset dan menyediakan jalan balik cepat apabila admin mendadak ingat kata sandinya.
- Manfaat & Dampak: Mengarahkan tautan balik secara eksplisit ke `admin.login` (bukan `login`) menjaga admin tidak terlempar ke portal login reservasi penyewa.

**Catatan Baris Kritis**
- Baris 73-74: Target `route('admin.password.email')` dan `@csrf` memisahkan permintaan reset admin dari penyewa; salah menunjuk ke `password.email` akan membuat email admin ditolak mentah-mentah oleh `PenyewaPasswordResetController` yang mewajibkan peran `penyewa`.

---

## `resources/views/auth/admin-reset-password.blade.php` (119 baris)

**Konteks File**
Halaman ini terbuka saat admin mengeklik tautan reset di emailnya, menuju `GET /admin/reset-password/{token}` (`admin.password.reset`) yang ditangani `AdminPasswordResetController::showResetPassword()`. Controller mengirimkan dua variabel view, yakni `$token` dan `$email`, untuk dimasukkan ke form POST menuju `admin.password.update`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Layout utama, judul halaman, dan lencana panel kiri
```blade
<x-guest-layout size="lg">
    @section('title', 'Atur Ulang Kata Sandi Portal Administrator')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black dark:border-white">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black dark:border-white">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    🛡️ {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Struktur luar Neo-Brutalism split-screen dengan judul tab reset password admin dan lencana branding dinamis.
- Fungsi: Memuat layout `<x-guest-layout size="lg">` dan memanggil `Setting::get('logo_text', 'Asri Boarding House')` pada header panel kiri.
- Kegunaan: Memberi penanda jelas bahwa tautan reset dari email membawa admin ke portal pengaturan sandi resmi milik sistem kost.
- Manfaat & Dampak: Penamaan judul halaman yang spesifik memudahkan admin membedakan tab browser jika membuka beberapa halaman sekaligus.

#### Baris 14-40: Panel kiri panduan sandi baru dan catatan audit
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Atur Ulang <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Kata Sandi Baru.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Silakan masukkan kata sandi baru Anda yang kuat dan aman. Setelah berhasil diatur ulang, Anda dapat langsung masuk kembali ke portal administrator.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🔒</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Kata Sandi Baru yang Aman</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🔑</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Langsung Masuk Portal Administrator</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                Authorized Personnel Only • All Activities Logged
            </div>
        </div>
```
- Arti: Konten informasi statis di panel hitam sebelah kiri yang menjelaskan langkah akhir pemulihan akun admin.
- Fungsi: Menampilkan teks panduan dan penegasan otorisasi pada tampilan desktop.
- Kegunaan: Mengonfirmasi ke pengguna bahwa setelah sandi baru disimpan, ia akan diarahkan kembali untuk masuk ke portal administrator.
- Manfaat & Dampak: Murni elemen visual statis; mengubah salinannya tidak berisiko merusak proses reset token.

#### Baris 42-68: Panel kanan, header form, dan blok alert galat validasi
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white dark:bg-slate-900">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black dark:text-white uppercase tracking-tight">Atur Ulang Kata Sandi Admin</h2>
                    <p class="text-xs text-gray-600 dark:text-gray-400 mt-1.5 font-bold uppercase tracking-wide">Buat kata sandi baru untuk mengamankan akun administrator Anda.</p>
                </div>

                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition cursor-pointer">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif
```
- Arti: Bagian atas panel kanan yang memuat judul form dan kotak peringatan galat jika token kadaluwarsa, konfirmasi sandi tidak cocok, atau email tidak valid.
- Fungsi: Mengecek `$errors->any()` dari sesi redirect sebelumnya dan menampilkan seluruh daftar pesan error dengan tombol tutup berbasis `remove()`.
- Kegunaan: Memberi tahu admin secara langsung alasan gagalnya reset password, termasuk error token tidak valid (`Password::INVALID_TOKEN`) yang diterjemahkan oleh `AdminPasswordResetController::getTranslation()`.
- Manfaat & Dampak: Karena halaman reset bisa gagal akibat token kadaluwarsa (bukan cuma kesalahan ketik di kolom password), blok error global ini membantu menangkap pesan galat dari key `token` maupun `email` sekaligus.

#### Baris 70-89: Form reset, input token tersembunyi, dan input email terkunci kondisional
```blade
                <form method="POST" action="{{ route('admin.password.update') }}" class="space-y-4" id="resetForm" data-testid="form-admin-reset-password">
                    @csrf

                    <!-- Password Reset Token -->
                    <input type="hidden" name="token" value="{{ $token }}">

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Email Administrator</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email', $email) }}" required 
                                {{ $email ? 'readonly' : '' }}
                                class="w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] {{ $email ? 'bg-gray-100 dark:bg-slate-800 cursor-not-allowed' : '' }}"
                                data-testid="input-email">
                        </div>
                        <x-input-error :messages="$errors->get('email')" class="mt-1.5" />
                    </div>
```
- Arti: Form mengirim POST ke `admin.password.update` membawa token reset secara tersembunyi serta alamat email yang otomatis terisi dan dikunci (`readonly`) bila berasal dari parameter query URL.
- Fungsi: Input `<input type="hidden" name="token" value="{{ $token }}">` meneruskan token dari URL ke payload POST agar Laravel `Password::reset()` dapat mencocokkannya dengan hash di tabel `password_reset_tokens`. Nilai email diambil dari `old('email', $email)`; bila `$email` bernilai truthy, atribut `readonly` dan kelas warna abu-abu `bg-gray-100 cursor-not-allowed` ditambahkan.
- Kegunaan: Mengurangi salah ketik alamat email saat admin membuka link reset dari kotak masuk, sambil tetap menyertakan nilainya di body POST (berbeda dengan `disabled` yang tidak ikut terkirim saat submit).
- Manfaat & Dampak: Memakai `readonly` alih-alih `disabled` adalah pilihan tepat agar field `email` tetap dikirim ke server. Kalau diganti `disabled`, validasi `'email' => ['required', 'email']` di controller akan selalu gagal.

#### Baris 91-119: Input kata sandi baru, konfirmasi, tombol simpan, dan penutup
```blade
                    <!-- Password Component -->
                    <x-auth.password-input 
                        id="password" 
                        name="password" 
                        label="Kata Sandi Baru" 
                        placeholder="••••••••"
                        autocomplete="new-password"
                    />

                    <!-- Confirm Password Component -->
                    <x-auth.password-input 
                        id="password_confirmation" 
                        name="password_confirmation" 
                        label="Konfirmasi Kata Sandi Baru" 
                        placeholder="••••••••"
                        autocomplete="new-password"
                    />

                    <!-- Submit Button -->
                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-admin-reset-password" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                            <span>Simpan Kata Sandi Baru →</span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Sepasang komponen input kata sandi untuk sandi baru dan konfirmasinya, ditutup tombol kirim kuning untuk mengeksekusi pembaruan sandi.
- Fungsi: Merender dua kolom password bertema `neobrutalism` dengan toggle visibilitas Alpine.js serta `autocomplete="new-password"`, lalu mengirimkan payload ke `AdminPasswordResetController::resetPassword()` yang juga mereset `require_password_change = false` dan memicu event `PasswordReset`.
- Kegunaan: Menyelesaikan proses pemulihan akun administrator dan mengarahkannya kembali ke `admin.login` membawa flash `status`.
- Manfaat & Dampak: Jika `name="password_confirmation"` diubah, aturan validasi `confirmed` selalu gagal; jika `autocomplete="new-password"` dihapus, browser berisiko menimpa kolom dengan password lama dari autofill.

**Catatan Baris Kritis**
- Baris 74: `<input type="hidden" name="token" value="{{ $token }}">` wajib ada karena tanpa token ini `Password::reset()` selalu menolak pembaruan sandi.
- Baris 83-85: Atribut `readonly` hanyalah pengaman kenyamanan di browser (pengguna tetap bisa memodifikasinya lewat DevTools), sehingga keamanan tetap bertumpu pada pengecekan role `admin` dan kecocokan token-email di `AdminPasswordResetController::resetPassword()`. Perhatikan juga di baris 85 ada kelas `bg-white` sekaligus `bg-gray-100` saat `$email` terisi; tergantung urutan kompilasi CSS Tailwind, salah satu bisa menimpa warna latar input readonly tersebut.

---

## `resources/views/auth/penyewa-login.blade.php` (142 baris)

**Konteks File**
Halaman login ini melayani penyewa aktif yang sudah resmi menghuni kamar melalui rute `GET /penyewa/login` (`penyewa.login`) di `PenyewaLoginController::showLogin()`. Form mengirim kredensial ke `POST /penyewa/login` (dibatasi `throttle:5,1`), mendukung masuk lewat Google OAuth dengan parameter `from=penyewa`, serta menerima input gabungan berupa email atau nomor WhatsApp.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Pembuka layout split dan lencana identitas kost dinamis
```blade
<x-guest-layout size="lg">
    @section('title', 'Portal Penyewa')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black dark:border-white">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black dark:border-white">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    {{ \App\Models\Setting::get('logo_icon', '🏡') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Layout tamu ukuran besar dengan judul tab `'Portal Penyewa'` dan lencana branding di sisi kiri yang menarik ikon maupun nama kost langsung dari database pengaturan.
- Fungsi: Menjalankan dua pemanggilan `\App\Models\Setting::get()` (`logo_icon` dan `logo_text`) dengan nilai default masing-masing `'🏡'` dan `'Asri Boarding House'`.
- Kegunaan: Menampilkan branding kost yang bisa diubah admin lewat menu Pengaturan Konten tanpa menyentuh kode Blade.
- Manfaat & Dampak: Berbeda dengan `admin-login.blade.php` yang mengunci ikon perisai, portal penyewa mengikuti ikon kost dari pengaturan supaya terasa ramah bagi penghuni.

#### Baris 14-44: Informasi fitur penyewa dan catatan hak cipta tahun berjalan
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Portal Utama <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Penyewa Kost.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Masuk ke portal penyewa untuk melacak masa sewa Anda, memeriksa tagihan bulanan, melakukan pembayaran tagihan secara online, dan mendownload nota pembayaran.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">💳</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Pembayaran Bulanan via Midtrans</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">📄</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Download Nota Pembayaran Resmi</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">💬</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Komunikasi Langsung via Chat</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                © {{ date('Y') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
            </div>
        </div>
```
- Arti: Isi panel kiri yang merangkum fitur utama penghuni kost (bayar Midtrans, unduh nota, chat pengelola) serta copyright dengan tahun saat ini.
- Fungsi: `date('Y')` mengevaluasi tahun server PHP secara otomatis dan menggabungkannya dengan nilai `logo_text` dari model `Setting`.
- Kegunaan: Memberi konteks bahwa portal ini ditujukan bagi penghuni aktif yang sudah memiliki kontrak sewa dan tagihan bulanan.
- Manfaat & Dampak: Penggunaan `date('Y')` membuat tahun hak cipta selalu mutakhir setiap pergantian tahun tanpa edit manual.

#### Baris 46-75: Panel kanan, header portal penyewa, alert validasi, dan status sesi
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white dark:bg-slate-900">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black dark:text-white uppercase tracking-tight">Portal Penyewa</h2>
                    <p class="text-xs text-gray-600 dark:text-gray-400 mt-1.5 font-bold uppercase tracking-wide">Khusus untuk Penyewa Aktif yang telah terdaftar resmi.</p>
                </div>

                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition cursor-pointer">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif

                <!-- Session Status -->
                <x-auth-session-status class="mb-4" :status="session('status')" />
```
- Arti: Tajuk form di sisi kanan yang menegaskan portal ini khusus penyewa aktif, disusul kotak daftar error validasi dan banner status sesi.
- Fungsi: Menampilkan seluruh pesan kesalahan dari `PenyewaLoginController::login()` (misalnya akun belum berstatus penyewa `aktif` atau kredensial tidak cocok) serta pesan sukses pasca-reset password dari `session('status')`.
- Kegunaan: Memberi tahu calon penyewa atau penghuni yang gagal login secara jelas tanpa membiarkan halaman diam begitu saja setelah redirect.
- Manfaat & Dampak: Karena `PenyewaLoginController::login()` menolak login di awal jika `$user->penyewa->status !== 'aktif'` dengan pesan generik `auth.failed`, kotak alert ini mencegah kebocoran informasi status akun sembari tetap memberi notifikasi gagal masuk.

#### Baris 77-86: Tombol masuk Google OAuth dan garis pemisah
```blade
                <!-- Google Sign-in Component -->
                <div class="mb-6">
                    <x-auth.google-button :route="route('auth.google', ['from' => 'penyewa'])" text="Masuk dengan Google" />
                </div>

                <!-- Divider -->
                <div class="relative flex items-center justify-center my-6">
                    <span class="absolute inset-x-0 h-1 bg-black dark:bg-white"></span>
                    <span class="relative bg-white dark:bg-slate-900 px-3 text-[10px] text-black dark:text-white font-black uppercase tracking-wider">ATAU MASUK SECARA MANUAL</span>
                </div>
```
- Arti: Komponen tombol login memakai akun Google yang meneruskan query string `?from=penyewa`, dipisahkan oleh garis tebal dari form login manual.
- Fungsi: `route('auth.google', ['from' => 'penyewa'])` menghasilkan URL `/auth/google?from=penyewa` menuju `SocialiteController::redirectToGoogle()` sehingga alur OAuth tahu asal portal pengguna. Komponen `<x-auth.google-button>` merender anchor bergaya Neo-Brutalism dengan logo Google SVG dan `data-testid="btn-google-oauth"`.
- Kegunaan: Mempermudah penghuni yang terbiasa login satu klik lewat akun Gmail tanpa mengetik ulang kata sandi.
- Manfaat & Dampak: Parameter `['from' => 'penyewa']` membantu backend menentukan portal asal jika nanti terjadi penolakan atau pengalihan balik setelah callback Google.

#### Baris 88-103: Form manual dan input kredensial fleksibel (email atau nomor WhatsApp)
```blade
                <form method="POST" action="{{ route('penyewa.login') }}" class="space-y-5" id="loginForm" data-testid="form-penyewa-login">
                    @csrf

                    <!-- Email or Phone Number (Credentials) -->
                    <div>
                        <label for="login" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Email / Nomor WhatsApp</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                👤
                            </span>
                            <input id="login" type="text" name="login" value="{{ old('login') }}" required autofocus placeholder="Contoh: tenant@example.com atau 081234567890"
                                class="w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]"
                                data-testid="input-penyewa-login">
                        </div>
                        <x-input-error :messages="$errors->get('login')" class="mt-1.5" />
                    </div>
```
- Arti: Pembuka form POST ke `penyewa.login` dengan satu input bertipe teks bernama `login` yang bisa diisi alamat email maupun nomor WhatsApp.
- Fungsi: Sengaja memakai `type="text"` (bukan `type="email"`) agar validasi bawaan browser tidak menolak input angka nomor HP seperti `081234567890` atau `62812...`. Di server, `PenyewaLoginController::login()` mendeteksi apakah `$loginValue` berupa email (`FILTER_VALIDATE_EMAIL`) atau nomor telepon yang dinormalisasi (`0...`, `62...`, `+62...`).
- Kegunaan: Mengakomodasi penghuni kost yang didaftarkan langsung oleh admin memakai nomor WhatsApp dan lebih hapal nomor HP ketimbang emailnya.
- Manfaat & Dampak: Kalau tipe input diubah jadi `type="email"`, semua penyewa yang mencoba login memakai nomor WhatsApp langsung diblokir validasi HTML5 sebelum request sampai ke server.

#### Baris 105-122: Header kata sandi, tautan lupa password penyewa, dan komponen input password
```blade
                    <!-- Password Component -->
                    <div>
                        <div class="flex justify-between items-center mb-2">
                            <span class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white">Kata Sandi</span>
                            @if (Route::has('penyewa.password.request'))
                                <a class="text-[10px] font-black uppercase tracking-wider text-black dark:text-yellow-400 hover:underline" href="{{ route('penyewa.password.request') }}">
                                    Lupa Password?
                                </a>
                            @endif
                        </div>
                        <x-auth.password-input 
                            id="password" 
                            name="password" 
                            label="" 
                            placeholder="••••••••"
                            autocomplete="current-password"
                        />
                    </div>
```
- Arti: Baris label kata sandi beserta tautan "Lupa Password?" khusus portal penyewa, disusul komponen input kata sandi bertema Neo-Brutalism.
- Fungsi: Mengecek keberadaan rute `penyewa.password.request` (`/penyewa/forgot-password`), lalu merender `<x-auth.password-input>` tanpa label internal agar sejajar dengan header manual di atasnya.
- Kegunaan: Menerima kata sandi penyewa (termasuk mendukung fallback pencocokan password awal berformat nomor HP `08...` atau `62...` di `PenyewaAuthService`) dan menghubungkan ke alur reset khusus penyewa.
- Manfaat & Dampak: Tautan mengarah ke `penyewa.password.request` sehingga alur reset password tetap menampilkan antarmuka dan tautan balik portal penyewa aktif.

#### Baris 124-142: Opsi ingat saya, tombol submit, dan penutup layout
```blade
                    <!-- Remember Me -->
                    <div class="flex items-center justify-between pt-1">
                        <label for="remember_me" class="inline-flex items-center cursor-pointer group">
                            <input id="remember_me" type="checkbox" name="remember" class="w-4 h-4 border-2 border-black text-black focus:ring-yellow-400 focus:ring-2 shadow-sm transition cursor-pointer" data-testid="input-remember">
                            <span class="ms-2 text-xs text-black dark:text-white font-black uppercase tracking-wider group-hover:text-yellow-600 transition">Ingat Saya</span>
                        </label>
                    </div>

                    <!-- Login Button -->
                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-penyewa-login" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                            <span>Masuk ke Dashboard Penyewa →</span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Checkbox persetujuan sesi panjang `remember` dan tombol kirim kuning menuju dashboard penyewa.
- Fungsi: Mengirim form POST ke `PenyewaLoginController::login()` yang kemudian meredirect penyewa terautentikasi ke `penyewa.dashboard` (atau URL intended jika berada di bawah `/penyewa`).
- Kegunaan: Menyelesaikan proses autentikasi manual bagi penghuni aktif kost.
- Manfaat & Dampak: Berbeda dari `reservasi-login.blade.php`, tidak ada tautan "Daftar Akun Baru" di sini karena pendaftaran akun calon penyewa dipusatkan di portal reservasi, bukan portal penghuni aktif.

**Catatan Baris Kritis**
- Baris 88-89 dan 98: Form POST ke `route('penyewa.login')` dengan `@csrf` dan `type="text" name="login"` wajib dijaga konsistensinya; mengubah `name="login"` menjadi `email` akan memutus validasi `$request->validate(['login' => ...])` di `PenyewaLoginController::login()`.
- Baris 79: Parameter `['from' => 'penyewa']` pada tombol Google OAuth menghubungkan alur Socialite dengan konteks portal penyewa.

---

## `resources/views/auth/penyewa-forgot-password.blade.php` (107 baris)

**Konteks File**
View ini dirender oleh `PenyewaPasswordResetController::showForgotPassword()` khusus saat URL yang diakses cocok dengan pola `penyewa/*`, yakni `GET /penyewa/forgot-password` (`penyewa.password.request`). Form di halaman ini menembak `POST /penyewa/forgot-password` (`penyewa.password.email`) agar sistem memverifikasi peran `penyewa` lalu mengirim tautan token reset melalui email.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Layout tamu lebar dan lencana branding penyewa
```blade
<x-guest-layout size="lg">
    @section('title', 'Lupa Kata Sandi Portal Penyewa')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black dark:border-white">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black dark:border-white">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    {{ \App\Models\Setting::get('logo_icon', '🏡') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Pembuka halaman lupa sandi portal penyewa dalam grid 12 kolom dengan lencana ikon dan teks kost dari tabel pengaturan.
- Fungsi: Mengatur judul halaman `'Lupa Kata Sandi Portal Penyewa'` dan memuat `logo_icon` serta `logo_text` lewat model `Setting`.
- Kegunaan: Menjaga identitas visual yang seragam dengan `penyewa-login.blade.php` saat penghuni berpindah ke formulir lupa kata sandi.
- Manfaat & Dampak: Menggunakan `<x-guest-layout size="lg">` membuat lebar kartu dan dukungan mode gelap selaras dengan seluruh portal auth Neo-Brutalism lainnya.

#### Baris 14-40: Penjelasan alur token reset dan footer hak cipta panel kiri
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Lupa <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Kata Sandi.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Masukkan alamat email Anda yang terdaftar pada sistem. Kami akan mengirimkan email berisi tautan token untuk mengatur ulang kata sandi Anda.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">✉️</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Tautan Reset Dikirim ke Email</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🛡️</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Proses Aman & Terenkripsi</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                © {{ date('Y') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
            </div>
        </div>
```
- Arti: Area informasi desktop yang menerangkan bahwa pemulihan akun dilakukan lewat tautan token email, ditutup baris copyright dinamis.
- Fungsi: Merender HTML statis dan mengevaluasi `date('Y')` plus `Setting::get('logo_text')` di sisi server.
- Kegunaan: Memberi arahan jelas bagi penyewa yang sebelumnya terbiasa masuk memakai nomor WhatsApp bahwa proses reset sandi tetap membutuhkan alamat email terdaftar.
- Manfaat & Dampak: Tidak memengaruhi eksekusi controller; aman disunting kapan saja jika teks bantuan ingin diperjelas.

#### Baris 42-71: Panel kanan, judul form, alert error global, dan status sesi
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white dark:bg-slate-900">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black dark:text-white uppercase tracking-tight">Lupa Kata Sandi</h2>
                    <p class="text-xs text-gray-600 dark:text-gray-400 mt-1.5 font-bold uppercase tracking-wide">Masukkan email terdaftar untuk mendapatkan tautan reset.</p>
                </div>

                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition cursor-pointer">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif

                <!-- Session Status -->
                <x-auth-session-status class="mb-4" :status="session('status')" />
```
- Arti: Kolom form di sebelah kanan dengan dukungan mode gelap, kotak alert galat yang bisa ditutup manual, dan komponen status sukses pengiriman tautan.
- Fungsi: Menampilkan seluruh pesan kesalahan validasi atau error SMTP dari `PenyewaPasswordResetController::sendResetLinkEmail()`, lalu merender banner hijau `<x-auth-session-status>` saat `session('status')` terisi.
- Kegunaan: Memberitahukan penyewa apakah email reset sudah meluncur ke kotak masuk atau gagal karena alamat tidak terdaftar sebagai penyewa.
- Manfaat & Dampak: Pemakaian komponen `<x-auth-session-status>` membuat tampilan notifikasi sukses seragam dengan portal admin (berbeda dari `auth/forgot-password.blade.php` yang menulis markup alert sukses secara manual).

#### Baris 73-88: Form kirim permintaan tautan reset dan input alamat email
```blade
                <form method="POST" action="{{ route('penyewa.password.email') }}" class="space-y-5" id="forgotForm" data-testid="form-penyewa-forgot-password">
                    @csrf

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Alamat Email</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email') }}" required autofocus placeholder="Contoh: tenant@example.com"
                                class="w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]"
                                data-testid="input-email">
                        </div>
                        <x-input-error :messages="$errors->get('email')" class="mt-1.5" />
                    </div>
```
- Arti: Form POST yang ditujukan ke rute `penyewa.password.email` dengan kolom input email, pemulihan nilai `old('email')`, dan error spesifik di bawah kolom.
- Fungsi: Mengirim payload `_token` dan `email` ke `PenyewaPasswordResetController::sendResetLinkEmail()`, yang akan menormalisasi huruf kecil dan memastikan akun tersebut berrole `penyewa` sebelum memanggil `Password::sendResetLink()`.
- Kegunaan: Menangkap alamat email penyewa untuk pembuatan token reset sandi di database.
- Manfaat & Dampak: Karena rute tujuan berada di bawah prefix `/penyewa/forgot-password`, pengujian dan pelacakan alur portal penyewa tetap terpisah rapi dari `/forgot-password` milik portal reservasi.

#### Baris 90-107: Tombol submit, tautan balik ke login penyewa, dan penutup
```blade
                    <!-- Submit Button -->
                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-penyewa-forgot-password" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                            <span>Kirim Tautan Reset →</span>
                        </button>
                    </div>

                    <!-- Back to Login Link -->
                    <div class="text-center pt-2">
                        <a href="{{ route('penyewa.login') }}" class="text-xs font-black uppercase tracking-wider text-black dark:text-yellow-400 hover:underline">
                            Kembali ke Halaman Login
                        </a>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Tombol pemicu pengiriman tautan reset dan tautan kembali ke layar login khusus penyewa aktif.
- Fungsi: Men-submit form ke server atau menavigasi langsung ke `/penyewa/login` melalui helper `route('penyewa.login')`.
- Kegunaan: Memberi alur balik yang sesuai konteks portal penghuni kost.
- Manfaat & Dampak: Atribut `data-testid="btn-submit-penyewa-forgot-password"` dipakai suite pengujian fitur agar tombol ini mudah dibedakan dari tombol serupa di halaman lupa password admin maupun reservasi.

**Catatan Baris Kritis**
- Baris 73-74: Target `route('penyewa.password.email')` beserta `@csrf` menentukan alur controller penyewa; menghilangkan `@csrf` menyebabkan penolakan 419, sedangkan mengubah `name="email"` membuat validasi backend selalu gagal.

---

## `resources/views/auth/penyewa-reset-password.blade.php` (119 baris)

**Konteks File**
File ini dipanggil oleh `PenyewaPasswordResetController::showResetPassword()` saat URL berpola `penyewa/*` (`GET /penyewa/reset-password/{token}`, bernama `penyewa.password.reset`). Controller mengirim variabel `$token` dan `$email`, lalu form menyetor kata sandi baru ke `POST /penyewa/reset-password` (`penyewa.password.update`) yang juga mereset flag `require_password_change` menjadi `false` dan mengarahkan balik ke `penyewa.login`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Layout split Neo-Brutalism dan lencana kost
```blade
<x-guest-layout size="lg">
    @section('title', 'Atur Ulang Kata Sandi Portal Penyewa')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black dark:border-white">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black dark:border-white">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    {{ \App\Models\Setting::get('logo_icon', '🏡') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Membungkus layar penetapan sandi baru portal penyewa dalam `<x-guest-layout size="lg">` dan menampilkan lencana ikon plus nama kost dari pengaturan.
- Fungsi: Mengisi section `title` dan mengambil nilai `logo_icon` serta `logo_text` dari `\App\Models\Setting::get()`.
- Kegunaan: Memberi kontinuitas tampilan ketika penyewa membuka tautan reset dari emailnya.
- Manfaat & Dampak: Menjaga tampilan konsisten antara mode terang dan mode gelap melalui pasangan kelas `border-black dark:border-white`.

#### Baris 14-40: Teks panduan sandi baru dan copyright panel kiri
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Atur Ulang <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Kata Sandi Baru.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Silakan masukkan kata sandi baru Anda yang kuat dan aman. Setelah berhasil diatur ulang, Anda dapat langsung masuk kembali ke portal penyewa.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🔒</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Kata Sandi Baru yang Aman</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🔑</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Langsung Masuk Portal Penyewa</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                © {{ date('Y') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
            </div>
        </div>
```
- Arti: Pesan pengantar di kolom hitam kiri mengenai pembuatan kata sandi baru dan catatan tahun hak cipta.
- Fungsi: Menampilkan panduan statis pada layar desktop dan mengevaluasi tahun berjalan via `date('Y')`.
- Kegunaan: Memberi keyakinan pada penghuni bahwa setelah form dikirim, ia bisa langsung memakai sandi baru untuk masuk ke portal penyewa.
- Manfaat & Dampak: Tidak berinteraksi dengan input form; perubahan salinan teks aman dari sisi fungsionalitas.

#### Baris 42-68: Panel kanan, header form, dan blok error validasi global
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white dark:bg-slate-900">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black dark:text-white uppercase tracking-tight">Atur Ulang Kata Sandi</h2>
                    <p class="text-xs text-gray-600 dark:text-gray-400 mt-1.5 font-bold uppercase tracking-wide">Buat kata sandi baru untuk mengamankan akun portal Anda.</p>
                </div>

                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition cursor-pointer">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif
```
- Arti: Pembuka kolom form sebelah kanan dengan judul "Atur Ulang Kata Sandi" serta alert kuning untuk menampilkan error validasi maupun error token.
- Fungsi: Merender daftar `$errors->all()` jika proses `PenyewaPasswordResetController::resetPassword()` gagal (seperti token tidak cocok/kedaluwarsa, konfirmasi password meleset, atau role bukan `penyewa`).
- Kegunaan: Membantu penghuni segera melihat bagian mana yang keliru tanpa harus menebak alasan gagal reset.
- Manfaat & Dampak: Tombol silang memakai `document.getElementById('alertError').remove()` sehingga alert dapat disingkirkan tanpa reload halaman.

#### Baris 70-89: Form reset penyewa, input token tersembunyi, dan input email readonly kondisional
```blade
                <form method="POST" action="{{ route('penyewa.password.update') }}" class="space-y-4" id="resetForm" data-testid="form-penyewa-reset-password">
                    @csrf

                    <!-- Password Reset Token -->
                    <input type="hidden" name="token" value="{{ $token }}">

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Alamat Email</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email', $email) }}" required 
                                {{ $email ? 'readonly' : '' }}
                                class="w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] {{ $email ? 'bg-gray-100 dark:bg-slate-800 cursor-not-allowed' : '' }}"
                                data-testid="input-email">
                        </div>
                        <x-input-error :messages="$errors->get('email')" class="mt-1.5" />
                    </div>
```
- Arti: Form POST menuju `penyewa.password.update` yang menyisipkan token reset sebagai field tersembunyi dan mengisi otomatis alamat email dari variabel `$email` kiriman controller.
- Fungsi: Mengirim `token` dan `email` bersama CSRF `_token` ke `PenyewaPasswordResetController::resetPassword()`. Bila `$email` ada di URL reset, atribut `readonly` mengunci kolom agar pengguna tidak tak sengaja mengubah emailnya, sambil tetap mengirim nilai tersebut saat submit.
- Kegunaan: Memadankan token satu kali pakai dengan akun penyewa yang bersangkutan secara akurat.
- Manfaat & Dampak: Karena rute action memakai `penyewa.password.update` (berpola `penyewa/*`), ketika reset berhasil controller otomatis mengalihkan pengguna ke `penyewa.login`, bukan `reservasi.login` (cek `PenyewaPasswordResetController` baris 143).

#### Baris 91-119: Komponen sandi baru, konfirmasi sandi, tombol simpan, dan penutup
```blade
                    <!-- Password Component -->
                    <x-auth.password-input 
                        id="password" 
                        name="password" 
                        label="Kata Sandi Baru" 
                        placeholder="••••••••"
                        autocomplete="new-password"
                    />

                    <!-- Confirm Password Component -->
                    <x-auth.password-input 
                        id="password_confirmation" 
                        name="password_confirmation" 
                        label="Konfirmasi Kata Sandi Baru" 
                        placeholder="••••••••"
                        autocomplete="new-password"
                    />

                    <!-- Submit Button -->
                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-penyewa-reset-password" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                            <span>Simpan Kata Sandi Baru →</span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Dua input kata sandi (baru dan konfirmasi) dengan toggle ikon mata dan tombol submit kuning untuk mengeksekusi penyimpanan sandi.
- Fungsi: Merender `<x-auth.password-input>` bertema default `neobrutalism` dengan `autocomplete="new-password"`, lalu mengirimkan seluruh form ke endpoint reset penyewa.
- Kegunaan: Menangkap kata sandi baru yang harus memenuhi `Rules\Password::defaults()` dan aturan `confirmed` di controller.
- Manfaat & Dampak: Apabila atribut `name="password_confirmation"` berubah, validasi `confirmed` selalu gagal meski isi kedua kolom identik.

**Catatan Baris Kritis**
- Baris 70 dan 74: Target `route('penyewa.password.update')` dan `<input type="hidden" name="token" value="{{ $token }}">` menentukan keberhasilan validasi broker token sekaligus arah redirect akhir (`penyewa.login`).
- Baris 83-85: Sama seperti versi admin, `readonly` hanya pembatas tampilan di klien, dan kelas `bg-white` ikut berdampingan dengan `bg-gray-100` saat `$email` terisi.

---

## `resources/views/auth/reservasi-login.blade.php` (143 baris)

**Konteks File**
View ini menjadi halaman masuk utama bagi calon penyewa maupun akun reservasi di `GET /reservasi/login` (`reservasi.login`), dipanggil oleh `ReservasiAuthController::showLogin()`. Rute alias `/login` juga langsung dialihkan ke sini lewat `Route::redirect('/login', '/reservasi/login')`. Sebelum merender view, controller menyimpan parameter state reservasi kamar di sesi (`storeReservationSessionState`) supaya setelah login selesai `AuthRedirectService` bisa membawa pengguna kembali ke kamar yang hendak dipesan.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Layout split dan lencana branding portal reservasi
```blade
<x-guest-layout size="lg">
    @section('title', 'Masuk Portal Reservasi')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    {{ \App\Models\Setting::get('logo_icon', '🏡') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Struktur kartu login split-screen ukuran besar dengan judul tab `'Masuk Portal Reservasi'` serta lencana nama dan ikon kost dinamis.
- Fungsi: Memuat `<x-guest-layout size="lg">` dan memanggil `Setting::get('logo_icon')` beserta `Setting::get('logo_text')`.
- Kegunaan: Menjadi pintu masuk paling sering dikunjungi oleh tamu dari halaman landing atau detail kamar saat menekan tombol booking.
- Manfaat & Dampak: Perhatikan baris 4 dan 6 hanya menuliskan `border-4 border-black` tanpa `dark:border-white` (berbeda dengan `penyewa-login.blade.php`), jadi garis pembatas terluar tetap hitam saat mode gelap aktif.

#### Baris 14-40: Informasi sistem reservasi online dan catatan hak cipta
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Sistem Reservasi <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Kamar Online.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Masuk ke portal reservasi untuk memilih kamar kost idaman Anda, melacak pembayaran Midtrans, dan mengelola pesanan Anda kapan saja.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">📶</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">WiFi Cepat & Listrik Gratis</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">💳</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Integrasi Midtrans Realtime</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                © {{ date('Y') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
            </div>
        </div>
```
- Arti: Panel promosi sisi kiri untuk calon penyewa yang menyoroti fasilitas WiFi, listrik gratis, dan pembayaran Midtrans real-time.
- Fungsi: Merender konten visual statis di desktop beserta tahun berjalan dari `date('Y')`.
- Kegunaan: Memberi konteks bahwa portal ini difokuskan untuk pemesanan kamar online dan pelacakan reservasi.
- Manfaat & Dampak: Murni dekoratif dan informatif; tidak memiliki ketergantungan pada state form atau sesi.

#### Baris 42-71: Panel kanan, judul sambutan, alert error global, dan status sesi
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white dark:bg-slate-900">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black dark:text-white uppercase tracking-tight">Selamat Datang</h2>
                    <p class="text-xs text-gray-600 dark:text-slate-300 mt-1.5 font-bold uppercase tracking-wide">Masuk untuk memesan kamar kost impian Anda secara instan.</p>
                </div>

                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif

                <!-- Session Status -->
                <x-auth-session-status class="mb-4" :status="session('status')" />
```
- Arti: Area header form sebelah kanan, kotak daftar kesalahan validasi yang bisa ditutup, serta banner status sesi dari redirect sebelumnya.
- Fungsi: Mencetak semua error dari `ReservasiAuthController::login()` lewat `$errors->all()` dan status sukses lewat `<x-auth-session-status>` (contohnya sehabis reset sandi melalui `/reset-password` yang mengarahkan ke `reservasi.login`).
- Kegunaan: Menampilkan umpan balik gagal login maupun status sukses reset password secara menonjol di bagian atas form.
- Manfaat & Dampak: Blok alert global ini menjadi satu-satunya tempat menampilkan error kolom `email`, karena di bawah input email pada baris 89-99 tidak dipasang `<x-input-error>`. Menghapus blok `@if ($errors->any())` akan membuat gagal login email tampak tanpa pesan sama sekali.

#### Baris 73-82: Tombol masuk Google OAuth portal reservasi dan pemisah
```blade
                <!-- Google Sign-in Component (Neobrutalism Theme) -->
                <div class="mb-6">
                    <x-auth.google-button :route="route('auth.google', ['from' => 'reservasi'])" text="Masuk dengan Google" theme="neobrutalism" />
                </div>

                <!-- Divider -->
                <div class="relative flex items-center justify-center my-6">
                    <span class="absolute inset-x-0 h-1 bg-black dark:bg-white"></span>
                    <span class="relative bg-white dark:bg-slate-900 px-3 text-[10px] text-black dark:text-white font-black uppercase tracking-wider">ATAU MASUK SECARA MANUAL</span>
                </div>
```
- Arti: Opsi login cepat memakai Google OAuth dengan query `?from=reservasi`, dipisahkan dari form email/password manual.
- Fungsi: Mengarahkan browser ke `/auth/google?from=reservasi` di `SocialiteController` dengan prop `theme="neobrutalism"` yang ditulis eksplisit pada `<x-auth.google-button>`.
- Kegunaan: Memangkas langkah login bagi calon penyewa baru yang ingin langsung memesan kamar memakai akun Gmail (lalu bila data WhatsApp/NIK belum lengkap, middleware `ensure.profile.complete` mengarahkannya ke `auth/complete-profile.blade.php`).
- Manfaat & Dampak: Query `from=reservasi` membedakan alur masuk Google dari jalur penyewa aktif sehingga redirect pasca-OAuth bisa disesuaikan dengan konteks pemesanan.

#### Baris 84-99: Form login manual dan input alamat email
```blade
                <!-- Manual Login Form -->
                <form method="POST" action="{{ route('reservasi.login') }}" class="space-y-5" id="loginForm" data-testid="form-reservasi-login">
                    @csrf

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Alamat Email</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email') }}" required autofocus autocomplete="username" placeholder="name@example.com"
                                class="w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]"
                                data-testid="input-reservasi-email">
                        </div>
                    </div>
```
- Arti: Form POST menuju `reservasi.login` berisi token CSRF dan kolom alamat email wajib isi.
- Fungsi: Mengirim kredensial ke `ReservasiAuthController::login()` yang membatasi query autentikasi hanya untuk `role = 'penyewa'` guna mencegah celah password oracle terhadap akun admin. Nilai `old('email')` mempertahankan ketikan email saat terjadi galat.
- Kegunaan: Jalur autentikasi manual bagi calon penyewa yang sudah pernah mendaftar akun reservasi sebelumnya.
- Manfaat & Dampak: Berbeda dengan `admin-login` dan `penyewa-login`, tidak ada `<x-input-error :messages="$errors->get('email')">` di bawah input ini; seluruh pesan kesalahan email tampil melalui kotak kuning di baris 52-68.

#### Baris 101-119: Bagian kata sandi dan tautan lupa sandi
```blade
                    <!-- Password Component (Neobrutalism Theme) -->
                    <div>
                        <div class="flex justify-between items-center mb-2">
                            <span class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white">Kata Sandi</span>
                            @if (Route::has('password.request'))
                                <a class="text-[10px] font-black uppercase tracking-wider text-black dark:text-white hover:underline" href="{{ route('password.request') }}">
                                    Lupa sandi?
                                </a>
                            @endif
                        </div>
                        <x-auth.password-input 
                            id="password" 
                            name="password" 
                            label="" 
                            placeholder="••••••••"
                            autocomplete="current-password"
                            theme="neobrutalism"
                        />
                    </div>
```
- Arti: Label kata sandi, tautan lupa sandi menuju `/forgot-password`, dan komponen input kata sandi dengan tombol tampilkan/sembunyikan.
- Fungsi: Mengecek registrasi rute `password.request` (yang ditangani `PenyewaPasswordResetController::showForgotPassword()` dan merender `auth.forgot-password`), lalu memuat `<x-auth.password-input>` bertema `neobrutalism`.
- Kegunaan: Memungkinkan pengguna reservasi yang lupa sandi memulihkan akunnya dan kembali lagi ke portal reservasi.
- Manfaat & Dampak: Rute `password.request` dipilih secara sadar (bukan `penyewa.password.request`) agar tautan "Kembali ke Halaman Login" di akhir proses lupa sandi mengarah balik ke `reservasi.login`.

#### Baris 121-143: Ingat saya, tautan daftar akun baru, tombol masuk, dan penutup
```blade
                    <!-- Remember Me & Link -->
                    <div class="flex items-center justify-between pt-1">
                        <label for="remember_me" class="inline-flex items-center cursor-pointer group">
                            <input id="remember_me" type="checkbox" name="remember" class="w-4 h-4 border-2 border-black dark:border-white text-black focus:ring-yellow-400 focus:ring-2 shadow-sm transition cursor-pointer" data-testid="input-remember">
                            <span class="ms-2 text-xs text-black dark:text-white font-black uppercase tracking-wider group-hover:text-yellow-600 dark:group-hover:text-yellow-400 transition">Ingat Saya</span>
                        </label>
                        
                        <a class="text-xs font-black uppercase tracking-wider text-black dark:text-white hover:underline" href="{{ route('reservasi.register') }}">
                            Daftar Akun Baru
                        </a>
                    </div>

                    <!-- Submit Button -->
                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-reservasi-login" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2">
                            <span>Masuk ke Akun →</span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Baris aksi bawah yang menggabungkan checkbox remember-me dengan tautan pendaftaran akun baru, ditutup tombol kuning submit login.
- Fungsi: Mengirim boolean `remember` ke `Auth::attempt()` saat submit, atau membawa pengunjung yang belum punya akun ke `GET /reservasi/register` (`reservasi.register`).
- Kegunaan: Mengubah pengunjung baru menjadi pendaftar akun reservasi dalam satu klik apabila belum memiliki akun.
- Manfaat & Dampak: Tautan langsung ke `route('reservasi.register')` menjaga parameter sesi reservasi tetap berada dalam alur `ReservasiAuthController`.

**Catatan Baris Kritis**
- Baris 85-86: `action="{{ route('reservasi.login') }}"` dan `@csrf` menjadi pintu masuk utama akun reservasi yang dilindungi `throttle:5,1` dan filter `role = 'penyewa'` di controller.
- Baris 52-68: Karena input email di baris 95 tidak dipasangi `<x-input-error>`, blok alert global ini bersifat wajib agar pesan gagal login (`auth.failed`) tetap terlihat pengguna.

---

## `resources/views/auth/reservasi-register.blade.php` (160 baris)

**Konteks File**
View ini menjadi formulir pendaftaran akun baru calon penyewa di `GET /reservasi/register` (`reservasi.register`), dirender oleh `ReservasiAuthController::showRegister()`. Rute alias `/register` juga diarahkan ke sini lewat `Route::redirect('/register', '/reservasi/register')`. Ketika pengguna mengirimkan form ke `POST /reservasi/register` (dilindungi `throttle:5,1`), controller membuat akun baru berrole `penyewa`, langsung login, lalu menyerahkan pengalihan ke `AuthRedirectService::resolvePostAuthRedirect()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Layout split registrasi dan lencana branding kost
```blade
<x-guest-layout size="lg">
    @section('title', 'Daftar Akun Reservasi')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    {{ \App\Models\Setting::get('logo_icon', '🏡') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Pembuka halaman registrasi dengan layout lebar `<x-guest-layout size="lg">`, judul `'Daftar Akun Reservasi'`, dan lencana kost berwarna kuning di sisi kiri.
- Fungsi: Menetapkan judul tab browser dan memanggil `Setting::get('logo_icon')` serta `Setting::get('logo_text')` untuk merender identitas kost.
- Kegunaan: Menyamakan nuansa halaman daftar dengan `reservasi-login.blade.php` agar tamu yang berpindah dari login ke daftar merasa tetap berada di satu alur booking.
- Manfaat & Dampak: Seperti `reservasi-login.blade.php`, border terluar hanya memakai `border-black` tanpa varian mode gelap `dark:border-white`.

#### Baris 14-40: Ringkasan manfaat pendaftaran dan footer panel kiri
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Daftar Akun <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Reservasi Baru.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Mulai perjalanan Anda dengan mendaftarkan diri. Lakukan pemesanan kamar instan, kelola profil WhatsApp, dan dapatkan tagihan transparan bulanan.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">📝</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Pemesanan Instan</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🛡️</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Keamanan Data Terjamin</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                © {{ date('Y') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
            </div>
        </div>
```
- Arti: Bagian edukasi panel hitam kiri yang memaparkan keunggulan membuat akun reservasi beserta teks hak cipta dinamis.
- Fungsi: Menampilkan teks HTML statis pada layar `lg` ke atas dan mengevaluasi tahun berjalan lewat `date('Y')`.
- Kegunaan: Mendorong tamu menyelesaikan registrasi sebelum memilih dan membayar uang muka kamar.
- Manfaat & Dampak: Tidak terikat ke validasi atau controller; bisa diubah bebas sesuai perubahan materi promosi kost.

#### Baris 42-79: Panel kanan, alert validasi global, tombol Google OAuth, dan pemisah
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-6 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black uppercase tracking-tight">Registrasi Akun</h2>
                    <p class="text-xs text-gray-600 mt-1.5 font-bold uppercase tracking-wide">Buat akun penyewa baru untuk melengkapi reservasi kamar kost.</p>
                </div>

                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif

                <!-- Google Sign-in Component -->
                <div class="mb-5">
                    <x-auth.google-button :route="route('auth.google', ['from' => 'reservasi'])" text="Daftar dengan Google" theme="neobrutalism" />
                </div>

                <!-- Divider -->
                <div class="relative flex items-center justify-center my-5">
                    <span class="absolute inset-x-0 h-1 bg-black"></span>
                    <span class="relative bg-white px-3 text-[10px] text-black font-black uppercase tracking-wider">ATAU DAFTAR SECARA MANUAL</span>
                </div>
```
- Arti: Bagian atas panel kanan yang memuat judul registrasi, kotak peringatan galat validasi, tombol daftar lewat Google OAuth, dan garis pemisah ke form manual.
- Fungsi: Menampilkan seluruh pesan kesalahan validasi dari `ReservasiAuthController::register()` (misalnya email/nomor WA duplikat atau format `no_hp` tidak cocok regex) dan menawarkan pintasan OAuth ke `/auth/google?from=reservasi`.
- Kegunaan: Memberi dua cara mendaftar (langsung lewat akun Google atau isi form manual) sekaligus merangkum semua kesalahan pengisian di bagian paling atas.
- Manfaat & Dampak: Panel kanan pada file ini sengaja memakai tema terang statis (`bg-white`, `text-black`) tanpa kelas `dark:*`, berbeda dari `admin-login` dan `penyewa-login`. Selain itu, tidak ada `<x-input-error>` pada input nama, email, dan `no_hp` di bawahnya, sehingga kotak `@if ($errors->any())` ini wajib dipertahankan agar pengguna tahu field mana yang ditolak.

#### Baris 81-122: Form registrasi manual (nama lengkap, alamat email, dan nomor WhatsApp)
```blade
                <!-- Manual Registration Form -->
                <form method="POST" action="{{ route('reservasi.register') }}" class="space-y-4" id="registerForm" data-testid="form-reservasi-register">
                    @csrf

                    <!-- Name -->
                    <div>
                        <label for="name" class="block text-[11px] font-black uppercase tracking-wider text-black mb-1.5">Nama Lengkap</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black">
                                👤
                            </span>
                            <input id="name" type="text" name="name" value="{{ old('name') }}" required autofocus placeholder="Nama Lengkap Anda"
                                class="w-full border-4 border-black bg-white focus:bg-yellow-50 pl-10 pr-4 py-3 text-xs font-bold text-black outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500"
                                data-testid="input-name">
                        </div>
                    </div>

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black mb-1.5">Alamat Email</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email') }}" required placeholder="name@example.com"
                                class="w-full border-4 border-black bg-white focus:bg-yellow-50 pl-10 pr-4 py-3 text-xs font-bold text-black outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500"
                                data-testid="input-email">
                        </div>
                    </div>

                    <!-- WhatsApp Number -->
                    <div>
                        <label for="no_hp" class="block text-[11px] font-black uppercase tracking-wider text-black mb-1.5">Nomor WhatsApp</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black">
                                📞
                            </span>
                            <input id="no_hp" type="text" name="no_hp" value="{{ old('no_hp') }}" placeholder="Contoh: 081234567890"
                                class="w-full border-4 border-black bg-white focus:bg-yellow-50 pl-10 pr-4 py-3 text-xs font-bold text-black outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500"
                                data-testid="input-no-hp">
                        </div>
                    </div>
```
- Arti: Pembuka form POST menuju `reservasi.register` disertai token CSRF serta tiga input identitas awal: nama lengkap (`name`), email (`email`), dan nomor WhatsApp (`no_hp`).
- Fungsi: Mengirim tiga field tersebut bersama password ke `ReservasiAuthController::register()`. Controller membersihkan karakter non-angka pada `no_hp`, lalu memvalidasi regex Indonesia `^(08|628|\+628)[0-9]{7,11}$` dan keunikan di tabel `users`, sebelum memetakan `$request->name` ke kolom database `nama`.
- Kegunaan: Mengumpulkan data kontak calon penyewa sejak awal pendaftaran agar notifikasi reservasi dan tagihan WhatsApp bisa langsung terhubung ke akunnya.
- Manfaat & Dampak: Perhatikan input `no_hp` di baris 118 tidak mencantumkan atribut HTML `required`, padahal di controller aturan validasinya `'no_hp' => ['required', ...]`. Akibatnya, kalau pengguna mengosongkan nomor WA dan menekan submit, form tetap terkirim ke server lalu kembali dengan error validasi alih-alih dicegat instan oleh browser.

#### Baris 124-160: Input kata sandi, konfirmasi, tautan masuk, tombol daftar, dan penutup
```blade
                    <!-- Password Component (Neobrutalism Theme) -->
                    <x-auth.password-input 
                        id="password" 
                        name="password" 
                        label="Kata Sandi" 
                        placeholder="Min. 8 karakter"
                        autocomplete="new-password"
                        theme="neobrutalism"
                    />

                    <!-- Confirm Password Component (Neobrutalism Theme) -->
                    <x-auth.password-input 
                        id="password_confirmation" 
                        name="password_confirmation" 
                        label="Konfirmasi Kata Sandi" 
                        placeholder="Ulangi kata sandi"
                        autocomplete="new-password"
                        theme="neobrutalism"
                    />

                    <div class="flex items-center justify-between pt-1">
                        <a class="text-xs font-black uppercase tracking-wider text-black hover:underline" href="{{ route('reservasi.login') }}">
                            Sudah punya akun? Masuk
                        </a>
                    </div>

                    <!-- Submit Button -->
                    <div class="pt-2">
                        <button type="submit" data-testid="btn-submit-reservasi-register" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2">
                            <span>Daftar Akun Baru →</span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Sepasang komponen kata sandi bertema `neobrutalism`, tautan balik ke login reservasi bagi pengguna lama, dan tombol kirim pendaftaran.
- Fungsi: Mengirim `password` dan `password_confirmation` untuk di-hash lewat `Hash::make()` setelah lolos `Rules\Password::defaults()`, serta menampilkan error khusus password melalui `<x-input-error>` bawaan komponen.
- Kegunaan: Menyelesaikan pendaftaran akun baru sekaligus menyediakan jalur pintas jika pengguna sadar sudah pernah mendaftar sebelumnya.
- Manfaat & Dampak: Karena `<x-auth.password-input>` memiliki kelas mode gelap (`dark:bg-slate-900 dark:text-white`) sedangkan kontainer panel kanan di baris 43 statis `bg-white`, bila pengguna mengaktifkan mode gelap input password bisa tampil gelap di atas latar putih.

**Catatan Baris Kritis**
- Baris 82-83: Form POST ke `route('reservasi.register')` dengan `@csrf` membuat akun `User` baru dan langsung mengautentikasi sesi pengguna (`Auth::login` + `session()->regenerate()`).
- Baris 118: Input `no_hp` tidak memiliki atribut `required` di sisi HTML walau controller mewajibkannya; tambahkan `required` jika ingin validasi klien konsisten dengan kolom `name` dan `email`.
- Baris 92: Nama atribut input adalah `name="name"`, bukan `nama`; controller memetakannya secara manual ke kolom `users.nama` di baris 103 `ReservasiAuthController`.

---

## `resources/views/auth/complete-profile.blade.php` (92 baris)

**Konteks File**
Halaman ini ditampilkan oleh `ProfileCompletionController::showForm()` pada rute `GET /profil/complete` (`profil.complete`) di bawah middleware `auth`. Middleware `ensure.profile.complete` mencegat pengguna yang sudah login (terutama hasil pendaftaran lewat Google OAuth atau registrasi manual yang belum mengisi NIK dan data wali) agar melengkapi nomor WhatsApp, NIK 16 digit, nama wali, dan nomor HP wali sebelum bisa bertransaksi atau membuka dashboard.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Layout tamu standar, judul halaman, dan kotak pengumuman wajib
```blade
<x-guest-layout>
    @section('title', 'Lengkapi Profil')

    <div class="mb-6 text-center lg:text-left">
        <h2 class="text-2xl font-black text-black uppercase tracking-tight">Lengkapi Profil</h2>
        <p class="text-xs text-gray-600 mt-1.5 font-bold uppercase tracking-wide">Nomor WhatsApp diperlukan untuk menerima notifikasi tagihan.</p>
    </div>

    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black text-xs font-bold uppercase tracking-wide leading-relaxed">
        {{ __('Sebelum dapat melanjutkan transaksi atau mengakses dashboard, Anda wajib melengkapi nomor WhatsApp aktif terlebih dahulu.') }}
    </div>
```
- Arti: Pembuka tampilan satu kolom berukuran ringkas (`sm:max-w-md` karena `<x-guest-layout>` tanpa prop `size="lg"`), judul "Lengkapi Profil", dan kotak kuning penjelas kewajiban isi data.
- Fungsi: Memakai `layouts/guest.blade.php` ukuran default dengan padding `p-6 sm:p-8` dan lencana kost di atas kotak, lalu menerjemahkan kalimat pengumuman lewat helper `__()`.
- Kegunaan: Memberi penjelasan singkat kepada pengguna baru (misalnya yang baru saja kembali dari login Google) kenapa ia diarahkan ke form ini sebelum masuk ke halaman reservasi atau dashboard.
- Manfaat & Dampak: Desain satu kolom yang fokus meminimalkan distraksi agar pengguna cepat menyelesaikan pengisian empat data wajib. Perhatikan teks di baris 6 dan 10 hanya menyebut nomor WhatsApp, padahal form di bawahnya juga mewajibkan NIK serta data wali.

#### Baris 13-28: Status sesi dan kotak alert validasi
```blade
    <!-- Session Status -->
    <x-auth-session-status class="mb-4" :status="session('status')" />

    <!-- Validation Block Alert -->
    @if ($errors->any())
        <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
            <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                <span>⚠️</span> Terjadi kesalahan:
            </div>
            <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                @foreach ($errors->all() as $error)
                    <li>{{ $error }}</li>
                @endforeach
            </ul>
        </div>
    @endif
```
- Arti: Komponen status sesi diikuti kotak daftar error validasi tanpa tombol tutup manual.
- Fungsi: Membaca `session('status')` jika ada pesan dari redirect, lalu mencetak seluruh error dari `ProfileCompletionRequest` (misalnya NIK bukan 16 digit, nomor WA sudah terpakai akun lain, atau nomor wali tidak valid).
- Kegunaan: Menampilkan alasan penolakan form secara terkumpul di atas kolom isian karena masing-masing input di bawah tidak memasang `<x-input-error>`.
- Manfaat & Dampak: Tanpa blok `@if ($errors->any())` ini, pengguna tidak akan mendapat petunjuk apa pun ketika validasi `ProfileCompletionRequest` gagal.

#### Baris 30-57: Form pelengkapan profil, input nomor WhatsApp, dan input NIK 16 digit
```blade
    <form method="POST" action="{{ route('profil.complete') }}" class="space-y-5" data-testid="form-complete-profile">
        @csrf

        <!-- WhatsApp Number -->
        <div>
            <label for="no_hp" class="block text-[11px] font-black uppercase tracking-wider text-black mb-1.5">Nomor WhatsApp Aktif</label>
            <div class="relative">
                <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black">
                    📞
                </span>
                <input id="no_hp" type="text" name="no_hp" value="{{ old('no_hp', auth()->user()->display_no_hp) }}" placeholder="Contoh: 081234567890" required autofocus
                    class="w-full border-4 border-black bg-white focus:bg-yellow-50 pl-10 pr-4 py-3.5 text-xs font-bold text-black outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500"
                    data-testid="input-no-hp">
            </div>
        </div>

        <!-- NIK -->
        <div>
            <label for="nik" class="block text-[11px] font-black uppercase tracking-wider text-black mb-1.5">NIK Calon Penyewa (16 Digit)</label>
            <div class="relative">
                <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black">
                    🪪
                </span>
                <input id="nik" type="text" name="nik" value="{{ old('nik', auth()->user()->nik) }}" placeholder="Contoh: 320102XXXXXXXXXX" required maxlength="16" minlength="16"
                    class="w-full border-4 border-black bg-white focus:bg-yellow-50 pl-10 pr-4 py-3.5 text-xs font-bold text-black outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500"
                    data-testid="input-nik">
            </div>
        </div>
```
- Arti: Form POST menuju `/profil/complete` yang memuat token CSRF, kolom nomor WhatsApp dengan pembersihan nomor sementara lewat accessor `display_no_hp`, dan kolom NIK tepat 16 karakter.
- Fungsi: `auth()->user()->display_no_hp` memanggil `User::getDisplayNoHpAttribute()` yang mengembalikan string kosong bila `no_hp` di database masih berawalan `temp_` (hasil akun OAuth sementara), sehingga kolom tampak bersih siap diisi. Pada input `nik`, atribut `maxlength="16"` dan `minlength="16"` menegakkan panjang 16 digit di sisi browser.
- Kegunaan: Mengambil data identitas utama calon penghuni untuk keperluan pencatatan penyewa resmi dan pengiriman notifikasi tagihan WhatsApp.
- Manfaat & Dampak: Apabila baris 40 memanggil `auth()->user()->no_hp` langsung tanpa `display_no_hp`, pengguna Google OAuth akan melihat teks aneh seperti `temp_17345...` di kotak input dan harus menghapusnya manual.

#### Baris 59-92: Input nama wali, nomor HP wali, tombol simpan, dan penutup
```blade
        <!-- Nama Wali -->
        <div>
            <label for="nama_wali" class="block text-[11px] font-black uppercase tracking-wider text-black mb-1.5">Nama Wali / Orang Tua</label>
            <div class="relative">
                <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black">
                    👤
                </span>
                <input id="nama_wali" type="text" name="nama_wali" value="{{ old('nama_wali', auth()->user()->nama_wali) }}" placeholder="Nama Wali Lengkap" required
                    class="w-full border-4 border-black bg-white focus:bg-yellow-50 pl-10 pr-4 py-3.5 text-xs font-bold text-black outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500"
                    data-testid="input-nama-wali">
            </div>
        </div>

        <!-- No HP Wali -->
        <div>
            <label for="no_wali" class="block text-[11px] font-black uppercase tracking-wider text-black mb-1.5">No HP Wali / Orang Tua</label>
            <div class="relative">
                <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black">
                    📞
                </span>
                <input id="no_wali" type="text" name="no_wali" value="{{ old('no_wali', auth()->user()->no_wali) }}" placeholder="Contoh: 081234567890" required
                    class="w-full border-4 border-black bg-white focus:bg-yellow-50 pl-10 pr-4 py-3.5 text-xs font-bold text-black outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500"
                    data-testid="input-no-wali">
            </div>
        </div>

        <!-- Submit Button -->
        <div class="pt-2">
            <button type="submit" data-testid="btn-submit-complete-profile" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2">
                <span>Simpan & Lanjutkan →</span>
            </button>
        </div>
    </form>
</x-guest-layout>
```
- Arti: Dua kolom kontak darurat wali/orang tua yang sudah terisi nilai sebelumnya (bila ada) dan tombol kuning untuk menyimpan serta melanjutkan ke halaman tujuan.
- Fungsi: Mengirim keempat field ke `ProfileCompletionController::store()`, yang menyimpannya dalam `DB::transaction()` ke tabel `users` sekaligus menyinkronkan `nik`, `nama_wali`, dan `no_wali` ke tabel `penyewas` jika relasinya sudah ada, lalu meneruskan pengguna ke `url.intended` atau rute dashboard sesuai perannya.
- Kegunaan: Memenuhi persyaratan administrasi penghuni kost (kontak darurat orang tua/wali) sehingga syarat `User::isProfileComplete()` terpenuhi.
- Manfaat & Dampak: Semua nilai awal tetap merujuk `old(..., auth()->user()->...)` agar perubahan pengguna tidak hilang saat ada satu field lain yang gagal validasi.

**Catatan Baris Kritis**
- Baris 30: `action="{{ route('profil.complete') }}"` menunjuk nama rute GET (`/profil/complete`), sedangkan rute POST sebenarnya bernama `profil.complete.store` dengan URI yang sama (`/profil/complete`). Saat ini tetap berjalan karena path URL-nya kebetulan identik, namun jika URI `profil.complete.store` kelak diubah di `routes/web.php`, form ini akan mengembalikan error 405 Method Not Allowed.
- Baris 40, 53, 66, 79: Karena view memanggil `auth()->user()->...` langsung tanpa operator null-safe (`?->`), view ini hanya aman dirender di balik middleware `auth`.

---

## `resources/views/auth/login.blade.php` (149 baris)

**Konteks File**
File ini merupakan tampilan login umum peninggalan Laravel Breeze yang sudah dipoles memakai tema Neo-Brutalism proyek. Berdasarkan `routes/web.php` baris 75 (`Route::redirect('/login', '/reservasi/login')->name('login');`), tidak ada controller aktif di `app/` yang merender view ini secara langsung karena seluruh alur login sudah dipecah ke tiga portal khusus (`admin-login`, `penyewa-login`, dan `reservasi-login`).

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Pembuka layout split dan lencana branding
```blade
<x-guest-layout size="lg">
    @section('title', 'Masuk Portal')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black dark:border-white">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black dark:border-white">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    {{ \App\Models\Setting::get('logo_icon', '🏡') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Wadah layout split 12 kolom dengan judul generik `'Masuk Portal'` dan lencana ikon plus nama kost dari `Setting`.
- Fungsi: Membungkus konten dalam `<x-guest-layout size="lg">` yang sudah mendukung border mode gelap `dark:border-white`.
- Kegunaan: Menyediakan template login cadangan yang seragam secara visual dengan portal auth lain bila suatu hari rute login tunggal diaktifkan lagi.
- Manfaat & Dampak: Menggunakan `Setting::get()` membuat tampilan tidak ketinggalan jika identitas kost diganti di database.

#### Baris 14-44: Informasi sambutan umum dan catatan hak cipta
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Kelola Reservasi & <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Tagihan Kost.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Masuk ke portal manajemen untuk mengelola reservasi kamar, mengecek tagihan bulanan, melakukan pembayaran online, dan berinteraksi langsung dengan admin.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">📶</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">WiFi Cepat & Listrik Gratis</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">💳</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Pembayaran Praktis via Midtrans</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">💬</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Chat Langsung dengan Pengelola</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                © {{ date('Y') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
            </div>
        </div>
```
- Arti: Panel kiri hitam yang menampilkan judul gabungan "Kelola Reservasi & Tagihan Kost", tiga fitur utama, serta baris hak cipta tahun berjalan.
- Fungsi: Merender konten visual statis di layar desktop bersama tahun dinamis dari PHP `date('Y')`.
- Kegunaan: Memberi deskripsi menyeluruh untuk pengguna umum tanpa membatasi ke satu peran spesifik.
- Manfaat & Dampak: Konten ini murni presentasional dan tidak menyentuh alur autentikasi.

#### Baris 46-86: Panel kanan, header form, alert error, status sesi, dan tombol Google
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white dark:bg-slate-900">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black dark:text-white uppercase tracking-tight">Selamat Datang Kembali</h2>
                    <p class="text-xs text-gray-600 dark:text-gray-400 mt-1.5 font-bold uppercase tracking-wide">Masuk untuk mengelola reservasi dan tagihan Anda.</p>
                </div>

                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition cursor-pointer">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif

                <!-- Session Status -->
                <x-auth-session-status class="mb-4" :status="session('status')" />

                <!-- Google Sign-in Component (Neobrutalism Theme) -->
                <div class="mb-6">
                    <x-auth.google-button :route="route('auth.google')" text="Masuk dengan Google" />
                </div>

                <!-- Divider -->
                <div class="relative flex items-center justify-center my-6">
                    <span class="absolute inset-x-0 h-1 bg-black dark:bg-white"></span>
                    <span class="relative bg-white dark:bg-slate-900 px-3 text-[10px] text-black dark:text-white font-black uppercase tracking-wider">ATAU MASUK SECARA MANUAL</span>
                </div>
```
- Arti: Kepala form login umum, alert galat global yang bisa ditutup, status sesi, tombol masuk Google tanpa parameter query `from`, dan pemisah menuju form manual.
- Fungsi: Menampilkan daftar error validasi, flash status, dan tautan langsung ke `/auth/google` lewat `<x-auth.google-button>`.
- Kegunaan: Memberi alternatif login Google maupun umpan balik status bila view ini dipakai dalam pengujian atau rute kustom.
- Manfaat & Dampak: Tidak adanya parameter `['from' => ...]` di `route('auth.google')` membuat `SocialiteController` jatuh ke perilaku default tanpa tahu asal portalnya.

#### Baris 88-123: Form login ke rute `login`, input email, dan komponen kata sandi
```blade
                <!-- Manual Login Form -->
                <form method="POST" action="{{ route('login') }}" class="space-y-5" id="loginForm" data-testid="form-login">
                    @csrf

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Alamat Email</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email') }}" required autofocus autocomplete="username" placeholder="name@example.com"
                                class="w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]"
                                data-testid="input-email">
                        </div>
                        <x-input-error :messages="$errors->get('email')" class="mt-1.5" />
                    </div>

                    <!-- Password Component -->
                    <div>
                        <div class="flex justify-between items-center mb-2">
                            <span class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white">Kata Sandi</span>
                            @if (Route::has('password.request'))
                                <a class="text-[10px] font-black uppercase tracking-wider text-black dark:text-yellow-400 hover:underline" href="{{ route('password.request') }}">
                                    Lupa sandi?
                                </a>
                            @endif
                        </div>
                        <x-auth.password-input 
                            id="password" 
                            name="password" 
                            label="" 
                            placeholder="••••••••"
                            autocomplete="current-password"
                        />
                    </div>
```
- Arti: Form login standar Breeze dengan input email ber-`<x-input-error>`, tautan lupa sandi kondisional `password.request`, dan komponen input kata sandi.
- Fungsi: Menyiapkan pengiriman POST ke `route('login')` beserta token CSRF, memulihkan input lewat `old('email')`, dan merender input password dengan toggle visibilitas Alpine.
- Kegunaan: Struktur dasar form login standar Laravel yang tetap terjaga kompatibilitasnya dengan komponen UI proyek.
- Manfaat & Dampak: Karena `routes/web.php` saat ini mendaftarkan `login` sebagai `Route::redirect('/login', '/reservasi/login')`, pengiriman `POST /login` dari view ini tidak akan diproses oleh controller login mana pun melainkan memicu redirect 302 (atau 405 bila diubah ke `Route::get`).

#### Baris 125-149: Checkbox ingat saya, tautan daftar kondisional, tombol submit, dan penutup
```blade
                    <!-- Remember Me & Link -->
                    <div class="flex items-center justify-between pt-1">
                        <label for="remember_me" class="inline-flex items-center cursor-pointer group">
                            <input id="remember_me" type="checkbox" name="remember" class="w-4 h-4 border-2 border-black text-black focus:ring-yellow-400 focus:ring-2 shadow-sm transition cursor-pointer" data-testid="input-remember">
                            <span class="ms-2 text-xs text-black dark:text-white font-black uppercase tracking-wider group-hover:text-yellow-600 transition">Ingat Saya</span>
                        </label>
                        
                        @if (Route::has('register'))
                            <a class="text-xs font-black uppercase tracking-wider text-black dark:text-yellow-400 hover:underline" href="{{ route('register') }}">
                                Daftar Akun Baru
                            </a>
                        @endif
                    </div>

                    <!-- Submit Button -->
                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-login" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                            <span>Masuk ke Portal →</span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Opsi centang `remember`, tautan daftar akun baru yang dibungkus pengecekan `Route::has('register')`, dan tombol submit utama.
- Fungsi: Mengecek apakah rute `register` tersedia sebelum menampilkan tautan pendaftaran, lalu mengirimkan form ketika tombol kuning ditekan.
- Kegunaan: Melengkapi navigasi antar-halaman login dan registrasi standar.
- Manfaat & Dampak: Catatan teknis di level model `User` (`app/Models/User.php` baris 108-121): method `getRememberToken()` dan `setRememberToken()` sengaja dinonaktifkan karena tabel `users` tidak mempunyai kolom `remember_token`, sehingga checkbox `remember` di view ini maupun view login lainnya tidak menyimpan token persisten di database.

**Catatan Baris Kritis**
- Baris 89: `action="{{ route('login') }}"` menunjuk rute redirect `/login` -> `/reservasi/login` di `routes/web.php`. File ini saat ini berstatus legacy/tidak dirender oleh controller aktif; jika suatu saat diaktifkan kembali, rute `POST /login` wajib didaftarkan ke controller autentikasi sungguhan.

---

## `resources/views/auth/register.blade.php` (150 baris)

**Konteks File**
Serupa dengan `auth/login.blade.php`, view ini adalah halaman registrasi generik warisan Laravel Breeze yang telah disesuaikan gayanya ke Neo-Brutalism. Di `routes/web.php` baris 76 (`Route::redirect('/register', '/reservasi/register')->name('register');`), pengunjung langsung diarahkan ke `auth/reservasi-register.blade.php`, sehingga file ini tidak dipanggil oleh controller aktif mana pun saat ini.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Pembuka layout split dan lencana branding
```blade
<x-guest-layout size="lg">
    @section('title', 'Daftar Akun')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black dark:border-white">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black dark:border-white">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    {{ \App\Models\Setting::get('logo_icon', '🏡') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Struktur dasar dua kolom berukuran besar dengan judul `'Daftar Akun'` dan lencana kost dinamis di pojok kiri atas.
- Fungsi: Menetapkan judul tab halaman dan memuat ikon serta teks logo dari tabel `settings`.
- Kegunaan: Menjaga konsistensi visual seluruh file di folder `resources/views/auth/`.
- Manfaat & Dampak: Sudah mendukung border terang saat mode gelap (`dark:border-white`), lebih lengkap daripada `reservasi-register.blade.php` yang belum menyertakan kelas `dark:*`.

#### Baris 14-44: Informasi sambutan registrasi dan catatan hak cipta panel kiri
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Bergabung <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Bersama Kami.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Daftar akun sekarang untuk mulai memesan kamar kost. Akses penuh ke booking online instan, riwayat tagihan, serta notifikasi WhatsApp real-time.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">📝</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Proses Booking Cepat & Instan</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🔔</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Notifikasi WA & Email Tagihan</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🛡️</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Sistem Keamanan Data Terjaga</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                © {{ date('Y') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
            </div>
        </div>
```
- Arti: Konten panel hitam kiri berisi ajakan bergabung, tiga keunggulan layanan kost, dan footer hak cipta otomatis.
- Fungsi: Merender markup statis pada desktop (`lg:flex`) ditambah tahun dinamis dari PHP `date('Y')`.
- Kegunaan: Memberi gambaran manfaat akun kepada calon pendaftar baru.
- Manfaat & Dampak: Tidak memiliki pengaruh terhadap pengiriman data form.

#### Baris 46-83: Panel kanan, alert error validasi, tombol Google OAuth, dan garis pemisah
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white dark:bg-slate-900">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black dark:text-white uppercase tracking-tight">Daftar Akun Baru</h2>
                    <p class="text-xs text-gray-600 dark:text-gray-400 mt-1.5 font-bold uppercase tracking-wide">Buat akun untuk melakukan reservasi kamar kost.</p>
                </div>

                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition cursor-pointer">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif

                <!-- Google OAuth Component -->
                <div class="mb-6">
                    <x-auth.google-button :route="route('auth.google')" text="Daftar dengan Google" />
                </div>

                <!-- Divider -->
                <div class="relative flex items-center justify-center my-6">
                    <span class="absolute inset-x-0 h-1 bg-black dark:bg-white"></span>
                    <span class="relative bg-white dark:bg-slate-900 px-3 text-[10px] text-black dark:text-white font-black uppercase tracking-wider">ATAU DAFTAR MANUAL</span>
                </div>
```
- Arti: Header form pendaftaran yang mendukung mode gelap, alert galat validasi, tombol daftar dengan Google, serta garis pemisah ke form manual.
- Fungsi: Mengecek `$errors->any()` untuk mencetak daftar kesalahan dan merender tautan OAuth ke `/auth/google` lewat `<x-auth.google-button>`.
- Kegunaan: Memberi opsi pendaftaran cepat Google sekaligus tampilan galat yang mudah dibaca di atas form.
- Manfaat & Dampak: Berbeda dari `reservasi-register.blade.php`, komponen Google di sini tidak mengirim query `?from=reservasi`.

#### Baris 85-114: Form registrasi standar dengan kolom nama lengkap dan email
```blade
                <form method="POST" action="{{ route('register') }}" class="space-y-4" id="registerForm" data-testid="form-register">
                    @csrf

                    <!-- Name -->
                    <div>
                        <label for="name" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Nama Lengkap</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                👤
                            </span>
                            <input id="name" type="text" name="name" value="{{ old('name') }}" required autofocus autocomplete="name" placeholder="Nama Lengkap Anda"
                                class="w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]"
                                data-testid="input-name">
                        </div>
                        <x-input-error :messages="$errors->get('name')" class="mt-1.5" />
                    </div>

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Alamat Email</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email') }}" required autocomplete="username" placeholder="name@example.com"
                                class="w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]"
                                data-testid="input-email">
                        </div>
                        <x-input-error :messages="$errors->get('email')" class="mt-1.5" />
                    </div>
```
- Arti: Pembuka form POST menuju `route('register')` berisi `@csrf`, kolom `name`, dan kolom `email`, masing-masing dilengkapi `<x-input-error>` dan dukungan `autocomplete`.
- Fungsi: Mengirim data nama dan email dengan pemulihan input `old()` bila validasi gagal.
- Kegunaan: Mengikuti skema registrasi dasar Breeze (hanya nama, email, dan kata sandi, tanpa kolom `no_hp` seperti di `reservasi-register.blade.php`).
- Manfaat & Dampak: Karena kolom `no_hp` tidak tersedia di sini, bila form ini pernah disambungkan ke `ReservasiAuthController::register()`, request selalu gagal pada aturan validasi `'no_hp' => ['required', ...]`.

#### Baris 116-150: Input password, konfirmasi, tautan masuk, tombol daftar, dan penutup
```blade
                    <!-- Password Component -->
                    <x-auth.password-input 
                        id="password" 
                        name="password" 
                        label="Kata Sandi" 
                        placeholder="Min. 8 karakter"
                        autocomplete="new-password"
                    />

                    <!-- Confirm Password Component -->
                    <x-auth.password-input 
                        id="password_confirmation" 
                        name="password_confirmation" 
                        label="Konfirmasi Kata Sandi" 
                        placeholder="Ulangi kata sandi"
                        autocomplete="new-password"
                    />

                    <div class="flex items-center justify-between pt-1">
                        <a class="text-xs font-black uppercase tracking-wider text-black dark:text-yellow-400 hover:underline" href="{{ route('login') }}">
                            Sudah punya akun? Masuk
                        </a>
                    </div>

                    <!-- Register Button -->
                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-register" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                            <span>Daftar Akun Sekarang →</span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Dua komponen input sandi (baru dan konfirmasi), tautan balik menuju `route('login')`, dan tombol submit pendaftaran.
- Fungsi: Merender `<x-auth.password-input>` bertema bawaan `neobrutalism`, menautkan rute alias `login` (yang meredirect ke `/reservasi/login`), dan mengirim form lewat tombol submit.
- Kegunaan: Menutup form registrasi standar Breeze yang seragam dengan seluruh komponen autentikasi proyek.
- Manfaat & Dampak: Sama dengan `auth/login.blade.php`, view ini sekarang bersifat tidak aktif di alur produksi karena `/register` hanya berupa `Route::redirect`.

**Catatan Baris Kritis**
- Baris 85: `action="{{ route('register') }}"` mengarah ke rute redirect `/register` -> `/reservasi/register` tanpa handler POST aktif, dan form tidak menyediakan field `no_hp` yang diwajibkan sistem registrasi reservasi saat ini.

---

## `resources/views/auth/forgot-password.blade.php` (118 baris)

**Konteks File**
Halaman ini dipanggil oleh `PenyewaPasswordResetController::showForgotPassword()` ketika pengguna mengakses `GET /forgot-password` (`password.request`), yaitu rute yang ditautkan dari `auth/reservasi-login.blade.php` (bukan prefix `penyewa/*`). Permintaan reset dikirim ke `POST /forgot-password` (`password.email`) untuk memverifikasi akun berrole `penyewa` dan mengirim tautan token pemulihan sandi via email.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Layout split lupa sandi reservasi dan lencana kost
```blade
<x-guest-layout size="lg">
    @section('title', 'Lupa Kata Sandi')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    {{ \App\Models\Setting::get('logo_icon', '🏡') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Pembuka kartu dua kolom ukuran besar dengan judul `'Lupa Kata Sandi'` dan lencana ikon beserta nama kost dari pengaturan.
- Fungsi: Memuat layout tamu lebar dan membaca `logo_icon` serta `logo_text` lewat `\App\Models\Setting::get()`.
- Kegunaan: Memberi kesatuan tampilan dengan `reservasi-login.blade.php` saat calon penyewa lupa kata sandi akun reservasinya.
- Manfaat & Dampak: Sama seperti `reservasi-login` dan `reservasi-register`, border kontainer dan panel kanan file ini disusun untuk mode terang tanpa varian `dark:*`.

#### Baris 14-40: Penjelasan reset akun reservasi dan catatan hak cipta panel kiri
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Lupa <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Kata Sandi.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Masukkan alamat email Anda dan kami akan mengirimkan email berisi tautan pengaturan ulang kata sandi baru untuk akun Reservasi Anda.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">✉️</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Tautan Reset Aman</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🛡️</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Proses Cepat & Otomatis</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                © {{ date('Y') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
            </div>
        </div>
```
- Arti: Teks panduan di panel kiri yang menyebut spesifik "akun Reservasi Anda", dua poin keunggulan, dan footer tahun berjalan.
- Fungsi: Menampilkan informasi statis di viewport desktop (`lg:flex`) ditambah evaluasi `date('Y')`.
- Kegunaan: Memperjelas kepada pengguna bahwa tautan reset ini memang untuk akun reservasi kamar yang tadi ia gunakan saat mencoba masuk.
- Manfaat & Dampak: Perubahan salinan teks di blok ini tidak memengaruhi jalannya controller.

#### Baris 42-83: Panel kanan, alert error global, dan alert sukses status sesi kustom
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black uppercase tracking-tight">Lupa Sandi</h2>
                    <p class="text-xs text-gray-600 mt-1.5 font-bold uppercase tracking-wide">Masukkan email terdaftar untuk mendapatkan tautan reset.</p>
                </div>

                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif

                <!-- Session Status (Email reset sent success) -->
                @if (session('status'))
                    <div class="mb-6 p-4 bg-green-100 border-4 border-black text-black relative" id="alertSuccess">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-1">
                            <span>🎉</span> Sukses!
                        </div>
                        <p class="text-xs font-bold">{{ session('status') }}</p>
                        <button type="button" onclick="document.getElementById('alertSuccess').remove()" class="absolute top-3 right-3 text-black hover:text-green-800 transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif
```
- Arti: Header form di sisi kanan yang diikuti dua kotak alert kondisional: kotak kuning untuk daftar error dan kotak hijau kustom `alertSuccess` yang bisa ditutup manual ketika email reset berhasil dikirim.
- Fungsi: Mengecek `$errors->any()` untuk kegagalan validasi/SMTP dan `session('status')` untuk umpan balik sukses pengiriman email dari `PenyewaPasswordResetController::sendResetLinkEmail()`. Kedua alert memakai escaping Blade `{{ ... }}` dan tombol dismiss inline `.remove()`.
- Kegunaan: Memberi konfirmasi visual yang lebih lega dibanding komponen `<x-auth-session-status>` saat tautan reset sudah meluncur ke email calon penyewa.
- Manfaat & Dampak: Karena blok sukses ditulis manual di sini alih-alih memakai `<x-auth-session-status>`, bila gaya notifikasi status di komponen global diubah, kotak di baris 71-83 harus ikut disesuaikan secara terpisah.

#### Baris 85-118: Form kirim tautan reset, input email, tombol kirim, dan tautan kembali ke login reservasi
```blade
                <form method="POST" action="{{ route('password.email') }}" class="space-y-5" data-testid="form-forgot-password">
                    @csrf

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black mb-2">Alamat Email</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email') }}" required autofocus placeholder="name@example.com"
                                class="w-full border-4 border-black bg-white focus:bg-yellow-50 pl-10 pr-4 py-3.5 text-xs font-bold text-black outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500"
                                data-testid="input-email">
                        </div>
                        <x-input-error :messages="$errors->get('email')" class="mt-1.5" />
                    </div>

                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-forgot-password" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2">
                            <span>Kirim Tautan Reset →</span>
                        </button>
                    </div>

                    <!-- Back to Login Link -->
                    <div class="text-center pt-2">
                        <a href="{{ route('reservasi.login') }}" class="text-xs font-black uppercase tracking-wider text-black hover:underline">
                            Kembali ke Halaman Login
                        </a>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Form POST menuju `route('password.email')` yang meminta satu kolom email, tombol kirim tautan reset, dan tautan balik langsung ke portal login reservasi.
- Fungsi: Mengirim `_token` dan `email` ke `PenyewaPasswordResetController::sendResetLinkEmail()`, memulihkan ketikan lewat `old('email')` saat error, menampilkan error spesifik email lewat `<x-input-error>`, dan menyediakan navigasi balik ke `reservasi.login`.
- Kegunaan: Memproses permintaan pemulihan kata sandi bagi pengguna portal reservasi.
- Manfaat & Dampak: Mengarahkan tautan balik secara tegas ke `reservasi.login` menjaga pengguna tidak terlempar ke portal penyewa aktif yang memblokir akun belum berstatus penghuni resmi.

**Catatan Baris Kritis**
- Baris 85-86: `action="{{ route('password.email') }}"` dan `@csrf` menjadi jalur pengiriman email reset untuk akun reservasi; controller di belakangnya hanya mengizinkan `role === 'penyewa'`, sehingga email admin yang dicoba di halaman ini akan ditolak.

---

## `resources/views/auth/reset-password.blade.php` (118 baris)

**Konteks File**
View ini dirender oleh `PenyewaPasswordResetController::showResetPassword()` saat URL yang diakses tidak memakai awalan `penyewa/*`, yakni `GET /reset-password/{token}` (`password.reset`). Form di sini mengirim kata sandi baru ke `POST /reset-password` (`password.store`) dan setelah sukses controller mengarahkan pengguna kembali ke `reservasi.login`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Layout split reset password dan lencana kost
```blade
<x-guest-layout size="lg">
    @section('title', 'Atur Ulang Kata Sandi')

    <div class="grid grid-cols-12 min-h-[600px] w-full rounded-none overflow-hidden border-4 border-black dark:border-white">
        <!-- Left panel: Split Design (Solid Black & Yellow accents) -->
        <div class="col-span-12 lg:col-span-5 hidden lg:flex flex-col justify-between p-10 bg-black text-white relative overflow-hidden border-r-4 border-black dark:border-white">
            <!-- Branding Header -->
            <div class="flex items-center gap-3 relative z-10">
                <div class="px-3.5 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-xs shadow-[2px_2px_0px_0px_#000000]">
                    {{ \App\Models\Setting::get('logo_icon', '🏡') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
                </div>
            </div>
```
- Arti: Pembuka tampilan reset kata sandi dua kolom yang mendukung mode terang maupun gelap lengkap dengan lencana kost dari `Setting`.
- Fungsi: Menetapkan judul tab `'Atur Ulang Kata Sandi'` dan mengambil `logo_icon` serta `logo_text` secara dinamis.
- Kegunaan: Memberi tampilan halaman tujuan saat pengguna mengeklik tautan pemulihan sandi dari email.
- Manfaat & Dampak: Sudah memakai `border-black dark:border-white` sehingga konsisten jika pengguna mengakses halaman dalam mode gelap.

#### Baris 14-40: Informasi panduan sandi baru akun reservasi dan copyright
```blade
            <!-- Welcoming Info -->
            <div class="my-auto space-y-6 relative z-10">
                <h1 class="text-3xl sm:text-4xl font-black leading-none tracking-tight text-white uppercase font-sans">
                    Atur Ulang <br>
                    <span class="bg-yellow-400 text-black px-2 py-1 inline-block -rotate-1 border-2 border-black mt-2">Kata Sandi.</span>
                </h1>
                <p class="text-xs text-gray-300 leading-relaxed font-bold">
                    Masukkan kata sandi baru Anda untuk memulihkan akses ke akun Reservasi Anda.
                </p>
                
                <div class="space-y-4 pt-2">
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🔒</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Kata Sandi Baru yang Kuat</span>
                    </div>
                    <div class="flex items-center gap-3.5">
                        <span class="text-lg">🛡️</span>
                        <span class="text-xs font-black uppercase tracking-wider text-yellow-400">Proteksi Keamanan Berlapis</span>
                    </div>
                </div>
            </div>

            <!-- Footer Notes -->
            <div class="text-[10px] text-gray-500 font-black tracking-widest uppercase">
                © {{ date('Y') }} {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}
            </div>
        </div>
```
- Arti: Panel kiri hitam yang menegaskan proses pemulihan akses akun reservasi, dua highlight keamanan, dan baris copyright tahun berjalan.
- Fungsi: Merender konten edukasi desktop serta tahun server via `date('Y')`.
- Kegunaan: Membantu pengguna membedakan alur reset akun reservasi dari portal admin.
- Manfaat & Dampak: Tidak berinteraksi dengan data form.

#### Baris 42-68: Panel kanan, header form, dan blok alert error global
```blade
        <!-- Right panel: Form -->
        <div class="col-span-12 lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-white dark:bg-slate-900">
            <div class="w-full max-w-md mx-auto">
                <!-- Form Header -->
                <div class="mb-8 text-center lg:text-left">
                    <h2 class="text-3xl font-black text-black dark:text-white uppercase tracking-tight">Atur Ulang Sandi</h2>
                    <p class="text-xs text-gray-600 dark:text-gray-400 mt-1.5 font-bold uppercase tracking-wide">Masukkan email dan kata sandi baru Anda.</p>
                </div>

                <!-- Global Validation Block Alert -->
                @if ($errors->any())
                    <div class="mb-6 p-4 bg-yellow-100 border-4 border-black text-black relative" id="alertError">
                        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                            <span>⚠️</span> Terjadi kesalahan:
                        </div>
                        <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </ul>
                        <button type="button" onclick="document.getElementById('alertError').remove()" class="absolute top-3 right-3 text-black hover:text-red-600 transition cursor-pointer">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>
                @endif
```
- Arti: Bagian kepala form kanan beserta kotak kuning penampung seluruh pesan error validasi atau kegagalan token.
- Fungsi: Mengecek `$errors->any()`, menampilkan semua pesan dari session error bag secara aman lewat `{{ $error }}`, dan mengizinkan alert ditutup lewat `remove()`.
- Kegunaan: Memberi info jelas jika token sudah kedaluwarsa, tidak cocok dengan email, atau sandi baru tidak memenuhi ketentuan panjang minimal.
- Manfaat & Dampak: Menjaga error token yang tidak punya input kasat mata tetap terlihat pengguna di atas form.

#### Baris 70-89: Form reset menuju `password.store`, pengambilan token dan email langsung dari `request()`
```blade
                <form method="POST" action="{{ route('password.store') }}" class="space-y-5" data-testid="form-reset-password">
                    @csrf

                    <!-- Password Reset Token -->
                    <input type="hidden" name="token" value="{{ request()->route('token') }}">

                    <!-- Email Address -->
                    <div>
                        <label for="email" class="block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2">Alamat Email</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-black dark:text-white">
                                ✉️
                            </span>
                            <input id="email" type="email" name="email" value="{{ old('email', request()->email) }}" required autofocus placeholder="name@example.com"
                                {{ request()->has('email') ? 'readonly' : '' }}
                                class="w-full border-4 border-black dark:border-white pl-10 pr-4 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] {{ request()->has('email') ? 'bg-gray-100 dark:bg-slate-800 cursor-not-allowed' : 'bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800' }}"
                                data-testid="input-email">
                        </div>
                        <x-input-error :messages="$errors->get('email')" class="mt-1.5" />
                    </div>
```
- Arti: Form POST ke `password.store` yang mengambil parameter `{token}` dari route dan `?email=` dari query string melalui helper `request()`, serta mengunci input email dengan `readonly` jika query `email` tersedia.
- Fungsi: Berbeda dari `admin-reset-password` dan `penyewa-reset-password` yang mengandalkan variabel `$token` dan `$email` kiriman controller, view ini membaca langsung `request()->route('token')` dan `request()->email`. Ternary class di baris 85 juga lebih rapi karena memilih salah satu antara `bg-gray-100 dark:bg-slate-800 cursor-not-allowed` atau `bg-white dark:bg-slate-900 ...` tanpa bentrok kelas ganda `bg-white` + `bg-gray-100`.
- Kegunaan: Mengirim pasangan token dan email yang dibutuhkan `Password::reset()` di `PenyewaPasswordResetController::resetPassword()`.
- Manfaat & Dampak: Karena membaca `request()->route('token')` secara langsung, jika nama parameter rute `{token}` di `routes/web.php` diubah, nilai hidden input akan kosong walau controller mengirim variabel `$token`.

#### Baris 91-118: Dua komponen kata sandi, tombol perbarui, dan penutup layout
```blade
                    <!-- Password Component -->
                    <x-auth.password-input 
                        id="password" 
                        name="password" 
                        label="Kata Sandi Baru" 
                        placeholder="••••••••"
                        autocomplete="new-password"
                    />

                    <!-- Confirm Password Component -->
                    <x-auth.password-input 
                        id="password_confirmation" 
                        name="password_confirmation" 
                        label="Konfirmasi Kata Sandi Baru" 
                        placeholder="••••••••"
                        autocomplete="new-password"
                    />

                    <div class="pt-3">
                        <button type="submit" data-testid="btn-submit-reset-password" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-3.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                            <span>Perbarui Kata Sandi →</span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</x-guest-layout>
```
- Arti: Kolom kata sandi baru dan konfirmasinya memakai komponen reusable, disusul tombol submit kuning "Perbarui Kata Sandi".
- Fungsi: Mengirimkan password baru untuk divalidasi (`confirmed`, `Rules\Password::defaults()`), di-hash ke database, dan menonaktifkan `require_password_change`, sebelum pengguna dialihkan ke `reservasi.login`.
- Kegunaan: Menyelesaikan pemulihan kata sandi akun reservasi.
- Manfaat & Dampak: Pemakaian `<x-auth.password-input>` sudah otomatis menyertakan toggle intip sandi dan pesan error per field, sehingga pengguna langsung melihat jika konfirmasi tidak sama.

**Catatan Baris Kritis**
- Baris 70 dan 74: Target `route('password.store')` (di luar prefix `penyewa/*`) menentukan controller akan meredirect ke `reservasi.login` seusai reset berhasil; sedangkan `request()->route('token')` terikat erat pada nama parameter `{token}` di definisi rute `GET /reset-password/{token}`.
- Baris 84: Jika seseorang membuka `/reset-password/{token}?email=` (parameter `email` ada tapi kosong), `request()->has('email')` tetap mengembalikan `true` sehingga input terkunci `readonly` dalam keadaan kosong dan pengguna tidak bisa mengetik emailnya.

---

## `resources/views/auth/confirm-password.blade.php` (31 baris)

**Konteks File**
View ringkas ini dipanggil oleh `ConfirmablePasswordController::show()` pada rute `GET /confirm-password` (`password.confirm`, berada dalam grup middleware `auth`). Halaman ini muncul ketika pengguna terautentikasi mengakses rute yang dilindungi middleware `password.confirm`, lalu `ConfirmablePasswordController::store()` memverifikasi ulang kata sandinya sebelum menyimpan timestamp `auth.password_confirmed_at` ke sesi dan mengembalikannya ke URL intended.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Layout tamu ringkas dan banner peringatan area terproteksi
```blade
<x-guest-layout>
    @section('title', 'Konfirmasi Kata Sandi')

    <div class="mb-6 p-4 bg-yellow-100 dark:bg-yellow-900/30 border-4 border-black dark:border-white text-black dark:text-white">
        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-1">
            <span>🔒</span> Area Terproteksi
        </div>
        <p class="text-xs font-bold leading-relaxed">
            {{ __('Ini adalah area terproteksi sistem. Harap konfirmasi kata sandi Anda sebelum melanjutkan.') }}
        </p>
    </div>
```
- Arti: Membungkus layar konfirmasi sandi dalam layout tamu ukuran standar (`sm:max-w-md`), menetapkan judul halaman, dan menampilkan kotak pengumuman kuning berikon gembok.
- Fungsi: Merender pesan penjelasan keamanan yang sudah dibungkus helper lokalisasi `__('...')` dan mendukung mode gelap (`dark:bg-yellow-900/30`).
- Kegunaan: Memberi konteks kepada admin atau penyewa yang sudah login mengapa sistem kembali meminta kata sandi sebelum membuka aksi sensitif.
- Manfaat & Dampak: Desain ringkas tanpa panel split cocok untuk dialog verifikasi cepat yang hanya memiliki satu kolom input.

#### Baris 13-31: Form konfirmasi kata sandi dan tombol submit
```blade
    <form method="POST" action="{{ route('password.confirm') }}" class="space-y-4" data-testid="form-confirm-password">
        @csrf

        <!-- Password Component -->
        <x-auth.password-input 
            id="password" 
            name="password" 
            label="Kata Sandi" 
            placeholder="••••••••"
            autocomplete="current-password"
        />

        <div class="pt-2">
            <button type="submit" data-testid="btn-submit-confirm-password" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-3 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                <span>{{ __('Konfirmasi Kata Sandi →') }}</span>
            </button>
        </div>
    </form>
</x-guest-layout>
```
- Arti: Form POST yang mengirim kata sandi aktif pengguna ke rute `password.confirm` disertai token CSRF dan tombol kirim.
- Fungsi: `ConfirmablePasswordController::store()` memvalidasi pasangan `$request->user()->email` dan `$request->password` memakai `Auth::guard('web')->validate()`. Jika salah, `ValidationException` mengembalikan error pada key `'password'` yang otomatis ditangkap oleh `<x-input-error>` di dalam `<x-auth.password-input>`. Jika benar, sesi mencatat `auth.password_confirmed_at` lalu meredirect ke `intended` (dengan fallback `admin.dashboard` atau `penyewa.dashboard`).
- Kegunaan: Menambah lapisan verifikasi ulang sebelum tindakan sensitif meski pengguna masih memiliki sesi login aktif di browser.
- Manfaat & Dampak: Atribut `name="password"` wajib persis agar cocok dengan `$request->password` dan kunci error `'password'` pada controller.

**Catatan Baris Kritis**
- Baris 13-14: Form POST ke `route('password.confirm')` dengan `@csrf` terhubung langsung ke gerbang verifikasi ulang sesi (`auth.password_confirmed_at`); perubahan pada `name="password"` atau penghapusan `@csrf` akan memblokir seluruh pengguna masuk ke rute ber-middleware `password.confirm`.

---

## `resources/views/auth/verify-email.blade.php` (41 baris)

**Konteks File**
Halaman ini dirender oleh invokable controller `EmailVerificationPromptController::__invoke()` di `GET /verify-email` (`verification.notice`, middleware `auth`) apabila pengguna belum memverifikasi alamat emailnya (`!$request->user()->hasVerifiedEmail()`). Di dalamnya ada dua aksi terpisah: meminta pengiriman ulang email verifikasi (`verification.send`, dibatasi `throttle:6,1`) dan keluar dari sesi (`logout`).

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Layout tamu standar dan banner instruksi verifikasi email
```blade
<x-guest-layout>
    @section('title', 'Verifikasi Email')

    <div class="mb-6 p-4 bg-yellow-100 dark:bg-yellow-900/30 border-4 border-black dark:border-white text-black dark:text-white">
        <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-1">
            <span>✉️</span> Verifikasi Email
        </div>
        <p class="text-xs font-bold leading-relaxed">
            {{ __('Terima kasih telah mendaftar! Sebelum memulai, mohon verifikasi alamat email Anda dengan mengklik tautan yang baru saja kami kirimkan ke email Anda. Jika Anda tidak menerima email tersebut, kami dengan senang hati akan mengirimkan ulang.') }}
        </p>
    </div>
```
- Arti: Wadah layout tamu ukuran standar dengan kotak instruksi kuning yang menjelaskan langkah mengeklik tautan verifikasi di kotak masuk email.
- Fungsi: Menyisipkan title `'Verifikasi Email'` ke layout dan mencetak kalimat instruksi melalui helper `__()`.
- Kegunaan: Memberi arahan jelas kepada pengguna baru ketika fitur verifikasi email (`verified` middleware / `MustVerifyEmail`) diaktifkan.
- Manfaat & Dampak: Mendukung mode gelap (`dark:bg-yellow-900/30 dark:text-white`) agar teks tetap mudah dibaca pada kedua tema.

#### Baris 13-22: Notifikasi kondisional saat tautan verifikasi baru terkirim
```blade
    @if (session('status') == 'verification-link-sent')
        <div class="mb-6 p-4 bg-green-100 dark:bg-green-900/30 border-4 border-black dark:border-white text-black dark:text-white">
            <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-1">
                <span>🎉</span> Email Terkirim
            </div>
            <p class="text-xs font-bold leading-relaxed">
                {{ __('Tautan verifikasi baru telah dikirim ke alamat email yang Anda berikan saat pendaftaran.') }}
            </p>
        </div>
    @endif
```
- Arti: Kotak konfirmasi hijau yang hanya muncul sesudah pengguna menekan tombol kirim ulang email dan server mengembalikan flash status `'verification-link-sent'`.
- Fungsi: Mengecek nilai `session('status')` yang di-flash oleh `EmailVerificationNotificationController::store()`.
- Kegunaan: Mencegah pengguna menekan tombol kirim ulang berkali-kali dalam kepanikan karena sudah melihat bukti bahwa sistem benar-benar mengirim email baru.
- Manfaat & Dampak: String pembanding `'verification-link-sent'` harus sama persis dengan nilai status dari controller; salah satu karakter saja membuat banner ini tidak pernah tampil.

#### Baris 24-41: Dua form aksi terpisah (kirim ulang verifikasi dan logout)
```blade
    <div class="mt-6 flex flex-col sm:flex-row items-center justify-between gap-4">
        <form method="POST" action="{{ route('verification.send') }}" class="w-full sm:w-auto" data-testid="form-resend-verification">
            @csrf

            <button type="submit" data-testid="btn-resend-verification" class="w-full sm:w-auto bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black py-2.5 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer">
                <span>{{ __('Kirim Ulang Email') }}</span>
            </button>
        </form>

        <form method="POST" action="{{ route('logout') }}" class="w-full sm:w-auto" data-testid="form-logout">
            @csrf

            <button type="submit" class="w-full sm:w-auto bg-white dark:bg-slate-800 text-black dark:text-white border-2 border-black dark:border-white font-black py-2 px-4 neo-shadow-sm hover:translate-x-[1px] hover:translate-y-[1px] text-xs uppercase tracking-wider transition-all cursor-pointer text-center">
                {{ __('Keluar') }}
            </button>
        </form>
    </div>
</x-guest-layout>
```
- Arti: Baris fleksibel berisi dua form berdiri sendiri: sebelah kiri tombol kuning untuk meminta kiriman ulang email verifikasi, sebelah kanan tombol putih untuk keluar dari akun.
- Fungsi: Form pertama memicu `POST /email/verification-notification` (`verification.send`, di-throttle 6 kali per menit), sedangkan form kedua memicu `POST /logout` (`ReservasiAuthController::logout()`) agar pengguna bisa ganti akun bila ternyata salah mengetik alamat email saat mendaftar.
- Kegunaan: Menyediakan kontrol penuh di layar tunggu verifikasi, baik untuk mengulang pengiriman email maupun keluar sesi.
- Manfaat & Dampak: Kelas `flex-col sm:flex-row` dan `w-full sm:w-auto` menumpuk kedua tombol selebar layar di HP supaya mudah disentuh, lalu menyejajarkannya di layar lebih lebar.

**Catatan Baris Kritis**
- Baris 25-26 dan 33-34: Kedua tombol dibungkus `<form method="POST">` terpisah dengan `@csrf` masing-masing agar kebal CSRF dan tidak saling menabrak endpoint.
- Catatan arsitektur proyek: Saat ini `App\Models\User` mengomentari `MustVerifyEmail` (baris 5 `User.php`), sehingga view ini belum menghalangi login harian kecuali interface tersebut diaktifkan kembali di model `User`.

---

## `resources/views/profile/edit.blade.php` (58 baris)

**Konteks File**
Halaman induk pengaturan akun yang dirender oleh `ProfileController::edit()` (lewat rute `/profile` maupun alias `/penyewa/profile`). File ini membungkus tiga kartu terpisah bergaya neo-brutalist: pembaruan profil, pembaruan kata sandi, dan penghapusan akun, masing-masing diimpor dari folder `profile/partials/`.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Layout aplikasi, slot header, dan wadah utama
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Pengaturan Akun') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
```
- Arti: Membungkus halaman di dalam komponen layout `x-app-layout`, mengisi slot judul `header` dengan teks "Pengaturan Akun", lalu menyiapkan kontainer responsif selebar maksimal `max-w-7xl` dengan jarak vertikal antar elemen.
- Fungsi: Blade meneruskan slot `header` dan isi body ke `resources/views/layouts/app.blade.php` (lewat `App\View\Components\AppLayout`). Helper `__('...')` menyiapkan dukungan terjemahan bahasa jika suatu saat file lang ditambahkan.
- Kegunaan: Menyamakan kerangka navigasi, sidebar/topbar, dan tema terang/gelap halaman profil dengan halaman panel lain di `asri-boarding-house`.
- Manfaat & Dampak: Pemakaian komponen layout menjaga header dan script Vite/Alpine tidak ditulis ulang di halaman profil. Jika slot `header` dihapus, bagian judul atas layout akan kosong.

#### Baris 11-25: Banner notifikasi sukses berbasis flash session
```blade
            <!-- Success Status Alert -->
            @if(session('status') === 'profile-updated' || session('status') === 'password-updated')
                <div 
                    role="alert"
                    aria-live="polite"
                    class="p-4 bg-emerald-300 dark:bg-emerald-950 text-black dark:text-white border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] font-extrabold flex items-center gap-2"
                >
                    <span class="text-lg" aria-hidden="true">✅</span>
                    <span class="text-sm">
                        {{ session('status') === 'profile-updated' 
                            ? __('Informasi profil berhasil diperbarui!') 
                            : __('Kata sandi akun berhasil diperbarui!') }}
                    </span>
                </div>
            @endif
```
- Arti: Menampilkan kotak hijau di atas daftar kartu jika session flash `status` bernilai `'profile-updated'` atau `'password-updated'`, dengan pesan berbeda sesuai nilai statusnya.
- Fungsi: Setelah `ProfileController::update()` atau `PasswordController::update()` melakukan redirect balik membawa `->with('status', ...)`, Blade merender blok alert ini sekali saja (otomatis hilang pada refresh berikutnya). Atribut `role="alert"` dan `aria-live="polite"` memberi tahu screen reader bahwa ada status baru tanpa memutus bacaan utama.
- Kegunaan: Memberi umpan balik visual tegas di bagian atas layar ketika pengguna selesai menyimpan nama/email/no HP atau mengganti kata sandi.
- Manfaat & Dampak: Karena dua form ada di kartu berbeda yang butuh scroll, banner global di puncak halaman langsung terlihat begitu halaman reload. Jika perbandingan ketat `===` diubah ke pemeriksaan `session('status')` saja, status lain seperti `'verification-link-sent'` akan salah menampilkan pesan "Kata sandi akun berhasil diperbarui!".

#### Baris 27-58: Pemanggilan tiga partial kartu pengaturan akun
```blade
            <div class="grid grid-cols-1 gap-6">
                <!-- Card 1: Informasi Profil -->
                <div class="admin-card">
                    <div class="max-w-xl">
                        @include('profile.partials.update-profile-information-form', [
                            'user'        => $user ?? auth()->user(),
                            'updateRoute' => $updateRoute ?? null
                        ])
                    </div>
                </div>

                <!-- Card 2: Perbarui Password -->
                <div class="admin-card">
                    <div class="max-w-xl">
                        @include('profile.partials.update-password-form')
                    </div>
                </div>

                <!-- Card 3: Hapus Akun -->
                <div class="admin-card border-red-500 dark:border-red-600 shadow-[6px_6px_0px_0px_#ef4444] bg-red-50/10 dark:bg-red-950/5">
                    <div class="max-w-xl">
                        @include('profile.partials.delete-user-form', [
                            'isDeletable' => $isDeletable ?? true,
                            'deleteRoute' => $deleteRoute ?? null
                        ])
                    </div>
                </div>
            </div>
```
- Arti: Menyusun satu kolom grid berisi tiga kartu `.admin-card` (kartu ketiga diberi aksen border dan bayangan merah sebagai zona bahaya) yang masing-masing memuat partial form dengan `@include`.
- Fungsi: Partial pertama menerima `$user` (fallback ke `auth()->user()`) dan `$updateRoute` opsional. Partial kedua langsung memakai data session dan rute default `password.update`. Partial ketiga menerima flag boolean `$isDeletable` (default `true` bila controller tidak mengirim) dan `$deleteRoute` opsional.
- Kegunaan: Memungkinkan halaman yang sama dipakai ulang oleh rute `/profile` maupun `/penyewa/profile` dengan perilaku hapus akun yang menghormati `User::isDeletable()`.
- Manfaat & Dampak: Memecah tiga form ke partial terpisah menjaga file tetap pendek dan mudah dirawat. Perhatikan baris 49: fallback `'isDeletable' => $isDeletable ?? true` berarti tombol hapus tampil secara default bila view dipanggil tanpa variabel tersebut (penjagaan asli tetap wajib ada di `ProfileController::destroy()`).

**Catatan Baris Kritis**
- Baris 3: Teks heading memakai `text-black` tanpa varian `dark:text-white`; jika background header layout gelap di dark mode, kontras teks judul dapat menurun (perlu dicek terhadap wrapper header `app.blade.php`).
- Baris 49: Default fallback `$isDeletable ?? true` bersifat permisif di sisi UI, jadi otorisasi penghapusan akun yang sebenarnya tidak boleh hanya bergantung pada flag tampilan ini dan tetap harus dicek di controller.

---

## `resources/views/profile/partials/update-profile-information-form.blade.php` (81 baris)

**Konteks File**
Partial form untuk mengubah nama lengkap (`nama`), alamat email (`email`), dan nomor WhatsApp (`no_hp`) user yang sedang login, termasuk tombol kirim ulang tautan verifikasi email apabila model `User` mengaktifkan `MustVerifyEmail`.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Deklarasi `@props` dan resolusi variabel `$user` serta `$route`
```blade
@props([
    'user' => null,
    'updateRoute' => null,
])

@php
    $user = $user ?? auth()->user();
    $route = $updateRoute ?? (request()->routeIs('penyewa.*') ? route('penyewa.profile.update') : route('profile.update'));
@endphp
```
- Arti: Mendeklarasikan dua properti opsional `user` dan `updateRoute`, lalu pada blok `@php` memastikan `$user` terisi akun login saat ini jika kosong dan memilih URL target `PATCH` berdasarkan prefiks rute aktif (`penyewa.*` vs rute profil umum).
- Fungsi: Jika `$updateRoute` tidak dikirim pemanggil, ekspresi ternary memeriksa `request()->routeIs('penyewa.*')`. Pengguna yang membuka `/penyewa/profile` akan submit ke `penyewa.profile.update`, sedangkan pengguna `/profile` submit ke `profile.update`.
- Kegunaan: Menjaga konsistensi URL portal saat penyewa atau admin memperbarui profil, sehingga redirect dan highlight menu navigasi tetap berada di portal yang sama.
- Manfaat & Dampak: Blok `@php` dengan operator `??` mengamankan partial ini baik saat dipanggil lewat `@include` (seperti di `profile/edit.blade.php`) maupun jika nanti dipanggil sebagai komponen `<x-...>` di tempat lain.

#### Baris 11-26: Header kartu, form terpisah kirim verifikasi, dan pembuka form PATCH profil
```blade
<section>
    <div class="mb-8 border-b-4 border-black dark:border-white pb-3">
        <h3 class="text-lg font-black text-slate-900 dark:text-white uppercase tracking-wide flex items-center gap-2">
            👤 {{ __('Informasi Profil') }}
        </h3>
        <p class="admin-subtitle">{{ __('Perbarui informasi profil dan alamat email akun Anda.') }}</p>
    </div>

    <form id="send-verification" method="post" action="{{ route('verification.send') }}">
        @csrf
    </form>

    <form method="post" action="{{ $route }}" class="mt-6 space-y-6">
        @csrf
        @method('patch')
```
- Arti: Menampilkan judul dan deskripsi kartu, membuat form kosong ber-ID `send-verification` menuju `POST verification.send`, lalu membuka form utama menuju `$route` dengan spoofing method `PATCH` dan token `@csrf`.
- Fungsi: Karena HTML melarang `<form>` bersarang di dalam `<form>`, form `send-verification` diletakkan terpisah di luar lalu dihubungkan nanti lewat atribut `form="send-verification"` pada tombol kirim ulang. `@method('patch')` menyisipkan input tersembunyi `_method=patch` agar Laravel mencocokkannya dengan rute `Route::patch(...)`.
- Kegunaan: Memisahkan aksi kirim ulang email verifikasi dari aksi simpan profil supaya tidak saling bentrok saat tombol ditekan.
- Manfaat & Dampak: Jika `@csrf` atau `@method('patch')` hilang, request akan ditolak Laravel dengan status 419 atau 405 Method Not Allowed.

#### Baris 27-61: Field input `nama`, `email` (beserta blok verifikasi), dan `no_hp`
```blade
        <div>
            <label for="nama" class="admin-label">{{ __('Nama Lengkap') }}</label>
            <input id="nama" name="nama" type="text" class="admin-input mt-1" value="{{ old('nama', $user->nama) }}" required autofocus autocomplete="name">
            <x-input-error class="mt-2" :messages="$errors->get('nama')" />
        </div>

        <div>
            <label for="email" class="admin-label">{{ __('Alamat Email') }}</label>
            <input id="email" name="email" type="email" class="admin-input mt-1" value="{{ old('email', $user->email) }}" required autocomplete="username">
            <x-input-error class="mt-2" :messages="$errors->get('email')" />

            @if ($user instanceof \Illuminate\Contracts\Auth\MustVerifyEmail && ! $user->hasVerifiedEmail())
                <div class="mt-4 p-4 border-2 border-dashed border-yellow-400 bg-yellow-50 dark:bg-yellow-950/20 text-yellow-900 dark:text-yellow-200">
                    <p class="text-xs font-bold">
                        {{ __('Alamat email Anda belum terverifikasi.') }}

                        <button form="send-verification" type="submit" class="underline text-xs font-black hover:text-yellow-600 dark:hover:text-yellow-300">
                            {{ __('Klik di sini untuk mengirim ulang email verifikasi.') }}
                        </button>
                    </p>

                    @if (session('status') === 'verification-link-sent')
                        <p class="mt-2 font-black text-xs text-emerald-600 dark:text-emerald-400">
                            {{ __('Tautan verifikasi baru telah dikirim ke alamat email Anda.') }}
                        </p>
                    @endif
                </div>
            @endif
        </div>

        <div>
            <label for="no_hp" class="admin-label">{{ __('Nomor WhatsApp') }}</label>
            <input id="no_hp" name="no_hp" type="text" class="admin-input mt-1" value="{{ old('no_hp', $user->no_hp) }}" required autocomplete="tel">
            <x-input-error class="mt-2" :messages="$errors->get('no_hp')" />
        </div>
```
- Arti: Merender tiga input teks wajib (`nama`, `email`, `no_hp`) yang nilainya diisi dari `old(...)` bila baru gagal validasi atau dari kolom model `$user`. Di bawah input `email`, ditampilkan kotak peringatan kuning jika akun menerapkan `MustVerifyEmail` dan emailnya belum terverifikasi.
- Fungsi: Nama field memakai `nama` dan `no_hp` (bukan `name` bawaan Breeze) agar cocok langsung dengan aturan validasi di `ProfileUpdateRequest` dan kolom tabel `users`. Komponen `<x-input-error>` membaca error validasi dari bag default `$errors`. Atribut `{{ ... }}` otomatis melakukan HTML-escaping untuk mencegah XSS.
- Kegunaan: Memungkinkan penghuni memperbarui nomor WhatsApp yang dipakai Fonnte untuk mengirim tagihan, reminder keterlambatan, dan notifikasi reservasi.
- Manfaat & Dampak: Pemakaian `old('...', $user->...)` membuat ketikan pengguna tidak hilang ketika validasi gagal (misalnya email sudah dipakai akun lain). Jika atribut `name="no_hp"` diubah, perubahan nomor WA tidak akan tersimpan.

#### Baris 63-81: Tombol simpan dan indikator Alpine.js yang menghilang otomatis
```blade
        <div class="flex items-center gap-4">
            <button type="submit" class="admin-btn-primary">
                💾 {{ __('Simpan') }}
            </button>

            @if (session('status') === 'profile-updated')
                <p
                    x-data="{ show: true }"
                    x-show="show"
                    x-transition
                    x-init="setTimeout(() => show = false, 2500)"
                    class="text-xs font-black text-emerald-600 dark:text-emerald-400 uppercase tracking-wider flex items-center gap-1"
                >
                    <span>✨</span> {{ __('Berhasil disimpan.') }}
                </p>
            @endif
        </div>
    </form>
</section>
```
- Arti: Menampilkan tombol submit "Simpan" dan, saat session `status` bernilai `'profile-updated'`, menampilkan teks kecil "Berhasil disimpan." yang otomatis memudar setelah 2,5 detik.
- Fungsi: Alpine.js menginisialisasi state `show: true` lalu menjadwalkan `setTimeout` 2500 ms pada `x-init` untuk mengubah `show` menjadi `false` dengan efek `x-transition`.
- Kegunaan: Memberi konfirmasi lokal tepat di samping tombol aksi, melengkapi banner hijau di bagian atas `profile/edit.blade.php`.
- Manfaat & Dampak: Feedback instan tanpa perlu tombol tutup manual. Jika Alpine.js gagal dimuat, teks "Berhasil disimpan." tetap tampil statis sampai halaman di-refresh.

**Catatan Baris Kritis**
- Baris 1-4: Direktif `@props` hanya bekerja penuh pada anonymous Blade component (`<x-...>`), sedangkan `profile/edit.blade.php` memuat file ini lewat `@include(...)`. Saat ini aman karena blok `@php` di baris 6-9 menangani fallback dengan `??`, tetapi pengembang baru tidak boleh berasumsi `@props` mengisi default saat dipanggil dengan `@include`.
- Baris 59: Perubahan `no_hp` langsung berdampak pada nomor tujuan pengiriman WhatsApp di `NotifikasiService` dan kredensial login penyewa, sehingga validasi unik dan normalisasi format di `ProfileUpdateRequest` wajib tetap aktif.

---

## `resources/views/profile/partials/update-password-form.blade.php` (68 baris)

**Konteks File**
Partial form pembaruan kata sandi bagi user yang sudah login. Mengirim request `PUT` ke `route('password.update')` (`PasswordController::update()`) dan menggunakan named error bag `updatePassword` agar pesan error validasi tidak bercampur dengan form profil maupun form hapus akun di halaman yang sama.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Header kartu dan pembuka form `PUT`
```blade
<section>
    <div class="mb-8 border-b-4 border-black dark:border-white pb-3">
        <h3 class="text-lg font-black text-slate-900 dark:text-white uppercase tracking-wide flex items-center gap-2">
            🔑 {{ __('Perbarui Kata Sandi') }}
        </h3>
        <p class="admin-subtitle">{{ __('Pastikan akun Anda menggunakan kata sandi yang panjang dan acak agar tetap aman.') }}</p>
    </div>

    <form method="post" action="{{ route('password.update') }}" class="mt-6 space-y-6">
        @csrf
        @method('put')
```
- Arti: Menampilkan judul kartu "Perbarui Kata Sandi" lalu membuka form HTML menuju rute `password.update` dengan proteksi `@csrf` dan method spoofing `PUT`.
- Fungsi: Laravel mencocokkan request ke `Route::put('password', [PasswordController::class, 'update'])->name('password.update')` pada `routes/web.php`.
- Kegunaan: Dipakai penyewa maupun admin saat mengganti kata sandi secara mandiri (termasuk saat middleware `EnsurePasswordChanged` mengarahkan penyewa baru ke halaman profil untuk mengganti password awal bawaan nomor HP).
- Manfaat & Dampak: Menghapus `@method('put')` atau `@csrf` langsung membuat proses ganti password ditolak 405 atau 419.

#### Baris 13-19: Definisi konfigurasi array 3 field kata sandi
```blade
        @php
            $fields = [
                ['id' => 'update_password_current_password', 'name' => 'current_password', 'label' => __('Kata Sandi Saat Ini'), 'autocomplete' => 'current-password', 'errorKey' => 'current_password'],
                ['id' => 'update_password_password', 'name' => 'password', 'label' => __('Kata Sandi Baru'), 'autocomplete' => 'new-password', 'errorKey' => 'password'],
                ['id' => 'update_password_password_confirmation', 'name' => 'password_confirmation', 'label' => __('Konfirmasi Kata Sandi Baru'), 'autocomplete' => 'new-password', 'errorKey' => 'password_confirmation'],
            ];
        @endphp
```
- Arti: Menyimpan spesifikasi tiga input kata sandi (`current_password`, `password`, `password_confirmation`) ke dalam array `$fields` lengkap dengan `id` unik, `label`, petunjuk `autocomplete`, dan `errorKey`.
- Fungsi: Menghindari penulisan markup input + tombol mata show/hide SVG secara berulang tiga kali. Prefiks `update_password_` pada `id` mencegah bentrokan DOM `id="password"` dengan input konfirmasi password milik modal hapus akun di partial ketiga.
- Kegunaan: Memenuhi syarat validasi Laravel `current_password` (verifikasi sandi lama) dan aturan `confirmed` (pasangan `password` + `password_confirmation`).
- Manfaat & Dampak: Jika `id` ketiga input disederhanakan menjadi `password` saja, klik label atau autofill password manager browser bisa salah menargetkan modal hapus akun di bawahnya.

#### Baris 21-48: Perulangan render input password dengan toggle show/hide Alpine.js
```blade
        @foreach ($fields as $field)
            <div x-data="{ show: false }">
                <label for="{{ $field['id'] }}" class="admin-label">{{ $field['label'] }}</label>
                <div class="relative mt-1">
                    <input 
                        id="{{ $field['id'] }}" 
                        name="{{ $field['name'] }}" 
                        :type="show ? 'text' : 'password'" 
                        class="admin-input !pr-10" 
                        autocomplete="{{ $field['autocomplete'] }}" 
                        required
                    >
                    <button 
                        type="button" 
                        @click="show = !show" 
                        class="absolute inset-y-0 right-0 flex items-center pr-3 text-slate-400 hover:text-slate-800 dark:hover:text-slate-200 transition duration-150 cursor-pointer"
                        :aria-label="show ? '{{ __('Sembunyikan kata sandi') }}' : '{{ __('Tampilkan kata sandi') }}'"
                    >
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path x-show="!show" ... />
                            <path x-show="!show" ... />
                            <path x-show="show" x-cloak ... />
                        </svg>
                    </button>
                </div>
                <x-input-error :messages="$errors->updatePassword->get($field['errorKey'])" class="mt-2" />
            </div>
        @endforeach
```
- Arti: Mengulang setiap item di `$fields` untuk merender satu field password yang punya state Alpine mandiri `x-data="{ show: false }"`, tombol `type="button"` untuk membalik tipe input antara `password` dan `text`, ikon mata SVG, serta pesan error dari bag `updatePassword`.
- Fungsi: Karena `x-data` berada di dalam `@foreach`, mengklik ikon mata pada satu field hanya membuka teks di field itu saja tanpa membuka dua field lainnya. Atribut `type="button"` mencegah tombol ikon mata ikut men-submit form saat ditekan. `x-cloak` pada path mata tercoret mencegah dua ikon tampil bersamaan sesaat sebelum Alpine selesai inisialisasi. Perhatikan input password sengaja tidak memakai `value="{{ old(...) }}"` agar kata sandi mentah tidak pernah di-flash ke session.
- Kegunaan: Mengurangi risiko salah ketik saat penyewa mengganti kata sandi baru (terutama di layar HP).
- Manfaat & Dampak: Pemakaian `$errors->updatePassword->get(...)` mengisolasi error validasi dari modal `userDeletion` yang juga punya field bernama `password`. Jika `type="button"` terhapus, klik tombol mata akan langsung mengirim form ke server.

#### Baris 50-68: Tombol simpan dan status sukses sementara
```blade
        <div class="flex items-center gap-4">
            <button type="submit" class="admin-btn-primary">
                💾 {{ __('Simpan') }}
            </button>

            @if (session('status') === 'password-updated')
                <p
                    x-data="{ show: true }"
                    x-show="show"
                    x-transition
                    x-init="setTimeout(() => show = false, 2500)"
                    class="text-xs font-black text-emerald-600 dark:text-emerald-400 uppercase tracking-wider flex items-center gap-1"
                >
                    <span>✨</span> {{ __('Berhasil disimpan.') }}
                </p>
            @endif
        </div>
    </form>
</section>
```
- Arti: Menampilkan tombol submit dan pesan "Berhasil disimpan." selama 2,5 detik setelah password berhasil diperbarui.
- Fungsi: Identik dengan mekanisme Alpine di `update-profile-information-form.blade.php`, tetapi memantau nilai session `'password-updated'`.
- Kegunaan: Memberi kepastian langsung kepada user bahwa kata sandi baru sudah tersimpan.
- Manfaat & Dampak: Memastikan umpan balik sukses hanya muncul pada kartu yang baru saja dikirim, tidak menyala di kartu informasi profil.

**Catatan Baris Kritis**
- Baris 25-32: Input kata sandi sengaja tidak mengisi `old()`, dan tidak boleh pernah ditambahkan `old()` karena nilai sandi akan tersimpan sementara di storage session dan tercetak ulang ke HTML.
- Baris 15: Field `current_password` wajib diisi; bagi user yang mendaftar murni lewat Google OAuth (yang diberi password acak oleh `SocialiteController`), mereka perlu menggunakan alur lupa password terlebih dahulu sebelum bisa mengganti password lewat form ini.

---

## `resources/views/profile/partials/delete-user-form.blade.php` (72 baris)

**Konteks File**
Partial zona bahaya untuk penghapusan akun mandiri. Menampilkan peringatan blokir jika user masih terikat riwayat sewa/reservasi (`!$isDeletable`), atau tombol dan modal konfirmasi kata sandi (`<x-modal name="confirm-user-deletion">`) jika akun boleh dihapus melalui `ProfileController::destroy()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Deklarasi `@props` dan pemilihan URL endpoint penghapusan
```blade
@props([
    'isDeletable' => true,
    'deleteRoute' => null,
])

@php
    $actionUrl = $deleteRoute ?? (request()->routeIs('penyewa.*') ? route('penyewa.profile.destroy') : route('profile.destroy'));
@endphp
```
- Arti: Mendeklarasikan dua prop opsional `isDeletable` dan `deleteRoute`, lalu menentukan URL aksi `DELETE` ke `penyewa.profile.destroy` (jika dibuka dari portal penyewa) atau `profile.destroy` (jika dari rute profil umum).
- Fungsi: Sama seperti partial update profil, operator `??` memberi fleksibilitas bagi pemanggil untuk menyuntikkan rute khusus atau mengandalkan deteksi `request()->routeIs('penyewa.*')`.
- Kegunaan: Memastikan form penghapusan akun penyewa dan rute profil standar mengarah ke endpoint `DELETE` yang tepat di `routes/web.php`.
- Manfaat & Dampak: Mencegah inkonsistensi URL saat redirect error validasi password.

#### Baris 10-22: Header zona bahaya dan kondisi blokir penghapusan mandiri
```blade
<section class="space-y-6">
    <div class="mb-6 border-b-4 border-red-500 dark:border-red-600 pb-3">
        <h3 class="text-lg font-black text-red-600 dark:text-red-400 uppercase tracking-wide flex items-center gap-2">
            ⚠️ {{ __('Hapus Akun') }}
        </h3>
        <p class="text-xs text-red-700 dark:text-red-300 mt-1 block font-bold">{{ __('Setelah akun Anda dihapus, semua data dan sumber dayanya akan dihapus secara permanen.') }}</p>
    </div>

    @if (!$isDeletable)
        <div class="p-4 bg-amber-100 dark:bg-amber-950/40 border-4 border-amber-400 text-amber-900 dark:text-amber-200 font-extrabold text-xs shadow-[3px_3px_0px_0px_#000000] dark:shadow-[3px_3px_0px_0px_rgba(255,255,255,0.15)]">
            ⚠️ {{ __('Akun Anda tidak dapat dihapus secara mandiri karena memiliki riwayat sewa atau reservasi aktif/nonaktif di Asri Boarding House. Silakan hubungi pengelola kost jika Anda ingin menonaktifkan akun Anda secara permanen.') }}
        </div>
    @else
```
- Arti: Menampilkan judul dan peringatan merah, lalu mengecek `!$isDeletable`. Jika false (user tidak boleh hapus akun sendiri), hanya kotak peringatan kuning yang dirender; tombol hapus dan modalnya sama sekali tidak dicetak ke HTML.
- Fungsi: Memindahkan aturan bisnis dari `User::isDeletable()` (yang dikirim lewat `ProfileController::edit()`) ke tampilan UI sehingga penghuni atau mantan penghuni yang punya riwayat transaksi langsung tahu alasannya dan diminta menghubungi pengelola.
- Kegunaan: Melindungi integritas riwayat sewa, tagihan, pembayaran, dan audit keuangan Asri Boarding House dari penghapusan akun mandiri.
- Manfaat & Dampak: Tidak merender form hapus sama sekali ketika `!$isDeletable` menjaga UI tetap bersih dan mengurangi klik sia-sia. Meski begitu, pengamanan sebenarnya tetap berada di pengecekan backend `ProfileController::destroy()`.

#### Baris 23-31: Tombol pemicu modal konfirmasi hapus akun
```blade
        <button
            type="button"
            x-data=""
            x-on:click.prevent="$dispatch('open-modal', 'confirm-user-deletion')"
            class="admin-btn-danger"
        >
            🗑️ {{ __('Hapus Akun') }}
        </button>
```
- Arti: Merender tombol merah "Hapus Akun" yang ketika diklik mengirim custom event Alpine `open-modal` dengan payload `'confirm-user-deletion'`.
- Fungsi: `x-data=""` mengaktifkan konteks Alpine.js pada elemen tombol agar helper `$dispatch` tersedia. Event tersebut ditangkap oleh listener `x-on:open-modal.window` di dalam komponen `resources/views/components/modal.blade.php`.
- Kegunaan: Menambahkan langkah konfirmasi eksplisit sebelum akun benar-benar dihapus.
- Manfaat & Dampak: Mencegah penghapusan akun tidak sengaja akibat salah klik.

#### Baris 32-72: Modal konfirmasi kata sandi dan form `DELETE`
```blade
        <x-modal name="confirm-user-deletion" :show="$errors->userDeletion->isNotEmpty()" focusable>
            <form method="post" action="{{ $actionUrl }}" class="p-6">
                @csrf
                @method('delete')

                <h2 class="text-base font-extrabold text-slate-800 dark:text-slate-100 mb-2">
                    {{ __('Apakah Anda yakin ingin menghapus akun Anda?') }}
                </h2>

                <p class="text-xs text-slate-500 dark:text-slate-400 font-semibold mb-4">
                    {{ __('Setelah akun Anda dihapus, semua data dan sumber dayanya akan dihapus secara permanen. Silakan masukkan kata sandi Anda untuk mengonfirmasi bahwa Anda ingin menghapus akun Anda secara permanen.') }}
                </p>

                <div class="mt-6">
                    <label for="password" class="admin-label sr-only">{{ __('Kata Sandi') }}</label>

                    <input
                        id="password"
                        name="password"
                        type="password"
                        class="admin-input mt-1 w-3/4"
                        placeholder="{{ __('Kata Sandi') }}"
                        required
                    />

                    <x-input-error :messages="$errors->userDeletion->get('password')" class="mt-2" />
                </div>

                <div class="mt-6 flex justify-end gap-3">
                    <button type="button" x-on:click="$dispatch('close')" class="admin-btn-secondary">
                        ❌ {{ __('Batal') }}
                    </button>

                    <button type="submit" class="admin-btn-danger">
                        🗑️ {{ __('Hapus Akun') }}
                    </button>
                </div>
            </form>
        </x-modal>
    @endif
</section>
```
- Arti: Menampilkan dialog modal bernama `confirm-user-deletion` yang berisi form `DELETE` dengan `@csrf`, input `password` wajib, pesan error dari bag `userDeletion`, tombol "Batal" yang mengirim event `close`, dan tombol submit merah "Hapus Akun".
- Fungsi: Properti `:show="$errors->userDeletion->isNotEmpty()"` otomatis membuka kembali modal setelah halaman reload apabila user salah memasukkan kata sandi saat mencoba menghapus akun. Atribut `focusable` mengaktifkan jebakan fokus keyboard (focus trap) di komponen modal. Saat submit berhasil, backend menjalankan validasi password lalu `anonymizeAndDelete()` / soft-delete (atau hapus akun sesuai `ProfileController::destroy()`).
- Kegunaan: Memverifikasi ulang identitas pemilik akun sebelum penghapusan/anonimisasi data dieksekusi, sehingga orang lain yang kebetulan meminjam perangkat yang masih login tidak bisa langsung menghapus akun.
- Manfaat & Dampak: Jika `:show="$errors->userDeletion->isNotEmpty()"` dihapus, user yang salah ketik password akan bingung karena halaman reload tanpa pesan error yang terlihat (modal tertutup). Perhatikan juga label teks di baris 15 & 42 menyebut "dihapus secara permanen", padahal di backend model `User` memakai `SoftDeletes` + `anonymizeAndDelete()` agar jejak integritas data tetap aman; dari sisi user, akun memang tidak bisa lagi dipakai login.

**Catatan Baris Kritis**
- Baris 1-4 & 18: Seperti partial profil sebelumnya, `@props` tidak mengisi default saat file dipanggil lewat `@include`. Jika file ini di-include di halaman lain tanpa mengirim `isDeletable`, PHP akan melempar `Undefined variable $isDeletable`.
- Baris 34-35 & 48-55: Kombinasi `@csrf`, `@method('delete')`, dan validasi ulang `password` di bag `userDeletion` adalah lapisan pengaman penghapusan akun. Pengguna yang login murni lewat Google OAuth tanpa tahu password acaknya tidak akan bisa melewati form ini tanpa reset password lebih dulu.
