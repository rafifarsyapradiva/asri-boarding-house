[Kembali ke indeks master resources/](../kode-resources.md)

# Klaster 03: Blade Components dan Custom Pagination

Dokumen ini membedah 27 file Blade di bawah `resources/views/components/` dan `resources/views/vendor/pagination/` yang membentuk lapisan antarmuka reusable di proyek `asri-boarding-house`. Seluruh komponen di klaster ini memakai gaya visual neo-brutalist khas aplikasi (border tebal hitam/putih, bayangan keras tanpa blur, kontras kuning-hitam), dipadukan dengan Alpine.js dan satu widget chat tamu berbasis vanilla JavaScript.

---

## `resources/views/components/application-logo.blade.php` (18 baris)

**Konteks File**
Komponen logo SVG utama milik `asri-boarding-house` yang dipanggil sebagai `<x-application-logo />` di `resources/views/layouts/admin-sidebar.blade.php` dan `resources/views/layouts/admin-topbar.blade.php`. Karena berbentuk inline SVG murni tanpa file gambar eksternal, ukurannya bisa diatur langsung lewat atribut Tailwind dari pemanggil dan warna utamanya otomatis mengikuti warna teks container (baik mode terang maupun gelap).

### Bedah Per Baris / Blok Kode

#### Baris 1: Tag pembuka SVG dan forwarding atribut
```blade
<svg viewBox="0 0 240 60" xmlns="http://www.w3.org/2000/svg" {{ $attributes }}>
```
- Arti: Membuka kanvas vektor berukuran koordinat 240x60 piksel sambil meneruskan semua atribut HTML yang dikirim dari komponen pemanggil.
- Fungsi: Blade menyuntikkan `$attributes` (misalnya `class="h-8 w-auto text-black dark:text-white"`) langsung ke elemen `<svg>`, sedangkan `viewBox="0 0 240 60"` menjaga rasio aspek 4:1 tetap proporsional di berbagai ukuran layar.
- Kegunaan: Mengizinkan sidebar dan topbar admin memakai satu file logo yang sama dengan tinggi dan warna teks berbeda.
- Manfaat & Dampak: Jika `{{ $attributes }}` dihapus, kelas ukuran Tailwind dari layout tidak akan masuk sehingga SVG melebar memenuhi container. Kalau `viewBox` hilang, logo akan terpotong ketika diperkecil.

#### Baris 2-14: Grup ikon rumah dan daun
```blade
    <!-- House & Leaf Icon Group -->
    <g transform="translate(5, 5)">
        <!-- House roof and outer wall -->
        <path d="M20 3 L37 18 L33 18 L33 38 L7 38 L7 18 L3 18 Z" fill="none" stroke="currentColor" stroke-width="3" stroke-linejoin="round"/>
        <!-- Door -->
        <rect x="17" y="26" width="6" height="12" rx="1" fill="currentColor"/>
        <!-- Windows -->
        <rect x="12" y="16" width="4" height="4" rx="1" fill="none" stroke="currentColor" stroke-width="1.5"/>
        <rect x="24" y="16" width="4" height="4" rx="1" fill="none" stroke="currentColor" stroke-width="1.5"/>
        <!-- Leaf (representing "Asri" / Green / Nature) -->
        <path d="M37 8 C29 8 27 16 27 16 C27 16 33 17 38 13 C42 10 41 8 37 8 Z" fill="#10B981"/>
        <path d="M27 16 Q33 11 37 8" fill="none" stroke="#ffffff" stroke-width="1" stroke-linecap="round"/>
    </g>
```
- Arti: Mengelompokkan bentuk siluet rumah (atap, dinding, pintu, dua jendela) dan sehelai daun hijau di sisi kanan atap, lalu menggeser grup itu 5 unit ke kanan dan 5 unit ke bawah.
- Fungsi: Browser menggambar vektor siluet rumah memakai `currentColor` agar otomatis mewarisi warna teks CSS induknya, sementara aksen daun memakai warna hijau tetap `#10B981` (emerald-500) dengan tulang daun putih `#ffffff`.
- Kegunaan: Mewakili identitas visual "Asri Boarding House" yang menggabungkan simbol hunian kos dan nuansa hijau alami di navigasi admin.
- Manfaat & Dampak: Penggunaan `currentColor` bikin logo langsung adaptif saat admin ganti tema terang ke dark mode tanpa perlu dua aset gambar. Jika warna diganti hardcode `#000000`, ikon rumah bakal hilang menyatu dengan background gelap di dark mode.

#### Baris 15-18: Tipografi merek dan penutup SVG
```blade
    <!-- Brand Typography -->
    <text x="55" y="27" font-family="'Figtree', 'Inter', sans-serif" font-weight="800" font-size="18" fill="currentColor" letter-spacing="1">ASRI</text>
    <text x="55" y="42" font-family="'Figtree', 'Inter', sans-serif" font-weight="700" font-size="9" fill="#10B981" letter-spacing="1.5">BOARDING HOUSE</text>
</svg>
```
- Arti: Menuliskan kata "ASRI" tebal besar di sebelah ikon rumah dan subjudul "BOARDING HOUSE" berwarna hijau tepat di bawahnya.
- Fungsi: Merender teks langsung di dalam kanvas SVG menggunakan font stack `Figtree`/`Inter` dengan warna `currentColor` untuk judul utama dan `#10B981` untuk subjudul.
- Kegunaan: Menampilkan nama properti secara tajam di segala resolusi retina pada header aplikasi.
- Manfaat & Dampak: Teks di dalam SVG ikut skala bareng ikonnya jadi tidak mungkin pecah layout-nya. Kekurangannya, teks `<text>` bergantung pada ketersediaan font `Figtree` atau `Inter` di halaman; jika font gagal muat, browser fallback ke `sans-serif` sistem yang lebar hurufnya bisa sedikit bergeser.

**Catatan Baris Kritis**
- File ini murni definisi vektor SVG statis dengan forwarding `$attributes` dari Blade, sehingga tidak memiliki jalur keamanan, database, atau autentikasi yang sensitif.

---

## `resources/views/components/auth-session-status.blade.php` (8 baris)

**Konteks File**
Banner notifikasi status sesi auth yang dipanggil sebagai `<x-auth-session-status :status="session('status')" />` pada 7 halaman autentikasi: `auth/admin-forgot-password.blade.php`, `auth/admin-login.blade.php`, `auth/complete-profile.blade.php`, `auth/login.blade.php`, `auth/penyewa-forgot-password.blade.php`, `auth/penyewa-login.blade.php`, dan `auth/reservasi-login.blade.php`. Komponen ini merupakan versi modifikasi neo-brutalist dari bawaan Laravel Breeze untuk menampilkan pesan sukses auth seperti pengiriman link reset password.

### Bedah Per Baris / Blok Kode

#### Baris 1: Deklarasi prop status
```blade
@props(['status'])
```
- Arti: Mendeklarasikan bahwa komponen ini menerima satu properti bernama `status` dan mengeluarkannya dari `$attributes` agar tidak ikut tercetak sebagai atribut HTML.
- Fungsi: Blade menangkap nilai `:status="..."` ke dalam variabel PHP `$status` (secara default bernilai `null` jika tidak dikirim).
- Kegunaan: Menyalurkan isi flash session `session('status')` dari controller auth Laravel ke komponen banner.
- Manfaat & Dampak: Kalau `@props(['status'])` dihapus, variabel `$status` bakal memicu error `Undefined variable $status` saat halaman login dibuka tanpa status.

#### Baris 3-8: Kondisi render dan kotak banner neo-brutalist
```blade
@if ($status)
    <div {{ $attributes->merge(['class' => 'p-3 bg-emerald-400 text-black border-4 border-black font-black text-xs uppercase tracking-wider shadow-[4px_4px_0px_0px_#000000] mb-4']) }}>
        ✅ {{ $status }}
    </div>
@endif
```
- Arti: Hanya menampilkan kotak hijau terang bergaya neo-brutalist jika `$status` ada isinya (truthy).
- Fungsi: Menggabungkan kelas bawaan banner (`bg-emerald-400`, `border-4 border-black`, shadow solid 4px) dengan atribut tambahan dari pemanggil lewat `$attributes->merge(...)`, lalu mencetak `$status` yang otomatis di-escape oleh `{{ }}`.
- Kegunaan: Memberi umpan balik visual yang langsung mencolok setelah user meminta email reset password atau baru saja berhasil memperbarui sandi.
- Manfaat & Dampak: Karena memakai `{{ $status }}` (bukan `{!! !!}`), teks sesi aman dari injeksi HTML/XSS. Jika blok `@if ($status)` dihilangkan, sebuah kotak hijau kosong dengan tanda centang bakal selalu muncul di atas setiap form login.

**Catatan Baris Kritis**
- Baris 5: Menggunakan Blade auto-escaping `{{ $status }}` yang menjaga pesan status sesi tetap aman dari XSS; hindari mengubahnya menjadi `{!! $status !!}` jika isi session bisa dipengaruhi input user.

---

## `resources/views/components/danger-button.blade.php` (4 baris)

**Konteks File**
Komponen tombol aksi destruktif berwarna merah (bawaan Laravel Breeze yang sudah diubah total ke desain neo-brutalist). Saat ini seluruh view produksi di proyek lebih banyak memakai kelas utilitas CSS `.admin-btn-danger` dari `resources/css/app.css` secara langsung, jadi `<x-danger-button>` belum dipanggil di Blade view aktif mana pun, namun tetap tersimpan sebagai bagian dari kit komponen tombol standar bersama `primary-button` dan `secondary-button`.

### Bedah Per Baris / Blok Kode

#### Baris 1-4: Elemen tombol submit dengan interaksi press neo-brutalist
```blade
<button {{ $attributes->merge(['type' => 'submit', 'class' => 'inline-flex items-center justify-center px-4 py-2.5 min-h-[44px] bg-red-500 hover:bg-red-400 active:bg-red-600 text-white font-black text-xs uppercase tracking-wider border-4 border-black shadow-[4px_4px_0px_0px_#000000] hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[2px_2px_0px_0px_#000000] active:translate-x-[4px] active:translate-y-[4px] active:shadow-none focus:outline-none focus-visible:outline-3 focus-visible:outline-blue-600 dark:focus-visible:outline-blue-400 focus-visible:outline-offset-2 transition-all duration-150 cursor-pointer disabled:opacity-50 disabled:cursor-not-allowed']) }}>
    {{ $slot }}
</button>
```
- Arti: Merender tombol HTML dengan default `type="submit"`, warna latar merah (`bg-red-500`), border hitam 4px, efek tekan fisik (bergeser ke kanan-bawah sambil bayangannya menyusut saat hover/active), serta tinggi minimal 44px.
- Fungsi: `$attributes->merge(...)` mengizinkan pemanggil menimpa `type` (misalnya menjadi `type="button"`) atau menambah kelas Tailwind dan atribut event seperti `@click` atau `disabled`, lalu menampilkan label tombol di `{{ $slot }}`.
- Kegunaan: Disediakan untuk tombol konfirmasi berbahaya seperti hapus akun, batalkan reservasi, atau hapus data jika developer ingin memakai Blade component alih-alih menulis kelas tombol manual.
- Manfaat & Dampak: Tinggi `min-h-[44px]` memenuhi standar target sentuh mobile, dan `focus-visible:outline-3` menjaga aksesibilitas navigasi keyboard tanpa mengganggu klik mouse. Hati-hati dengan default `type="submit"`: jika dipakai di dalam `<form>` sekadar untuk membuka modal tanpa override `type="button"`, tombol akan langsung men-submit form.

**Catatan Baris Kritis**
- Baris 1: Default atribut `'type' => 'submit'` bisa memicu submit form tidak sengaja jika komponen dipasang di dalam form sebagai pemicu dialog tanpa menuliskan `type="button"` secara eksplisit.

---

## `resources/views/components/dropdown-link.blade.php` (1 baris)

**Konteks File**
Komponen item tautan satu baris di dalam menu dropdown. Dipanggil sebagai `<x-dropdown-link>` di dalam slot `content` milik `<x-dropdown>` pada `resources/views/layouts/admin-topbar.blade.php`, `resources/views/layouts/navigation.blade.php`, dan `resources/views/layouts/navigation-landing.blade.php` untuk tautan profil, dashboard, dan tombol logout.

### Bedah Per Baris / Blok Kode

#### Baris 1: Anchor penuh lebar dengan styling hover terang dan gelap
```blade
<a {{ $attributes->merge(['class' => 'block w-full px-4 py-2 text-start text-sm leading-5 text-gray-700 dark:text-slate-300 hover:bg-gray-100 dark:hover:bg-slate-700 focus:outline-none focus:bg-gray-100 dark:focus:bg-slate-700 transition duration-150 ease-in-out']) }}>{{ $slot }}</a>
```
- Arti: Membuat elemen tautan `<a>` selebar penuh container dropdown dengan padding nyaman, warna teks yang menyesuaikan light/dark mode, dan sorotan latar saat di-hover atau difokuskan via keyboard.
- Fungsi: Meneruskan atribut seperti `href`, `onclick` (pada kasus submit form logout), atau kelas tambahan lewat `$attributes->merge(...)` dan merender isi teks/ikon menu dari `$slot`.
- Kegunaan: Menyeragamkan tampilan setiap baris menu di dalam dropdown profil pengguna (admin, penyewa, maupun pengunjung login di landing page).
- Manfaat & Dampak: Kelas `block w-full` bikin seluruh area horizontal baris menu bisa diklik, bukan cuma hurufnya saja. Kalau `w-full` atau `block` dibuang, area klik mengecil dan hover background-nya jadi terpotong selebar teks.

**Catatan Baris Kritis**
- File ini murni wrapper elemen `<a>` satu baris dengan forwarding atribut Blade, tidak memuat logika bisnis atau celah keamanan tersendiri.

---

## `resources/views/components/dropdown.blade.php` (35 baris)

**Konteks File**
Komponen menu tarik-turun interaktif berbasis Alpine.js yang dipanggil sebagai `<x-dropdown>` di `resources/views/layouts/admin-topbar.blade.php`, `resources/views/layouts/navigation.blade.php`, dan `resources/views/layouts/navigation-landing.blade.php`. Komponen ini berpasangan langsung dengan `<x-dropdown-link>` melalui dua named slot: `$trigger` dan `$content`.

### Bedah Per Baris / Blok Kode

#### Baris 1: Deklarasi prop konfigurasi posisi, lebar, dan kelas isi
```blade
@props(['align' => 'right', 'width' => '48', 'contentClasses' => 'py-1 bg-white dark:bg-slate-900'])
```
- Arti: Menentukan tiga opsi konfigurasi dengan nilai bawaan: rata kanan (`right`), lebar kode `'48'`, dan gaya panel konten putih/slate gelap.
- Fungsi: Mengekstrak prop dari `$attributes` ke variabel `$align`, `$width`, dan `$contentClasses`.
- Kegunaan: Memudahkan topbar admin maupun navbar landing menyesuaikan arah buka dropdown (rata kanan di ujung layar agar tidak keluar viewport) dan warna panelnya.
- Manfaat & Dampak: Memberikan default yang langsung rapi untuk mayoritas kasus menu profil di kanan atas, sehingga pemanggil cukup menuliskan `<x-dropdown>` tanpa banyak boilerplate.

#### Baris 3-14: Pemetaan nilai align dan width ke kelas Tailwind
```blade
@php
$alignmentClasses = match ($align) {
    'left' => 'ltr:origin-top-left rtl:origin-top-right start-0',
    'top' => 'origin-top',
    default => 'ltr:origin-top-right rtl:origin-top-left end-0',
};

$width = match ($width) {
    '48' => 'w-48',
    default => $width,
};
@endphp
```
- Arti: Mengubah string sederhana seperti `'left'`, `'top'`, atau `'48'` menjadi kelas utilitas posisi dan lebar Tailwind yang valid.
- Fungsi: Ekspresi `match` PHP 8 memilih origin animasi scale dan anchor `start-0`/`end-0` untuk `$alignmentClasses`, lalu mengonversi `'48'` ke `'w-48'` sambil tetap mengizinkan nilai kelas lebar bebas (misalnya `'w-64'`) di cabang `default`.
- Kegunaan: Menjaga agar kelas `w-48` tertulis utuh di file Blade sehingga compiler Tailwind CSS pasti memasukkannya ke bundle akhir.
- Manfaat & Dampak: Jika developer menulis `w-{{ $width }}` secara dinamis, scanner Tailwind tidak akan mengenalinya dan lebar dropdown bakal rusak. Cabang `default => $width` juga memberi fleksibilitas bagi pemanggil untuk mengirim kelas Tailwind lengkap seperti `width="w-56"`.

#### Baris 16-19: Container state Alpine.js dan slot pemicu
```blade
<div class="relative" x-data="{ open: false }" @click.outside="open = false" @close.stop="open = false">
    <div @click="open = ! open">
        {{ $trigger }}
    </div>
```
- Arti: Membuat pembungkus `relative` dengan state lokal Alpine `open` (awal tertutup), listener klik di luar area untuk menutup, dan div pemicu yang membalik state `open` tiap kali diklik.
- Fungsi: Alpine.js melacak status buka/tutup menu secara independen untuk setiap instance dropdown. Event `@close.stop` menutup dropdown dan menghentikan propagasi event agar tidak ikut menutup komponen induk lain (seperti modal).
- Kegunaan: Menggerakkan tombol avatar/nama user di topbar admin maupun navbar penyewa tanpa perlu menulis JavaScript terpisah.
- Manfaat & Dampak: Tanpa `relative` di div pembungkus, panel dropdown yang memakai `absolute` akan melayang ke pojok halaman bukannya menempel di bawah tombol pemicu. Jika `@click.outside` hilang, user tidak bisa menutup dropdown dengan mengklik area kosong.

#### Baris 21-35: Panel menu dropdown dengan transisi dan kotak neo-brutalist
```blade
    <div x-show="open"
            x-transition:enter="transition ease-out duration-150"
            x-transition:enter-start="opacity-0 scale-95"
            x-transition:enter-end="opacity-100 scale-100"
            x-transition:leave="transition ease-in duration-100"
            x-transition:leave-start="opacity-100 scale-100"
            x-transition:leave-end="opacity-0 scale-95"
            class="absolute z-50 mt-2 {{ $width }} rounded-none border-2 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] {{ $alignmentClasses }}"
            style="display: none;"
            @click="open = false">
        <div class="rounded-none {{ $contentClasses }}">
            {{ $content }}
        </div>
    </div>
</div>
```
- Arti: Menampilkan kotak dropdown melayang (`z-50`) dengan animasi muncul/hilang lembut, sudut tajam (`rounded-none`), border 2px, dan shadow solid 4px; lalu menutup menu otomatis begitu salah satu item di dalamnya diklik.
- Fungsi: `style="display: none;"` menyembunyikan panel saat HTML awal dirender sebelum Alpine aktif (mencegah flash konten). Saat `open` bernilai `true`, Alpine melepas `display: none` dan menjalankan transisi opacity + scale.
- Kegunaan: Menyajikan daftar link akun (`{{ $content }}`) dengan gaya neo-brutalist yang serasi dengan seluruh tema panel admin dan landing.
- Manfaat & Dampak: Jika `style="display: none;"` dihapus, dropdown akan berkedip terbuka sebentar setiap kali halaman di-reload. Catatan lain: `@click="open = false"` pada panel membuat semua klik di dalam `$content` langsung menutup menu, jadi tidak cocok untuk form input interaktif di dalam dropdown kecuali memakai `@click.stop`.

