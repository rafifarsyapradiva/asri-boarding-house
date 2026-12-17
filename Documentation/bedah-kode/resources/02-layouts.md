[Kembali ke indeks master resources/](../kode-resources.md)

# Bedah kode Klaster 02: Layouts & root views

Dokumen ini membedah 11 file Blade yang menjadi kerangka utama halaman publik, panel admin, portal penyewa, autentikasi tamu, email transaksional, serta dua view root di `resources/views/`. Setiap file diurai dari baris awal sampai baris terakhir agar alur rendering, variabel bawaan, interaksi Alpine/GSAP, sampai titik rawan bug kelihatan jelas.

---

## `resources/views/layouts/landing.blade.php` (729 baris)

**Konteks File**
File ini adalah master layout untuk seluruh 9 halaman publik di `resources/views/landing/` (seperti `index.blade.php`, `kamar-list.blade.php`, `show.blade.php`, `fasilitas.blade.php`, `galeri.blade.php`, `cara-booking.blade.php`, `testimoni.blade.php`, `tentang-kami.blade.php`, dan `faq.blade.php`) yang semuanya memakai `@extends('layouts.landing')`. Data global seperti `$waNumber` dan `$logoText` disuntikkan otomatis oleh `LayoutSettingComposer` yang didaftarkan di `AppServiceProvider::registerViewComposers()`. Di dalamnya juga tersambung partial `layouts.navigation-landing`, komponen tombol WhatsApp mengambang (`<x-wa-float-button>`), widget chat tamu (`<x-guest-chat-widget>`), bottom bar mobile, animasi GSAP, serta script pelacakan konversi klik WhatsApp.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Deklarasi dokumen HTML, meta dasar, CSRF, dan judul dinamis
```blade
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}" class="scroll-smooth">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="csrf-token" content="{{ csrf_token() }}">
    <meta name="description" content="Hunian kost eksklusif dengan fasilitas premium yang aman, tenteram, dan nyaman di Kota Semarang. Dirancang khusus untuk menunjang produktivitas mahasiswa dan profesional muda.">
    <title>@yield('title', \App\Models\Setting::get('logo_text') . ' - Hunian Kost Eksklusif')</title>
```
- Arti: Pembuka standar HTML5 yang langsung mengatur bahasa halaman dari konfigurasi Laravel, mengaktifkan scroll halus, mendaftarkan meta responsif, menanam token CSRF, memberi deskripsi SEO, dan merakit judul tab browser.
- Fungsi: Laravel mengubah underscore di locale (misal `id_ID` jadi `id-ID`) lewat `str_replace`, menuliskan token sesi aktif dari `csrf_token()` ke tag `<meta>`, dan mengecek apakah view anak mengisi `@section('title')`. Kalau tidak diisi, judul jatuh ke fallback teks logo dari `Setting::get('logo_text')`.
- Kegunaan: Memberi fondasi halaman publik Asri Boarding House agar rapi di layar ponsel maupun desktop, terbaca mesin pencari, dan siap dipakai request AJAX yang butuh header CSRF (seperti guest chat atau cek ketersediaan kamar).
- Manfaat & Dampak: Dengan `@yield('title', ...)` setiap halaman publik bisa pasang judul spesifik tanpa mengulang kerangka `<head>`. Kalau `<meta name="csrf-token">` dihapus, request AJAX lewat Axios di `resources/js/bootstrap.js` yang membaca tag ini akan ditolak Laravel dengan status 419.

#### Baris 10-17: Script anti-flicker dark mode sinkron di `<head>`
```html
    <!-- Anti-Flicker theme detector -->
    <script>
        if (localStorage.theme === 'dark' || (!('theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
            document.documentElement.classList.add('dark');
        } else {
            document.documentElement.classList.remove('dark');
        }
    </script>
```
- Arti: Script kecil yang langsung mengecek apakah pengunjung memilih tema gelap di `localStorage`, atau belum pernah memilih tetapi sistem operasinya sedang memakai dark mode.
- Fungsi: Browser mengeksekusi blok ini secara sinkron saat membaca `<head>`, tepat sebelum merender `<body>`, lalu menambahkan atau mencopot class `dark` pada elemen `<html>`.
- Kegunaan: Mencegah kilatan layar putih sesaat (FOUC tema) ketika pengunjung mode gelap membuka atau berpindah antar halaman landing.
- Manfaat & Dampak: Karena Alpine baru aktif setelah bundle JS `defer` selesai dimuat, menaruh deteksi ini lebih awal membuat tampilan langsung gelap dari frame pertama. Jika dipindahkan ke bawah atau dihapus, pengguna dark mode akan melihat kedipan putih setiap kali pindah halaman.

#### Baris 19-30: Helper global `removeShimmer` untuk transisi loading gambar
```html
    <!-- Global removeShimmer helper to prevent race condition -->
    <script>
        function removeShimmer(imgElement) {
            const placeholder = imgElement.previousElementSibling;
            if (placeholder && placeholder.classList.contains('shimmer-placeholder')) {
                placeholder.classList.add('opacity-0');
                setTimeout(() => {
                    placeholder.remove();
                }, 300);
            }
        }
    </script>
```
- Arti: Fungsi JavaScript global yang mencari elemen saudara tepat sebelum tag `<img>`, lalu memudarkan dan menghapusnya jika elemen itu merupakan skeleton loading berkode class `shimmer-placeholder`.
- Fungsi: Biasanya dipanggil langsung dari atribut `onload="removeShimmer(this)"` pada gambar di halaman landing. Begitu gambar selesai dimuat, class `opacity-0` dipasang agar transisi CSS berjalan 300 ms, baru setelah itu node placeholder dihapus dari DOM lewat `setTimeout`.
- Kegunaan: Dipakai di kartu kamar, galeri, dan hero image supaya placeholder animasi shimmer lenyap rapi ketika foto kost sudah tampil.
- Manfaat & Dampak: Didefinisikan di `<head>` sengaja untuk mencegah race condition, sebab gambar yang sudah ter-cache browser bisa memicu `onload` sebelum script di bagian bawah halaman sempat dibaca. Bila fungsi ini dipindah ke akhir `<body>`, gambar dari cache bisa gagal memanggil `removeShimmer` sehingga lapisan shimmer menutupi foto terus-menerus.

#### Baris 32-38: Pemuatan font Google dan bundle aset Vite
```blade
    <!-- Fonts: Space Grotesk for Headings, Plus Jakarta Sans for Body -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@500;750;800&display=swap" rel="stylesheet">

    <!-- Styles / Scripts -->
    @vite(['resources/css/app.css', 'resources/js/app.js'])
```
- Arti: Membuka koneksi dini ke server Google Fonts, memuat dua keluarga huruf (`Plus Jakarta Sans` dan `Space Grotesk`), lalu menyisipkan file CSS dan JS hasil kompilasi Vite.
- Fungsi: Tag `preconnect` mempercepat handshake DNS/TLS ke Google Fonts, sedangkan directive `@vite` membaca `public/build/manifest.json` (atau server HMR saat file `public/hot` ada) untuk mencetak tag `<link>` dan `<script type="module">`.
- Kegunaan: Memasang identitas tipografi Neo-Brutalist Asri Boarding House beserta seluruh utility Tailwind CSS, Axios, dan komponen Alpine (`themeToggle`, perlindungan klik ganda OAuth).
- Manfaat & Dampak: Tanpa `@vite`, seluruh tata letak Tailwind dan tombol interaktif berbasis Alpine di halaman landing berhenti bekerja. Menghapus `preconnect` tidak membuat halaman error, tetapi sedikit memperlambat tampilnya huruf kustom pada koneksi lambat.

#### Baris 40-82: Style global font dan utility bayangan keras Neo-Brutalism
```html
    <!-- Neo-Brutalism Global Custom Style -->
    <style>
        body {
            font-family: 'Plus Jakarta Sans', ui-sans-serif, system-ui, sans-serif;
            background-color: #ffffff;
        }
        h1, h2, h3, h4, h5, h6 {
            font-family: 'Space Grotesk', sans-serif;
        }
        /* Custom Hard Shadow Utilities - Responsive to prevent mobile overflow */
        .neo-btn-shadow {
            box-shadow: 2px 2px 0px 0px #000000;
        }
        @media (min-width: 640px) {
            .neo-btn-shadow {
                box-shadow: 4px 4px 0px 0px #000000;
            }
        }
        .neo-card-shadow {
            box-shadow: 4px 4px 0px 0px #000000;
        }
        @media (min-width: 768px) {
            .neo-card-shadow {
                box-shadow: 8px 8px 0px 0px #000000;
            }
        }
        .neo-card-shadow-yellow {
            box-shadow: 4px 4px 0px 0px #FACC15;
        }
        @media (min-width: 768px) {
            .neo-card-shadow-yellow {
                box-shadow: 8px 8px 0px 0px #FACC15;
            }
        }
        .neo-shadow-sm {
            box-shadow: 1.5px 1.5px 0px 0px #000000;
        }
        @media (min-width: 640px) {
            .neo-shadow-sm {
                box-shadow: 3px 3px 0px 0px #000000;
            }
        }
```
- Arti: Aturan CSS inline yang menetapkan font isi vs judul serta 4 class bayangan solid tanpa blur (`.neo-btn-shadow`, `.neo-card-shadow`, `.neo-card-shadow-yellow`, `.neo-shadow-sm`) yang ukurannya mengecil di layar mobile.
- Fungsi: Browser merender bayangan kotak tegas (offset X dan Y sama, blur 0px) dengan ketebalan berbeda berdasarkan breakpoint 640px dan 768px.
- Kegunaan: Memberi ciri khas desain Neo-Brutalist di tombol CTA, kartu kamar, kartu promo, dan tombol navigasi halaman publik.
- Manfaat & Dampak: Mengecilkan offset bayangan di bawah 640px/768px mencegah elemen meluber keluar viewport ponsel yang bikin halaman bisa digeser menyamping. Kalau dihapus, semua class `neo-*` di halaman landing jadi datar tanpa efek timbul.

#### Baris 83-135: Penipisan border di mobile dan efek tekan tombol
```css
        /* Responsive Brutalist Borders to prevent viewport crowding on mobile */
        @media (max-width: 640px) {
            .border-4 {
                border-width: 2px !important;
            }
            .border-b-4 {
                border-bottom-width: 2px !important;
            }
            .border-t-4 {
                border-top-width: 2px !important;
            }
            .border-r-4 {
                border-right-width: 2px !important;
            }
            .border-l-4 {
                border-left-width: 2px !important;
            }
            .border-8 {
                border-width: 4px !important;
            }
            .border-t-8 {
                border-top-width: 4px !important;
            }
            .border-b-8 {
                border-bottom-width: 4px !important;
            }
        }
        
        /* Interactive button transitions - ONLY for hover on pointer devices */
        .neo-btn-interactive, .neo-btn-yellow-interactive {
            transition: transform 0.1s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.1s cubic-bezier(0.16, 1, 0.3, 1);
        }
        
        @media (hover: hover) {
            .neo-btn-interactive:hover {
                transform: translate(2px, 2px);
                box-shadow: 2px 2px 0px 0px #000000;
            }
            .neo-btn-yellow-interactive:hover {
                transform: translate(2px, 2px);
                box-shadow: 2px 2px 0px 0px #000000;
            }
            #wa-floating-button:hover {
                transform: translate(2px, 2px) !important;
                box-shadow: 2px 2px 0px 0px #000000 !important;
            }
        }

        /* Active touch styles for both touch and desktop click - stable position on click */
        .neo-btn-interactive:active, .neo-btn-yellow-interactive:active {
            transform: translate(2px, 2px) !important;
            box-shadow: 1px 1px 0px 0px #000000 !important;
        }
```
- Arti: Pada layar sempit (maksimal 640px), garis tepi `border-4` dan `border-8` dipangkas separuhnya; sementara tombol interaktif diberi animasi seolah masuk ke dalam ketika di-hover (khusus perangkat mouse) atau ditekan (`:active`).
- Fungsi: Media query `@media (max-width: 640px)` menimpa ketebalan border Tailwind memakai `!important`, lalu `@media (hover: hover)` membatasi efek hover hanya untuk perangkat dengan kursor agar state hover tidak nyangkut di layar sentuh.
- Kegunaan: Membuat UI di smartphone terasa lebih lega dan memberi umpan balik taktil saat pengguna menekan tombol booking, login, atau tombol WhatsApp.
- Manfaat & Dampak: Pemakaian `!important` pada kelas Tailwind `.border-4` dan `.border-8` bekerja secara global di seluruh halaman landing. Perlu hati-hati jika ada komponen khusus yang tetap ingin border 4px di mobile karena aturan ini akan mengalahkannya.

#### Baris 137-166: Posisi aman tombol mengambang WhatsApp dan widget chat tamu
```css
        /* Floating Button Layout - Safe bottom spacing for Mobile Bottom Navigation */
        #wa-floating-button {
            border: 4px solid #000000 !important;
            box-shadow: 4px 4px 0px 0px #000000 !important;
            border-radius: 0px !important;
            transition: all 0.2s ease-in-out;
            bottom: 5rem !important; /* Move up for bottom bar */
        }
        
        #guest-chat-toggle {
            bottom: 9.5rem !important; /* Move up for bottom bar & WA button */
        }
        
        #guest-chat-window {
            bottom: 14rem !important; /* Move up to clear bottom bar and toggle */
        }

        @media (min-width: 1024px) {
            #wa-floating-button {
                bottom: 1.5rem !important;
            }
            #guest-chat-toggle {
                bottom: 1.5rem !important;
                right: 6rem !important;
            }
            #guest-chat-window {
                bottom: 6rem !important;
                right: 6rem !important;
            }
        }
```
- Arti: Mengatur koordinat `bottom` dan `right` untuk tiga elemen floating: tombol WA (`#wa-floating-button`), tombol buka chat (`#guest-chat-toggle`), dan jendela chat (`#guest-chat-window`).
- Fungsi: Di layar kecil (< 1024px), ketiganya disusun vertikal ke atas mulai dari `5rem`, `9.5rem`, dan `14rem` supaya tidak bertumpuk dengan bilah navigasi bawah mobile (`h-16`). Di layar desktop (`>= 1024px`), bottom bar disembunyikan sehingga tombol WA dan chat turun ke `1.5rem` dan berjejer horizontal.
- Kegunaan: Menjaga dua fitur komunikasi utama calon penyewa tetap bisa diklik tanpa saling menutupi di ukuran layar apa pun.
- Manfaat & Dampak: Jika aturan `bottom` mobile dihapus, tombol WhatsApp dan tombol chat akan tenggelam di balik bottom navigation bar sehingga sulit disentuh di HP.

#### Baris 168-262: Override kontras WCAG AA dan OLED dark mode
```css
        /* WCAG AA Contrast & OLED Dark Mode Boosters */
        .dark body {
            background-color: #030712 !important; /* OLED black */
            color: #f9fafb !important;
        }
        .dark .bg-slate-900 {
            background-color: #030712 !important;
        }
        .dark .bg-slate-50,
        .dark .bg-gray-50 {
            background-color: #0b0f19 !important;
        }
        .dark .bg-white {
            background-color: #111827 !important; /* bg-gray-900 */
        }
        /* ... pemetaan .text-slate-500 s/d .text-gray-800 (baris 183-194) ... */
        .dark .bg-white.text-black,
        .dark .bg-white .text-black,
        .dark .bg-white input,
        .dark .bg-white select,
        .dark .bg-white textarea {
            color: #f9fafb !important;
        }
        /* ... fokus input/select/option dan proteksi teks hitam pada latar kuning/hijau WA (baris 203-262) ... */
```
- Arti: Sekumpulan aturan CSS global saat `html.dark` aktif untuk membalik warna permukaan putih (`bg-white`) menjadi abu sangat gelap (`#111827`), latar body jadi hitam pekat OLED (`#030712`), menaikkan keterbacaan teks abu-abu, lalu secara khusus menjaga teks tetap hitam di atas aksen kuning (`bg-yellow-*`) dan hijau WhatsApp (`#25D366`), termasuk kasus berlapis seperti kartu putih di dalam seksi kuning dan badge kuning di dalam kartu putih.
- Fungsi: Menimpa class warna terang dari halaman-halaman landing (baris 169-262) secara terpusat sehingga halaman anak tidak wajib menulis prefix `dark:` di setiap satu elemen.
- Kegunaan: Menjaga rasio kontras teks tetap lolos standar keterbacaan WCAG AA di mode gelap, terutama pada bagian `#cara-booking`, form filter kamar, dropdown `<select>`, dan tombol kuning/hijau.
- Manfaat & Dampak: Pendekatan override terpusat ini menghemat banyak class `dark:` di view anak, tapi ada efek samping: karena semua pakai `!important` dan selektor bertingkat, menimpa warna elemen tertentu di satu halaman anak butuh selektor dengan spesifisitas lebih tinggi. Kalau blok baris 213-253 dihapus, teks di atas tombol kuning saat dark mode bisa berubah putih dan nyaris tak terbaca.

#### Baris 264-291: Transisi shimmer, anti-FOUC GSAP, dan animasi marquee
```css
        /* Shimmer placeholder fade transition */
        .shimmer-placeholder {
            transition: opacity 0.3s ease-in-out !important;
        }

        /* Anti-FOUC (Flash of Unstyled Content) */
        .gsap-reveal {
            opacity: 0;
            visibility: hidden;
        }

        /* Brutalist Marquee Animation CSS */
        @keyframes marquee-scroll {
            0% { transform: translateX(0); }
            100% { transform: translateX(-100%); }
        }
        .brutalist-marquee-container {
            overflow: hidden;
            white-space: nowrap;
            display: flex;
            width: 100%;
        }
        .brutalist-marquee-content {
            display: inline-block;
            flex-shrink: 0;
            min-width: 100%;
            animation: marquee-scroll 25s linear infinite;
        }
```
- Arti: Tiga utilitas animasi CSS murni: fade-out untuk shimmer gambar, penyembunyian awal elemen `.gsap-reveal` sebelum GSAP berjalan, serta pita teks berjalan (marquee) tanpa henti selama 25 detik per putaran.
- Fungsi: `.gsap-reveal` menahan elemen hero supaya tidak muncul duluan lalu berkedip saat animasi GSAP mulai. Sementara `@keyframes marquee-scroll` menggeser konten pita dari `0` ke `-100%` sumbu X terus-menerus.
- Kegunaan: `.shimmer-placeholder` bekerja berpasangan dengan fungsi `removeShimmer()`, `.gsap-reveal` dipakai di bagian hero halaman utama, dan `.brutalist-marquee-*` dipakai untuk banner teks berjalan bergaya brutalist di landing page.
- Manfaat & Dampak: Menyembunyikan `.gsap-reveal` membuat animasi masuk terlihat rapi, namun punya risiko besar: jika script GSAP dari CDN gagal dimuat atau browser mematikan JS, elemen dengan class `.gsap-reveal` akan tetap `opacity: 0; visibility: hidden` selamanya.

#### Baris 293-337: Override border dan bayangan putih untuk dark mode
```css
        /* Global Brutalist Dark Mode Accessibility Contrast Boosters */
        .dark .border-black {
            border-color: #ffffff !important;
        }
        .dark .border-b-4.border-black {
            border-bottom-color: #ffffff !important;
        }
        /* ... border-t-4, border-r-4, border-l-4, border-2 (baris 300-311) ... */
        .dark .neo-card-shadow, .dark .shadow-\[4px_4px_0px_0px_rgba\(0\,0\,0\,1\)\] {
            box-shadow: 4px 4px 0px 0px #ffffff !important;
        }
        .dark .neo-btn-shadow {
            box-shadow: 2px 2px 0px 0px #ffffff !important;
        }
        @media (min-width: 640px) {
            .dark .neo-btn-shadow {
                box-shadow: 4px 4px 0px 0px #ffffff !important;
            }
        }
        @media (min-width: 768px) {
            .dark .neo-card-shadow, .dark .shadow-\[8px_8px_0px_0px_rgba\(0\,0\,0\,1\)\] {
                box-shadow: 8px 8px 0px 0px #ffffff !important;
            }
        }
        .dark .neo-shadow-sm {
            box-shadow: 1.5px 1.5px 0px 0px #ffffff !important;
        }
        @media (min-width: 640px) {
            .dark .neo-shadow-sm {
                box-shadow: 3px 3px 0px 0px #ffffff !important;
            }
        }
    </style>
</head>
```
- Arti: Membalik garis tepi hitam (`.border-black`) dan bayangan keras hitam (`.neo-card-shadow`, `.neo-btn-shadow`, `.neo-shadow-sm`, serta utility shadow arbitrary Tailwind) menjadi warna putih `#ffffff` saat tema gelap aktif.
- Fungsi: Ketika class `dark` ada di `<html>`, semua bingkai dan bayangan brutalist di halaman landing otomatis berganti menjadi putih mengikuti breakpoint responsifnya.
- Kegunaan: Mempertahankan estetika garis tegas dan kontras batas kartu/tombol di atas latar hitam pekat `#030712`.
- Manfaat & Dampak: Tanpa blok ini, border dan bayangan hitam akan menyatu dengan latar gelap sehingga kartu dan tombol terlihat melayang tanpa batas.