**Catatan Baris Kritis**
- Baris 29: `style="display: none;"` berfungsi sebagai pengaman anti-FOUC (Flash of Unstyled Content) sebelum Alpine.js terinisialisasi; jika Alpine gagal dimuat karena error JS di halaman, seluruh isi dropdown tidak bisa dibuka sama sekali.

---

## `resources/views/components/flash-message.blade.php` (28 baris)

**Konteks File**
Komponen alert inline statis untuk menampilkan pesan flash `success`, `error`, dan daftar error validasi (`$errors`) di bagian atas halaman. Dipanggil sebagai `<x-flash-message />` pada 9 halaman admin: `admin/penyewa/{checkout,create,edit,index}`, `admin/profile/edit`, `admin/reservasi/{index,show}`, dan `admin/tagihan/{index,show}`. Berbeda dengan `<x-toast>`, pesan di sini tetap berada di dalam aliran dokumen dan tidak hilang otomatis.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Blok alert pesan sukses dari session
```blade
@if(session('success'))
    <div class="mb-6 p-4 bg-emerald-400 text-black border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
        <div class="flex items-center">
            <span class="mr-2 font-black text-lg">✅</span>
            <span class="font-black text-sm uppercase tracking-wider">{{ session('success') }}</span>
        </div>
    </div>
@endif
```
- Arti: Mengecek apakah ada flash session dengan kunci `'success'`, lalu merender kotak hijau emerald berborder tebal berisi pesan tersebut.
- Fungsi: Mengambil data sekali-pakai dari `session('success')` yang biasanya dikirim controller lewat `->with('success', '...')` dan menampilkannya dengan auto-escaping Blade.
- Kegunaan: Memberi tahu admin secara persisten bahwa aksi penting (misalnya simpan penyewa, checkout, konfirmasi pembayaran tagihan, atau verifikasi reservasi) berhasil dijalankan.
- Manfaat & Dampak: Warna kontras tinggi `bg-emerald-400 text-black` tetap terbaca jelas di mode terang maupun gelap tanpa berubah jadi redup. Jika blok ini dihapus, admin tidak akan melihat konfirmasi keberhasilan setelah redirect pada 9 halaman tersebut.

#### Baris 10-17: Blok alert pesan error umum dari session
```blade
@if(session('error'))
    <div class="mb-6 p-4 bg-red-400 text-black border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
        <div class="flex items-center">
            <span class="mr-2 font-black text-lg">❌</span>
            <span class="font-black text-sm uppercase tracking-wider">{{ session('error') }}</span>
        </div>
    </div>
@endif
```
- Arti: Struktur identik dengan blok sukses, tetapi khusus membaca kunci session `'error'` dengan latar belakang merah terang (`bg-red-400`).
- Fungsi: Menampilkan pesan kegagalan bisnis dari controller (seperti kamar tidak tersedia, status tagihan tidak valid, atau gagal proses transaksi).
- Kegunaan: Menginformasikan alasan penolakan aksi di modul penyewa, reservasi, dan tagihan admin.
- Manfaat & Dampak: Pemisahan warna hijau dan merah bikin admin langsung sadar hasilnya dalam sekejap mata. Karena tidak memakai `@elseif`, jika secara teknis `success` dan `error` sama-sama ada di session, keduanya tetap muncul berurutan tanpa saling menimpa.

#### Baris 19-28: Blok daftar error validasi form (`$errors`)
```blade
@if (isset($errors) && $errors->any())
    <div class="mb-6 p-4 bg-red-400 dark:bg-red-950 text-black dark:text-red-200 border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
        <div class="font-black text-sm mb-1 uppercase tracking-wider">⚠️ Terjadi kesalahan input:</div>
        <ul class="list-disc pl-5 text-xs font-bold space-y-1">
            @foreach ($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    </div>
@endif
```
- Arti: Memeriksa apakah objek `ViewErrorBag` (`$errors`) tersedia dan memuat minimal satu pesan validasi, lalu meloop seluruh pesan ke dalam daftar berpoin `<ul>`.
- Fungsi: Mengambil semua pesan kesalahan dari semua field form lewat `$errors->all()` dan merendernya aman di dalam `<li>{{ $error }}</li>`. Pengecekan `isset($errors)` melindungi komponen jika suatu saat dirender di luar middleware web standar (seperti preview atau test view terisolasi).
- Kegunaan: Merangkum seluruh error validasi form (contohnya di form tambah/edit penyewa atau checkout) di satu tempat paling atas halaman sehingga admin tidak perlu mencari-cari field mana yang gagal.
- Manfaat & Dampak: Menambahkan `isset($errors)` mencegah crash `Undefined variable $errors` pada rendering view tanpa `ShareErrorsFromSession`. Di dark mode, blok ini beralih ke `dark:bg-red-950 dark:text-red-200` supaya daftar teks panjang tidak terlalu menyilaukan mata.

**Catatan Baris Kritis**
- Baris 5, 14, dan 24: Seluruh output session dan error validasi memakai `{{ ... }}` (HTML-escaped), sehingga aman dari stored/reflected XSS meski pesan error mengandung input user.
- Baris 19: Pengecekan `isset($errors)` wajib dipertahankan supaya komponen tidak melempar exception saat dipanggil di konteks non-session.

---

## `resources/views/components/guest-chat-widget.blade.php` (96 baris)

**Konteks File**
Widget live chat mengambang khusus calon penghuni/tamu yang belum login (atau sedang menjelajah halaman publik). Komponen ini dipanggil satu kali di `resources/views/layouts/landing.blade.php` dan terhubung erat dengan skrip `resources/js/components/guest-chat.js` (dimuat lewat `@vite` di baris 95) serta tiga endpoint backend `guest-chat.start`, `guest-chat.messages`, dan `guest-chat.send`.

### Bedah Per Baris / Blok Kode

#### Baris 1-6: Container root dan injeksi konfigurasi route serta token CSRF
```blade
<div id="guest-chat-widget" 
     class="relative"
     data-start-route="{{ route('guest-chat.start') }}"
     data-messages-route="{{ route('guest-chat.messages') }}"
     data-send-route="{{ route('guest-chat.send') }}"
     data-csrf-token="{{ csrf_token() }}">
```
- Arti: Membungkus seluruh widget chat dengan ID `guest-chat-widget` dan menanamkan tiga URL endpoint API plus token CSRF Laravel ke atribut `data-*`.
- Fungsi: Saat halaman dimuat, `resources/js/components/guest-chat.js` membaca `widget.dataset.startRoute`, `messagesRoute`, `sendRoute`, dan `csrfToken` untuk mengirim request `fetch()` POST/GET dengan header `X-CSRF-TOKEN`.
- Kegunaan: Menjembatani URL routing Laravel sisi server dengan file JS terpisah tanpa harus menaruh hardcode URL atau menulis skrip inline di Blade.
- Manfaat & Dampak: Jika salah satu nama atribut `data-*` atau `id="guest-chat-widget"` diubah tanpa memperbarui `guest-chat.js`, widget langsung berhenti berfungsi (JS langsung `return` di awal). Memakai `route(...)` juga menjamin URL tetap benar kalau prefix route berubah.

#### Baris 7-12: Tombol floating toggle buka-tutup chat
```blade
    <!-- Floating Toggle Button -->
    <button id="guest-chat-toggle"
            aria-label="Tanya Admin Kost"
            class="fixed bottom-24 right-4 sm:bottom-6 sm:right-24 z-50 flex items-center justify-center w-14 h-14 bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black shadow-[4px_4px_0px_0px_#000000] hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[2px_2px_0px_0px_#000000] transition-all duration-200 cursor-pointer">
        <span class="text-2xl" id="toggle-icon">💬</span>
    </button>
```
- Arti: Tombol kotak kuning 56x56 piksel yang melayang tetap di sudut kanan bawah layar, diposisikan sedikit bergeser dari tombol WhatsApp mengambang (`bottom-24 right-4` di HP, `sm:bottom-6 sm:right-24` di layar lebar).
- Fungsi: Ketika diklik, listener di `guest-chat.js` membuka/menutup panel chat dan mengganti teks di dalam `#toggle-icon` antara ikon obrolan dan tanda silang `✕`.
- Kegunaan: Menjadi pintu masuk utama bagi pengunjung landing page untuk mengobrol langsung dengan admin tanpa pindah ke aplikasi WhatsApp.
- Manfaat & Dampak: Penempatan offset (`bottom-24` di mobile dan `sm:right-24` di desktop) sengaja menghindari tabrakan dengan `<x-wa-float-button>` yang menempati `bottom-6 right-6`. Jika koordinat posisi ini diubah sembarangan, dua tombol melayang akan saling menumpuk.

#### Baris 14-25: Kerangka panel jendela chat dan header bar
```blade
    <!-- Chat Panel Window -->
    <div id="guest-chat-window"
         class="fixed bottom-[168px] sm:bottom-24 right-4 sm:right-24 z-50 w-[calc(100vw-2rem)] max-w-[360px] h-[480px] bg-white border-4 border-black shadow-[8px_8px_0px_0px_#000000] flex flex-col transition-all duration-300 transform translate-y-10 opacity-0 pointer-events-none">
        
        <!-- Panel Header -->
        <div class="bg-yellow-400 text-black border-b-4 border-black p-4 flex justify-between items-center font-black uppercase tracking-wider text-xs sm:text-sm shrink-0">
            <div class="flex items-center gap-2">
                <span>⚡</span>
                <span>Tanya Admin Kost</span>
            </div>
            <button id="guest-chat-close" class="text-lg font-black hover:text-red-600 transition cursor-pointer">✕</button>
        </div>
```
- Arti: Kotak jendela chat berukuran maksimal 360x480 piksel yang awalnya tersembunyi di bawah (`translate-y-10 opacity-0 pointer-events-none`), lengkap dengan bilah judul kuning dan tombol tutup `#guest-chat-close`.
- Fungsi: `guest-chat.js` mengecek keberadaan kelas `pointer-events-none` untuk menentukan apakah jendela sedang terbuka atau tertutup, lalu menambah/menghapus kelas `translate-y-0 opacity-100` untuk animasi slide-up.
- Kegunaan: Menampilkan ruang percakapan kompak yang responsif di layar HP (`w-[calc(100vw-2rem)]`) sekaligus tetap proporsional di desktop.
- Manfaat & Dampak: Kelas `pointer-events-none` saat tertutup sangat penting; tanpanya, jendela chat yang transparan akan menghalangi klik pengguna pada konten landing page di belakangnya. `shrink-0` pada header menjaga judul tidak ikut terkompres saat pesan menumpuk.

#### Baris 27-61: Body panel dan State 1 (form identitas awal tamu)
```blade
        <!-- Panel Body (Dynamic State) -->
        <div class="flex-1 flex flex-col overflow-hidden bg-slate-50" id="guest-chat-body">
            
            <!-- STATE 1: Start Form -->
            <div id="guest-state-form" class="flex-1 p-5 flex flex-col justify-center space-y-4">
                <div class="text-center pb-2">
                    <span class="text-3xl block mb-2">👋</span>
                    <h4 class="font-black uppercase text-xs sm:text-sm tracking-tight">Ada Pertanyaan?</h4>
                    <p class="text-[11px] font-bold text-slate-500 mt-1 leading-relaxed">
                        Tanyakan apa saja seputar Asri Boarding House secara langsung pada admin kami di sini!
                    </p>
                </div>

                <div class="space-y-3">
                    <div>
                        <label for="guest-name" class="block text-[10px] font-black uppercase tracking-wider text-black mb-1">Nama Lengkap</label>
                        <input type="text" id="guest-name" placeholder="Masukkan nama Anda..." autocomplete="off"
                               class="w-full px-3 py-2 border-4 border-black bg-white text-xs font-bold text-black placeholder-slate-400 focus:outline-none focus:ring-4 focus:ring-yellow-400">
                    </div>
                    <div>
                        <label for="guest-phone" class="block text-[10px] font-black uppercase tracking-wider text-black mb-1">Nomor WhatsApp</label>
                        <input type="text" id="guest-phone" placeholder="Contoh: 0812XXXXXXXX" autocomplete="off"
                               class="w-full px-3 py-2 border-4 border-black bg-white text-xs font-bold text-black placeholder-slate-400 focus:outline-none focus:ring-4 focus:ring-yellow-400">
                    </div>
                </div>

                <div id="form-error" class="hidden text-[10px] font-black uppercase tracking-wider bg-red-500 text-white border-2 border-black p-2 text-center shadow-[2px_2px_0px_0px_#000000]">
                    Tolong isi data dengan benar.
                </div>

                <button id="guest-start-btn"
                        class="w-full bg-black hover:bg-yellow-400 text-white hover:text-black font-black py-2.5 border-4 border-black shadow-[3px_3px_0px_0px_#000000] active:translate-x-[1px] active:translate-y-[1px] active:shadow-[2px_2px_0px_0px_#000000] transition duration-150 text-xs uppercase tracking-wider cursor-pointer">
                    Mulai Chat 🚀
                </button>
            </div>
```
- Arti: Tampilan tahap pertama (`#guest-state-form`) yang meminta pengunjung mengisi Nama Lengkap (`#guest-name`) dan Nomor WhatsApp (`#guest-phone`), dilengkapi kotak pesan error tersembunyi (`#form-error`) dan tombol mulai (`#guest-start-btn`).
- Fungsi: Saat tombol `#guest-start-btn` diklik, `guest-chat.js` memvalidasi format nomor HP Indonesia (`08...`/`628...`/`+628...`), mengirim request JSON ke `guest-chat.start`, menyimpan `guest_chat_token` ke `localStorage` dan cookie, lalu menukar tampilan dari `#guest-state-form` ke `#guest-state-chat`.
- Kegunaan: Mengidentifikasi calon penyewa sehingga admin di dashboard tahu siapa yang menghubungi dan bisa menindaklanjuti via WhatsApp bila pengunjung sudah meninggalkan web.
- Manfaat & Dampak: Semua ID elemen (`guest-state-form`, `guest-name`, `guest-phone`, `form-error`, `guest-start-btn`) dikunci oleh `document.getElementById` di `guest-chat.js`. Mengubah satu ID saja akan mematahkan validasi atau membuat error gagal tampil.

#### Baris 63-93: State 2 (ruang chat aktif, input pesan, dan penutup obrolan)
```blade
            <!-- STATE 2: Active Chat -->
            <div id="guest-state-chat" class="hidden flex-1 flex flex-col overflow-hidden">
                <!-- Message List -->
                <div id="guest-messages-container" class="flex-1 overflow-y-auto p-4 space-y-4 flex flex-col">
                    <!-- Messages render here -->
                </div>

                <!-- Info/Warning Banner if Chat Closed -->
                <div id="guest-closed-banner" class="hidden bg-yellow-100 text-yellow-900 p-2 border-t-2 border-b-2 border-black text-center text-[10px] font-bold uppercase tracking-wider shrink-0">
                    🔒 Chat telah diselesaikan. Kirim pesan untuk membuka kembali.
                </div>

                <!-- Message Input Form -->
                <div id="guest-chat-input-container" class="p-3 border-t-4 border-black bg-white flex gap-2 items-center shrink-0">
                    <input type="text" id="guest-message-input" placeholder="Tulis pertanyaan Anda..." autocomplete="off" maxlength="1000"
                           class="flex-grow px-3 py-2 border-4 border-black bg-white text-xs font-bold text-black placeholder-slate-400 focus:outline-none focus:ring-4 focus:ring-yellow-400 disabled:opacity-75 disabled:cursor-not-allowed">
                    <button id="guest-send-btn"
                            class="bg-black hover:bg-yellow-400 text-white hover:text-black border-4 border-black font-black w-10 h-10 flex items-center justify-center shadow-[2px_2px_0px_0px_#000000] active:translate-x-[1px] active:translate-y-[1px] active:shadow-[1px_1px_0px_0px_#000000] transition cursor-pointer disabled:opacity-75 disabled:cursor-not-allowed">
                        ✈️
                    </button>
                </div>

                <!-- Readonly Closed Container -->
                <div id="guest-closed-container" class="hidden p-4 border-t-4 border-black bg-red-100 text-red-600 text-center text-xs font-black uppercase tracking-wider shrink-0">
                    🔒 Obrolan ini telah ditutup secara permanen oleh Admin.
                </div>
            </div>

        </div>
    </div>
</div>
```
- Arti: Area ruang obrolan aktif (`#guest-state-chat`) yang awalnya berkelas `hidden`, berisi daftar gelembung pesan yang bisa digulir (`#guest-messages-container`), banner status selesai (`#guest-closed-banner`), kolom ketik dengan batas 1000 karakter (`#guest-message-input`), tombol kirim (`#guest-send-btn`), dan blok penutup permanen (`#guest-closed-container`).
- Fungsi: `guest-chat.js` melakukan polling berkala (4 hingga 8 detik) ke `guest-chat.messages` dan menyuntikkan gelembung pesan (atau tombol pertanyaan cepat jika chat masih kosong) ke `#guest-messages-container`. Saat status obrolan dari server berubah menjadi `'closed'`, JS menyembunyikan `#guest-chat-input-container` dan menampilkan `#guest-closed-container`.
- Kegunaan: Memfasilitasi tanya-jawab dua arah secara real-time (via polling) antara tamu landing page dan admin kost, sekaligus mencegah pengiriman pesan lanjutan jika sesi sudah ditutup permanen oleh admin.
- Manfaat & Dampak: Atribut `maxlength="1000"` membatasi ukuran pesan langsung di sisi browser sebelum mengenai validasi backend. Perhatikan juga bahwa `#guest-closed-banner` pada implementasi `guest-chat.js` saat ini selalu dipertahankan tersembunyi karena penutupan chat diperlakukan permanen via `#guest-closed-container`.

#### Baris 95-96: Injeksi aset Vite untuk kontroler JS chat tamu
```blade
@vite(['resources/js/components/guest-chat.js'])
```
- Arti: Memerintahkan Laravel Vite memuat modul JavaScript `resources/js/components/guest-chat.js` khusus saat komponen ini dirender.
- Fungsi: Menyisipkan tag `<script type="module">` hasil build Vite (atau dev server saat lokal) tepat di bawah markup widget.
- Kegunaan: Memisahkan bundle JS chat tamu dari halaman admin dan penyewa sehingga skrip chat hanya terunduh di halaman publik yang memakai `layouts/landing.blade.php`.
- Manfaat & Dampak: Menghemat ukuran payload JS di panel internal. Namun, karena memakai `@vite` langsung di dalam komponen tanpa `@once`, pastikan `<x-guest-chat-widget />` hanya dirender sekali per halaman agar skrip dan event listener tidak terpasang ganda.

**Catatan Baris Kritis**
- Baris 6: `data-csrf-token="{{ csrf_token() }}"` menanamkan token CSRF ke DOM untuk request `fetch()` POST. Jika halaman dibiarkan terbuka melebihi masa hidup sesi Laravel, token ini bisa kedaluwarsa (HTTP 419) sampai halaman di-refresh.
- Baris 1-93: Seluruh 13 atribut `id` (mulai dari `guest-chat-widget` sampai `guest-closed-container`) menjadi kontrak langsung dengan `resources/js/components/guest-chat.js`. Perubahan nama ID tanpa sinkronisasi ke file JS akan memutus fitur chat.
- Baris 95: Pastikan `resources/js/components/guest-chat.js` selalu terdaftar di `vite.config.js` agar tidak muncul error `ViteManifestNotFoundException` atau missing entry saat build produksi.

---

## `resources/views/components/icon.blade.php` (19 baris)

**Konteks File**
Kamus ikon vektor mini berbasis Heroicons outline yang dipanggil sebagai `<x-icon name="..." />` pada `resources/views/admin/peraturan/index.blade.php` dan `resources/views/penyewa/peraturan.blade.php`. Komponen ini menerjemahkan nama string ikon yang tersimpan di database tabel peraturan kos menjadi elemen `<svg>` yang konsisten ukuran dan ketebalan garisnya.

### Bedah Per Baris / Blok Kode

#### Baris 1: Deklarasi prop nama ikon
```blade
@props(['name'])
```
- Arti: Menerima satu properti wajib bernama `name` untuk memilih ikon mana yang harus digambar.
- Fungsi: Mengekstrak nilai atribut `name="..."` ke variabel `$name` dan mencegahnya tercetak sebagai atribut HTML pada tag `<svg>`.
- Kegunaan: Memungkinkan halaman tata tertib kost merender ikon berdasarkan kolom nama ikon di record peraturan (misalnya `sparkles`, `moon`, `no-symbol`).
- Manfaat & Dampak: Pemisahan ini menjaga kode view pemanggil tetap bersih daripada menempel ratusan karakter path SVG berulang kali.

#### Baris 3-15: Peta asosiatif path SVG bawaan
```blade
@php
    $icons = [
        'sparkles' => '<path stroke-linecap="round" stroke-linejoin="round" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />',
        'bolt' => '<path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />',
        'computer-desktop' => '<path stroke-linecap="round" stroke-linejoin="round" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />',
        'credit-card' => '<path stroke-linecap="round" stroke-linejoin="round" d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z" />',
        'exclamation-triangle' => '<path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />',
        'user-group' => '<path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />',
        'shield-alert' => '<path stroke-linecap="round" stroke-linejoin="round" d="M20.618 5.984A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016M12 9v4m0 4h.01" />',
        'no-symbol' => '<path stroke-linecap="round" stroke-linejoin="round" d="M18.364 18.364A9 9 0 005.636 5.636m12.728 12.728A9 9 0 015.636 5.636m12.728 12.728L5.636 5.636" />',
        'moon' => '<path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />',
    ];
@endphp
```
- Arti: Daftar 9 ikon yang diizinkan (`sparkles`, `bolt`, `computer-desktop`, `credit-card`, `exclamation-triangle`, `user-group`, `shield-alert`, `no-symbol`, dan `moon`), masing-masing dipetakan ke markup `<path ... />` SVG.
- Fungsi: Menyimpan kamus whitelist di memori PHP sehingga lookup ikon berjalan dalam waktu konstan $O(1)$ tanpa mengakses file disk tambahan.
- Kegunaan: Mewakili kategori aturan kos seperti kebersihan (`sparkles`), listrik (`bolt`), pembayaran (`credit-card`), tamu (`user-group`), larangan (`no-symbol`), hingga jam malam (`moon`).
- Manfaat & Dampak: Karena hanya key yang terdaftar di array `$icons` yang bisa keluar sebagai HTML, nilai `$name` asing dari database tidak bisa menyusupkan tag HTML liar. Kalau nanti admin menambah pilihan ikon baru di form peraturan, key barunya juga wajib didaftarkan ke array ini.

#### Baris 17-19: Wrapper SVG dan cetak path tanpa escape
```blade
<svg {{ $attributes->merge(['class' => 'w-6 h-6', 'fill' => 'none', 'stroke' => 'currentColor', 'viewBox' => '0 0 24 24', 'stroke-width' => '2', 'xmlns' => 'http://www.w3.org/2000/svg']) }}>
    {!! $icons[$name] ?? '' !!}
</svg>
```
- Arti: Membungkus elemen `<path>` terpilih ke dalam `<svg>` berukuran default 24x24 (`w-6 h-6`) dengan garis luar `stroke-width="2"` yang warnanya mengikuti `currentColor`.
- Fungsi: `$attributes->merge(...)` mengizinkan pemanggil mengganti ukuran (misalnya `class="w-5 h-5"`) atau ketebalan stroke. Operator `?? ''` merender SVG kosong alih-alih melempar error jika `$name` tidak ditemukan di daftar.
- Kegunaan: Menjaga semua ikon peraturan tampil seragam baik di tabel manajemen admin maupun di daftar peraturan yang dibaca penyewa.
- Manfaat & Dampak: `{!! ... !!}` diperlukan agar tag `<path>` benar-benar diparsing browser sebagai elemen SVG, bukan teks literal `&lt;path...`. Fallback `''` bikin halaman tidak crash walau ada data lama di DB yang nama ikonnya salah ketik.

**Catatan Baris Kritis**
- Baris 18: Menggunakan unescaped output `{!! $icons[$name] ?? '' !!}`. Saat ini aman karena nilai selalu berasal dari array whitelist hardcoded di baris 4-14, bukan langsung mencetak `$name`; jangan pernah mengubahnya untuk mencetak string SVG mentah dari database atau input user.

---

## `resources/views/components/input-error.blade.php` (9 baris)

**Konteks File**
Komponen daftar pesan kesalahan validasi tepat di bawah kolom input. Ini salah satu komponen paling sering dipakai di proyek: dipanggil di 15 file view, mencakup seluruh form autentikasi (`login`, `register`, `forgot-password`, `reset-password`, serta varian `admin-*` dan `penyewa-*`), `admin/profile/edit.blade.php`, ketiga partial di `resources/views/profile/partials/`, dan di dalam komponen `<x-auth.password-input>`.

### Bedah Per Baris / Blok Kode

#### Baris 1: Deklarasi prop messages
```blade
@props(['messages'])
```
- Arti: Menerima daftar pesan error validasi (biasanya hasil `$errors->get('email')` atau `$errors->userDeletion->get('password')`).
- Fungsi: Menyimpan nilai prop ke variabel `$messages` tanpa mencetaknya sebagai atribut HTML pada tag `<ul>`.
- Kegunaan: Menampung satu atau beberapa pesan error per field dari `MessageBag` Laravel.
- Manfaat & Dampak: Mempermudah setiap form menampilkan error per input cukup dengan satu baris tag Blade.

#### Baris 3-9: Render kondisional daftar error validasi
```blade
@if ($messages)
    <ul {{ $attributes->merge(['class' => 'text-sm text-red-600 space-y-1']) }}>
        @foreach ((array) $messages as $message)
            <li>{{ $message }}</li>
        @endforeach
    </ul>
@endif
```
- Arti: Jika `$messages` tidak kosong, tampilkan daftar `<ul>` teks merah berisi setiap pesan kesalahan yang ada.
- Fungsi: Melakukan type-casting `(array) $messages` sebelum iterasi `@foreach`, sehingga baik string tunggal maupun array pesan validasi dari Laravel bisa diproses tanpa error `foreach() argument must be of type array|object`.
- Kegunaan: Menampilkan umpan balik spesifik seperti "Email tidak ditemukan" atau "Kata sandi minimal 8 karakter" tepat di bawah field terkait.
- Manfaat & Dampak: Saat `$messages` berupa array kosong `[]` (kondisi normal sebelum submit), `@if ($messages)` bernilai `false` sehingga tidak ada elemen `<ul>` kosong yang menyisakan margin aneh di layout form.

**Catatan Baris Kritis**
- Baris 6: Mencetak `$message` dengan `{{ $message }}` (auto-escaped) sehingga pesan validasi yang mengulang input user tetap aman dari XSS.

---

## `resources/views/components/input-label.blade.php` (5 baris)

**Konteks File**
Komponen label input bergaya neo-brutalist (huruf kapital ekstra tebal, tracking lebar, tidak bisa diseleksi klik ganda) hasil restyling dari komponen bawaan Laravel Breeze. Pada kondisi proyek saat ini, sebagian besar form admin dan auth menulis tag `<label class="admin-label">` atau kelas inline secara langsung sehingga `<x-input-label>` belum dipanggil di view produksi aktif, namun tetap tersedia sebagai bagian dari pustaka komponen form standar.

### Bedah Per Baris / Blok Kode

#### Baris 1-5: Prop nilai teks dan tag label dengan fallback slot
```blade
@props(['value'])

<label {{ $attributes->merge(['class' => 'block text-xs font-extrabold uppercase tracking-wider text-slate-900 dark:text-slate-200 mb-1.5 select-none']) }}>
    {{ $value ?? $slot }}
</label>
```
- Arti: Mendefinisikan prop opsional `value` dan merender elemen `<label>` dengan tipografi kapital tegas yang bisa diisi lewat atribut `value="..."` ataupun lewat isi slot di antara tag pembuka dan penutup.
- Fungsi: Operator null-coalescing `{{ $value ?? $slot }}` memprioritaskan prop `value` jika ada; bila tidak dikirim, otomatis jatuh ke isi `$slot`. Atribut seperti `for="email"` dan kelas tambahan diteruskan lewat `$attributes->merge(...)`.
- Kegunaan: Memberi dua cara penulisan fleksibel untuk label input form: ringkas `<x-input-label for="email" value="Email" />` atau kompleks saat butuh ikon/tanda bintang wajib di dalam slot.
- Manfaat & Dampak: Kelas `select-none` mencegah teks label ikut ter-highlight biru ketika pengguna mengklik cepat di sekitar form. Jika `$attributes->merge` tidak meneruskan atribut `for`, mengklik label tidak akan memindahkan fokus kursor ke kotak input pasangannya.

**Catatan Baris Kritis**
- File ini murni wrapper tag `<label>` 5 baris dengan escaping standar Blade, tidak memiliki jalur logika sensitif.

---

## `resources/views/components/modal.blade.php` (81 baris)

**Konteks File**
Komponen dialog modal global berbasis Alpine.js lengkap dengan penguncian scroll halaman, focus trap keyboard, dan dukungan event window `open-modal` / `close-modal`. Di `asri-boarding-house`, komponen ini dipanggil di `resources/views/profile/partials/delete-user-form.blade.php` sebagai `<x-modal name="confirm-user-deletion" :show="$errors->userDeletion->isNotEmpty()" focusable>` untuk konfirmasi penghapusan akun penyewa/user.

### Bedah Per Baris / Blok Kode

#### Baris 1-5: Deklarasi prop identitas modal, state awal, dan lebar maksimal
```blade
@props([
    'name',
    'show' => false,
    'maxWidth' => '2xl'
])
```
- Arti: Menerima nama unik modal (`name`), status tampil awal (`show`, default `false`), dan ukuran lebar dialog (`maxWidth`, default `'2xl'`).
- Fungsi: `name` menjadi kunci pencocokan saat ada komponen lain memancarkan event `$dispatch('open-modal', 'confirm-user-deletion')`, sedangkan `show` memungkinkan modal langsung terbuka setelah redirect validasi gagal.
- Kegunaan: Pada form hapus akun, `:show="$errors->userDeletion->isNotEmpty()"` membuat modal langsung terbuka lagi jika password konfirmasi yang dimasukkan user salah.
- Manfaat & Dampak: Tanpa prop `show`, pengguna yang salah ketik password di dalam modal tidak akan melihat pesan error-nya karena modal kembali tertutup setelah reload halaman.

#### Baris 7-15: Pemetaan ukuran `maxWidth` ke kelas responsif Tailwind
```blade
@php
$maxWidth = [
    'sm' => 'sm:max-w-sm',
    'md' => 'sm:max-w-md',
    'lg' => 'sm:max-w-lg',
    'xl' => 'sm:max-w-xl',
    '2xl' => 'sm:max-w-2xl',
][$maxWidth];
@endphp
```
- Arti: Menerjemahkan alias ukuran pendek (`sm` hingga `2xl`) menjadi kelas `sm:max-w-*` Tailwind.
- Fungsi: Melakukan lookup langsung pada array asosiatif menggunakan kunci `$maxWidth` lalu menimpa variabel `$maxWidth` itu sendiri dengan string kelas hasilnya.
- Kegunaan: Memastikan semua kelas `sm:max-w-*` tertulis utuh agar tidak terbuang oleh proses purge CSS Tailwind.
- Manfaat & Dampak: Karena tidak memakai `?? 'sm:max-w-2xl'`, mengirim nilai di luar 5 opsi itu (misalnya `maxWidth="3xl"`) akan langsung melempar PHP `ErrorException: Undefined array key`.

#### Baris 17-36: State Alpine.js dan fungsi focus trap keyboard
```blade
<div
    x-data="{
        show: @js($show),
        focusables() {
            let selector = 'a, button, input:not([type=\'hidden\']), textarea, select, details, [tabindex]:not([tabindex=\'-1\'])'
            return [...$el.querySelectorAll(selector)].filter(el => !el.hasAttribute('disabled') && el.offsetWidth > 0)
        },
        firstFocusable() { return this.focusables()[0] },
        lastFocusable() { return this.focusables().slice(-1)[0] },
        nextFocusable() {
            let list = this.focusables();
            let index = list.indexOf(document.activeElement);
            return list[index + 1] || this.firstFocusable();
        },
        prevFocusable() {
            let list = this.focusables();
            let index = list.indexOf(document.activeElement);
            return index <= 0 ? this.lastFocusable() : list[index - 1];
        }
    }"
```
- Arti: Menginisialisasi state Alpine `show` dari nilai PHP `@js($show)` beserta lima helper JavaScript untuk mendata elemen interaktif yang terlihat di dalam modal dan memutar fokus tombol Tab maju/mundur.
- Fungsi: `focusables()` memindai seluruh link, tombol, dan input aktif di dalam elemen modal (`$el`) sambil menyaring elemen `disabled` dan elemen tersembunyi (`offsetWidth > 0`). `nextFocusable()` dan `prevFocusable()` memutar indeks kembali ke awal/akhir saat mencapai ujung daftar.
- Kegunaan: Menjaga fokus keyboard tetap berada di dalam kotak konfirmasi hapus akun saat user menekan Tab atau Shift+Tab, sehingga fokus tidak bocor ke tombol halaman di belakang backdrop.
- Manfaat & Dampak: Penggunaan `@js($show)` menjamin boolean PHP `true`/`false` dikonversi aman menjadi literal JS. Pengecekan `el.offsetWidth > 0` menghindari fokus mendarat di elemen yang sedang `display: none`.

#### Baris 37-44: Watcher `show` untuk mengunci scroll body dan auto-focus
```blade
    x-init="$watch('show', value => {
        if (value) {
            document.body.classList.add('overflow-y-hidden');
            {{ $attributes->has('focusable') ? 'setTimeout(() => firstFocusable().focus(), 100)' : '' }}
        } else {
            document.body.classList.remove('overflow-y-hidden');
        }
    })"
```
- Arti: Memantau setiap perubahan state `show`; saat modal dibuka, scroll vertikal `<body>` dikunci dan (bila atribut `focusable` dipasang) elemen fokus pertama otomatis difokuskan setelah jeda 100 ms; saat ditutup, scroll dikembalikan.
- Fungsi: Menambah/menghapus kelas Tailwind `overflow-y-hidden` di `document.body`. Ekspresi Blade `{{ $attributes->has('focusable') ? ... : '' }}` menyisipkan kode `setTimeout` hanya jika pemanggil menyertakan flag `focusable`.
- Kegunaan: Mencegah halaman latar ikut bergulir saat dialog terbuka, dan langsung menaruh kursor ke kolom input password pada modal hapus akun.
- Manfaat & Dampak: Jeda 100 ms memberi waktu agar elemen yang semula `display: none` tampil lebih dulu sebelum `.focus()` dipanggil. Satu catatan halus: jika modal terbuka dengan `:show="true"` sejak awal render, `$watch` tidak otomatis terpicu sampai nilai `show` berubah, sehingga `overflow-y-hidden` baru aktif pada transisi berikutnya; selain itu, bila modal diberi atribut `focusable` tetapi tidak punya satu pun elemen fokus, `firstFocusable().focus()` bisa melempar `TypeError`.

#### Baris 45-54: Event listener global, navigasi keyboard, dan overlay pembungkus
```blade
    x-on:open-modal.window="$event.detail == '{{ $name }}' ? show = true : null"
    x-on:close-modal.window="$event.detail == '{{ $name }}' ? show = false : null"
    x-on:close.stop="show = false"
    x-on:keydown.escape.window="show = false"
    x-on:keydown.tab.prevent="$event.shiftKey || nextFocusable().focus()"
    x-on:keydown.shift.tab.prevent="prevFocusable().focus()"
    x-show="show"
    class="fixed inset-0 overflow-y-auto px-4 py-6 sm:px-0 z-50"
    style="display: {{ $show ? 'block' : 'none' }};"
>
```
- Arti: Mendaftarkan listener window untuk membuka/menutup modal berdasarkan nama, tombol Escape untuk menutup, pencegahan perilaku Tab default demi focus trap, dan kontainer overlay full-screen `z-50`.
- Fungsi: Saat tombol di luar modal menjalankan `$dispatch('open-modal', 'confirm-user-deletion')`, event naik ke `window` dan modal dengan `$name` cocok mengubah `show = true`. Di dalam modal, tombol Batal cukup memanggil `$dispatch('close')` yang ditangkap `x-on:close.stop`.
- Kegunaan: Memisahkan tombol pemicu dari markup modal sehingga tombol bisa diletakkan di mana saja dalam halaman tanpa perlu berbagi `x-data` induk yang sama.
- Manfaat & Dampak: `style="display: {{ $show ? 'block' : 'none' }};"` mencegah kedipan modal sebelum Alpine siap. Namun perhatikan baris 49-50: karena `x-on:keydown.tab.prevent` tidak memeriksa `show`, listener tersebut tetap aktif hanya jika elemen di dalam div modal sedang fokus (aman saat modal tersembunyi karena tidak ada child yang bisa difokus).

#### Baris 55-67: Lapisan backdrop semi-transparan yang menutup modal saat diklik
```blade
    <div
        x-show="show"
        class="fixed inset-0 transform transition-all"
        x-on:click="show = false"
        x-transition:enter="ease-out duration-300"
        x-transition:enter-start="opacity-0"
        x-transition:enter-end="opacity-100"
        x-transition:leave="ease-in duration-200"
        x-transition:leave-start="opacity-100"
        x-transition:leave-end="opacity-0"
    >
        <div class="absolute inset-0 bg-gray-500 opacity-75"></div>
    </div>
```
- Arti: Layar penutup abu-abu semi-transparan (`opacity-75`) yang menutupi seluruh viewport di belakang kotak dialog dan langsung menutup modal ketika diklik.
- Fungsi: Menjalankan animasi fade-in 300 ms saat muncul dan fade-out 200 ms saat hilang, serta mengubah `show = false` lewat `x-on:click`.
- Kegunaan: Memberi fokus visual penuh pada dialog konfirmasi sekaligus menyediakan jalan keluar intuitif dengan mengklik area luar kotak.
- Manfaat & Dampak: Backdrop berada di elemen saudara sebelum kotak konten modal, bukan membungkus konten modal, jadi klik di dalam kotak dialog tidak salah memicu `x-on:click="show = false"` pada backdrop.