#### Baris 338-360: Pembuka `<body>`, banner reservasi belum aktif, navbar publik, dan konten utama
```blade
<body class="antialiased flex flex-col min-h-screen text-black bg-white">

    @auth
        @if(auth()->user()->role === 'penyewa')
            @php
                $pendingReservasi = auth()->user()->latest_active_reservasi;
            @endphp
            @if($pendingReservasi && in_array($pendingReservasi->status, ['pending', 'dp', 'lunas']))
                <div class="bg-yellow-400 text-black border-b-4 border-black px-6 py-3.5 text-center font-black text-xs sm:text-sm uppercase tracking-wider relative z-50">
                    ⚠️ Anda memiliki reservasi Kamar {{ $pendingReservasi->kamar?->nomor_kamar ?? '-' }} yang belum aktif (Status: {{ strtoupper($pendingReservasi->status) }}). 
                    <a href="{{ route('penyewa.reservasi.pembayaran', $pendingReservasi->id) }}" class="underline hover:text-gray-800 ml-1.5 inline-block">
                        Klik di sini untuk melanjutkan pembayaran / melihat detail &rarr;
                    </a>
                </div>
            @endif
        @endif
    @endauth

    @include('layouts.navigation-landing')

    <main class="flex-grow">
        @yield('content')
    </main>
```
- Arti: Membuka kerangka flex vertikal penuh setinggi layar, menampilkan pita peringatan kuning di paling atas jika penyewa yang sedang login masih punya reservasi dalam proses, lalu memasukkan navbar publik dan slot konten halaman anak.
- Fungsi: Directive `@auth` memastikan pengecekan hanya jalan kalau ada sesi login. Untuk user ber-role `penyewa`, akses properti `latest_active_reservasi` memanggil accessor `User::getLatestActiveReservasiAttribute()` yang mengambil reservasi terbaru berstatus `pending` atau `dp`. Jika ditemukan, tampil banner kuning dengan nomor kamar (pakai nullsafe `?->`) dan tautan ke `route('penyewa.reservasi.pembayaran', $pendingReservasi->id)`. Setelah itu `layouts.navigation-landing` di-render, dan `@yield('content')` menempati `<main class="flex-grow">` agar footer selalu terdorong ke dasar layar.
- Kegunaan: Mengingatkan calon penyewa yang sempat mampir kembali ke landing page agar tidak lupa menyelesaikan pembayaran reservasi mereka.
- Manfaat & Dampak: Penempatan `flex-col min-h-screen` + `flex-grow` menjaga footer tetap di bawah meskipun isi halaman sedikit. Perhatikan juga bahwa `$pendingReservasi->kamar?->nomor_kamar` memicu lazy-loading relasi `kamar` jika belum di-eager-load, dan status `'lunas'` di `in_array` sebenarnya tidak pernah masuk karena accessor di model `User` hanya memfilter `['pending', 'dp']`.

#### Baris 362-437: Footer Neo-Brutalist (info brand, tipe kamar, kontak, dan copyright)
```blade
    <!-- Footer Section: Neo-Brutalism Theme -->
    <footer class="bg-black text-white pt-16 pb-12 border-t-8 border-yellow-400">
        <div class="max-w-6xl mx-auto px-6 grid grid-cols-1 md:grid-cols-4 gap-10">
            
            <!-- Column 1: Brand Info (baris 367-383) -->
            <div class="space-y-5 col-span-1 md:col-span-2">
                <a href="{{ route('landing.index') }}" id="footer-brand-logo" class="inline-flex items-center gap-3 bg-yellow-400 text-black border-4 border-black p-3.5 neo-btn-shadow font-black uppercase tracking-wider text-xl">
                    <span>{{ \App\Models\Setting::get('logo_icon') }}</span>
                    <span>{{ \App\Models\Setting::get('logo_text') }}</span>
                </a>
                <!-- deskripsi singkat & badge WiFi CEPAT / GRATIS LISTRIK -->
            </div>

            <!-- Column 2: Tipe Kamar (baris 386-393) -->
            <!-- link ke route('landing.kamar') dengan query ?tipe_kamar=vip, deluxe, standar -->

            <!-- Column 3: Hubungi Kami (baris 396-416) -->
            <div class="space-y-4">
                <h4 class="text-yellow-400 font-black text-base uppercase tracking-wider">Hubungi Kami</h4>
                <ul class="space-y-3.5 text-sm font-semibold">
                    <li class="flex items-start gap-2.5">
                        <span class="text-yellow-400">📍</span>
                        <span class="text-gray-300">{{ \App\Models\Setting::get('contact_address') }}</span>
                    </li>
                    <li class="flex items-center gap-2.5">
                        <span class="text-yellow-400">💬</span>
                        @php
                            $rawWa = \App\Models\Setting::get('contact_whatsapp') ?? config('reservasi.admin_wa') ?? '62895330031313';
                            $cleanWa = \App\Models\Setting::formatWhatsapp($rawWa);
                        @endphp
                        <a href="https://wa.me/{{ $cleanWa }}" target="_blank" rel="noopener noreferrer" id="footer-wa-link" class="text-white hover:text-yellow-400 hover:underline transition">{{ $rawWa }}</a>
                    </li>
                    <li class="flex items-center gap-2.5">
                        <span class="text-yellow-400">✉️</span>
                        <a href="mailto:{{ \App\Models\Setting::get('contact_email') }}" id="footer-email-link" class="text-white hover:text-yellow-400 hover:underline transition">{{ \App\Models\Setting::get('contact_email') }}</a>
                    </li>
                </ul>
            </div>
        </div>

        <!-- Copyright bar (baris 421-436) -->
        <div class="max-w-6xl mx-auto px-6 border-t-4 border-gray-800 mt-12 pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs font-bold">
            <p>© 2026 {{ \App\Models\Setting::get('logo_text') }}. Hak Cipta Dilindungi.</p>
            <div class="flex flex-wrap gap-4">
                <a href="{{ route('landing.tentangKami') }}" id="footer-tentang-kami" ...>Tentang Kami</a>
                <!-- tautan landing.testimoni, landing.galeri, landing.kamar, reservasi.login, reservasi.register -->
            </div>
        </div>
    </footer>
```
- Arti: Bagian kaki halaman berlatar hitam dengan garis atas kuning tebal yang dibagi menjadi 3 kolom informasi (identitas kost, pintasan filter tipe kamar, dan kontak) plus baris hak cipta serta navigasi sekunder.
- Fungsi: Mengambil data brand, alamat, email, dan WhatsApp lewat `\App\Models\Setting::get(...)`. Untuk WhatsApp, nomor mentah dari setting (atau fallback `config('reservasi.admin_wa')` lalu `'62895330031313'`) dibersihkan ke format internasional `62...` menggunakan `Setting::formatWhatsapp($rawWa)` agar tautan `https://wa.me/...` valid. Setiap tautan penting diberi atribut `id` unik (seperti `footer-wa-link` yang dipakai script pelacakan analitik di bawah).
- Kegunaan: Memberi akses cepat ke daftar kamar per kategori (`vip`, `deluxe`, `standar`), kontak langsung pengelola, halaman informasi, serta portal login/registrasi.
- Manfaat & Dampak: Pemakaian `rel="noopener noreferrer"` pada tautan WhatsApp `target="_blank"` menutup celah tabnabbing. Namun, pemanggilan `Setting::get(...)` langsung di sini sebenarnya mengulang data yang sudah disiapkan `LayoutSettingComposer`, dan tahun copyright `2026` masih ditulis statis (berbeda dengan `date('Y')` di layout email).

#### Baris 439-444: Komponen floating WhatsApp dan widget chat tamu
```blade
    <!-- WhatsApp Floating Button -->
    <x-wa-float-button :wa-number="$waNumber" :logo-text="$logoText" :message="View::hasSection('wa_custom_message') ? View::yieldContent('wa_custom_message') : null" />

    <!-- Guest Chat Widget -->
    <x-guest-chat-widget />
```
- Arti: Menyisipkan dua komponen Blade kustom di sudut bawah halaman: tombol chat WhatsApp mengambang dan kotak obrolan langsung untuk pengunjung tanpa login.
- Fungsi: `<x-wa-float-button>` menerima `$waNumber` dan `$logoText` dari `LayoutSettingComposer`, serta mengecek lewat `View::hasSection('wa_custom_message')` apakah halaman anak (misalnya halaman detail kamar) menyediakan pesan WA khusus. Jika ada, nilainya diambil memakai `View::yieldContent('wa_custom_message')`. Komponen `<x-guest-chat-widget />` merender tombol `#guest-chat-toggle` dan jendela `#guest-chat-window`.
- Kegunaan: Memungkinkan calon penyewa bertanya soal kamar spesifik lewat WhatsApp dengan teks terisi otomatis, atau langsung chatting dengan admin di dalam web tanpa membuat akun.
- Manfaat & Dampak: Menggunakan `View::hasSection` membuat satu tombol WA global bisa adaptif per halaman. Jika `LayoutSettingComposer` dilepas dari `AppServiceProvider`, baris 440 akan melempar error `Undefined variable $waNumber` dan `$logoText`.

#### Baris 445-477: Bilah navigasi bawah khusus mobile (Thumb-Zone)
```blade
    <!-- Mobile Bottom Navigation Bar (Thumb-Zone Design) -->
    <div class="lg:hidden fixed bottom-0 left-0 right-0 z-40 bg-white dark:bg-slate-900 border-t-4 border-black dark:border-white h-16 flex items-center justify-around px-2 py-1 text-black dark:text-white">
        <!-- Beranda -->
        <a href="{{ route('landing.index') }}" class="flex flex-col items-center justify-center w-14 h-12 hover:text-yellow-600 dark:hover:text-yellow-400 transition active:scale-95">
            <span class="text-xl">🏠</span>
            <span class="text-[9px] font-black uppercase tracking-wider mt-0.5">Beranda</span>
        </a>
        <!-- Fasilitas (route('landing.fasilitas')) & Cari Kamar (route('landing.kamar')) pada baris 453-463 -->
        
        <!-- Tanya Admin (Triggers Guest Chat Widget) -->
        <button onclick="const chatToggle = document.getElementById('guest-chat-toggle'); if(chatToggle) chatToggle.click();" 
                class="flex flex-col items-center justify-center w-14 h-12 hover:text-yellow-600 dark:hover:text-yellow-400 transition focus:outline-none active:scale-95 cursor-pointer">
            <span class="text-xl">💬</span>
            <span class="text-[9px] font-black uppercase tracking-wider mt-0.5">Chat</span>
        </button>
        
        <!-- Akun / Dashboard -->
        <a href="{{ route('dashboard') }}" class="flex flex-col items-center justify-center w-14 h-12 hover:text-yellow-600 dark:hover:text-yellow-400 transition active:scale-95">
            <span class="text-xl">👤</span>
            <span class="text-[9px] font-black uppercase tracking-wider mt-0.5">Akun</span>
        </a>
    </div>
```
- Arti: Menu navigasi 5 ikon yang menempel di bagian bawah layar khusus perangkat kecil (`lg:hidden`): Beranda, Fasilitas, Cari, Chat, dan Akun.
- Fungsi: Empat tombol berupa tautan standar ke rute Laravel (`landing.index`, `landing.fasilitas`, `landing.kamar`, dan `dashboard` yang otomatis me-redirect ke login atau dashboard sesuai peran), sedangkan tombol Chat memakai inline `onclick` untuk mensimulasikan klik pada `#guest-chat-toggle`.
- Kegunaan: Mempermudah navigasi satu tangan di ponsel seperti aplikasi native, sehingga pengunjung tidak perlu terus menjangkau menu hamburger di atas layar.
- Manfaat & Dampak: Pengecekan `if(chatToggle)` menjaga tombol tidak melempar error kalau widget chat suatu saat dicopot. Karena bar ini punya posisi `fixed bottom-0 h-16`, bagian paling bawah footer bisa sedikit tertutup di layar mobile jika tidak diberi padding bawah ekstra.

#### Baris 479-491: Pemuatan pustaka GSAP & ScrollTrigger serta inisialisasi `matchMedia`
```html
    <!-- GSAP Libraries -->
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js" defer></script>
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js" defer></script>

    <!-- Custom GSAP Animations -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // Register ScrollTrigger plugin
            gsap.registerPlugin(ScrollTrigger);

            // Responsive Animations via matchMedia
            const mm = gsap.matchMedia();
```
- Arti: Memuat GSAP v3.12.5 beserta plugin ScrollTrigger dari CDN jsDelivr dengan atribut `defer`, lalu mendaftarkan plugin dan menyiapkan pengatur animasi responsif `gsap.matchMedia()` setelah DOM siap.
- Fungsi: Karena script eksternal memakai `defer`, browser mengunduhnya paralel dan mengeksekusinya berurutan sebelum event `DOMContentLoaded` ditembakkan. Setelah itu `gsap.registerPlugin(ScrollTrigger)` mengaktifkan animasi berbasis scroll dan `mm` disiapkan untuk memisahkan efek desktop vs mobile.
- Kegunaan: Menjadi mesin gerak untuk efek magnetik tombol, hover elastis kartu galeri, animasi scroll-reveal, dan timeline masuk pada bagian hero.
- Manfaat & Dampak: Tidak ada pengecekan `if (typeof gsap === 'undefined') return;` di awal callback. Jika CDN jsDelivr tidak dapat diakses (offline/terblokir), baris 487 langsung melempar `ReferenceError` dan menghentikan seluruh blok animasi termasuk pengembalian visibilitas `.gsap-reveal`.

#### Baris 492-585: Animasi GSAP khusus desktop (`min-width: 1024px`)
```javascript
            // DESKTOP Only Animations (>= 1024px)
            mm.add("(min-width: 1024px)", () => {
                // 1. Magnetic Buttons - Prevent shift during mousedown/click
                const magneticElements = document.querySelectorAll('.neo-btn-interactive, .neo-btn-yellow-interactive');
                magneticElements.forEach(el => {
                    let isMouseDown = false;

                    el.addEventListener('mousedown', () => {
                        isMouseDown = true;
                        gsap.to(el, {
                            x: 0,
                            y: 0,
                            duration: 0.1,
                            overwrite: "auto"
                        });
                    });

                    el.addEventListener('mouseup', () => {
                        isMouseDown = false;
                    });

                    el.addEventListener('mousemove', (e) => {
                        if (isMouseDown) return;
                        const rect = el.getBoundingClientRect();
                        const x = e.clientX - rect.left - (rect.width / 2);
                        const y = e.clientY - rect.top - (rect.height / 2);
                        
                        // Move button slightly towards cursor
                        gsap.to(el, {
                            x: x * 0.3,
                            y: y * 0.3,
                            duration: 0.3,
                            ease: "power2.out",
                            overwrite: "auto"
                        });
                    });
                    
                    el.addEventListener('mouseleave', () => {
                        isMouseDown = false;
                        // Snap back with elastic spring
                        gsap.to(el, {
                            x: 0,
                            y: 0,
                            duration: 0.6,
                            ease: "elastic.out(1.2, 0.4)",
                            overwrite: "auto"
                        });
                    });
                });

                // 2. Elastic Hover on Cards (baris 543-563)
                const cards = document.querySelectorAll('.gallery-card');
                cards.forEach(card => {
                    card.addEventListener('mouseenter', () => {
                        gsap.to(card, { y: -6, x: -2, boxShadow: "10px 10px 0px 0px #000000", duration: 0.4, ease: "back.out(1.7)" });
                    });
                    card.addEventListener('mouseleave', () => {
                        gsap.to(card, { y: 0, x: 0, boxShadow: "8px 8px 0px 0px #000000", duration: 0.4, ease: "back.out(1.7)" });
                    });
                });

                // 3. Scroll Reveal for Cards (staggered + rotation) (baris 566-584)
                document.querySelectorAll('.gsap-scroll-reveal-container').forEach(container => {
                    const reveals = container.querySelectorAll('.gsap-scroll-reveal');
                    if (reveals.length > 0) {
                        gsap.from(reveals, {
                            scrollTrigger: { trigger: container, start: "top 85%", toggleActions: "play none none none" },
                            opacity: 0, y: 60, rotate: -2, scale: 0.95, duration: 0.8, stagger: 0.15, ease: "back.out(1.5)"
                        });
                    }
                });
            });
```
- Arti: Tiga animasi khusus layar besar: tombol magnetik yang sedikit mengikuti posisi kursor, kartu galeri yang terangkat elastis saat di-hover, dan kemunculan bertahap (stagger) kartu dengan sedikit rotasi saat di-scroll.
- Fungsi: Untuk magnetic button, jarak kursor dari titik tengah tombol dikalikan `0.3` agar tombol bergeser halus, lalu dikembalikan ke `(0, 0)` saat `mousedown` (agar klik tidak meleset) dan memantul elastis saat `mouseleave`. Pada `.gallery-card`, GSAP menganimasikan koordinat `x`/`y` dan `boxShadow`. Untuk `.gsap-scroll-reveal`, animasi dipicu satu kali (`play none none none`) saat kontainer menyentuh 85% tinggi viewport.
- Kegunaan: Menghidupkan interaksi halaman publik di desktop tanpa membebani perangkat mobile.
- Manfaat & Dampak: Flag `isMouseDown` mencegah bug klasik magnetic button di mana tombol lari saat ditekan. Satu catatan kecil: di baris 549 dan 558, `boxShadow` inline disetel hitam `#000000` sehingga di mode gelap pada `.gallery-card`, GSAP akan menulis style inline bayangan hitam (menimpa bayangan putih CSS kecuali `.dark` memakai `!important`).

#### Baris 587-607: Animasi GSAP khusus mobile (`max-width: 1023px`)
```javascript
            // MOBILE Only Animations (< 1024px)
            mm.add("(max-width: 1023px)", () => {
                // 1. Simple Card Scroll Reveal without heavy rotation/scale for smooth performance
                document.querySelectorAll('.gsap-scroll-reveal-container').forEach(container => {
                    const reveals = container.querySelectorAll('.gsap-scroll-reveal');
                    if (reveals.length > 0) {
                        gsap.from(reveals, {
                            scrollTrigger: {
                                trigger: container,
                                start: "top 90%",
                                toggleActions: "play none none none"
                            },
                            opacity: 0,
                            y: 30,
                            duration: 0.6,
                            stagger: 0.1,
                            ease: "power2.out"
                        });
                    }
                });
            });
```
- Arti: Versi ringan dari animasi scroll reveal khusus tablet dan ponsel, tanpa efek rotasi, skala, maupun efek magnetik kursor.
- Fungsi: Saat kontainer `.gsap-scroll-reveal-container` masuk ke 90% viewport, elemen anak `.gsap-scroll-reveal` naik sejauh `30px` dari transparan menjadi penuh dengan jeda 0.1 detik antar item.
- Kegunaan: Menjaga frame rate tetap lancar di smartphone kelas menengah ke bawah saat pengunjung menggulir katalog kamar atau testimoni.
- Manfaat & Dampak: Memisahkan konfigurasi mobile dan desktop lewat `gsap.matchMedia()` juga membuat GSAP otomatis membersihkan animasi jika ukuran jendela berubah melintasi batas `1024px`.

#### Baris 609-664: Pengaktifan `.gsap-reveal` dan timeline animasi Hero global
```javascript
            // GLOBAL Animations (All screen sizes) - Guarded per target to avoid GSAP missing-target console warnings
            const gsapReveals = document.querySelectorAll(".gsap-reveal");
            if (gsapReveals.length > 0) {
                gsap.set(gsapReveals, { visibility: "visible", opacity: 1 });
            }

            const hasHeroElements = document.querySelector(".hero-tagline, .hero-title-line, .hero-description, .hero-cta-btn, .hero-image-container");
            if (hasHeroElements) {
                const tl = gsap.timeline();

                if (document.querySelector(".hero-tagline")) {
                    tl.from(".hero-tagline", { y: -30, opacity: 0, duration: 0.6, ease: "back.out(1.5)", delay: 0.2 });
                }
                if (document.querySelector(".hero-title-line")) {
                    tl.from(".hero-title-line", { y: "100%", opacity: 0, duration: 0.8, ease: "power4.out" }, "-=0.3");
                }
                if (document.querySelector(".hero-description")) {
                    tl.from(".hero-description", { y: 20, opacity: 0, duration: 0.6, ease: "power2.out" }, "-=0.4");
                }
                if (document.querySelector(".hero-cta-btn")) {
                    tl.from(".hero-cta-btn", { scale: 0.9, opacity: 0, duration: 0.5, stagger: 0.1, ease: "back.out(1.8)" }, "-=0.3");
                }
                if (document.querySelector(".hero-image-container")) {
                    tl.from(".hero-image-container", { opacity: 0, x: 50, rotate: 3, duration: 0.8, ease: "power3.out" }, "-=0.5");
                }
            }
        });
    </script>
```
- Arti: Membuka visibilitas semua elemen `.gsap-reveal` yang awalnya disembunyikan CSS, lalu menjalankan rangkaian animasi masuk secara berurutan dan sedikit tumpang tindih pada komponen hero (tagline, judul, deskripsi, tombol CTA, dan gambar hero).
- Fungsi: Setiap selector dicek dulu dengan `document.querySelector` sebelum dimasukkan ke `gsap.timeline()`, dan parameter offset seperti `"-=0.3"` membuat tahap berikutnya mulai 0.3 detik sebelum tahap sebelumnya selesai.
- Kegunaan: Memberi kesan pembukaan yang dinamis di halaman beranda (`landing/index.blade.php`) dan halaman lain yang memakai class hero tersebut.
- Manfaat & Dampak: Pengecekan eksistensi per selector menghilangkan peringatan "GSAP target not found" di console pada halaman landing lain yang tidak memiliki section hero (seperti halaman FAQ atau Tentang Kami).

#### Baris 668-729: Pelacakan analitik konversi klik WhatsApp dan penutup dokumen
```blade
    <!-- WhatsApp Analytics Conversion Tracking -->
    <script>
        document.addEventListener('DOMContentLoaded', function () {
            document.addEventListener('click', function (e) {
                const anchor = e.target.closest('a');
                if (anchor && anchor.href && anchor.href.includes('wa.me')) {
                    // Determine click source
                    let source = 'unknown';
                    let roomId = null;
                    
                    if (anchor.id === 'wa-floating-button') {
                        source = 'floating_button';
                    } else if (anchor.id === 'footer-wa-link') {
                        source = 'footer';
                    } else if (anchor.id === 'btn-whatsapp-admin-faq') {
                        source = 'faq_page';
                    } else if (anchor.id === 'btn-whatsapp-admin-cta') {
                        source = 'cara_booking_cta';
                    } else if (anchor.id === 'lightbox-wa-btn') {
                        source = 'gallery_lightbox';
                    } else if (anchor.classList.contains('kamar-action-btn')) {
                        source = 'room_card';
                        const card = anchor.closest('.kamar-card');
                        if (card) {
                            roomId = card.getAttribute('data-id');
                        }
                    } else if (anchor.closest('.promo-card')) {
                        source = 'promo_package';
                    } else if (anchor.id === 'cta-wa-link') {
                        source = 'gallery_cta';
                    } else if (anchor.getAttribute('href') && anchor.getAttribute('href').includes('galeri')) {
                        source = 'gallery_page';
                    } else if (anchor.getAttribute('href') && anchor.getAttribute('href').includes('tentang-kami')) {
                        source = 'about_page';
                    } else {
                        if (anchor.closest('footer')) {
                            source = 'footer';
                        } else if (anchor.closest('#room-tour')) {
                            source = 'room_tour';
                        }
                    }

                    // Send tracking beacon
                    fetch('{{ route('analytics.track-whatsapp') }}', {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/json',
                            'X-CSRF-TOKEN': '{{ csrf_token() }}',
                            'Accept': 'application/json'
                        },
                        body: JSON.stringify({
                            source: source,
                            kamar_id: roomId
                        }),
                        keepalive: true
                    }).catch(err => console.error('Analytics tracking failed', err));
                }
            });
        });
    </script>
</body>
</html>
```
- Arti: Listener klik global di seluruh dokumen yang menangkap setiap klik pada tautan menuju `wa.me`, mengenali asal tombolnya (plus ID kamar jika diklik dari kartu kamar), lalu mengirim laporan POST secara diam-diam ke backend.
- Fungsi: Memakai teknik event delegation (`e.target.closest('a')`), memetakan `anchor.id`, class, atau kontainer induk menjadi label `source`, mengekstrak `data-id` dari `.kamar-card` bila ada, dan mengirim payload JSON ke `route('analytics.track-whatsapp')` (`LandingController@trackWhatsappClick`) dengan header `X-CSRF-TOKEN` dan opsi `keepalive: true`.
- Kegunaan: Mengumpulkan data konversi klik WhatsApp per sumber halaman dan per kamar agar admin bisa memantau efektivitas CTA di dashboard laporan.
- Manfaat & Dampak: Opsi `keepalive: true` memungkinkan request tracking tetap terkirim meski browser langsung berpindah halaman atau membuka tab WhatsApp. Mengubah `id` tombol WA di view anak tanpa menyesuaikan percabangan di sini akan membuat data tercatat sebagai `'unknown'`.