#### Baris 69-81: Kotak dialog neo-brutalist dan render `$slot`
```blade
    <div
        x-show="show"
        class="mb-6 bg-white dark:bg-slate-800 rounded-none border-4 border-black dark:border-white shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] dark:shadow-[8px_8px_0px_0px_rgba(255,255,255,1)] overflow-hidden transform transition-all sm:w-full {{ $maxWidth }} sm:mx-auto"
        x-transition:enter="ease-out duration-300"
        x-transition:enter-start="opacity-0 translate-y-4 sm:translate-y-0 sm:scale-95"
        x-transition:enter-end="opacity-100 translate-y-0 sm:scale-100"
        x-transition:leave="ease-in duration-200"
        x-transition:leave-start="opacity-100 translate-y-0 sm:scale-100"
        x-transition:leave-end="opacity-0 translate-y-4 sm:translate-y-0 sm:scale-95"
    >
        {{ $slot }}
    </div>
</div>
```
- Arti: Kotak modal utama dengan sudut siku tajam (`rounded-none`), border 4px, shadow solid 8px, adaptasi dark mode, lebar sesuai `{{ $maxWidth }}`, dan animasi slide/scale.
- Fungsi: Menampilkan seluruh markup yang dikirim di antara `<x-modal>...</x-modal>` lewat `{{ $slot }}` (seperti form `<form method="post">` konfirmasi hapus akun).
- Kegunaan: Membungkus konten dialog agar kontras dan konsisten dengan estetika neo-brutalist seluruh aplikasi.
- Manfaat & Dampak: Karena container induk memakai `overflow-y-auto`, isi modal yang tinggi di layar HP tetap bisa digulir ke bawah tanpa terpotong layar.

**Catatan Baris Kritis**
- Baris 8-14: Lookup array `[$maxWidth]` tidak punya fallback `??`, sehingga memasukkan ukuran selain `sm`/`md`/`lg`/`xl`/`2xl` akan langsung menyebabkan error PHP 500.
- Baris 45-46: Nilai `$name` disisipkan ke dalam literal string JS `'{{ $name }}'`. Selama `$name` berupa konstanta statis dari view seperti `'confirm-user-deletion'` tidak ada masalah, tapi jangan pernah mengisi prop `name` dengan string dinamis input user karena berisiko merusak ekspresi Alpine/JS injection.
- Baris 40: `firstFocusable().focus()` mengasumsikan modal yang diberi atribut `focusable` pasti berisi minimal satu elemen interaktif yang terlihat; jika kosong, muncul error runtime JS di console.

---

## `resources/views/components/nav-link.blade.php` (11 baris)

**Konteks File**
Komponen tautan menu navigasi desktop (horizontal) yang dipanggil sebagai `<x-nav-link :href="..." :active="...">` di `resources/views/layouts/navigation.blade.php` untuk bar navigasi atas pengguna yang sedang login. Komponen ini berpasangan dengan `<x-responsive-nav-link>` yang mengurus tampilan versi menu mobile.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Deklarasi prop active dan penentuan kelas aktif/nonaktif
```blade
@props(['active'])

@php
$classes = ($active ?? false)
            ? 'inline-flex items-center px-1 pt-1 border-b-4 border-yellow-400 text-sm font-black uppercase tracking-wider text-black focus:outline-none transition duration-150 ease-in-out'
            : 'inline-flex items-center px-1 pt-1 border-b-4 border-transparent text-sm font-bold uppercase tracking-wider text-gray-500 hover:text-black hover:border-yellow-400 focus:outline-none transition duration-150 ease-in-out';
@endphp
```
- Arti: Mengecek apakah prop boolean `$active` bernilai benar; jika aktif, link mendapat garis bawah kuning 4px dan teks hitam sangat tebal (`font-black`), sedangkan jika tidak aktif garis bawahnya transparan dan teksnya abu-abu yang berubah hitam saat hover.
- Fungsi: Ekspresi ternary PHP menyiapkan string kelas lengkap `$classes` dengan fallback `false` bila pemanggil lupa mengirim prop `active`.
- Kegunaan: Memberi penanda visual halaman mana yang sedang dibuka user pada top navigation bar (`request()->routeIs(...)`).
- Manfaat & Dampak: Keduanya memakai `border-b-4` (kuning vs transparan), jadi saat user mengarahkan kursor ke menu nonaktif tidak terjadi pergeseran tinggi (layout shift) sama sekali.

#### Baris 9-11: Render elemen tautan dan slot teks menu
```blade
<a {{ $attributes->merge(['class' => $classes]) }}>
    {{ $slot }}
</a>
```
- Arti: Mencetak tag `<a>` sambil menggabungkan kelas status aktif/nonaktif dengan atribut `href` dan atribut opsional lain dari pemanggil.
- Fungsi: Blade menyuntikkan `href` serta label tautan dari `$slot`.
- Kegunaan: Merender setiap item navigasi utama desktop dengan gaya tipografi seragam.
- Manfaat & Dampak: Karena `focus:outline-none` dipakai tanpa gaya `focus-visible` pengganti, pengguna keyboard mungkin kesulitan melihat fokus pada link navigasi ini jika suatu saat dilakukan audit aksesibilitas.

**Catatan Baris Kritis**
- File ini hanya memetakan boolean `$active` menjadi kelas Tailwind untuk tag `<a>`; tidak ada operasi database, sesi, atau celah keamanan.

---

## `resources/views/components/primary-button.blade.php` (4 baris)

**Konteks File**
Komponen tombol aksi utama berwarna kuning terang khas neo-brutalist (`bg-yellow-400`), hasil adaptasi dari komponen default Laravel Breeze. Seperti `danger-button`, sebagian besar halaman admin dan auth saat ini lebih sering memakai kelas CSS `.admin-btn-primary` atau utilitas Tailwind langsung sehingga `<x-primary-button>` belum dipanggil di Blade view aktif, tetapi tetap tersedia sebagai komponen standar siap pakai.

### Bedah Per Baris / Blok Kode

#### Baris 1-4: Tombol submit utama kuning neo-brutalist
```blade
<button {{ $attributes->merge(['type' => 'submit', 'class' => 'inline-flex items-center justify-center px-4 py-2.5 min-h-[44px] bg-yellow-400 hover:bg-yellow-300 active:bg-yellow-500 text-black font-black text-xs uppercase tracking-wider border-4 border-black shadow-[4px_4px_0px_0px_#000000] hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[2px_2px_0px_0px_#000000] active:translate-x-[4px] active:translate-y-[4px] active:shadow-none focus:outline-none focus-visible:outline-3 focus-visible:outline-blue-600 dark:focus-visible:outline-blue-400 focus-visible:outline-offset-2 transition-all duration-150 cursor-pointer disabled:opacity-50 disabled:cursor-not-allowed']) }}>
    {{ $slot }}
</button>
```
- Arti: Merender tombol `<button>` dengan default `type="submit"`, warna latar kuning menyala, border 4px hitam, bayangan kotak 4px yang memendek saat di-hover dan rata saat diklik, serta dukungan state `disabled`.
- Fungsi: Menggabungkan atribut tambahan dari pemanggil (termasuk override `type`, `class`, `disabled`, atau event Alpine) dan mencetak isi label tombol lewat `{{ $slot }}`.
- Kegunaan: Disiapkan untuk tombol aksi primer pada form seperti Simpan, Masuk, atau Kirim apabila developer ingin memakai komponen Blade standar.
- Manfaat & Dampak: Kontras teks hitam di atas latar `bg-yellow-400` punya rasio keterbacaan sangat tinggi, dan indikator `focus-visible:outline-3` biru memastikan pengguna keyboard tetap melihat tombol mana yang aktif. Sama seperti `danger-button`, default `type="submit"` perlu dioverride ke `type="button"` bila tombol dipasang di dalam form tanpa niat mengirim form.

**Catatan Baris Kritis**
- Baris 1: Default `'type' => 'submit'` berpotensi memicu submit form tidak diinginkan bila dipakai sebagai tombol non-submit di dalam elemen `<form>` tanpa menambahkan `type="button"`.

---

## `resources/views/components/reservation-status-badge.blade.php` (19 baris)

**Konteks File**
Komponen lencana status reservasi khusus panel admin yang dipanggil sebagai `<x-reservation-status-badge :status="$reservasi->status" />` di `resources/views/admin/reservasi/index.blade.php` dan `resources/views/admin/reservasi/show.blade.php`. Komponen ini bergantung pada kelas warna `.admin-badge` dan varian `.admin-badge-*` yang didefinisikan di `resources/css/app.css` (baris 254-264).

### Bedah Per Baris / Blok Kode

#### Baris 1: Deklarasi prop status dengan default null
```blade
@props(['status' => null])
```
- Arti: Menerima string status reservasi dari model `Reservasi`, dengan nilai bawaan `null` jika tidak dikirim.
- Fungsi: Memastikan variabel `$status` selalu terdefinisi walau data relasi atau kolom status di record sedang kosong.
- Kegunaan: Mencegah error saat menampilkan baris reservasi di tabel daftar maupun halaman detail admin.
- Manfaat & Dampak: Aman menghadapi data historis atau hasil query yang bernilai `null`.

#### Baris 3-14: Normalisasi teks status, pemetaan warna badge, dan label tampilan
```blade
@php
    $normalizedStatus = strtolower(trim((string) $status));
    $badgeClass = match($normalizedStatus) {
        'pending'      => 'admin-badge-warning',
        'dp'           => 'admin-badge-info',
        'lunas'        => 'admin-badge-success',
        'dikonfirmasi' => 'admin-badge-neutral',
        'batal'        => 'admin-badge-danger',
        default        => 'admin-badge-neutral',
    };
    $displayLabel = $normalizedStatus !== '' ? strtoupper($normalizedStatus) : 'N/A';
@endphp
```
- Arti: Membersihkan spasi serta mengubah status menjadi huruf kecil dulu sebelum mencocokkannya dengan 5 warna badge semantik, lalu mengubah labelnya menjadi huruf kapital semua (atau `'N/A'` jika kosong).
- Fungsi: Ekspresi `match` memetakan `'pending'` ke amber (`admin-badge-warning`), `'dp'` ke cyan (`admin-badge-info`), `'lunas'` ke emerald (`admin-badge-success`), `'dikonfirmasi'` dan nilai tak dikenal ke abu-abu netral (`admin-badge-neutral`), serta `'batal'` ke merah (`admin-badge-danger`). Casting `(string) $status` mencegah deprecation warning PHP 8.1+ ketika `$status` bernilai `null`.
- Kegunaan: Menjaga konsistensi warna status reservasi antara halaman tabel indeks dan halaman detail reservasi tanpa duplikasi `if/elseif` di dua view berbeda.
- Manfaat & Dampak: Normalisasi `strtolower(trim(...))` bikin tampilan tetap akurat walau di database ada perbedaan kapitalisasi seperti `'Lunas'` atau `'DP '`. Jika suatu saat sistem menambah status baru (misalnya `'expired'`), status itu otomatis jatuh ke `admin-badge-neutral` alih-alih melempar `UnhandledMatchError`.

#### Baris 16-19: Render elemen span badge neo-brutalist
```blade
<span {{ $attributes->merge(['class' => "admin-badge {$badgeClass} inline-block font-black text-[10px] uppercase tracking-wider px-2 py-0.5 border-2 border-black shadow-[2px_2px_0px_0px_#000000]"]) }}>
    {{ $displayLabel }}
</span>
```
- Arti: Merender pill kotak tajam berborder 2px hitam dengan bayangan 2px, kelas warna dinamis `{$badgeClass}`, dan teks status kapital di dalamnya.
- Fungsi: Menggabungkan kelas dasar badge dengan atribut tambahan dari pemanggil (misalnya `class="text-xs px-3 py-1"` di halaman detail) dan mencetak `$displayLabel` secara aman.
- Kegunaan: Memudahkan admin memindai status pembayaran calon penyewa (masih pending, sudah DP, lunas, dikonfirmasi, atau batal) hanya dari warna kotaknya.
- Manfaat & Dampak: Karena warna badge diatur lewat kelas terpusat di `resources/css/app.css`, mengganti palet warna satu status cukup diedit di satu lokasi CSS saja.

**Catatan Baris Kritis**
- Baris 5-12: Daftar status pada `match` harus tetap sinkron dengan enum/konstanta status di model `Reservasi` dan migrasi database. Jika nilai status di backend berubah nama (misalnya `'cancelled'` bukan `'batal'`), badge akan diam-diam tampil abu-abu netral tanpa error.

---

## `resources/views/components/responsive-nav-link.blade.php` (11 baris)

**Konteks File**
Versi layar kecil (menu hamburger mobile) dari `<x-nav-link>` yang dipanggil di `resources/views/layouts/navigation.blade.php`. Komponen ini merender item navigasi selebar penuh secara vertikal dengan indikator garis kuning di sisi kiri (`border-l-4`) menggantikan garis bawah versi desktop.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Prop active dan kelas status aktif/nonaktif vertikal
```blade
@props(['active'])

@php
$classes = ($active ?? false)
            ? 'block w-full ps-3 pe-4 py-2.5 border-l-4 border-yellow-400 text-start text-sm font-black uppercase tracking-wider text-black bg-yellow-50 focus:outline-none transition duration-150 ease-in-out'
            : 'block w-full ps-3 pe-4 py-2.5 border-l-4 border-transparent text-start text-sm font-bold uppercase tracking-wider text-gray-600 hover:text-black hover:bg-yellow-50/50 hover:border-yellow-400 focus:outline-none transition duration-150 ease-in-out';
@endphp
```
- Arti: Memilih gaya baris menu aktif (garis kiri kuning 4px, latar kuning pucat `bg-yellow-50`, huruf hitam tebal) atau nonaktif (garis kiri transparan, teks abu gelap yang menyorot kuning tipis saat disentuh/hover).
- Fungsi: Menyiapkan string kelas `$classes` dengan nilai cadangan `false` bila prop `active` tidak dikirim.
- Kegunaan: Menampilkan daftar menu di drawer navigasi mobile agar mudah diketuk jari dengan `py-2.5` dan lebar penuh `w-full`.
- Manfaat & Dampak: Pemakaian `border-l-4` pada kedua cabang menjaga teks menu selalu sejajar rapi secara vertikal, baik saat aktif maupun tidak aktif.

#### Baris 9-11: Render elemen anchor mobile
```blade
<a {{ $attributes->merge(['class' => $classes]) }}>
    {{ $slot }}
</a>
```
- Arti: Mencetak tautan `<a>` dengan gabungan kelas responsif dan atribut dari pemanggil seperti `href` atau handler `onclick` untuk form logout.
- Fungsi: Merender teks menu dari `$slot` di dalam elemen blok yang bisa diklik penuh dari kiri ke kanan.
- Kegunaan: Memberi navigasi mobile yang nyaman pada layout bawaan user/penyewa.
- Manfaat & Dampak: Sama seperti `nav-link.blade.php`, `focus:outline-none` tidak disertai gaya `focus-visible` alternatif sehingga indikator fokus keyboard tidak terlihat kecuali ditambahkan oleh pemanggil.

**Catatan Baris Kritis**
- File ini murni pemetaan boolean `$active` ke kelas Tailwind untuk tautan menu mobile; tidak mengandung logika keamanan atau akses data sensitif.

---

## `resources/views/components/secondary-button.blade.php` (4 baris)

**Konteks File**
Komponen tombol aksi sekunder berwarna putih polos dengan border hitam 4px (versi neo-brutalist dari komponen default Laravel Breeze). Mirip dengan `primary-button` dan `danger-button`, mayoritas view produksi saat ini memakai kelas CSS `.admin-btn-secondary` secara langsung sehingga `<x-secondary-button>` belum dipanggil di Blade view aktif, namun tetap tersedia sebagai bagian dari set tombol komponen Blade.

### Bedah Per Baris / Blok Kode

#### Baris 1-4: Tombol sekunder putih dengan default `type="button"`
```blade
<button {{ $attributes->merge(['type' => 'button', 'class' => 'inline-flex items-center justify-center px-4 py-2.5 min-h-[44px] bg-white hover:bg-gray-100 active:bg-gray-200 text-black font-black text-xs uppercase tracking-wider border-4 border-black shadow-[4px_4px_0px_0px_#000000] hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[2px_2px_0px_0px_#000000] active:translate-x-[4px] active:translate-y-[4px] active:shadow-none focus:outline-none focus-visible:outline-3 focus-visible:outline-blue-600 dark:focus-visible:outline-blue-400 focus-visible:outline-offset-2 transition-all duration-150 cursor-pointer disabled:opacity-50 disabled:cursor-not-allowed']) }}>
    {{ $slot }}
</button>
```
- Arti: Merender tombol putih berborder hitam tebal dengan efek tekan fisik yang identik dengan tombol primer dan bahaya, tetapi ber-default `type="button"`.
- Fungsi: Meneruskan seluruh atribut tambahan (misalnya `x-on:click="$dispatch('close')"` untuk menutup modal) dan merender teks tombol lewat `{{ $slot }}`.
- Kegunaan: Ditujukan bagi aksi pembatalan ("Batal", "Kembali", "Reset Filter") yang tidak boleh menyamai dominasi visual tombol kuning utama atau merah destruktif.
- Manfaat & Dampak: Berbeda dari `primary-button` dan `danger-button`, default `type="button"` di sini jauh lebih aman saat ditaruh di dalam `<form>` karena tidak akan men-submit form tanpa sengaja.

**Catatan Baris Kritis**
- File ini hanya wrapper tombol HTML 4 baris dengan default aman `type="button"`, tanpa jalur keamanan atau data sensitif.

---

## `resources/views/components/text-input.blade.php` (4 baris)

**Konteks File**
Komponen field `<input>` teks bergaya neo-brutalist hasil restyling dari Laravel Breeze. Pada kondisi kode saat ini, halaman form admin dan auth lebih banyak memakai kelas `.admin-input` atau input khusus seperti `<x-auth.password-input>` sehingga `<x-text-input>` belum dipanggil di view produksi aktif, namun tetap dipertahankan sebagai komponen input standar di folder `components/`.

### Bedah Per Baris / Blok Kode

#### Baris 1-4: Prop disabled dan elemen input neo-brutalist
```blade
@props(['disabled' => false])

<input @disabled($disabled) {{ $attributes->merge(['class' => 'w-full px-3 py-2.5 bg-white dark:bg-slate-900 text-black dark:text-white font-bold text-sm border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] focus:outline-none focus:ring-2 focus:ring-yellow-400 focus:border-black dark:focus:border-white disabled:bg-gray-100 dark:disabled:bg-slate-800 disabled:opacity-75 transition-all duration-150']) }}>
```
- Arti: Menerima flag boolean `disabled` (default `false`) lalu merender kotak input penuh lebar dengan border 4px, shadow solid 4px, ring kuning saat fokus, dan warna redup saat nonaktif.
- Fungsi: Direktif Blade `@disabled($disabled)` mencetak atribut HTML `disabled` hanya bila `$disabled` truthy. Semua atribut form lain (`type`, `name`, `id`, `value`, `required`, `placeholder`) masuk lewat `$attributes->merge(...)`.
- Kegunaan: Menyediakan kotak isian form standar yang langsung mendukung mode terang, mode gelap, dan state readonly/disabled.
- Manfaat & Dampak: Memakai `@disabled(...)` jauh lebih rapi daripada menulis ternary `{{ $disabled ? 'disabled' : '' }}`. Jika komponen ini dipakai tanpa mengirim atribut `type`, browser otomatis memperlakukannya sebagai `type="text"`.

**Catatan Baris Kritis**
- File ini murni wrapper elemen `<input>` 4 baris tanpa logika server sensitif; keamanan nilai input tetap bergantung pada validasi backend dan escaping atribut standar Blade di pemanggil.

---

## `resources/views/components/toast.blade.php` (36 baris)