**Catatan Baris Kritis**
- Baris 6 & 715 (`csrf_token()`): Token CSRF yang dicetak ke meta dan inline script menjaga endpoint POST `analytics.track-whatsapp` tidak mudah ditembak lintas situs, tetapi token ini bisa kedaluwarsa (419) bila pengunjung membiarkan tab terbuka berjam-jam melebihi masa sesi.
- Baris 11-17 (Anti-Flicker dark mode): Membaca `localStorage.theme` langsung tanpa `try/catch`; pada browser dengan kebijakan blokir storage ketat, error di sini bisa menghentikan eksekusi blok `<script>` tersebut.
- Baris 270-273 & 480-487 (`.gsap-reveal` dan CDN GSAP): Elemen `.gsap-reveal` disembunyikan lewat CSS dan hanya dimunculkan kembali oleh GSAP. Karena tidak ada guard `typeof gsap !== 'undefined'`, kegagalan memuat CDN jsDelivr akan membuat elemen hero tidak terlihat sama sekali.
- Baris 343-348 (Banner reservasi penyewa): Memanggil accessor `latest_active_reservasi` (query DB di layer view) dan membandingkan status dengan `['pending', 'dp', 'lunas']`, padahal accessor di `App\Models\User` hanya mengambil status `['pending', 'dp']`.
- Baris 549 & 558 (Hover `.gallery-card`): Animasi GSAP menulis `boxShadow: "... #000000"` secara inline, yang berpotensi mengurangi kontras bayangan pada mode gelap jika tidak dikalahkan aturan `!important`.

---

## `resources/views/layouts/navigation-landing.blade.php` (164 baris)

**Konteks File**
Partial ini adalah bilah navigasi teratas untuk seluruh halaman publik yang di-include langsung oleh `resources/views/layouts/landing.blade.php` di baris 356. Ia juga terdaftar di `LayoutSettingComposer` pada `AppServiceProvider`, terhubung dengan komponen Alpine `themeToggle` dari `resources/js/app.js`, serta memanfaatkan komponen Blade `<x-dropdown>` dan `<x-dropdown-link>` untuk menu profil pengguna yang sudah login.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Kontainer sticky `<nav>`, logo brand dinamis, dan menu desktop utama
```blade
<!-- SECTION NAVBAR (Navigasi Kaku) -->
<nav x-data="{ mobileMenuOpen: false }" class="bg-white dark:bg-slate-900 border-b-4 border-black dark:border-white sticky top-0 z-50 text-black dark:text-white transition-colors duration-200">
    <div class="max-w-[1440px] mx-auto px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo -->
        <a href="{{ route('landing.index') }}" class="flex items-center gap-2 group">
            <div class="flex items-center gap-2 px-4 py-2 bg-yellow-400 text-black border-4 border-black font-black uppercase tracking-wider text-base sm:text-lg whitespace-nowrap neo-btn-shadow transition duration-200 hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[2px_2px_0px_0px_#000000]">
                <span>{{ \App\Models\Setting::get('logo_icon') }}</span>
                <span>{{ \App\Models\Setting::get('logo_text') }}</span>
            </div>
        </a>

        <!-- Nav Items -->
        <div class="hidden lg:flex items-center gap-3 lg:gap-5 font-black text-xs lg:text-sm uppercase tracking-wider whitespace-nowrap">
            <a href="{{ route('landing.fasilitas') }}" class="hover:text-yellow-600 dark:hover:text-yellow-400 hover:underline underline-offset-4 decoration-2 {{ request()->routeIs('landing.fasilitas') ? 'text-yellow-600 dark:text-yellow-400 underline decoration-4' : 'text-black dark:text-white' }}">Fasilitas</a>
            <a href="{{ route('landing.kamar') }}" class="hover:text-yellow-600 dark:hover:text-yellow-400 hover:underline underline-offset-4 decoration-2 {{ request()->routeIs('landing.kamar') ? 'text-yellow-600 dark:text-yellow-400 underline decoration-4' : 'text-black dark:text-white' }}">Tipe Kamar</a>
            <a href="{{ route('landing.caraBooking') }}" class="hover:text-yellow-600 dark:hover:text-yellow-400 hover:underline underline-offset-4 decoration-2 {{ request()->routeIs('landing.caraBooking') ? 'text-yellow-600 dark:text-yellow-400 underline decoration-4' : 'text-black dark:text-white' }}">Cara Booking</a>
        </div>
```
- Arti: Membuat header navigasi menempel di atas layar (`sticky top-0 z-50`) dengan state Alpine `mobileMenuOpen`, logo kuning brutalist di kiri yang mengambil ikon dan nama kost dari `Setting`, serta tiga tautan utama desktop (Fasilitas, Tipe Kamar, Cara Booking).
- Fungsi: Alpine menginisialisasi state boolean lokal `mobileMenuOpen` bernilai `false`. Di sisi Blade, `request()->routeIs(...)` menandai tautan yang cocok dengan rute aktif memakai garis bawah tebal (`decoration-4`) dan warna kuning.
- Kegunaan: Menjadi navigasi primer pengunjung publik di layar besar (`lg:flex`) sekaligus jangkar logo kembali ke halaman beranda.
- Manfaat & Dampak: Pemberian `z-50` membuat navbar selalu berada di atas kartu konten saat halaman di-scroll. Menghapus `x-data="{ mobileMenuOpen: false }"` dari tag `<nav>` akan membuat tombol hamburger dan drawer mobile di bawahnya kehilangan referensi state Alpine.

#### Baris 19-37: Tombol pengubah tema gelap/terang berbasis Alpine `themeToggle`
```blade
        <!-- Auth & Hamburger Container -->
        <div class="flex items-center gap-2 lg:gap-3">
            <!-- Theme Toggle Button -->
            <button 
                x-data="themeToggle" 
                @click="toggle()" 
                class="p-2.5 text-black dark:text-white border-2 border-black dark:border-white neo-shadow-sm hover:bg-yellow-400 dark:hover:bg-yellow-400 dark:hover:text-black focus:outline-none focus-visible:outline-3 focus-visible:outline-blue-600 dark:focus-visible:outline-blue-400 focus-visible:outline-offset-2 transition-all duration-150 cursor-pointer flex items-center justify-center w-11 h-11 min-h-[44px] min-w-[44px]"
                title="Ubah Tema"
            >
                <!-- Sun Icon (shows in dark mode) -->
                <svg x-show="theme === 'dark'" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" x-cloak>
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 9h-1m15.364-3.636l-.707.707M6.343 17.657l-.707.707m0-12.728l.707.707m12.728 12.728l.707.707M12 8a4 4 0 100 8 4 4 0 000-8z" />
                </svg>
                <!-- Moon Icon (shows in light mode) -->
                <svg x-show="theme === 'light'" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" x-cloak>
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
                </svg>
            </button>
```
- Arti: Tombol kotak berukuran minimal `44x44px` yang memanggil komponen Alpine `themeToggle` untuk berpindah antara mode gelap dan terang sambil menukar ikon matahari dan bulan.
- Fungsi: `x-data="themeToggle"` terhubung ke `createThemeToggleComponent()` di `resources/js/app.js`. Saat diklik (`@click="toggle()"`), nilai `theme` dibalik, disimpan ke `localStorage` via `setSafeStorage`, dan class `dark` pada `<html>` di-toggle. Atribut `x-cloak` menahan kedua SVG agar tidak sempat tampil bersamaan sebelum Alpine boot.
- Kegunaan: Memberi kebebasan bagi pengunjung landing page mengganti tampilan terang atau gelap kapan saja.
- Manfaat & Dampak: Ukuran minimal `44px x 44px` mengikuti target sentuh aksesibilitas layar sentuh, sedangkan `focus-visible:outline-3` membantu navigasi keyboard. Perlu diperhatikan bahwa `layouts/landing.blade.php` sendiri tidak mendeklarasikan `[x-cloak] { display: none !important; }` di inline `<style>`-nya (bergantung pada apakah `resources/css/app.css` punya aturan `[x-cloak]`).

#### Baris 38-99: Blok autentikasi desktop (dropdown profil, tombol dashboard/pembayaran, logout, atau masuk/daftar)
```blade
            <!-- Auth Buttons (Desktop) -->
            <div class="hidden sm:flex items-center gap-3">
                @auth
                    <!-- Desktop Dropdown Profile -->
                    <div class="hidden md:inline-block">
                        <x-dropdown align="right" width="48" contentClasses="py-1 bg-white dark:bg-slate-800 border-2 border-black dark:border-white">
                            <x-slot name="trigger">
                                <button class="inline-flex items-center text-xs font-black bg-white dark:bg-slate-900 text-black dark:text-white px-3.5 py-2 border-2 border-black dark:border-white neo-shadow-sm hover:bg-yellow-400 dark:hover:text-black focus:outline-none transition-all duration-150 cursor-pointer">
                                    <span>👋 {{ auth()->user()->nama }}</span>
                                    <svg class="fill-current h-4 w-4 ms-2" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
                                        <path fill-rule="evenodd" d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" clip-rule="evenodd" />
                                    </svg>
                                </button>
                            </x-slot>

                            <x-slot name="content">
                                <div class="block px-4 py-2 text-[10px] font-bold text-gray-400 dark:text-slate-500 uppercase tracking-wider">
                                    {{ __('Kelola Akun') }}
                                </div>
                                @if(auth()->user()->role === 'admin')
                                    <x-dropdown-link :href="route('admin.profile.edit')">
                                        {{ __('Pengaturan Akun') }}
                                    </x-dropdown-link>
                                    <x-dropdown-link :href="route('admin.settings.edit')">
                                        {{ __('Pengaturan Konten') }}
                                    </x-dropdown-link>
                                @else
                                    <x-dropdown-link :href="route('profile.edit')">
                                        {{ __('Halaman Profil Akun') }}
                                    </x-dropdown-link>
                                    <x-dropdown-link :href="route('penyewa.peraturan')">
                                        {{ __('Peraturan Kost') }}
                                    </x-dropdown-link>
                                    <x-dropdown-link :href="route('profile.edit')">
                                        {{ __('Pengaturan') }}
                                    </x-dropdown-link>
                                @endif
                            </x-slot>
                        </x-dropdown>
                    </div>
                    <a href="{{ route('dashboard') }}" class="px-3 lg:px-4 py-3 min-h-[44px] inline-flex items-center justify-center bg-yellow-400 hover:bg-yellow-300 text-black text-xs font-black border-2 border-black dark:border-white uppercase tracking-wider whitespace-nowrap neo-btn-shadow neo-btn-interactive">
                        @if(auth()->user()->hasBookingInProgress())
                            Pembayaran Reservasi
                        @else
                            Dashboard
                        @endif
                    </a>
                    <form method="POST" action="{{ route('logout') }}" class="inline">
                        @csrf
                        <button type="submit" class="px-4 py-3 min-h-[44px] inline-flex items-center justify-center bg-white hover:bg-gray-100 text-black dark:text-white text-xs font-black border-2 border-black dark:border-white uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                            Keluar
                        </button>
                    </form>
                @else
                    <a href="{{ route('reservasi.login') }}" class="px-4 py-3 min-h-[44px] inline-flex items-center justify-center bg-yellow-400 hover:bg-yellow-300 text-black text-xs font-black border-2 border-black dark:border-white uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                        Masuk
                    </a>
                    <a href="{{ route('reservasi.register') }}" class="px-4 py-3 min-h-[44px] inline-flex items-center justify-center bg-white hover:bg-gray-100 text-black dark:text-white text-xs font-black border-2 border-black dark:border-white uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                        Daftar
                    </a>
                @endauth
            </div>
```
- Arti: Menampilkan kontrol akun berbeda tergantung status login (`@auth` vs `@else`) untuk layar `sm` ke atas. Kalau sudah login, tampil dropdown nama pengguna, tombol kuning menuju dashboard (atau "Pembayaran Reservasi" bila masih ada booking berjalan), dan tombol Keluar. Kalau tamu, tampil tombol Masuk dan Daftar.
- Fungsi: Dropdown memisahkan isi menu berdasarkan `auth()->user()->role === 'admin'`. Tombol kuning memanggil `auth()->user()->hasBookingInProgress()` (yang mengecek apakah penyewa belum aktif dan masih punya reservasi `pending`/`dp`) untuk memilih labelnya, lalu tetap mengarahkan ke `route('dashboard')` agar `DashboardRedirectController` menyalurkan user ke rute tepat. Form keluar mengirim `POST` ke `route('logout')` dilengkapi token `@csrf`.
- Kegunaan: Memudahkan penyewa maupun admin yang sedang melihat halaman depan untuk langsung lompat ke portal mereka atau keluar dengan aman, sekaligus mendorong pengunjung baru untuk masuk atau mendaftar.
- Manfaat & Dampak: Pemakaian form `POST` + `@csrf` untuk logout mencegah serangan CSRF logout lewat tautan GET. Di cabang `@else` dropdown (baris 65-73), tautan "Halaman Profil Akun" dan "Pengaturan" sama-sama mengarah ke `route('profile.edit')`, sehingga ada duplikasi rute dengan label berbeda.

#### Baris 101-109: Tombol hamburger untuk layar di bawah `lg`
```blade
            <!-- Hamburger Button (Mobile) -->
            <button @click="mobileMenuOpen = !mobileMenuOpen" type="button" class="lg:hidden p-3 bg-yellow-400 text-black border-2 border-black dark:border-white font-black uppercase tracking-wider neo-shadow-sm transition hover:translate-x-[1px] hover:translate-y-[1px] hover:shadow-[1px_1px_0px_0px_#000000] focus:outline-none" aria-label="Toggle menu">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path x-show="!mobileMenuOpen" stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"></path>
                    <path x-show="mobileMenuOpen" stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" style="display: none;"></path>
                </svg>
            </button>
        </div>
    </div>
```
- Arti: Tombol kotak kuning khusus layar tablet/ponsel (`lg:hidden`) yang membalik nilai `mobileMenuOpen` dan menukar ikon garis tiga (burger) menjadi tanda silang (X).
- Fungsi: Saat diklik, ekspresi Alpine `mobileMenuOpen = !mobileMenuOpen` mengubah state pembuka drawer. Path tanda silang diberi `style="display: none;"` agar tidak tampil sebelum Alpine siap.
- Kegunaan: Membuka dan menutup menu navigasi publik pada perangkat berlayar di bawah 1024px.
- Manfaat & Dampak: Atribut `aria-label="Toggle menu"` dan `type="button"` mencegah tombol salah terbaca pembaca layar maupun tidak sengaja men-submit form bila suatu saat berada di dalam form.

#### Baris 111-164: Drawer navigasi mobile beserta tombol autentikasi
```blade
    <!-- Mobile Navigation Menu -->
    <div x-show="mobileMenuOpen" 
         x-transition:enter="transition ease-out duration-150"
         x-transition:enter-start="opacity-0 transform -translate-y-2"
         x-transition:enter-end="opacity-100 transform translate-y-0"
         x-transition:leave="transition ease-in duration-100"
         x-transition:leave-start="opacity-100 transform translate-y-0"
         x-transition:leave-end="opacity-0 transform -translate-y-2"
         style="display: none;"
         class="lg:hidden border-t-4 border-black dark:border-white bg-white dark:bg-slate-900 text-black dark:text-white">
        <div class="px-6 py-6 flex flex-col gap-4 font-black uppercase tracking-wider text-sm">
            <!-- Links -->
            <a href="{{ route('landing.fasilitas') }}" class="py-2.5 border-b-2 border-black dark:border-white hover:text-yellow-600 dark:hover:text-yellow-400 {{ request()->routeIs('landing.fasilitas') ? 'text-yellow-600 dark:text-yellow-400 underline decoration-2' : '' }}">Fasilitas</a>
            <a href="{{ route('landing.kamar') }}" class="py-2.5 border-b-2 border-black dark:border-white hover:text-yellow-600 dark:hover:text-yellow-400 {{ request()->routeIs('landing.kamar') ? 'text-yellow-600 dark:text-yellow-400 underline decoration-2' : '' }}">Tipe Kamar</a>
            <a href="{{ route('landing.caraBooking') }}" class="py-2.5 border-b-2 border-black dark:border-white hover:text-yellow-600 dark:hover:text-yellow-400 {{ request()->routeIs('landing.caraBooking') ? 'text-yellow-600 dark:text-yellow-400 underline decoration-2' : '' }}">Cara Booking</a>

            <!-- Mobile Auth Buttons -->
            <div class="flex flex-col gap-3 pt-3 lg:hidden">
                @auth
                    <div class="text-xs font-black bg-yellow-100 dark:bg-slate-800 text-black dark:text-white px-4 py-3 border-2 border-black dark:border-white neo-shadow-sm text-center">
                        👋 {{ auth()->user()->nama }}
                    </div>
                    @if(auth()->user()->role === 'penyewa')
                        <div class="flex flex-col gap-2 pl-4 border-l-2 border-black dark:border-white">
                            <a href="{{ route('profile.edit') }}" class="text-xs font-bold text-slate-700 dark:text-slate-300 hover:text-black dark:hover:text-white">Halaman Profil Akun</a>
                            <a href="{{ route('penyewa.peraturan') }}" class="text-xs font-bold text-slate-700 dark:text-slate-300 hover:text-black dark:hover:text-white">Peraturan Kost</a>
                            <a href="{{ route('profile.edit') }}" class="text-xs font-bold text-slate-700 dark:text-slate-300 hover:text-black dark:hover:text-white">Pengaturan</a>
                        </div>
                    @endif
                    <a href="{{ route('dashboard') }}" class="w-full text-center px-4 py-3 bg-yellow-400 hover:bg-yellow-300 text-black text-xs font-black border-2 border-black dark:border-white uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                        @if(auth()->user()->hasBookingInProgress())
                            Pembayaran Reservasi
                        @else
                            Dashboard
                        @endif
                    </a>
                    <form method="POST" action="{{ route('logout') }}" class="w-full">
                        @csrf
                        <button type="submit" class="w-full px-4 py-3 bg-white dark:bg-slate-800 hover:bg-gray-100 dark:hover:bg-slate-700 text-black dark:text-white text-xs font-black border-2 border-black dark:border-white uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                            Keluar
                        </button>
                    </form>
                @else
                    <a href="{{ route('reservasi.login') }}" class="w-full text-center px-4 py-3 bg-yellow-400 hover:bg-yellow-300 text-black text-xs font-black border-2 border-black dark:border-white uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                        Masuk
                    </a>
                    <a href="{{ route('reservasi.register') }}" class="w-full text-center px-4 py-3 bg-white dark:bg-slate-800 hover:bg-gray-100 dark:hover:bg-slate-700 text-black dark:text-white text-xs font-black border-2 border-black dark:border-white uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                        Daftar
                    </a>
                @endauth
            </div>
        </div>
    </div>
</nav>
```
- Arti: Panel menu turun khusus perangkat mobile/tablet yang tampil dengan transisi slide-fade saat `mobileMenuOpen` bernilai `true`. Isinya mengulang 3 tautan utama plus tombol autentikasi/profil lebar penuh (`w-full`).
- Fungsi: Directive Alpine `x-show` dan `x-transition:*` mengatur animasi buka-tutup selama 150 ms / 100 ms. Jika login sebagai `penyewa`, tampil 3 sub-tautan profil/peraturan di bawah kotak nama. Tombol Dashboard dan form POST `@csrf` untuk logout bekerja sama persis dengan versi desktop.
- Kegunaan: Memberi akses lengkap fitur navigasi dan akun di ponsel maupun tablet.
- Manfaat & Dampak: Atribut `style="display: none;"` menjaga menu tetap tertutup saat HTML pertama kali tiba. Bandingkan dengan versi desktop: di menu mobile tidak ada cabang khusus `role === 'admin'` untuk tautan `admin.profile.edit` dan `admin.settings.edit`, jadi admin di mobile harus masuk lewat tombol Dashboard dulu.

**Catatan Baris Kritis**
- Baris 79 & 141 (`hasBookingInProgress()`): Dipanggil dua kali pada satu halaman landing (sekali di blok desktop, sekali di blok mobile) sehingga menjalankan query `exists()` ke tabel `reservasi` dua kali per request saat penyewa belum aktif sedang login.
- Baris 85-90 & 147-152 (`route('logout')` + `@csrf`): Kedua form logout sudah benar memakai `POST` dan token CSRF; jangan pernah menggantinya menjadi tautan `<a>` GET.
- Baris 65-73 & 135-137 (Duplikasi link profil): Tautan "Halaman Profil Akun" dan "Pengaturan" keduanya menunjuk ke `route('profile.edit')` tanpa parameter pembeda tab.

---

## `resources/views/layouts/app.blade.php` (408 baris)

**Konteks File**
File ini adalah shell master untuk seluruh halaman terautentikasi di panel admin maupun portal penyewa, dirender melalui Blade Component `<x-app-layout>` yang kelasnya ada di `app/View/Components/AppLayout.php`. Kelas `AppLayout` menyuntikkan variabel boolean `$isBrutalistHeader` berdasarkan prop `brutalist`, pola rute (`reservasi.*`, `penyewa.*`, `admin.*`, `profile.*`), atau status penyewa non-aktif. Selain menyatukan partial `layouts.admin-sidebar`, `layouts.admin-topbar`, dan fallback `layouts.navigation`, layout ini juga menyediakan formatter angka Rupiah global, modal konfirmasi Neo-Brutalist berbasis event custom Alpine, helper toast anti-XSS, interceptor form `data-confirm`, serta `@stack('scripts')`.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Kerangka `<head>`, preload non-blocking Google Fonts, dan `@vite`
```blade
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="csrf-token" content="{{ csrf_token() }}">

        <title>{{ config('app.name', 'Laravel') }}</title>

        <!-- Fonts: Space Grotesk for Headings, Plus Jakarta Sans for Body -->
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
        <link rel="preload" href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@500;750;800&display=swap" as="style" onload="this.onload=null;this.rel='stylesheet'">
        <noscript>
            <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@500;750;800&display=swap" rel="stylesheet">
        </noscript>

        <!-- Scripts -->
        @vite(['resources/css/app.css', 'resources/js/app.js'])
```
- Arti: Pembuka dokumen HTML5 untuk halaman aplikasi internal dengan meta CSRF, judul dari `config('app.name')`, pemuatan font secara asinkron lewat trik `rel="preload"`, fallback `<noscript>`, serta bundle Vite.
- Fungsi: Trik `rel="preload" as="style" onload="this.onload=null;this.rel='stylesheet'"` membuat stylesheet Google Fonts tidak memblokir render awal (First Contentful Paint), dan begitu selesai diunduh langsung diubah menjadi stylesheet aktif. Bila browser mematikan JS, tag `<noscript>` tetap memuat font secara normal. `@vite` menyisipkan CSS/JS aplikasi.
- Kegunaan: Mempercepat tampilnya halaman dashboard admin dan penyewa yang padat tabel/form tanpa menunggu server font eksternal.
- Manfaat & Dampak: Menghapus `meta[name="csrf-token"]` akan memecahkan semua request Axios/fetch internal (seperti fetch chat reservasi, update status kamar, atau pembuatan Snap token Midtrans). Berbeda dengan `landing.blade.php`, judul `<title>` di sini selalu statis `config('app.name')` tanpa `@yield('title')`.

#### Baris 21-39: Script anti-flicker dark mode, font dasar, dan aturan `[x-cloak]`
```html
        <!-- Anti-Flicker theme detector -->
        <script>
            if (localStorage.theme === 'dark' || (!('theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
                document.documentElement.classList.add('dark');
            } else {
                document.documentElement.classList.remove('dark');
            }
        </script>

        <!-- Neo-Brutalism Global Custom Style -->
        <style>
            body {
                font-family: 'Plus Jakarta Sans', ui-sans-serif, system-ui, sans-serif;
            }
            h1, h2, h3, h4, h5, h6 {
                font-family: 'Space Grotesk', sans-serif;
            }
            [x-cloak] { display: none !important; }
```
- Arti: Deteksi tema gelap sinkron sebelum body dirender, penetapan font judul dan isi, serta aturan CSS `[x-cloak]` untuk menyembunyikan elemen Alpine sebelum inisialisasi selesai.
- Fungsi: Menambah atau mencopot class `dark` pada `<html>` sesuai `localStorage.theme` atau preferensi OS, lalu memberi `display: none !important` bagi semua elemen yang memakai atribut `x-cloak` (seperti modal konfirmasi, sidebar, dan ikon tema).
- Kegunaan: Menjaga konsistensi mode gelap antar perpindahan halaman di portal admin/penyewa dan mencegah modal atau dropdown sempat berkedip terlihat saat halaman baru dimuat.
- Manfaat & Dampak: Posisi script setelah `@vite` tetap aman karena script `@vite` memakai `type="module"` (otomatis deferred), jadi blok anti-flicker ini tetap tereksekusi sebelum `<body>` dicat browser.

#### Baris 40-111: Override kontras WCAG AA, OLED dark mode, border, dan bayangan putih
```css
            /* WCAG AA Contrast & OLED Dark Mode Boosters */
            .dark body {
                background-color: #030712 !important; /* OLED black */
                color: #f9fafb !important;
            }
            .dark .bg-slate-900 { background-color: #030712 !important; }
            .dark .bg-slate-50 { background-color: #0b0f19 !important; }
            .dark .bg-white { background-color: #111827 !important; /* bg-gray-900 */ }
            /* ... pemetaan .text-slate-500 s/d .text-gray-800 (baris 54-65) ... */

            /* Global Brutalist Dark Mode Accessibility Contrast Boosters */
            .dark .border-black { border-color: #ffffff !important; }
            /* ... border-b-4, border-t-4, border-r-4, border-l-4, border-2 (baris 71-85) ... */
            .dark .neo-card-shadow, .dark .shadow-\[4px_4px_0px_0px_rgba\(0\,0\,0\,1\)\] {
                box-shadow: 4px 4px 0px 0px #ffffff !important;
            }
            /* ... .neo-btn-shadow, breakpoint 640px & 768px, .neo-shadow-sm (baris 89-109) ... */
        </style>
    </head>
```
- Arti: Sekumpulan aturan CSS dark mode global untuk seluruh area aplikasi internal agar latar gelap mendekati hitam OLED (`#030712`), permukaan kartu jadi abu gelap (`#111827`), teks abu-abu jadi terang, serta garis tepi dan bayangan brutalist berubah putih.
- Fungsi: Menimpa warna Tailwind terang dengan `!important` saat class `.dark` aktif di root `<html>`.
- Kegunaan: Memberi tampilan mode gelap yang konsisten pada semua tabel CRUD admin, form, dan halaman tagihan penyewa.
- Manfaat & Dampak: Berbeda dengan `landing.blade.php`, di sini tidak ada aturan proteksi khusus `.dark .bg-yellow-400 .text-black { color: #000000 !important; }`, karena mayoritas tombol kuning di panel admin sudah memasang warna teks secara langsung tanpa tertimpa `.dark .bg-white .text-black`.

#### Baris 112-167: Pembuka `<body>` dengan Alpine `sidebarOpen` serta cabang shell Sidebar/Topbar vs Navigation legacy
```blade
    <body class="font-sans antialiased" x-data="{ sidebarOpen: false }" x-effect="sidebarOpen; if(window.toggleScrollLock) setTimeout(() => window.toggleScrollLock(), 50)">
        <style>
            [x-cloak] { display: none !important; }
        </style>
        @if(auth()->check() && (auth()->user()->role === 'admin' || auth()->user()->role === 'penyewa'))
            <div class="min-h-screen bg-slate-50 dark:bg-slate-900 flex flex-col lg:flex-row overflow-x-hidden">
                <!-- Sidebar -->
                @include('layouts.admin-sidebar')

                <!-- Main Content Area -->
                <div class="flex-1 flex flex-col min-h-screen lg:pl-64">
                    <!-- Topbar -->
                    @include('layouts.admin-topbar')

                    <!-- Page Heading -->
                    @isset($header)
                        @if($isBrutalistHeader)
                            <header class="bg-yellow-400 border-b-4 border-black py-8 relative z-10 text-black">
                                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                                    {{ $header }}
                                </div>
                            </header>
                        @else
                            <header class="bg-white dark:bg-slate-800 border-b border-slate-200 dark:border-slate-700 py-6 px-4 sm:px-6 lg:px-8 shadow-sm">
                                <div class="max-w-7xl mx-auto">
                                    {{ $header }}
                                </div>
                            </header>
                        @endif
                    @endisset

                    <!-- Page Content -->
                    <main class="flex-1 bg-slate-50 dark:bg-slate-900">
                        {{ $slot }}
                    </main>
                </div>
            </div>
        @else
            <div class="min-h-screen bg-gray-100">
                @include('layouts.navigation')

                <!-- Page Heading -->
                @isset($header)
                    <header class="bg-yellow-400 border-b-4 border-black py-8 relative z-10">
                        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                            {{ $header }}
                        </div>
                    </header>
                @endisset

                <!-- Page Content -->
                <main>
                    {{ $slot }}
                </main>
            </div>
        @endif
```
- Arti: Inisialisasi state Alpine `sidebarOpen` di level `<body>` agar bisa dibaca bersama oleh sidebar dan topbar, diikuti percabangan layout: pengguna terautentikasi dengan role `admin` atau `penyewa` memakai shell sidebar kiri (`lg:pl-64`) + topbar, sedangkan selain itu jatuh ke navbar horizontal lama `layouts.navigation`.
- Fungsi: `x-effect` pada `<body>` bereaksi setiap kali `sidebarOpen` berubah dan menjadwalkan pemanggilan `window.toggleScrollLock()` setelah 50 ms. Jika view pemanggil mengirim `<x-slot name="header">`, `@isset($header)` merender blok header bergaya kuning brutalist apabila `$isBrutalistHeader` (dari `AppLayout::shouldUseBrutalistHeader()`) bernilai `true`, atau header standar putih/gelap jika `false`. Konten utama dicetak lewat `{{ $slot }}`.
- Kegunaan: Menjadi wadah utama hampir seluruh halaman operasional di `resources/views/admin/`, `resources/views/penyewa/`, dan `resources/views/profile/`.
- Manfaat & Dampak: Menaruh `x-data="{ sidebarOpen: false }"` di `<body>` menyatukan komunikasi tombol hamburger (di `admin-topbar`) dan drawer (di `admin-sidebar`) tanpa butuh Alpine store terpisah. Perhatikan ada duplikasi `<style>[x-cloak]...</style>` di baris 113-115 (sudah ada di baris 38), dan cabang `@else` berisiko crash bila suatu saat dirender untuk tamu karena `layouts.navigation` langsung mengakses `auth()->user()->role` tanpa null-check.

#### Baris 169-225: Script global formatter input mata uang Rupiah (`.rupiah-input`)
```html
        <!-- Rupiah Input Formatter Script -->
        <script>
            document.addEventListener('DOMContentLoaded', function () {
                const rupiahInputs = document.querySelectorAll('.rupiah-input');

                function formatRupiah(value) {
                    if (!value && value !== 0) return '';
                    let clean = value.toString().replace(/[^0-9]/g, '');
                    if (!clean) return '';
                    return clean.replace(/\B(?=(\d{3})+(?!\d))/g, ".");
                }

                rupiahInputs.forEach(function (displayInput) {
                    const targetId = displayInput.getAttribute('data-target');
                    const targetInput = document.getElementById(targetId);

                    // Initialize value on load
                    if (displayInput.value) {
                        displayInput.value = formatRupiah(displayInput.value);
                    }

                    displayInput.addEventListener('input', function () {
                        let cursorPosition = this.selectionStart;
                        let originalValue = this.value;
                        let clean = originalValue.replace(/[^0-9]/g, '');

                        // Sync raw value to hidden input
                        if (targetInput) {
                            targetInput.value = clean;
                        }

                        let formatted = formatRupiah(clean);
                        this.value = formatted;

                        // Calculate new cursor position
                        let textBeforeCursor = originalValue.substring(0, cursorPosition);
                        let digitsBeforeCursor = textBeforeCursor.replace(/[^0-9]/g, '').length;

                        let newCursorPosition = 0;
                        let digitCount = 0;
                        for (let i = 0; i < formatted.length; i++) {
                            if (formatted[i] !== '.') {
                                digitCount++;
                            }
                            if (digitCount === digitsBeforeCursor) {
                                newCursorPosition = i + 1;
                                break;
                            }
                        }
                        if (digitsBeforeCursor === 0) {
                            newCursorPosition = 0;
                        }
                        this.setSelectionRange(newCursorPosition, newCursorPosition);
                    });
                });
            });
        </script>
```
- Arti: Script otomatis untuk setiap `<input class="rupiah-input" data-target="id_hidden">` agar angka yang diketik user langsung diformat dengan pemisah titik ribuan (misal `1.500.000`), sementara angka mentah tanpa titik (`1500000`) disalin ke input tersembunyi target untuk dikirim ke server.
- Fungsi: `formatRupiah` membuang semua karakter non-digit lalu menyisipkan titik setiap 3 digit dari belakang memakai regex lookahead `\B(?=(\d{3})+(?!\d))`. Pada tiap event `input`, script menghitung berapa digit yang berada di sebelah kiri kursor sebelum diformat (`digitsBeforeCursor`), lalu memetakan ulang lokasi kursor ke string hasil format memakai `setSelectionRange` supaya kursor tidak meloncat ke ujung kanan saat mengedit angka di tengah.
- Kegunaan: Dipakai pada form nominal uang di panel admin seperti tambah/edit harga kamar, input pengeluaran kost, dan form pembayaran tunai.
- Manfaat & Dampak: Pemisahan display input dan hidden input membuat validasi `numeric`/`integer` di Laravel tetap bersih tanpa perlu men-strip titik di controller. Satu batasan penting: script hanya mengikat elemen `.rupiah-input` yang sudah ada saat `DOMContentLoaded`; input yang ditambahkan belakangan secara dinamis lewat JS tidak otomatis terformat.

#### Baris 226-281: Modal konfirmasi Neo-Brutalist global berbasis Alpine
```blade
        <!-- Global Neo-Brutalist Custom Confirm Modal -->
        <div x-data="{ 
                 open: false, 
                 title: '', 
                 message: '', 
                 confirmLabel: 'Ya, Lanjutkan',
                 cancelLabel: 'Batal',
                 isDanger: false,
                 confirmCallback: null,
                 show(detail) {
                     this.title = detail.title || 'Konfirmasi Tindakan';
                     this.message = detail.message || 'Apakah Anda yakin?';
                     this.confirmCallback = detail.callback;
                     this.confirmLabel = detail.options?.confirmLabel || 'Ya, Lanjutkan';
                     this.cancelLabel = detail.options?.cancelLabel || 'Batal';
                     this.isDanger = detail.options?.isDanger !== false; // default to true
                     this.open = true;
                 },
                 triggerConfirm() {
                     if (this.confirmCallback) this.confirmCallback();
                     this.open = false;
                 }
             }"
             x-effect="open; if(window.toggleScrollLock) setTimeout(() => window.toggleScrollLock(), 50)"
             @brutalist-confirm.window="show($event.detail)"
             x-show="open"
             x-cloak
             class="fixed inset-0 z-[9999] flex items-center justify-center p-4 bg-black/60 backdrop-blur-sm"
             style="display: none;">
            <div class="w-full max-w-md bg-white dark:bg-slate-900 border-4 border-black dark:border-white shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] dark:shadow-[8px_8px_0px_0px_rgba(255,255,255,1)] p-6 rounded-none relative"
                 @click.away="open = false">
                <!-- Modal Title -->
                <h3 class="text-base font-black text-black dark:text-white uppercase tracking-wider mb-2 border-b-4 border-black dark:border-white pb-2 flex items-center gap-2">
                    <template x-if="isDanger">
                        <span class="text-red-500 text-lg">⚠️</span>
                    </template>
                    <span x-text="title">Konfirmasi</span>
                </h3>
                <!-- Modal Message -->
                <p class="text-xs font-bold text-slate-700 dark:text-slate-300 leading-relaxed mb-6" x-text="message">
                    Apakah Anda yakin ingin melakukan tindakan ini?
                </p>
                <!-- Modal Actions -->
                <div class="flex justify-end gap-3 border-t-2 border-black dark:border-white pt-4">
                    <button type="button" @click="open = false" class="..."><span x-text="cancelLabel">Batal</span></button>
                    <button type="button" @click="triggerConfirm" 
                            :class="isDanger ? 'bg-red-500 hover:bg-red-600 text-white' : 'bg-yellow-400 hover:bg-yellow-500 text-black'"
                            class="...">
                        <span x-text="confirmLabel">Ya, Lanjutkan</span>
                    </button>
                </div>
            </div>
        </div>
```
- Arti: Dialog konfirmasi kustom bergaya Neo-Brutalist sebagai pengganti `window.confirm()` bawaan browser yang bisa dipanggil dari halaman mana pun lewat event global `brutalist-confirm`.
- Fungsi: Mendengarkan custom event pada `window` (`@brutalist-confirm.window="show($event.detail)"`). Method `show(detail)` mengisi judul, pesan, label tombol, status bahaya (`isDanger`, defaultnya `true` kecuali secara eksplisit diberi `false`), dan menyimpan fungsi `confirmCallback`. Saat tombol konfirmasi ditekan, `triggerConfirm()` mengeksekusi callback tersebut lalu menutup modal. Klik di luar kotak (`@click.away`) membatalkan modal. `x-text` dipakai untuk mencetak judul dan pesan sehingga aman dari injeksi HTML.
- Kegunaan: Dipakai pada aksi sensitif seperti hapus kamar, hapus pengeluaran, batal reservasi, konfirmasi pembayaran tunai, atau hapus akun.
- Manfaat & Dampak: Tampilan konfirmasi seragam di seluruh sistem dan tetap sesuai tema gelap/terang. Karena `x-effect` memicu `window.toggleScrollLock()`, scroll halaman mobile terkunci sementara selama dialog ini tampil.

#### Baris 283-317: Wadah toast global, `window.toggleScrollLock`, dan `window.brutalistConfirm`
```html
        <!-- Global Neo-Brutalist Custom Toast Notification Container -->
        <div id="global-toast-container" class="fixed top-5 right-5 z-[9999] pointer-events-none flex flex-col gap-3"></div>

        <script>
            // Global scroll lock helper to prevent mobile layout scrolling when overlay is active
            window.toggleScrollLock = function() {
                if (window.innerWidth >= 1024) {
                    document.body.classList.remove('overflow-hidden');
                    return;
                }
                const mobileSidebar = document.querySelector('.brutalist-sidebar');
                const isSidebarVisible = mobileSidebar && !mobileSidebar.classList.contains('-translate-x-full');
                
                const chatWindow = document.getElementById('guest-chat-window');
                const isChatVisible = chatWindow && !chatWindow.classList.contains('pointer-events-none');
                
                const activeModal = document.querySelector('[x-show="open"]:not([style*="display: none"]), [x-show="modalOpen"]:not([style*="display: none"])');
                
                if (isSidebarVisible || isChatVisible || activeModal) {
                    document.body.classList.add('overflow-hidden');
                } else {
                    document.body.classList.remove('overflow-hidden');
                }
            };
            
            // Listen for window resize to unlock body if screen size changes
            window.addEventListener('resize', window.toggleScrollLock);

            // Helper JS Global
            window.brutalistConfirm = function(title, message, callback, options = {}) {
                window.dispatchEvent(new CustomEvent('brutalist-confirm', {
                    detail: { title, message, callback, options }
                }));
            };
```
- Arti: Menyiapkan titik pasang notifikasi mengambang di pojok kanan atas (`#global-toast-container`), fungsi pengunci scroll `body` khusus layar mobile (`< 1024px`) saat overlay terbuka, dan fungsi pemicu modal konfirmasi `window.brutalistConfirm`.
- Fungsi: `toggleScrollLock` langsung membuka kunci scroll pada desktop (`>= 1024px`); pada mobile, ia memeriksa apakah sidebar mobile, jendela chat, atau modal Alpine (`open`/`modalOpen`) sedang tampil, lalu memasang/melepas `overflow-hidden` pada `document.body`. Listener `resize` memastikan body tidak terjebak terkunci jika layar diputar ke orientasi desktop. `brutalistConfirm` membungkus pengiriman `CustomEvent('brutalist-confirm')` agar mudah dipanggil dari script halaman anak.
- Kegunaan: Mencegah efek scroll ganda (background ikut tergeser saat modal terbuka di HP) dan menyediakan API singkat bagi seluruh halaman admin/penyewa untuk menampilkan dialog konfirmasi.
- Manfaat & Dampak: Di baris 293 terdapat bug sinkronisasi selector: script mencari `.brutalist-sidebar`, padahal file `resources/views/layouts/admin-sidebar.blade.php` tidak memasang class `brutalist-sidebar` di elemen sidebar-nya, sehingga `isSidebarVisible` selalu `null`/falsy. Akibatnya scroll lock hanya berfungsi untuk modal, belum untuk sidebar mobile.

#### Baris 318-380: Helper global `window.showToast` dengan konstruksi DOM aman dari XSS
```javascript
            // Global Toast helper (Safe DOM Construction - XSS Protected)
            window.showToast = function(message, type = 'success') {
                const container = document.getElementById('global-toast-container');
                if (!container) return;
                
                const toastId = 'toast-' + Date.now();
                const icon = type === 'success' ? '✅' : '❌';
                const title = type === 'success' ? 'Sukses' : 'Gagal';
                
                const toastEl = document.createElement('div');
                toastEl.id = toastId;
                toastEl.className = 'flex items-center gap-3 p-4 border-4 border-black dark:border-white bg-white dark:bg-slate-900 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] max-w-sm pointer-events-auto transition-all duration-300 transform translate-y-[-20px] opacity-0 rounded-none';
                
                const iconDiv = document.createElement('div');
                iconDiv.className = 'flex-shrink-0 text-xl';
                iconDiv.textContent = icon;
                
                const bodyDiv = document.createElement('div');
                bodyDiv.className = 'flex-1 text-black dark:text-white';
                
                const titleP = document.createElement('p');
                titleP.className = 'text-xs font-black tracking-wide uppercase opacity-75';
                titleP.textContent = title;
                
                const msgP = document.createElement('p');
                msgP.className = 'text-xs font-bold';
                msgP.textContent = message;
                
                bodyDiv.appendChild(titleP);
                bodyDiv.appendChild(msgP);
                
                const closeBtn = document.createElement('button');
                closeBtn.type = 'button';
                closeBtn.className = 'flex-shrink-0 text-black dark:text-white hover:opacity-75 focus:outline-none ml-2 cursor-pointer';
                closeBtn.innerHTML = '<svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12" /></svg>';
                closeBtn.addEventListener('click', function() {
                    toastEl.remove();
                });
                
                toastEl.appendChild(iconDiv);
                toastEl.appendChild(bodyDiv);
                toastEl.appendChild(closeBtn);
                
                container.appendChild(toastEl);
                
                setTimeout(() => {
                    toastEl.classList.remove('translate-y-[-20px]', 'opacity-0');
                    toastEl.classList.add('translate-y-0', 'opacity-100');
                }, 50);
                
                setTimeout(() => {
                    if (toastEl && toastEl.parentNode) {
                        toastEl.classList.remove('translate-y-0', 'opacity-100');
                        toastEl.classList.add('translate-y-[-20px]', 'opacity-0');
                        setTimeout(() => {
                            if (toastEl && toastEl.parentNode) {
                                toastEl.remove();
                            }
                        }, 300);
                    }
                }, 4000);
            };
```
- Arti: Fungsi pembuat notifikasi toast sementara (`success` atau `error`) yang muncul meluncur dari atas kanan selama 4 detik lalu menghilang otomatis atau bisa ditutup manual lewat tombol X.
- Fungsi: Membuat setiap node HTML secara terprogram via `document.createElement` dan memasukkan `title` serta `message` lewat `textContent` (bukan `innerHTML`). Setelah 50 ms class animasi masuk dilepas agar transisi 300 ms jalan; setelah 4000 ms class animasi keluar dipasang dan 300 ms kemudian node dihapus dari DOM.
- Kegunaan: Memberi umpan balik cepat tanpa reload halaman untuk aksi AJAX (misalnya salin nomor rekening, kirim chat, simpan pengaturan, atau error validasi jaringan).
- Manfaat & Dampak: Menggunakan `textContent` pada `msgP` menutup celah DOM-based XSS seandainya `message` berasal dari respons server yang memuat input user. `innerHTML` di baris 352 hanya dipakai untuk markup SVG statis tombol tutup.