**Konteks File**
Notifikasi pop-up melayang (auto-dismiss toast) di pojok kanan atas layar berbasis Alpine.js. Komponen ini dipanggil sebagai `<x-toast />` di 8 halaman CRUD: `admin/fasilitas/index`, `admin/kamar/{create,edit,index,show}`, `admin/keluhan/{index,show}`, dan `penyewa/keluhan/index`. Fungsinya mirip `<x-flash-message>`, tetapi tidak menggeser layout halaman dan hilang otomatis setelah 4,5 detik.

### Bedah Per Baris / Blok Kode

#### Baris 1-5: Pengecekan session flash dan ekstraksi status pesan
```blade
@if(session('success') || session('error'))
@php
    $isSuccess = (bool) session('success');
    $message = session('success') ?? session('error');
@endphp
```
- Arti: Hanya merender markup toast jika flash session `'success'` atau `'error'` ada isinya, lalu menentukan flag boolean `$isSuccess` dan isi pesan `$message`.
- Fungsi: Memprioritaskan `session('success')` bila keduanya kebetulan terisi bersamaan (lewat operator `??`), serta mengonversi hasilnya ke boolean tegas untuk dipakai di pewarnaan dan teks judul.
- Kegunaan: Menghindari pengiriman markup dan timer Alpine yang tidak perlu ke DOM pada setiap request normal yang tidak membawa pesan notifikasi.
- Manfaat & Dampak: Karena hanya menampung satu pesan per render, jika controller mengirim `success` sekaligus `error`, pesan `error` akan tertutup oleh `success`. Untuk halaman yang butuh menampilkan daftar `$errors` validasi form, proyek memakai `<x-flash-message>` alih-alih `<x-toast>`.

#### Baris 7-17: Kontainer fixed Alpine.js dengan delay masuk dan auto-hide 4,5 detik
```blade
<div x-data="{ show: false }"
     x-init="setTimeout(() => show = true, 50); setTimeout(() => show = false, 4500)"
     x-show="show"
     x-transition:enter="transition ease-out duration-300"
     x-transition:enter-start="opacity-0 translate-y-[-20px]"
     x-transition:enter-end="opacity-100 translate-y-0"
     x-transition:leave="transition ease-in duration-200"
     x-transition:leave-start="opacity-100 translate-y-0"
     x-transition:leave-end="opacity-0 translate-y-[-20px]"
     class="fixed top-5 right-5 z-50 pointer-events-auto"
     style="display: none;">
```
- Arti: Membuat kotak melayang di pojok kanan atas (`fixed top-5 right-5 z-50`) yang mulai dalam keadaan tersembunyi, meluncur turun 20px ke posisi normal 50 ms setelah inisialisasi, lalu otomatis hilang ke atas setelah 4,5 detik.
- Fungsi: Jeda 50 ms sebelum `show = true` memberi kesempatan Alpine memasang state awal tersembunyi terlebih dahulu agar animasi `x-transition:enter` benar-benar terlihat (kalau langsung `show: true`, toast muncul statis tanpa animasi).
- Kegunaan: Memberi umpan balik cepat setelah admin menambah/mengedit kamar, fasilitas, atau menanggapi keluhan tanpa memaksa admin menutup kotak pesan secara manual.
- Manfaat & Dampak: `style="display: none;"` menjaga toast tidak berkedip muncul sebelum Alpine siap. Jika JS/Alpine gagal berjalan di browser user, toast tidak akan pernah terlihat sama sekali.

#### Baris 18-36: Kotak isi toast, judul status, pesan, dan tombol tutup manual
```blade
    <div class="flex items-center gap-3 p-4 border-4 border-black text-black shadow-[6px_6px_0px_0px_#000000] font-black {{ $isSuccess ? 'bg-emerald-400' : 'bg-red-400' }}">
        <div class="text-xl shrink-0">
            {{ $isSuccess ? '✅' : '❌' }}
        </div>
        <div class="flex-1 pr-2">
            <p class="text-[10px] uppercase tracking-widest opacity-80 leading-none mb-1">
                {{ $isSuccess ? 'Sukses' : 'Gagal' }}
            </p>
            <p class="text-xs uppercase tracking-wider font-bold">
                {{ $message }}
            </p>
        </div>
        <button @click="show = false" class="text-black hover:opacity-75 focus:outline-none font-black text-lg cursor-pointer">
            ✕
        </button>
    </div>
</div>
@endif
```
- Arti: Merender kartu neo-brutalist hijau (`bg-emerald-400`) untuk sukses atau merah (`bg-red-400`) untuk gagal, berisi ikon status, label kecil "Sukses"/"Gagal", isi pesan utama, dan tombol silang untuk menutup lebih cepat.
- Fungsi: Mencetak `$message` secara aman melalui `{{ $message }}`, dan memasang `@click="show = false"` pada tombol silang supaya user bisa menyingkirkan notifikasi sebelum timer 4,5 detik habis.
- Kegunaan: Menyampaikan status operasi CRUD secara mencolok di atas konten halaman kamar, fasilitas, dan keluhan.
- Manfaat & Dampak: Tidak ada lebar maksimal (`max-w-*`) pada kotak toast ini, jadi kalau controller mengirim kalimat error yang sangat panjang di layar HP, kotak toast bisa melebar hingga dekat tepi kiri layar.

**Catatan Baris Kritis**
- Baris 27: Output `{{ $message }}` otomatis di-escape Blade, sehingga aman dari XSS walau pesan session menyertakan nama kamar atau judul keluhan dari input user.
- Baris 8: Timer `4500` ms berjalan tetap tanpa pause-on-hover; untuk pesan error panjang yang butuh dibaca teliti, lebih aman memakai `<x-flash-message>` agar tidak keburu hilang.

---

## `resources/views/components/wa-float-button.blade.php` (24 baris)

**Konteks File**
Tombol kontak WhatsApp mengambang yang selalu tampil di pojok kanan bawah seluruh halaman publik. Komponen ini dipanggil satu kali di `resources/views/layouts/landing.blade.php` dan berdampingan langsung dengan `<x-guest-chat-widget>` (yang menggeser posisinya agar tidak menimpa tombol ini).

### Bedah Per Baris / Blok Kode

#### Baris 1-5: Deklarasi prop nomor WA, nama properti, dan pesan kustom
```blade
@props([
    'waNumber' => config('app.whatsapp_number', '62895330031313'),
    'logoText' => config('app.name', 'Asri Boarding House'),
    'message' => null
])
```
- Arti: Menerima nomor WhatsApp admin, nama brand kost, dan pesan pembuka opsional, dengan fallback langsung ke konfigurasi aplikasi `config('app.whatsapp_number')` dan `config('app.name')`.
- Fungsi: Memungkinkan `layouts/landing.blade.php` menyuntikkan nomor WA dan nama kost dinamis dari tabel `settings` (melalui `LayoutSettingComposer`), tetapi tetap punya nilai cadangan jika setting belum diisi.
- Kegunaan: Menjaga tombol WhatsApp tetap aktif dan mengarah ke nomor pengelola terbaru tanpa perlu mengubah kode saat admin mengganti nomor HP di menu Pengaturan.
- Manfaat & Dampak: Jika prop `waNumber` tidak dikirim, kode jatuh ke `config('app.whatsapp_number')` atau nomor default `62895330031313`. Pastikan nomor cadangan itu selalu akurat karena bisa ikut terkirim bila data settings kosong.

#### Baris 7-12: Sanitasi nomor telepon dan pembuatan URL `wa.me`
```blade
@php
    $resolvedWa = preg_replace('/[^0-9]/', '', $waNumber ?? '62895330031313');
    $defaultMsg = "Halo Admin {$logoText}, saya tertarik untuk menanyakan ketersediaan kamar dan informasi lebih lanjut mengenai hunian kost. Terima kasih.";
    $msgText = $message ?? $defaultMsg;
    $url = "https://wa.me/{$resolvedWa}?text=" . rawurlencode($msgText);
@endphp
```
- Arti: Menghapus semua karakter selain angka dari nomor WhatsApp (seperti `+`, spasi, atau tanda strip), menyusun pesan sapaan standar bila tidak diberi pesan kustom, lalu meng-encode teks menjadi parameter query URL `https://wa.me/...`.
- Fungsi: `preg_replace('/[^0-9]/', '', ...)` memastikan format nomor valid bagi API `wa.me` yang hanya menerima angka kode negara + nomor (tanpa `+` atau spasi). `rawurlencode($msgText)` mengubah spasi menjadi `%20` dan karakter khusus agar URL tidak rusak.
- Kegunaan: Membuka aplikasi WhatsApp pengunjung langsung dengan isi chat yang sudah terketik otomatis sehingga calon penyewa tinggal menekan kirim.
- Manfaat & Dampak: Catatan kecil yang perlu diwaspadai: sanitasi regex ini tidak mengonversi awalan `08...` menjadi `628...`. Jadi jika admin menyimpan nomor diawali `08` di pengaturan tanpa kode negara `62`, tautan `wa.me/08...` tidak akan dikenali WhatsApp.

#### Baris 14-23: Tautan floating neo-brutalist dan ikon vektor WhatsApp
```blade
<a id="wa-floating-button"
   href="{{ $url }}" 
   target="_blank" 
   rel="noopener noreferrer" 
   aria-label="Hubungi Admin via WhatsApp"
   class="fixed bottom-6 right-6 z-50 flex items-center justify-center w-14 h-14 bg-emerald-500 hover:bg-emerald-400 text-black border-4 border-black shadow-[4px_4px_0px_0px_#000000] hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[2px_2px_0px_0px_#000000] active:translate-x-[4px] active:translate-y-[4px] active:shadow-none transition-all duration-150 cursor-pointer">
    <svg class="w-7 h-7 fill-current" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
        <path d="M12.012 2c-5.506 0-9.989 4.478-9.99 9.984a9.96 9.96 0 0 0 1.333 4.982L2 22l5.233-1.372a9.95 9.95 0 0 0 4.777 1.22c5.507 0 9.99-4.479 9.99-9.986 0-2.668-1.037-5.176-2.924-7.062C17.189 3.038 14.68 2 12.012 2zm5.795 13.918c-.254.717-1.468 1.385-2.018 1.47-.487.076-1.127.127-3.23-.746-2.69-1.12-4.409-3.856-4.544-4.037-.134-.18-1.09-1.45-1.09-2.766 0-1.316.69-1.96.938-2.222.25-.262.548-.328.73-.328.18 0 .363.003.52.01.164.007.387-.063.606.463.224.537.766 1.866.83 2 .066.134.11.292.02.472-.09.18-.135.292-.27.45l-.41.48c-.134.148-.28.307-.12.582.16.27.705 1.155 1.51 1.87.803.71 1.48.93 1.758 1.07.277.135.438.113.601-.073.16-.18.69-.803.876-1.08.188-.276.376-.232.633-.135.26.096 1.636.772 1.918.914.28.14.47.21.538.328.068.12.068.69-.186 1.407z"/>
    </svg>
</a>
```
- Arti: Membuat tombol kotak hijau 56x56 piksel yang menempel di `bottom-6 right-6 z-50` dengan ikon SVG WhatsApp hitam, membuka tab baru secara aman, dan punya `aria-label` untuk screen reader.
- Fungsi: `target="_blank"` membuka WhatsApp di tab baru agar halaman kost yang sedang dilihat pengunjung tidak hilang; `rel="noopener noreferrer"` memutus akses `window.opener` demi keamanan.
- Kegunaan: Memberi akses instan satu klik ke WhatsApp admin dari halaman landing mana pun (beranda, katalog kamar, galeri, FAQ, hingga testimoni).
- Manfaat & Dampak: Karena tombol ini hanya berisi ikon tanpa teks tampak, atribut `aria-label="Hubungi Admin via WhatsApp"` sangat membantu pengguna pembaca layar. Posisi `bottom-6 right-6` menjadi patokan jarak bagi tombol `<x-guest-chat-widget>` yang dipasang di sebelah/atasnya.

**Catatan Baris Kritis**
- Baris 8: `preg_replace('/[^0-9]/', '', ...)` hanya membuang karakter non-angka tanpa menormalisasi prefix lokal `08` ke `628`. Pastikan input nomor WA di pengaturan selalu memakai format internasional `628...`.
- Baris 16-17: `rel="noopener noreferrer"` sudah tepat untuk melindungi tab asal dari reverse tabnabbing pada tautan eksternal `target="_blank"`.

---

## `resources/views/components/auth/google-button.blade.php` (26 baris)

**Konteks File**
Tombol login/registrasi Google OAuth reusable yang berada di subdirektori `components/auth/`. Dipanggil sebagai `<x-auth.google-button />` pada 5 halaman autentikasi: `auth/login.blade.php`, `auth/penyewa-login.blade.php`, `auth/register.blade.php`, `auth/reservasi-login.blade.php`, dan `auth/reservasi-register.blade.php`. Komponen ini mendukung dua tema visual (`neobrutalism` dan `modern`) serta menyertakan atribut `data-testid` untuk kebutuhan uji otomatis.

### Bedah Per Baris / Blok Kode

#### Baris 1-5: Deklarasi prop route, teks tombol, dan tema tampilan
```blade
@props([
    'route' => null,
    'text' => 'Masuk dengan Google',
    'theme' => 'neobrutalism', // 'neobrutalism' | 'modern'
])
```
- Arti: Mendefinisikan tiga opsi yang bisa dikustomisasi: tujuan URL OAuth (`route`), teks label tombol (default `'Masuk dengan Google'`), dan gaya tema (default `'neobrutalism'`).
- Fungsi: Memisahkan konfigurasi presentasi dari atribut HTML tambahan agar pemanggil di halaman registrasi bisa mengganti teks menjadi `'Daftar dengan Google'` tanpa menduplikasi ikon SVG 4 warna Google.
- Kegunaan: Menyeragamkan tombol login Google di seluruh pintu masuk aplikasi (login umum, portal penyewa, dan alur reservasi).
- Manfaat & Dampak: Jika nanti URL redirect Google ingin dibedakan per portal (misalnya membawa query `intended`), pemanggil cukup mengirim prop `:route="..."`.

#### Baris 7-13: Resolusi route aman dan pemilihan kelas tema CSS
```blade
@php
    $targetRoute = $route ?? (Route::has('auth.google') ? route('auth.google') : '#');

    $buttonClasses = $theme === 'neobrutalism'
        ? 'flex items-center justify-center gap-3 w-full py-3.5 bg-white dark:bg-slate-900 border-4 border-black dark:border-white hover:bg-yellow-400 dark:hover:bg-yellow-400 text-black dark:text-white dark:hover:text-black text-xs font-black uppercase tracking-wider neo-btn-shadow neo-btn-interactive select-none'
        : 'flex items-center justify-center gap-2.5 w-full py-3 bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-slate-300 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 text-xs font-bold rounded-xl shadow-sm hover:shadow-md transition duration-150';
@endphp
```
- Arti: Memilih URL tujuan OAuth dengan pengecekan `Route::has('auth.google')` supaya tidak crash jika route belum terdaftar, lalu menyiapkan kelas Tailwind sesuai pilihan tema (`neobrutalism` vs `modern`).
- Fungsi: Untuk tema `neobrutalism`, tombol memanfaatkan kelas utilitas `neo-btn-shadow` dan `neo-btn-interactive` dari `resources/css/app.css` agar punya bayangan keras dan animasi tekan seragam. Untuk tema `modern`, tombol menggunakan sudut melengkung `rounded-xl` dan bayangan halus.
- Kegunaan: Memastikan halaman login tetap bisa dirender di test atau environment yang menonaktifkan route Google OAuth, sambil menjaga konsistensi tampilan lintas halaman auth.
- Manfaat & Dampak: Pengecekan `Route::has('auth.google')` mencegah `RouteNotFoundException` yang bisa menjatuhkan seluruh halaman login. Fallback `'#'` berarti tombol tetap tampak di UI, tetapi tidak melakukan redirect ke mana pun saat route OAuth tidak ada.

#### Baris 15-26: Elemen tautan OAuth, logo SVG resmi Google, dan teks label
```blade
<a 
    href="{{ $targetRoute }}" 
    {{ $attributes->merge(['class' => $buttonClasses, 'data-testid' => 'btn-google-oauth']) }}
>
    <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
        <path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z" fill="#4285F4"/>
        <path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z" fill="#34A853"/>
        <path d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.06H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.94l2.85-2.22.81-.63z" fill="#FBBC05"/>
        <path d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.06l3.66 2.84c.87-2.6 3.3-4.52 6.16-4.52z" fill="#EA4335"/>
    </svg>
    <span>{{ $text }}</span>
</a>
```
- Arti: Merender tag `<a>` menuju endpoint Socialite Google dengan ikon "G" 4 warna asli Google (biru `#4285F4`, hijau `#34A853`, kuning `#FBBC05`, merah `#EA4335`), teks label, serta penanda `data-testid="btn-google-oauth"`.
- Fungsi: Mengalihkan browser ke alur OAuth Google melalui HTTP GET biasa (tanpa perlu form POST). Atribut `aria-hidden="true"` pada SVG memastikan screen reader hanya membacakan teks `<span>{{ $text }}</span>`.
- Kegunaan: Mempercepat proses masuk atau pendaftaran calon penghuni dan penyewa menggunakan akun Google mereka.
- Manfaat & Dampak: Adanya `data-testid="btn-google-oauth"` memudahkan pengujian Playwright/Dusk/Feature test menemukan tombol tanpa terpengaruh perubahan teks label atau kelas CSS. Jangan sembarangan menghapus `data-testid` tersebut bila suite pengujian E2E memakainya.

**Catatan Baris Kritis**
- Baris 8: Bergantung pada nama route `'auth.google'`. Jika nama route OAuth diubah di `routes/web.php`, tombol otomatis fallback diam-diam ke `href="#"` sehingga klik user tidak mengarah ke Google sama sekali.

---

## `resources/views/components/auth/password-input.blade.php` (62 baris)

**Konteks File**
Komponen input kata sandi lengkap dengan label, ikon gembok, tombol intip/sembunyikan sandi berbasis Alpine.js, dan tampilan error validasi otomatis. Ini komponen auth yang paling luas pemakaiannya di proyek: dipanggil di 11 halaman autentikasi (`admin-force-change-password`, `admin-login`, `admin-reset-password`, `confirm-password`, `login`, `penyewa-login`, `penyewa-reset-password`, `register`, `reservasi-login`, `reservasi-register`, dan `reset-password`). Komponen ini juga memanggil `<x-input-error>` secara internal di bagian bawahnya.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Deklarasi 7 prop konfigurasi field kata sandi
```blade
@props([
    'id' => 'password',
    'name' => 'password',
    'label' => 'Kata Sandi',
    'placeholder' => '••••••••',
    'required' => true,
    'autocomplete' => 'current-password',
    'theme' => 'neobrutalism' // 'neobrutalism' | 'modern'
])
```
- Arti: Menyediakan default lengkap untuk field password umum sekaligus mengizinkan pemanggil menyesuaikan `id`, `name` (misalnya `password_confirmation` atau `new_password`), `label`, `placeholder`, sifat `required`, petunjuk `autocomplete` browser (`current-password` vs `new-password`), dan `theme`.
- Fungsi: Mengekstrak ketujuh prop ke variabel PHP lokal agar tidak ikut menyampah di `$attributes` milik `<input>`.
- Kegunaan: Memungkinkan satu komponen menangani form login, register (dua kotak password sekaligus dengan `id`/`name` berbeda), konfirmasi password, hingga paksa ganti sandi admin.
- Manfaat & Dampak: Memberi default `autocomplete="current-password"` membantu password manager browser mengisi sandi dengan benar, sementara halaman register/reset tinggal mengoverridenya menjadi `autocomplete="new-password"`.