#### Baris 381-408: Interceptor `submit` untuk atribut `data-confirm`, `@stack('scripts')`, dan penutup file
```blade
            // Form Submit Interceptor
            document.addEventListener('submit', function(e) {
                const form = e.target;
                if (form.hasAttribute('data-confirm')) {
                    if (form.dataset.confirmed === 'true') {
                        return; // proceed with submission
                    }
                    e.preventDefault();
                    const message = form.getAttribute('data-confirm');
                    const title = form.getAttribute('data-title') || 'Konfirmasi Tindakan';
                    const confirmLabel = form.getAttribute('data-confirm-label') || 'Ya, Lanjutkan';
                    const isDanger = form.getAttribute('data-confirm-danger') !== 'false';
                    
                    window.brutalistConfirm(title, message, () => {
                        form.dataset.confirmed = 'true';
                        form.submit();
                    }, {
                        confirmLabel: confirmLabel,
                        isDanger: isDanger
                    });
                }
            });
        </script>
        @stack('scripts')
    </body>
</html>

{{-- Architectural Landmark: Master application blade shell with Neo-brutalist styling --}}
```
- Arti: Penyadap global untuk semua form HTML yang memasang atribut `data-confirm="..."` agar otomatis memunculkan modal konfirmasi brutalist sebelum terkirim, lalu membuka slot `@stack('scripts')` bagi halaman anak untuk menyisipkan script spesifik (seperti Midtrans Snap, Chart.js, atau FullCalendar).
- Fungsi: Ketika event `submit` naik ke `document`, handler memeriksa `form.hasAttribute('data-confirm')`. Jika belum dikonfirmasi (`dataset.confirmed !== 'true'`), pengiriman dihentikan via `e.preventDefault()`, atribut opsional `data-title`, `data-confirm-label`, dan `data-confirm-danger` dibaca, lalu `window.brutalistConfirm(...)` dipanggil. Begitu user klik konfirmasi, callback menandai `form.dataset.confirmed = 'true'` dan memanggil `form.submit()`.
- Kegunaan: Memungkinkan developer cukup menambahkan `data-confirm="Yakin hapus kamar ini?"` pada `<form>` di view Blade mana pun tanpa menulis JS konfirmasi berulang-ulang.
- Manfaat & Dampak: Memanggil `form.submit()` secara native langsung mengirim form ke server tanpa menembakkan event `submit` lagi (sekaligus melewati validasi HTML5 bawaan kalau belum jalan, dan melewati listener `submit` lain yang terdaftar sesudah interceptor ini). Jika `@stack('scripts')` dihapus, seluruh `@push('scripts')` di halaman admin dan penyewa (termasuk tombol bayar Midtrans dan grafik dashboard) tidak akan ikut ter-render.

**Catatan Baris Kritis**
- Baris 6 (`meta[name="csrf-token"]`): Jadi sumber token CSRF bagi seluruh komunikasi AJAX/Axios di area admin dan penyewa; menghapusnya memicu error 419 pada endpoint POST/PATCH/DELETE via JS.
- Baris 112 & 293-294 (`toggleScrollLock` & `.brutalist-sidebar`): `toggleScrollLock()` mencari class `.brutalist-sidebar`, namun `layouts/admin-sidebar.blade.php` tidak memasang class tersebut sehingga scroll lock tidak aktif saat drawer sidebar mobile terbuka.
- Baris 149-151 (Cabang `@else` ke `layouts.navigation`): Jika `<x-app-layout>` pernah dirender tanpa user terautentikasi, cabang ini memuat `layouts.navigation` yang memanggil `auth()->user()->role` tanpa null-check dan akan menimbulkan fatal error.
- Baris 319-379 (`window.showToast`): Sengaja memakai `textContent` untuk konten dinamis guna mencegah XSS; jangan mengubah `msgP.textContent` menjadi `innerHTML`.
- Baris 382-402 (`form.submit()` pada interceptor `data-confirm`): Bila sebuah form memakai tombol submit dengan atribut `name`/`value` khusus atau validasi JS kustom via event `submit`, `form.submit()` tidak menyertakan tombol pemicu dan tidak memicu listener `submit` lanjutan.

---

## `resources/views/layouts/navigation.blade.php` (208 baris)

**Konteks File**
File ini adalah komponen top-bar navigasi warisan Laravel Breeze yang telah disesuaikan dengan gaya Neo-Brutalist dan rute-rute Asri Boarding House. Ia di-include oleh cabang `@else` pada `resources/views/layouts/app.blade.php` baris 151 (yaitu saat pengguna tidak memenuhi kondisi `auth()->check() && (role === 'admin' || role === 'penyewa')`), serta terdaftar di `LayoutSettingComposer`. Di dalamnya terdapat dua versi menu (desktop horizontal dan dropdown responsif mobile) yang memanfaatkan komponen `<x-nav-link>`, `<x-responsive-nav-link>`, `<x-dropdown>`, dan `<x-dropdown-link>`.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Kontainer navigasi Alpine dan logo brand dinamis
```blade
<nav x-data="{ open: false }" class="bg-white border-b-4 border-black relative z-40">
    <!-- Primary Navigation Menu -->
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-16">
            <div class="flex">
                <!-- Logo -->
                <div class="shrink-0 flex items-center">
                    <a href="{{ route('dashboard') }}" class="flex items-center gap-2 group">
                        <div class="px-4 py-1.5 bg-yellow-400 text-black border-2 border-black font-black uppercase tracking-wider text-sm shadow-[2px_2px_0px_0px_#000000] transition duration-200 hover:translate-x-[1px] hover:translate-y-[1px] hover:shadow-[1px_1px_0px_0px_#000000]">
                            {{ \App\Models\Setting::get('logo_icon', '🏠') }} {{ \App\Models\Setting::get('logo_text', 'ASRI') }}
                        </div>
                    </a>
                </div>
```
- Arti: Membuka bilah navigasi berlatar putih dengan border bawah hitam tebal, menginisialisasi state Alpine `open` untuk drawer mobile, dan menampilkan kotak logo kuning yang mengarah ke `route('dashboard')`.
- Fungsi: `Setting::get('logo_icon', '🏠')` dan `Setting::get('logo_text', 'ASRI')` membaca identitas brand dari database dengan nilai fallback jika record pengaturan belum ada.
- Kegunaan: Memberi tautan cepat kembali ke dashboard pada layout fallback non-sidebar.
- Manfaat & Dampak: Berbeda dengan `navigation-landing.blade.php` dan `admin-topbar.blade.php`, komponen ini tidak memiliki kelas `dark:` maupun tombol pengubah tema, karena memang bukan layout primer yang dipakai admin atau penyewa saat ini.

#### Baris 15-67: Tautan navigasi desktop berdasarkan peran (`penyewa` dan `admin`)
```blade
                <!-- Navigation Links -->
                <div class="hidden space-x-8 sm:-my-px sm:ms-10 sm:flex">
                    <x-nav-link :href="route('dashboard')" :active="request()->routeIs('admin.dashboard') || request()->routeIs('penyewa.dashboard') || request()->routeIs('penyewa.reservasi.show') || request()->routeIs('penyewa.reservasi.pembayaran')">
                        @if(auth()->check() && auth()->user()->hasBookingInProgress())
                            {{ __('Pembayaran Reservasi') }}
                        @else
                            {{ __('Dashboard') }}
                        @endif
                    </x-nav-link>

                    @if(auth()->user()->role === 'penyewa')
                        <x-nav-link :href="route('penyewa.reservasi.index')" :active="request()->routeIs('penyewa.reservasi.index')">
                            {{ __('Riwayat Pemesanan') }}
                        </x-nav-link>
                        <x-nav-link :href="route('penyewa.pembayaran')" :active="request()->routeIs('penyewa.pembayaran')">
                            {{ __('Riwayat Pembayaran') }}
                        </x-nav-link>
                        <x-nav-link :href="route('penyewa.chat.history')" :active="request()->routeIs('penyewa.chat.history') || request()->routeIs('penyewa.reservasi.chat')">
                            {{ __('Riwayat Chat') }}
                        </x-nav-link>
                        <x-nav-link :href="route('penyewa.peraturan')" :active="request()->routeIs('penyewa.peraturan')">
                            {{ __('Peraturan & Tata Tertib') }}
                        </x-nav-link>
                    @endif

                    @if(auth()->user()->role === 'admin')
                        <x-nav-link :href="route('admin.kamar.index')" :active="request()->routeIs('admin.kamar.*')">
                            {{ __('Kamar') }}
                        </x-nav-link>
                        <!-- tautan admin.penyewa.index, admin.reservasi.index, admin.tagihan.index,
                             admin.laporan.index, admin.reviews.index, admin.settings.edit, admin.profile.edit (baris 44-64) -->
                    @endif
                </div>
            </div>
```
- Arti: Menampilkan baris tautan menu horizontal pada layar `sm` ke atas: satu tautan Dashboard adaptif, diikuti 4 menu khusus penyewa atau 8 menu khusus admin.
- Fungsi: Komponen `<x-nav-link>` menerima prop `:href` dan boolean `:active` dari `request()->routeIs(...)`. Label tautan pertama berubah menjadi "Pembayaran Reservasi" bila `auth()->user()->hasBookingInProgress()` bernilai `true`. Menu admin di sini mencakup Kamar, Penyewa, Reservasi, Tagihan, Laporan, Review Pelanggan, Pengaturan Konten, dan Pengaturan Akun.
- Kegunaan: Menyediakan navigasi lengkap versi horizontal untuk fallback layout.
- Manfaat & Dampak: Daftar menu admin di file ini tertinggal dibandingkan `admin-sidebar.blade.php` (tidak memuat Kalender Kontrol, Fasilitas, Pengeluaran, Keluhan, Chat Guest, FAQ, Notifikasi, Peraturan, dan Galeri). Selain itu, baris 25 dan 40 langsung memanggil `auth()->user()->role` tanpa `auth()->check()`, sehingga akan crash bila di-render dalam kondisi guest.

#### Baris 69-119: Dropdown pengaturan akun desktop, form logout, dan tombol hamburger mobile
```blade
            <!-- Settings Dropdown -->
            <div class="hidden sm:flex sm:items-center sm:ms-6">
                <x-dropdown align="right" width="48">
                    <x-slot name="trigger">
                        <button class="inline-flex items-center px-4 py-2 border-2 border-black text-xs font-black uppercase tracking-wider text-black bg-white shadow-[2px_2px_0px_0px_#000000] hover:translate-x-[1px] hover:translate-y-[1px] hover:shadow-[1px_1px_0px_0px_#000000] focus:outline-none transition-all duration-150 cursor-pointer">
                            <div>{{ Auth::user()->name }}</div>

                            <div class="ms-2">
                                <svg class="fill-current h-4 w-4" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
                                    <path fill-rule="evenodd" d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" clip-rule="evenodd" />
                                </svg>
                            </div>
                        </button>
                    </x-slot>

                    <x-slot name="content">
                        @if(auth()->user()->role === 'admin')
                            <x-dropdown-link :href="route('admin.profile.edit')">
                                {{ __('Pengaturan Akun') }}
                            </x-dropdown-link>
                        @else
                            <x-dropdown-link :href="route('profile.edit')">
                                {{ __('Profile') }}
                            </x-dropdown-link>
                        @endif

                        <!-- Authentication -->
                        <form method="POST" action="{{ route('logout') }}">
                            @csrf

                            <x-dropdown-link :href="route('logout')"
                                    onclick="event.preventDefault();
                                                this.closest('form').submit();">
                                {{ __('Log Out') }}
                            </x-dropdown-link>
                        </form>
                    </x-slot>
                </x-dropdown>
            </div>

            <!-- Hamburger -->
            <div class="-me-2 flex items-center sm:hidden">
                <button @click="open = ! open" class="inline-flex items-center justify-center p-2 rounded-md text-gray-400 hover:text-gray-500 hover:bg-gray-100 focus:outline-none focus:bg-gray-100 focus:text-gray-500 transition duration-150 ease-in-out">
                    <svg class="h-6 w-6" stroke="currentColor" fill="none" viewBox="0 0 24 24">
                        <path :class="{'hidden': open, 'inline-flex': ! open }" class="inline-flex" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
                        <path :class="{'hidden': ! open, 'inline-flex': open }" class="hidden" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                    </svg>
                </button>
            </div>
        </div>
    </div>
```
- Arti: Menampilkan tombol dropdown nama pengguna di sisi kanan (berisi link profil dan tombol Log Out via POST) untuk layar `sm` ke atas, serta tombol hamburger khusus layar mobile (`sm:hidden`).
- Fungsi: `Auth::user()->name` bekerja melalui accessor `User::getNameAttribute()` yang memetakan kolom database `nama` ke properti `name`. Tautan Log Out mencegat klik bawaan `<a>` dengan `event.preventDefault()` lalu men-submit `<form method="POST">` terdekat yang sudah berisi `@csrf`. Pada tombol hamburger, `:class` Alpine menukar visibilitas dua `<path>` SVG.
- Kegunaan: Memberi akses profil dan keluar akun secara aman pada layout horizontal.
- Manfaat & Dampak: Mekanisme `onclick` submit form membuat tampilan link logout seragam dengan link dropdown lain sambil tetap mempertahankan metode POST yang aman dari CSRF.

#### Baris 121-208: Menu navigasi responsif mobile, info pengguna, dan logout mobile
```blade
    <!-- Responsive Navigation Menu -->
    <div :class="{'block': open, 'hidden': ! open}" class="hidden sm:hidden">
        <div class="pt-2 pb-3 space-y-1">
            <x-responsive-nav-link :href="route('dashboard')" :active="request()->routeIs('admin.dashboard') || request()->routeIs('penyewa.dashboard') || request()->routeIs('penyewa.reservasi.show') || request()->routeIs('penyewa.reservasi.pembayaran')">
                @if(auth()->check() && auth()->user()->hasBookingInProgress())
                    {{ __('Pembayaran Reservasi') }}
                @else
                    {{ __('Dashboard') }}
                @endif
            </x-responsive-nav-link>

            @if(auth()->user()->role === 'penyewa')
                <!-- 4 tautan penyewa: reservasi.index, pembayaran, chat.history, peraturan (baris 133-144) -->
            @endif

            @if(auth()->user()->role === 'admin')
                <!-- 8 tautan admin: kamar, penyewa, reservasi, tagihan, laporan, reviews, settings, profile (baris 148-171) -->
            @endif
        </div>

        <!-- Responsive Settings Options -->
        <div class="pt-4 pb-1 border-t-4 border-black">
            <div class="px-4 py-2.5 bg-yellow-50 border-b-2 border-black">
                <div class="font-black text-sm uppercase tracking-wider text-black">{{ Auth::user()->name }}</div>
                <div class="font-bold text-[10px] text-gray-600">{{ Auth::user()->email }}</div>
            </div>

            <div class="mt-3 space-y-1">
                @if(auth()->user()->role === 'admin')
                    <x-responsive-nav-link :href="route('admin.profile.edit')">
                        {{ __('Pengaturan Akun') }}
                    </x-responsive-nav-link>
                @else
                    <x-responsive-nav-link :href="route('profile.edit')">
                        {{ __('Profile') }}
                    </x-responsive-nav-link>
                @endif

                <!-- Authentication -->
                <form method="POST" action="{{ route('logout') }}">
                    @csrf

                    <x-responsive-nav-link :href="route('logout')"
                            onclick="event.preventDefault();
                                        this.closest('form').submit();">
                        {{ __('Log Out') }}
                    </x-responsive-nav-link>
                </form>
            </div>
        </div>
    </div>
</nav>

{{-- Navigation Component: Responsive mobile drawer and desktop menu hierarchy --}}
```
- Arti: Panel menu lipat khusus layar kecil (`sm:hidden`) yang dibuka-tutup oleh state `open`, menampilkan daftar tautan yang sama dengan versi desktop, blok identitas nama dan email user, tautan profil, dan form logout.
- Fungsi: Ekspresi Alpine `:class="{'block': open, 'hidden': ! open}"` mengganti class `hidden` menjadi `block` saat tombol hamburger diklik. Komponen `<x-responsive-nav-link>` merender tautan blok penuh.
- Kegunaan: Memberi pengalaman navigasi mobile untuk fallback layout Breeze.
- Manfaat & Dampak: Semua tautan dan proteksi `@csrf` di versi mobile sudah sejalan dengan versi desktop, namun tetap mewarisi ketiadaan null-check pada `auth()->user()` dan `Auth::user()`.

**Catatan Baris Kritis**
- Baris 25, 40, 74, 85, 132, 147, 178-179, 183 (`auth()->user()->role` & `Auth::user()->name`/`email`): Tidak ada penjagaan null (`auth()->check()` atau `?->`), padahal file ini hanya di-include oleh `layouts/app.blade.php` pada cabang `@else` ketika user bukan admin/penyewa atau belum login. Jika dirender dalam sesi guest, baris 25 langsung melempar exception `Attempt to read property "role" on null`.
- Baris 96-104 & 194-202 (Form logout): Bergantung pada JavaScript inline `onclick="event.preventDefault(); this.closest('form').submit();"` agar tidak melakukan GET ke `/logout` (yang memang tidak menerima GET di `routes/web.php`).

---

## `resources/views/layouts/admin-sidebar.blade.php` (430 baris)

**Konteks File**
Partial ini adalah bilah samping navigasi utama (fixed kiri lebar `w-64`, off-canvas di layar `< 1024px`) yang di-include dari `resources/views/layouts/app.blade.php` baris 119 untuk pengguna `admin` dan `penyewa`. Ia membaca state Alpine `sidebarOpen` dari elemen `<body>` milik `layouts/app.blade.php`, serta membagi daftar menu secara dinamis ke dalam tiga tampilan persona: Admin penuh (`$user->isAdmin()`), Penyewa Aktif (`$user->isActiveTenant()`), dan Penyewa Pending/Calon Penyewa.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Blok `@php` untuk mengambil konteks user dan closure `$navClass`
```blade
@php
    $user = auth()->user();
    $isPenyewaAktif = $user && $user->isActiveTenant();

    $navClass = function(bool $active) {
        return $active
            ? 'flex items-center px-4 py-3 rounded-none text-sm font-black gap-3 border-2 border-black dark:border-white bg-yellow-400 text-black shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] translate-x-[-1px] translate-y-[-1px] transition-all duration-150 select-none'
            : 'flex items-center px-4 py-3 rounded-none text-sm font-extrabold gap-3 border-2 border-transparent hover:border-black dark:hover:border-white hover:bg-yellow-400 hover:text-black dark:hover:text-black text-slate-700 dark:text-slate-300 transition-all duration-150 select-none';
    };
@endphp
```
- Arti: Menyimpan objek pengguna aktif ke `$user`, memeriksa apakah ia penyewa aktif lewat `$user->isActiveTenant()`, dan membuat fungsi bantu anonim `$navClass(bool $active)` untuk mengembalikan string class Tailwind item menu aktif atau non-aktif.
- Fungsi: `isActiveTenant()` memeriksa apakah relasi `$user->penyewa` ada dan berstatus `'aktif'`. Closure `$navClass` mengembalikan gaya kotak kuning ber-border tegas dengan sedikit geseran ke kiri atas (`translate-x-[-1px] translate-y-[-1px]`) dan bayangan brutalist untuk item aktif, atau gaya transparan dengan efek hover kuning untuk item biasa.
- Kegunaan: Menjaga konsistensi visual 20+ tautan sidebar tanpa mengulang 200 karakter class Tailwind di setiap tag `<a>`.
- Manfaat & Dampak: Kalau suatu hari tim desain ingin mengganti warna highlight aktif sidebar dari kuning ke warna lain, cukup ubah di satu tempat (baris 7-8).

#### Baris 12-41: Backdrop overlay mobile, kontainer sidebar off-canvas, dan header logo
```blade
<!-- Mobile Sidebar Overlay -->
<div x-show="sidebarOpen"
     x-transition:enter="transition-opacity ease-linear duration-300"
     x-transition:enter-start="opacity-0"
     x-transition:enter-end="opacity-100"
     x-transition:leave="transition-opacity ease-linear duration-300"
     x-transition:leave-start="opacity-100"
     x-transition:leave-end="opacity-0"
     class="fixed inset-0 z-40 bg-slate-900/60 lg:hidden"
     style="display: none;"
     @click="sidebarOpen = false">
</div>

<!-- Sidebar Container -->
<div :class="sidebarOpen ? 'translate-x-0' : '-translate-x-full'"
     class="fixed inset-y-0 left-0 z-50 w-64 bg-white dark:bg-slate-900 border-r-4 border-black dark:border-white text-slate-600 dark:text-slate-300 flex flex-col transition-all duration-300 ease-in-out lg:translate-x-0"
     x-cloak>

    <!-- Logo / Brand Header -->
    <div class="flex items-center justify-between h-16 px-6 border-b-4 border-black dark:border-white shrink-0 bg-yellow-400 text-black">
        <a href="{{ $user ? route($user->getDashboardRouteName()) : route('landing.index') }}" class="block">
            <x-application-logo class="block h-9 w-auto fill-current text-black" />
        </a>
        <!-- Close Button (Mobile Only) -->
        <button @click="sidebarOpen = false" class="text-black hover:bg-yellow-300 lg:hidden focus:outline-none p-1 border-2 border-black shadow-[1px_1px_0px_0px_#000000]" aria-label="Tutup Menu">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12" />
            </svg>
        </button>
    </div>
```
- Arti: Lapisan gelap transparan untuk menutup menu mobile saat area luar diklik, wadah utama sidebar setinggi layar penuh (`inset-y-0 left-0 w-64`) yang meluncur keluar-masuk di mobile dan selalu tampil di desktop (`lg:translate-x-0`), serta header logo kuning setinggi `h-16` plus tombol tutup mobile.
- Fungsi: Alpine mengikat `:class="sidebarOpen ? 'translate-x-0' : '-translate-x-full'"` pada kontainer sidebar dan `x-show="sidebarOpen"` pada backdrop. Tautan logo secara cerdas memanggil `$user->getDashboardRouteName()` sehingga admin diarahkan ke `admin.dashboard`, penyewa aktif ke `penyewa.dashboard`, dan penyewa pending ke `penyewa.reservasi.dashboard`. Komponen `<x-application-logo>` menampilkan logo aplikasi.
- Kegunaan: Membentuk navigasi panel yang responsif untuk desktop dan mobile dengan pengalaman drawer standar.
- Manfaat & Dampak: Ketinggian header logo (`h-16`) dan ketebalan garis bawah (`border-b-4`) dibuat persis sama dengan `admin-topbar.blade.php` agar garis horizontalnya menyambung lurus. Namun, perhatikan kontainer di baris 26-28 tidak memasang class `brutalist-sidebar` yang dicari oleh `window.toggleScrollLock()` di `layouts/app.blade.php` baris 293.

#### Baris 43-96: Navigasi Admin bagian "Menu Utama" (Dashboard, Kalender Kontrol, Kamar, Fasilitas, Penyewa)
```blade
    <!-- Navigation Links (Scrollable) -->
    <div class="flex-1 overflow-y-auto px-4 py-6 space-y-1.5 scrollbar-thin scrollbar-thumb-slate-300 dark:scrollbar-thumb-slate-700 scrollbar-track-transparent">
        
        @if($user && $user->isAdmin())
            <!-- Section Title: Menu Utama -->
            <div class="px-3 mb-2 text-[10px] font-black text-slate-900 dark:text-slate-400 uppercase tracking-widest">
                Menu Utama
            </div>

            <!-- Dashboard (baris 53-59): route('admin.dashboard'), aktif di 'admin.dashboard' -->
            <!-- Kalender Kontrol (baris 62-68): route('admin.calendar.index'), aktif di 'admin.calendar.*' -->
            <!-- Kamar (baris 71-77): route('admin.kamar.index'), aktif di 'admin.kamar.*' -->
            <!-- Fasilitas (baris 80-86): route('admin.fasilitas.index'), aktif di 'admin.fasilitas.*' -->
            <!-- Penyewa (baris 89-95): route('admin.penyewa.index'), aktif di 'admin.penyewa.*' -->
```
- Arti: Wadah daftar menu yang bisa di-scroll independen (`flex-1 overflow-y-auto`), dimulai dari percabangan `@if($user && $user->isAdmin())` dan grup pertama "Menu Utama" berisi 5 item operasional inti.
- Fungsi: Setiap tautan mengirim hasil `request()->routeIs(...)` ke closure `$navClass(...)` agar tetap tersorot kuning meski admin sedang membuka sub-halaman seperti create/edit/show (`admin.kamar.*`, `admin.penyewa.*`, dll.). Setiap item dilengkapi ikon SVG `w-5 h-5 shrink-0`.
- Kegunaan: Menyediakan akses cepat ke pusat kontrol harian admin: ringkasan KPI, kalender hunian, manajemen kamar, daftar fasilitas, dan data penyewa.
- Manfaat & Dampak: Dengan `overflow-y-auto` di area tautan dan `shrink-0` di header serta footer sidebar, daftar menu admin yang panjang (18 item total) tetap bisa digulir tanpa mendorong logo atau tombol logout keluar layar.

#### Baris 97-178: Navigasi Admin bagian "Transaksi" dan "Laporan & Ulasan"
```blade
            <!-- Section Title: Transaksi (baris 98-127) -->
            <!-- Reservasi: route('admin.reservasi.index') -> active: 'admin.reservasi.*' -->
            <!-- Tagihan: route('admin.tagihan.index') -> active: 'admin.tagihan.*' -->
            <!-- Pengeluaran: route('admin.pengeluaran.index') -> active: 'admin.pengeluaran.*' -->

            <!-- Section Title: Analitis & Ulasan (baris 130-177) -->
            <!-- Laporan: route('admin.laporan.index') -> active: 'admin.laporan.*' -->
            <!-- Review Pelanggan: route('admin.reviews.index') -> active: 'admin.reviews.*' -->
            <!-- Keluhan Penyewa: route('admin.keluhan.index') -> active: 'admin.keluhan.*' -->
            <!-- Chat Guest: route('admin.guest-chats.index') -> active: 'admin.guest-chats.*' -->
            <!-- FAQ: route('admin.faq.index') -> active: 'admin.faq.*' -->
```
- Arti: Dua kelompok menu berikutnya khusus admin: grup "Transaksi" (3 menu keuangan dan booking) serta grup "Laporan & Ulasan" (5 menu analitik, umpan balik, komplain, obrolan tamu, dan FAQ).
- Fungsi: Semua 8 tautan merujuk ke named route di grup `admin.` pada `routes/web.php` dan menandai status aktif secara wildcard (`admin.reservasi.*`, `admin.tagihan.*`, `admin.pengeluaran.*`, `admin.laporan.*`, `admin.reviews.*`, `admin.keluhan.*`, `admin.guest-chats.*`, `admin.faq.*`).
- Kegunaan: Memisahkan navigasi keuangan/transaksi dari fitur komunikasi dan laporan agar admin lebih cepat memindai menu.
- Manfaat & Dampak: Pengelompokan berlabel huruf kapital kecil (`text-[10px] tracking-widest`) mencegah sidebar 18 item terasa seperti daftar panjang tanpa struktur.

#### Baris 179-239: Navigasi Admin bagian "Pengaturan"
```blade
            <!-- Section Title: Sistem (baris 180-238) -->
            <!-- Pengaturan Konten: route('admin.settings.edit') -> active: 'admin.settings.*' -->
            <!-- Notifikasi Global: route('admin.notifikasi.index') -> active: 'admin.notifikasi.*' -->
            <!-- Notifikasi Khusus: route('admin.notifikasi-khusus.index') -> active: 'admin.notifikasi-khusus.*' -->
            <!-- Kelola Peraturan: route('admin.peraturan.index') -> active: 'admin.peraturan.*' -->
            <!-- Kelola Galeri: route('admin.gallery.index') -> active: 'admin.gallery.*' -->
            <!-- Pengaturan Akun: route('admin.profile.edit') -> active: 'admin.profile.*' -->
```
- Arti: Kelompok terakhir menu admin berjudul "Pengaturan" berisi 6 menu pengelolaan konten landing, broadcast notifikasi, notifikasi khusus, peraturan kost, galeri foto, serta profil admin sendiri.
- Fungsi: Tiap tautan memanggil helper `route(...)` dan `$navClass(request()->routeIs(...))` untuk menyorot menu aktif.
- Kegunaan: Memusatkan seluruh konfigurasi CMS mini Asri Boarding House dan manajemen notifikasi dalam satu grup di bagian bawah sidebar admin.
- Manfaat & Dampak: Pemisahan `admin.notifikasi.*` dan `admin.notifikasi-khusus.*` menggunakan prefix berbeda sehingga keduanya tidak saling bentrok saat pengecekan wildcard `routeIs()`.

#### Baris 239-345: Navigasi Penyewa Aktif (`$isPenyewaAktif === true`)
```blade
        @elseif($user && $user->role === 'penyewa')
            @php
                $latestReservasi = $user->latest_active_reservasi;
            @endphp

            @if($isPenyewaAktif)
                <!-- Section Title: Menu Utama (baris 246-266) -->
                <!-- Dashboard: route('penyewa.dashboard') -> active: 'penyewa.dashboard' -->
                <!-- Peraturan Kost: route('penyewa.peraturan') -> active: 'penyewa.peraturan' -->

                <!-- Section Title: Keuangan & Transaksi (baris 269-298) -->
                <!-- Tagihan Saya: route('penyewa.tagihan.index') -> active: 'penyewa.tagihan.*' -->
                <!-- Riwayat Pemesanan: route('penyewa.reservasi.index') -> active: 'penyewa.reservasi.index' -->
                <!-- Riwayat Pembayaran: route('penyewa.pembayaran') -> active: 'penyewa.pembayaran' -->

                <!-- Section Title: Layanan & Komunikasi (baris 301-330) -->
                <!-- Riwayat Chat: route('penyewa.chat.history') -> active: request()->routeIs('penyewa.chat.history') || request()->routeIs('reservasi.chat') -->
                <!-- Notifikasi Saya: route('penyewa.notifikasi.index') -> active: 'penyewa.notifikasi.*' -->
                <!-- Keluhan Saya: route('penyewa.keluhan.index') -> active: 'penyewa.keluhan.*' -->

                <!-- Section Title: Pengaturan (baris 333-344) -->
                <!-- Pengaturan Akun: route('profile.edit', ['tab' => 'profile']) -> active: 'profile.edit' -->
```
- Arti: Cabang khusus untuk pengguna ber-role `penyewa` yang sudah berstatus penghuni aktif, menampilkan 9 menu penuh yang dikelompokkan menjadi Menu Utama, Keuangan & Transaksi, Layanan & Komunikasi, dan Pengaturan.
- Fungsi: Sebelum masuk ke `@if($isPenyewaAktif)`, blok `@php` di baris 240-242 mengambil `$latestReservasi = $user->latest_active_reservasi` (meski variabel ini hanya dipakai di cabang `@else` bawahnya). Tautan "Pengaturan Akun" secara eksplisit meneruskan query string `['tab' => 'profile']`.
- Kegunaan: Memberi penyewa aktif akses penuh ke dashboard hunian, tagihan bulanan, riwayat transaksi, chat, notifikasi, pengajuan keluhan, dan pengaturan akun.
- Manfaat & Dampak: Di baris 307, kondisi aktif "Riwayat Chat" memeriksa `request()->routeIs('reservasi.chat')`, sedangkan rute utama chat penyewa di `routes/web.php` baris 221 bernama `penyewa.reservasi.chat` (`reservasi.chat` di baris 290 hanya alias lama). Selain itu, baris 241 menjalankan query `latest_active_reservasi` meskipun untuk penyewa aktif variabel `$latestReservasi` tidak pernah dipakai.

#### Baris 345-410: Navigasi Penyewa Pending / Calon Penyewa (`$isPenyewaAktif === false`)
```blade
            @else
                <!-- Section Title: Menu Reservasi -->
                <div class="px-3 mb-2 text-[10px] font-black text-slate-900 dark:text-slate-400 uppercase tracking-widest">
                    Menu Reservasi
                </div>

                <!-- Pembayaran Reservasi -->
                @if($latestReservasi)
                    <a href="{{ route('penyewa.reservasi.pembayaran', $latestReservasi->id) }}" 
                       class="{{ $navClass(request()->routeIs('penyewa.reservasi.show') || request()->routeIs('penyewa.reservasi.pembayaran')) }}">
                        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z" />
                        </svg>
                        <span>Pembayaran Reservasi</span>
                    </a>
                @endif

                <!-- Riwayat Pemesanan (baris 363-369): route('penyewa.reservasi.index') -->
                <!-- Riwayat Pembayaran (baris 372-378): route('penyewa.pembayaran') -->
                <!-- Layanan & Komunikasi -> Riwayat Chat (baris 381-392): route('penyewa.chat.history') -->
                <!-- Pengaturan -> Pengaturan Akun (baris 395-406): route('profile.edit', ['tab' => 'profile']) -->
            @endif
        @endif

    </div>
```
- Arti: Tampilan menu terbatas untuk calon penyewa yang baru mendaftar atau sedang dalam tahap pembayaran DP/pelunasan reservasi dan belum dikonfirmasi menjadi penghuni aktif.
- Fungsi: Menyembunyikan menu khusus penghuni aktif (seperti Dashboard hunian, Tagihan Saya, Keluhan Saya, Notifikasi Saya, Peraturan Kost) yang di backend juga dilindungi middleware `ensure.tenant.active`. Jika `$latestReservasi` ditemukan, menu "Pembayaran Reservasi" muncul di urutan teratas mengarah langsung ke `route('penyewa.reservasi.pembayaran', $latestReservasi->id)`.
- Kegunaan: Memfokuskan alur calon penyewa agar segera menyelesaikan pembayaran reservasi, mengecek riwayat pemesanan, atau menghubungi admin lewat chat.
- Manfaat & Dampak: Menyembunyikan menu yang belum bisa diakses mencegah penyewa pending mengalami redirect berulang dari middleware `ensure.tenant.active`. Pengecekan `@if($latestReservasi)` mencegah error ketika pengguna belum pernah membuat reservasi sama sekali.

#### Baris 412-430: Footer sidebar (kartu profil ringkas dan tombol logout)
```blade
    <!-- Sidebar Footer / Profile info & Logout -->
    <div class="p-4 border-t-4 border-black dark:border-white shrink-0 bg-gray-50/50 dark:bg-slate-950/20">
        <div class="flex items-center justify-between gap-3 p-2.5 bg-white dark:bg-slate-800 rounded-none border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]">
            <div class="min-w-0 flex-1">
                <div class="text-xs font-black text-slate-900 dark:text-white truncate">{{ Auth::user()->name }}</div>
                <div class="text-[10px] font-bold text-slate-500 truncate">{{ Auth::user()->email }}</div>
            </div>
            <form method="POST" action="{{ route('logout') }}" class="shrink-0">
                @csrf
                <button type="submit" class="p-2 text-black dark:text-white bg-red-400 hover:bg-red-500 border-2 border-black dark:border-white shadow-[1px_1px_0px_0px_#000000] dark:shadow-[1px_1px_0px_0px_#ffffff] rounded-none transition-all flex items-center justify-center cursor-pointer" title="Keluar">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" />
                    </svg>
                </button>
            </form>
        </div>
    </div>

</div>
```
- Arti: Kotak kartu identitas pengguna di dasar sidebar (`shrink-0`) menampilkan nama, email dengan pemotongan teks otomatis (`truncate`), dan tombol merah logout.
- Fungsi: `min-w-0 flex-1` memaksa flexbox memperbolehkan teks panjang terpotong elipsis (`...`) agar tidak mendorong tombol merah keluar kotak. Tombol submit mengirim `POST` ke `route('logout')` dilengkapi `@csrf`.
- Kegunaan: Memberi informasi akun yang sedang aktif sekaligus jalan keluar cepat tanpa perlu membuka dropdown topbar.
- Manfaat & Dampak: Menjaga akses logout selalu satu klik jauhnya di desktop maupun mobile. Perlu diingat baris 416-417 memakai `Auth::user()` langsung tanpa guard `$user`, yang saat ini aman hanya karena `layouts/app.blade.php` baris 116 sudah menjamin `auth()->check()`.

**Catatan Baris Kritis**
- Baris 26-28 (Ketiadaan class `.brutalist-sidebar`): Kontainer sidebar tidak memiliki class `brutalist-sidebar`, sehingga pengecekan `document.querySelector('.brutalist-sidebar')` di `window.toggleScrollLock()` (`layouts/app.blade.php` baris 293) selalu gagal mendeteksi sidebar terbuka di mobile.
- Baris 240-242 (Query tidak perlu bagi penyewa aktif): `$latestReservasi = $user->latest_active_reservasi;` dieksekusi di luar cabang `@if($isPenyewaAktif) ... @else ...`, padahal variabelnya hanya dipakai pada cabang `@else` (penyewa non-aktif).
- Baris 307 & 387 (Ketidakcocokan nama rute aktif Chat): Menggunakan `request()->routeIs('reservasi.chat')` alih-alih `penyewa.reservasi.chat` yang menjadi rute utama chat di `routes/web.php` baris 221, sehingga item "Riwayat Chat" tidak tersorot aktif saat penyewa membuka ruang chat utama.
- Baris 419-426 (`POST route('logout')` + `@csrf`): Form logout terlindungi CSRF dengan benar.

---

## `resources/views/layouts/admin-topbar.blade.php` (143 baris)

**Konteks File**
Partial ini adalah bilah kepala atas (`sticky top-0 z-30 h-16`) yang di-include dari `resources/views/layouts/app.blade.php` baris 124 untuk semua pengguna ber-role `admin` maupun `penyewa`. Di sebelah kiri ada tombol hamburger mobile (yang mengubah state Alpine `sidebarOpen` dari `<body>` `app.blade.php`) dan logo mobile; di sebelah kanan ada tombol `themeToggle` serta dropdown profil lengkap berisi avatar/inisial, badge status peran, tautan cepat, dan form logout.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Inisialisasi konteks user, tombol hamburger mobile, dan logo mobile
```blade
@php
    $user = auth()->user();
    $isPenyewaAktif = $user && $user->isActiveTenant();
@endphp
<header class="sticky top-0 z-30 flex items-center justify-between h-16 px-4 bg-white border-b-4 border-black dark:bg-slate-900 dark:border-white shrink-0 sm:px-6 lg:px-8">
    <div class="flex items-center gap-3">
        <!-- Hamburger Menu Button (Mobile Only) -->
        <button @click="sidebarOpen = !sidebarOpen" class="p-2 text-black dark:text-white bg-white dark:bg-slate-800 border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] hover:bg-yellow-400 dark:hover:bg-yellow-400 hover:text-black dark:hover:text-black lg:hidden focus:outline-none focus-visible:outline-2 focus-visible:outline-blue-600 dark:focus-visible:outline-blue-400 focus-visible:outline-offset-2 transition-all duration-150 cursor-pointer" aria-label="Buka Menu Sidebar">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
        </button>
        <!-- Title / Brand on Mobile -->
        <div class="flex items-center lg:hidden">
            <a href="{{ $user ? route($user->getDashboardRouteName()) : route('landing.index') }}" class="block">
                <x-application-logo class="block h-8 w-auto fill-current text-slate-900 dark:text-white" />
            </a>
        </div>
    </div>
```
- Arti: Menyiapkan variabel `$user` dan `$isPenyewaAktif`, lalu membangun sisi kiri header lengket (`sticky top-0 z-30`) yang pada layar kecil menampilkan tombol pembuka sidebar dan logo aplikasi.
- Fungsi: Klik tombol hamburger membalik `sidebarOpen` pada scope Alpine induk (`<body>`). Tautan logo mobile menggunakan `$user->getDashboardRouteName()` supaya setiap jenis pengguna diarahkan ke dashboard-nya masing-masing. Di layar desktop (`>= 1024px`), kedua elemen kiri ini disembunyikan (`lg:hidden`) karena logo sudah tampil permanen di `admin-sidebar`.
- Kegunaan: Menjadi pintu utama navigasi mobile bagi admin dan penyewa saat sidebar sedang disembunyikan di luar layar.
- Manfaat & Dampak: Pemberian `z-30` menempatkan topbar di bawah backdrop sidebar (`z-40`) dan drawer sidebar (`z-50`), tetapi tetap di atas konten halaman dan header brutalist (`z-10`).

#### Baris 21-39: Tombol pengubah tema gelap/terang (`themeToggle`)
```blade
    <!-- Right Side Profile Dropdown -->
    <div class="flex items-center gap-4">
        <!-- Theme Toggle Button -->
        <button 
            x-data="themeToggle" 
            @click="toggle()" 
            class="p-2.5 text-black dark:text-white bg-white dark:bg-slate-800 border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] hover:bg-yellow-400 dark:hover:bg-yellow-400 hover:text-black dark:hover:text-black focus:outline-none focus-visible:outline-2 focus-visible:outline-blue-600 dark:focus-visible:outline-blue-400 focus-visible:outline-offset-2 transition-all duration-150 cursor-pointer neo-btn-interactive"
            title="Ubah Tema"
            aria-label="Ubah Tema Tampilan"
        >
            <!-- Sun Icon (shows in dark mode) -->
            <svg x-show="theme === 'dark'" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" x-cloak>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 9h-1m15.364-3.636l-.707.707M6.343 17.657l-.707.707m0-12.728l.707.707m12.728 12.728l.707.707M12 8a4 4 0 100 8 4 4 0 000-8z" />
            </svg>
            <!-- Moon Icon (shows in light mode) -->
            <svg x-show="theme === 'light'" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" x-cloak>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
            </svg>
        </button>
```
- Arti: Tombol toggle mode gelap dan terang di pojok kanan topbar yang memakai ulang komponen Alpine `themeToggle` dari `resources/js/app.js`.
- Fungsi: Memanggil `toggle()` untuk memperbarui `localStorage.theme` dan menyalakan/mematikan class `dark` pada elemen `<html>`, sementara `x-show` dan `x-cloak` mengatur pergantian ikon matahari/bulan secara rapi.
- Kegunaan: Memungkinkan admin dan penyewa mengganti tema layar tanpa harus keluar ke halaman landing.
- Manfaat & Dampak: Dilengkapi `title` sekaligus `aria-label` sehingga pengguna pembaca layar maupun pengguna desktop sama-sama tahu fungsi tombol ikon ini.