#### Baris 11-19: Penentuan kelas styling input dan label berdasarkan tema
```blade
@php
    $inputClasses = $theme === 'neobrutalism'
        ? 'w-full border-4 border-black dark:border-white bg-white dark:bg-slate-900 focus:bg-yellow-50 dark:focus:bg-slate-800 pl-10 pr-10 py-3.5 text-xs font-bold text-black dark:text-white outline-none transition duration-150 focus:ring-4 focus:ring-yellow-400 placeholder-gray-500 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]'
        : 'w-full rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white pl-10 pr-10 py-3 text-sm font-medium transition duration-200 focus:border-indigo-500 focus:ring-4 focus:ring-indigo-50 outline-none dark:bg-slate-900/50 dark:border-slate-700 dark:text-white dark:focus:border-indigo-500';
        
    $labelClasses = $theme === 'neobrutalism'
        ? 'block text-[11px] font-black uppercase tracking-wider text-black dark:text-white mb-2'
        : 'block text-[10px] font-extrabold uppercase tracking-wider text-slate-400 dark:text-slate-500 mb-1.5';
@endphp
```
- Arti: Menyiapkan set kelas CSS untuk kotak input dan labelnya, memilih antara gaya neo-brutalist (border 4px, shadow 4px, highlight fokus kuning) atau gaya modern (sudut membulat `rounded-xl`, aksen indigo).
- Fungsi: Keduanya menyertakan padding kiri `pl-10` dan kanan `pr-10` guna memberi ruang bagi ikon gembok di sebelah kiri serta tombol ikon mata di sebelah kanan.
- Kegunaan: Menjaga teks yang diketik user tidak pernah bertabrakan dengan dua ikon yang menempel secara `absolute` di kiri-kanan input.
- Manfaat & Dampak: Jika `pl-10` atau `pr-10` ditimpa oleh pemanggil dengan `px-3`, karakter awal dan akhir kata sandi akan tertimpa ikon gembok dan tombol mata.

#### Baris 21-30: Container Alpine, label opsional, dan ikon gembok kiri
```blade
<div x-data="{ show: false }" class="w-full">
    @if($label)
        <label for="{{ $id }}" class="{{ $labelClasses }}">{{ $label }}</label>
    @endif
    <div class="relative">
        <span class="absolute inset-y-0 left-0 flex items-center pl-3.5 pointer-events-none text-slate-400">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
            </svg>
        </span>
```
- Arti: Membuat state Alpine terisolasi `show: false` untuk setiap kotak sandi, merender `<label>` jika prop `label` tidak kosong, dan meletakkan ikon gembok dekoratif di sisi kiri dalam kotak input.
- Fungsi: `pointer-events-none` pada pembungkus ikon gembok memastikan klik tepat di atas ikon tetap tembus memfokuskan elemen `<input>` di belakangnya.
- Kegunaan: Karena `x-data="{ show: false }"` berada di dalam tiap instance komponen, toggle lihat sandi pada kolom "Kata Sandi" dan "Konfirmasi Kata Sandi" di halaman register bekerja independen tanpa saling memengaruhi.
- Manfaat & Dampak: Kondisi `@if($label)` mengizinkan pemanggil mengirim `label=""` atau `:label="null"` bila ingin menulis label kustom sendiri (misalnya label yang berdampingan dengan link "Lupa kata sandi?").

#### Baris 32-41: Elemen `<input>` sandi dengan fallback tipe aman dan `data-testid`
```blade
        <input 
            type="password"
            id="{{ $id }}" 
            name="{{ $name }}" 
            :type="show ? 'text' : 'password'" 
            {{ $required ? 'required' : '' }} 
            autocomplete="{{ $autocomplete }}" 
            placeholder="{{ $placeholder }}"
            {{ $attributes->merge(['class' => $inputClasses, 'data-testid' => "input-{$name}"]) }}
        >
```
- Arti: Merender input password dengan atribut statis `type="password"` sekaligus binding dinamis Alpine `:type="show ? 'text' : 'password'"`, plus atribut `data-testid` otomatis sesuai nama field (contoh: `input-password` atau `input-password_confirmation`).
- Fungsi: Sebelum Alpine aktif (atau bila JavaScript nonaktif), browser tetap menyembunyikan karakter sandi berkat `type="password"`. Setelah Alpine aktif, mengubah state `show` langsung membalik tipe input antara `'text'` dan `'password'`.
- Kegunaan: Menangani input kredensial rahasia di seluruh form login, registrasi, dan reset password secara konsisten dan mudah diuji otomatis.
- Manfaat & Dampak: Pemisahan atribut `type="password"` statis + `:type` dinamis adalah praktik aman agar sandi tidak pernah terekspos sebagai plain text saat halaman belum selesai memuat JS.

#### Baris 43-62: Tombol toggle visibilitas sandi yang aksesibel dan error validasi otomatis
```blade
        <button 
            type="button" 
            @click="show = !show" 
            class="absolute inset-y-0 right-0 flex items-center pr-3 text-slate-400 hover:text-indigo-500 focus:outline-none focus:text-indigo-600 transition duration-150 cursor-pointer"
            :aria-label="show ? 'Sembunyikan kata sandi' : 'Tampilkan kata sandi'"
            :aria-pressed="show.toString()"
        >
            <!-- Eye Icon (Visible when password is hidden) -->
            <svg x-show="!show" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
            </svg>
            <!-- Eye Off Icon (Visible when password is shown) -->
            <svg x-show="show" x-cloak class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3.98 8.223A10.477 10.477 0 001.934 12C3.226 16.338 7.244 19.5 12 19.5c.993 0 1.953-.138 2.863-.395M6.228 6.228A10.45 10.45 0 0112 4.5c4.756 0 8.773 3.162 10.065 7.498a10.523 10.523 0 01-4.293 5.774M6.228 6.228L3 3m3.228 3.228l3.65 3.65m7.822 7.822L21 21m-2.228-2.228l-3.65-3.65m0 0a3 3 0 10-4.243-4.243m4.242 4.242L9.88 9.88" />
            </svg>
        </button>
    </div>
    <x-input-error :messages="isset($errors) ? $errors->get($name) : []" class="mt-1.5" />
</div>
```
- Arti: Menambahkan tombol `type="button"` di ujung kanan input untuk membalik state `show`, mengganti ikon mata terbuka dan mata dicoret (`x-cloak` mencegah kedua ikon muncul bareng saat muat awal), melengkapi label aksesibilitas dinamis (`aria-label`, `aria-pressed`), lalu otomatis menampilkan pesan error validasi milik field `$name` di bawahnya.
- Fungsi: `type="button"` mencegah tombol mata men-submit form saat diklik atau ditekan Enter. Di baris 61, `<x-input-error>` membaca `$errors->get($name)` dengan penjagaan `isset($errors)` agar aman di luar konteks session.
- Kegunaan: Mengurangi salah ketik sandi saat login/daftar sekaligus menghilangkan kewajiban pemanggil menulis ulang `<x-input-error>` di 11 file auth.
- Manfaat & Dampak: Perlu diingat bahwa error diambil dari default error bag (`$errors->get($name)`). Jika suatu hari komponen ini dipakai pada form dengan named error bag (seperti `updatePassword` atau `userDeletion`), pesan error dari named bag tidak akan otomatis muncul oleh baris 61 dan perlu ditangani terpisah.

**Catatan Baris Kritis**
- Baris 33 & 36: Menjaga `type="password"` statis berdampingan dengan `:type` Alpine penting untuk keamanan privasi sandi saat JS belum dimuat atau gagal jalan.
- Baris 44: Atribut `type="button"` wajib tetap ada; jika dihapus, mengklik ikon mata untuk mengintip password justru akan men-submit form autentikasi.
- Baris 61: Pemanggilan `$errors->get($name)` hanya membaca default `ViewErrorBag`, bukan named error bag.

---

## `resources/views/components/landing/cta-whatsapp.blade.php` (30 baris)

**Konteks File**
Blok ajakan bertindak (Call-to-Action) besar berwarna kuning neo-brutalist di bagian bawah halaman informasi publik. Komponen ini dipanggil sebagai `<x-landing.cta-whatsapp />` pada 4 halaman landing: `landing/cara-booking.blade.php`, `landing/faq.blade.php`, `landing/galeri.blade.php`, dan `landing/tentang-kami.blade.php`, dengan tujuan mengarahkan pengunjung langsung ke katalog kamar atau chat WhatsApp admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Deklarasi prop copywriting CTA dan nomor WhatsApp opsional
```blade
@props([
    'title' => 'Tunggu Apa Lagi? Gabung Bersama Kami!',
    'subtitle' => 'Dapatkan pengalaman tinggal terbaik yang mendukung fokus belajar dan kerja Anda dengan proses pemesanan digital cepat.',
    'message' => 'Halo Admin Asri Boarding House, saya ingin menanyakan informasi lebih lanjut mengenai hunian di Kost Asri. Terima kasih.',
    'buttonText' => 'Hubungi via WhatsApp 💬',
    'waNumber' => null,
])
```
- Arti: Menyediakan teks judul, subjudul, template pesan WhatsApp, label tombol, dan nomor WA cadangan agar setiap halaman landing bisa memasang banner CTA cukup dengan tag pendek, atau menimpa judulnya sesuai konteks halaman.
- Fungsi: Mengekstrak lima prop ke variabel lokal dengan teks bahasa Indonesia siap pakai sebagai nilai bawaan.
- Kegunaan: Menjaga pesan ajakan tetap konsisten di halaman Tentang Kami, Galeri, Cara Booking, dan FAQ sambil memberi ruang kustomisasi teks per halaman.
- Manfaat & Dampak: Saat marketing ingin mengubah copywriting utama di 4 halaman sekaligus, cukup edit default di file ini satu kali saja.

#### Baris 9-12: Resolusi nomor WhatsApp admin dan encoding pesan URL
```blade
@php
    $targetWa = $waNumber ?? config('reservasi.admin_wa', '');
    $encodedMsg = rawurlencode($message);
@endphp
```
- Arti: Mengambil nomor WA dari prop `$waNumber`, atau jatuh ke konfigurasi `config('reservasi.admin_wa', '')`, lalu meng-encode isi pesan agar aman masuk ke query string URL.
- Fungsi: Menggunakan `rawurlencode()` (bukan `urlencode()`) supaya spasi berubah menjadi `%20` alih-alih `+`, yang lebih konsisten saat dibaca klien WhatsApp di desktop maupun mobile.
- Kegunaan: Menyiapkan tujuan link WhatsApp dari konfigurasi reservasi terpusat.
- Manfaat & Dampak: Berbeda dengan `<x-wa-float-button>`, komponen ini membaca `config('reservasi.admin_wa')` (bukan `config('app.whatsapp_number')`) dan tidak menjalankan `preg_replace('/[^0-9]/', ...)` untuk membersihkan tanda `+` atau spasi. Jadi format nomor di config atau prop harus sudah bersih berupa angka `628...`.

#### Baris 14-30: Kotak banner CTA kuning dan dua tombol aksi kondisional
```blade
<div class="mt-20 border-4 border-black bg-yellow-400 p-8 sm:p-12 neo-card-shadow text-center max-w-4xl mx-auto">
    <h3 class="text-2xl sm:text-4xl font-black uppercase tracking-tight text-black mb-6">{{ $title }}</h3>
    <p class="text-black font-bold text-sm sm:text-base max-w-2xl mx-auto mb-8">{{ $subtitle }}</p>
    <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
        @if(Route::has('landing.kamar'))
            <a href="{{ route('landing.kamar') }}" class="w-full sm:w-auto px-8 py-4 bg-black text-white border-4 border-black font-black uppercase tracking-wider text-sm neo-btn-shadow neo-btn-interactive text-center">
                Cari & Booking Kamar 🚀
            </a>
        @endif
        
        @if($targetWa)
            <a href="https://wa.me/{{ $targetWa }}?text={{ $encodedMsg }}" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto px-8 py-4 bg-white text-black border-4 border-black font-black uppercase tracking-wider text-sm neo-btn-shadow neo-btn-interactive text-center flex items-center justify-center gap-2">
                {{ $buttonText }}
            </a>
        @endif
    </div>
</div>
```
- Arti: Merender blok kuning lebar (`max-w-4xl`) berbayangan `neo-card-shadow` dengan judul, subjudul, tombol hitam menuju daftar kamar (`landing.kamar`), dan tombol putih menuju WhatsApp admin.
- Fungsi: Pengecekan `@if(Route::has('landing.kamar'))` mencegah error routing saat halaman diuji terisolasi, sementara `@if($targetWa)` menyembunyikan tombol WA apabila nomor belum dikonfigurasi daripada menampilkan link rusak `https://wa.me/?text=...`.
- Kegunaan: Menjadi penutup halaman publik yang langsung mengonversi pengunjung informasi menjadi pemesan kamar atau prospek WhatsApp.
- Manfaat & Dampak: Kelas `flex-col sm:flex-row` dan `w-full sm:w-auto` otomatis menumpuk dua tombol lebar penuh di layar HP dan menyejajarkannya di tablet/desktop.

**Catatan Baris Kritis**
- Baris 10: Tidak ada pembersihan karakter non-digit pada `$targetWa`; jika nilai `config('reservasi.admin_wa')` atau `$waNumber` mengandung spasi, tanda `-`, atau awalan `08`, URL `https://wa.me/...` tidak akan berfungsi dengan benar.
- Baris 25: Sudah memakai `rel="noopener noreferrer"` pada link eksternal `target="_blank"`.

---

## `resources/views/components/landing/facility-card.blade.php` (15 baris)

**Konteks File**
Kartu penampil satu item fasilitas kos pada grid halaman publik. Dipanggil sebagai `<x-landing.facility-card :facility="$facility" />` di `resources/views/landing/index.blade.php` dan `resources/views/landing/fasilitas.blade.php` untuk menampilkan keunggulan kos seperti Wi-Fi, parkir, dapur bersama, atau keamanan CCTV.

### Bedah Per Baris / Blok Kode

#### Baris 1-7: Deklarasi prop dan ekstraksi data tahan-struktur dengan `data_get`
```blade
@props(['facility'])

@php
    $emoji = data_get($facility, 'emoji', '✨');
    $nama = data_get($facility, 'nama', 'Fasilitas');
    $deskripsi = data_get($facility, 'deskripsi', '');
@endphp
```
- Arti: Menerima satu objek/array `$facility`, lalu mengambil properti `emoji`, `nama`, dan `deskripsi` beserta nilai cadangannya masing-masing.
- Fungsi: Helper Laravel `data_get()` berjalan lancar baik ketika `$facility` berupa instance model Eloquent, `stdClass`, maupun array asosiatif statis, tanpa memicu error property/key tidak ada.
- Kegunaan: Mengizinkan halaman beranda maupun halaman fasilitas mengirim data hasil query tabel `fasilitas` ataupun array fallback statis ke komponen kartu yang sama.
- Manfaat & Dampak: Jika salah satu record di database tidak memiliki kolom `emoji` terisi (atau `null`), kartu tidak tampil kosong melompong melainkan tetap menunjukkan ikon bawaan. Catatan: `data_get()` hanya mengembalikan default bila key hilang; jika key ada tetapi bernilai `null`, hasilnya tetap `null` (berbeda dari `??`).

#### Baris 9-15: Kartu neo-brutalist dengan kotak ikon kuning dan animasi hover
```blade
<div class="bg-white p-6 border-4 border-black neo-card-shadow flex flex-col items-start text-left transition-all duration-200 hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[4px_4px_0px_0px_#000000]">
    <div class="w-16 h-16 border-4 border-black bg-yellow-400 flex items-center justify-center mb-6 text-3xl shadow-[3px_3px_0px_0px_#000000]">
        {{ $emoji }}
    </div>
    <h3 class="font-black text-black uppercase tracking-tight text-xl mb-3">{{ $nama }}</h3>
    <p class="text-gray-800 text-sm leading-relaxed font-semibold">{{ $deskripsi }}</p>
</div>
```
- Arti: Merender kartu putih berborder 4px hitam dengan kotak kuning 64x64 piksel di sudut kiri atas untuk emoji, judul fasilitas kapital tebal, dan paragraf deskripsi.
- Fungsi: Efek `hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[4px_4px_0px_0px_#000000]` memberi ilusi kartu sedikit tertekan ke bawah saat kursor melintas di atasnya. Semua isi dicetak memakai `{{ ... }}` sehingga aman dari HTML injection.
- Kegunaan: Membentuk grid kartu fasilitas yang rapi dan mudah dipindai calon penghuni di halaman depan kost.
- Manfaat & Dampak: Karena `flex flex-col items-start` dipakai di dalam grid CSS halaman pemanggil, tinggi kartu otomatis sejajar per baris grid sambil menjaga kotak ikon dan judul selalu rata kiri atas.

**Catatan Baris Kritis**
- File ini murni komponen kartu tampilan data 15 baris dengan escaping standar Blade `{{ }}`, tidak memiliki celah keamanan atau logika bisnis sensitif.

---

## `resources/views/components/landing/faq-item.blade.php` (36 baris)

**Konteks File**
Item akordeon tanya-jawab (FAQ) berbasis Alpine.js yang mendukung filter pencarian real-time di sisi klien. Komponen ini dipanggil sebagai `<x-landing.faq-item :index="..." :pertanyaan="..." :jawaban="..." />` di tiga view publik: `landing/index.blade.php`, `landing/faq.blade.php`, dan `landing/cara-booking.blade.php`. Komponen ini bergantung pada state Alpine `active` yang dideklarasikan pada elemen pembungkus di halaman pemanggil.

### Bedah Per Baris / Blok Kode

#### Baris 1-5: Deklarasi prop indeks unik, pertanyaan, dan jawaban
```blade
@props([
    'index', 
    'pertanyaan' => '', 
    'jawaban' => ''
])
```
- Arti: Menerima pengenal unik item akordeon (`index`) beserta teks `pertanyaan` dan `jawaban`.
- Fungsi: Memisahkan data konten dari atribut elemen HTML, dengan default string kosong untuk `pertanyaan` dan `jawaban`.
- Kegunaan: Memungkinkan loop `@foreach` di halaman FAQ, Beranda, dan Cara Booking merender setiap butir pertanyaan secara seragam.
- Manfaat & Dampak: `index` menjadi kunci identitas pembuka/penutup akordeon; jika dua item pada satu halaman diberi `index` sama, mengklik salah satunya akan membuka keduanya bersamaan.

#### Baris 7-10: Sanitasi indeks dan penyusunan string indeks pencarian
```blade
@php
    $safeIndex = is_numeric($index) ? (int)$index : e($index);
    $searchContent = strtolower(e($pertanyaan) . ' ' . e($jawaban));
@endphp
```
- Arti: Memastikan `$safeIndex` dicasting ke integer jika numerik (atau di-escape jika string), lalu menggabungkan pertanyaan dan jawaban dalam huruf kecil ke `$searchContent`.
- Fungsi: `$searchContent` nantinya dimasukkan ke atribut `data-search` agar JavaScript filter pencarian di halaman `landing/faq.blade.php` bisa mencocokkan kata kunci secara case-insensitive hanya lewat `el.dataset.search.includes(query)`.
- Kegunaan: Mengaktifkan fitur pencarian FAQ instan di browser tanpa perlu memanggil endpoint server ulang setiap tombol ketik ditekan.
- Manfaat & Dampak: Ada dua detail teknis yang patut diperhatikan di sini. Pertama, `e($pertanyaan)` dan `e($jawaban)` dipanggil di PHP sebelum dicetak lagi dengan `{{ $searchContent }}` di baris 13, sehingga karakter seperti `&` atau tanda kutip mengalami double-escaping di atribut `data-search`. Kedua, untuk baris 16, 20, dan 25, jika `$index` bernilai string non-numerik (bukan angka), ekspresi JS `active === {{ $safeIndex }}` tanpa tanda kutip akan menghasilkan sintaks JS tidak valid atau `ReferenceError`.