#### Baris 41-62: Inisial avatar dan trigger dropdown profil pengguna
```blade
        @php
            $initials = $user ? $user->initials : 'U';
        @endphp
        <x-dropdown align="right" width="56" contentClasses="py-0 bg-white dark:bg-slate-900 overflow-hidden border-2 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] rounded-none">
            <x-slot name="trigger">
                <button class="inline-flex items-center gap-2 px-3 py-2 min-h-[44px] text-sm leading-4 font-black text-black dark:text-white bg-white dark:bg-slate-800 border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] hover:bg-yellow-400 dark:hover:bg-yellow-400 hover:text-black dark:hover:text-black focus:outline-none focus-visible:outline-2 focus-visible:outline-blue-600 dark:focus-visible:outline-blue-400 focus-visible:outline-offset-2 transition-all duration-150 cursor-pointer neo-btn-interactive">
                    <!-- User Avatar or Initials -->
                    @if(Auth::user()->foto && !str_starts_with(Auth::user()->foto, 'temp_'))
                        <img src="{{ (str_starts_with(Auth::user()->foto, 'http')) ? Auth::user()->foto : asset('storage/' . Auth::user()->foto) }}" alt="{{ Auth::user()->name }}" width="32" height="32" class="w-8 h-8 rounded-full border-2 border-black object-cover shrink-0">
                    @else
                        <div class="w-8 h-8 rounded-full bg-yellow-400 text-black flex items-center justify-center font-black text-sm border-2 border-black dark:border-white shrink-0">
                            {{ $initials }}
                        </div>
                    @endif
                    <span class="font-extrabold hidden md:inline-block">👋 {{ Auth::user()->name }}</span>
                    <div class="ms-1 shrink-0">
                        <svg class="fill-current h-4 w-4 text-black dark:text-white" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
                            <path fill-rule="evenodd" d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" clip-rule="evenodd" />
                        </svg>
                    </div>
                </button>
            </x-slot>
```
- Arti: Menghitung inisial 1-2 huruf nama pengguna lewat accessor `User::getInitialsAttribute()`, lalu membangun tombol pemicu `<x-dropdown>` yang menampilkan foto profil bulat (jika valid) atau lingkaran kuning berisi inisial, nama pengguna (khusus `md` ke atas), dan panah bawah.
- Fungsi: Kondisi `Auth::user()->foto && !str_starts_with(Auth::user()->foto, 'temp_')` menyaring nilai placeholder sementara (`temp_...`) yang kadang dibuat saat registrasi cepat. Jika foto valid dan diawali `http` (misalnya foto profil dari Google OAuth), URL dipakai langsung; kalau path lokal, dibungkus `asset('storage/' . Auth::user()->foto)`.
- Kegunaan: Memberi indikator visual akun yang sedang login di topbar dengan cara yang tetap bersih di layar sempit (hanya avatar + panah) maupun layar lebar (plus nama).
- Manfaat & Dampak: Menyaring prefix `temp_` mencegah broken image `404` pada akun yang belum mengunggah foto asli.

#### Baris 64-143: Isi dropdown profil (header identitas + badge peran, tautan cepat, dan form logout)
```blade
            <x-slot name="content">
                <!-- User Info Header -->
                <div class="px-4 py-3 border-b-2 border-black dark:border-white bg-yellow-50 dark:bg-slate-950/80">
                    <div class="flex items-center gap-3">
                        @if(Auth::user()->foto && !str_starts_with(Auth::user()->foto, 'temp_'))
                            <img src="{{ (str_starts_with(Auth::user()->foto, 'http')) ? Auth::user()->foto : asset('storage/' . Auth::user()->foto) }}" alt="{{ Auth::user()->name }}" class="w-10 h-10 rounded-full border-2 border-black object-cover shrink-0">
                        @else
                            <div class="w-10 h-10 rounded-full bg-yellow-400 text-black flex items-center justify-center font-black text-base border-2 border-black dark:border-white shrink-0">
                                {{ $initials }}
                            </div>
                        @endif
                        <div class="min-w-0">
                            <p class="text-sm font-black text-slate-900 dark:text-slate-100 truncate leading-none mb-1">{{ Auth::user()->name }}</p>
                            <p class="text-[10px] font-bold text-slate-600 dark:text-slate-400 truncate leading-none mb-1.5">{{ Auth::user()->email }}</p>
                            <span class="inline-block text-[8px] font-black uppercase tracking-widest px-1.5 py-0.5 border border-black dark:border-white bg-yellow-400 text-black leading-none">
                                {{ auth()->user()->role === 'admin' ? 'Admin' : ($isPenyewaAktif ? 'Penyewa Aktif' : 'Penyewa Pending') }}
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Navigation Links with Icons -->
                <div class="py-1">
                    <!-- Dashboard -->
                    <x-dropdown-link :href="auth()->user()->role === 'admin' ? route('admin.dashboard') : route('penyewa.dashboard')" class="flex items-center gap-2.5 px-4 py-2 hover:bg-yellow-100 dark:hover:bg-slate-800 font-bold text-xs">
                        <!-- SVG icon --><span>{{ __('Dashboard') }}</span>
                    </x-dropdown-link>

                    <!-- Profil & Keamanan -->
                    <x-dropdown-link :href="auth()->user()->role === 'admin' ? route('admin.profile.edit') : route('profile.edit')" class="flex items-center gap-2.5 px-4 py-2 hover:bg-yellow-100 dark:hover:bg-slate-800 font-bold text-xs">
                        <!-- SVG icon --><span>{{ __('Profil & Keamanan') }}</span>
                    </x-dropdown-link>

                    @if(auth()->user()->role === 'admin')
                        <!-- Pengaturan Konten: route('admin.settings.edit') (baris 105-111) -->
                    @else
                        <!-- Peraturan Kost: route('penyewa.peraturan') (baris 114-119) -->
                    @endif
                </div>

                <div class="border-t-2 border-black dark:border-white"></div>

                <!-- Authentication -->
                <div class="py-1">
                    <form method="POST" action="{{ route('logout') }}">
                        @csrf
                        <x-dropdown-link :href="route('logout')"
                                onclick="event.preventDefault();
                                            this.closest('form').submit();"
                                class="flex items-center gap-2.5 px-4 py-2 text-red-600 hover:text-red-700 hover:bg-red-50 dark:hover:bg-red-950/20 font-black text-xs">
                            <!-- SVG logout icon --><span>{{ __('Keluar') }}</span>
                        </x-dropdown-link>
                    </form>
                </div>
            </x-slot>
        </x-dropdown>
    </div>
</header>
```
- Arti: Panel menu jatuh di bawah tombol profil yang memuat kartu ringkas (avatar `w-10 h-10`, nama, email, serta lencana peran `'Admin'`, `'Penyewa Aktif'`, atau `'Penyewa Pending'`), tiga tautan pintasan sesuai peran, garis pemisah tebal, dan aksi Keluar beraksen merah.
- Fungsi: Ternary bersarang di baris 79 menentukan teks badge status. Bagian tautan mengarahkan admin ke `admin.dashboard`, `admin.profile.edit`, dan `admin.settings.edit`, sedangkan penyewa ke `penyewa.dashboard`, `profile.edit`, dan `penyewa.peraturan`. Bagian bawah memakai `<form method="POST" action="{{ route('logout') }}">` dengan `@csrf` yang di-submit lewat `onclick`.
- Kegunaan: Memberi akses cepat ke profil, pengaturan/peraturan, dan keluar akun dari sudut kanan atas layar mana pun di dalam portal.
- Manfaat & Dampak: Ada celah logika di baris 88: tautan Dashboard bagi non-admin selalu menuju `route('penyewa.dashboard')` tanpa mengecek `$isPenyewaAktif`. Bagi penyewa pending, mengklik tautan itu akan memicu redirect middleware `ensure.tenant.active` (padahal baris 15 di file yang sama sudah menggunakan `route($user->getDashboardRouteName())` yang jauh lebih akurat).

**Catatan Baris Kritis**
- Baris 48-50 & 68-70 (Sumber URL `Auth::user()->foto`): Mengizinkan URL eksternal yang diawali `http` (berguna untuk avatar Google OAuth). Pastikan validasi di controller profil/OAuth tidak menerima protokol berbahaya seperti `javascript:` (karena dicek `str_starts_with(..., 'http')`, `javascript:` tidak lolos ke cabang raw URL).
- Baris 88 (Tautan Dashboard penyewa pending): Memakai `route('penyewa.dashboard')` alih-alih `route($user->getDashboardRouteName())`, sehingga penyewa berstatus pending akan selalu terpentok middleware `ensure.tenant.active` saat mengklik menu Dashboard di dropdown ini.
- Baris 127-138 (`POST route('logout')` + `@csrf`): Form logout sudah benar terlindungi token CSRF.

---

## `resources/views/layouts/penyewa.blade.php` (9 baris)

**Konteks File**
File ini adalah adapter layout tipis sepanjang 9 baris yang menjembatani pola Blade template inheritance (`@extends('layouts.penyewa')` + `@section('header')` / `@section('content')`) ke Blade Component `<x-app-layout>`. Berdasarkan penelusuran di seluruh `resources/views/`, saat ini halaman-halaman portal penyewa sudah langsung membungkus kontennya dengan `<x-app-layout>`, sehingga file ini bertahan sebagai lapisan kompatibilitas apabila ada view lama atau baru yang ingin memakai sintaks `@extends`.

### Bedah Per Baris / Blok Kode

#### Baris 1-9: Pembungkus `<x-app-layout>` dengan forward opsional section `header` dan `content`
```blade
<x-app-layout>
    @hasSection('header')
        <x-slot name="header">
            @yield('header')
        </x-slot>
    @endif

    @yield('content')
</x-app-layout>
```
- Arti: Memanggil komponen master `<x-app-layout>`, meneruskan `@section('header')` menjadi `<x-slot name="header">` hanya jika view anak mendefinisikannya, lalu mencetak `@section('content')` ke slot utama komponen.
- Fungsi: Directive `@hasSection('header')` mengecek dulu keberadaan section `header` sebelum membuat `<x-slot name="header">`. Langkah ini menghindarkan `<x-app-layout>` merender kotak `<header>` kosong (karena `@isset($header)` di `layouts/app.blade.php` baris 127 akan bernilai `true` bila slot diberikan walau isinya kosong).
- Kegunaan: Memungkinkan view penyewa mana pun yang ditulis dengan gaya `@extends('layouts.penyewa')` tetap mewarisi penuh sidebar, topbar, dark mode, modal konfirmasi, dan toast dari `layouts/app.blade.php`.
- Manfaat & Dampak: Pola jembatan ini menjaga konsistensi satu sumber layout (`app.blade.php`) tanpa duplikasi HTML. Namun, karena tidak ada argumen yang diteruskan ke `<x-app-layout>` (misalnya prop `:brutalist`), view yang memakai adapter ini tidak bisa melakukan override eksplisit atas `$isBrutalistHeader`.

**Catatan Baris Kritis**
- File ini murni wrapper Blade tipis sepanjang 9 baris tanpa jalur autentikasi, database, atau JavaScript kritis tersendiri.

---

## `resources/views/layouts/guest.blade.php` (58 baris)

**Konteks File**
File ini adalah layout induk bagi seluruh 15 halaman autentikasi dan verifikasi akun di `resources/views/auth/` (login/register reservasi, login admin, login penyewa, lupa/reset password, konfirmasi password, verifikasi email, paksa ganti password admin, dan lengkapi profil). Ia dirender oleh Blade Component `<x-guest-layout>` melalui kelas `App\View\Components\GuestLayout` yang meneruskan variabel `$size` (default `'md'`, divalidasi terhadap daftar `['sm', 'md', 'lg', 'xl', 'full']`), serta terdaftar pada `LayoutSettingComposer`.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Kerangka `<head>`, CSRF meta, judul dinamis, Google Fonts, dan `@vite`
```blade
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}" class="scroll-smooth">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="csrf-token" content="{{ csrf_token() }}">

        <title>@yield('title', 'Portal Masuk') - {{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}</title>

        <!-- Fonts: Space Grotesk for Headings, Plus Jakarta Sans for Body -->
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
        <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@500;750;800&display=swap" rel="stylesheet">

        <!-- Scripts -->
        @vite(['resources/css/app.css', 'resources/js/app.js'])
```
- Arti: Pembuka HTML5 untuk halaman autentikasi dengan locale Laravel, token CSRF, judul tab yang menggabungkan `@yield('title', 'Portal Masuk')` dengan nama kost dari `Setting`, muatan font Google, dan aset Vite.
- Fungsi: `Setting::get('logo_text', 'Asri Boarding House')` memastikan judul tab selalu mencantumkan nama kost terbaru. `@vite` juga memuat `initOAuthProtection()` dari `resources/js/app.js` yang melindungi tombol "Masuk dengan Google" dari klik ganda.
- Kegunaan: Menyediakan lingkungan styling dan script seragam untuk seluruh formulir login, daftar, dan reset password.
- Manfaat & Dampak: Menghapus `@vite` langsung merusak tampilan Tailwind sekaligus menonaktifkan proteksi klik ganda tombol Google OAuth pada halaman login/register.

#### Baris 18-26: Script anti-flicker dark mode
```html
        <!-- Anti-Flicker theme detector -->
        <script>
            if (localStorage.theme === 'dark' || (!('theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
                document.documentElement.classList.add('dark');
            } else {
                document.documentElement.classList.remove('dark');
            }
        </script>
    </head>
```
- Arti: Pengecekan preferensi dark mode dari `localStorage` atau sistem operasi yang dieksekusi langsung sebelum `<body>` tampil.
- Fungsi: Menambahkan atau mencopot class `dark` pada elemen `<html>`.
- Kegunaan: Menjaga pengguna yang datang dari halaman landing gelap tidak kaget disambut layar putih saat membuka halaman login atau registrasi.
- Manfaat & Dampak: Sama seperti pada `landing.blade.php` dan `app.blade.php`, akses `localStorage.theme` di sini tidak dibungkus `try/catch`. Selain itu, di halaman guest tidak tersedia tombol toggle tema secara langsung, sehingga tampilan mengikuti pilihan terakhir pengunjung atau pengaturan OS.

#### Baris 27-58: Latar pola titik brutalist, container ukuran adaptif `$size`, kotak `$slot`, dan tombol kembali
```blade
    <body class="antialiased bg-slate-50 dark:bg-slate-950 text-black dark:text-white min-h-screen">
        <div class="min-h-screen flex flex-col justify-center items-center py-12 px-4 sm:px-6 lg:px-8 relative overflow-hidden">
            
            <!-- Brutalist Background Geometric Grid Lines -->
            <div class="absolute inset-0 bg-[radial-gradient(#94a3b8_1px,transparent_1px)] dark:bg-[radial-gradient(#334155_1px,transparent_1px)] [background-size:16px_16px] pointer-events-none opacity-30"></div>
            
            <div class="w-full {{ $size === 'lg' ? 'lg:max-w-4xl' : 'sm:max-w-md' }} relative z-10 transition-all duration-300">
                <!-- Branding Header inside the container -->
                <div class="flex flex-col items-center mb-6 {{ $size === 'lg' ? 'lg:hidden' : '' }}">
                    <a href="{{ route('landing.index') }}" class="flex flex-col items-center gap-2 group">
                        <div class="flex items-center gap-2 px-4 py-2 bg-yellow-400 text-black border-4 border-black dark:border-white font-black uppercase tracking-wider text-xs sm:text-sm whitespace-nowrap shadow-[3px_3px_0px_0px_#000000] dark:shadow-[3px_3px_0px_0px_#ffffff]">
                            <span>{{ \App\Models\Setting::get('logo_icon', '🏠') }}</span>
                            <span>{{ \App\Models\Setting::get('logo_text', 'ASRI') }}</span>
                        </div>
                    </a>
                </div>

                <!-- Neo-Brutalism Container Box -->
                <div class="w-full {{ $size === 'lg' ? 'p-0' : 'p-6 sm:p-8' }} bg-white dark:bg-slate-900 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] sm:shadow-[8px_8px_0px_0px_#000000] sm:dark:shadow-[8px_8px_0px_0px_#ffffff] rounded-none overflow-hidden">
                    {{ $slot }}
                </div>

                <!-- Footer Back to Home Link -->
                <div class="text-center mt-8">
                    <a href="{{ route('landing.index') }}" class="inline-block px-4 py-2 bg-white dark:bg-slate-900 text-black dark:text-white border-2 border-black dark:border-white font-black text-xs uppercase tracking-wider shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] hover:translate-x-[1px] hover:translate-y-[1px] hover:shadow-[1px_1px_0px_0px_#000000] dark:hover:shadow-[1px_1px_0px_0px_#ffffff] transition-all">
                        ← Kembali ke Beranda
                    </a>
                </div>
            </div>
        </div>
    </body>
</html>
```
- Arti: Memusatkan kotak autentikasi secara vertikal dan horizontal di atas latar bermotif titik radial halus (`[background-size:16px_16px]`), menyesuaikan lebar dan padding kotak berdasarkan variabel `$size`, mencetak konten form lewat `{{ $slot }}`, serta menyertakan tombol kembali ke beranda di bawahnya.
- Fungsi: Ketika `<x-guest-layout size="lg">` dipakai (biasanya pada halaman login/register split 2 kolom yang punya panel branding sendiri di sisi kiri), container meluas menjadi `lg:max-w-4xl`, padding luar kotak menjadi `p-0` agar split panel menempel penuh ke tepi border, dan header logo atas disembunyikan di desktop (`lg:hidden`). Untuk ukuran lain (default `'md'`), lebar dibatasi `sm:max-w-md` dengan padding `p-6 sm:p-8`.
- Kegunaan: Mendukung dua jenis tata letak autentikasi sekaligus dalam satu komponen: kartu ringkas satu kolom (seperti lupa password/verifikasi email) dan kartu lebar dua kolom (seperti login/registrasi utama).
- Manfaat & Dampak: Pemberian `pointer-events-none` pada layer titik latar mencegah lapisan dekoratif mengganggu klik form. Walau `GuestLayout::ALLOWED_SIZES` mengizinkan `['sm', 'md', 'lg', 'xl', 'full']`, template ini hanya membedakan `lg` vs non-`lg`, jadi meneruskan `size="xl"` atau `size="full"` akan tetap tampil selebar `sm:max-w-md`.

**Catatan Baris Kritis**
- Baris 6 (`meta[name="csrf-token"]`): Menyediakan token CSRF bagi request JS jika ada halaman auth yang membutuhkannya, meski mayoritas form auth tetap mengirim `@csrf` secara langsung di dalam `<form>`.
- Baris 19-25 (Detektor dark mode): Membaca `localStorage.theme` langsung tanpa `try/catch`.
- Baris 33, 35, 45 (Pengecekan `$size === 'lg'`): Tidak menangani nilai `sm`, `xl`, dan `full` yang sebenarnya diizinkan oleh `App\View\Components\GuestLayout::ALLOWED_SIZES`.

---

## `resources/views/layouts/email.blade.php` (121 baris)

**Konteks File**
File ini adalah master template email HTML bergaya Neo-Brutalist yang diwarisi oleh seluruh 6 template email di `resources/views/emails/` (`broadcast-kustom.blade.php`, `pembayaran-sukses.blade.php`, `reset-password.blade.php`, `tagihan-baru.blade.php`, `tagihan-reminder.blade.php`, dan `welcome-penyewa.blade.php`) lewat `@extends('layouts.email')`. Berbeda dari halaman web biasa yang memakai Tailwind, file ini ditulis dengan tabel HTML XHTML 1.0 Transitional dan inline CSS agar tampilan tetap utuh di berbagai klien email seperti Gmail, Apple Mail, dan Microsoft Outlook.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Deklarasi XHTML email, meta encoding, pengunci skema terang, dan judul dinamis
```blade
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
    <meta name="color-scheme" content="light">
    <meta name="supported-color-schemes" content="light">
    <title>@yield('title', 'Asri Boarding House')</title>
```
- Arti: Pembuka standar email HTML memakai DOCTYPE XHTML 1.0 Transitional, menyetel viewport responsif serta UTF-8, memberi sinyal ke klien email agar tetap merender dalam mode terang (`light`), dan mengisi judul lewat `@yield('title', 'Asri Boarding House')`.
- Fungsi: Meta `color-scheme` dan `supported-color-schemes` mencegah Apple Mail atau klien email mobile membalik warna kuning/hitam Neo-Brutalist secara sembarangan ketika pengguna mengaktifkan dark mode di HP.
- Kegunaan: Menjaga konsistensi visual email notifikasi tagihan, kwitansi pembayaran, reset password, dan broadcast pengelola kost di berbagai aplikasi email.
- Manfaat & Dampak: Menggunakan XHTML 1.0 Transitional merupakan praktik lama yang sengaja dipertahankan di dunia email HTML karena mesin rendering Outlook desktop (berbasis Word) jauh lebih patuh pada aturan tabel XHTML dibanding HTML5 modern.

#### Baris 9-59: Style reset klien email dan media query responsif mobile
```html
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@500;700;800;900&display=swap');
        
        body, table, td, a {
            font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }
        
        body {
            width: 100% !important;
            height: 100% !important;
            margin: 0 !important;
            padding: 0 !important;
            -webkit-text-size-adjust: 100%;
            -ms-text-size-adjust: 100%;
            background-color: #f3f4f6;
        }
        
        table, td {
            mso-table-lspace: 0pt;
            mso-table-rspace: 0pt;
        }
        
        img {
            -ms-interpolation-mode: bicubic;
            border: 0;
            height: auto;
            line-height: 100%;
            outline: none;
            text-decoration: none;
        }
        
        /* Responsive styles */
        @media only screen and (max-width: 620px) {
            .wrapper { padding: 16px 8px !important; }
            .container { width: 100% !important; }
            .content-padding { padding: 24px 16px !important; }
            .header-padding { padding: 24px 16px !important; }
            .footer-padding { padding: 24px 16px !important; }
        }
    </style>
</head>
```
- Arti: Memuat font `Plus Jakarta Sans` beserta deretan font sistem fallback, mereset celah tabel bawaan Outlook (`mso-table-lspace`/`rspace`), mencegah pembesaran teks otomatis di iOS/Windows Phone, memperhalus skala gambar di Outlook lama, dan mengecilkan lebar/padding kontainer email di layar sempit (`<= 620px`).
- Fungsi: Pada desktop, kartu email selebar `580px` tampil di tengah; saat dibuka di ponsel, aturan `.container { width: 100% !important; }` dan padding yang dipersempit membuat teks tidak terpotong ke samping.
- Kegunaan: Menjamin email transaksi kost enak dibaca baik di webmail desktop maupun aplikasi Gmail/Mail di ponsel.
- Manfaat & Dampak: Klien email seperti Gmail memang kerap membuang `@import` font eksternal, tetapi deretan fallback `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif` memastikan tipografi tetap bersih dan mudah dibaca.