#### Baris 12-23: Container item FAQ, tombol akordeon, dan ikon plus berputar
```blade
<div class="faq-item bg-white border-4 border-black neo-card-shadow transition-all duration-200"
     data-search="{{ $searchContent }}">
    <button type="button" 
            id="faq-accordion-button-{{ $safeIndex }}"
            @click="active === '{{ $safeIndex }}' || active === {{ $safeIndex }} ? active = null : active = '{{ $safeIndex }}'"
            class="w-full text-left p-6 flex items-center justify-between gap-4 font-black uppercase text-sm sm:text-base tracking-tight hover:bg-yellow-100 transition-colors focus:outline-none">
        <span>{{ $pertanyaan }}</span>
        <span class="text-xl sm:text-2xl font-black text-black shrink-0 transition-transform duration-200"
              :class="(active === '{{ $safeIndex }}' || active === {{ $safeIndex }}) ? 'rotate-45' : 'rotate-0'">
            ＋
        </span>
    </button>
```
- Arti: Membuat kartu FAQ dengan kelas penanda `.faq-item` dan `data-search`, tombol klik penuh lebar yang membuka atau menutup item berdasarkan perbandingan dengan variabel Alpine `active`, serta tanda plus yang berputar 45 derajat (membentuk tanda silang) saat terbuka.
- Fungsi: Ekspresi `@click` membandingkan `active` terhadap versi string `'{{ $safeIndex }}'` sekaligus angka `{{ $safeIndex }}`; bila sudah aktif maka disetel `null` (tutup), bila belum maka disetel ke `'{{ $safeIndex }}'` (buka item ini dan otomatis menutup item lain).
- Kegunaan: Mewujudkan perilaku akordeon satu-terbuka-sekaligus (exclusive accordion) di halaman FAQ dan Cara Booking.
- Manfaat & Dampak: Perbandingan ganda string dan angka dibuat untuk mengantisipasi nilai awal `active` di parent (misal `active: 0` berupa integer, sedangkan setelah klik menjadi string `'0'`). Namun perbandingan tanpa tanda kutip `active === {{ $safeIndex }}` mewajibkan prop `index` yang dikirim selalu numerik (`$loop->index` atau `$faq->id`).

#### Baris 25-36: Panel jawaban dengan transisi Alpine dan render multi-baris aman
```blade
    <div x-show="active === '{{ $safeIndex }}' || active === {{ $safeIndex }}" 
         x-transition:enter="transition ease-out duration-100"
         x-transition:enter-start="opacity-0 transform -translate-y-1"
         x-transition:enter-end="opacity-100 transform translate-y-0"
         x-transition:leave="transition ease-in duration-75"
         x-transition:leave-start="opacity-100 transform translate-y-0"
         x-transition:leave-end="opacity-0 transform -translate-y-1"
         x-cloak
         class="border-t-4 border-black p-6 bg-yellow-50 text-slate-800 text-xs sm:text-sm font-semibold leading-relaxed">
        {!! nl2br(e($jawaban)) !!}
    </div>
</div>
```
- Arti: Menampilkan kotak jawaban berlatar kuning pucat (`bg-yellow-50`) hanya ketika item sedang aktif, dengan animasi geser vertikal singkat dan dukungan baris baru (enter) pada teks jawaban.
- Fungsi: `x-cloak` menahan panel jawaban tetap tersembunyi sebelum Alpine selesai inisialisasi. Di baris 34, `e($jawaban)` terlebih dulu mengonversi seluruh karakter berbahaya HTML menjadi entitas aman, kemudian `nl2br(...)` menyisipkan tag `<br />` di setiap newline, dan `{!! ... !!}` merender tag `<br />` tersebut sebagai pemisah baris asli.
- Kegunaan: Memungkinkan admin menuliskan jawaban FAQ panjang berparagraf atau berpoin di textarea dashboard dan menampilkannya rapi di halaman publik tanpa membuka celah XSS.
- Manfaat & Dampak: Urutan `nl2br(e($jawaban))` adalah pola standar aman di Laravel; jangan pernah menghilangkan pembungkus `e(...)` karena akan langsung membuka celah Stored XSS jika isi FAQ disusupi tag `<script>`.

**Catatan Baris Kritis**
- Baris 16, 20, dan 25: Ekspresi `active === {{ $safeIndex }}` mengasumsikan `$index` selalu berupa angka (`int`). Jika suatu saat pemanggil mengirim string slug seperti `index="bayar-dp"`, browser akan memicu error JavaScript saat mengevaluasi ekspresi Alpine.
- Baris 34: `{!! nl2br(e($jawaban)) !!}` menggunakan unescaped Blade output; keamanannya sepenuhnya bergantung pada panggilan `e($jawaban)` di bagian dalam yang tidak boleh dihapus.

---

## `resources/views/components/landing/kamar-card.blade.php` (118 baris)

**Konteks File**
Komponen kartu katalog unit kamar paling kaya data di sisi publik, dipanggil sebagai `<x-landing.kamar-card :room="$room" :waNumber="..." />` di `resources/views/landing/index.blade.php` dan `resources/views/landing/kamar-list.blade.php`. Kartu ini menggabungkan tampilan foto dengan shimmer loading Alpine.js, data atribut lengkap untuk pencarian/filter JS sisi klien, potongan daftar fasilitas, harga sewa terformat Rupiah, serta tombol aksi dinamis berdasarkan ketersediaan kamar.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Deklarasi prop dan ekstraksi seluruh field kamar dengan nilai cadangan
```blade
@props(['room', 'waNumber' => null])

@php
    $targetWa = $waNumber ?? config('reservasi.admin_wa', '');
    
    $roomId = data_get($room, 'id');
    $nomorKamar = data_get($room, 'nomor_kamar', '-');
    $tipe = data_get($room, 'tipe', 'Standard');
    $luas = data_get($room, 'luas_m2', 0);
    $harga = data_get($room, 'harga_bulan', 0);
    $status = data_get($room, 'status', 'tersedia');
    $fotoUrl = data_get($room, 'foto_url', asset('images/default-room.jpg'));
    $deskripsi = data_get($room, 'deskripsi') ?? 'Pilihan kamar hunian yang nyaman dengan sirkulasi udara baik dan pencahayaan alami.';
    $lantai = data_get($room, 'lantai', 1);
```
- Arti: Menerima model/array `$room` serta nomor WA opsional, lalu mengambil 9 atribut kamar memakai `data_get()` lengkap dengan nilai fallback jika ada kolom yang belum terisi.
- Fungsi: Menyiapkan nomor WA tujuan dan seluruh variabel tampilan kamar. Khusus `$deskripsi`, operator `??` tambahan memastikan deskripsi yang tersimpan sebagai `null` di database tetap diganti kalimat bawaan.
- Kegunaan: Melindungi halaman katalog publik agar tidak rusak walau admin lupa mengisi deskripsi, foto, atau lantai pada salah satu unit kamar.
- Manfaat & Dampak: Pemakaian `data_get($room, 'foto_url', ...)` memanfaatkan accessor `foto_url` dari model `Kamar` sekaligus tetap bekerja bila yang dilempar adalah array plain.

#### Baris 16-32: Koleksi fasilitas aman, kata kunci pencarian, pesan WA, dan route detail
```blade
    // Safely collect facilities without crashing if relation is null or array
    $fasilitasCollection = collect(data_get($room, 'fasilitas', []));
    $fasilitasNames = $fasilitasCollection->pluck('nama')->filter()->implode(' ');

    $searchKeywords = strtolower(implode(' ', [
        $nomorKamar,
        $tipe,
        $deskripsi,
        $luas . 'm2',
        $harga,
        $fasilitasNames
    ]));

    $waPesanKamar = rawurlencode("Halo Admin Asri Boarding House, saya melihat Kamar {$nomorKamar} saat ini sedang terisi. Apakah saya bisa mendapatkan informasi ketersediaan berikutnya? Terima kasih.");
    
    $detailRoute = $roomId && Route::has('landing.show') ? route('landing.show', $roomId) : '#';
@endphp
```
- Arti: Membungkus relasi `fasilitas` menjadi Laravel Collection agar aman di-chain, menggabungkan semua teks penting kamar ke satu string huruf kecil `$searchKeywords`, menyusun pesan WhatsApp khusus kamar terisi, dan membentuk URL halaman detail kamar secara aman.
- Fungsi: `collect(data_get($room, 'fasilitas', []))` mencegah fatal error jika relasi `fasilitas` bernilai `null`. `->pluck('nama')->filter()->implode(' ')` menyaring nama kosong dan menggabungkannya dengan spasi untuk indeks pencarian client-side. Pengecekan `$roomId && Route::has('landing.show')` memastikan `route()` tidak dipanggil dengan parameter null.
- Kegunaan: Memberi kemampuan bagi pengunjung di halaman daftar kamar untuk mencari berdasarkan nomor kamar, tipe (VIP/Deluxe/Standard), luas (`12m2`), harga, maupun nama fasilitas (misalnya "AC" atau "Kamar Mandi Dalam") tanpa reload halaman.
- Manfaat & Dampak: Jika controller lupa men-eager-load `->with('fasilitas')`, `data_get` pada Eloquent akan memicu lazy-loading (N+1 query) per kartu kamar; jadi tetap pastikan controller memakai eager loading.

#### Baris 34-40: Pembungkus kartu, metadata `data-*`, dan state shimmer Alpine
```blade
<div class="bg-white border-4 border-black neo-card-shadow overflow-hidden flex flex-col justify-between kamar-card group" 
     data-tipe="{{ strtolower($tipe) }}" 
     data-search="{{ $searchKeywords }}"
     data-id="{{ $roomId }}"
     data-nomor="{{ $nomorKamar }}"
     data-href="{{ $detailRoute }}"
     x-data="{ loaded: false }">
```
- Arti: Merender kontainer kartu neo-brutalist dengan kelas penanda `.kamar-card` dan `.group`, menyematkan 5 atribut `data-*` untuk skrip filter/interaksi halaman landing, serta inisialisasi Alpine `loaded: false` untuk animasi loading foto.
- Fungsi: JavaScript di halaman katalog memanfaatkan `data-tipe` untuk tombol filter kategori (Semua / Standard / Deluxe / VIP) dan `data-search` untuk kotak pencarian teks; kelas `group` mengaktifkan animasi zoom gambar (`group-hover:scale-105`) saat kursor menyentuh area kartu mana pun.
- Kegunaan: Menyatukan presentasi visual dan kontrak DOM filter katalog dalam satu komponen.
- Manfaat & Dampak: Menghapus atau mengubah nama kelas `.kamar-card` maupun atribut `data-tipe`/`data-search` akan memutus fungsi filter dan pencarian pada `landing/kamar-list.blade.php` dan `landing/index.blade.php`.

#### Baris 42-67: Area foto kamar dengan shimmer loading, badge tipe, dan status ketersediaan
```blade
    <!-- Foto Kamar -->
    <div class="h-60 bg-white border-b-4 border-black relative overflow-hidden">
        <div x-show="!loaded" class="absolute inset-0 bg-yellow-100 animate-pulse pointer-events-none shimmer-placeholder"></div>
        <img src="{{ $fotoUrl }}" 
             alt="Foto Kamar {{ $nomorKamar }}" 
             loading="lazy" 
             x-on:load="loaded = true" 
             x-on:error="loaded = true"
             class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105">
        
        <span class="absolute top-4 left-4 bg-black text-white text-[10px] font-black px-3 py-1.5 border-2 border-white uppercase tracking-widest neo-shadow-sm">
            {{ $tipe }}
        </span>

        <div class="status-badge-container">
            @if($status === 'tersedia')
                <span class="absolute top-4 right-4 bg-yellow-400 text-black text-[10px] font-black px-3 py-1.5 border-2 border-black tracking-wider shadow-[2px_2px_0px_0px_#000000]">
                    ✓ Tersedia
                </span>
            @else
                <span class="absolute top-4 right-4 bg-black text-white text-[10px] font-black px-3 py-1.5 border-2 border-white tracking-wider shadow-[2px_2px_0px_0px_rgba(255,255,255,0.2)]">
                    TERISI
                </span>
            @endif
        </div>
    </div>
```
- Arti: Menampilkan foto kamar setinggi 240px (`h-60`) dengan lazy-loading browser, overlay shimmer kuning berdenyut selama gambar belum selesai dimuat, label tipe kamar di kiri atas, dan badge kuning "Tersedia" atau hitam "TERISI" di kanan atas.
- Fungsi: Saat gambar selesai dimuat (`x-on:load`) atau gagal dimuat (`x-on:error`), state `loaded` menjadi `true` dan overlay `.shimmer-placeholder` hilang. Pembandingan ketat `$status === 'tersedia'` menentukan status yang tampil.
- Kegunaan: Mempercepat muat awal halaman katalog lewat `loading="lazy"` sekaligus langsung memberi tahu pengunjung tipe dan ketersediaan kamar sejak pandangan pertama.
- Manfaat & Dampak: Ada perilaku browser yang perlu diwaspadai pada pola `x-data="{ loaded: false }"` + `x-on:load`: jika gambar sudah tersimpan di cache browser dan selesai render sebelum Alpine sempat memasang listener `load`, event `load` tidak terpicu lagi sehingga overlay kuning `bg-yellow-100` bisa tertahan menutupi foto. Penambahan `x-init="if ($refs.img?.complete) loaded = true"` biasanya dibutuhkan bila gejala itu muncul di browser cepat.

#### Baris 69-96: Informasi nomor kamar, lantai, luas, deskripsi, dan 3 chip fasilitas teratas
```blade
    <!-- Detail Kamar -->
    <div class="p-6 flex-1 flex flex-col justify-between bg-white">
        <div class="mb-6">
            <div class="flex items-center justify-between border-b-2 border-black pb-2 mb-4">
                <h4 class="text-2xl font-black uppercase tracking-tight text-black nomor-kamar-text">Kamar {{ $nomorKamar }}</h4>
                <span class="text-xs font-black uppercase bg-black text-white px-2.5 py-1 border border-black">Lantai {{ $lantai }}</span>
            </div>
            
            <p class="text-black font-extrabold text-xs uppercase tracking-wider mb-2">Luas Kamar: {{ $luas }} m²</p>
            
            <p class="text-gray-700 text-sm leading-relaxed mb-4 font-semibold line-clamp-2">
                {{ $deskripsi }}
            </p>
            
            <!-- Amenities List -->
            <div class="flex flex-wrap gap-1.5">
                @foreach($fasilitasCollection->take(3) as $f)
                    <span class="text-[10px] font-black bg-white text-black px-2.5 py-1 border-2 border-black uppercase tracking-wider">
                        {{ data_get($f, 'nama') }}
                    </span>
                @endforeach
                @if($fasilitasCollection->count() > 3)
                    <span class="text-[10px] font-black bg-yellow-400 text-black px-2.5 py-1 border-2 border-black uppercase tracking-wider">
                        +{{ $fasilitasCollection->count() - 3 }}
                    </span>
                @endif
            </div>
        </div>
```
- Arti: Menampilkan judul nomor kamar, badge lokasi lantai, informasi luas dalam meter persegi, ringkasan deskripsi maksimal 2 baris (`line-clamp-2`), dan daftar 3 fasilitas pertama beserta chip kuning `+N` jika jumlah fasilitas lebih dari 3.
- Fungsi: `->take(3)` membatasi jumlah chip agar tinggi kartu tetap seragam di dalam grid. Jika kamar punya 6 fasilitas, 3 pertama ditampilkan dan badge kuning mencetak `+3`.
- Kegunaan: Memberi ringkasan fitur kamar yang cepat dibaca tanpa membuat kartu katalog melar berantakan saat satu kamar VIP punya banyak fasilitas.
- Manfaat & Dampak: Kelas `line-clamp-2` memotong deskripsi panjang rapi dengan elipsis, sedangkan seluruh daftar fasilitas lengkap tetap bisa dilihat pengunjung setelah masuk ke halaman detail kamar.

#### Baris 98-118: Footer kartu berisi harga sewa bulanan dan tombol aksi kondisional
```blade
        <div class="border-t-4 border-black pt-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4 mt-auto">
            <div>
                <span class="text-[9px] text-gray-500 block uppercase tracking-widest font-black">HARGA SEWA</span>
                <div class="bg-yellow-400 text-black border-2 border-black font-black text-lg py-1 px-3 inline-block neo-shadow-sm">
                    Rp {{ number_format((float)$harga, 0, ',', '.') }}<span class="text-[10px] uppercase font-bold text-black">/bln</span>
                </div>
            </div>
            
            <!-- Action Button -->
            @if($status === 'tersedia')
                <a href="{{ $detailRoute }}" class="px-5 py-3.5 min-h-[44px] inline-flex items-center justify-center bg-black hover:bg-yellow-400 hover:text-black text-white text-xs font-black border-2 border-black uppercase tracking-wider text-center transition-colors neo-btn-shadow neo-btn-interactive kamar-action-btn">
                    Pesan Unit →
                </a>
            @else
                <a href="https://wa.me/{{ $targetWa }}?text={{ $waPesanKamar }}" target="_blank" rel="noopener noreferrer" class="px-5 py-3.5 min-h-[44px] inline-flex items-center justify-center bg-[#25D366] hover:bg-black hover:text-[#25D366] text-black text-xs font-black border-2 border-black uppercase tracking-wider text-center transition-colors neo-btn-shadow neo-btn-interactive kamar-action-btn">
                    Tanya WA / Ketersediaan 💬
                </a>
            @endif
        </div>
    </div>
</div>
```
- Arti: Bagian bawah kartu yang terkunci di dasar (`mt-auto`), menampilkan harga sewa berformat Rupiah Indonesia (`Rp 1.500.000/bln`) di sisi kiri dan tombol aksi kanan yang berubah otomatis antara "Pesan Unit" (jika tersedia) atau "Tanya WA / Ketersediaan" berwarna hijau WhatsApp `#25D366` (jika terisi).
- Fungsi: `number_format((float)$harga, 0, ',', '.')` melakukan casting float aman agar tidak error jika `$harga` berupa string angka atau null, lalu memformat pemisah ribuan dengan titik. Tombol tersedia mengarah ke `$detailRoute`, sedangkan kamar terisi langsung membuka WhatsApp dengan teks berisi nomor kamar spesifik.
- Kegunaan: Mengubah kamar yang sudah terisi tetap menjadi peluang prospek (calon penyewa bisa langsung tanya jadwal kosong ke admin) alih-alih jalan buntu tombol disabled.
- Manfaat & Dampak: Kelas `mt-auto` menjaga baris harga dan tombol selalu rata di bagian bawah kartu walau panjang teks deskripsi atau jumlah fasilitas antar kartu berbeda.

**Catatan Baris Kritis**
- Baris 4 & 112: Sama seperti `cta-whatsapp.blade.php`, `$targetWa` tidak disanitasi dengan `preg_replace` dan tidak dicek `@if($targetWa)`; jika `config('reservasi.admin_wa')` kosong, kamar berstatus terisi akan menghasilkan tautan kosong `https://wa.me/?text=...`.
- Baris 44-49: Shimmer `x-show="!loaded"` hanya mengandalkan event `x-on:load`/`x-on:error`; pada gambar yang langsung hit disk cache browser sebelum Alpine mount, overlay kuning berisiko tidak menghilang sampai halaman di-refresh keras.
- Baris 35-39: Atribut `data-tipe`, `data-search`, `data-id`, `data-nomor`, `data-href`, serta kelas `.kamar-card` dan `.kamar-action-btn` dipakai oleh skrip filter dan interaksi katalog; jangan mengubah namanya tanpa menyesuaikan JS pemanggil.

---

## `resources/views/components/landing/review-card.blade.php` (42 baris)

**Konteks File**
Kartu testimoni penghuni kos yang dipanggil sebagai `<x-landing.review-card :review="$review" />` di `resources/views/landing/index.blade.php` dan `resources/views/landing/testimoni.blade.php`. Komponen ini menampilkan rating bintang 1-5, isi ulasan kutipan, serta profil pemberi ulasan lengkap dengan foto dari storage publik atau avatar inisial otomatis.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Ekstraksi data ulasan, pembatasan rentang bintang, dan inisial multibyte
```blade
@props(['review'])

@php
    $bintang = (int) data_get($review, 'bintang', 5);
    $bintang = max(1, min(5, $bintang)); // Clamp rating 1..5
    $ulasan = data_get($review, 'ulasan', '');
    $nama = data_get($review, 'nama', 'Penyewa');
    $pekerjaan = data_get($review, 'pekerjaan') ?? 'Penyewa Kost';
    $foto = data_get($review, 'foto');
    $initial = mb_strtoupper(mb_substr($nama ?: 'A', 0, 1, 'UTF-8'), 'UTF-8');
@endphp
```
- Arti: Mengambil nilai rating bintang (dipaksa berada di antara 1 sampai 5), teks ulasan, nama, pekerjaan (default `'Penyewa Kost'`), path foto, dan satu huruf awal nama untuk avatar cadangan.
- Fungsi: `max(1, min(5, $bintang))` mengamankan tampilan bintang walau data di database menyimpang (misalnya 0 atau 99). `mb_substr` dan `mb_strtoupper` dengan encoding `'UTF-8'` mengambil huruf pertama secara aman untuk karakter Unicode non-ASCII, dengan fallback `'A'` jika `$nama` string kosong.
- Kegunaan: Memastikan kartu testimoni selalu tampil rapi baik untuk review asli dari tabel `reviews` maupun data contoh/array tanpa foto profil.
- Manfaat & Dampak: Menggunakan `mb_substr` menghindari karakter rusak (mojibake) yang kadang terjadi pada `substr()` biasa jika nama diawali huruf beraksen atau karakter multibyte.

#### Baris 13-26: Dekorasi kutipan, loop 5 bintang, dan teks ulasan
```blade
<div class="bg-white p-6 border-4 border-black neo-card-shadow relative overflow-hidden transition-all duration-200 hover:translate-x-[2px] hover:translate-y-[2px]">
    <div class="text-yellow-400 text-7xl font-serif absolute -top-2 right-4 pointer-events-none select-none opacity-50 font-black">“</div>
    
    <!-- Stars -->
    <div class="flex items-center gap-1 mb-5">
        @for($i = 1; $i <= 5; $i++)
            <span class="{{ $i <= $bintang ? 'text-yellow-500' : 'text-gray-300' }} text-lg">★</span>
        @endfor
    </div>

    <!-- Review Text -->
    <p class="text-black text-sm leading-relaxed mb-6 font-bold italic relative z-10">
        "{{ $ulasan }}"
    </p>
```
- Arti: Merender kotak testimoni dengan tanda kutip pembuka dekoratif besar semi-transparan di pojok kanan atas, deretan 5 bintang (kuning untuk skor aktif, abu-abu untuk sisanya), dan paragraf ulasan cetak miring tebal di atas lapisan dekorasi (`z-10`).
- Fungsi: Loop `@for($i = 1; $i <= 5; $i++)` selalu mencetak tepat 5 bintang agar proporsi visual seragam, lalu membedakan warnanya memakai kondisi `$i <= $bintang`. `pointer-events-none select-none` pada ornamen kutipan mencegahnya menghalangi seleksi teks ulasan.
- Kegunaan: Membangun bukti sosial (social proof) di beranda dan halaman testimoni dengan visual yang langsung terbaca jelas.
- Manfaat & Dampak: `relative z-10` pada paragraf teks memastikan ulasan panjang tetap berada di atas ornamen kutipan besar berwarna kuning pucat tanpa tertutup.

#### Baris 28-42: Profil pengulas (foto storage atau kotak inisial), nama, dan profesi
```blade
    <!-- Reviewer Profile -->
    <div class="flex items-center gap-3.5 border-t-2 border-black pt-4 relative z-10">
        @if($foto)
            <img src="{{ asset('storage/' . $foto) }}" alt="Foto {{ $nama }}" width="48" height="48" class="w-12 h-12 border-2 border-black object-cover shadow-[2px_2px_0px_0px_#000000]">
        @else
            <div class="w-12 h-12 border-2 border-black bg-yellow-400 flex items-center justify-center text-black font-black text-sm shadow-[2px_2px_0px_0px_#000000]">
                {{ $initial }}
            </div>
        @endif
        <div>
            <h4 class="font-black text-black text-sm tracking-tight uppercase">{{ $nama }}</h4>
            <span class="text-[10px] font-bold text-gray-500 block leading-tight mt-0.5 uppercase">{{ $pekerjaan }}</span>
        </div>
    </div>
</div>
```
- Arti: Menampilkan baris profil di bagian bawah kartu dipisahkan garis hitam 2px: foto profil 48x48 piksel dari `public/storage/` jika tersedia, atau kotak kuning berisi huruf inisial nama jika foto kosong, diikuti nama dan pekerjaan pengulas.
- Fungsi: Menetapkan atribut eksplisit `width="48" height="48"` pada `<img>` membantu browser mencadangkan ruang gambar sejak awal (mengurangi Cumulative Layout Shift).
- Kegunaan: Memberi identitas personal pada setiap testimoni penyewa (misalnya "Mahasiswa UGM" atau "Karyawan Swasta").
- Manfaat & Dampak: Path `asset('storage/' . $foto)` mensyaratkan symlink `php artisan storage:link` sudah dijalankan di server dan nilai `$foto` berupa path relatif (bukan URL penuh `https://...`); jika suatu saat `$foto` berisi URL eksternal penuh, hasilnya akan rusak menjadi `.../storage/https://...`.

**Catatan Baris Kritis**
- Baris 31: `asset('storage/' . $foto)` bergantung pada keberadaan symlink `public/storage` dan format path relatif; jika file foto terhapus dari disk atau symlink belum dibuat saat deploy, gambar akan tampil broken tanpa fallback ke avatar inisial.

---

## `resources/views/vendor/pagination/neo-brutalist.blade.php` (102 baris)

**Konteks File**
Template pagination kustom bergaya neo-brutalist yang dipanggil secara eksplisit lewat `$collection->links('vendor.pagination.neo-brutalist')` di 21 halaman berpaginasi di seluruh aplikasi: 15 halaman admin (`dashboard`, `faq`, `fasilitas`, `gallery`, `kamar`, `keluhan`, `laporan`, `notifikasi`, `notifikasi-khusus`, `pengeluaran`, `penyewa`, `peraturan`, `reservasi`, `reviews`, `tagihan`), 5 halaman penyewa (`dashboard`, `keluhan`, `notifikasi`, `riwayat-pembayaran`, `tagihan`), serta `reservasi/index.blade.php`. Template ini dirancang untuk mendukung `LengthAwarePaginator` (`paginate()`) maupun `Paginator` (`simplePaginate()`), lengkap dengan dukungan dark mode dan target sentuh aksesibel 44x44 piksel.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Definisi token kelas Tailwind (DRY) dan deteksi tipe paginator
```blade
@php
    /**
     * NEO-BRUTALIST PAGINATION TEMPLATE (REFACTORED)
     * Pemisahan kelas Tailwind dan pemeriksaan tipe paginator untuk performa & skalabilitas.
     */
    
    // 1. Definisikan Token Desain & Utility Class Neo-Brutalist (DRY)
    $shadowBox = 'shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]';
    $baseBtn = "relative inline-flex items-center text-xs font-black text-black bg-white dark:bg-slate-800 border-2 border-black dark:border-white dark:text-white rounded-none {$shadowBox} transition-all duration-100";
    $hoverStates = 'hover:bg-yellow-400 hover:text-black dark:hover:text-black active:translate-x-0.5 active:translate-y-0.5 active:shadow-none';

    // Variant Class Button
    $navBtnClass = "{$baseBtn} {$hoverStates} px-3 py-2 min-h-[44px] min-w-[44px] justify-center focus:outline-none focus-visible:outline-3 focus-visible:outline-blue-600 dark:focus-visible:outline-blue-400 focus-visible:outline-offset-2";
    $pageLinkClass = "{$baseBtn} {$hoverStates} px-3.5 py-2 min-h-[44px] min-w-[44px] justify-center focus:outline-none focus-visible:outline-3 focus-visible:outline-blue-600 dark:focus-visible:outline-blue-400 focus-visible:outline-offset-2";
    $disabledBtnClass = 'relative inline-flex items-center justify-center px-3 py-2 min-h-[44px] min-w-[44px] text-xs font-black text-gray-400 dark:text-gray-600 bg-gray-100 dark:bg-slate-900 border-2 border-black dark:border-slate-700 rounded-none cursor-not-allowed select-none';
    $activePageClass = "relative inline-flex items-center justify-center px-3.5 py-2 min-h-[44px] min-w-[44px] text-xs font-black text-black bg-yellow-400 border-2 border-black dark:border-white rounded-none {$shadowBox} select-none";
    $dotsClass = 'relative inline-flex items-center justify-center px-3.5 py-2 min-h-[44px] min-w-[44px] text-xs font-black text-gray-500 bg-white dark:bg-slate-800 border-2 border-black dark:border-white rounded-none cursor-default select-none';

    // 2. Deteksi Jenis Paginator
    $isLengthAware = $paginator instanceof \Illuminate\Contracts\Pagination\LengthAwarePaginator;
@endphp
```
- Arti: Memusatkan seluruh kombinasi kelas Tailwind tombol pagination ke lima varian string (`$navBtnClass`, `$pageLinkClass`, `$disabledBtnClass`, `$activePageClass`, `$dotsClass`) dan memeriksa apakah `$paginator` mengimplementasikan kontrak `LengthAwarePaginator`.
- Fungsi: Menghindari pengulangan puluhan kelas Tailwind pada setiap elemen `<a>` dan `<span>` di bawahnya, sekaligus mencegah pemanggilan method seperti `total()`, `firstItem()`, atau `lastItem()` pada paginator yang tidak menghitung total baris.
- Kegunaan: Menyeragamkan ukuran sentuh minimum `44x44px` (`min-h-[44px] min-w-[44px]`), fokus keyboard biru (`focus-visible:outline-3`), dan adaptasi dark mode di seluruh 21 halaman daftar data proyek.
- Manfaat & Dampak: Karena semua token kelas tertulis sebagai string utuh di file Blade ini, scanner Tailwind CSS dapat mendeteksi setiap utilitas secara penuh. Jika nanti warna hover atau ketebalan border ingin diganti di seluruh aplikasi, cukup ubah satu tempat di blok ini.

#### Baris 23-39: Kondisi `hasPages()` dan blok ringkasan jumlah data
```blade
@if ($paginator->hasPages())
    <nav role="navigation" aria-label="{{ __('Pagination Navigation') }}" class="flex flex-col md:flex-row items-center justify-between gap-4 mt-8">
        
        <!-- Bagian 1: Informasi Jumlah Data -->
        <div class="text-sm font-extrabold text-black dark:text-white uppercase tracking-wider">
            @if ($isLengthAware)
                {{ __('Showing') }}
                <span class="px-1.5 py-0.5 border border-black dark:border-white bg-yellow-400 text-black shadow-[1px_1px_0px_0px_#000000]">{{ $paginator->firstItem() }}</span>
                {{ __('to') }}
                <span class="px-1.5 py-0.5 border border-black dark:border-white bg-yellow-400 text-black shadow-[1px_1px_0px_0px_#000000]">{{ $paginator->lastItem() }}</span>
                {{ __('of') }}
                <span class="px-1.5 py-0.5 border border-black dark:border-white bg-cyan-300 text-black shadow-[1px_1px_0px_0px_#000000]">{{ $paginator->total() }}</span>
                {{ __('results') }}
            @else
                {{ __('Page') }} {{ $paginator->currentPage() }}
            @endif
        </div>
```
- Arti: Hanya menampilkan navigasi pagination bila total halaman lebih dari 1; di sisi kiri menampilkan informasi rentang item (misalnya `Showing [1] to [10] of [42] results` dengan kotak angka kuning dan total cyan) untuk `paginate()`, atau sekadar `Page N` untuk `simplePaginate()`.
- Fungsi: Membungkus kontrol dalam `<nav role="navigation" aria-label="...">` yang sesuai standar aksesibilitas HTML, memakai helper terjemahan `__(...)` agar mengikuti locale aplikasi (`lang/id.json` jika ada).
- Kegunaan: Memberi konteks posisi data yang jelas bagi admin maupun penyewa saat menelusuri puluhan tagihan, reservasi, pengeluaran, atau riwayat notifikasi.
- Manfaat & Dampak: Perhatikan cabang `@else` di baris 37 yang memanggil `$paginator->currentPage()`: itu aman untuk `simplePaginate()`, tetapi akan melempar `BadMethodCallException` jika ada controller yang suatu saat mengganti query menjadi `cursorPaginate()` karena `CursorPaginator` tidak memiliki method `currentPage()`.

#### Baris 41-56: Tombol navigasi halaman sebelumnya (Previous)
```blade
        <!-- Bagian 2: Kontrol Tombol Navigasi Halaman -->
        <div class="flex items-center gap-2 flex-wrap">
            {{-- Tombol Halaman Sebelumnya --}}
            @if ($paginator->onFirstPage())
                <span aria-disabled="true" aria-label="{{ __('pagination.previous') }}" class="{{ $disabledBtnClass }}">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7" />
                    </svg>
                </span>
            @else
                <a href="{{ $paginator->previousPageUrl() }}" rel="prev" class="{{ $navBtnClass }}" aria-label="{{ __('pagination.previous') }}">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7" />
                    </svg>
                </a>
            @endif
```
- Arti: Merender tombol panah kiri nonaktif (`<span>` dengan `aria-disabled="true"`) saat user berada di halaman pertama, atau tautan aktif (`<a>` dengan `rel="prev"`) menuju halaman sebelumnya.
- Fungsi: Menggunakan `onFirstPage()` dan `previousPageUrl()` dari paginator Laravel; query string filter tetap terbawa jika controller memanggil `->withQueryString()`.
- Kegunaan: Memudahkan perpindahan mundur antar halaman tabel baik melalui klik mouse, sentuhan layar HP, maupun keyboard.
- Manfaat & Dampak: Memakai `<span>` (bukan `<a href="#">`) saat nonaktif mencegah browser melompat ke puncak halaman atau menyimpan entri history kosong ketika tombol nonaktif terklik.

#### Baris 58-83: Daftar angka halaman dan separator titik tiga (`...`)
```blade
            {{-- Elemen Navigasi Numerik & Dots (Hanya untuk LengthAwarePaginator) --}}
            @if ($isLengthAware && isset($elements))
                @foreach ($elements as $element)
                    {{-- Separator Titik Tiga (Dots) --}}
                    @if (is_string($element))
                        <span aria-hidden="true" class="{{ $dotsClass }}">
                            {{ $element }}
                        </span>
                    @endif

                    {{-- Link Angka Halaman --}}
                    @if (is_array($element))
                        @foreach ($element as $page => $url)
                            @if ($page === $paginator->currentPage())
                                <span aria-current="page" class="{{ $activePageClass }}">
                                    {{ $page }}
                                </span>
                            @else
                                <a href="{{ $url }}" class="{{ $pageLinkClass }}" aria-label="{{ __('Go to page :page', ['page' => $page]) }}">
                                    {{ $page }}
                                </a>
                            @endif
                        @endforeach
                    @endif
                @endforeach
            @endif
```
- Arti: Khusus untuk `LengthAwarePaginator`, meloop array `$elements` bawaan Laravel yang berisi kombinasi string elipsis (`"..."`) dan sub-array pasangan `nomor halaman => URL`, menyorot halaman aktif berwarna kuning dengan `aria-current="page"`, serta merender halaman lain sebagai tombol link.
- Fungsi: Pengecekan `$isLengthAware && isset($elements)` melindungi template jika dipanggil lewat `simplePaginate()` yang tidak menyediakan `$elements`. Perbandingan identik `$page === $paginator->currentPage()` memastikan hanya angka halaman persis yang diberi warna kuning aktif.
- Kegunaan: Memungkinkan admin melompat langsung ke halaman 3, 5, atau halaman terakhir tanpa menekan tombol Next berulang kali.
- Manfaat & Dampak: Kelas `flex-wrap` di container baris 42 mencegah deretan angka halaman memicu scroll horizontal ketika jumlah halaman banyak di layar ponsel sempit.

#### Baris 85-101: Tombol halaman berikutnya (Next) dan penutup navigasi
```blade
            {{-- Tombol Halaman Berikutnya --}}
            @if ($paginator->hasMorePages())
                <a href="{{ $paginator->nextPageUrl() }}" rel="next" class="{{ $navBtnClass }}" aria-label="{{ __('pagination.next') }}">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7" />
                    </svg>
                </a>
            @else
                <span aria-disabled="true" aria-label="{{ __('pagination.next') }}" class="{{ $disabledBtnClass }}">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7" />
                    </svg>
                </span>
            @endif
        </div>
    </nav>
@endif
```
- Arti: Merender tombol panah kanan aktif (`rel="next"`) selama masih ada halaman berikutnya (`hasMorePages()`), atau tombol `<span>` nonaktif jika sudah berada di halaman terakhir.
- Fungsi: Mengarahkan user ke `$paginator->nextPageUrl()` dan menutup blok `<nav>` serta `@if ($paginator->hasPages())`.
- Kegunaan: Melengkapi navigasi maju pada seluruh tabel data admin, penyewa, dan daftar reservasi.
- Manfaat & Dampak: Pemasangan `rel="prev"` dan `rel="next"` serta `aria-label` dari kunci terjemahan Laravel (`pagination.previous`, `pagination.next`) menjaga template tetap ramah SEO sekaligus aksesibel bagi screen reader.

**Catatan Baris Kritis**
- Baris 20 & 37: Pemeriksaan `instanceof LengthAwarePaginator` aman untuk `paginate()` dan `simplePaginate()`, tetapi cabang `@else` memanggil `$paginator->currentPage()` yang tidak tersedia pada `CursorPaginator` (`cursorPaginate()`). Jika suatu hari proyek memakai cursor pagination, baris 37 perlu dijaga dengan `method_exists($paginator, 'currentPage')`.
- Baris 71: Perbandingan ketat `$page === $paginator->currentPage()` mengandalkan key array `$page` bertipe integer dan `currentPage()` mengembalikan integer (sesuai perilaku standar Laravel `UrlWindow`).