#### Baris 60-89: Kerangka tabel luar, kontainer Neo-Brutalist `580px`, dan header kuning
```html
<body style="margin: 0; padding: 0; background-color: #f3f4f6; font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; -webkit-font-smoothing: antialiased; color: #000000;">
    <table border="0" cellpadding="0" cellspacing="0" width="100%" style="table-layout: fixed; background-color: #f3f4f6;">
        <tr>
            <td align="center" style="padding: 40px 0;" class="wrapper">
                <!-- Neo-Brutalist Container Table (Sharp corners, thick black border, solid shadow) -->
                <table border="0" cellpadding="0" cellspacing="0" width="580" class="container" style="background-color: #ffffff; border: 4px solid #000000; box-shadow: 6px 6px 0px 0px #000000; -webkit-box-shadow: 6px 6px 0px 0px #000000; -moz-box-shadow: 6px 6px 0px 0px #000000;">
                    <!-- Header (Flat Yellow, thick border bottom) -->
                    <tr>
                        <td class="header-padding" style="background-color: #facc15; padding: 32px 40px; border-bottom: 4px solid #000000;">
                            <table border="0" cellpadding="0" cellspacing="0" width="100%">
                                <tr>
                                    <td align="left">
                                        <!-- Brutalist Brand Box -->
                                        <table border="0" cellpadding="0" cellspacing="0">
                                            <tr>
                                                <td bgcolor="#ffffff" style="border: 3px solid #000000; padding: 6px 14px; box-shadow: 3px 3px 0px 0px #000000; -webkit-box-shadow: 3px 3px 0px 0px #000000;">
                                                    <span style="font-size: 20px; font-weight: 900; color: #000000; letter-spacing: 0.5px; text-transform: uppercase;">
                                                        ASRI BOARDING HOUSE
                                                    </span>
                                                </td>
                                            </tr>
                                        </table>
                                        <div style="font-size: 11px; color: #000000; font-weight: 800; margin-top: 12px; letter-spacing: 1.5px; text-transform: uppercase;">
                                            // LAPORAN & NOTIFIKASI RESMI
                                        </div>
                                    </td>
                                </tr>
                            </table>
                        </td>
                    </tr>
```
- Arti: Membungkus seluruh email di dalam tabel 100% berlatar abu muda (`#f3f4f6`), menaruh kartu putih utama selebar `580px` berbingkai hitam 4px dan bayangan keras 6px di tengah, lalu mengisi baris pertama dengan header kuning (`#facc15`) bertuliskan kotak brand `"ASRI BOARDING HOUSE"` dan label `"// LAPORAN & NOTIFIKASI RESMI"`.
- Fungsi: Pemakaian atribut HTML jadul (`border="0"`, `cellpadding="0"`, `cellspacing="0"`, `align="center"`, `bgcolor="#ffffff"`) dikombinasikan dengan inline CSS supaya klien email yang membuang tag `<style>` tetap menampilkan struktur kartu dan warna utama.
- Kegunaan: Memberi identitas resmi yang langsung dikenali penyewa begitu membuka inbox email.
- Manfaat & Dampak: Teks brand `"ASRI BOARDING HOUSE"` di baris 77 masih ditulis statis (hardcoded), tidak mengikuti `\App\Models\Setting::get('logo_text')` seperti pada bagian footer di baris 108.

#### Baris 90-101: Area konten email dinamis (`@yield('content')`)
```blade
                    <!-- Main Content -->
                    <tr>
                        <td class="content-padding" style="padding: 40px; background-color: #ffffff;">
                            <table border="0" cellpadding="0" cellspacing="0" width="100%">
                                <tr>
                                    <td style="font-size: 15px; line-height: 24px; color: #000000;">
                                        @yield('content')
                                    </td>
                                </tr>
                            </table>
                        </td>
                    </tr>
```
- Arti: Baris tengah tabel email berlatar putih dengan padding `40px` yang menjadi tempat masuknya isi spesifik tiap Mailable/Notification lewat `@yield('content')`.
- Fungsi: Menetapkan ukuran huruf dasar `15px`, tinggi baris `24px`, dan warna hitam solid agar setiap view anak (seperti rincian tagihan, tombol reset password, atau pengumuman broadcast) tidak perlu mengatur ulang tipografi dasarnya.
- Kegunaan: Menampung tubuh pesan utama semua jenis email sistem.
- Manfaat & Dampak: Memisahkan layout cangkang dari isi email membuat penambahan jenis notifikasi baru tinggal mengisi `@section('content')`.

#### Baris 102-121: Footer kontak dinamis dari `Setting` dan baris hak cipta
```blade
                    <!-- Footer (Sharp top border, flat grey background) -->
                    <tr>
                        <td class="footer-padding" style="background-color: #ffffff; padding: 32px 40px; border-top: 4px solid #000000;">
                            <table border="0" cellpadding="0" cellspacing="0" width="100%">
                                <tr>
                                    <td style="font-size: 12px; line-height: 18px; color: #000000; text-align: left;">
                                        <p style="margin: 0 0 8px 0; font-weight: 900; text-transform: uppercase; letter-spacing: 0.5px;">{{ \App\Models\Setting::get('logo_text', 'Asri Boarding House') }}</p>
                                        <p style="margin: 0 0 20px 0; font-weight: 500;">{{ \App\Models\Setting::get('contact_address', 'Jl. Asri No. 42, Sleman, Yogyakarta') }}<br>Hubungi Kami: {{ \App\Models\Setting::get('contact_whatsapp') }} | {{ \App\Models\Setting::get('contact_email') }}</p>
                                        <p style="margin: 0; font-size: 10px; font-weight: 700; color: #7f7f7f; text-transform: uppercase; letter-spacing: 0.5px;">&copy; {{ date('Y') }} Asri Boarding House. All rights reserved.</p>
                                    </td>
                                </tr>
                            </table>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>
</body>
</html>
```
- Arti: Bagian kaki email dengan batas atas hitam `4px` yang mencetak nama kost, alamat, nomor WhatsApp, alamat email pengelola dari tabel `settings`, serta tahun hak cipta otomatis menggunakan `date('Y')`.
- Fungsi: Memanggil `\App\Models\Setting::get(...)` empat kali saat email di-render, dan mencetak tahun saat ini secara dinamis lewat PHP `date('Y')`.
- Kegunaan: Memberi informasi kontak resmi di bagian bawah setiap email keluar supaya penyewa bisa langsung memverifikasi keaslian pengirim atau menghubungi admin bila ada kendala pembayaran.
- Manfaat & Dampak: Perlu diperhatikan ada dua inkonsistensi kecil: nilai default alamat di baris 109 adalah `'Jl. Asri No. 42, Sleman, Yogyakarta'` (berbeda dengan default Semarang di `LayoutSettingComposer` dan `landing.blade.php`), dan baris 110 masih menulis `"Asri Boarding House"` secara statis.

**Catatan Baris Kritis**
- Baris 77 & 110 (Nama brand hardcoded): Jika admin mengubah nama kost lewat Pengaturan Konten (`logo_text`), nama di footer baris 108 ikut berubah, tetapi kotak brand di header baris 77 dan copyright baris 110 tetap mencetak "ASRI BOARDING HOUSE".
- Baris 108-109 (`\App\Models\Setting::get(...)` di template email): Setiap kali email dirender (termasuk saat broadcast massal ke banyak penyewa lewat queue), baris ini mengeksekusi pemanggilan `Setting::get` empat kali per render; pastikan cache `Setting` aktif agar tidak membebani database saat pengiriman massal.

---

## `resources/views/dashboard.blade.php` (19 baris)

**Konteks File**
File ini adalah view dashboard generik bawaan Laravel Breeze yang sudah dipoles dengan class kartu Neo-Brutalist (`admin-card`). Pada konfigurasi routing aktif di `routes/web.php` baris 261-263, endpoint `GET /dashboard` ditangani oleh `DashboardRedirectController::redirect`, yang langsung me-redirect pengguna ke `admin.dashboard`, `penyewa.dashboard`, `penyewa.reservasi.dashboard`, atau `landing.index` berdasarkan `User::getDashboardRouteName()`. Oleh karena itu, view ini tidak lagi dirender pada alur normal aplikasi dan berfungsi sebagai fallback/peninggalan scaffolding awal.

### Bedah Per Baris / Blok Kode

#### Baris 1-6: Pembungkus `<x-app-layout>` dan slot header judul
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Dashboard') }}
        </h2>
    </x-slot>
```
- Arti: Membungkus halaman di dalam master layout `<x-app-layout>` dan mengirimkan judul `"Dashboard"` ke slot `<x-slot name="header">`.
- Fungsi: `layouts/app.blade.php` akan menerima `$header` ini dan menampilkannya di dalam banner kuning brutalist (atau header standar jika `$isBrutalistHeader` bernilai `false`). Fungsi `__()` mendukung lokalisasi string.
- Kegunaan: Memberi judul halaman di bagian atas dashboard generik.
- Manfaat & Dampak: Jika suatu saat rute fallback atau tes fitur merender view `dashboard`, struktur header tetap seragam dengan halaman internal lainnya.

#### Baris 8-19: Kartu pesan sukses login dan penutup komponen
```blade
    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="p-6 text-black dark:text-white font-bold text-sm">
                    {{ __("Anda telah berhasil masuk ke sistem!") }}
                </div>
            </div>
        </div>
    </div>
</x-app-layout>

{{-- Overview Portal: General user dashboard landing view with role-based redirection --}}
```
- Arti: Menampilkan satu kotak kartu (`.admin-card`) berisi pesan teks singkat bahwa pengguna berhasil masuk, ditutup dengan tag `</x-app-layout>` dan komentar Blade pada baris terakhir.
- Fungsi: Seluruh markup antara baris 8 sampai 16 masuk ke variabel `$slot` milik `layouts/app.blade.php`. Komentar `{{-- ... --}}` di baris 19 dibuang oleh Blade compiler dan tidak dikirim ke HTML browser.
- Kegunaan: Berfungsi sebagai placeholder tampilan dashboard umum sebelum dashboard khusus admin dan penyewa dipisahkan.
- Manfaat & Dampak: File ini aman dibiarkan sebagai fallback ringan, tetapi tidak menampilkan data operasional apa pun. Bila nanti ada peran baru selain `admin` dan `penyewa` yang diarahkan ke view ini, isinya hanya berupa satu kalimat konfirmasi masuk.

**Catatan Baris Kritis**
- File ini murni view fallback datar sepanjang 19 baris tanpa logika bisnis, query database, form, ataupun script sensitif.

---

## `resources/views/welcome.blade.php` (277 baris)

**Konteks File**
File ini adalah halaman sambutan bawaan instalasi awal Laravel 12. Di proyek `asri-boarding-house`, rute root `/` pada `routes/web.php` baris 60 sudah dialihkan ke `LandingController@index` (`resources/views/landing/index.blade.php`), dan tidak ada controller maupun rute yang merender `view('welcome')`. File ini tersisa sebagai artefak scaffolding standar Laravel 12 lengkap dengan fallback CSS inline Tailwind v4.0.7 dan ilustrasi SVG angka "12" dalam dua mode warna.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Deklarasi dokumen, font Bunny, dan percabangan `@vite` vs fallback CSS Tailwind v4 inline
```blade
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">

        <title>{{ config('app.name', 'Laravel') }}</title>

        <!-- Fonts -->
        <link rel="preconnect" href="https://fonts.bunny.net">
        <link href="https://fonts.bunny.net/css?family=instrument-sans:400,500,600" rel="stylesheet" />

        <!-- Styles / Scripts -->
        @if (file_exists(public_path('build/manifest.json')) || file_exists(public_path('hot')))
            @vite(['resources/css/app.css', 'resources/js/app.js'])
        @else
            <style>
                /*! tailwindcss v4.0.7 | MIT License | https://tailwindcss.com */@layer theme{...}
                /* ... baris 18 berisi 1 baris CSS minified Tailwind v4.0.7 (~40 KB) meliputi @layer theme, base, utilities, @media dark, @starting-style, @keyframes, dan @property ... */
            </style>
        @endif
    </head>
```
- Arti: Kerangka `<head>` standar Laravel 12 yang memuat font `Instrument Sans` dari Bunny Fonts, lalu memeriksa apakah aset Vite sudah di-build (`public/build/manifest.json`) atau dev server Vite sedang jalan (`public/hot`). Kalau tidak ada keduanya, halaman jatuh ke `<style>` inline berisi utility Tailwind v4.0.7 yang sudah di-minify.
- Fungsi: Directive `@if (file_exists(...))` memungkinkan halaman welcome tetap rapi bahkan pada proyek Laravel baru yang belum pernah menjalankan `npm run build`. Baris 18 sendiri berisi kompilasi penuh utility yang dibutuhkan halaman ini termasuk media query `@media (prefers-color-scheme:dark)` dan transisi `@starting-style`.
- Kegunaan: Fitur bawaan starter kit Laravel 12 agar developer langsung melihat halaman pembuka cantik pasca `composer create-project`; tidak dipakai lagi oleh pengguna akhir Asri Boarding House.
- Manfaat & Dampak: Karena baris 18 berukuran sekitar 40 KB, halaman ini cukup berat bila dirender tanpa build Vite. Berbeda dengan seluruh layout proyek ini, `welcome.blade.php` tidak memiliki `<meta name="csrf-token">` dan dark mode-nya mengikuti `prefers-color-scheme` sistem operasi, bukan class `.dark` dari `localStorage`.

#### Baris 22-51: Pembuka `<body>` dan `<header>` navigasi Login/Register/Dashboard kondisional
```blade
    <body class="bg-[#FDFDFC] dark:bg-[#0a0a0a] text-[#1b1b18] flex p-6 lg:p-8 items-center lg:justify-center min-h-screen flex-col">
        <header class="w-full lg:max-w-4xl max-w-[335px] text-sm mb-6 not-has-[nav]:hidden">
            @if (Route::has('login'))
                <nav class="flex items-center justify-end gap-4">
                    @auth
                        <a
                            href="{{ url('/dashboard') }}"
                            class="inline-block px-5 py-1.5 dark:text-[#EDEDEC] border-[#19140035] hover:border-[#1915014a] border text-[#1b1b18] dark:border-[#3E3E3A] dark:hover:border-[#62605b] rounded-sm text-sm leading-normal"
                        >
                            Dashboard
                        </a>
                    @else
                        <a
                            href="{{ route('login') }}"
                            class="inline-block px-5 py-1.5 dark:text-[#EDEDEC] text-[#1b1b18] border border-transparent hover:border-[#19140035] dark:hover:border-[#3E3E3A] rounded-sm text-sm leading-normal"
                        >
                            Log in
                        </a>

                        @if (Route::has('register'))
                            <a
                                href="{{ route('register') }}"
                                class="inline-block px-5 py-1.5 dark:text-[#EDEDEC] border-[#19140035] hover:border-[#1915014a] border text-[#1b1b18] dark:border-[#3E3E3A] dark:hover:border-[#62605b] rounded-sm text-sm leading-normal">
                                Register
                            </a>
                        @endif
                    @endauth
                </nav>
            @endif
        </header>
```
- Arti: Bilah atas minimalis yang hanya tampil jika aplikasi mendefinisikan named route `login`, lalu menampilkan tombol `Dashboard` bagi user yang sudah login (`@auth`) atau tombol `Log in` dan `Register` bagi tamu (`@else`).
- Fungsi: `Route::has('login')` dan `Route::has('register')` mencegah error `RouteNotFoundException` pada proyek tanpa paket autentikasi. Class Tailwind v4 `not-has-[nav]:hidden` menyembunyikan `<header>` secara otomatis lewat CSS `:not(:has(nav))` bila tag `<nav>` tidak di-render.
- Kegunaan: Memberi pintasan autentikasi standar pada halaman welcome default Laravel.
- Manfaat & Dampak: Di proyek `asri-boarding-house`, named route `login` dan `register` memang tersedia sebagai alias redirect ke `/reservasi/login` dan `/reservasi/register` (`routes/web.php` baris 75-76), sehingga kalau view ini pernah diaktifkan kembali, link tersebut masih valid.

#### Baris 52-120: Kontainer `<main>` dan kolom kiri (tautan Dokumentasi Laravel, Laracasts, dan Laravel Cloud)
```blade
        <div class="flex items-center justify-center w-full transition-opacity opacity-100 duration-750 lg:grow starting:opacity-0">
            <main class="flex max-w-[335px] w-full flex-col-reverse lg:max-w-4xl lg:flex-row">
                <div class="text-[13px] leading-[20px] flex-1 p-6 pb-12 lg:p-20 bg-white dark:bg-[#161615] dark:text-[#EDEDEC] shadow-[inset_0px_0px_0px_1px_rgba(26,26,0,0.16)] dark:shadow-[inset_0px_0px_0px_1px_#fffaed2d] rounded-bl-lg rounded-br-lg lg:rounded-tl-lg lg:rounded-br-none">
                    <h1 class="mb-1 font-medium">Let's get started</h1>
                    <p class="mb-2 text-[#706f6c] dark:text-[#A1A09A]">Laravel has an incredibly rich ecosystem. <br>We suggest starting with the following.</p>
                    <ul class="flex flex-col mb-4 lg:mb-6">
                        <!-- Item 1 (baris 58-84): tautan ke https://laravel.com/docs dengan garis timeline vertical pseudo-element before:* dan ikon panah SVG -->
                        <!-- Item 2 (baris 85-111): tautan ke https://laracasts.com dengan konektor timeline serupa dan ikon panah SVG -->
                    </ul>
                    <ul class="flex gap-3 text-sm leading-normal">
                        <li>
                            <a href="https://cloud.laravel.com" target="_blank" class="inline-block dark:bg-[#eeeeec] dark:border-[#eeeeec] dark:text-[#1C1C1A] dark:hover:bg-white dark:hover:border-white hover:bg-black hover:border-black px-5 py-1.5 bg-[#1b1b18] rounded-sm border border-black text-white text-sm leading-normal">
                                Deploy now
                            </a>
                        </li>
                    </ul>
                </div>
```
- Arti: Kolom kiri kartu sambutan Laravel berisi judul, deskripsi singkat, daftar 2 tautan sumber belajar (`laravel.com/docs` dan `laracasts.com`) yang dihubungkan garis timeline vertikal lewat pseudo-element `before:`, serta tombol CTA `Deploy now` ke Laravel Cloud.
- Fungsi: Class `starting:opacity-0` memanfaatkan aturan CSS modern `@starting-style` sehingga kartu muncul perlahan (fade-in 750 ms) tanpa perlu JavaScript sama sekali. Di mobile, `flex-col-reverse` menempatkan panel ilustrasi di atas kartu teks, lalu berubah menyamping (`lg:flex-row`) di desktop.
- Kegunaan: Konten pengenalan bawaan framework Laravel 12, tidak berhubungan dengan fitur bisnis kost Asri Boarding House.
- Manfaat & Dampak: Tautan eksternal `target="_blank"` di baris 66, 93, dan 115 belum memasang `rel="noopener noreferrer"` (mengandalkan perilaku browser modern), namun view ini sendiri tidak terekspos ke rute publik.

#### Baris 121-271: Kolom kanan berisi SVG logo Laravel dan ilustrasi "12" mode terang serta mode gelap
```blade
                <div class="bg-[#fff2f2] dark:bg-[#1D0002] relative lg:-ml-px -mb-px lg:mb-0 rounded-t-lg lg:rounded-t-none lg:rounded-r-lg aspect-[335/376] lg:aspect-auto w-full lg:w-[438px] shrink-0 overflow-hidden">
                    {{-- Laravel Logo --}}
                    <svg class="w-full text-[#F53003] dark:text-[#F61500] transition-all translate-y-0 opacity-100 max-w-none duration-750 starting:opacity-0 starting:translate-y-6" viewBox="0 0 438 104" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <!-- 7 <path> huruf kata "Laravel" (baris 124-130) -->
                    </svg>

                    {{-- Light Mode 12 SVG --}}
                    <svg class="w-[448px] max-w-none relative -mt-[4.9rem] -ml-8 lg:ml-0 lg:-mt-[6.6rem] dark:hidden" viewBox="0 0 440 376" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <!-- 6 grup <g> ilustrasi isometrik angka "12" berwarna kuning #F8B803 & merah muda #F0ACB8/#F3BEC7 dengan mix-blend-mode (baris 135-199) -->
                    </svg>

                    {{-- Dark Mode 12 SVG --}}
                    <svg class="w-[448px] max-w-none relative -mt-[4.9rem] -ml-8 lg:ml-0 lg:-mt-[6.6rem] hidden dark:block" viewBox="0 0 440 376" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <!-- 7 grup <g> ilustrasi isometrik angka "12" bergaris oranye #FF750F dan isian gelap #391800/#733000/#4B0600 (baris 204-266) -->
                    </svg>
                    <div class="absolute inset-0 rounded-t-lg lg:rounded-t-none lg:rounded-r-lg shadow-[inset_0px_0px_0px_1px_rgba(26,26,0,0.16)] dark:shadow-[inset_0px_0px_0px_1px_#fffaed2d]"></div>
                </div>
            </main>
        </div>
```
- Arti: Panel visual kanan berukuran `438px` di desktop yang menampilkan wordmark "Laravel" dan ilustrasi geometris 3D angka "12" dalam dua varian terpisah: satu untuk mode terang (`dark:hidden`) dan satu untuk mode gelap (`hidden dark:block`), ditutup lapisan border inset di atasnya.
- Fungsi: Setiap grup `<g>` memakai `delay-300 duration-750 starting:opacity-0 starting:translate-y-4` untuk efek geser naik halus saat dimuat, sementara `mix-blend-mode: hard-light` dan `plus-darker` menciptakan efek transparansi bertumpuk pada grafis angka 12.
- Kegunaan: Aset grafis identitas versi Laravel 12 bawaan framework.
- Manfaat & Dampak: Karena seluruh path SVG di-inline langsung ke Blade (total ~145 baris path), ukuran file menjadi lebih dari 80 KB meski tidak lagi dipakai aplikasi. Aman dihapus jika ingin membersihkan artefak scaffolding, selama tidak ada test default Laravel yang masih menguji `view('welcome')`.

#### Baris 273-277: Spacer penyeimbang tinggi header dan penutup dokumen
```blade
        @if (Route::has('login'))
            <div class="h-14.5 hidden lg:block"></div>
        @endif
    </body>
</html>
```
- Arti: Menambahkan elemen kosong setinggi `h-14.5` di bawah `<main>` khusus layar desktop saat rute `login` tersedia, lalu menutup `<body>` dan `<html>`.
- Fungsi: Karena `<header>` di atas mengambil ruang vertikal ketika rute login aktif, spacer kosong di bawah mengimbangi tinggi tersebut agar `<main>` benar-benar berada di titik tengah vertikal layar pada layout `flex-col lg:justify-center`.
- Kegunaan: Penyeimbang simetri visual khusus halaman sambutan bawaan Laravel 12.
- Manfaat & Dampak: Tidak membawa logika bisnis maupun efek samping keamanan; bila dihapus, posisi kartu di layar besar hanya sedikit bergeser ke bawah.

**Catatan Baris Kritis**
- File ini murni boilerplate bawaan Laravel 12 yang tidak lagi terhubung ke rute aktif mana pun di `routes/web.php` (rute `/` sudah diarahkan ke `LandingController@index`), sehingga tidak memiliki jalur keamanan, autentikasi, atau database aktif.
