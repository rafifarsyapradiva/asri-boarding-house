[Kembali ke indeks master resources/](../kode-resources.md)

# Bedah kode Klaster 05: views landing publik dan reservasi

Klaster ini mencakup 12 file Blade di `resources/views/landing/` (9 halaman publik tanpa login) dan `resources/views/reservasi/` (3 tampilan alur pemesanan penyewa dan kotak obrolan). Halaman landing mewarisi kerangka `layouts.landing` serta menerima variabel pengaturan global seperti `$logoText`, `$waNumber`, `$heroImage`, `$contactAddress`, dan `$googleMapsEmbed` dari `App\Http\View\Composers\LayoutSettingComposer`. Di sisi lain, halaman riwayat dan pembayaran reservasi memakai komponen `<x-app-layout>` untuk portal pengguna terautentikasi, sedangkan `reservasi/chat-box.blade.php` dipakai ulang di tiga tempat sekaligus: halaman detail reservasi penyewa, ruang chat mandiri penyewa, dan panel detail reservasi admin.

## `resources/views/landing/index.blade.php` (786 baris)

**Konteks File**
File ini menjadi halaman depan utama aplikasi `asri-boarding-house` pada rute `GET /` (`landing.index`) yang dirender oleh `App\Http\Controllers\Public\LandingController::index()`. Controller mengirimkan koleksi `$fasilitas`, `$kamarList`, `$reviews`, `$faqs`, `$galleries`, beserta metadata WhatsApp, sementara teks hero, alamat, dan embed peta masuk otomatis lewat `LayoutSettingComposer`. Di dalamnya tergabung blok promosi visual, form cek ketersediaan kamar berbasis AJAX (`POST /cek-ketersediaan`), filter kategori sisi klien, dan peta Google Maps.

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Deklarasi layout, judul halaman, dan resolusi URL gambar hero
```blade
@extends('layouts.landing')

@section('title', $logoText . ' - Hunian Kost Eksklusif')

@php
    $heroImgRaw = $heroImage ?? config('settings.defaults.hero_image');
    if (empty($heroImgRaw)) {
        $heroImgUrl = asset('images/hero-dummy.png');
    } elseif (str_starts_with($heroImgRaw, 'http://') || str_starts_with($heroImgRaw, 'https://')) {
        $heroImgUrl = $heroImgRaw;
    } elseif (str_starts_with($heroImgRaw, 'images/')) {
        $heroImgUrl = asset($heroImgRaw);
    } else {
        $heroImgUrl = asset('storage/' . $heroImgRaw);
    }
@endphp
```
- Arti: Halaman ini menempel ke layout `layouts.landing`, mengisi tag `<title>`, lalu menentukan alamat URL gambar hero yang valid sebelum HTML dirender.
- Fungsi: PHP mengecek nilai `$heroImage` dari database pengaturan dengan fallback ke `config('settings.defaults.hero_image')`. Jika kosong, dipakai gambar bawaan `images/hero-dummy.png`; jika berupa URL eksternal (`http://` atau `https://`) langsung dipakai apa adanya; jika diawali `images/` diarahkan ke folder `public/images/`; selain itu dianggap hasil unggahan admin di `public/storage/`.
- Kegunaan: Menjaga gambar latar belakang dan kartu foto hero tetap tampil normal baik saat memakai aset default, link eksternal, maupun file hasil unggah dari panel Pengaturan Konten admin.
- Manfaat & Dampak: Penyelesaian path ditulis satu kali di atas sehingga tidak berulang di dua elemen `<img>`/background. Jika percabangan `str_starts_with` dihapus lalu langsung dipaksa `asset('storage/' . $heroImgRaw)`, link URL eksternal atau path `images/` akan rusak menjadi 404.

#### Baris 18-73: Seksi hero, CTA WhatsApp, dan foto utama kost
```blade
@section('content')
<div class="bg-white min-h-screen antialiased text-black">
    
    <!-- SECTION HERO -->
    <section class="relative bg-white border-b-4 border-black py-20 px-6 overflow-hidden">
        <!-- Background Image -->
        <div class="absolute inset-0 z-0 pointer-events-none opacity-15 mix-blend-multiply bg-cover bg-center" style="background-image: url('{{ $heroImgUrl }}'); filter: grayscale(40%);"></div>

        <!-- Asymmetric Background Shapes -->
        <div class="absolute -top-12 -right-12 w-64 h-64 bg-yellow-400 border-4 border-black rotate-12 pointer-events-none opacity-40"></div>
        <div class="absolute -bottom-16 -left-16 w-80 h-80 bg-black border-4 border-white rotate-45 pointer-events-none opacity-5"></div>

        <div class="max-w-6xl mx-auto relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Sisi Kiri: Deskripsi & Call to Action -->
            <div class="lg:col-span-7 text-left flex flex-col items-start">
                <span class="hero-tagline gsap-reveal inline-block py-2 px-5 bg-black text-yellow-400 border-4 border-black text-xs font-black uppercase tracking-widest mb-6 neo-btn-shadow">
                    {{ $heroTagline }}
                </span>
                
                <h1 id="page-heading-home" class="text-4xl sm:text-6xl font-black uppercase tracking-tighter text-black leading-none mb-8">
                    <span class="bg-yellow-400 border-4 border-black px-6 py-3 inline-block -rotate-1 my-2 neo-card-shadow gsap-reveal hero-title-line">
                        {{ strtoupper($heroTitle) }} ⚡
                    </span>
                </h1>
                
                <p class="hero-description gsap-reveal text-sm sm:text-base font-bold border-4 border-black bg-white p-5 neo-card-shadow mb-8 leading-relaxed text-black dark:text-white">
                    {{ $heroDescription }}
                </p>

                <div class="flex flex-col sm:flex-row items-center gap-4 w-full sm:w-auto">
                    <a href="#kamar-list" class="hero-cta-btn gsap-reveal w-full sm:w-auto px-6 py-3.5 bg-yellow-400 text-black border-4 border-black font-black uppercase tracking-wider text-sm neo-btn-shadow neo-btn-yellow-interactive text-center">
                        CARI & PESAN KAMAR SEKARANG
                    </a>
                    @php
                        $waPesan = rawurlencode("Halo Admin Asri Boarding House, saya sedang mengunjungi website dan ingin menanyakan informasi ketersediaan kamar. Terima kasih.");
                    @endphp
                    <a href="https://wa.me/{{ $waNumber }}?text={{ $waPesan }}" target="_blank" rel="noopener noreferrer" class="hero-cta-btn gsap-reveal w-full sm:w-auto px-6 py-3.5 min-h-[44px] bg-white text-black dark:text-white border-4 border-black font-black uppercase tracking-wider text-sm neo-btn-shadow neo-btn-interactive text-center inline-flex items-center justify-center gap-2">
                        ...
                        TANYA LENGKAP VIA WA
                    </a>
                </div>
            </div>

            <!-- Sisi Kanan: Foto Kost -->
            <div class="hero-image-container gsap-reveal lg:col-span-5 w-full flex items-center justify-center relative mt-8 lg:mt-0">
                <div class="absolute inset-0 bg-black border-4 border-black translate-x-3 translate-y-3 pointer-events-none"></div>
                <div class="relative w-full h-[320px] sm:h-[400px] border-4 border-black bg-yellow-400 overflow-hidden">
                    <img src="{{ $heroImgUrl }}" 
                         alt="Foto Kost Asri Boarding House" 
                         class="w-full h-full object-cover transition-transform duration-300 hover:scale-105">
                </div>
            </div>
        </div>
    </section>
```
- Arti: Bagian pembuka landing page berisi grid 12 kolom (7 kolom kiri untuk teks dan tombol, 5 kolom kanan untuk bingkai foto kost) dengan latar gambar tipis dan bentuk geometris neo-brutalist.
- Fungsi: Blade menyisipkan `$heroTagline`, `strtoupper($heroTitle)`, `$heroDescription`, dan `$heroImgUrl` secara aman lewat `{{ }}`, lalu menyusun tautan WhatsApp memakai `rawurlencode()` dengan atribut `rel="noopener noreferrer"` agar tab baru tidak bisa memanipulasi `window.opener`. Kelas `gsap-reveal`, `hero-tagline`, `hero-title-line`, `hero-description`, `hero-cta-btn`, dan `hero-image-container` menjadi selektor animasi GSAP yang dipicu dari skrip layout.
- Kegunaan: Memberi informasi nilai jual kost di layar pertama serta dua jalur aksi langsung: lompat ke daftar kamar (`#kamar-list`) atau chat admin via WhatsApp.
- Manfaat & Dampak: Blok `@php` di baris 51-53 sengaja menimpa variabel `$waPesan` milik controller agar teks sapaan hero berbeda dari teks generik. Jika atribut `pointer-events-none` pada layer latar baris 24-28 dihapus, layer dekoratif bisa menghalangi klik tombol di bawahnya pada sebagian ukuran layar.

#### Baris 75-83: Pita teks berjalan (brutalist running marquee)
```blade
    <!-- BRUTALIST RUNNING MARQUEE -->
    <div class="brutalist-marquee-container bg-yellow-400 border-b-4 border-black py-4 font-black uppercase tracking-widest text-xs sm:text-sm text-black relative z-10 select-none pointer-events-none">
        <div class="brutalist-marquee-content">
            ⚡ WIFI CEPAT &bull; DEKAT KAMPUS &bull; PEMBAYARAN INSTAN &bull; BEBAS JAM MALAM &bull; KAMAR MANDI DALAM &bull; AC DINGIN &bull; LINGKUNGAN ASRI &bull; KASUR SPRINGBED &bull; PARKIR LUAS &bull; PENJAGA KOST &bull;&nbsp;
        </div>
        <div class="brutalist-marquee-content" aria-hidden="true">
            ⚡ WIFI CEPAT &bull; DEKAT KAMPUS &bull; PEMBAYARAN INSTAN &bull; BEBAS JAM MALAM &bull; KAMAR MANDI DALAM &bull; AC DINGIN &bull; LINGKUNGAN ASRI &bull; KASUR SPRINGBED &bull; PARKIR LUAS &bull; PENJAGA KOST &bull;&nbsp;
        </div>
    </div>
```
- Arti: Bar kuning berjalan terus-menerus di bawah hero yang menampilkan deretan keunggulan kost.
- Fungsi: Teks diduplikasi dua kali supaya animasi CSS `.brutalist-marquee-content` bisa melingkar tanpa celah kosong. Salinan kedua diberi `aria-hidden="true"` agar pembaca layar tidak membacakan daftar yang sama dua kali.
- Kegunaan: Pemisah visual antara hero dan form pencarian kamar sambil meringkas fasilitas unggulan kost.
- Manfaat & Dampak: Kelas `select-none pointer-events-none` mencegah teks yang sedang bergerak tersorot secara tidak sengaja saat pengunjung menggulir halaman di ponsel.

#### Baris 85-138: Form cek ketersediaan dan filter cepat kamar
```blade
    <!-- SECTION LIVE SEARCH / FORM CEK KETERSEDIAAN -->
    <section class="max-w-4xl mx-auto px-6 -mt-10 relative z-20">
        <div class="bg-white border-4 border-black p-6 sm:p-8 neo-card-shadow-yellow bg-white">
            <h3 class="text-xl sm:text-2xl font-black uppercase tracking-tight mb-6 text-black border-b-4 border-black pb-2 inline-block">
                CEK KETERSEDIAAN KAMAR 🔍
            </h3>

            <!-- Error Alert Container -->
            <div id="search-error-container" class="hidden bg-red-100 border-4 border-black p-4 text-black font-black text-xs sm:text-sm mb-6 neo-card-shadow relative">
                <button type="button" class="absolute top-1 right-2 cursor-pointer font-black text-lg select-none" onclick="document.getElementById('search-error-container').classList.add('hidden')" aria-label="Tutup pesan error">×</button>
                <div class="flex items-center gap-2">
                    <span>⚠️</span>
                    <span id="search-error-message"></span>
                </div>
            </div>
            
            <form action="{{ route('landing.index') }}" method="GET" class="grid grid-cols-1 md:grid-cols-4 gap-6" id="form-cek-ketersediaan">
                <!-- Check-in Date -->
                <div class="space-y-2">
                    <label for="search-tanggal-masuk" class="block text-xs font-black uppercase tracking-wider text-black">Tanggal Masuk</label>
                    <input type="date" id="search-tanggal-masuk" name="tanggal_masuk" min="{{ date('Y-m-d') }}" value="{{ request('tanggal_masuk', date('Y-m-d')) }}"
                           class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black placeholder-gray-500">
                </div>

                <!-- Lease Duration -->
                <div class="space-y-2">
                    <label for="search-durasi" class="block text-xs font-black uppercase tracking-wider text-black">Durasi Sewa (Bulan)</label>
                    <input type="number" id="search-durasi" name="durasi" min="1" value="{{ request('durasi', 1) }}"
                           class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black placeholder-gray-500">
                </div>

                <!-- Room Type -->
                <div class="space-y-2">
                    <label for="search-tipe-select" class="block text-xs font-black uppercase tracking-wider text-black">Pilihan Tipe Kamar</label>
                    <select id="search-tipe-select" name="tipe_kamar" onchange="filterKategori(this.value)"
                            class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black">
                        <option value="all" {{ request('tipe_kamar') === 'all' ? 'selected' : '' }}>Semua Tipe</option>
                        <option value="vip" {{ request('tipe_kamar') === 'vip' ? 'selected' : '' }}>👑 VIP</option>
                        <option value="deluxe" {{ request('tipe_kamar') === 'deluxe' ? 'selected' : '' }}>✨ Deluxe</option>
                        <option value="standar" {{ request('tipe_kamar') === 'standar' ? 'selected' : '' }}>🏠 Standar</option>
                    </select>
                </div>

                <!-- Live Keyword Filter -->
                <div class="space-y-2">
                    <label for="kamar-search-input" class="block text-xs font-black uppercase tracking-wider text-black">Cari Kamar</label>
                    <div class="relative">
                        <input type="text" id="kamar-search-input" name="q" oninput="jalankanFilter()" value="{{ request('q') }}" placeholder="Nomor kamar..."
                               class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black placeholder-gray-500">
                    </div>
                </div>
            </form>
        </div>
    </section>
```
- Arti: Panel pencarian mengambang (`-mt-10 relative z-20`) berisi kotak alert error tersembunyi serta 4 field: tanggal masuk, durasi bulanan, tipe kamar, dan kata kunci.
- Fungsi: Nilai awal tiap input diisi dari `request(...)` agar state tetap tersinkron ketika pengunjung datang lewat URL yang memiliki query string. Tanggal masuk dibatasi `min="{{ date('Y-m-d') }}"` dan durasi `min="1"`. Perhatikan juga bahwa `#search-tipe-select` memasang `onchange="filterKategori(this.value)"` dan `#kamar-search-input` memasang `oninput="jalankanFilter()"`, padahal listener yang sama dipasang lagi di `DOMContentLoaded` (baris 744-755).
- Kegunaan: Memungkinkan calon penyewa memeriksa kamar mana saja yang kosong pada tanggal dan durasi tertentu tanpa reload halaman, sekaligus menyaring daftar kamar berdasarkan tipe dan kata kunci.
- Manfaat & Dampak: Adanya `#search-error-container` memberi umpan balik jelas ketika server menolak input (misal validasi tanggal gagal). Jika salah satu atribut `id` diganti tanpa menyesuaikan skrip di bawah, fungsi AJAX cek ketersediaan atau filter langsung berhenti bekerja.

#### Baris 140-164: Seksi daftar fasilitas utama
```blade
    <!-- SECTION FASILITAS -->
    <section id="fasilitas" class="max-w-6xl mx-auto px-6 py-20">
        <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight inline-block border-b-4 border-black pb-2">
                FASILITAS UTAMA KOST
            </h2>
            <p class="text-black font-bold mt-4 text-sm sm:text-base">Kenyamanan tinggal ekstra dengan fasilitas penunjang berstandar tinggi.</p>
        </div>
        
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
            @forelse($fasilitas as $item)
                <x-landing.facility-card :facility="$item" />
            @empty
                <div class="border-4 border-black bg-yellow-100 p-6 text-center col-span-full font-black uppercase text-sm">
                    Belum ada fasilitas aktif yang tersedia.
                </div>
            @endforelse
        </div>

        <div class="text-center">
            <a href="{{ route('landing.fasilitas') }}" class="inline-flex items-center gap-2 bg-black text-white border-4 border-black px-6 py-3 font-black text-sm uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                Lihat Halaman Fasilitas →
            </a>
        </div>
    </section>
```
- Arti: Menampilkan semua item `$fasilitas` dalam grid responsif 1-4 kolom memakai komponen `<x-landing.facility-card>`, ditambah tombol menuju halaman fasilitas penuh.
- Fungsi: Direktif `@forelse` me-render setiap model `Fasilitas` yang sudah di-cache di `LandingController::getCachedFasilitas()`, dan jatuh ke kotak peringatan kuning bila tabel fasilitas aktif kosong.
- Kegunaan: Mengenalkan fasilitas umum kost di beranda sebelum pengunjung meninjau unit kamar.
- Manfaat & Dampak: Pemakaian komponen Blade `<x-landing.facility-card>` menjaga tampilan kartu konsisten antara halaman beranda dan halaman `/fasilitas`.

#### Baris 166-216: Seksi etalase tipe kamar dan bar filter kategori
```blade
    <!-- SECTION SHOWCASE TIPE KAMAR -->
    <section id="kamar-list" class="max-w-6xl mx-auto px-6 py-20 border-t-4 border-black scroll-mt-24">
        <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight inline-block border-b-4 border-black pb-2">
                TIPE KAMAR KAMI
            </h2>
            <p class="text-black font-bold mt-4 text-sm sm:text-base">Temukan dan pesan unit kamar kost terbaik Anda dari tipe VIP, Deluxe, dan Standar.</p>
        </div>

        <!-- Category Quick Filter Bar -->
        <div class="bg-white border-4 border-black p-6 neo-card-shadow mb-16 flex flex-wrap items-center justify-between gap-6">
            <div class="flex flex-wrap items-center gap-3">
                <button type="button" onclick="filterKategori('all')" id="btn-cat-all" class="filter-btn px-5 py-3 border-4 border-black bg-yellow-400 text-black font-black uppercase tracking-wider text-xs neo-shadow-sm transition-all duration-200">
                    Semua Tipe
                </button>
                <button type="button" onclick="filterKategori('vip')" id="btn-cat-vip" class="filter-btn px-5 py-3 border-4 border-black bg-white text-black font-black uppercase tracking-wider text-xs transition-all duration-200 hover:bg-yellow-100">
                    👑 VIP
                </button>
                <button type="button" onclick="filterKategori('deluxe')" id="btn-cat-deluxe" class="filter-btn px-5 py-3 border-4 border-black bg-white text-black font-black uppercase tracking-wider text-xs transition-all duration-200 hover:bg-yellow-100">
                    ✨ Deluxe
                </button>
                <button type="button" onclick="filterKategori('standar')" id="btn-cat-standar" class="filter-btn px-5 py-3 border-4 border-black bg-white text-black font-black uppercase tracking-wider text-xs transition-all duration-200 hover:bg-yellow-100">
                    🏠 Standar
                </button>
            </div>
            
            <a href="{{ route('landing.kamar') }}" class="font-black text-sm uppercase tracking-wider bg-black text-white px-4 py-2 border-2 border-black hover:bg-yellow-400 hover:text-black transition">
                Buka Halaman Katalog Kamar →
            </a>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
            @forelse($kamarList as $room)
                <x-landing.kamar-card :room="$room" :cleanWa="$waNumber" />
            @empty
                <div class="text-center py-16 border-4 border-black bg-yellow-50 max-w-md mx-auto my-8 neo-card-shadow col-span-full">
                    <span class="text-5xl block mb-4">📭</span>
                    <p class="text-black font-black uppercase text-sm">Saat ini belum ada data kamar yang ditawarkan.</p>
                </div>
            @endforelse
        </div>

        <!-- Room Not Found Banner -->
        <div id="kamar-not-found" class="hidden text-center py-16 border-4 border-black bg-yellow-100 max-w-md mx-auto my-8 neo-card-shadow">
            <span class="text-5xl block mb-4">🔎</span>
            <h4 class="font-black text-black text-xl mb-2 uppercase tracking-tight">Kamar Tidak Ditemukan</h4>
            <p class="text-black font-semibold text-xs px-6 leading-relaxed">
                Maaf, tidak ada kamar kost yang cocok dengan pencarian atau filter kategori Anda. Silakan coba kata kunci lain.
            </p>
        </div>
    </section>
```
- Arti: Seksi daftar unit kamar yang dilengkapi tombol filter kategori cepat, tautan katalog kamar penuh (`landing.kamar`), grid kartu kamar, dan banner `#kamar-not-found` yang awalnya tersembunyi.
- Fungsi: Setiap kamar dirender oleh `<x-landing.kamar-card>` yang menempelkan atribut `data-tipe`, `data-search`, `data-id`, `data-nomor`, dan `data-href` agar bisa dibaca JavaScript di bagian bawah. Kelas `scroll-mt-24` memberi jarak atas saat tombol `#kamar-list` di hero di-klik supaya judul tidak ketutup navbar sticky.
- Kegunaan: Tempat utama pengunjung menelusuri unit kamar VIP, Deluxe, maupun Standar dan mengeklik tombol pesan atau tanya WA.
- Manfaat & Dampak: Di baris 199 terdapat detail menarik: pemanggil mengirim prop `:cleanWa="$waNumber"`, padahal `resources/views/components/landing/kamar-card.blade.php` mendeklarasikan `@props(['room', 'waNumber' => null])`. Karena nama prop tidak cocok, nilai `$waNumber` di dalam kartu jatuh ke fallback `config('reservasi.admin_wa', '')` untuk render awal sebelum diperbarui oleh JS `jalankanCekKetersediaan()`.

#### Baris 218-244: Seksi video room tour YouTube
```blade
    <!-- SECTION ROOM TOUR VIDEO -->
    <section id="room-tour" class="bg-gray-50 py-16 px-4 border-t border-b border-gray-100">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center max-w-6xl mx-auto">
            <div class="flex flex-col items-start">
                <h2 class="text-2xl md:text-3xl font-bold text-gray-800 mb-4">Lihat Langsung Suasana Asri Kost Kami</h2>
                <p class="text-gray-600 leading-relaxed mb-6">Tonton video room tour resmi untuk melihat langsung lingkungan Asri Boarding House yang sejuk, rindang dengan pepohonan, serta layout kamar yang luas (5x4 meter) lengkap dengan AC, kamar mandi dalam, dan fasilitas komunal modern.</p>
                <span class="inline-flex items-center bg-orange-100 text-orange-700 text-xs font-semibold px-3 py-1.5 rounded-full mb-6">⏱ Jumper: Review Asri Boarding House mulai menit 05:04</span>
                @php
                    $waTourText = rawurlencode("Halo Admin Asri Boarding House, saya telah menonton video room tour unit Anda dan tertarik untuk menanyakan ketersediaan unit kamar yang kosong. Terima kasih.");
                @endphp
                <a href="https://wa.me/{{ $waNumber }}?text={{ $waTourText }}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 bg-[#25D366] hover:bg-[#20ba5a] text-black border-4 border-black px-6 py-3 font-black text-sm uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                    ...
                    Tanya Ketersediaan via WhatsApp
                </a>
            </div>
            <div class="flex flex-col items-center w-full">
                <div class="aspect-video w-full border-4 border-black rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] overflow-hidden bg-black mb-3">
                    <iframe class="w-full h-full" src="https://www.youtube.com/embed/VVWGOTl175w?start=304" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
                </div>
                <a href="https://www.youtube.com/watch?v=VVWGOTl175w&t=304s" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-gray-500 hover:text-yellow-600 transition inline-flex items-center gap-1">
                    📺 Video tidak bisa diputar? Tonton langsung di YouTube &rarr;
                </a>
            </div>
        </div>
    </section>
```
- Arti: Seksi dua kolom berisi deskripsi room tour, tombol WhatsApp hijau khusus setelah menonton video, dan pemutar YouTube embed yang langsung melompat ke detik 304 (menit 05:04).
- Fungsi: Menyematkan iframe YouTube statis `VVWGOTl175w?start=304` dalam wadah `aspect-video` serta tautan cadangan ke `youtube.com/watch` jika browser atau ekstensi memblokir embed.
- Kegunaan: Memberikan gambaran visual langsung tentang ukuran kamar dan lingkungan kost tanpa harus survei fisik terlebih dahulu.
- Manfaat & Dampak: Parameter `?start=304` menghemat waktu pengunjung agar langsung melihat segmen Asri Boarding House. Karena ID video ditulis keras (hardcoded) di Blade, mengganti video di masa depan memerlukan perubahan file view atau pemindahan ke tabel `Setting`.

#### Baris 246-322: Seksi galeri asli kost dengan fallback statis
```blade
    <!-- SECTION GALLERY -->
    <section id="gallery" class="max-w-6xl mx-auto px-6 py-20 border-b-4 border-black">
        <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight inline-block border-b-4 border-black pb-2">
                GALERI ASLI KOST 🖼️
            </h2>
            <p class="text-black font-bold mt-4 text-sm sm:text-base">Melihat lebih dekat suasana asli, kebersihan, dan kenyamanan kamar Kost Asri.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            @forelse($galleries->take(3) as $gallery)
                <div class="bg-white border-4 border-black neo-card-shadow overflow-hidden flex flex-col justify-between hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[4px_4px_0px_0px_#000000] transition-all duration-200 group">
                    <div class="h-64 bg-white border-b-4 border-black relative overflow-hidden">
                        <img src="{{ ($gallery->foto && str_starts_with($gallery->foto, 'http')) ? $gallery->foto : asset('storage/' . $gallery->foto) }}" alt="{{ $gallery->judul }}" loading="lazy" class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105">
                    </div>
                    <div class="p-6 bg-white flex-1 flex flex-col justify-between">
                        <div>
                            <h4 class="text-xl font-black uppercase tracking-tight text-black border-b-2 border-black pb-2 mb-3">
                                {{ $gallery->judul }}
                            </h4>
                            <p class="text-gray-700 text-xs font-semibold leading-relaxed">
                                {{ $gallery->deskripsi ?? 'Dokumentasi visual lingkungan Kost Asri Boarding House.' }}
                            </p>
                        </div>
                    </div>
                </div>
            @empty
                <!-- 3 kartu fallback Unsplash: Kamar VIP Eksklusif, Kamar Deluxe Nyaman, Kamar Standar Fungsional -->
                ...
            @endforelse
        </div>

        <div class="text-center mt-12">
            <a href="{{ route('landing.galeri') }}" class="inline-flex items-center gap-2 bg-black text-white border-4 border-black px-6 py-3 font-black text-sm uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                Lihat Semua Galeri Foto →
            </a>
        </div>
    </section>
```
- Arti: Pratinjau maksimal 3 foto galeri di halaman depan beserta tautan menuju halaman galeri penuh (`/galeri`).
- Fungsi: Loop `@forelse($galleries->take(3) as $gallery)` memeriksa apakah kolom `foto` diawali `http` (URL penuh) atau path lokal yang perlu dibungkus `asset('storage/' . $gallery->foto)`, lalu memasang `loading="lazy"`. Jika database `galleries` masih kosong, cabang `@empty` (baris 272-314) menampilkan 3 kartu statis dengan gambar dari Unsplash untuk tipe VIP, Deluxe, dan Standar.
- Kegunaan: Menjaga halaman beranda tetap menarik saat baru dipasang atau sebelum admin sempat mengunggah foto dokumentasi sendiri.
- Manfaat & Dampak: Pembatasan `->take(3)` dan atribut `loading="lazy"` menahan ukuran payload gambar di halaman utama. Jika `$gallery->foto` bernilai `null`, ekspresi fallback akan menghasilkan URL `asset('storage/')` yang tampil rusak, sehingga admin tetap perlu memastikan input foto galeri wajib terisi.

#### Baris 324-363: Seksi alur cara reservasi (4 langkah ringkas)
```blade
    <!-- SECTION ALUR CARA RESERVASI -->
    <section id="cara-booking" class="bg-yellow-400 border-t-4 border-b-4 border-black py-20 px-6">
        <div class="max-w-6xl mx-auto">
            <div class="text-center mb-16">
                <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tighter text-black inline-block border-b-4 border-black pb-2 bg-white px-6 py-2 border-4 border-black neo-btn-shadow">
                    ALUR CARA RESERVASI ⚡
                </h2>
                <p class="text-black font-bold mt-6 text-sm sm:text-base">Proses pemesanan kamar digital mudah, cepat, dan otomatis terintegrasi.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
                <!-- 4 kartu statis: 1 Pilih & Cek, 2 Isi Data Diri, 3 Bayar Instan, 4 Terima Nota -->
                ...
            </div>

            <div class="text-center">
                <a href="{{ route('landing.caraBooking') }}" class="inline-flex items-center gap-2 bg-black text-white border-4 border-black px-6 py-3 font-black text-sm uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                    Baca Panduan Lengkap →
                </a>
            </div>
        </div>
    </section>
```
- Arti: Ringkasan 4 tahapan booking online berlatar kuning terang dengan tombol menuju panduan detail di `route('landing.caraBooking')`.
- Fungsi: Murni markup HTML statis yang merangkum alur pilih kamar, isi data diri, bayar lewat Midtrans Snap, hingga menerima nota PDF dan kode akses.
- Kegunaan: Menjelaskan alur pemesanan secara singkat kepada pengunjung baru sebelum mereka mengeklik halaman panduan lengkap.
- Manfaat & Dampak: Konten statis tanpa query DB membuat bagian ini ringan; bila suatu saat alur pembayaran berubah (misal ganti gateway), teks di blok ini dan di `cara-booking.blade.php` harus ikut disesuaikan manual.

#### Baris 365-421: Seksi testimoni penyewa dan pratinjau FAQ akordeon
```blade
    <!-- SECTION CUSTOMER REVIEWS -->
    <section id="testimoni" class="max-w-6xl mx-auto px-6 py-20 border-b-4 border-black">
        ...
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-12">
            @forelse($reviews->take(3) as $review)
                <x-landing.review-card :review="$review" />
            @empty
                <div class="text-center py-10 bg-yellow-50 border-4 border-black col-span-full max-w-md mx-auto my-4 neo-card-shadow">
                    <span class="text-4xl block mb-3">💬</span>
                    <p class="text-black font-black uppercase text-xs">Belum ada review pelanggan yang ditampilkan.</p>
                </div>
            @endforelse
        </div>

        <div class="text-center">
            <a href="{{ route('landing.testimoni') }}" class="inline-flex items-center gap-2 bg-black text-white border-4 border-black px-6 py-3 font-black text-sm uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                Lihat Semua Ulasan →
            </a>
        </div>
    </section>

    <!-- SECTION FAQ -->
    <section id="faq" class="max-w-6xl mx-auto px-6 py-20 border-b-4 border-black scroll-mt-24">
        ...
        <div class="max-w-4xl mx-auto mb-12">
            @if($faqs->isEmpty())
                <div class="text-center py-10 bg-yellow-50 border-4 border-black col-span-full max-w-md mx-auto my-4 neo-card-shadow">
                    <span class="text-4xl block mb-3">❓</span>
                    <p class="text-black font-black uppercase text-xs">Belum ada FAQ yang ditampilkan.</p>
                </div>
            @else
                <div x-data="{ active: null }" class="space-y-6">
                    @foreach($faqs as $index => $faq)
                        <x-landing.faq-item :index="$index" :pertanyaan="$faq->pertanyaan" :jawaban="$faq->jawaban" />
                    @endforeach
                </div>
            @endif
        </div>

        <div class="text-center">
            <a href="{{ route('landing.faq') }}" class="inline-flex items-center gap-2 bg-yellow-400 text-black border-4 border-black px-6 py-3.5 font-black text-xs sm:text-sm uppercase tracking-wider neo-btn-shadow neo-btn-yellow-interactive">
                Punya pertanyaan lain? Lihat Selengkapnya di Halaman FAQ Kami →
            </a>
        </div>
    </section>
```
- Arti: Dua seksi berurutan yang merender maksimal 3 kartu ulasan (`<x-landing.review-card>`) dan daftar FAQ interaktif (`<x-landing.faq-item>`) yang dikendalikan oleh Alpine.js.
- Fungsi: Meskipun controller mengambil 6 ulasan (`LANDING_REVIEW_LIMIT = 6`), view memotongnya lagi dengan `->take(3)` agar pas dalam satu baris grid 3 kolom. Pada seksi FAQ, pembungkus `x-data="{ active: null }"` menyimpan indeks item yang sedang dibuka sehingga hanya satu jawaban FAQ yang terbuka dalam satu waktu.
- Kegunaan: Membangun kepercayaan lewat ulasan penyewa dan menjawab pertanyaan paling umum langsung di halaman depan.
- Manfaat & Dampak: Pemakaian Alpine.js untuk akordeon membuat interaksi buka-tutup berjalan tanpa menulis event listener JS tambahan. Jika pembungkus `x-data="{ active: null }"` dihapus, seluruh `<x-landing.faq-item>` akan gagal membuka jawaban karena variabel `active` tidak terdefinisi.

#### Baris 423-468: Seksi lokasi Google Maps embed dan style iframe
```blade
    <!-- SECTION MAPS LOCATION -->
    <section class="max-w-6xl mx-auto px-6 py-20">
        <div class="text-center mb-12">
            <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight inline-block border-b-4 border-black pb-2">
                LOKASI KAMI 📍
            </h2>
            <p class="text-black font-bold mt-4 text-sm sm:text-base">Temukan kemudahan akses hunian strategis di Tembalang, Semarang.</p>
        </div>

        <div class="w-full border-4 border-black neo-card-shadow bg-yellow-50 h-[350px] sm:h-[450px] google-maps-container overflow-hidden relative">
            @php
                $mapsEmbed = trim($googleMapsEmbed ?? '');
                $hasValidMap = !empty($mapsEmbed) && str_starts_with(strtolower($mapsEmbed), '<iframe') && str_ends_with(strtolower($mapsEmbed), '</iframe>');
            @endphp
            @if($hasValidMap)
                {!! $mapsEmbed !!}
            @else
                <div class="w-full h-full flex flex-col items-center justify-center bg-yellow-50 p-6 text-center">
                    ...
                    <div class="bg-white border-4 border-black p-3 text-xs font-black text-black max-w-lg mb-6 shadow-[4px_4px_0px_0px_#000000] select-all break-words">
                        {{ $contactAddress }}
                    </div>
                    <a href="https://www.google.com/maps/search/?api=1&query={{ urlencode($contactAddress) }}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 bg-yellow-400 text-black border-4 border-black px-5 py-2.5 font-black text-xs uppercase tracking-wider neo-btn-shadow hover:bg-yellow-300 transition-colors">
                        Buka Petunjuk Arah 🗺️
                    </a>
                </div>
            @endif
        </div>
    </section>

    <style>
        .google-maps-container iframe {
            width: 100% !important;
            height: 100% !important;
            border: 0 !important;
        }
    </style>
```
- Arti: Menampilkan embed peta Google Maps dari pengaturan admin, atau kartu alamat cadangan beserta link pencarian Google Maps apabila embed kosong atau formatnya tidak valid.
- Fungsi: PHP memeriksa apakah `$mapsEmbed` diawali `<iframe` dan diakhiri `</iframe>`, lalu mencetaknya tanpa escaping memakai `{!! $mapsEmbed !!}`. Aturan `<style>` di bawahnya memaksa lebar dan tinggi `iframe` menjadi `100%` dan menghapus border bawaan, menimpa atribut `width`/`height` bawaan Google Maps.
- Kegunaan: Memudahkan pengunjung mengecek posisi kost di Tembalang, Semarang sekaligus memberi fallback informatif saat kode embed belum diisi.
- Manfaat & Dampak: Pengecekan prefix/suffix `<iframe...</iframe>` saja bukan sanitasi HTML penuh. Keamanan baris `{!! $mapsEmbed !!}` bergantung pada validasi sisi server saat admin menyimpan pengaturan `google_maps_embed`, karena string nakal yang tetap diawali `<iframe` dan diakhiri `</iframe>` akan langsung dieksekusi browser.

#### Baris 470-492: State global skrip dan sinkronisasi parameter URL
```javascript
    <script>
        let kategoriAktif = 'all';
        let shouldSyncUrl = false;

        function syncUrlParams() {
            if (!shouldSyncUrl) return;

            const tanggalMasuk = document.getElementById('search-tanggal-masuk').value;
            const durasi = document.getElementById('search-durasi').value;
            const tipeKamar = document.getElementById('search-tipe-select').value;
            const q = document.getElementById('kamar-search-input').value.trim();

            const url = new URL(window.location.href);
            url.searchParams.set('tanggal_masuk', tanggalMasuk);
            url.searchParams.set('durasi', durasi);
            url.searchParams.set('tipe_kamar', tipeKamar);
            if (q) {
                url.searchParams.set('q', q);
            } else {
                url.searchParams.delete('q');
            }
            window.history.replaceState({}, '', url.toString());
        }
```
- Arti: Menyimpan status kategori aktif serta fungsi untuk memperbarui query string di address bar browser tanpa memuat ulang halaman.
- Fungsi: `syncUrlParams()` hanya berjalan ketika flag `shouldSyncUrl` sudah bernilai `true` (yaitu setelah user berinteraksi atau membuka halaman yang memang sudah membawa query string). Nilai 4 input ditulis ke objek `URL.searchParams`, parameter `q` dihapus bila kosong, lalu URL diperbarui lewat `window.history.replaceState()`.
- Kegunaan: Membuat hasil pencarian dan filter bisa disalin, dibagikan, atau bertahan saat user menekan tombol refresh.
- Manfaat & Dampak: Flag `shouldSyncUrl` mencegah URL bersih `/` langsung berubah penuh parameter begitu halaman pertama kali dibuka. Pemakaian `replaceState` (bukan `pushState`) menjaga tombol Back browser tidak penuh riwayat setiap kali user mengetik satu huruf.

#### Baris 494-545: Filter kategori tombol dan filter DOM live search
```javascript
        function filterKategori(kategori) {
            kategoriAktif = kategori;
            shouldSyncUrl = true;

            const selectEl = document.getElementById('search-tipe-select');
            if (selectEl) { selectEl.value = kategori; }

            const buttons = document.querySelectorAll('.filter-btn');
            buttons.forEach(btn => {
                btn.classList.remove('bg-yellow-400', 'neo-shadow-sm');
                btn.classList.add('bg-white', 'hover:bg-yellow-100');
            });

            const activeBtn = document.getElementById('btn-cat-' + kategori);
            if (activeBtn) {
                activeBtn.classList.remove('bg-white', 'hover:bg-yellow-100');
                activeBtn.classList.add('bg-yellow-400', 'neo-shadow-sm');
            }

            jalankanFilter();
            syncUrlParams();
        }

        function jalankanFilter() {
            const query = document.getElementById('kamar-search-input').value.trim().toLowerCase();
            let totalVisible = 0;

            const cards = document.querySelectorAll('.kamar-card');
            cards.forEach(card => {
                const cardTipe = card.getAttribute('data-tipe');
                const searchData = card.getAttribute('data-search') || '';

                const matchesKategori = (kategoriAktif === 'all' || cardTipe === kategoriAktif);
                const matchesQuery = (!query || searchData.includes(query));

                if (matchesKategori && matchesQuery) {
                    card.style.display = 'flex';
                    totalVisible++;
                } else {
                    card.style.display = 'none';
                }
            });

            const notFoundBanner = document.getElementById('kamar-not-found');
            if (totalVisible === 0) {
                notFoundBanner.classList.remove('hidden');
            } else {
                notFoundBanner.classList.add('hidden');
            }

            syncUrlParams();
        }
```
- Arti: Dua fungsi sisi klien untuk menyinkronkan pilihan kategori (dropdown dan tombol) serta menyembunyikan atau menampilkan kartu `.kamar-card` yang cocok.
- Fungsi: `filterKategori()` memperbarui `kategoriAktif`, menyamakan nilai `<select id="search-tipe-select">`, mengganti warna latar kuning ke tombol `#btn-cat-<kategori>`, lalu memanggil `jalankanFilter()`. Di dalam `jalankanFilter()`, setiap `.kamar-card` dicek atribut `data-tipe` dan `data-search`-nya (yang dibentuk `kamar-card.blade.php` dari nomor, tipe, deskripsi, luas, harga, dan fasilitas). Bila tidak ada kartu yang lolos (`totalVisible === 0`), banner `#kamar-not-found` dimunculkan.
- Kegunaan: Memberikan penyaringan kamar instan di beranda tanpa membebani server dengan request baru untuk setiap ketikan huruf.
- Manfaat & Dampak: Kartu ditampilkan kembali dengan `card.style.display = 'flex'` sesuai kelas `flex flex-col` bawaan `kamar-card`. Jika kelak layout kartu diubah menjadi `grid`, hardcoded `'flex'` di baris 530 perlu diganti ke `''` agar tidak merusak tata letak.

#### Baris 547-565: Variabel nomor WhatsApp dan pembaruan link tombol pesan
```javascript
        const waOwnerNum = @json($waNumber);

        function updatePesanLinks() {
            const tanggalMasukEl = document.getElementById('search-tanggal-masuk');
            const durasiEl = document.getElementById('search-durasi');
            if (!tanggalMasukEl || !durasiEl) return;

            const tanggalMasuk = tanggalMasukEl.value;
            const durasi = durasiEl.value;
            
            const links = document.querySelectorAll('.kamar-action-btn');
            links.forEach(link => {
                if (link.textContent.includes('Pesan Unit')) {
                    const card = link.closest('.kamar-card');
                    const roomHref = card ? card.getAttribute('data-href') : link.getAttribute('href').split('?')[0];
                    link.setAttribute('href', roomHref + '?tanggal_mulai=' + encodeURIComponent(tanggalMasuk) + '&durasi=' + encodeURIComponent(durasi));
                }
            });
        }
```
- Arti: Menyuntikkan nomor WA admin ke JavaScript lewat `@json` serta menempelkan tanggal masuk dan durasi ke tautan tombol "Pesan Unit".
- Fungsi: Setiap `.kamar-action-btn` yang teksnya memuat `'Pesan Unit'` diperbarui atribut `href`-nya menjadi URL detail kamar ditambah `?tanggal_mulai=...&durasi=...` menggunakan `encodeURIComponent`.
- Kegunaan: Membawa pilihan tanggal dan durasi yang sudah diisi pengunjung di beranda ke halaman detail kamar (`landing/show.blade.php`) sehingga user tidak perlu mengetik ulang.
- Manfaat & Dampak: Direktif `@json($waNumber)` mengamankan penyisipan nilai PHP ke literal JS. Penentuan apakah tombol berupa link booking dilakukan lewat pencocokan teks `link.textContent.includes('Pesan Unit')`; bila label tombol diubah di kemudian hari, cek ini perlu ikut diperbarui.

#### Baris 567-633: Permintaan AJAX cek ketersediaan dengan AbortController dan CSRF
```javascript
        let checkAvailabilityAbortController = null;

        function jalankanCekKetersediaan() {
            const tanggalMasukEl = document.getElementById('search-tanggal-masuk');
            const durasiEl = document.getElementById('search-durasi');
            if (!tanggalMasukEl || !durasiEl) return;

            const tanggalMasuk = tanggalMasukEl.value;
            const durasi = durasiEl.value;
            
            updatePesanLinks();
            syncUrlParams();

            if (checkAvailabilityAbortController) {
                checkAvailabilityAbortController.abort();
            }
            checkAvailabilityAbortController = new AbortController();

            const cards = document.querySelectorAll('.kamar-card');
            cards.forEach(card => {
                const badgeContainer = card.querySelector('.status-badge-container');
                const actionBtn = card.querySelector('.kamar-action-btn');

                if (badgeContainer) {
                    badgeContainer.innerHTML = `
                        <span class="absolute top-4 right-4 bg-gray-200 text-black text-[10px] font-black px-3 py-1.5 border-2 border-black tracking-wider shadow-[2px_2px_0px_0px_#000000] animate-pulse">
                            ⏳ Memeriksa...
                        </span>
                    `;
                }
                if (actionBtn) {
                    actionBtn.classList.add('opacity-50', 'pointer-events-none');
                    actionBtn.innerText = 'Checking...';
                }
            });

            let csrfToken = "";
            const tokenEl = document.querySelector('input[name="_token"]');
            if (tokenEl) {
                csrfToken = tokenEl.value;
            } else {
                const metaToken = document.querySelector('meta[name="csrf-token"]');
                if (metaToken) {
                    csrfToken = metaToken.getAttribute('content');
                }
            }

            fetch('{{ route('landing.cekKetersediaan') }}', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'X-CSRF-TOKEN': csrfToken,
                    'Accept': 'application/json'
                },
                body: JSON.stringify({
                    tanggal_masuk: tanggalMasuk,
                    durasi: durasi
                }),
                signal: checkAvailabilityAbortController.signal
            })
            .then(async response => {
                const data = await response.json().catch(() => null);
                if (!response.ok || !data) {
                    throw new Error((data && data.message) ? data.message : `Gagal mengecek ketersediaan kamar (HTTP ${response.status}).`);
                }
                return data;
            })
```
- Arti: Mengirim request POST asinkron ke `LandingController::cekKetersediaan` setiap kali tanggal masuk atau durasi berubah, sembari menampilkan state loading di semua kartu kamar.
- Fungsi: Jika ada request pengecekan sebelumnya yang belum selesai, `checkAvailabilityAbortController.abort()` langsung membatalkannya sebelum membuat `AbortController` baru. Semua badge status diubah menjadi "Memeriksa..." dan tombol aksi dinonaktifkan sementara (`pointer-events-none`). Token CSRF diambil dari input `_token` atau `<meta name="csrf-token">` milik `layouts.landing`. Jika respons non-2xx atau JSON rusak, error dilempar ke blok `.catch()`.
- Kegunaan: Memverifikasi secara aktual apakah tiap kamar beririsan dengan jadwal reservasi aktif atau penyewa aktif di rentang tanggal yang dipilih pengunjung.
- Manfaat & Dampak: Pemakaian `AbortController` mencegah race condition ketika respons request lama tiba lebih belakangan daripada request terbaru dan menimpa status kamar dengan data basi.

#### Baris 634-712: Pembaruan badge dan tombol per kamar serta pemulihan error
```javascript
            .then(data => {
                const errorContainer = document.getElementById('search-error-container');
                if (errorContainer) {
                    errorContainer.classList.add('hidden');
                }
                if (data.success && data.availability) {
                    const cards = document.querySelectorAll('.kamar-card');
                    cards.forEach(card => {
                        const roomId = card.getAttribute('data-id');
                        const nomorKamar = card.getAttribute('data-nomor');
                        if (!roomId || !data.availability[roomId]) return;

                        const availData = data.availability[roomId];
                        const badgeContainer = card.querySelector('.status-badge-container');
                        const actionBtn = card.querySelector('.kamar-action-btn');

                        if (actionBtn) {
                            actionBtn.classList.remove('opacity-50', 'pointer-events-none');
                        }

                        if (availData.is_available) {
                            if (badgeContainer) {
                                badgeContainer.innerHTML = `
                                    <span class="absolute top-4 right-4 bg-yellow-400 text-black text-[10px] font-black px-3 py-1.5 border-2 border-black tracking-wider shadow-[2px_2px_0px_0px_#000000]">
                                        ✓ Tersedia
                                    </span>
                                `;
                            }
                            if (actionBtn) {
                                const roomHref = card.getAttribute('data-href');
                                actionBtn.href = `${roomHref}?tanggal_mulai=${encodeURIComponent(tanggalMasuk)}&durasi=${encodeURIComponent(durasi)}`;
                                actionBtn.className = "px-5 py-3.5 min-h-[44px] inline-flex items-center justify-center bg-black hover:bg-yellow-400 hover:text-black text-white text-xs font-black border-2 border-black uppercase tracking-wider text-center transition-colors neo-btn-shadow neo-btn-interactive kamar-action-btn";
                                actionBtn.innerHTML = "Pesan Unit →";
                                actionBtn.removeAttribute('target');
                                actionBtn.removeAttribute('rel');
                            }
                        } else {
                            if (badgeContainer) {
                                badgeContainer.innerHTML = `
                                    <span class="absolute top-4 right-4 bg-black text-white text-[10px] font-black px-3 py-1.5 border-2 border-white tracking-wider shadow-[2px_2px_0px_0px_rgba(255,255,255,0.2)]">
                                        TERISI
                                    </span>
                                `;
                            }
                            if (actionBtn) {
                                const waMsg = `Halo Admin Asri Boarding House, saya melihat Kamar ${nomorKamar} saat ini sedang terisi. Apakah saya bisa mendapatkan informasi mengenai perkiraan ketersediaan berikutnya atau masuk daftar tunggu? Terima kasih.`;
                                actionBtn.href = `https://wa.me/${encodeURIComponent(waOwnerNum)}?text=${encodeURIComponent(waMsg)}`;
                                actionBtn.className = "px-5 py-3.5 min-h-[44px] inline-flex items-center justify-center bg-[#25D366] hover:bg-black hover:text-[#25D366] text-black text-xs font-black border-2 border-black uppercase tracking-wider text-center transition-colors neo-btn-shadow neo-btn-interactive kamar-action-btn";
                                actionBtn.innerHTML = "Tanya Ketersediaan via WA 💬";
                                actionBtn.setAttribute('target', '_blank');
                                actionBtn.setAttribute('rel', 'noopener noreferrer');
                            }
                        }
                    });
                }
            })
            .catch(error => {
                if (error.name === 'AbortError') return;
                console.error('Error checking availability:', error);
                
                const cards = document.querySelectorAll('.kamar-card');
                cards.forEach(card => {
                    const actionBtn = card.querySelector('.kamar-action-btn');
                    if (actionBtn) {
                        actionBtn.classList.remove('opacity-50', 'pointer-events-none');
                        if (actionBtn.innerHTML === 'Checking...') {
                            actionBtn.innerHTML = 'Detail Kamar →';
                        }
                    }
                });

                const errorContainer = document.getElementById('search-error-container');
                const errorMessage = document.getElementById('search-error-message');
                if (errorContainer && errorMessage) {
                    errorContainer.classList.remove('hidden');
                    errorMessage.textContent = error.message || 'Gagal mengecek ketersediaan kamar.';
                }
            });
        }
```
- Arti: Memetakan hasil JSON `data.availability` ke masing-masing kartu kamar, lalu menyediakan jalur pemulihan jika jaringan putus atau validasi server gagal.
- Fungsi: Untuk tiap kamar, skrip membaca `data-id` dan `data-nomor`. Jika `is_available` bernilai `true`, badge diset kuning "Tersedia", tombol mengarah ke halaman detail lengkap dengan query tanggal dan durasi, serta atribut `target`/`rel` dihapus. Jika `false`, badge menjadi hitam "TERISI" dan tombol berubah hijau mengarah ke WhatsApp admin dengan pesan ter-encode. Di blok `.catch()`, `AbortError` diabaikan agar pembatalan yang disengaja tidak memunculkan pesan error; untuk error nyata, tombol dibuka kembali dan pesan ditaruh lewat `errorMessage.textContent` (aman dari XSS).
- Kegunaan: Mengubah status kartu kamar secara dinamis sesuai rentang tanggal pilihan pengunjung, termasuk mengalihkan kamar yang terisi ke jalur daftar tunggu via WA.
- Manfaat & Dampak: Pemakaian `textContent` untuk `errorMessage` mencegah injeksi HTML bila pesan error dari server memuat karakter khusus. Perlu diperhatikan bahwa ketika error terjadi, badge `.status-badge-container` masih tertinggal bertuliskan "Memeriksa..." karena hanya `actionBtn` yang dipulihkan di blok `.catch()`.

#### Baris 714-786: Debounce 300ms dan inisialisasi saat DOMContentLoaded
```javascript
        let debounceTimeout = null;
        function debouncedCekKetersediaan() {
            if (debounceTimeout) {
                clearTimeout(debounceTimeout);
            }
            debounceTimeout = setTimeout(jalankanCekKetersediaan, 300);
        }

        document.addEventListener('DOMContentLoaded', function() {
            const tanggalInput = document.getElementById('search-tanggal-masuk');
            const durasiInput = document.getElementById('search-durasi');
            const selectEl = document.getElementById('search-tipe-select');
            const qInput = document.getElementById('kamar-search-input');

            if (window.location.search) {
                shouldSyncUrl = true;
            }

            if (tanggalInput) {
                tanggalInput.addEventListener('change', function() {
                    shouldSyncUrl = true;
                    debouncedCekKetersediaan();
                });
            }
            if (durasiInput) {
                durasiInput.addEventListener('input', function() {
                    shouldSyncUrl = true;
                    debouncedCekKetersediaan();
                });
            }
            if (selectEl) {
                selectEl.addEventListener('change', function() {
                    shouldSyncUrl = true;
                    filterKategori(selectEl.value);
                });
            }
            if (qInput) {
                qInput.addEventListener('input', function() {
                    shouldSyncUrl = true;
                    jalankanFilter();
                });
            }

            const urlParams = new URLSearchParams(window.location.search);
            const tipeKamar = urlParams.get('tipe_kamar');
            const q = urlParams.get('q');
            
            if (tipeKamar) {
                kategoriAktif = tipeKamar;
                if (selectEl) { selectEl.value = tipeKamar; }
                
                const buttons = document.querySelectorAll('.filter-btn');
                buttons.forEach(btn => {
                    btn.classList.remove('bg-yellow-400', 'neo-shadow-sm');
                    btn.classList.add('bg-white', 'hover:bg-yellow-100');
                });
                const activeBtn = document.getElementById('btn-cat-' + tipeKamar);
                if (activeBtn) {
                    activeBtn.classList.remove('bg-white', 'hover:bg-yellow-100');
                    activeBtn.classList.add('bg-yellow-400', 'neo-shadow-sm');
                }
            }
            if (q) {
                if (qInput) { qInput.value = q; }
            }

            jalankanFilter();
            jalankanCekKetersediaan();
        });
    </script>

</div>
@endsection
```
- Arti: Membungkus cek ketersediaan dengan jeda 300ms (debounce), lalu mengikat event input, membaca parameter URL awal, dan menjalankan filter serta cek ketersediaan pertama kali saat DOM siap.
- Fungsi: `debouncedCekKetersediaan()` menunda panggilan AJAX 300ms supaya ketikan cepat pada input durasi tidak membanjiri server. Saat `DOMContentLoaded`, jika URL memiliki query string maka `shouldSyncUrl` diaktifkan, nilai `tipe_kamar` dan `q` dihidrasi ke state UI dan tombol aktif, lalu `jalankanFilter()` dan `jalankanCekKetersediaan()` langsung dieksekusi.
- Kegunaan: Menjamin halaman yang dibuka dari tautan berparameter (misal `/?tipe_kamar=vip&durasi=3`) langsung menampilkan kartu terfilter dan status ketersediaan yang sesuai tanggal saat ini.
- Manfaat & Dampak: Karena `#search-tipe-select` dan `#kamar-search-input` sudah punya atribut inline `onchange`/`oninput` di baris 119 dan 132, pemasangan `addEventListener` di baris 744-755 membuat `filterKategori()` dan `jalankanFilter()` terpanggil dua kali setiap kali nilai berubah. Tidak sampai merusak hasil, tetapi mubazir dan lebih bersih bila salah satu jalur event dihapus.

**Catatan Baris Kritis**
- Baris 199: Prop yang dikirim ke `<x-landing.kamar-card>` bernama `:cleanWa="$waNumber"`, sedangkan komponen tersebut hanya menerima prop `waNumber`. Akibatnya, nomor WA hasil pengaturan admin tidak masuk ke kartu saat render awal sebelum AJAX selesai.
- Baris 435-438: `{!! $mapsEmbed !!}` mencetak HTML mentah ke halaman publik dengan validasi ringan `str_starts_with('<iframe')` dan `str_ends_with('</iframe>')`. Jika validasi backend pada pengaturan `google_maps_embed` bocor atau akun admin dikompromikan, titik ini bisa menjadi celah Stored XSS.
- Baris 614-626: Endpoint `POST /cek-ketersediaan` mengandalkan header `X-CSRF-TOKEN`. Jika tab dibiarkan terbuka melewati masa sesi, request akan ditolak dengan HTTP 419 dan memicu banner error di form pencarian.
- Baris 694-703: Saat AJAX `cekKetersediaan` gagal, tombol aksi dipulihkan dari `Checking...`, tetapi badge `.status-badge-container` masih menampilkan `⏳ Memeriksa...` sampai pengguna mencoba ulang.

## `resources/views/landing/kamar-list.blade.php` (95 baris)

**Konteks File**
Halaman ini menyajikan katalog kamar lengkap dengan paginasi sisi server pada rute `GET /kamar` (`landing.kamar`) yang dikelola `LandingController::kamarList()`. Berbeda dari halaman beranda yang memuat semua unit lalu memfilternya di DOM browser, halaman ini menerima instance `LengthAwarePaginator` dalam `$kamarList` yang sudah disaring melalui query database (12 unit per halaman) berdasarkan parameter `tipe_kamar` dan `q`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Layout, tombol kembali, dan header katalog
```blade
@extends('layouts.landing')

@section('title', 'Katalog Kamar - ' . $logoText)

@section('content')
<div class="bg-white min-h-screen antialiased text-black">
    
    <!-- CONTENT -->
    <section class="max-w-6xl mx-auto px-6 py-20">
        <!-- Back Button -->
        <a href="{{ route('landing.index') }}" class="inline-flex items-center gap-2 bg-white text-black border-4 border-black px-4 py-2 font-black text-xs uppercase tracking-wider neo-btn-shadow neo-btn-interactive mb-10">
            ← Kembali ke Beranda
        </a>

        <div class="text-center mb-16">
            <h1 id="page-heading-kamar-list" class="text-4xl sm:text-6xl font-black uppercase tracking-tighter text-black inline-block border-b-4 border-black pb-2 bg-yellow-400 px-6 py-2 border-4 border-black neo-btn-shadow">
                KATALOG UNIT KAMAR 🏠
            </h1>
            <p class="text-black font-bold mt-6 text-sm sm:text-base max-w-xl mx-auto">Cari dan pilih tipe kamar kost impian Anda sesuai dengan keinginan dan kebutuhan harian.</p>
        </div>
```
- Arti: Menggunakan layout `layouts.landing`, mengatur judul tab browser, serta menampilkan tombol pulang ke beranda dan judul besar halaman katalog.
- Fungsi: Tautan kembali memakai helper `route('landing.index')`, sementara `$logoText` disuntikkan dari `LayoutSettingComposer`.
- Kegunaan: Memberi navigasi dan identitas halaman yang konsisten dengan tampilan neo-brutalist di seluruh portal publik.
- Manfaat & Dampak: Atribut `id="page-heading-kamar-list"` memudahkan target pengujian E2E/browser atau anchor halaman.

#### Baris 22-43: Bar filter kategori dan kolom pencarian kata kunci
```blade
        <!-- Interactive Category Quick Filter Bar -->
        <div class="bg-white border-4 border-black p-6 neo-card-shadow mb-16 flex flex-col md:flex-row items-center justify-between gap-6">
            <div class="flex flex-wrap items-center gap-3 w-full md:w-auto">
                <button type="button" onclick="filterKategori('all')" id="btn-cat-all" class="filter-btn px-5 py-3 border-4 border-black {{ request('tipe_kamar', 'all') === 'all' ? 'bg-yellow-400 text-black neo-shadow-sm' : 'bg-white text-black hover:bg-yellow-100' }} font-black uppercase tracking-wider text-xs transition-all duration-200">
                    Semua Tipe
                </button>
                <button type="button" onclick="filterKategori('vip')" id="btn-cat-vip" class="filter-btn px-5 py-3 border-4 border-black {{ request('tipe_kamar') === 'vip' ? 'bg-yellow-400 text-black neo-shadow-sm' : 'bg-white text-black hover:bg-yellow-100' }} font-black uppercase tracking-wider text-xs transition-all duration-200">
                    👑 VIP
                </button>
                <button type="button" onclick="filterKategori('deluxe')" id="btn-cat-deluxe" class="filter-btn px-5 py-3 border-4 border-black {{ request('tipe_kamar') === 'deluxe' ? 'bg-yellow-400 text-black neo-shadow-sm' : 'bg-white text-black hover:bg-yellow-100' }} font-black uppercase tracking-wider text-xs transition-all duration-200">
                    ✨ Deluxe
                </button>
                <button type="button" onclick="filterKategori('standar')" id="btn-cat-standar" class="filter-btn px-5 py-3 border-4 border-black {{ request('tipe_kamar') === 'standar' ? 'bg-yellow-400 text-black neo-shadow-sm' : 'bg-white text-black hover:bg-yellow-100' }} font-black uppercase tracking-wider text-xs transition-all duration-200">
                    🏠 Standar
                </button>
            </div>
            
            <div class="relative w-full md:w-80">
                <input type="text" id="kamar-search-input" oninput="jalankanFilter()" value="{{ request('q') }}" placeholder="Cari nomor kamar..."
                       class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black placeholder-gray-500">
            </div>
        </div>
```
- Arti: Bar berisi 4 tombol filter tipe kamar (`all`, `vip`, `deluxe`, `standar`) di sisi kiri dan input pencarian teks di sisi kanan.
- Fungsi: Blade mengevaluasi `request('tipe_kamar', 'all')` saat render server untuk mewarnai tombol aktif dengan `bg-yellow-400`, lalu mengisi nilai input pencarian dari `request('q')`. Setiap klik tombol memanggil `filterKategori(...)` dan ketikan memicu `jalankanFilter()`.
- Kegunaan: Membantu calon penyewa menyaring katalog yang memiliki banyak halaman tanpa harus menelusuri satu per satu.
- Manfaat & Dampak: Karena highlight tombol ditentukan dari server langsung saat render HTML, halaman tidak berkedip (flash of unstyled state) ketika dimuat ulang dengan filter aktif.

#### Baris 45-73: Grid daftar kamar, paginasi server-side, dan banner kosong
```blade
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
            @forelse($kamarList as $room)
                <x-landing.kamar-card :room="$room" :cleanWa="$waNumber" />
            @empty
                <div class="text-center py-16 border-4 border-black bg-yellow-50 max-w-md mx-auto my-8 neo-card-shadow col-span-full">
                    <span class="text-5xl block mb-4">📭</span>
                    <p class="text-black font-black uppercase text-sm">Saat ini belum ada data kamar yang ditawarkan.</p>
                </div>
            @endforelse
        </div>

        <!-- Server-side Pagination Links -->
        @if($kamarList->hasPages())
            <div class="mt-16 bg-white border-4 border-black p-6 neo-card-shadow flex justify-center">
                {{ $kamarList->links() }}
            </div>
        @endif

        <!-- Room Not Found Banner -->
        <div id="kamar-not-found" class="{{ $kamarList->isEmpty() ? '' : 'hidden' }} text-center py-16 border-4 border-black bg-yellow-100 max-w-md mx-auto my-8 neo-card-shadow">
            <span class="text-5xl block mb-4">🔎</span>
            <h4 class="font-black text-black text-xl mb-2 uppercase tracking-tight">Kamar Tidak Ditemukan</h4>
            <p class="text-black font-semibold text-xs px-6 leading-relaxed">
                Maaf, tidak ada kamar kost yang cocok dengan pencarian atau filter kategori Anda. Silakan coba kata kunci lain.
            </p>
        </div>
    </section>

</div>
```
- Arti: Merender kartu kamar dari paginator `$kamarList`, menampilkan tautan halaman jika total data melampaui satu halaman, serta menyediakan kotak "Kamar Tidak Ditemukan".
- Fungsi: `{{ $kamarList->links() }}` menghasilkan navigasi halaman yang sudah mempertahankan query filter berkat `->withQueryString()` di controller. Perhatikan kondisi di baris 48-52 dan baris 64: ketika `$kamarList` kosong (misal hasil pencarian tidak cocok), blok `@empty` dan blok `#kamar-not-found` sama-sama tampil bersamaan.
- Kegunaan: Memecah daftar unit kost dalam potongan 12 item per halaman agar waktu muat halaman tetap ringan saat jumlah kamar bertambah banyak.
- Manfaat & Dampak: Seperti di `landing/index.blade.php`, baris 47 masih mengirim `:cleanWa="$waNumber"` ke `<x-landing.kamar-card>` yang sebetulnya mengharapkan prop `:waNumber`. Selain itu, tampilan ganda ketika pencarian kosong bisa dirapikan dengan menghapus salah satu blok empty state.

#### Baris 75-95: Skrip filter berbasis query string dan debounce 400ms
```javascript
<script>
    function filterKategori(kategori) {
        const urlParams = new URLSearchParams(window.location.search);
        urlParams.set('tipe_kamar', kategori);
        urlParams.set('page', 1);
        window.location.search = urlParams.toString();
    }

    let searchTimeout = null;
    function jalankanFilter() {
        if (searchTimeout) clearTimeout(searchTimeout);
        searchTimeout = setTimeout(() => {
            const query = document.getElementById('kamar-search-input').value.trim();
            const urlParams = new URLSearchParams(window.location.search);
            urlParams.set('q', query);
            urlParams.set('page', 1);
            window.location.search = urlParams.toString();
        }, 400);
    }
</script>
@endsection
```
- Arti: Mengubah query string URL lalu mengarahkan browser memuat ulang halaman katalog agar server melakukan filter ulang di database.
- Fungsi: `filterKategori()` segera menyetel `tipe_kamar` dan me-reset `page` ke `1`, lalu menugaskan `window.location.search` yang memicu GET request baru. `jalankanFilter()` menunda 400ms melalui `setTimeout` agar halaman tidak terus reload di tengah ketikan pengguna.
- Kegunaan: Memastikan pencarian dan filter kategori tetap akurat lintas semua halaman paginasi, bukan hanya menyaring 12 kamar yang kebetulan ada di halaman aktif.
- Manfaat & Dampak: Reset `urlParams.set('page', 1)` menghindari halaman kosong ketika user sedang berada di halaman 3 lalu memilih filter yang hanya memiliki 1 halaman hasil. Kekurangannya, reload penuh saat mengetik membuat fokus kursor di input pencarian hilang sesudah halaman dimuat ulang.

**Catatan Baris Kritis**
- Baris 47: Prop `:cleanWa="$waNumber"` tidak dikenali `@props` milik `<x-landing.kamar-card>` (yang memakai `waNumber`), sehingga nomor WA di kartu kamar yang terisi jatuh ke `config('reservasi.admin_wa')`.
- Baris 48-52 dan 64-70: Saat `$kamarList->isEmpty()` bernilai `true`, kedua banner kosong ("belum ada data kamar" dan "Kamar Tidak Ditemukan") ikut tercetak sekaligus pada layar.
- Baris 79 dan 90: Reset `page=1` wajib dipertahankan agar navigasi filter tidak terjebak di nomor halaman yang sudah keluar batas hasil.

## `resources/views/landing/show.blade.php` (557 baris)

**Konteks File**
File ini menampilkan halaman detail satu unit kamar pada rute `GET /kamar/{kamar}` (`landing.show`) dari `LandingController::showKamar()`. Selain menampilkan foto, spesifikasi, fasilitas unit, dan kartu paket promo (`$kamar->promo_packages`), file ini memuat panel kanan sticky untuk simulasi harga real-time ke `POST /kamar/{kamar}/hitung-harga` (`landing.hitungHarga`) dan formulir pembuatan reservasi `POST /penyewa/reservasi` (`penyewa.reservasi.store`) yang bercabang sesuai status kamar serta peran pengguna (tamu, penyewa, atau admin).

### Bedah Per Baris / Blok Kode

#### Baris 1-33: Layout, kustomisasi pesan WA layout, tombol kembali, dan kotak flash/validasi
```blade
@extends('layouts.landing')

@section('title', 'Detail Kamar ' . $kamar->nomor_kamar)

@section('wa_custom_message', "Halo Admin Asri Boarding House, saya tertarik dengan Kamar #" . $kamar->nomor_kamar . " (Tipe " . ucfirst($kamar->tipe) . "). Apakah masih tersedia?")

@section('content')
<div class="bg-white min-h-screen py-12 px-6 antialiased text-black">
    <div class="max-w-7xl mx-auto">
        <!-- Back Button in Neo-Brutalism style -->
        <a href="{{ route('landing.index') }}" class="inline-flex items-center gap-2 bg-white text-black border-4 border-black px-5 py-2.5 font-black text-xs sm:text-sm uppercase tracking-wider neo-btn-shadow neo-btn-interactive transition-all duration-200 mb-8">
            ← Kembali ke Beranda
        </a>

        @if ($errors->any())
            <div class="mb-8 p-4 bg-yellow-100 border-4 border-black text-black neo-btn-shadow" id="alertError">
                <div class="font-black uppercase tracking-wider text-xs flex items-center gap-1.5 mb-2">
                    ⚠️ Terjadi kesalahan validasi:
                </div>
                <ul class="list-disc pl-5 space-y-1 text-xs font-bold">
                    @foreach ($errors->all() as $error)
                        <li>{{ $error }}</li>
                    @endforeach
                </ul>
            </div>
        @endif

        @if (session('success'))
            <div class="mb-8 p-4 bg-yellow-400 border-4 border-black text-black font-black uppercase tracking-wider text-sm neo-btn-shadow">
                ✅ {{ session('success') }}
            </div>
        @endif
```
- Arti: Menyiapkan judul halaman spesifik per kamar, menyuntikkan pesan WhatsApp kustom ke tombol WA mengambang di layout, serta menampilkan daftar error validasi atau pesan sukses sesi.
- Fungsi: `@section('wa_custom_message', ...)` dibaca oleh `@yield('wa_custom_message')` pada `layouts.landing` agar pesan otomatis langsung menyebut nomor dan tipe kamar yang sedang dibuka. Jika `ReservasiController::store()` me-redirect balik dengan `withErrors(...)` (misalnya tanggal bentrok), blok `#alertError` merender seluruh pesan kesalahan.
- Kegunaan: Memberi konteks kamar yang jelas saat pengunjung bertanya lewat tombol WA global sekaligus menampilkan umpan balik validasi form booking.
- Manfaat & Dampak: Seluruh output error dan flash memakai `{{ }}` yang ter-escape otomatis. Tanpa blok `@if ($errors->any())`, penyewa tidak akan tahu kenapa tombol submit reservasi mengembalikan mereka ke halaman detail.

#### Baris 34-98: Kolom kiri foto kamar, spesifikasi, deskripsi, dan fasilitas unit
```blade
        <!-- Layout 2 Kolom -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-10">
            
            <!-- Kolom Kiri: Galeri Foto & Daftar Fasilitas -->
            <div class="lg:col-span-2 space-y-10">
                <!-- Galeri Foto Kamar -->
                <div class="bg-white border-4 border-black p-6 neo-card-shadow">
                    <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
                        <h1 id="page-heading-detail-kamar" class="text-3xl sm:text-4xl font-black text-black dark:text-white uppercase tracking-tight">
                            Kamar {{ $kamar->nomor_kamar }}
                        </h1>
                        @if($kamar->status === 'tersedia')
                            <span class="bg-yellow-400 text-black text-xs font-black px-3 py-1.5 border-2 border-black uppercase tracking-wider neo-shadow-sm">
                                ✓ Tersedia
                            </span>
                        @else
                            <span class="bg-red-500 text-white text-xs font-black px-3 py-1.5 border-2 border-black uppercase tracking-wider neo-shadow-sm">
                                🔒 Terisi
                            </span>
                        @endif
                    </div>
                    
                    <div class="border-4 border-black overflow-hidden h-[300px] sm:h-[450px] bg-yellow-50 relative">
                        <img src="{{ $kamar->foto_url }}" alt="Foto Kamar {{ $kamar->nomor_kamar }}" loading="lazy" class="w-full h-full object-cover">
                    </div>
                </div>

                <!-- Detail & Fasilitas -->
                <div class="bg-white border-4 border-black p-6 neo-card-shadow">
                    <h2 class="text-xl sm:text-2xl font-black text-black uppercase tracking-tight mb-6">Spesifikasi & Fasilitas Kamar</h2>
                    
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                        <div class="border-4 border-black bg-white p-4 neo-shadow-sm">
                            <span class="text-gray-500 block text-[10px] font-black uppercase tracking-wider">Tipe Kamar</span>
                            <span class="font-black text-black text-base uppercase tracking-tight">{{ $kamar->tipe }}</span>
                        </div>
                        <div class="border-4 border-black bg-white p-4 neo-shadow-sm">
                            <span class="text-gray-500 block text-[10px] font-black uppercase tracking-wider">Lantai Unit</span>
                            <span class="font-black text-black text-base uppercase tracking-tight">Lantai {{ $kamar->lantai }}</span>
                        </div>
                        <div class="border-4 border-black bg-white p-4 neo-shadow-sm">
                            <span class="text-gray-500 block text-[10px] font-black uppercase tracking-wider">Luas Kamar</span>
                            <span class="font-black text-black text-base uppercase tracking-tight">{{ $kamar->luas_m2 }} m²</span>
                        </div>
                    </div>

                    <h3 class="font-black text-black uppercase tracking-tight text-base mb-3">Deskripsi Kamar</h3>
                    <p class="text-gray-800 text-sm leading-relaxed mb-8 font-semibold">
                        {{ $kamar->deskripsi ?? 'Pilihan kamar hunian yang nyaman dengan sirkulasi udara baik dan pencahayaan alami.' }}
                    </p>

                    <h3 class="font-black text-black uppercase tracking-tight text-base mb-4">Fasilitas Unit</h3>
                    <div class="grid grid-cols-2 sm:grid-cols-3 gap-4">
                        @forelse($kamar->fasilitas as $item)
                            <div class="flex items-center gap-3 text-xs font-black uppercase tracking-wider text-black bg-yellow-100 p-3 border-2 border-black neo-shadow-sm">
                                <span class="text-lg">
                                    {{ $item->emoji }}
                                </span>
                                <span>{{ $item->nama }}</span>
                            </div>
                        @empty
                            <p class="text-gray-500 text-xs font-bold uppercase tracking-wider col-span-full">Tidak ada fasilitas khusus kamar ini.</p>
                        @endforelse
                    </div>
                </div>
```
- Arti: Menampilkan informasi lengkap unit kamar pada dua pertiga lebar layar: nama kamar, badge status, foto besar, kotak tipe/lantai/luas, deskripsi, dan daftar fasilitas ber-emoji.
- Fungsi: `$kamar->foto_url` memanggil accessor `getFotoUrlAttribute()` di model `Kamar` yang menyediakan fallback URL Unsplash per tipe jika kolom `foto` kosong. Relasi `$kamar->fasilitas` sudah di-eager-load lewat `$kamar->load('fasilitas')` di controller sehingga loop `@forelse` tidak memicu query tambahan.
- Kegunaan: Membantu calon penyewa menilai kelayakan fisik dan fasilitas kamar sebelum masuk ke simulasi biaya sewa.
- Manfaat & Dampak: Pemakaian accessor `foto_url` memisahkan logika fallback media dari file Blade. Fallback deskripsi `?? '...'` mencegah ruang kosong bila admin lupa mengisi kolom deskripsi.

#### Baris 100-166: Seksi kartu paket promo interaktif
```blade
                <!-- Promo Packages Section -->
                <div class="bg-white border-4 border-black p-6 neo-card-shadow">
                    <h2 class="text-xl sm:text-2xl font-black text-black uppercase tracking-tight mb-2">
                        🎁 {{ $promoSectionTitle }}
                    </h2>
                    <p class="text-xs text-gray-500 font-bold uppercase mb-6">
                        {{ $promoSectionSubtitle }}
                    </p>

                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        @foreach($kamar->promo_packages as $pkg)
                            <div class="promo-card border-4 border-black p-5 flex flex-col justify-between transition-all duration-200 hover:-translate-y-1 hover:shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] bg-white relative cursor-pointer {{ $pkg['discount'] > 0 ? 'bg-yellow-50/50' : '' }}"
                                 data-type="{{ $pkg['type'] }}"
                                 data-duration="{{ $pkg['duration'] }}">
                                @if($pkg['discount'] > 0)
                                    <span class="absolute -top-3 -right-3 bg-red-500 text-white text-[10px] font-black uppercase px-2.5 py-1 border-2 border-black rotate-12 shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">
                                        Hemat {{ $pkg['discount'] }}%
                                    </span>
                                @endif

                                <div class="space-y-3">
                                    <div class="text-[10px] font-black uppercase tracking-wider text-gray-500">
                                        {{ $pkg['type'] === 'harian' ? 'Harian' : ($pkg['type'] === 'mingguan' ? 'Mingguan' : 'Bulanan') }} ({{ $pkg['duration'] }} {{ $pkg['type'] === 'harian' ? 'Hari' : ($pkg['type'] === 'mingguan' ? 'Minggu' : 'Bulan') }})
                                    </div>
                                    <h3 class="text-md font-black text-black uppercase tracking-tight leading-tight">
                                        {{ $pkg['name'] }}
                                    </h3>
                                    <p class="text-[11px] text-gray-600 font-semibold leading-relaxed">
                                        {{ $pkg['desc'] }}
                                    </p>
                                </div>

                                <div class="mt-6 pt-4 border-t-2 border-dashed border-black space-y-3">
                                    <div>
                                        @if($pkg['discount'] > 0)
                                            <span class="text-xs text-red-500 font-bold line-through block">
                                                Rp {{ number_format($pkg['original_price'], 0, ',', '.') }}
                                            </span>
                                            <span class="text-lg font-black text-black">
                                                Rp {{ number_format($pkg['promo_price'], 0, ',', '.') }}
                                            </span>
                                        @else
                                            <span class="text-lg font-black text-black">
                                                Rp {{ number_format($pkg['original_price'], 0, ',', '.') }}
                                            </span>
                                        @endif
                                        <span class="text-[9px] text-gray-500 font-black uppercase block">
                                            Total Estimasi
                                        </span>
                                    </div>

                                    @if($kamar->status === 'tersedia')
                                        <button type="button" 
                                                class="btn-pilih-paket w-full text-center py-2 bg-yellow-400 hover:bg-yellow-300 text-black border-2 border-black font-black text-[10px] uppercase tracking-wider neo-shadow-sm transition-all duration-150 active:translate-y-0.5 active:shadow-none">
                                            Pilih Paket Ini →
                                        </button>
                                    @else
                                        <span class="block w-full text-center py-2 bg-slate-200 dark:bg-slate-700 text-slate-600 dark:text-slate-300 border-2 border-black font-black text-[10px] uppercase tracking-wider cursor-not-allowed">
                                            Kamar Sedang Terisi
                                        </span>
                                    @endif
                                </div>
                            </div>
                        @endforeach
                    </div>
                </div>
            </div>
```
- Arti: Menampilkan 3 kartu paket promo yang dihitung dinamis oleh accessor `$kamar->promo_packages`, lengkap dengan pita diskon merah, harga coret, dan tombol pemilihan paket.
- Fungsi: Setiap kartu diberi kelas `.promo-card` serta atribut `data-type` (`harian`/`mingguan`/`bulanan`) dan `data-duration` yang akan dibaca event delegation di baris 403-413. Bila status kamar bukan `tersedia`, tombol diganti `<span>` nonaktif bertuliskan "Kamar Sedang Terisi".
- Kegunaan: Mempermudah penyewa memilih paket durasi populer (misal 3 bulan atau 6 bulan berdiskon) hanya dengan satu klik tanpa mengisi tipe dan durasi manual.
- Manfaat & Dampak: Seluruh harga estimasi promo dihitung terpusat di model `Kamar` sehingga perubahan diskon di Pengaturan Konten admin langsung tercermin di halaman detail kamar.

#### Baris 168-198: Panel sticky kanan untuk kondisi kamar sedang terisi
```blade
            <!-- Kolom Kanan: Sticky Card Simulasi & Reservasi -->
            <div>
                <div class="bg-white border-4 border-black p-6 sticky top-24 space-y-6 neo-card-shadow">
                    <div>
                        <h2 class="text-xl sm:text-2xl font-black text-black uppercase tracking-tight">Simulasi & Reservasi</h2>
                        <p class="text-xs text-gray-500 font-bold uppercase mt-1">Estimasi biaya sewa kamar Anda secara realtime.</p>
                    </div>

                    @if($kamar->status !== 'tersedia')
                        @php
                            $waTarget = \App\Models\Setting::formatWhatsapp(\App\Models\Setting::get('contact_whatsapp') ?? config('reservasi.admin_wa', '62895330031313'));
                            $waTerisiText = rawurlencode("Halo Admin Asri Boarding House, saya melihat Kamar #{$kamar->nomor_kamar} saat ini sedang terisi. Apakah ada jadwal ketersediaan berikutnya atau kamar tipe serupa yang kosong? Terima kasih.");
                        @endphp
                        <div class="bg-red-100 dark:bg-red-950/60 border-4 border-black dark:border-white p-5 text-black dark:text-white space-y-4 neo-shadow-sm">
                            <div class="text-center">
                                <span class="text-3xl block mb-2">🔒</span>
                                <h3 class="text-sm font-black uppercase tracking-wider">Kamar Sedang Terisi</h3>
                                <p class="text-xs font-bold mt-2 leading-relaxed text-slate-800 dark:text-slate-200">
                                    Unit Kamar {{ $kamar->nomor_kamar }} saat ini sedang ditempati penyewa aktif dan tidak dapat dipesan langsung.
                                </p>
                            </div>
                            <div class="space-y-2.5 pt-2">
                                <a href="https://wa.me/{{ $waTarget }}?text={{ $waTerisiText }}" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 bg-[#25D366] hover:bg-[#20ba5a] text-black border-4 border-black font-black py-3 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider text-center">
                                    💬 Tanya Jadwal Kosong via WA
                                </a>
                                <a href="{{ route('landing.kamar') }}" class="w-full inline-flex items-center justify-center bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black font-black py-3 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider text-center">
                                    Lihat Kamar Tersedia Lainnya →
                                </a>
                            </div>
                        </div>
```
- Arti: Pembuka kartu sticky di kolom kanan dan cabang pertama ketika kamar tidak berstatus `tersedia`.
- Fungsi: Alih-alih menampilkan form reservasi, sistem memblokir pemesanan dan menyediakan dua tombol alternatif: tanya jadwal kosong via WhatsApp atau kembali melihat katalog kamar lain. Baris 178 memanggil `\App\Models\Setting::formatWhatsapp(\App\Models\Setting::get('contact_whatsapp') ...)` secara langsung di template.
- Kegunaan: Mencegah calon penyewa membuang waktu mengisi formulir pada kamar yang sudah ditempati penyewa aktif.
- Manfaat & Dampak: Sebetulnya variabel `$waNumber` sudah disediakan oleh `LayoutSettingComposer` untuk seluruh `landing.*`, jadi pemanggilan query/cache `\App\Models\Setting::get(...)` di baris 178 sedikit redundan meski tetap aman dan konsisten hasilnya.

#### Baris 199-262: Cabang pengguna terautentikasi (peringatan admin vs formulir reservasi penyewa)
```blade
                    @else
                        @auth
                            @if(auth()->user()->role === 'admin')
                                <!-- Tampilan Admin -->
                                <div class="bg-yellow-100 border-4 border-black p-4 text-black text-xs font-black uppercase tracking-wider leading-relaxed text-center neo-shadow-sm">
                                    🔒 Masuk Sebagai Admin<br>
                                    Akun admin tidak dapat memesan kamar. Silakan gunakan akun Penyewa.
                                </div>
                            @else
                                <!-- Tampilan Penyewa (Formulir Reservasi Riil) -->
                                <form action="{{ route('penyewa.reservasi.store') }}" method="POST" class="space-y-4" id="form-booking-real">
                                    @csrf
                                    <input type="hidden" name="kamar_id" value="{{ $kamar->id }}">

                                    <div>
                                        <label for="tipe_sewa" class="block text-xs font-black uppercase tracking-wider text-black dark:text-white mb-1">Tipe Sewa</label>
                                        <select id="tipe_sewa" name="tipe_sewa" class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black dark:text-white">
                                            <option value="bulanan" {{ request('tipe_sewa', session('reservasi_tipe_sewa', old('tipe_sewa'))) == 'bulanan' ? 'selected' : '' }}>Bulanan</option>
                                            <option value="mingguan" {{ request('tipe_sewa', session('reservasi_tipe_sewa', old('tipe_sewa'))) == 'mingguan' ? 'selected' : '' }}>Mingguan</option>
                                            <option value="harian" {{ request('tipe_sewa', session('reservasi_tipe_sewa', old('tipe_sewa'))) == 'harian' ? 'selected' : '' }}>Harian</option>
                                        </select>
                                    </div>

                                    <div>
                                        <label for="durasi" class="block text-xs font-black uppercase tracking-wider text-black dark:text-white mb-1">Durasi</label>
                                        <input type="number" id="durasi" name="durasi" min="1" value="{{ request('durasi', session('reservasi_durasi', old('durasi', 1))) }}" class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black dark:text-white">
                                    </div>

                                    <div>
                                        <label for="tanggal_mulai" class="block text-xs font-black uppercase tracking-wider text-black dark:text-white mb-1">Tanggal Masuk Kost</label>
                                        <input type="date" id="tanggal_mulai" name="tanggal_mulai" min="{{ date('Y-m-d') }}" value="{{ request('tanggal_mulai', old('tanggal_mulai', date('Y-m-d'))) }}" class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black dark:text-white" required>
                                    </div>

                                    <div>
                                        <label for="is_dp" class="block text-xs font-black uppercase tracking-wider text-black dark:text-white mb-1">Opsi Pembayaran</label>
                                        <select id="is_dp" name="is_dp" class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black dark:text-white">
                                            <option value="0" {{ old('is_dp') == '0' ? 'selected' : '' }}>Bayar Penuh (100%)</option>
                                            <option value="1" {{ old('is_dp') == '1' ? 'selected' : '' }}>Uang Muka / DP (30%)</option>
                                        </select>
                                    </div>

                                    <!-- Container Error Estimasi -->
                                    <div id="estimasi-error-container" class="hidden bg-red-100 border-4 border-red-500 text-red-700 p-3 text-xs font-bold text-center neo-shadow-sm mb-4"></div>

                                    <!-- Tampilan Hasil Kalkulasi -->
                                    <div id="tampilan-estimasi-harga" class="bg-yellow-100 border-4 border-black p-4 space-y-2 text-xs font-bold text-black neo-shadow-sm">
                                        <div class="flex justify-between">
                                            <span>Harga Pokok:</span>
                                            <span class="font-black">Rp {{ number_format($kamar->harga_bulan, 0, ',', '.') }}/bln</span>
                                        </div>
                                        <div class="flex justify-between border-t-2 border-black pt-2 text-sm font-black">
                                            <span>Estimasi Total:</span>
                                            <span id="total-harga-display">Rp {{ number_format($kamar->harga_bulan, 0, ',', '.') }}</span>
                                        </div>
                                        <div class="flex justify-between border-t-2 border-black pt-2 text-[10px] uppercase font-black text-gray-700">
                                            <span>DP Minimal (30%):</span>
                                            <span id="dp-display">Rp {{ number_format($kamar->harga_bulan * 0.3, 0, ',', '.') }}</span>
                                        </div>
                                    </div>

                                    <button type="submit" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black font-black py-4 px-4 neo-btn-shadow neo-btn-interactive text-xs uppercase tracking-wider text-center transition-colors">
                                        Pesan Kamar Sekarang →
                                    </button>
                                </form>
                            @endif
```
- Arti: Jika kamar tersedia dan pengguna sudah login, akun `admin` diberi kotak informasi penolakan sementara akun `penyewa` mendapat formulir pemesanan penuh.
- Fungsi: Formulir mengirim POST ber-`@csrf` ke `route('penyewa.reservasi.store')` membawa `kamar_id`, `tipe_sewa`, `durasi`, `tanggal_mulai`, dan `is_dp`. Nilai awal `tipe_sewa` dan `durasi` memakai urutan prioritas berjenjang: query string `request(...)`, lalu `session('reservasi_tipe_sewa'/'reservasi_durasi')` (yang disimpan saat tamu login dari halaman kamar), lalu `old(...)`. Kotak `#tampilan-estimasi-harga` menampilkan perkiraan awal 1 bulan yang langsung ditimpa oleh hasil AJAX `hitungEstimasi()`.
- Kegunaan: Menjadi titik konversi utama pemesanan kamar yang mempertahankan pilihan paket/durasi penyewa bahkan sesudah melewati alur login atau kegagalan validasi.
- Manfaat & Dampak: Memblokir form untuk `role === 'admin'` di antarmuka selaras dengan middleware `role:penyewa` pada rute `penyewa.reservasi.store`, sehingga admin tidak membentur halaman 403 saat meninjau katalog publik.

#### Baris 263-344: Cabang tamu (form simulasi tanpa submit dan panel autentikasi)
```blade
                        @else
                            <!-- Tampilan Tamu/Guest (Formulir Simulasi + Panel Autentikasi) -->
                            <div class="space-y-4">
                                <form id="form-simulasi" class="space-y-4" onsubmit="event.preventDefault();">
                                    <div>
                                        <label for="tipe_sewa" class="block text-xs font-black uppercase tracking-wider text-black dark:text-white mb-1">Tipe Sewa</label>
                                        <select id="tipe_sewa" name="tipe_sewa" class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black dark:text-white">
                                            <option value="bulanan" {{ request('tipe_sewa', session('reservasi_tipe_sewa', old('tipe_sewa'))) == 'bulanan' ? 'selected' : '' }}>Bulanan</option>
                                            <option value="mingguan" {{ request('tipe_sewa', session('reservasi_tipe_sewa', old('tipe_sewa'))) == 'mingguan' ? 'selected' : '' }}>Mingguan</option>
                                            <option value="harian" {{ request('tipe_sewa', session('reservasi_tipe_sewa', old('tipe_sewa'))) == 'harian' ? 'selected' : '' }}>Harian</option>
                                        </select>
                                    </div>

                                    <div>
                                        <label for="durasi" class="block text-xs font-black uppercase tracking-wider text-black dark:text-white mb-1">Durasi</label>
                                        <input type="number" id="durasi" name="durasi" min="1" value="{{ request('durasi', session('reservasi_durasi', old('durasi', 1))) }}" class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black dark:text-white">
                                    </div>
                                </form>

                                <!-- Container Error Estimasi -->
                                 <div id="estimasi-error-container" class="hidden bg-red-100 border-4 border-red-500 text-red-700 p-3 text-xs font-bold text-center neo-shadow-sm mb-4"></div>

                                <!-- Tampilan Hasil Kalkulasi -->
                                <div id="tampilan-estimasi-harga" class="bg-yellow-100 border-4 border-black p-4 space-y-2 text-xs font-bold text-black neo-shadow-sm">
                                    ...
                                </div>

                                <!-- Panel Autentikasi Brutalist -->
                                <div class="border-4 border-black bg-yellow-100 p-5 space-y-4 text-center mt-6">
                                    <div class="text-sm font-black uppercase tracking-wider text-black">
                                        Masuk untuk Melakukan Reservasi
                                    </div>
                                    <p class="text-xs text-black font-semibold leading-relaxed">
                                        Silakan masuk menggunakan akun Anda atau mendaftar untuk memesan Kamar secara instan.
                                    </p>
                                    
                                    <!-- Google Sign-in -->
                                    <a id="btn-google-login" href="{{ route('auth.google') }}" class="flex items-center justify-center gap-2.5 w-full py-3 bg-white border-4 border-black text-black dark:text-white text-xs font-black uppercase tracking-wider neo-btn-shadow neo-btn-interactive">
                                        ...
                                        <span>Masuk dengan Google</span>
                                    </a>

                                    <div class="relative flex items-center justify-center my-3">
                                        <span class="absolute inset-x-0 h-[2px] bg-black"></span>
                                        <span class="relative bg-yellow-100 px-2 text-[10px] text-black font-black uppercase tracking-wider">ATAU</span>
                                    </div>

                                    <!-- Manual Login/Register Buttons -->
                                    <div class="grid grid-cols-2 gap-3">
                                        <a id="btn-manual-login" href="{{ route('reservasi.login') }}" class="py-2.5 bg-yellow-400 text-black border-4 border-black text-xs font-black uppercase tracking-wider text-center neo-btn-shadow neo-btn-interactive">
                                            Masuk
                                        </a>
                                        <a id="btn-manual-register" href="{{ route('reservasi.register') }}" class="py-2.5 bg-white text-black dark:text-white border-4 border-black text-xs font-black uppercase tracking-wider text-center neo-btn-shadow neo-btn-interactive">
                                            Daftar
                                        </a>
                                    </div>
                                </div>
                            </div>
                        @endauth
                    @endif
                </div>
            </div>

        </div>
    </div>
</div>
```
- Arti: Tampilan bagi pengunjung yang belum login: mereka tetap bisa menguji simulasi harga `tipe_sewa` dan `durasi`, lalu diarahkan masuk melalui Google OAuth atau portal login/daftar reservasi.
- Fungsi: Elemen `#tipe_sewa`, `#durasi`, `#estimasi-error-container`, `#total-harga-display`, dan `#dp-display` sengaja memakai ID yang persis sama dengan cabang penyewa karena kedua cabang saling eksklusif (`@auth` vs `@else`), sehingga satu skrip `hitungEstimasi()` bisa melayani keduanya. Tiga tombol autentikasi diberi ID `#btn-google-login`, `#btn-manual-login`, dan `#btn-manual-register` agar JS bisa menempelkan parameter `tipe_sewa` dan `durasi` ke linknya.
- Kegunaan: Membiarkan tamu menghitung estimasi biaya dan diskon tanpa hambatan login terlebih dahulu, baru meminta akun saat siap memesan.
- Manfaat & Dampak: `LandingController::showKamar()` sudah menyimpan `url.intended` untuk tamu; dipadukan dengan `updateAuthUrls()`, tamu yang selesai login akan kembali tepat ke kamar ini dengan pilihan sewa yang utuh.

#### Baris 346-400: Fungsi `window.pilihPaket` untuk pemilihan promo dan pengalihan login tamu
```javascript
<script>
window.pilihPaket = function(type, duration, element, event) {
    const isRoomOccupied = @json($kamar->status !== 'tersedia');
    if (isRoomOccupied) return;

    const isLoggedIn = @json(auth()->check());
    if (!isLoggedIn) {
        if (element) {
            element.classList.remove('bg-yellow-400', 'hover:bg-yellow-300');
            element.classList.add('bg-red-500', 'text-white', 'translate-y-1', 'shadow-none');
            element.innerText = 'Wajib Login...';
        }

        const alertBox = document.createElement('div');
        alertBox.className = 'fixed top-10 left-1/2 -translate-x-1/2 bg-yellow-400 border-4 border-black p-5 text-black font-black text-xs sm:text-sm z-50 shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] uppercase tracking-wider animate-bounce';
        alertBox.innerHTML = '⚠️ Anda wajib masuk / login terlebih dahulu sebelum melakukan reservasi!';
        document.body.appendChild(alertBox);

        setTimeout(() => {
            window.location.href = "{{ route('reservasi.login') }}?tipe_sewa=" + encodeURIComponent(type) + "&durasi=" + encodeURIComponent(duration);
        }, 1200);
        return;
    }

    const tipeSewaSelect = document.getElementById('tipe_sewa');
    const durasiInput = document.getElementById('durasi');

    if (tipeSewaSelect && durasiInput) {
        tipeSewaSelect.value = type;
        durasiInput.value = duration;

        tipeSewaSelect.dispatchEvent(new Event('change'));
        durasiInput.dispatchEvent(new Event('input'));

        const formCard = tipeSewaSelect.closest('.neo-card-shadow');
        if (formCard) {
            formCard.scrollIntoView({ behavior: 'smooth', block: 'center' });

            let blinks = 0;
            const blinkInterval = setInterval(() => {
                formCard.style.backgroundColor = blinks % 2 === 0 ? '#FACC15' : '#FFFFFF';
                blinks++;
                if (blinks >= 6) {
                    clearInterval(blinkInterval);
                    formCard.style.backgroundColor = '';
                }
            }, 150);

            formCard.classList.add('ring-4', 'ring-yellow-400', 'scale-[1.02]');
            setTimeout(() => {
                formCard.classList.remove('ring-4', 'ring-yellow-400', 'scale-[1.02]');
            }, 1000);
        }
    }
};
```
- Arti: Handler saat salah satu kartu promo diklik: memeriksa status kamar dan status login, lalu mengarahkan tamu ke halaman login atau langsung mengisi form reservasi penyewa dengan animasi sorotan.
- Fungsi: Jika `isRoomOccupied` bernilai `true`, aksi dihentikan. Jika belum login (`!isLoggedIn`), tombol kartu diubah merah, banner peringatan dibuat melayang di atas layar, lalu 1,2 detik kemudian browser diarahkan ke `route('reservasi.login')` dengan membawa `tipe_sewa` dan `durasi`. Bagi penyewa yang sudah login, nilai select dan input diisi otomatis, event `change` dan `input` dipicu secara programatik agar `hitungEstimasi()` berjalan, layar menggulir halus ke form kanan, dan kartu form berkedip kuning-putih sebanyak 6 kali (total 900ms).
- Kegunaan: Menghubungkan kartu promo di kolom kiri langsung ke panel reservasi di kolom kanan dengan umpan balik visual yang terasa jelas.
- Manfaat & Dampak: Pengecekan `if (tipeSewaSelect && durasiInput)` mencegah error null reference apabila pengguna yang login ternyata berstatus `admin` (yang tidak memiliki elemen form di DOM). Selain itu, memicu `change` sekaligus `input` secara beruntun di baris 377-378 langsung memanggil `hitungEstimasi()` dua kali; request pertama otomatis dibatalkan oleh `AbortController` saat request kedua berangkat.

#### Baris 402-425: Event delegation kartu promo dan pengunci double-submit form booking
```javascript
document.addEventListener('DOMContentLoaded', function () {
    document.addEventListener('click', function(event) {
        const card = event.target.closest('.promo-card');
        if (card) {
            event.preventDefault();
            const type = card.getAttribute('data-type');
            const duration = parseInt(card.getAttribute('data-duration'));
            const btn = card.querySelector('.btn-pilih-paket');
            
            pilihPaket(type, duration, btn, event);
        }
    });

    const bookingFormReal = document.getElementById('form-booking-real');
    if (bookingFormReal) {
        bookingFormReal.addEventListener('submit', function() {
            const submitBtn = bookingFormReal.querySelector('button[type="submit"]');
            if (submitBtn) {
                submitBtn.disabled = true;
                submitBtn.classList.add('opacity-50', 'cursor-not-allowed');
                submitBtn.innerText = 'Memproses Reservasi...';
            }
        });
    }
```
- Arti: Mengikat klik pada seluruh area `.promo-card` lewat event delegation, serta menonaktifkan tombol submit saat penyewa mengirim formulir reservasi.
- Fungsi: Mengklik bagian mana pun di dalam kartu promo (teks, harga, maupun tombol) akan ditangkap oleh `event.target.closest('.promo-card')`, membaca `data-type` dan `data-duration`, lalu meneruskannya ke `pilihPaket()`. Saat `#form-booking-real` disubmit, tombol diubah menjadi disabled dengan teks "Memproses Reservasi...".
- Kegunaan: Memperluas area klik kartu promo dan mencegah terciptanya dua record reservasi akibat penyewa menekan tombol submit berulang kali pada koneksi lambat.
- Manfaat & Dampak: Mengunci tombol saat submit mengurangi potensi double booking di lapisan UI sebelum sampai ke lock database di backend.

#### Baris 427-523: Kalkulasi estimasi harga AJAX (`hitungEstimasi`) dengan AbortController
```javascript
    const tipeSewaSelect = document.getElementById('tipe_sewa');
    const durasiInput = document.getElementById('durasi');
    const totalDisplay = document.getElementById('total-harga-display');
    const dpDisplay = document.getElementById('dp-display');
    const errorContainer = document.getElementById('estimasi-error-container');

    let priceEstimationAbortController = null;

    function hitungEstimasi() {
        if (!tipeSewaSelect || !durasiInput) return;

        const tipeSewa = tipeSewaSelect.value;
        const durasi = durasiInput.value;

        if (priceEstimationAbortController) {
            priceEstimationAbortController.abort();
        }
        priceEstimationAbortController = new AbortController();

        const submitBtn = bookingFormReal ? bookingFormReal.querySelector('button[type="submit"]') : null;
        if (submitBtn) {
            submitBtn.disabled = true;
            submitBtn.classList.add('opacity-50', 'cursor-not-allowed');
            submitBtn.innerText = 'Menghitung Estimasi...';
        }

        if (totalDisplay) {
            totalDisplay.innerHTML = `<span class="animate-pulse bg-yellow-300/60 h-5 w-28 inline-block border border-black/10"></span>`;
        }
        if (dpDisplay) {
            dpDisplay.innerHTML = `<span class="animate-pulse bg-yellow-300/40 h-4 w-20 inline-block border border-black/10"></span>`;
        }

        fetch('{{ route('landing.hitungHarga', $kamar->id) }}', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'X-CSRF-TOKEN': '{{ csrf_token() }}',
                'Accept': 'application/json'
            },
            body: JSON.stringify({
                tipe_sewa: tipeSewa,
                durasi: durasi
            }),
            signal: priceEstimationAbortController.signal
        })
        .then(async response => {
            const data = await response.json().catch(() => null);
            if (!response.ok || !data) {
                throw new Error((data && data.message) ? data.message : `Gagal menghitung estimasi harga (HTTP ${response.status}).`);
            }
            return data;
        })
        .then(data => {
            if (data.success) {
                if (submitBtn) {
                    submitBtn.classList.remove('hidden');
                    submitBtn.disabled = false;
                    submitBtn.classList.remove('opacity-50', 'cursor-not-allowed');
                    submitBtn.innerText = 'Pesan Kamar Sekarang →';
                }

                const formattedPrice = new Intl.NumberFormat('id-ID', {
                    style: 'currency',
                    currency: 'IDR',
                    maximumFractionDigits: 0
                }).format(data.total_harga);

                const formattedDp = new Intl.NumberFormat('id-ID', {
                    style: 'currency',
                    currency: 'IDR',
                    maximumFractionDigits: 0
                }).format(data.dp_minimal);
                
                if (totalDisplay) totalDisplay.textContent = formattedPrice;
                if (dpDisplay) dpDisplay.textContent = formattedDp;
                if (errorContainer) {
                    errorContainer.classList.add('hidden');
                    errorContainer.textContent = '';
                }
            } else {
                throw new Error(data.message || 'Gagal menghitung estimasi harga.');
            }
        })
        .catch(error => {
            if (error.name === 'AbortError') return;
            console.error('Error calculating price estimation:', error);

            if (submitBtn) submitBtn.classList.add('hidden');
            if (errorContainer) {
                errorContainer.classList.remove('hidden');
                errorContainer.textContent = error.message || 'Gagal menghitung estimasi harga.';
            }
            if (totalDisplay) totalDisplay.textContent = 'Rp -';
            if (dpDisplay) dpDisplay.textContent = 'Rp -';
        });
    }
```
- Arti: Menghitung total biaya sewa dan DP minimal 30% langsung dari server setiap kali tipe sewa atau durasi berubah, lengkap dengan skeleton loading dan proteksi tombol pesan.
- Fungsi: Sebelum request keluar, request lama dibatalkan lewat `priceEstimationAbortController.abort()`, tombol submit dikunci, dan angka nominal diganti blok skeleton `animate-pulse`. Endpoint `POST /kamar/{kamar}/hitung-harga` memvalidasi batas minimum/maksimum durasi dari `config('reservasi')` lalu mengembalikan `total_harga` dan `dp_minimal` dari `ReservasiService::hitungHarga()`. Hasilnya diformat ke Rupiah lewat `Intl.NumberFormat('id-ID')` dan ditulis dengan `textContent`. Jika server mengembalikan 422 (misal durasi melebihi batas atau kosong), blok `.catch()` menyembunyikan tombol submit (`submitBtn.classList.add('hidden')`) dan menampilkan pesan error di `#estimasi-error-container`.
- Kegunaan: Memastikan angka estimasi di layar selalu cocok dengan perhitungan diskon dan pembulatan sisi server tanpa menduplikasi rumus bisnis di JavaScript.
- Manfaat & Dampak: Menyembunyikan tombol submit saat error mencegah penyewa mengirim durasi ilegal, dan tombol otomatis muncul kembali di baris 483 begitu input kembali valid. Namun tidak adanya debounce pada listener `durasiInput` berarti setiap ketikan digit langsung mengirim request (yang untungnya tetap aman karena dibatalkan oleh `AbortController`).

#### Baris 525-557: Sinkronisasi URL autentikasi tamu dan inisialisasi event input
```javascript
    const googleLoginBtn = document.getElementById('btn-google-login');
    const manualLoginBtn = document.getElementById('btn-manual-login');
    const manualRegisterBtn = document.getElementById('btn-manual-register');

    function updateAuthUrls() {
        if (!tipeSewaSelect || !durasiInput) return;
        const tipeSewa = tipeSewaSelect.value;
        const durasi = durasiInput.value;
        const params = `?tipe_sewa=${encodeURIComponent(tipeSewa)}&durasi=${encodeURIComponent(durasi)}`;

        if (googleLoginBtn) googleLoginBtn.setAttribute('href', "{{ route('auth.google') }}" + params);
        if (manualLoginBtn) manualLoginBtn.setAttribute('href', "{{ route('reservasi.login') }}" + params);
        if (manualRegisterBtn) manualRegisterBtn.setAttribute('href', "{{ route('reservasi.register') }}" + params);
    }

    if (tipeSewaSelect) {
        tipeSewaSelect.addEventListener('change', function() {
            hitungEstimasi();
            updateAuthUrls();
        });
    }
    if (durasiInput) {
        durasiInput.addEventListener('input', function() {
            hitungEstimasi();
            updateAuthUrls();
        });
    }

    hitungEstimasi();
    updateAuthUrls();
});
</script>
@endsection
```
- Arti: Memperbarui parameter query pada tiga tombol login/daftar tamu setiap kali input simulasi diubah, lalu menjalankan kalkulasi dan pembaruan URL saat halaman pertama kali dibuka.
- Fungsi: `updateAuthUrls()` menyusun `?tipe_sewa=...&durasi=...` ter-encode dan menempelkannya ke `href` tombol Google Login, Masuk, dan Daftar. Pemanggilan awal di baris 553-554 menjamin estimasi langsung akurat apabila penyewa datang dari beranda membawa query `?durasi=6` atau baru saja diarahkan balik dari login.
- Kegunaan: Menjaga kesinambungan pilihan simulasi melintasi proses autentikasi (Google OAuth maupun manual) sehingga pilihan sewa tidak hilang setelah login.
- Manfaat & Dampak: Jika `hitungEstimasi()` tidak dipanggil di inisialisasi baris 553, tampilan awal untuk `?durasi=6` akan sempat menampilkan harga 1 bulan bawaan PHP sebelum user menyentuh input.

**Catatan Baris Kritis**
- Baris 178: Pemanggilan langsung `\App\Models\Setting::formatWhatsapp(\App\Models\Setting::get('contact_whatsapp') ...)` di template bisa diganti `$waNumber` dari `LayoutSettingComposer` agar view tidak bergantung langsung pada model Eloquent.
- Baris 209-210: Formulir reservasi membawa `@csrf` dan `kamar_id` tersembunyi; keamanan nominal dan ketersediaan tetap divalidasi penuh di `StoreReservasiRequest` dan `ReservasiService::buatReservasi()` karena nilai hidden field dapat dimodifikasi lewat DevTools.
- Baris 464: Token CSRF pada `fetch` (`'X-CSRF-TOKEN': '{{ csrf_token() }}'`) ditanam statis saat render halaman. Bila sesi berakhir di tab yang lama terbuka, permintaan `hitungHarga` akan mengembalikan HTTP 419 dan menyembunyikan tombol submit hingga halaman dimuat ulang.
- Baris 515: Penyembunyian `submitBtn` saat gagal estimasi melindungi dari submit data invalid, tetapi bila terjadi gangguan jaringan sesaat, pengguna harus mengubah salah satu input (`tipe_sewa` atau `durasi`) agar tombol kembali muncul.

## `resources/views/landing/fasilitas.blade.php` (34 baris)

**Konteks File**
Halaman khusus ini menampilkan daftar lengkap fasilitas kost pada rute `GET /fasilitas` (`landing.fasilitas`) yang dirender oleh `LandingController::fasilitas()`. Controller menyuplai koleksi `$fasilitas` hasil cache 1 jam (`fasilitas_aktif_landing`), sementara `$logoText` datang dari `LayoutSettingComposer`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Layout, tombol kembali, dan header fasilitas
```blade
@extends('layouts.landing')

@section('title', 'Fasilitas - ' . $logoText)

@section('content')
<div class="bg-white min-h-screen antialiased text-black">
    
    <!-- CONTENT -->
    <section class="max-w-6xl mx-auto px-6 py-20">
        <!-- Back Button -->
        <a href="{{ route('landing.index') }}" class="inline-flex items-center gap-2 bg-white text-black border-4 border-black px-4 py-2 font-black text-xs uppercase tracking-wider neo-btn-shadow neo-btn-interactive mb-10">
            ← Kembali ke Beranda
        </a>

        <div class="text-center mb-16">
            <h1 id="page-heading-fasilitas" class="text-4xl sm:text-6xl font-black uppercase tracking-tighter text-black inline-block border-b-4 border-black pb-2 bg-yellow-400 px-6 py-2 border-4 border-black neo-btn-shadow">
                FASILITAS KOST ASRI ⚡
            </h1>
            <p class="text-black font-bold mt-6 text-sm sm:text-base max-w-xl mx-auto">Kami menyediakan berbagai macam fasilitas eksklusif untuk menunjang aktivitas dan produktivitas harian Anda.</p>
        </div>
```
- Arti: Mewarisi kerangka `layouts.landing`, memasang judul tab browser, tombol navigasi balik ke beranda, serta judul besar halaman fasilitas.
- Fungsi: Merender struktur pembuka halaman dengan styling neo-brutalist dan identitas `#page-heading-fasilitas`.
- Kegunaan: Menyediakan tautan navigasi mandiri dari menu navbar bagi pengunjung yang ingin langsung meninjau fasilitas kost tanpa melewati seluruh halaman depan.
- Manfaat & Dampak: Template tetap tipis karena seluruh navbar, footer, dan tombol WA mengambang sudah ditangani `layouts.landing`.

#### Baris 22-34: Grid kartu fasilitas dan empty state
```blade
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
            @forelse($fasilitas as $item)
                <x-landing.facility-card :facility="$item" />
            @empty
                <div class="border-4 border-black bg-yellow-100 p-6 text-center col-span-full font-black uppercase text-sm">
                    Belum ada fasilitas aktif yang tersedia.
                </div>
            @endforelse
        </div>
    </section>

</div>
@endsection
```
- Arti: Melakukan iterasi pada koleksi `$fasilitas` dalam grid 3 kolom desktop memakai `<x-landing.facility-card>`, atau menampilkan kotak kuning apabila data kosong.
- Fungsi: Setiap item `Fasilitas` diteruskan sebagai prop `:facility` ke komponen kartu. Perhatikan bahwa di beranda grid-nya memakai `lg:grid-cols-4`, sedangkan di halaman ini dipakai `lg:grid-cols-3` agar kartu tampil lebih lega.
- Kegunaan: Menampilkan katalog fasilitas aktif yang dikelola admin melalui CRUD fasilitas.
- Manfaat & Dampak: Tidak ada logika kondisional rumit maupun query langsung di dalam view; bila admin menambah atau menonaktifkan fasilitas, `FasilitasObserver` membersihkan cache dan halaman ini langsung memantulkan perubahan tersebut.

**Catatan Baris Kritis**
- File ini murni tampilan presentasi datar tanpa form input, raw HTML, maupun skrip sisi klien yang menyentuh jalur keamanan.

## `resources/views/landing/galeri.blade.php` (346 baris)

**Konteks File**
Halaman dokumentasi visual ini melayani rute `GET /galeri` (`landing.galeri`) lewat `LandingController::galeri()` dengan menerima `$galleries` (`Gallery::aktif()->get()`) serta variabel pengaturan global seperti `$logoText` dan `$waNumber`. Di dalamnya terdapat pencarian foto real-time di sisi klien, placeholder shimmer saat gambar dimuat, modal lightbox dengan navigasi kiri-kanan yang peka terhadap hasil pencarian, serta dukungan tombol keyboard.

### Bedah Per Baris / Blok Kode

#### Baris 1-29: Layout, header beranimasi, dan panel pencarian foto
```blade
@extends('layouts.landing')

@section('title', 'Galeri - ' . $logoText)

@section('content')
<div class="bg-white min-h-screen antialiased text-black">

    <!-- CONTENT -->
    <section class="max-w-6xl mx-auto px-6 py-20">
        <!-- Back Button -->
        <a href="{{ route('landing.index') }}" class="inline-flex items-center gap-2 bg-white text-black border-4 border-black px-4 py-3 min-h-[44px] font-black text-xs uppercase tracking-wider neo-btn-shadow neo-btn-interactive mb-10">
            ← Kembali ke Beranda
        </a>

        <div class="text-center mb-16">
            <h1 id="page-heading-galeri" class="text-4xl sm:text-6xl font-black uppercase tracking-tighter text-black inline-block border-b-4 border-black pb-2 bg-yellow-400 px-6 py-2 border-4 border-black neo-btn-shadow animate-bounce-slow">
                GALERI FOTO KOST ASRI 🖼️
            </h1>
            <p class="text-black font-bold mt-6 text-sm sm:text-base max-w-xl mx-auto">Jelajahi keindahan dan kenyamanan fasilitas serta lingkungan Kost Asri secara detail melalui kumpulan foto kami.</p>
        </div>

        <!-- Search Panel -->
        <div class="bg-white border-4 border-black p-6 neo-card-shadow mb-16 max-w-2xl mx-auto">
            <div class="flex flex-col gap-2">
                <label for="gallery-search" class="block text-xs font-black uppercase tracking-wider text-black">Cari Foto / Dokumentasi</label>
                <input type="text" id="gallery-search" oninput="filterGallery()" placeholder="Ketik kata kunci (misal: kamar, dapur, wifi, vip)..." 
                       class="w-full border-4 border-black bg-white px-4 py-3 font-bold text-sm focus:outline-none focus:ring-4 focus:ring-yellow-400 focus:bg-yellow-50 text-black placeholder-gray-500">
            </div>
        </div>
```
- Arti: Kerangka pembuka halaman galeri yang memuat tombol kembali (tinggi minimum sentuh 44px), judul utama dengan animasi pantul pelan `.animate-bounce-slow`, dan input pencarian `#gallery-search`.
- Fungsi: Setiap ketikan pada `#gallery-search` langsung memicu `filterGallery()` lewat atribut `oninput`.
- Kegunaan: Memberi jalan pintas bagi pengunjung untuk menemukan foto area spesifik (dapur, kamar VIP, parkir, atau area umum) ketika koleksi dokumentasi bertambah banyak.
- Manfaat & Dampak: Ukuran tombol kembali `min-h-[44px]` memenuhi batas target sentuh nyaman di layar ponsel.

#### Baris 31-69: Grid foto dari database dengan shimmer loader dan pemicu lightbox
```blade
        <!-- Grid of items -->
        <div id="gallery-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
            @forelse($galleries as $gallery)
                <div class="bg-white border-4 border-black neo-card-shadow overflow-hidden flex flex-col justify-between hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[4px_4px_0px_0px_#000000] transition-all duration-200 gallery-item group"
                     data-title="{{ strtolower($gallery->judul) }}"
                     data-desc="{{ strtolower($gallery->deskripsi ?? '') }}">
                    <!-- Foto -->
                    <button type="button" class="w-full text-left p-0 h-64 bg-white border-b-4 border-black relative overflow-hidden cursor-pointer focus:outline-none focus:ring-4 focus:ring-yellow-400 block" onclick="openLightbox({{ $loop->index }})" aria-label="Perbesar foto {{ $gallery->judul }}">
                        <div class="absolute inset-0 bg-yellow-100 animate-pulse pointer-events-none shimmer-placeholder"></div>
                        <img src="{{ ($gallery->foto && str_starts_with($gallery->foto, 'http')) ? $gallery->foto : asset('storage/' . $gallery->foto) }}" alt="{{ $gallery->judul }}" loading="lazy" onload="removeShimmer(this)" onerror="removeShimmer(this)" class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105">
                        <div class="absolute inset-0 bg-black bg-opacity-40 opacity-0 group-hover:opacity-100 flex items-center justify-center transition-opacity duration-200">
                            <span class="bg-yellow-400 text-black border-2 border-black font-black px-4 py-2 text-xs uppercase tracking-wider neo-shadow-sm transform group-hover:scale-110 transition-transform">
                                🔍 Perbesar Foto
                            </span>
                        </div>
                    </button>
                    <!-- Info -->
                    <div class="p-6 bg-white flex-1 flex flex-col justify-between">
                        <div>
                            <h4 class="text-xl font-black uppercase tracking-tight text-black border-b-2 border-black pb-2 mb-3">
                                {{ $gallery->judul }}
                            </h4>
                            <p class="text-gray-700 text-xs font-semibold leading-relaxed mb-4">
                                {{ $gallery->deskripsi ?? 'Dokumentasi visual lingkungan Kost Asri Boarding House.' }}
                            </p>
                        </div>
                        <div class="mt-auto pt-4 border-t-2 border-dashed border-gray-300 flex items-center justify-between">
                            <button onclick="openLightbox({{ $loop->index }})" class="text-xs font-black uppercase text-black hover:text-yellow-600 transition flex items-center gap-1">
                                Perbesar 🔍
                            </button>
                            @php
                                $galleryWaText = rawurlencode("Halo Admin Asri Boarding House, saya melihat foto " . $gallery->judul . " di galeri dan tertarik untuk menanyakan ketersediaan unit tersebut. Terima kasih.");
                            @endphp
                            <a href="https://wa.me/{{ $waNumber }}?text={{ $galleryWaText }}" target="_blank" rel="noopener noreferrer" class="text-xs font-black uppercase text-green-600 hover:text-black transition flex items-center gap-1">
                                Tanya WA 💬
                            </a>
                        </div>
                    </div>
                </div>
```
- Arti: Kartu foto galeri yang berasal dari database, lengkap dengan atribut pencarian lowercase, efek skeleton shimmer, tombol buka lightbox, dan tombol tanya via WA.
- Fungsi: Setiap `.gallery-item` menaruh `data-title` dan `data-desc` dalam huruf kecil agar `filterGallery()` cukup melakukan `.includes(query)`. Area gambar dibungkus `<button type="button">` ber-`aria-label` (bagus untuk aksesibilitas keyboard) yang memanggil `openLightbox({{ $loop->index }})`. Begitu gambar selesai dimuat atau gagal dimuat, `onload`/`onerror` memanggil `removeShimmer(this)` untuk membuang layer `.shimmer-placeholder`.
- Kegunaan: Menyajikan foto asli kost beserta opsi memperbesar gambar atau langsung mengirim pesan WA yang menyebut judul foto terkait.
- Manfaat & Dampak: Pemakaian `$loop->index` mengikat kartu HTML tepat ke indeks yang sama dalam array JavaScript `galleryData` di baris 197. Jika urutan loop di HTML dan di array JS tidak identik, foto yang terbuka di lightbox akan meleset ke item lain.

#### Baris 70-113: Cabang `@empty` dengan 3 item galeri fallback Unsplash
```blade
            @empty
                <!-- Fallback 3 static boxes if no data in database -->
                @php
                    $staticItems = [
                        ['judul' => 'Kamar VIP Eksklusif', 'desc' => 'Desain interior mewah dengan tempat tidur queen size, AC, smart TV, kamar mandi dalam, dan meja kerja modern.', 'foto' => 'https://images.unsplash.com/photo-1618773928121-c32242e63f39?auto=format&fit=crop&w=800&q=80'],
                        ['judul' => 'Kamar Deluxe Nyaman', 'desc' => 'Kamar luas dengan pencahayaan alami yang baik, dilengkapi dengan AC, kamar mandi dalam, lemari pakaian, dan meja belajar.', 'foto' => 'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=800&q=80'],
                        ['judul' => 'Kamar Standar Fungsional', 'desc' => 'Hunian kost yang praktis dan efisien dengan kasur single, AC, meja belajar, lemari, sirkulasi udara optimal, dan kamar mandi dalam.', 'foto' => 'https://images.unsplash.com/photo-1598928506311-c55ded91a20c?auto=format&fit=crop&w=800&q=80']
                    ];
                @endphp
                @foreach($staticItems as $idx => $sItem)
                    <div class="bg-white border-4 border-black neo-card-shadow overflow-hidden flex flex-col justify-between hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[4px_4px_0px_0px_#000000] transition-all duration-200 gallery-item group"
                         data-title="{{ strtolower($sItem['judul']) }}"
                         data-desc="{{ strtolower($sItem['desc']) }}">
                        <button type="button" class="w-full text-left p-0 h-64 bg-white border-b-4 border-black relative overflow-hidden cursor-pointer focus:outline-none focus:ring-4 focus:ring-yellow-400 block" onclick="openLightbox({{ $idx }})" aria-label="Perbesar foto {{ $sItem['judul'] }}">
                            <div class="absolute inset-0 bg-yellow-100 animate-pulse pointer-events-none shimmer-placeholder"></div>
                            <img src="{{ $sItem['foto'] }}" alt="{{ $sItem['judul'] }}" loading="lazy" onload="removeShimmer(this)" onerror="removeShimmer(this)" class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105">
                            ...
                        </button>
                        ...
                        <div class="mt-auto pt-4 border-t-2 border-dashed border-gray-300 flex items-center justify-between">
                            <button onclick="openLightbox({{ $idx }})" class="text-xs font-black uppercase text-black hover:text-yellow-600 transition flex items-center gap-1">
                                Perbesar 🔍
                            </button>
                            <a href="https://wa.me/{{ $waNumber }}?text={{ rawurlencode('Halo Admin Asri Boarding House, saya melihat foto ' . $sItem['judul'] . ' di galeri dan tertarik untuk menanyakan ketersediaan unit tersebut. Terima kasih.') }}" target="_blank" rel="noopener noreferrer" class="text-xs font-black uppercase text-green-600 hover:text-black transition flex items-center gap-1">
                                Tanya WA 💬
                            </a>
                        </div>
                    </div>
                @endforeach
            @endforelse
        </div>
```
- Arti: Data pengganti statis sebanyak 3 kartu bila tabel `galleries` belum berisi foto aktif.
- Fungsi: Menyusun `$staticItems` lokal lalu me-render struktur `.gallery-item` dan indeks `$idx` (0, 1, 2) yang selaras dengan cabang `@empty` di `galleryData` baris 204-220, sehingga pencarian dan lightbox tetap bekerja penuh walau database kosong.
- Kegunaan: Menghindari halaman galeri terlihat kosong pada tahap instalasi awal atau lingkungan demo.
- Manfaat & Dampak: Karena gambar fallback memakai URL Unsplash eksternal, dalam lingkungan offline foto akan gagal dimuat dan `onerror="removeShimmer(this)"` tetap membersihkan animasi shimmer agar tidak berdenyut terus-menerus.

#### Baris 115-134: Banner pencarian kosong dan komponen CTA WhatsApp
```blade
        <!-- No Results Banner -->
        <div id="gallery-not-found" class="hidden text-center py-16 border-4 border-black bg-yellow-100 max-w-md mx-auto my-8 neo-card-shadow">
            <span class="text-5xl block mb-4">🔎</span>
            <h4 class="font-black text-black text-xl mb-2 uppercase tracking-tight">Foto Tidak Ditemukan</h4>
            <p class="text-black font-semibold text-xs px-6 leading-relaxed">
                Maaf, tidak ada dokumentasi foto yang cocok dengan pencarian Anda. Silakan gunakan kata kunci lain.
            </p>
        </div>

        <!-- CTA Section -->
        <x-landing.cta-whatsapp 
            title="Tertarik Menginap di Kost Asri? 🏡"
            subtitle="Semua fasilitas dan tipe kamar yang Anda lihat di atas siap memberikan kenyamanan terbaik. Jangan sampai kehabisan unit!"
            message="Halo Admin Asri Boarding House, setelah melihat-lihat galeri foto kost, saya tertarik untuk menanyakan ketersediaan unit kamar saat ini. Terima kasih."
            buttonText="Hubungi via WhatsApp 💬"
            :cleanWa="$waNumber"
        />
    </section>

</div>
```
- Arti: Banner `#gallery-not-found` yang dimunculkan oleh JS bila filter tidak menemukan satu pun foto, diikuti blok ajakan (CTA) ke halaman kamar dan WhatsApp.
- Fungsi: Memanggil komponen `<x-landing.cta-whatsapp>` dengan teks ajakan khusus galeri.
- Kegunaan: Mengubah pengunjung yang sudah selesai melihat foto galeri menjadi calon penyewa yang mengecek kamar atau menghubungi admin.
- Manfaat & Dampak: Di baris 130 terjadi ketidaksesuaian nama prop yang sama seperti pada `kamar-card`: halaman mengirim `:cleanWa="$waNumber"`, sementara `cta-whatsapp.blade.php` mendefinisikan `@props([..., 'waNumber' => null])`. Alhasil tombol WA pada kotak CTA ini menggunakan fallback `config('reservasi.admin_wa')`, bukan `$waNumber` dari database `Setting`.

#### Baris 136-187: Modal lightbox neo-brutalist
```blade
<!-- Neo-Brutalism Lightbox Modal Container -->
<div id="gallery-lightbox" class="fixed inset-0 z-50 hidden flex items-center justify-center bg-black bg-opacity-80 p-4 backdrop-blur-sm transition-opacity duration-300">
    <div class="relative bg-white border-4 border-black neo-card-shadow max-w-4xl w-full max-h-[95vh] flex flex-col justify-between overflow-hidden">
        
        <!-- Modal Header / Close Button -->
        <div class="absolute top-4 right-4 z-50">
            <button onclick="closeLightbox()" class="bg-yellow-400 hover:bg-black hover:text-yellow-400 text-black border-4 border-black w-10 h-10 flex items-center justify-center font-black text-xl neo-shadow-sm transition-all duration-150">
                ✕
            </button>
        </div>

        <!-- Lightbox Content -->
        <div class="flex flex-col md:flex-row h-full overflow-y-auto">
            <!-- Image Section -->
            <div class="w-full md:w-2/3 bg-gray-100 flex items-center justify-center border-b-4 md:border-b-0 md:border-r-4 border-black min-h-[300px] md:min-h-[450px] relative">
                <img id="lightbox-img" src="" alt="" class="w-full h-full object-contain max-h-[60vh] md:max-h-[80vh]">
                
                <!-- Navigation Arrows inside Image Box -->
                <button id="lightbox-prev-btn" onclick="prevLightbox()" class="absolute left-4 top-1/2 -translate-y-1/2 bg-white hover:bg-yellow-400 text-black border-4 border-black w-12 h-12 flex items-center justify-center font-black text-xl neo-shadow-sm transition-all duration-150">
                    ←
                </button>
                <button id="lightbox-next-btn" onclick="nextLightbox()" class="absolute right-4 top-1/2 -translate-y-1/2 bg-white hover:bg-yellow-400 text-black border-4 border-black w-12 h-12 flex items-center justify-center font-black text-xl neo-shadow-sm transition-all duration-150">
                    →
                </button>
            </div>

            <!-- Details Section -->
            <div class="w-full md:w-1/3 p-6 flex flex-col justify-between bg-white">
                <div>
                    <span class="inline-block bg-yellow-400 text-black text-[10px] font-black px-2.5 py-1 border-2 border-black uppercase tracking-wider mb-4">
                        DOKUMENTASI FOTO 📸
                    </span>
                    <h3 id="lightbox-title" class="text-2xl font-black uppercase tracking-tight text-black border-b-4 border-black pb-2 mb-4">
                        Judul Foto
                    </h3>
                    <p id="lightbox-desc" class="text-gray-700 text-xs font-semibold leading-relaxed mb-6">
                        Deskripsi foto.
                    </p>
                </div>

                <div class="space-y-3 pt-6 border-t-4 border-black">
                    <a id="lightbox-wa-btn" href="#" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-4 py-3.5 min-h-[44px] bg-green-500 hover:bg-black hover:text-green-500 text-white font-black uppercase tracking-wider text-xs border-4 border-black neo-btn-shadow neo-btn-interactive">
                        Tanya via WhatsApp 💬
                    </a>
                    <a id="lightbox-booking-btn" href="{{ route('landing.kamar') }}" class="w-full inline-flex items-center justify-center gap-2 px-4 py-3.5 min-h-[44px] bg-black hover:bg-yellow-400 hover:text-black text-white font-black uppercase tracking-wider text-xs border-4 border-black neo-btn-shadow neo-btn-interactive">
                        Pesan Kamar Sekarang →
                    </a>
                </div>
            </div>
        </div>
    </div>
</div>
```
- Arti: Modal layar penuh (`z-50`) yang awalnya tersembunyi (`hidden`) dengan pembagian 2/3 area foto (beserta panah kiri/kanan) dan 1/3 panel keterangan serta dua tombol aksi.
- Fungsi: Menyediakan target DOM `#lightbox-img`, `#lightbox-title`, `#lightbox-desc`, dan `#lightbox-wa-btn` yang isinya diisi ulang secara dinamis tiap kali `openLightbox(index)` dipanggil.
- Kegunaan: Memungkinkan pengunjung meninjau detail foto ukuran besar tanpa terpotong rasio (`object-contain`), berpindah antar foto, lalu langsung memesan kamar atau bertanya via WA dari dalam modal.
- Manfaat & Dampak: Di baris 137 terdapat kelas `hidden` dan `flex` bersamaan saat awal; pada Tailwind CSS, urutan kelas utility menentukan siapa yang menang jika tidak dikelola lewat JS, dan `openLightbox()` / `closeLightbox()` menanganinya secara eksplisit dengan menukar `hidden` dan `flex`.

#### Baris 189-265: Helper shimmer lokal, array `galleryData`, dan filter pencarian yang sinkron dengan lightbox
```javascript
<script>
    function removeShimmer(img) {
        const placeholder = img.previousElementSibling;
        if (placeholder && placeholder.classList.contains('shimmer-placeholder')) {
            placeholder.remove();
        }
    }

    const galleryData = [
        @forelse($galleries as $gallery)
            {
                judul: @json($gallery->judul),
                deskripsi: @json($gallery->deskripsi ?? 'Dokumentasi visual lingkungan Kost Asri Boarding House.'),
                foto: @json(($gallery->foto && str_starts_with($gallery->foto, 'http')) ? $gallery->foto : asset('storage/' . $gallery->foto))
            },
        @empty
            {
                judul: "Kamar VIP Eksklusif",
                deskripsi: "Desain interior mewah dengan tempat tidur queen size, AC, smart TV, kamar mandi dalam, dan meja kerja modern.",
                foto: "https://images.unsplash.com/photo-1618773928121-c32242e63f39?auto=format&fit=crop&w=800&q=80"
            },
            ...
        @endforelse
    ];

    let currentActiveIndex = -1;
    let visibleIndices = [];

    function updateVisibleIndices() {
        visibleIndices = [];
        const items = document.querySelectorAll('.gallery-item');
        items.forEach((item, index) => {
            if (item.style.display !== 'none') {
                visibleIndices.push(index);
            }
        });
    }

    function filterGallery() {
        const query = document.getElementById('gallery-search').value.trim().toLowerCase();
        let totalVisible = 0;
        const items = document.querySelectorAll('.gallery-item');

        items.forEach(item => {
            const title = item.getAttribute('data-title') || '';
            const desc = item.getAttribute('data-desc') || '';

            if (!query || title.includes(query) || desc.includes(query)) {
                item.style.display = 'flex';
                totalVisible++;
            } else {
                item.style.display = 'none';
            }
        });

        const notFoundBanner = document.getElementById('gallery-not-found');
        if (totalVisible === 0) {
            notFoundBanner.classList.remove('hidden');
        } else {
            notFoundBanner.classList.add('hidden');
        }

        updateVisibleIndices();
    }

    document.addEventListener('DOMContentLoaded', () => {
        updateVisibleIndices();
    });
```
- Arti: Mendefinisikan ulang `removeShimmer()`, menyuntikkan daftar foto ke konstanta `galleryData` memakai `@json`, serta mengelola daftar indeks yang sedang tampil (`visibleIndices`) saat pengguna melakukan pencarian.
- Fungsi: `filterGallery()` mencocokkan kata kunci pada `data-title` atau `data-desc`, menampilkan/menyembunyikan `.gallery-item`, mengatur `#gallery-not-found`, lalu memanggil `updateVisibleIndices()` supaya array `visibleIndices` hanya berisi indeks foto yang lolos filter.
- Kegunaan: Menjaga navigasi berikutnya/sebelumnya pada modal lightbox hanya memutar foto yang sedang sesuai dengan kata kunci pencarian.
- Manfaat & Dampak: Deklarasi `function removeShimmer(img)` di baris 190 menimpa helper global `removeShimmer(imgElement)` yang sudah ada di `<head>` `layouts/landing.blade.php` (yang memakai fade-out `opacity-0` 300ms). Akibatnya shimmer di halaman galeri langsung hilang seketika tanpa transisi halus.

#### Baris 267-346: Kontrol lightbox, navigasi sirkular, keyboard, dan animasi CSS lokal
```javascript
    const adminWhatsappNumber = @json($waNumber);

    function openLightbox(index) {
        currentActiveIndex = index;
        const data = galleryData[index];
        if (!data) return;

        document.getElementById('lightbox-img').src = data.foto;
        document.getElementById('lightbox-img').alt = data.judul;
        document.getElementById('lightbox-title').innerText = data.judul;
        document.getElementById('lightbox-desc').innerText = data.deskripsi;

        const customWaMessage = `Halo Admin Asri Boarding House, saya melihat foto ${data.judul} di galeri dan tertarik untuk menanyakan ketersediaan unit atau detail fasilitas tersebut. Terima kasih.`;
        document.getElementById('lightbox-wa-btn').href = `https://wa.me/${adminWhatsappNumber}?text=${encodeURIComponent(customWaMessage)}`;

        const modal = document.getElementById('gallery-lightbox');
        modal.classList.remove('hidden');
        modal.classList.add('flex');
        document.body.style.overflow = 'hidden';
    }

    function closeLightbox() {
        const modal = document.getElementById('gallery-lightbox');
        modal.classList.add('hidden');
        modal.classList.remove('flex');
        document.body.style.overflow = '';
    }

    function nextLightbox() {
        if (visibleIndices.length <= 1) return;
        let position = visibleIndices.indexOf(currentActiveIndex);
        if (position === -1) {
            position = 0;
        } else {
            position = (position + 1) % visibleIndices.length;
        }
        openLightbox(visibleIndices[position]);
    }

    function prevLightbox() {
        if (visibleIndices.length <= 1) return;
        let position = visibleIndices.indexOf(currentActiveIndex);
        if (position === -1) {
            position = visibleIndices.length - 1;
        } else {
            position = (position - 1 + visibleIndices.length) % visibleIndices.length;
        }
        openLightbox(visibleIndices[position]);
    }

    document.getElementById('gallery-lightbox').addEventListener('click', function(e) {
        if (e.target === this) {
            closeLightbox();
        }
    });

    document.addEventListener('keydown', function(e) {
        const modal = document.getElementById('gallery-lightbox');
        if (modal && !modal.classList.contains('hidden')) {
            if (e.key === 'ArrowRight') {
                nextLightbox();
            } else if (e.key === 'ArrowLeft') {
                prevLightbox();
            } else if (e.key === 'Escape') {
                closeLightbox();
            }
        }
    });
</script>

<style>
    @keyframes bounce-slow {
        0%, 100% { transform: translateY(0); }
        50% { transform: translateY(-8px); }
    }
    .animate-bounce-slow {
        animation: bounce-slow 4s ease-in-out infinite;
    }
</style>
@endsection
```
- Arti: Logika buka-tutup modal lightbox, perpindahan foto maju-mundur secara melingkar, penutupan lewat klik area gelap atau tombol `Escape`, serta animasi CSS `bounce-slow` untuk judul halaman.
- Fungsi: `openLightbox()` mengisi elemen modal memakai `innerText` (aman dari XSS), memperbarui tautan WA dengan `encodeURIComponent`, lalu mengunci scroll halaman belakang (`document.body.style.overflow = 'hidden'`). `nextLightbox()` dan `prevLightbox()` memakai operasi modulo pada `visibleIndices` supaya navigasi kembali ke foto pertama setelah foto terakhir (dan sebaliknya). Listener `click` mengecek `e.target === this` agar modal hanya menutup ketika klik jatuh di backdrop gelap, bukan di dalam kartu putih.
- Kegunaan: Memberikan pengalaman galeri foto yang responsif di desktop (panah keyboard dan Escape) maupun sentuhan ponsel.
- Manfaat & Dampak: Pengisian teks modal dengan `innerText` dan serialisasi PHP via `@json(...)` meminimalkan risiko XSS dari judul atau deskripsi galeri yang dimasukkan lewat panel admin. Mengembalikan `document.body.style.overflow = ''` di `closeLightbox()` mencegah halaman macet tidak bisa digulir setelah modal ditutup.

**Catatan Baris Kritis**
- Baris 130: Prop `:cleanWa="$waNumber"` pada `<x-landing.cta-whatsapp>` seharusnya `:waNumber="$waNumber"` agar tidak jatuh ke fallback `config('reservasi.admin_wa')`.
- Baris 190-195: Pendefinisian ulang `function removeShimmer(img)` menimpa fungsi global milik `layouts/landing.blade.php`.
- Baris 200-202 dan 276-277: Pengamanan data galeri yang masuk ke JS sudah memakai `@json(...)` dan ditampilkan via `innerText`, sehingga aman dari injeksi skrip.

## `resources/views/landing/cara-booking.blade.php` (210 baris)

**Konteks File**
Halaman panduan reservasi ini berada pada rute `GET /cara-booking` (`landing.caraBooking`) dari `LandingController::caraBooking()`. Controller tidak mengirimkan koleksi database apa pun karena kontennya statis (4 kartu tahapan booking, 4 pertanyaan akordeon statis, dan blok CTA WhatsApp), sementara `$logoText` dan `$waNumber` masuk lewat `LayoutSettingComposer`.

### Bedah Per Baris / Blok Kode

#### Baris 1-34: Layout dan hero panduan cara booking
```blade
@extends('layouts.landing')

@section('title', 'Cara Booking - ' . $logoText)

@section('content')
<div class="bg-white min-h-screen antialiased text-black">
    
    <!-- HERO SECTION -->
    <section class="relative bg-white border-b-4 border-black py-20 px-6 overflow-hidden">
        <div class="absolute -top-12 -right-12 w-64 h-64 bg-yellow-400 border-4 border-black rotate-12 pointer-events-none opacity-40"></div>
        
        <div class="max-w-6xl mx-auto relative z-10">
            <!-- Back Button -->
            <a id="btn-back-to-home" href="{{ route('landing.index') }}" class="inline-flex items-center gap-2 bg-white text-black border-4 border-black px-4 py-3 min-h-[44px] font-black text-xs uppercase tracking-wider neo-btn-shadow neo-btn-interactive mb-10">
                ← Kembali ke Beranda
            </a>

            <div class="text-center">
                <span class="inline-block py-2 px-5 bg-black text-yellow-400 border-4 border-black text-xs font-black uppercase tracking-widest mb-8 neo-btn-shadow">
                    PANDUAN LENGKAP RESERVASI
                </span>
                
                <h1 id="page-heading-cara-booking" class="text-4xl sm:text-6xl font-black uppercase tracking-tighter text-black leading-none mb-8">
                    <span class="bg-yellow-400 border-4 border-black px-6 py-3 inline-block -rotate-1 my-2 neo-card-shadow">
                        CARA BOOKING KOST ⚡
                    </span>
                </h1>
                
                <p class="text-base sm:text-xl font-bold border-4 border-black bg-white p-6 neo-card-shadow max-w-3xl mx-auto mb-10 leading-relaxed text-black">
                    Ikuti 4 langkah mudah di bawah ini untuk memesan kamar kost impian Anda secara instan, aman, dan otomatis 24 jam non-stop.
                </p>
            </div>
        </div>
    </section>
```
- Arti: Pembuka halaman panduan cara booking berisi tombol kembali `#btn-back-to-home`, lencana judul, heading utama `#page-heading-cara-booking`, dan ringkasan singkat proses pemesanan.
- Fungsi: Menampilkan tajuk statis dalam kerangka `layouts.landing` dengan ornamen persegi kuning miring di sudut kanan atas.
- Kegunaan: Memberi orientasi awal kepada calon penyewa sebelum membaca rincian 4 langkah pemesanan.
- Manfaat & Dampak: Elemen dekoratif di baris 10 menggunakan `pointer-events-none` supaya tidak menghalangi interaksi di pojok kanan atas.

#### Baris 36-173: Empat kartu stepper tahapan pemesanan
```blade
    <!-- STEPPER SECTION -->
    <section class="max-w-6xl mx-auto px-6 py-20">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            
            <!-- Step 1: Pilih & Cek Kamar (baris 40-71) -->
            <div class="bg-white border-4 border-black p-6 neo-card-shadow flex flex-col justify-between items-start gap-4 transition-all hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[4px_4px_0px_0px_#000000] group">
                ...
                <h3 class="text-xl font-black uppercase tracking-tight text-black mb-2">Pilih &amp; Cek Kamar</h3>
                ...
            </div>

            <!-- Step 2: Isi Data Diri (baris 73-104) -->
            <!-- Step 3: Bayar Instan (baris 106-137) -->
            <!-- Step 4: Terima Nota (baris 139-170) -->
            ...
        </div>
    </section>
```
- Arti: Grid responsif (1 kolom mobile, 2 kolom tablet, 4 kolom desktop) yang menjabarkan 4 tahapan reservasi: Pilih & Cek Kamar, Isi Data Diri, Bayar Instan, dan Terima Nota.
- Fungsi: Masing-masing kartu tersusun dari nomor langkah dalam kotak kuning, ikon SVG inline dengan animasi `group-hover:scale-110`, deskripsi singkat, daftar 3 poin centang, dan pita catatan kecil di bagian bawah (tips tipe VIP, enkripsi data, DP minimal 30%, dan aktivasi kode akses saat masa sewa mulai).
- Kegunaan: Menjelaskan ekspektasi proses dari awal memilih kamar hingga menerima invoice PDF dan kode akses check-in.
- Manfaat & Dampak: Semua konten ditulis statis di Blade tanpa query database sehingga rendering cepat, meski perubahan kebijakan bisnis (seperti persentase DP minimal 30%) perlu disunting manual di file ini agar tetap sinkron dengan `config('reservasi.dp_percentage')`.

#### Baris 175-210: Akordeon tanya jawab booking dan CTA WhatsApp
```blade
    <!-- BOOKING FAQ ACCORDION SECTION -->
    <section class="bg-gray-50 border-t-4 border-b-4 border-black py-20 px-6">
        <div class="max-w-4xl mx-auto">
            <div class="text-center mb-16">
                <span class="inline-block py-1 px-3 bg-black text-yellow-400 border-2 border-black text-[10px] font-black uppercase tracking-widest mb-4">
                    TANYA JAWAB BOOKING
                </span>
                <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight text-black">
                    Hal Penting Seputar Pemesanan ❓
                </h2>
                <p class="text-xs sm:text-sm font-semibold text-gray-700 mt-4 max-w-xl mx-auto">
                    Ketahui informasi dasar ini sebelum melakukan pemesanan agar transaksi Anda berjalan dengan lancar dan aman.
                </p>
            </div>

            <!-- Accordion List using AlpineJS -->
            <div x-data="{ active: null }" class="space-y-6">
                <x-landing.faq-item :index="1" pertanyaan="Bagaimana cara pembayaran DP atau Pelunasan?" jawaban="Pembayaran dapat diselesaikan langsung secara online menggunakan gateway pembayaran Midtrans Snap. Anda bisa memilih metode Transfer Bank (Virtual Account Mandiri, BCA, BNI, BRI), E-Wallet (GoPay, ShopeePay), QRIS, atau Kartu Kredit. Pembayaran Anda akan otomatis terverifikasi oleh sistem secara real-time tanpa perlu konfirmasi manual atau mengirimkan struk transfer." />
                <x-landing.faq-item :index="2" pertanyaan="Berapa lama batas waktu pembayaran setelah mengisi formulir?" jawaban="Setelah Anda menekan tombol 'Pesan' dan mengisi form data diri, Anda diberikan batas waktu maksimal 24 jam untuk menyelesaikan pembayaran DP (minimal 30%) atau pembayaran lunas. Jika dalam batas waktu tersebut pembayaran belum diterima, sistem kami akan membatalkan pemesanan Anda secara otomatis guna melepaskan kuota kamar kembali ke katalog." />
                <x-landing.faq-item :index="3" pertanyaan="Apakah saya bisa melakukan pembatalan booking?" jawaban="Ya, Anda dapat mengajukan pembatalan reservasi melalui portal/dashboard penyewa sebelum check-in dilakukan. Harap diperhatikan bahwa sesuai kebijakan operasional Kost Asri, pembayaran Uang Muka (DP) yang telah dibayarkan bersifat non-refundable (tidak dapat dikembalikan dengan alasan apapun) untuk kompensasi penutupan sewa kamar dari publik." />
                <x-landing.faq-item :index="4" pertanyaan="Bagaimana cara mendapatkan Kode Akses Kamar digital?" jawaban="Setelah status pemesanan Anda dinyatakan sukses (baik melalui status pembayaran DP terverifikasi atau Lunas), sistem akan secara otomatis menerbitkan Nota Pembayaran PDF resmi beserta Kode Akses Kamar digital Anda. Informasi ini dikirimkan via WhatsApp resmi serta email Anda. Kode akses digital tersebut dapat Anda gunakan untuk masuk ke dalam area kost pada hari pertama masa sewa dimulai." />
            </div>
        </div>
    </section>

    <!-- CTA SECTION -->
    <x-landing.cta-whatsapp 
        title="SIAP MEMESAN KAMAR KOST IMPIAN?" 
        subtitle="Kamar kost premium di Semarang dengan fasilitas lengkap dan keamanan 24 jam sangat diminati. Pesan kamar pilihan Anda sekarang sebelum kehabisan slot kuota!"
        message="Halo Admin Asri Boarding House, saya sedang membaca panduan cara booking dan ingin menanyakan beberapa detail mengenai proses reservasi kamar. Terima kasih."
        buttonText="Tanya Admin via WhatsApp 💬"
        :cleanWa="$waNumber"
    />

</div>
@endsection
```
- Arti: Daftar 4 pertanyaan penting khusus transaksi pemesanan memakai komponen `<x-landing.faq-item>` di dalam state Alpine `x-data="{ active: null }"`, ditutup dengan blok CTA WhatsApp.
- Fungsi: Setiap `<x-landing.faq-item>` menerima `:index` unik (1 sampai 4) serta prop `pertanyaan` dan `jawaban` hardcoded. Di dalam komponen tersebut, teks jawaban di-escape lalu dikonversi baris barunya via `{!! nl2br(e($jawaban)) !!}`.
- Kegunaan: Menjawab keraguan terbesar calon penyewa terkait metode pembayaran Midtrans, tenggat 24 jam, aturan pembatalan/DP hangus, dan penerimaan kode akses.
- Manfaat & Dampak: Baris 206 kembali mengirim `:cleanWa="$waNumber"` ke `<x-landing.cta-whatsapp>`, sehingga nomor tujuan WA di tombol CTA ini jatuh ke nilai default `config('reservasi.admin_wa')` alih-alih nilai `$waNumber` dari database pengaturan.

**Catatan Baris Kritis**
- Baris 206: Nama prop `:cleanWa="$waNumber"` tidak sesuai dengan definisi `@props(['waNumber' => null])` di `cta-whatsapp.blade.php`.
- Baris 192-195: Konten aturan pembayaran (batas 24 jam, DP 30%, kebijakan non-refundable) ditulis keras di view; perubahan aturan di backend perlu diikuti pembaruan teks di sini agar tidak menyesatkan calon penyewa.

## `resources/views/landing/testimoni.blade.php` (35 baris)

**Konteks File**
Halaman ini menampilkan daftar ulasan penyewa kost pada rute `GET /testimoni` (`landing.testimoni`) yang dilayani `LandingController::testimoni()`. Controller mengirimkan `$reviews` berupa objek paginator (`CustomerReview::latest()->paginate(10)`), sedangkan `$logoText` disuntikkan lewat `LayoutSettingComposer`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Layout, tombol kembali, dan header halaman testimoni
```blade
@extends('layouts.landing')

@section('title', 'Testimoni - ' . $logoText)

@section('content')
<div class="bg-white min-h-screen antialiased text-black">
    
    <!-- CONTENT -->
    <section class="max-w-6xl mx-auto px-6 py-20">
        <!-- Back Button -->
        <a href="{{ route('landing.index') }}" class="inline-flex items-center gap-2 bg-white text-black border-4 border-black px-4 py-3 min-h-[44px] font-black text-xs uppercase tracking-wider neo-btn-shadow neo-btn-interactive mb-10">
            ← Kembali ke Beranda
        </a>

        <div class="text-center mb-16">
            <h1 id="page-heading-testimoni" class="text-4xl sm:text-6xl font-black uppercase tracking-tighter text-black inline-block border-b-4 border-black pb-2 bg-yellow-400 px-6 py-2 border-4 border-black neo-btn-shadow">
                TESTIMONI PENYEWA KOST 💬
            </h1>
            <p class="text-black font-bold mt-6 text-sm sm:text-base max-w-xl mx-auto">Ulasan asli dari rekan-rekan mahasiswa dan pekerja perantau yang tinggal di Asri Boarding House.</p>
        </div>
```
- Arti: Mewarisi `layouts.landing`, mengatur judul dokumen, menampilkan tombol balik ke beranda, serta judul besar halaman testimoni.
- Fungsi: Menyusun header konsisten dengan halaman publik lainnya menggunakan `#page-heading-testimoni`.
- Kegunaan: Memberi halaman tujuan penuh dari tombol "Lihat Semua Ulasan" yang ada di beranda.
- Manfaat & Dampak: Tidak ada query tambahan di header; seluruh teks profil memakai konfigurasi layout yang sudah di-cache per request.

#### Baris 22-35: Grid kartu ulasan dan empty state
```blade
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            @forelse($reviews as $review)
                <x-landing.review-card :review="$review" />
            @empty
                <div class="text-center py-10 bg-yellow-50 border-4 border-black col-span-full max-w-md mx-auto my-4 neo-card-shadow">
                    <span class="text-4xl block mb-3">💬</span>
                    <p class="text-black font-black uppercase text-xs">Belum ada review pelanggan yang ditampilkan.</p>
                </div>
            @endforelse
        </div>
    </section>

</div>
@endsection
```
- Arti: Merender setiap ulasan dalam `$reviews` memakai komponen `<x-landing.review-card>`, atau kotak kuning bila belum ada ulasan.
- Fungsi: Loop `@forelse` mencetak maksimal 10 kartu (sesuai `TESTIMONI_PAGINATION_LIMIT = 10` di controller). Namun view ini tidak memiliki pemanggilan `{{ $reviews->links() }}` di bawah grid.
- Kegunaan: Menampilkan kumpulan testimoni penyewa kost secara rapi dalam 3 kolom pada layar medium ke atas.
- Manfaat & Dampak: Karena `links()` tidak dirender di sini, ketika jumlah ulasan di database melebihi 10 data, pengunjung hanya bisa melihat 10 ulasan terbaru kecuali mengetik `?page=2` secara manual di URL. Menambahkan blok `@if($reviews->hasPages())` seperti di `kamar-list.blade.php` akan menutup celah navigasi tersebut.

**Catatan Baris Kritis**
- Baris 23-31: Tidak ada kontrol paginasi (`{{ $reviews->links() }}`) padahal `LandingController::testimoni()` sudah mengirim `LengthAwarePaginator` per 10 item; selain itu file ini murni presentasi datar tanpa jalur keamanan kritis.

## `resources/views/landing/tentang-kami.blade.php` (209 baris)

**Konteks File**
Halaman profil kost ini melayani rute `GET /tentang-kami` (`landing.tentangKami`) yang dirender oleh `LandingController::tentangKami()`. Controller tidak meneruskan data model secara langsung karena seluruh teks dinamis (`$aboutTitle`, `$aboutDescription`, `$aboutVisi`, `$aboutMisi1` sampai `$aboutMisi4`, `$contactAddress`, `$waNumber`, dan `$logoText`) berasal dari `LayoutSettingComposer` yang menarik tabel `settings` dengan fallback ke `config/settings.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-35: Layout dan hero profil kost
```blade
@extends('layouts.landing')

@section('title', 'Tentang Kami - ' . $logoText)

@section('content')
<div class="bg-white min-h-screen antialiased text-black">
    

    <!-- CONTENT: Hero Section -->
    <section class="relative bg-white border-b-4 border-black py-20 px-6 overflow-hidden">
        <div class="absolute -top-12 -right-12 w-64 h-64 bg-yellow-400 border-4 border-black rotate-12 pointer-events-none opacity-40"></div>
        
        <div class="max-w-6xl mx-auto relative z-10">
            <!-- Back Button -->
            <a href="{{ route('landing.index') }}" class="inline-flex items-center gap-2 bg-white text-black border-4 border-black px-4 py-3 min-h-[44px] font-black text-xs uppercase tracking-wider neo-btn-shadow neo-btn-interactive mb-10">
                ← Kembali ke Beranda
            </a>

            <div class="text-center">
                <span class="inline-block py-2 px-5 bg-black text-yellow-400 border-4 border-black text-xs font-black uppercase tracking-widest mb-8 neo-btn-shadow">
                    PROFIL KOST ASRI
                </span>
                
                <h1 id="page-heading-tentang-kami" class="text-4xl sm:text-6xl font-black uppercase tracking-tighter text-black leading-none mb-8">
                    <span class="bg-yellow-400 border-4 border-black px-6 py-3 inline-block -rotate-1 my-2 neo-card-shadow">
                        {{ strtoupper($aboutTitle) }} ⚡
                    </span>
                </h1>
                
                <p class="text-base sm:text-xl font-bold border-4 border-black bg-white p-6 neo-card-shadow max-w-3xl mx-auto mb-10 leading-relaxed text-black text-left">
                    {{ $aboutDescription }}
                </p>
            </div>
        </div>
    </section>
```
- Arti: Bagian tajuk halaman Tentang Kami yang menampilkan judul dan narasi profil dari pengaturan konten admin.
- Fungsi: `strtoupper($aboutTitle)` dan `$aboutDescription` dicetak melalui `{{ }}` (HTML-escaped) dari variabel View Composer.
- Kegunaan: Memperkenalkan latar belakang Asri Boarding House kepada pengunjung yang ingin mengenal pengelola sebelum memesan.
- Manfaat & Dampak: Admin dapat mengubah teks profil langsung dari panel Pengaturan Konten tanpa menyentuh kode Blade.

#### Baris 37-73: Seksi visi dan 4 poin misi dinamis
```blade
    <!-- CONTENT: Visi & Misi Section -->
    <section class="max-w-6xl mx-auto px-6 py-20 border-b-4 border-black">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-10">
            <!-- Visi Card -->
            <div class="bg-white border-4 border-black p-8 neo-card-shadow relative overflow-hidden transition-all duration-200 hover:translate-x-[2px] hover:translate-y-[2px]">
                <div class="w-12 h-12 border-4 border-black bg-yellow-400 flex items-center justify-center mb-6 text-2xl shadow-[3px_3px_0px_0px_#000000] font-black">👁️</div>
                <h2 class="text-2xl sm:text-3xl font-black uppercase tracking-tight text-black mb-4">VISI KAMI</h2>
                <p class="text-gray-800 text-sm sm:text-base leading-relaxed font-semibold">
                    {{ $aboutVisi }}
                </p>
            </div>

            <!-- Misi Card -->
            <div class="bg-white border-4 border-black p-8 neo-card-shadow relative overflow-hidden transition-all duration-200 hover:translate-x-[2px] hover:translate-y-[2px]">
                <div class="w-12 h-12 border-4 border-black bg-yellow-400 flex items-center justify-center mb-6 text-2xl shadow-[3px_3px_0px_0px_#000000] font-black">🚀</div>
                <h2 class="text-2xl sm:text-3xl font-black uppercase tracking-tight text-black mb-4">MISI KAMI</h2>
                <ul class="space-y-3.5 text-gray-800 text-sm sm:text-base font-semibold">
                    <li class="flex items-start gap-2.5">
                        <span class="text-yellow-500 font-black">⚡</span>
                        <span>{{ $aboutMisi1 }}</span>
                    </li>
                    <li class="flex items-start gap-2.5">
                        <span class="text-yellow-500 font-black">⚡</span>
                        <span>{{ $aboutMisi2 }}</span>
                    </li>
                    <li class="flex items-start gap-2.5">
                        <span class="text-yellow-500 font-black">⚡</span>
                        <span>{{ $aboutMisi3 }}</span>
                    </li>
                    <li class="flex items-start gap-2.5">
                        <span class="text-yellow-500 font-black">⚡</span>
                        <span>{{ $aboutMisi4 }}</span>
                    </li>
                </ul>
            </div>
        </div>
    </section>
```
- Arti: Dua kartu sejajar berisi pernyataan Visi di kiri dan daftar 4 poin Misi di kanan.
- Fungsi: Menampilkan `$aboutVisi`, `$aboutMisi1`, `$aboutMisi2`, `$aboutMisi3`, dan `$aboutMisi4` yang masing-masing diambil dari kunci `about_visi` dan `about_misi_1..4` di `LayoutSettingComposer`.
- Kegunaan: Menyampaikan nilai operasional kost yang bisa diperbarui admin dari menu Pengaturan Konten.
- Manfaat & Dampak: Karena jumlah poin misi dipecah ke 4 variabel terpisah dan langsung dirender tanpa `@if`, bila salah satu kunci diset menjadi string kosong di masa depan (dan tidak terkena operator `?:` fallback), ikon petir tetap muncul dengan teks kosong; saat ini `LayoutSettingComposer` sudah menjaganya dengan operator `?:` ke nilai default.

#### Baris 75-137: Seksi 4 keunggulan dan kartu profil pemilik kost
```blade
    <!-- CONTENT: Keunggulan Section -->
    <section class="max-w-6xl mx-auto px-6 py-20 border-b-4 border-black">
        <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight inline-block border-b-4 border-black pb-2 bg-yellow-400 px-6 py-2 border-4 border-black neo-btn-shadow">
                MENGAPA MEMILIH KAMI? 🌟
            </h2>
            <p class="text-black font-bold mt-6 text-sm sm:text-base">Keunggulan utama Asri Boarding House dibanding kos-kosan konvensional lainnya.</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <!-- 4 kartu keunggulan statis: Lokasi Strategis, Koneksi Wi-Fi Cepat, Keamanan CCTV 24/7, Pembayaran Digital -->
            ...
        </div>
    </section>

    <!-- CONTENT: Pemilik Kost Section -->
    <section class="max-w-6xl mx-auto px-6 py-20 border-b-4 border-black">
        <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight inline-block border-b-4 border-black pb-2">
                PEMILIK KOST 🤝
            </h2>
            <p class="text-black font-bold mt-4 text-sm sm:text-base">Siap melayani kebutuhan dan memberikan kenyamanan tinggal terbaik bagi Anda.</p>
        </div>

        <div class="flex justify-center">
            <!-- Member 1 -->
            <div class="bg-white p-6 border-4 border-black neo-card-shadow flex flex-col items-center text-center transition-all duration-200 hover:translate-x-[2px] hover:translate-y-[2px] max-w-md w-full">
                <div class="w-24 h-24 border-4 border-black bg-yellow-400 flex items-center justify-center mb-6 text-4xl shadow-[4px_4px_0px_0px_#000000] font-black">👨‍💼</div>
                <h3 class="font-black text-black uppercase tracking-tight text-lg mb-1">Pak Asep (48 Tahun)</h3>
                <span class="text-[10px] font-black uppercase bg-black text-white px-2 py-0.5 border border-black mb-3">Owner & Founder</span>
                <p class="text-gray-800 text-xs leading-relaxed font-bold mb-4">Menggagas konsep Kost Asri dengan visi hunian yang mengutamakan ketenteraman dan kenyamanan kekeluargaan.</p>
                <div class="border-t-2 border-black pt-3 w-full text-left text-xs font-bold text-gray-700">
                    <span class="block text-black font-black uppercase mb-1">📍 Lokasi Kost:</span>
                    {{ $contactAddress }}
                </div>
            </div>
        </div>
    </section>
```
- Arti: Menampilkan 4 kartu keunggulan kost yang statis diikuti kartu profil pemilik ("Pak Asep (48 Tahun)") yang memuat alamat dinamis `{{ $contactAddress }}`.
- Fungsi: Sebagian besar blok ini berupa markup presentasi statis; hanya baris 133 yang mengonsumsi data pengaturan dinamis `$contactAddress`.
- Kegunaan: Memberi sentuhan personal tentang pemilik kost sekaligus menegaskan lokasi dan keunggulan utama hunian.
- Manfaat & Dampak: Karena nama dan usia pemilik ditulis langsung di HTML, pembaruan profil pengelola hanya bisa dilakukan lewat perubahan file template.

#### Baris 139-209: Galeri tipe kamar statis, CTA WhatsApp, dan skrip `removeShimmer`
```blade
    <!-- CONTENT: Gallery Section -->
    <section class="max-w-6xl mx-auto px-6 py-20">
        <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight inline-block border-b-4 border-black pb-2 bg-yellow-400 px-6 py-2 border-4 border-black neo-btn-shadow">
                GALERI HUNIAN KAMI 📸
            </h2>
            <p class="text-black font-bold mt-6 text-sm sm:text-base">Melihat lebih dekat lingkungan dan suasana tipe kamar di Asri Boarding House.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Galeri 1: VIP (baris 150-160), Galeri 2: Deluxe (baris 163-173), Galeri 3: Standar (baris 176-186) -->
            <div class="border-4 border-black neo-card-shadow overflow-hidden bg-white group hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[4px_4px_0px_0px_#000000] transition-all duration-200">
                <div class="h-64 bg-yellow-50 relative overflow-hidden">
                    <div class="absolute inset-0 bg-yellow-100 animate-pulse pointer-events-none shimmer-placeholder"></div>
                    <img src="https://images.unsplash.com/photo-1618773928121-c32242e63f39?auto=format&fit=crop&w=600&q=80" alt="Kamar VIP" loading="lazy" onload="removeShimmer(this)" onerror="removeShimmer(this)" class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105">
                    <span class="absolute top-4 left-4 bg-black text-white text-[10px] font-black px-3 py-1.5 border-2 border-white uppercase tracking-widest">Kamar VIP</span>
                </div>
                <div class="p-5 border-t-4 border-black">
                    <h4 class="font-black text-lg text-black uppercase mb-1">Hunian Tipe VIP</h4>
                    <p class="text-xs text-gray-800 font-semibold leading-relaxed">Kamar terluas dengan fasilitas termewah, kamar mandi dalam premium, smart TV, AC, kulkas, dan spring bed berukuran besar.</p>
                </div>
            </div>
            ...
        </div>

        <!-- CTA Section -->
        <x-landing.cta-whatsapp 
            title="Tunggu Apa Lagi? Gabung Bersama Kami!"
            subtitle="Dapatkan pengalaman tinggal terbaik yang mendukung fokus belajar dan kerja Anda dengan proses pemesanan digital cepat."
            message="Halo Admin Asri Boarding House, saya ingin menanyakan informasi lebih lanjut mengenai profil dan layanan hunian di Kost Asri. Terima kasih."
            buttonText="Tanya via WhatsApp 💬"
            :cleanWa="$waNumber"
        />
    </section>

</div>

<script>
    function removeShimmer(img) {
        const placeholder = img.previousElementSibling;
        if (placeholder && placeholder.classList.contains('shimmer-placeholder')) {
            placeholder.remove();
        }
    }
</script>
@endsection
```
- Arti: Tiga kartu ilustrasi tipe kamar (VIP, Deluxe, Standar) yang mengambil gambar statis Unsplash dengan efek shimmer loader, blok CTA WhatsApp, dan skrip `removeShimmer()` lokal.
- Fungsi: Setiap `<img>` memanggil `removeShimmer(this)` saat selesai dimuat atau gagal dimuat agar lapisan `.shimmer-placeholder` dihapus dari DOM. Komponen `<x-landing.cta-whatsapp>` di baris 190-196 kembali menutup halaman dengan ajakan cek kamar dan chat WA.
- Kegunaan: Menunjukkan gambaran ringkas perbedaan tiga kelas kamar langsung di halaman profil sebelum pengunjung berpindah ke katalog kamar.
- Manfaat & Dampak: Sama seperti di `galeri.blade.php`, baris 195 mengirim `:cleanWa="$waNumber"` (seharusnya `:waNumber="$waNumber"`), dan skrip `removeShimmer` di baris 202-207 menimpa versi global bertransisi `opacity-0` yang sudah disediakan `layouts/landing.blade.php`.

**Catatan Baris Kritis**
- Baris 195: Prop `:cleanWa="$waNumber"` pada `<x-landing.cta-whatsapp>` tidak cocok dengan `@props(['waNumber' => null])`, sehingga tombol WhatsApp menggunakan fallback `config('reservasi.admin_wa')`.
- Baris 202-207: Deklarasi `removeShimmer(img)` menduplikasi sekaligus menimpa fungsi global `removeShimmer` di `layouts/landing.blade.php`.

## `resources/views/landing/faq.blade.php` (107 baris)

**Konteks File**
Halaman pusat bantuan ini menangani rute `GET /faq` (`landing.faq`) melalui `LandingController::faq()`. Controller mengirimkan koleksi lengkap `$faqs` (`Faq::aktif()->get()`), sedangkan `$logoText` dan `$waNumber` disediakan oleh `LayoutSettingComposer`. Pencarian kata kunci maupun buka-tutup akordeon dijalankan sepenuhnya di browser memakai Alpine.js.

### Bedah Per Baris / Blok Kode

#### Baris 1-34: Layout dan hero pusat bantuan FAQ
```blade
@extends('layouts.landing')

@section('title', 'Tanya Jawab (FAQ) - ' . $logoText)

@section('content')
<div class="bg-white min-h-screen antialiased text-black">
    
    <!-- CONTENT: Hero Section -->
    <section class="relative bg-white border-b-4 border-black py-20 px-6 overflow-hidden">
        <div class="absolute -top-12 -right-12 w-64 h-64 bg-yellow-400 border-4 border-black rotate-12 pointer-events-none opacity-40"></div>
        
        <div class="max-w-6xl mx-auto relative z-10">
            <!-- Back Button -->
            <a href="{{ route('landing.index') }}" class="inline-flex items-center gap-2 bg-white text-black border-4 border-black px-4 py-3 min-h-[44px] font-black text-xs uppercase tracking-wider neo-btn-shadow neo-btn-interactive mb-10">
                ← Kembali ke Beranda
            </a>

            <div class="text-center">
                <span class="inline-block py-2 px-5 bg-black text-yellow-400 border-4 border-black text-xs font-black uppercase tracking-widest mb-8 neo-btn-shadow">
                    FAQ - TANYA JAWAB
                </span>
                
                <h1 id="page-heading-faq" class="text-4xl sm:text-6xl font-black uppercase tracking-tighter text-black leading-none mb-8">
                    <span class="bg-yellow-400 border-4 border-black px-6 py-3 inline-block -rotate-1 my-2 neo-card-shadow">
                        Pusat Bantuan FAQ ⚡
                    </span>
                </h1>
                
                <p class="text-base sm:text-xl font-bold border-4 border-black bg-white p-6 neo-card-shadow max-w-3xl mx-auto mb-10 leading-relaxed text-black">
                    Berikut adalah kumpulan pertanyaan yang paling sering diajukan mengenai fasilitas, proses booking, pembayaran, serta aturan tinggal di Asri Boarding House. Klik pada pertanyaan untuk membuka detail jawaban.
                </p>
            </div>
        </div>
    </section>
```
- Arti: Tajuk halaman Pusat Bantuan FAQ lengkap dengan tombol pulang ke beranda dan panduan singkat cara memakai akordeon.
- Fungsi: Merender struktur pembuka halaman dengan ID `#page-heading-faq` dan gaya seragam bersama halaman landing lainnya.
- Kegunaan: Menjadi rujukan utama bagi pengunjung yang memiliki pertanyaan rinci soal aturan kost, fasilitas, dan pembayaran.
- Manfaat & Dampak: Tidak memuat skrip tambahan di bagian hero sehingga halaman cepat dirender.

#### Baris 36-77: Penanganan data kosong dan bar pencarian FAQ berbasis Alpine.js
```blade
    <!-- CONTENT: FAQ List Section -->
    <section class="max-w-4xl mx-auto px-6 py-20">
        @if($faqs->isEmpty())
            <div class="text-center py-16 border-4 border-black bg-yellow-50 max-w-md mx-auto my-8 neo-card-shadow">
                <span class="text-5xl block mb-4">📭</span>
                <p class="text-black font-black uppercase text-sm">Saat ini belum ada data FAQ yang dipublikasikan.</p>
            </div>
        @else
            <!-- Search FAQ Bar using AlpineJS -->
            <div class="mb-12" x-data="{
                search: '',
                filterFaqs() {
                    let q = this.search.toLowerCase().trim();
                    let visibleCount = 0;
                    document.querySelectorAll('.faq-item').forEach(el => {
                        let text = el.getAttribute('data-search') || '';
                        if (!q || text.includes(q)) {
                            el.style.display = 'block';
                            visibleCount++;
                        } else {
                            el.style.display = 'none';
                        }
                    });
                    let notFound = document.getElementById('faq-not-found');
                    if (notFound) {
                        if (visibleCount === 0) {
                            notFound.classList.remove('hidden');
                        } else {
                            notFound.classList.add('hidden');
                        }
                    }
                }
            }">
                <div class="bg-white border-4 border-black p-4 neo-card-shadow flex items-center">
                    <span class="mr-3 text-xl">🔍</span>
                    <input type="text" 
                           x-model="search"
                           @input="filterFaqs()"
                           placeholder="Cari pertanyaan atau kata kunci bantuan..." 
                           class="w-full bg-transparent border-none focus:outline-none focus:ring-0 text-sm font-bold text-black placeholder-gray-500">
                </div>
            </div>
```
- Arti: Jika belum ada FAQ aktif, tampilkan kotak kosong; bila tersedia, tampilkan kolom pencarian instan yang dikendalikan langsung lewat `x-data` Alpine.js.
- Fungsi: Input diikat ke properti reaktif `search` via `x-model="search"` dan memicu `filterFaqs()` setiap `@input`. Fungsi tersebut menyisir seluruh elemen `.faq-item` dan memeriksa apakah atribut `data-search` (gabungan lowercase pertanyaan dan jawaban yang dibentuk `<x-landing.faq-item>`) mengandung kata kunci `q`. Bila `visibleCount === 0`, banner `#faq-not-found` dibuka.
- Kegunaan: Mempercepat pengunjung menemukan jawaban spesifik (seperti "jam malam", "parkir", atau "DP") tanpa membuka satu per satu item akordeon.
- Manfaat & Dampak: Penyaringan dilakukan langsung di DOM tanpa round-trip ke server. Jika kelas `.faq-item` atau atribut `data-search` di komponen `faq-item.blade.php` suatu saat diganti, fitur pencarian di blok ini akan berhenti menyaring item.

#### Baris 79-107: Daftar akordeon FAQ, banner tidak ditemukan, dan CTA WhatsApp
```blade
            <!-- Accordion List -->
            <div x-data="{ active: null }" class="space-y-6">
                @foreach($faqs as $index => $faq)
                    <x-landing.faq-item :index="$index" :pertanyaan="$faq->pertanyaan" :jawaban="$faq->jawaban" />
                @endforeach

                <!-- FAQ Not Found Banner -->
                <div id="faq-not-found" class="hidden text-center py-16 border-4 border-black bg-yellow-100 max-w-md mx-auto my-8 neo-card-shadow">
                    <span class="text-5xl block mb-4">🔎</span>
                    <h4 class="font-black text-black text-xl mb-2 uppercase tracking-tight">Pertanyaan Tidak Ditemukan</h4>
                    <p class="text-black font-semibold text-xs px-6 leading-relaxed">
                        Maaf, tidak ada FAQ yang cocok dengan pencarian kata kunci Anda. Silakan coba kata kunci lain atau klik tombol hubungi admin di bawah.
                    </p>
                </div>
            </div>
        @endif

        <!-- CTA Section -->
        <x-landing.cta-whatsapp 
            title="Masih Punya Pertanyaan Lain?"
            subtitle="Tim Customer Service kami siap melayani Anda 24 jam untuk menjawab segala pertanyaan seputar Kost Asri."
            message="Halo Admin Asri Boarding House, saya memiliki pertanyaan khusus mengenai ketentuan tinggal yang belum tercantum di halaman FAQ. Mohon informasinya. Terima kasih."
            buttonText="Hubungi Admin via WhatsApp 💬"
            :cleanWa="$waNumber"
        />
    </section>

</div>
@endsection
```
- Arti: Merender seluruh item `$faqs` dalam satu lingkup akordeon Alpine (`x-data="{ active: null }"`), menyertakan banner `#faq-not-found`, lalu menutup dengan kotak CTA WhatsApp.
- Fungsi: Masing-masing `<x-landing.faq-item>` memakai `$index` untuk mencocokkan status `active`, sehingga membuka satu pertanyaan otomatis menutup pertanyaan lain. Komponen `<x-landing.cta-whatsapp>` tetap tampil di luar blok `@if($faqs->isEmpty())` agar pengunjung masih punya jalan menghubungi admin sekalipun daftar FAQ kosong.
- Kegunaan: Memberi akses baca FAQ yang teratur serta jalur eskalasi ke admin bila pertanyaan belum terjawab.
- Manfaat & Dampak: Di baris 102 kembali tertulis `:cleanWa="$waNumber"` alih-alih `:waNumber="$waNumber"`, sehingga nomor WA pada komponen CTA ini memakai konfigurasi fallback `config('reservasi.admin_wa')`.

**Catatan Baris Kritis**
- Baris 50-58: `filterFaqs()` memanipulasi `el.style.display` secara langsung di luar siklus reaktivitas Alpine untuk `.faq-item` yang ada di blok `x-data` terpisah; ini tetap bekerja stabil selama kelas `.faq-item` dan `data-search` di komponen `faq-item.blade.php` tidak diubah.
- Baris 102: Prop `:cleanWa="$waNumber"` tidak dikenali `@props` milik `<x-landing.cta-whatsapp>` (seharusnya `:waNumber="$waNumber"`).

## `resources/views/reservasi/index.blade.php` (149 baris)

**Konteks File**
Halaman ini menampilkan ringkasan dan riwayat pemesanan kamar milik penyewa yang sedang login pada rute `GET /penyewa/reservasi/pemesanan` (`penyewa.reservasi.index`), dilayani oleh `App\Http\Controllers\Penyewa\ReservasiController::index()`. Berbeda dari halaman publik yang memakai `@extends('layouts.landing')`, seluruh tampilan di folder `reservasi/` memakai komponen `<x-app-layout>` milik portal terautentikasi dan menerima 4 angka agregat statistik (`$totalPemesanan`, `$menungguBayar`, `$pemesananAktif`, `$pemesananBatal`) serta paginator `$reservasi` (10 baris per halaman dengan relasi `kamar`).

### Bedah Per Baris / Blok Kode

#### Baris 1-16: Layout portal penyewa, slot header, dan notifikasi sukses
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black uppercase tracking-wider">
            {{ __('Riwayat Pemesanan Kamar') }}
        </h2>
    </x-slot>

    <div class="py-12 bg-white dark:bg-slate-900 min-h-screen">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
            
            @if(session('success'))
                <div class="p-4 bg-yellow-400 text-black border-4 border-black font-black uppercase tracking-wide shadow-[4px_4px_0px_0px_#000000] text-sm">
                    {{ session('success') }}
                </div>
            @endif
```
- Arti: Membungkus halaman riwayat reservasi di dalam layout aplikasi utama `<x-app-layout>`, mengisi judul header, dan menampilkan banner kuning bila ada flash message `session('success')`.
- Fungsi: Slot `header` ditempatkan oleh `layouts/app.blade.php` di bawah bilah navigasi, sementara kelas `dark:bg-slate-900` menyesuaikan latar belakang ketika penyewa mengaktifkan mode gelap.
- Kegunaan: Memberi umpan balik visual setelah aksi yang mengarah balik ke daftar pemesanan dan menjaga konsistensi navigasi portal penyewa.
- Manfaat & Dampak: Menggunakan `{{ session('success') }}` memastikan teks flash selalu ter-escape dari karakter HTML berbahaya.

#### Baris 18-75: Empat kartu statistik ringkasan pemesanan
```blade
            <!-- Statistics Summary Cards -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                <!-- Card 1: Total Pemesanan (baris 20-32) -->
                <div class="bg-cyan-300 dark:bg-cyan-950 p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] transition-all duration-200 hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000000] dark:hover:shadow-[6px_6px_0px_0px_#ffffff]">
                    <div class="flex items-center justify-between">
                        <div class="text-xs font-black uppercase tracking-wider text-black dark:text-slate-200">Total Pemesanan</div>
                        <div class="p-1.5 border-2 border-black dark:border-white bg-white dark:bg-slate-900 text-black dark:text-white">
                            📋
                        </div>
                    </div>
                    <div class="mt-3">
                        <div class="text-3xl font-black text-black dark:text-white tracking-tight">{{ $totalPemesanan }}</div>
                        <div class="text-[10px] text-slate-800 dark:text-slate-300 font-extrabold mt-1">Keseluruhan pemesanan Anda</div>
                    </div>
                </div>

                <!-- Card 2: Menunggu Pembayaran ($menungguBayar, bg-yellow-300, baris 34-46) -->
                <!-- Card 3: Pemesanan Aktif ($pemesananAktif, bg-emerald-300, baris 48-60) -->
                <!-- Card 4: Dibatalkan ($pemesananBatal, bg-red-300, baris 62-74) -->
                ...
            </div>
```
- Arti: Barisan 4 kartu warna berbeda (cyan, kuning, hijau emerald, merah) untuk merangkum total, pending, aktif (`dp`/`lunas`/`dikonfirmasi`), dan dibatalkan.
- Fungsi: Mencetak angka integer `$totalPemesanan`, `$menungguBayar`, `$pemesananAktif`, dan `$pemesananBatal` yang sudah dihitung dalam satu query `selectRaw` `SUM(CASE WHEN ...)` di controller tanpa memuat seluruh model ke memori PHP.
- Kegunaan: Membantu penyewa memantau berapa pesanan yang masih butuh dibayar atau sudah dikonfirmasi dalam sekali pandang.
- Manfaat & Dampak: Karena angka berasal dari agregasi database penuh (bukan dari `$reservasi->count()` pada halaman paginasi saat ini), statistik tetap akurat meski pengguna memiliki lebih dari 10 riwayat reservasi.

#### Baris 77-149: Tabel riwayat reservasi dan paginasi neo-brutalist
```blade
            <!-- Table Container -->
            <div class="admin-card">
                <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                    <h3 class="text-base font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">Daftar Riwayat Pemesanan Kamar</h3>
                    <p class="admin-subtitle">Seluruh log pemesanan kamar boarding house Anda.</p>
                </div>

                <div class="admin-table-container">
                    <table class="admin-table">
                        <thead class="admin-table-thead">
                            <tr>
                                <th class="admin-table-th">Order ID</th>
                                <th class="admin-table-th">Kamar</th>
                                <th class="admin-table-th">Tipe Sewa</th>
                                <th class="admin-table-th">Durasi</th>
                                <th class="admin-table-th">Mulai</th>
                                <th class="admin-table-th text-right">Total</th>
                                <th class="admin-table-th">Status</th>
                                <th class="admin-table-th">Aksi</th>
                            </tr>
                        </thead>
                        <tbody class="admin-table-tbody">
                            @forelse($reservasi as $item)
                                <tr class="admin-table-tr">
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-bold">
                                        {{ $item->order_id ?? 'RSV-' . $item->id }}
                                    </td>
                                    <td class="admin-table-td text-slate-700 dark:text-slate-300 font-bold">
                                        Kamar {{ $item->kamar?->nomor_kamar ?? '-' }}
                                    </td>
                                    <td class="admin-table-td capitalize text-slate-500 dark:text-slate-400 font-semibold">
                                        {{ $item->tipe_sewa }}
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-medium">
                                        {{ $item->durasi }} {{ $item->tipe_sewa === 'harian' ? 'Hari' : ($item->tipe_sewa === 'mingguan' ? 'Minggu' : 'Bulan') }}
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                        {{ $item->tanggal_mulai ? $item->tanggal_mulai->format('d M Y') : '-' }}
                                    </td>
                                    <td class="admin-table-td text-right font-extrabold text-slate-800 dark:text-slate-100">
                                        Rp {{ number_format($item->total_harga, 0, ',', '.') }}
                                    </td>
                                    <td class="admin-table-td">
                                        <span class="admin-badge {{ $item->status_badge_class }}">
                                            {{ strtoupper($item->status) }}
                                        </span>
                                    </td>
                                    <td class="admin-table-td">
                                        <a href="{{ route('penyewa.reservasi.pembayaran', $item->id) }}" class="admin-btn-primary py-1 px-3 text-[10px]">
                                            Detail
                                        </a>
                                    </td>
                                </tr>
                            @empty
                                <tr>
                                    <td colspan="8" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">
                                        Anda belum memiliki riwayat pemesanan kamar.
                                    </td>
                                </tr>
                            @endforelse
                        </tbody>
                    </table>
                </div>
                @if($reservasi instanceof \Illuminate\Pagination\LengthAwarePaginator && $reservasi->hasPages())
                    <div class="mt-6">
                        {{ $reservasi->links('vendor.pagination.neo-brutalist') }}
                    </div>
                @endif
            </div>
            
        </div>
    </div>
</x-app-layout>
```
- Arti: Tabel responsif 8 kolom yang menampilkan setiap log reservasi beserta tombol menuju halaman detail/pembayaran (`penyewa.reservasi.pembayaran`), ditutup dengan paginasi kustom.
- Fungsi: Jika `$item->order_id` belum terisi (sebelum token Midtrans pernah dibuat), ditampilkan fallback `'RSV-' . $item->id`. Null-safe operator `$item->kamar?->nomor_kamar ?? '-'` mencegah crash bila kamar sudah dihapus (soft delete). Satuan durasi ditentukan dengan ternary bertingkat (`Hari`, `Minggu`, `Bulan`), dan warna status diambil dari accessor `$item->status_badge_class`. Pengecekan `instanceof LengthAwarePaginator` di baris 140 memastikan pemanggilan `hasPages()` dan `links()` aman jika view dipakai dengan koleksi biasa dalam pengujian.
- Kegunaan: Memberi penyewa akses cepat untuk melanjutkan pembayaran yang masih `pending` atau mengecek kembali detail pesanan lama.
- Manfaat & Dampak: Pemakaian kelas komponen CSS bersama (`admin-card`, `admin-table`, `admin-badge`, `admin-btn-primary`) menjaga keseragaman tampilan tabel antar portal admin dan penyewa.

**Catatan Baris Kritis**
- Baris 105: Operator null-safe `$item->kamar?->nomor_kamar ?? '-'` melindungi halaman dari `Attempt to read property on null` apabila data kamar induk sudah diarsipkan/dihapus.
- Baris 125: Tautan `route('penyewa.reservasi.pembayaran', $item->id)` meneruskan ke `ReservasiController::show()`, yang dilindungi `$this->authorize('view', $reservasi)` sehingga penyewa tidak bisa mengintip reservasi milik pengguna lain dengan mengganti ID di URL.

## `resources/views/reservasi/show.blade.php` (344 baris)

**Konteks File**
Halaman ini menjadi pusat detail dan pembayaran satu reservasi pada rute `GET /penyewa/reservasi/{reservasi}` (`penyewa.reservasi.show`) dan `GET /penyewa/reservasi/{reservasi}/pembayaran` (`penyewa.reservasi.pembayaran`), serta alias legacy-nya, seluruhnya ditangani oleh `Penyewa\ReservasiController::show()`. Controller memverifikasi hak akses `view` pada `$reservasi`, menjalankan fallback sinkronisasi status langsung ke Midtrans Transaction Status API apabila status masih `pending`, lalu mengirimkan `$reservasi` dan `$clientKey` (`config('midtrans.client_key')`) ke file ini.

### Bedah Per Baris / Blok Kode

#### Baris 1-25: Header halaman pembayaran dan banner flash sukses/error
```blade
<x-app-layout>
    <x-slot name="header">
        <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 w-full">
            <h2 class="font-black text-xl text-black uppercase tracking-wider">
                {{ __('Pembayaran Reservasi') }}
            </h2>
            <a href="{{ route('landing.index') }}" class="inline-block px-4 py-2 bg-white dark:bg-slate-800 hover:bg-yellow-400 dark:hover:bg-yellow-500 text-black dark:text-white dark:hover:text-black border-4 border-black dark:border-white font-black text-xs uppercase tracking-wider shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[2px_2px_0px_0px_#000000] dark:hover:shadow-[2px_2px_0px_0px_#ffffff] active:translate-x-[3px] active:translate-y-[3px] active:shadow-[0px_0px_0px_0px_#000000] transition duration-150 cursor-pointer text-center">
                ← Kembali ke Beranda
            </a>
        </div>
    </x-slot>

    <div class="py-12 bg-slate-50 dark:bg-slate-900 min-h-screen text-black dark:text-white">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
            @if(session('success'))
                <div class="p-4 bg-yellow-400 text-black border-4 border-black dark:border-white font-black uppercase tracking-wide shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] text-sm">
                    {{ session('success') }}
                </div>
            @endif

            @if(session('error'))
                <div class="p-4 bg-red-500 text-white border-4 border-black dark:border-white font-black uppercase tracking-wide shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] text-sm">
                    {{ session('error') }}
                </div>
            @endif
```
- Arti: Membuka halaman pembayaran dalam `<x-app-layout>`, menampilkan tombol kembali ke beranda di header, serta menyiapkan kotak notifikasi `success` dan `error`.
- Fungsi: Flash `session('success')` biasanya muncul tepat setelah `ReservasiController::store()` mengarahkan penyewa baru ke halaman ini, sedangkan `session('error')` tampil jika misalnya aksi pembatalan ditolak karena status bukan lagi `pending`.
- Kegunaan: Memberi jalur keluar yang jelas ke beranda dan menyampaikan status aksi terakhir kepada penyewa.
- Manfaat & Dampak: Semua kelas warna menyertakan varian `dark:` agar tetap terbaca kontras di mode gelap maupun terang.

#### Baris 27-107: Stepper progres 5 tahap dinamis dan banner instruksi
```blade
            @if($reservasi->status !== 'batal')
                <!-- 5-Step Visual Stepper (Refactored to dynamic loop) -->
                @php
                    $steps = [
                        1 => [
                            'title' => 'Booking',
                            'completed' => true,
                            'active' => false,
                        ],
                        2 => [
                            'title' => 'Diskusi',
                            'completed' => in_array($reservasi->status, ['dp', 'lunas', 'dikonfirmasi']),
                            'active' => $reservasi->status === 'pending',
                        ],
                        3 => [
                            'title' => 'Bayar DP/Full',
                            'completed' => in_array($reservasi->status, ['dp', 'lunas', 'dikonfirmasi']),
                            'active' => $reservasi->status === 'pending',
                        ],
                        4 => [
                            'title' => 'Aktivasi',
                            'completed' => $reservasi->status === 'dikonfirmasi',
                            'active' => in_array($reservasi->status, ['dp', 'lunas']),
                        ],
                        5 => [
                            'title' => 'Selesai',
                            'completed' => $reservasi->status === 'dikonfirmasi',
                            'active' => false,
                        ],
                    ];
                @endphp

                <div class="bg-white dark:bg-slate-950 border-4 border-black dark:border-white p-6 shadow-[6px_6px_0px_0px_#000000] dark:shadow-[6px_6px_0px_0px_#ffffff] mb-8">
                    <h3 class="text-xs font-black uppercase tracking-widest text-black dark:text-white mb-4">
                        Langkah Reservasi Kamar (1 s/d 5)
                    </h3>
                    <div class="grid grid-cols-1 lg:grid-cols-5 gap-4">
                        @foreach($steps as $stepNum => $step)
                            @php
                                $isCompleted = $step['completed'];
                                $isActive = $step['active'];

                                if ($isCompleted) {
                                    $containerStyle = 'bg-black dark:bg-white text-white dark:text-black';
                                    $badgeStyle = 'bg-yellow-400 text-black';
                                    $textMuted = 'text-yellow-400 dark:text-yellow-600';
                                } elseif ($isActive) {
                                    $containerStyle = 'bg-yellow-400 text-black';
                                    $badgeStyle = 'bg-white text-black';
                                    $textMuted = 'text-black/70';
                                } else {
                                    $containerStyle = 'bg-gray-100 dark:bg-slate-800 text-gray-400 dark:text-slate-500 border-dashed';
                                    $badgeStyle = 'bg-gray-300 dark:bg-slate-700 text-gray-600 dark:text-slate-400';
                                    $textMuted = 'text-gray-400 dark:text-slate-500';
                                }
                            @endphp

                            <div class="border-4 border-black dark:border-white p-3 flex items-center gap-3 shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] {{ $containerStyle }}">
                                <span class="w-7 h-7 rounded-full flex items-center justify-center font-black text-xs shrink-0 border-2 border-black dark:border-white {{ $badgeStyle }}">
                                    {!! $isCompleted ? '✓' : $stepNum !!}
                                </span>
                                <div>
                                    <p class="text-[9px] font-black uppercase tracking-wider {{ $textMuted }}">Step {{ $stepNum }}</p>
                                    <h4 class="text-xs font-black uppercase leading-tight">{{ $step['title'] }}</h4>
                                </div>
                            </div>
                        @endforeach
                    </div>

                    <!-- Dynamic Instructions Banner -->
                    <div class="mt-6 p-4 bg-yellow-100 dark:bg-yellow-950/20 text-black dark:text-yellow-200 border-4 border-black dark:border-yellow-400 font-bold text-xs uppercase tracking-wide shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#facc15]">
                        @if($reservasi->status === 'pending')
                            📢 <span class="font-black text-red-600 dark:text-red-400">Langkah Saat Ini (Langkah 2 & 3):</span> Silakan hubungi admin via chat box di bawah untuk memverifikasi kesiapan kamar fisik, kemudian lakukan pembayaran dengan menekan tombol <strong class="bg-yellow-400 text-black px-1.5 py-0.5 border-2 border-black shadow-[1px_1px_0px_0px_#000000]">Bayar Sekarang</strong> di kolom kanan.
                        @elseif(in_array($reservasi->status, ['dp', 'lunas']))
                            📢 <span class="font-black text-blue-600 dark:text-blue-400">Langkah Saat Ini (Langkah 4):</span> Pembayaran awal Anda berhasil diverifikasi secara otomatis! Harap tunggu admin memvalidasi data dan mengaktifkan sewa kamar Anda secara resmi.
                        @elseif($reservasi->status === 'dikonfirmasi')
                            📢 <span class="font-black text-green-600 dark:text-green-400">Langkah Saat Ini (Langkah 5):</span> Reservasi selesai! Kamar Anda sudah aktif. Silakan masuk ke Dashboard utama untuk melihat detail kamar, riwayat tagihan, dan nota pembayaran Anda.
                        @endif
                    </div>
                </div>
            @endif
```
- Arti: Visualisasi kemajuan reservasi 5 langkah (`Booking`, `Diskusi`, `Bayar DP/Full`, `Aktivasi`, `Selesai`) beserta panduan langkah berikutnya yang hanya tampil apabila reservasi tidak berstatus `batal`.
- Fungsi: Array `$steps` memetakan nilai `$reservasi->status` ke status selesai (`completed`) dan aktif (`active`). Saat `pending`, langkah 2 dan 3 aktif secara bersamaan karena penyewa bebas berdiskusi sambil langsung membayar. Saat `dp` atau `lunas`, langkah 1-3 hitam (selesai) dan langkah 4 kuning (menunggu konfirmasi admin). Ketika `dikonfirmasi`, seluruh 5 langkah bertanda centang. Di bawahnya, banner instruksi ikut berubah menyesuaikan tahap aktif.
- Kegunaan: Mengurangi kebingungan penyewa baru soal apa yang harus dilakukan setelah membuat booking atau setelah selesai membayar di Midtrans.
- Manfaat & Dampak: Baris 86 memakai `{!! $isCompleted ? '✓' : $stepNum !!}`; karena kedua cabangnya berupa karakter literal dan kunci integer `1..5`, baris ini aman dari XSS, walau `{{ }}` biasa sebenarnya sudah cukup.

#### Baris 109-189: Kartu detail booking, badge status `match`, dan rincian skema DP/penuh
```blade
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Detail Reservasi -->
                <div class="md:col-span-2 bg-white dark:bg-slate-950 border-4 border-black dark:border-white p-6 shadow-[6px_6px_0px_0px_#000000] dark:shadow-[6px_6px_0px_0px_#ffffff] space-y-6">
                    <div>
                        <h3 class="text-xl font-black text-black dark:text-white uppercase tracking-tight border-b-4 border-black dark:border-white pb-2 mb-6">Detail Booking Kamar</h3>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <div>
                                <p class="text-[10px] text-slate-500 dark:text-slate-400 uppercase font-black tracking-wider">Kamar Pilihan</p>
                                <p class="text-sm font-bold text-black dark:text-white mt-1">
                                    Kamar {{ $reservasi->kamar?->nomor_kamar ?? '-' }} (Lantai {{ $reservasi->kamar?->lantai ?? '-' }})
                                </p>
                            </div>
                            <div>
                                <p class="text-[10px] text-slate-500 dark:text-slate-400 uppercase font-black tracking-wider">Tipe Sewa & Durasi</p>
                                <p class="text-sm font-bold text-black dark:text-white mt-1 capitalize">
                                    {{ $reservasi->tipe_sewa }} ({{ $reservasi->durasi }} {{ $reservasi->tipe_sewa === 'harian' ? 'Hari' : ($reservasi->tipe_sewa === 'mingguan' ? 'Minggu' : 'Bulan') }})
                                </p>
                            </div>
                            <div>
                                <p class="text-[10px] text-slate-500 dark:text-slate-400 uppercase font-black tracking-wider">Tanggal Mulai</p>
                                <p class="text-sm font-bold text-black dark:text-white mt-1">
                                    {{ $reservasi->tanggal_mulai ? $reservasi->tanggal_mulai->format('d M Y') : '-' }}
                                </p>
                            </div>
                            <div>
                                <p class="text-[10px] text-slate-500 dark:text-slate-400 uppercase font-black tracking-wider">Tanggal Selesai</p>
                                <p class="text-sm font-bold text-black dark:text-white mt-1">
                                    {{ $reservasi->tanggal_selesai ? $reservasi->tanggal_selesai->format('d M Y') : '-' }}
                                </p>
                            </div>
                            <div>
                                <p class="text-[10px] text-slate-500 dark:text-slate-400 uppercase font-black tracking-wider">Total Nilai Sewa</p>
                                <p class="text-base font-black text-black dark:text-white mt-1">
                                    Rp {{ number_format($reservasi->total_harga, 0, ',', '.') }}
                                </p>
                            </div>
                            <div>
                                <p class="text-[10px] text-slate-500 dark:text-slate-400 uppercase font-black tracking-wider">Status Reservasi</p>
                                <div class="mt-2">
                                    @php
                                        $badgeColor = match($reservasi->status) {
                                            'pending' => 'bg-yellow-400 text-black border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]',
                                            'dp' => 'bg-white dark:bg-slate-800 text-black dark:text-white border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]',
                                            'lunas' => 'bg-black dark:bg-white text-white dark:text-black border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]',
                                            'dikonfirmasi' => 'bg-black dark:bg-white text-white dark:text-black border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]',
                                            'batal' => 'bg-red-500 text-white border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]',
                                            default => 'bg-gray-200 dark:bg-slate-700 text-black dark:text-white border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]',
                                        };
                                    @endphp
                                    <span class="px-3 py-1.5 text-xs font-black uppercase tracking-wider {{ $badgeColor }}">
                                        {{ strtoupper($reservasi->status) }}
                                    </span>
                                </div>
                            </div>
                        </div>

                        <div class="mt-8 border-t-4 border-black dark:border-white pt-6">
                            @if($reservasi->is_dp)
                                <div class="bg-yellow-50 dark:bg-slate-900 p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] text-black dark:text-white">
                                    <h4 class="font-black uppercase text-sm mb-3 border-b-2 border-black dark:border-white pb-1 inline-block">Skema Uang Muka (DP 30%)</h4>
                                    <div class="flex justify-between text-sm font-bold">
                                        <span>Uang Muka yang Harus Dibayar Sekarang:</span>
                                        <span class="font-black bg-yellow-400 border border-black dark:border-white text-black px-2 py-0.5 shadow-[1px_1px_0px_0px_#000000] dark:shadow-[1px_1px_0px_0px_#ffffff]">Rp {{ number_format($reservasi->nominal_dp, 0, ',', '.') }}</span>
                                    </div>
                                    <div class="flex justify-between text-xs font-bold mt-2 pt-2 border-t border-black dark:border-white border-dashed">
                                        <span>Sisa Pelunasan (Dibayar nanti):</span>
                                        <span class="font-bold">Rp {{ number_format($reservasi->nominal_sisa, 0, ',', '.') }}</span>
                                    </div>
                                </div>
                            @else
                                <div class="bg-yellow-50 dark:bg-slate-900 p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] text-black dark:text-white">
                                    <h4 class="font-black uppercase text-sm mb-3 border-b-2 border-black dark:border-white pb-1 inline-block">Skema Pembayaran Penuh</h4>
                                    <div class="flex justify-between text-sm font-black">
                                        <span>Total Kewajiban Pembayaran:</span>
                                        <span class="bg-yellow-400 border border-black dark:border-white text-black px-2 py-0.5 shadow-[1px_1px_0px_0px_#000000] dark:shadow-[1px_1px_0px_0px_#ffffff]">Rp {{ number_format($reservasi->total_harga, 0, ',', '.') }}</span>
                                    </div>
                                </div>
                            @endif
                        </div>
                    </div>
```
- Arti: Kolom kiri (2/3 lebar) berisi rincian kamar, durasi, tanggal mulai/selesai, total harga, badge status, dan kotak skema nominal yang wajib dibayar sekarang.
- Fungsi: Ekspresi PHP 8 `match($reservasi->status)` memetakan status ke gaya badge neo-brutalist dengan cabang `default` yang aman. Cabang `@if($reservasi->is_dp)` memecah tampilan menjadi `nominal_dp` (harus dibayar sekarang) dan `nominal_sisa` (dibayar nanti), sedangkan `@else` menyorot penuh `total_harga`.
- Kegunaan: Memberi penyewa kepastian angka tagihan sebelum mengeklik tombol bayar Midtrans, sehingga tidak kaget dengan nominal yang muncul di pop-up Snap.
- Manfaat & Dampak: Semua nilai nominal datang langsung dari record `Reservasi` yang dikunci di database (sama dengan acuan `SnapTokenController::generateReservasi()`), bukan hasil hitung ulang di frontend.

#### Baris 190-209: Penyisipan kondisional `reservasi.chat-box`
```blade
                    <!-- Obrolan Chat Box (Aktif Khusus Saat Status Pending) -->
                    @if(($reservasi->status ?? '') === 'pending')
                        <div class="border-t-4 border-black dark:border-white pt-8">
                            @include('reservasi.chat-box')
                        </div>
                    @else
                        <div class="border-t-4 border-black dark:border-white pt-6">
                            <div class="text-center text-black dark:text-white text-xs py-5 px-4 bg-purple-300 dark:bg-slate-900 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] font-black uppercase tracking-widest rounded-none">
                                🔒 
                                @if($reservasi->status === 'batal')
                                    Obrolan dinonaktifkan karena reservasi ini telah dibatalkan.
                                @elseif(in_array($reservasi->status, ['dp', 'lunas']))
                                    Obrolan detail dinonaktifkan. Silakan berdiskusi di <a href="{{ route('penyewa.reservasi.chat', $reservasi->id) }}" class="underline font-black text-yellow-700 dark:text-yellow-400 bg-white dark:bg-slate-800 px-1.5 py-0.5 border-2 border-black dark:border-white hover:bg-yellow-400 dark:hover:bg-yellow-500 hover:text-black dark:hover:text-black shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] transition duration-150">Ruang Chat Room Mandiri</a>.
                                @else
                                    Obrolan dinonaktifkan karena reservasi ini telah dikonfirmasi (Status: {{ strtoupper($reservasi->status) }}).
                                @endif
                            </div>
                        </div>
                    @endif
                </div>
```
- Arti: Menyematkan kotak obrolan interaktif (`@include('reservasi.chat-box')`) hanya ketika status masih `pending`; di luar itu menampilkan pemberitahuan penonaktifan atau tautan ke ruang chat mandiri.
- Fungsi: Saat `pending`, `chat-box.blade.php` mewarisi variabel `$reservasi` dari lingkup template induk ini dan langsung memulai polling chat. Ketika status berpindah ke `dp` atau `lunas`, obrolan tetap boleh dilakukan namun dialihkan ke halaman khusus `penyewa.reservasi.chat` (`penyewa/chat.blade.php`) agar halaman pembayaran tetap ringkas dan tidak menjalankan polling terus-menerus.
- Kegunaan: Memfasilitasi tanya-jawab pra-bayar (misal memastikan kesiapan kamar) langsung di sebelah tombol pembayaran.
- Manfaat & Dampak: Tidak merender `chat-box` saat status bukan `pending` juga berarti skrip polling di `chat-box.blade.php` tidak ikut termuat, sehingga menghemat request HTTP ke server.

#### Baris 211-234: Panel aksi pembayaran dan form pembatalan (status pending)
```blade
                <!-- Panel Aksi Pembayaran -->
                <div class="bg-white dark:bg-slate-950 border-4 border-black dark:border-white p-6 shadow-[6px_6px_0px_0px_#000000] dark:shadow-[6px_6px_0px_0px_#ffffff] h-fit">
                    <h3 class="text-lg font-black uppercase tracking-tight text-black dark:text-white border-b-4 border-black dark:border-white pb-2 mb-4">Metode Pembayaran</h3>

                    @if($reservasi->status === 'pending')
                        <div class="space-y-4">
                            <p class="text-xs font-bold text-black dark:text-slate-300 leading-relaxed">
                                Silakan verifikasi status kesiapan kamar dengan admin melalui fitur chat di sebelah kiri sebelum menekan tombol bayar di bawah ini.
                            </p>
                            
                            <button id="pay-button" 
                                class="w-full py-3.5 px-4 bg-yellow-400 hover:bg-yellow-300 text-black border-4 border-black dark:border-white font-black uppercase tracking-wider text-sm shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] active:translate-x-[2px] active:translate-y-[2px] active:shadow-[2px_2px_0px_0px_#000000] dark:active:shadow-[2px_2px_0px_0px_#ffffff] transition duration-150 cursor-pointer">
                                Bayar Sekarang (Midtrans)
                            </button>

                            <form action="{{ route('penyewa.reservasi.batal', $reservasi->id) }}" method="POST" data-confirm="Apakah Anda yakin ingin membatalkan reservasi ini? Tindakan ini tidak dapat dibatalkan." data-title="Konfirmasi Pembatalan" data-confirm-danger="true">
                                @csrf
                                <button type="submit"
                                    class="w-full py-2.5 px-4 bg-red-400 hover:bg-red-500 text-black border-4 border-black dark:border-white font-black uppercase tracking-wider text-xs shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] active:translate-x-0.5 active:translate-y-0.5 active:shadow-none transition duration-150 cursor-pointer text-center rounded-none">
                                    Batalkan Reservasi
                                </button>
                            </form>
                        </div>
```
- Arti: Kolom kanan yang menampilkan tombol `#pay-button` untuk membuka gateway pembayaran Midtrans dan form tombol merah untuk membatalkan reservasi selama status masih `pending`.
- Fungsi: Form pembatalan mengirim POST ber-`@csrf` ke `route('penyewa.reservasi.batal', $reservasi->id)` (`ReservasiController::batal()`). Atribut `data-confirm`, `data-title`, dan `data-confirm-danger="true"` dicegat oleh handler modal konfirmasi global di aplikasi supaya penyewa tidak batal secara tidak sengaja dalam satu klik.
- Kegunaan: Menyediakan dua aksi akhir bagi pesanan yang belum dibayar: lanjut melunasi lewat Midtrans atau membatalkan agar kamar kembali lepas ke publik.
- Manfaat & Dampak: Form pembatalan hanya dirender pada cabang `pending`, selaras dengan guard sisi server `if ($reservasi->status !== 'pending')` di `ReservasiController::batal()`.

#### Baris 235-309: Integrasi Midtrans Snap JS, pengambilan token, dan callback hasil pembayaran
```blade
                        <!-- Midtrans Snap Script -->
                        @php
                            $snapScriptUrl = config('midtrans.is_production') 
                                ? 'https://app.midtrans.com/snap/snap.js' 
                                : 'https://app.sandbox.midtrans.com/snap/snap.js';
                        @endphp
                        <script src="{{ $snapScriptUrl }}" data-client-key="{{ $clientKey }}"></script>
                        <script type="text/javascript">
                            (function() {
                                let isProcessing = false;
                                const payButton = document.getElementById('pay-button');
                                if (payButton) {
                                    payButton.addEventListener('click', async function (e) {
                                        e.preventDefault();
                                        if (isProcessing) return;
                                        isProcessing = true;
                                        
                                        this.disabled = true;
                                        this.textContent = 'Memproses...';
                                        
                                        try {
                                            const response = await fetch('{{ route("penyewa.reservasi.pembayaran.token", $reservasi->id) }}', {
                                                method: 'POST',
                                                headers: {
                                                    'X-CSRF-TOKEN': '{{ csrf_token() }}',
                                                    'Content-Type': 'application/json',
                                                    'Accept': 'application/json'
                                                }
                                            });
                                            
                                            if (!response.ok) {
                                                let errMsg = 'Gagal menghubungi server.';
                                                try {
                                                    const errData = await response.json();
                                                    errMsg = errData.message || errMsg;
                                                } catch (e) {}
                                                throw new Error(errMsg);
                                            }
                                            
                                            const data = await response.json();
                                            
                                            if (!data.snap_token) {
                                                throw new Error(data.message || 'Token tidak diterima');
                                            }
                                            
                                            window.snap.pay(data.snap_token, {
                                                onSuccess: function(result) {
                                                    window.location.reload();
                                                },
                                                onPending: function(result) {
                                                    window.location.reload();
                                                },
                                                onError: function(result) {
                                                    if (typeof window.showToast === 'function') window.showToast("Pembayaran gagal! Silakan coba lagi.", 'error');
                                                    window.location.reload();
                                                },
                                                onClose: function() {
                                                    isProcessing = false;
                                                    const btn = document.getElementById('pay-button');
                                                    if (btn) {
                                                        btn.disabled = false;
                                                        btn.textContent = 'Bayar Sekarang (Midtrans)';
                                                    }
                                                }
                                            });
                                        } catch (error) {
                                            if (typeof window.showToast === 'function') window.showToast('Terjadi kesalahan: ' + error.message, 'error');
                                            isProcessing = false;
                                            this.disabled = false;
                                            this.textContent = 'Bayar Sekarang (Midtrans)';
                                        }
                                    });
                                }
                            })();
                        </script>
```
- Arti: Memuat SDK Midtrans `snap.js` sesuai mode lingkungan (production atau sandbox), meminta Snap Token secara on-demand saat tombol bayar ditekan, lalu membuka modal pembayaran `window.snap.pay(...)` beserta 4 callback status.
- Fungsi: PHP memilih URL `https://app.midtrans.com/snap/snap.js` bila `config('midtrans.is_production')` bernilai benar, atau URL sandbox jika masih pengembangan, sambil memasang `data-client-key="{{ $clientKey }}"`. Seluruh kode dibungkus IIFE `(function() { ... })()` agar `isProcessing` terisolasi dari scope global. Ketika `#pay-button` diklik:
  1. Flag `isProcessing` dan properti `this.disabled = true` menahan klik ganda, sementara teks berubah ke `'Memproses...'`.
  2. Browser mengirim `POST` ke `route("penyewa.reservasi.pembayaran.token", $reservasi->id)` (`SnapTokenController::generateReservasi`, dibatasi `throttle:15,1`, diproteksi `Gate::authorize('pay', $reservasi)`, row lock `Kamar -> Reservasi`, cek overlap kamar, dan cache token).
  3. Jika respons non-2xx, skrip mencoba membaca `errData.message` dan melempar `Error`. Jika `data.snap_token` kosong, dilempar error juga.
  4. `window.snap.pay(data.snap_token, ...)` membuka pop-up pembayaran Midtrans. Callback `onSuccess` dan `onPending` memanggil `window.location.reload()`, yang langsung mengulang `ReservasiController::show()` sekaligus memicu fallback `syncStatusFromMidtrans()` apabila webhook Midtrans belum sempat masuk ke server.
  5. Pada `onError`, toast error ditampilkan sebelum reload. Pada `onClose` (user menutup pop-up sebelum bayar) atau di blok `catch` (misal koneksi gagal atau `window.snap` gagal termuat karena adblocker), `isProcessing` di-reset ke `false` dan tombol `#pay-button` kembali aktif.
- Kegunaan: Menjalankan pembayaran online Virtual Account, E-Wallet, QRIS, maupun kartu kredit secara aman tanpa memproses detail kartu di server sendiri.
- Manfaat & Dampak: Pembuatan token on-demand (baru diminta saat tombol diklik, bukan saat halaman dibuka) menghindari panggilan API Midtrans yang mubazir apabila penyewa hanya melihat halaman atau batal memesan. Pengaitan `onSuccess` ke `window.location.reload()` bekerja berpasangan dengan validasi 3 lapis di `syncStatusFromMidtrans()` (gross amount, cek double-booking, dan `lockForUpdate`) sehingga status pembayaran tetap terverifikasi di sisi server, tidak pernah mengandalkan callback JavaScript klien untuk mengubah database.

#### Baris 310-344: Panel status batal dan pembayaran diterima/menunggu aktivasi
```blade
                    @elseif($reservasi->status === 'batal')
                        <div class="text-center py-8 px-4 text-white bg-red-500 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
                            <span class="text-4xl block mb-2">❌</span>
                            <p class="text-sm font-black uppercase tracking-wider mt-3">Reservasi Dibatalkan / Gagal</p>
                            <p class="text-xs font-bold mt-1 text-white opacity-90">Order ID: {{ $reservasi->order_id }}</p>
                            <div class="mt-4 p-3 bg-black dark:bg-white text-white dark:text-black border-2 border-white dark:border-black font-bold text-xs uppercase tracking-wider">
                                Silakan daftar kamar lainnya atau silakan jumpa kembali.
                            </div>
                        </div>
                    @else
                        <div class="text-center py-8 px-4 text-black bg-yellow-400 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] space-y-4">
                            <div>
                                <span class="text-4xl block mb-2">✅</span>
                                <p class="text-sm font-black uppercase tracking-wider mt-3">Pembayaran Berhasil / Diterima</p>
                                <p class="text-xs font-bold mt-1 text-black opacity-75">Order ID: {{ $reservasi->order_id }}</p>
                            </div>
                            <div class="pt-4 border-t-2 border-black dark:border-white border-dashed">
                                @if(in_array($reservasi->status, ['dp', 'lunas']))
                                    <!-- UX Improvement: Menghindari redirect loop membingungkan -->
                                    <button class="inline-block w-full py-3 bg-slate-300 dark:bg-slate-800 text-slate-500 dark:text-slate-400 border-2 border-slate-400 dark:border-slate-600 font-black uppercase tracking-wider text-xs cursor-not-allowed text-center" disabled>
                                        ⏳ Menunggu Aktivasi Admin
                                    </button>
                                @else
                                    <a href="{{ route('dashboard') }}" class="inline-block w-full py-3 bg-black dark:bg-white hover:bg-slate-900 dark:hover:bg-slate-100 text-white dark:text-black border-2 border-black dark:border-white font-black uppercase tracking-wider text-xs shadow-[3px_3px_0px_0px_#ffffff] dark:shadow-[3px_3px_0px_0px_#000000] active:translate-x-[1px] active:translate-y-[1px] active:shadow-[2px_2px_0px_0px_#ffffff] dark:active:shadow-[2px_2px_0px_0px_#000000] transition duration-150 text-center">
                                        Masuk ke Dashboard Kost →
                                    </a>
                                @endif
                            </div>
                        </div>
                    @endif
                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Dua kondisi akhir pada panel pembayaran: kotak merah untuk status `batal`, dan kotak kuning "Pembayaran Berhasil / Diterima" untuk status `dp`, `lunas`, atau `dikonfirmasi`.
- Fungsi: Pada cabang pembayaran berhasil, status `dp` dan `lunas` diberi tombol nonaktif "Menunggu Aktivasi Admin" alih-alih tautan ke `route('dashboard')`, sebab middleware `ensure.tenant.active` hanya mengizinkan akses ke dashboard penyewa penuh sesudah admin mengonfirmasi reservasi (mengaktifkan akun penyewa). Begitu status menjadi `dikonfirmasi`, barulah tautan `route('dashboard')` dimunculkan.
- Kegunaan: Mencegah penyewa yang baru selesai bayar mengeklik tautan dashboard lalu terus dilempar balik oleh middleware (redirect loop).
- Manfaat & Dampak: Keputusan menampilkan tombol disabled di baris 327-331 menjelaskan secara langsung ke pengguna bahwa bola sekarang ada di pihak admin untuk aktivasi kamar.

**Catatan Baris Kritis**
- Baris 237-241: Pemilihan URL `snap.js` dan `$clientKey` sangat sensitif terhadap konfigurasi `.env` (`MIDTRANS_IS_PRODUCTION` dan `MIDTRANS_CLIENT_KEY`); ketidakcocokan antara key sandbox dengan URL production (atau sebaliknya) akan membuat pop-up `window.snap.pay()` langsung gagal.
- Baris 256-263: Endpoint `POST` token Midtrans memakai `X-CSRF-TOKEN` statis dari saat halaman dirender dan dibatasi rate limiter `throttle:15,1`.
- Baris 280-290: Callback `onSuccess` dan `onPending` sengaja hanya memanggil `window.location.reload()` dan tidak mengirim status bayar dari browser ke backend; otoritas perubahan status tetap berada di webhook Midtrans dan verifikasi API server-to-server (`syncStatusFromMidtrans()`).
- Baris 301: Jika `window.showToast` belum terdefinisi di layout, error pada `catch` hanya me-reset tombol tanpa menampilkan pesan visual ke pengguna; fallback `alert()` tidak dipasang sehingga ketersediaan helper `window.showToast` di `layouts/app.blade.php` wajib terjaga.

## `resources/views/reservasi/chat-box.blade.php` (329 baris)

**Konteks File**
Partial Blade ini adalah komponen kotak obrolan dua arah antara penyewa dan admin untuk satu reservasi. File ini tidak memiliki rute tersendiri, melainkan disisipkan melalui `@include('reservasi.chat-box')` di tiga lokasi berbeda: `resources/views/reservasi/show.blade.php` (baris 193, khusus status `pending`), `resources/views/penyewa/chat.blade.php` (baris 31, ruang chat mandiri penyewa), dan `resources/views/admin/reservasi/show.blade.php` (baris 98, panel detail reservasi admin). Komunikasi asinkronnya memukul `GET /chat-box/{reservasi}` (`api.chat.fetch`, limit `120,1`) dan `POST /chat-box/{reservasi}` (`api.chat.send`, limit `30,1`) di `App\Http\Controllers\Api\ChatController`.

### Bedah Per Baris / Blok Kode

#### Baris 1-30: Wrapper `data-*` decoupled, header obrolan, banner error, dan kontainer pesan
```blade
<!-- Wrapper chat box menggunakan data attributes untuk konfigurasi (Decoupling Javascript & Blade) -->
<div id="chat-box-app" 
     class="w-full flex flex-col bg-white dark:bg-slate-950 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] md:shadow-[6px_6px_0px_0px_#000000] md:dark:shadow-[6px_6px_0px_0px_#ffffff] overflow-hidden"
     data-reservasi-id="{{ $reservasi->id }}"
     data-user-role="{{ auth()->user()->role ?? 'penyewa' }}"
     data-fetch-url="{{ route('api.chat.fetch', $reservasi->id) }}"
     data-send-url="{{ route('api.chat.send', $reservasi->id) }}"
     data-csrf-token="{{ csrf_token() }}">
     
    <!-- Header -->
    <div class="px-5 py-4 border-b-4 border-black dark:border-b-white bg-yellow-400 text-black flex justify-between items-center">
        <div class="flex items-center gap-2">
            <span class="text-base">💬</span>
            <h3 class="font-black text-black uppercase tracking-tight text-sm">Obrolan Diskusi Reservasi</h3>
        </div>
        <span class="text-xs font-black bg-white dark:bg-slate-800 text-black dark:text-white border-2 border-black dark:border-white px-2.5 py-1 shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]">ID: {{ $reservasi->order_id }}</span>
    </div>

    <!-- Error Banner -->
    <div id="chat-error-banner" class="hidden p-3 bg-red-600 text-white font-black text-xs uppercase tracking-wider text-center border-b-4 border-black dark:border-white">
        ⚠️ Sesi Anda telah berakhir. Silakan muat ulang halaman.
    </div>

    <!-- Messages Container -->
    <div id="chat-container" class="h-[380px] overflow-y-auto p-5 space-y-4 bg-white dark:bg-slate-900 flex flex-col">
        <div class="text-center text-black dark:text-white py-12 flex flex-col items-center justify-center gap-2">
            <div class="w-8 h-8 border-4 border-black dark:border-white border-t-yellow-400 dark:border-t-yellow-400 animate-spin bg-white dark:bg-slate-800 mb-2 shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]"></div>
            <span class="text-xs font-black uppercase tracking-wider">Memuat pesan...</span>
        </div>
    </div>
```
- Arti: Kerangka utama chat box yang menitipkan seluruh konfigurasi PHP ke atribut `data-*` pada elemen `#chat-box-app`, lalu menampilkan header nomor order, banner error tersembunyi, dan area daftar pesan setinggi 380px dengan spinner awal.
- Fungsi: Memisahkan tag Blade dari blok `<script>` di bawahnya dengan menanamkan `data-reservasi-id`, `data-user-role`, `data-fetch-url`, `data-send-url`, dan `data-csrf-token`. `data-user-role` mendeteksi apakah pengguna yang membuka partial ini adalah `admin` atau `penyewa`.
- Kegunaan: Memungkinkan satu file partial melayani sisi admin maupun sisi penyewa dengan penempatan gelembung pesan kanan/kiri yang sesuai sudut pandang pembaca.
- Manfaat & Dampak: Karena tidak ada sintaks Blade `{{ }}` yang terselip di dalam `<script>`, seluruh kode JavaScript di bawah bisa dengan mudah dipindah ke file `.js` eksternal di masa depan tanpa mengubah logikanya.

#### Baris 32-52: Area input pesan dan panel penutupan obrolan
```blade
    <!-- Form Send Message / Closed Warning -->
    <div id="chat-input-container" class="p-4 border-t-4 border-black dark:border-white bg-white dark:bg-slate-950 flex gap-3 items-center {{ in_array($reservasi->status, ['pending', 'dp', 'lunas']) ? '' : 'hidden' }}">
        <input type="text" id="chat-input" placeholder="Tulis pesan Anda..." maxlength="1000" autocomplete="off"
            class="flex-1 px-4 py-2.5 border-4 border-black dark:border-white bg-white dark:bg-slate-900 text-sm font-bold text-black dark:text-white placeholder-gray-500 dark:placeholder-slate-400 focus:outline-none focus:ring-4 focus:ring-yellow-400 dark:focus:ring-yellow-400 transition duration-200 outline-none disabled:opacity-75 disabled:cursor-not-allowed">
        <button id="chat-send"
            class="bg-black dark:bg-yellow-400 hover:bg-yellow-400 dark:hover:bg-yellow-300 text-white dark:text-black hover:text-black font-black h-[48px] px-6 border-4 border-black dark:border-white shadow-[3px_3px_0px_0px_#000000] dark:shadow-[3px_3px_0px_0px_#ffffff] active:translate-x-[2px] active:translate-y-[2px] active:shadow-[1px_1px_0px_0px_#000000] dark:active:shadow-[1px_1px_0px_0px_#ffffff] transition duration-150 ease-in-out focus:outline-none flex items-center justify-center text-xs uppercase tracking-wider gap-2 cursor-pointer disabled:opacity-75 disabled:cursor-not-allowed">
            <span>Kirim</span>
            <span>✈️</span>
        </button>
    </div>

    <div id="chat-closed-container" class="p-4 border-t-4 border-black dark:border-white bg-red-100 dark:bg-slate-900 text-center text-xs font-black uppercase tracking-wider text-red-700 dark:text-red-400 {{ in_array($reservasi->status, ['pending', 'dp', 'lunas']) ? 'hidden' : '' }}">
        @if(($reservasi->status ?? '') === 'dikonfirmasi')
            🔒 Obrolan dinonaktifkan karena reservasi ini telah dikonfirmasi.
        @elseif(($reservasi->status ?? '') === 'batal')
            🔒 Obrolan dinonaktifkan karena reservasi ini telah dibatalkan.
        @else
            🔒 Obrolan ini telah ditutup secara permanen oleh Admin.
        @endif
    </div>
</div>
```
- Arti: Bagian kaki chat box yang menukar tampilan antara kolom ketik (`#chat-input-container`) dan peringatan terkunci (`#chat-closed-container`) berdasarkan status reservasi.
- Fungsi: Jika status termasuk `['pending', 'dp', 'lunas']`, kolom input dengan batas `maxlength="1000"` (sinkron dengan validasi `max:1000` di `ChatController::send()`) ditampilkan dan kotak merah disembunyikan; untuk status lain (seperti `dikonfirmasi` atau `batal`), berlaku sebaliknya. Kedua elemen tetap dirender di DOM agar JavaScript bisa menukarnya secara instan jika status reservasi berubah di tengah sesi obrolan.
- Kegunaan: Mencegah pengiriman pesan pada transaksi yang sudah selesai atau dibatalkan, namun tetap membiarkan riwayat pesan lama terbaca di `#chat-container`.
- Manfaat & Dampak: Atribut `autocomplete="off"` menjaga browser tidak memunculkan saran isian lama yang mengganggu saat mengetik obrolan cepat.

#### Baris 54-95: Inisialisasi state polling, konstanta interval, dan helper banner error
```javascript
<script>
document.addEventListener('DOMContentLoaded', function () {
    const chatAppElement = document.getElementById('chat-box-app');
    if (!chatAppElement) return;

    // Baca data konfigurasi dari attributes HTML
    const RESERVASI_ID   = chatAppElement.getAttribute('data-reservasi-id');
    const USER_ROLE      = chatAppElement.getAttribute('data-user-role');
    const CHAT_FETCH_URL = chatAppElement.getAttribute('data-fetch-url');
    const CHAT_SEND_URL  = chatAppElement.getAttribute('data-send-url');
    const CSRF_TOKEN     = chatAppElement.getAttribute('data-csrf-token');

    let lastMessageId    = 0;
    let isPolling        = true;
    let pollTimeoutId    = null;
    let isSending        = false;
    let isFetching       = false; 
    let currentPollInterval = 4000;
    const MIN_POLL_INTERVAL = 4000;
    const MAX_POLL_INTERVAL = 20000;
    let emptyPollCount = 0;

    const errorBanner = document.getElementById('chat-error-banner');
    const container = document.getElementById('chat-container');
    const sendBtn = document.getElementById('chat-send');
    const inputField = document.getElementById('chat-input');
    const inputContainer = document.getElementById('chat-input-container');
    const closedContainer = document.getElementById('chat-closed-container');

    function showErrorBanner(message) {
        if (errorBanner) {
            errorBanner.textContent = message;
            errorBanner.classList.remove('hidden');
        }
    }

    function hideErrorBanner() {
        if (errorBanner) {
            errorBanner.classList.add('hidden');
        }
    }
```
- Arti: Membaca seluruh konfigurasi dari `#chat-box-app`, menyiapkan variabel pengendali polling adaptif (`4000ms` sampai `20000ms`) dan flag anti-tumpang-tindih (`isSending`, `isFetching`), serta helper untuk memunculkan atau menyembunyikan `#chat-error-banner`.
- Fungsi: `lastMessageId` menyimpan ID pesan terakhir yang sudah dirender agar request berikutnya hanya menarik selisih pesan baru (`?after=...`). `showErrorBanner()` memakai `textContent` sehingga pesan error apa pun dari server tampil sebagai teks polos tanpa eksekusi HTML.
- Kegunaan: Menjadi fondasi mesin polling ringan tanpa memerlukan server WebSocket terpisah.
- Manfaat & Dampak: Pemisahan `isFetching` dan `isSending` mencegah dua siklus fetch berjalan paralel maupun pengiriman pesan ganda saat tombol diklik bertubi-tubi.

#### Baris 96-123: Pertahanan XSS (`escapeHtml`) dan perender gelembung pesan (`renderMessage`)
```javascript
    function escapeHtml(text) {
        if (!text) return '';
        const map = {
            '&': '&amp;',
            '<': '&lt;',
            '>': '&gt;',
            '"': '&quot;',
            "'": '&#039;'
        };
        return text.toString().replace(/[&<>"']/g, function(m) { return map[m]; });
    }

    function renderMessage(msg) {
        const isMe = (USER_ROLE === 'admin') ? msg.is_admin : !msg.is_admin;
        const isClosedMsg = msg.message === '___CHAT_CLOSED___';
        const displayMessage = isClosedMsg ? '🔒 Chat ditutup oleh Admin' : escapeHtml(msg.message);

        const bubble = document.createElement('div');
        bubble.className = `flex ${isMe ? 'justify-end' : 'justify-start'} w-full mb-3`;
        bubble.setAttribute('data-id', msg.id);
        bubble.innerHTML = `<div class="max-w-[75%] px-4 py-3 border-2 border-black dark:border-white text-sm shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] transition-all duration-200 hover:shadow-[3px_3px_0px_0px_#000000] dark:hover:shadow-[3px_3px_0px_0px_#ffffff]
            ${isMe ? 'bg-yellow-400 text-black rounded-none' : 'bg-white dark:bg-slate-800 text-black dark:text-white rounded-none' }">
            <p class="font-black text-[10px] uppercase tracking-wider mb-1 ${isMe ? 'text-black opacity-80' : 'text-yellow-600 dark:text-yellow-400'}">${escapeHtml(msg.sender)}</p>
            <p class="break-words whitespace-pre-wrap font-bold leading-relaxed ${isMe ? 'text-black' : 'text-black dark:text-white'}">${displayMessage}</p>
            <p class="text-[9px] mt-1.5 text-right font-black opacity-75 ${isMe ? 'text-black' : 'text-black dark:text-white'}">${escapeHtml(msg.created_at)}</p>
        </div>`;
        return bubble;
    }
```
- Arti: Mengamankan seluruh teks pesan dari injeksi HTML/XSS lalu membentuk elemen DOM gelembung chat sesuai peran pengirim.
- Fungsi: `escapeHtml()` mengganti kelima karakter sensitif HTML (`&`, `<`, `>`, `"`, `'`) menjadi entitas aman. Di `renderMessage(msg)`, `isMe` membandingkan peran pengguna aktif (`USER_ROLE`) terhadap boolean `msg.is_admin` dari API: pesan sendiri rata kanan (`justify-end`) berlatar kuning, sedangkan pesan lawan bicara rata kiri (`justify-start`) berlatar putih/gelap. String khusus `'___CHAT_CLOSED___'` diterjemahkan menjadi `'🔒 Chat ditutup oleh Admin'`. Atribut `data-id` dipasang untuk mencegah duplikasi pesan di DOM, sementara `msg.sender`, `msg.message`, dan `msg.created_at` seluruhnya melewati `escapeHtml()` sebelum masuk ke `bubble.innerHTML`.
- Kegunaan: Merender percakapan secara aman sekaligus mendukung penanda sistem saat admin menutup thread.
- Manfaat & Dampak: Meskipun `ChatController::send()` sudah membersihkan pesan lewat `strip_tags()` di backend, keberadaan `escapeHtml()` di sisi klien memberi pertahanan berlapis (defense-in-depth) terhadap Stored XSS, termasuk untuk nama pengirim (`msg.sender`) dan pesan lawas yang mungkin masuk lewat jalur lain. Kelas `whitespace-pre-wrap break-words` mempertahankan baris baru tanpa membuat URL panjang merusak lebar kotak.

#### Baris 125-225: Mesin polling adaptif (`pollMessages`), penanganan 401/403/404, dan backoff
```javascript
    async function pollMessages() {
        if (pollTimeoutId) {
            clearTimeout(pollTimeoutId);
            pollTimeoutId = null;
        }
        
        if (!isPolling || isFetching) return;
        if (document.visibilityState === 'hidden') {
            stopPolling();
            return;
        }

        isFetching = true; 
        try {
            const res  = await fetch(`${CHAT_FETCH_URL}?after=${lastMessageId}`, {
                headers: { 
                    'X-CSRF-TOKEN': CSRF_TOKEN, 
                    'Accept': 'application/json' 
                } 
            });

            if (!res.ok) {
                if (res.status === 401) {
                    stopPolling();
                    const hasReloaded = sessionStorage.getItem('chat_auth_reloaded');
                    if (!hasReloaded) {
                        sessionStorage.setItem('chat_auth_reloaded', 'true');
                        showErrorBanner("⚠️ Sesi Anda telah berakhir. Halaman akan dimuat ulang...");
                        setTimeout(() => window.location.reload(), 2000);
                    } else {
                        showErrorBanner("⚠️ Sesi Anda telah berakhir. Silakan masuk kembali ke akun Anda.");
                    }
                    return;
                }
                if (res.status === 403) {
                    stopPolling();
                    showErrorBanner("⚠️ Akses obrolan ditolak atau telah ditutup.");
                    return;
                }
                if (res.status === 404) {
                    showErrorBanner("⚠️ Reservasi tidak ditemukan atau telah dihapus.");
                    stopPolling();
                    return;
                }
                throw new Error(`Server returned HTTP ${res.status}`);
            }

            sessionStorage.removeItem('chat_auth_reloaded');
            const data = await res.json();
            hideErrorBanner();

            if (data.messages && data.messages.length > 0) {
                if (lastMessageId === 0) {
                    container.innerHTML = '';
                }
                
                let appendedAny = false;
                data.messages.forEach(msg => { 
                    if (!container.querySelector(`[data-id="${msg.id}"]`)) {
                        container.appendChild(renderMessage(msg)); 
                        appendedAny = true;
                    }
                    lastMessageId = msg.id; 
                });
                
                if (appendedAny) {
                    container.scrollTop = container.scrollHeight;
                }

                currentPollInterval = MIN_POLL_INTERVAL;
                emptyPollCount = 0;
            } else {
                if (lastMessageId === 0) {
                    container.innerHTML = data.is_closed 
                        ? '<div class="text-center text-black dark:text-white py-12 text-xs italic font-bold uppercase tracking-wide">Obrolan ditutup.</div>'
                        : '<div class="text-center text-black dark:text-white py-12 text-xs italic font-bold uppercase tracking-wide">Belum ada obrolan. Mulai percakapan sekarang!</div>';
                }

                emptyPollCount++;
                if (emptyPollCount >= 3) {
                    currentPollInterval = Math.min(currentPollInterval + 2000, MAX_POLL_INTERVAL);
                }
            }

            if (data.is_closed) {
                stopPolling();
                if (inputContainer) inputContainer.classList.add('hidden');
                if (closedContainer) closedContainer.classList.remove('hidden');
                return;
            }
        } catch (e) { 
            console.error('Chat poll error:', e); 
            showErrorBanner("⚠️ Gangguan Koneksi. Mencoba menyambungkan kembali...");
            currentPollInterval = Math.min(currentPollInterval + 4000, MAX_POLL_INTERVAL);
        } finally {
            isFetching = false;
            if (isPolling) {
                pollTimeoutId = setTimeout(pollMessages, currentPollInterval);
            }
        }
    }
```
- Arti: Siklus penarikan pesan inkremental ke server dengan penanganan status HTTP terperinci, deduplikasi pesan di DOM, penutupan otomatis saat obrolan dikunci, serta perlambatan interval otomatis (adaptive backoff) saat obrolan sepi atau koneksi bermasalah.
- Fungsi:
  - Sebelum memanggil `fetch`, timer lama dibersihkan dan eksekusi dihentikan bila `!isPolling`, `isFetching`, atau tab sedang `hidden`.
  - Parameter `?after=${lastMessageId}` membuat muatan awal (`after=0`) mengambil maksimal 50 pesan terakhir, sedangkan polling berikutnya hanya mengambil pesan dengan `id > lastMessageId` (selaras dengan optimasi payload `ChatController::fetch()`).
  - Status HTTP `401` mematikan polling lalu memanfaatkan `sessionStorage` (`chat_auth_reloaded`) agar reload otomatis hanya berjalan sekali; bila masih `401` setelah reload, halaman tidak masuk ke infinite reload loop. Status `403` dan `404` langsung menghentikan polling permanen.
  - Saat ada pesan baru, spinner awal dibersihkan, tiap pesan dicek dengan `container.querySelector('[data-id="..."]')` agar tidak muncul ganda, kontainer digulir otomatis ke bawah, dan interval dikembalikan ke cepat (`4000ms`).
  - Saat 3 kali polling berturut-turut kosong (`emptyPollCount >= 3`), jeda ditambah `+2000ms` hingga mentok `20000ms`. Jika terjadi error jaringan di `catch`, jeda ditambah lebih agresif `+4000ms` (maks `20000ms`).
  - Jika server mengirim `data.is_closed === true`, polling berhenti total dan kolom input ditukar ke `#chat-closed-container`.
  - Blok `finally` menjamin `isFetching` selalu kembali `false` dan hanya menjadwalkan `setTimeout` berikutnya apabila `isPolling` masih aktif.
- Kegunaan: Memberikan kesan obrolan nyaris real-time saat aktif berbalas pesan sambil menjaga beban server dan kuota rate limit (`120,1`) tetap aman ketika ruang chat dibiarkan terbuka tanpa aktivitas.
- Manfaat & Dampak: Tanpa pola `setTimeout` di dalam `finally` (misalnya jika memakai `setInterval`), request yang lambat dapat menumpuk dan membombardir server saat jaringan melambat. Cek `data-id` di baris 183 juga melindungi dari pesan kembar ketika `sendMessage()` langsung memicu `pollMessages()` berdekatan dengan siklus timer.

#### Baris 227-303: Kontrol `startPolling`/`stopPolling` dan pengiriman pesan (`sendMessage`)
```javascript
    function startPolling() {
        if (!isPolling) {
            isPolling = true;
            currentPollInterval = MIN_POLL_INTERVAL;
            emptyPollCount = 0;
            pollMessages();
        }
    }

    function stopPolling() {
        isPolling = false;
        if (pollTimeoutId) {
            clearTimeout(pollTimeoutId);
            pollTimeoutId = null;
        }
    }

    async function sendMessage() {
        if (isSending) return;
        const msg = inputField.value.trim();
        if (!msg) return;

        isSending = true;
        inputField.disabled = true;
        sendBtn.disabled = true;
        inputField.value = '';

        try {
            const response = await fetch(CHAT_SEND_URL, {
                method: 'POST',
                headers: {
                    'X-CSRF-TOKEN': CSRF_TOKEN,
                    'Content-Type': 'application/json',
                    'Accept': 'application/json'
                },
                body: JSON.stringify({ message: msg })
            });

            if (response.status === 419) {
                showErrorBanner("⚠️ Sesi kedaluwarsa. Memuat ulang halaman...");
                setTimeout(() => window.location.reload(), 1500);
                return;
            }

            if (response.status === 403) {
                const data = await response.json();
                const errMsg = data.message || "Obrolan ini telah ditutup secara permanen oleh Admin.";
                showErrorBanner("⚠️ " + errMsg);
                stopPolling();
                
                if (inputContainer) inputContainer.classList.add('hidden');
                if (closedContainer) {
                    closedContainer.textContent = "🔒 " + errMsg;
                    closedContainer.classList.remove('hidden');
                }
                return;
            }

            if (!response.ok) throw new Error('Failed to send message');
            
            currentPollInterval = MIN_POLL_INTERVAL;
            emptyPollCount = 0;
            
            if (!isFetching) {
                await pollMessages();
            }
        } catch (error) {
            console.error('Gagal mengirim pesan:', error);
            showErrorBanner("⚠️ Pesan gagal dikirim. Silakan periksa koneksi internet Anda.");
            inputField.value = msg;
        } finally {
            isSending = false;
            inputField.disabled = false;
            sendBtn.disabled = false;
            inputField.focus();
        }
    }
```
- Arti: Fungsi hidup-mati siklus polling serta pengiriman pesan POST ke server lengkap dengan penanganan CSRF kedaluwarsa (419), penutupan thread (403), dan pengembalian teks saat gagal kirim.
- Fungsi: `startPolling()` mereset interval kembali ke 4 detik lalu langsung menarik pesan terbaru; `stopPolling()` mematikan flag dan membatalkan timeout aktif. Pada `sendMessage()`, tombol dan kolom input dikunci sambil mengosongkan kotak teks agar terasa responsif. Jika server membalas `419`, halaman dimuat ulang 1,5 detik kemudian untuk menyegarkan token CSRF. Jika `403`, obrolan langsung dikunci di UI memakai `closedContainer.textContent` (aman dari XSS). Jika berhasil, interval polling kembali cepat ke `4000ms` dan `pollMessages()` dipanggil segera agar pesan yang baru dikirim langsung muncul. Bila gagal di blok `catch`, teks pesan yang sempat dihapus dikembalikan ke `inputField.value = msg`.
- Kegunaan: Mengirim pesan penyewa maupun admin secara aman dengan pengalaman ketik yang nyaman (fokus kursor otomatis kembali ke input di blok `finally`).
- Manfaat & Dampak: Pengembalian `inputField.value = msg` saat jaringan putus mencegah pengguna kesal karena harus mengetik ulang pesan panjang. Satu catatan kecil: bila server mengembalikan `422` (misal pesan hanya berisi tag HTML sehingga disaring `strip_tags()` di `ChatController::send()`), baris 285 menangkapnya sebagai error generik "Pesan gagal dikirim. Silakan periksa koneksi internet Anda." tanpa menampilkan alasan spesifik dari JSON respons.

#### Baris 305-329: Event tombol kirim, penghematan bandwidth lifecycle tab, dan poll perdana
```javascript
    if (sendBtn) sendBtn.addEventListener('click', sendMessage);
    if (inputField) {
        inputField.addEventListener('keypress', function (e) {
            if (e.key === 'Enter') sendMessage();
        });
    }

    // Deteksi status visibilitas untuk menghemat resource bandwidth
    document.addEventListener('visibilitychange', function () {
        if (document.visibilityState === 'hidden') {
            stopPolling();
        } else {
            startPolling();
        }
    });

    window.addEventListener('focus', startPolling);
    window.addEventListener('blur', stopPolling);
    window.addEventListener('beforeunload', stopPolling);
    window.addEventListener('pagehide', stopPolling);

    // Jalankan polling pertama kali
    pollMessages();
});
</script>
```
- Arti: Mengikat pemicu kirim lewat klik tombol atau tombol `Enter`, menjeda polling saat tab tidak aktif atau jendela kehilangan fokus, dan memulai tarikan pesan pertama kali.
- Fungsi: Ketika pengguna pindah tab (`visibilitychange` -> `hidden`), klik aplikasi lain (`blur`), atau menutup halaman (`beforeunload`/`pagehide`), `stopPolling()` segera menghentikan timer. Begitu pengguna kembali ke tab atau jendela (`focus` / `visible`), `startPolling()` langsung menarik pesan baru.
- Kegunaan: Menghemat bandwidth pengguna sekaligus mencegah tab yang dibiarkan menganggur di latar belakang terus memukul endpoint `/chat-box/{reservasi}`.
- Manfaat & Dampak: Jika ruang chat sudah dalam kondisi tertutup (`is_closed === true`), perlu diperhatikan perilaku `window.addEventListener('focus', startPolling)`: ketika pengguna berpindah jendela lalu kembali memfokuskan tab, `startPolling()` akan terpicu lagi karena `isPolling` sebelumnya diset `false`, lalu menjalankan 1 kali request sebelum server menjawab `is_closed: true` dan mematikan polling kembali.

**Catatan Baris Kritis**
- Baris 96-122: `escapeHtml()` wajib dipertahankan untuk semua properti dinamis (`msg.sender`, `msg.message`, `msg.created_at`) sebelum masuk ke `bubble.innerHTML`; menghapus pemanggilan ini pada salah satu field langsung membuka celah DOM/Stored XSS.
- Baris 147-158: Penanganan `401` memakai guard `sessionStorage.getItem('chat_auth_reloaded')` agar tidak terjadi reload tak berujung ketika cookie sesi habis.
- Baris 183: Selektor `container.querySelector('[data-id="' + msg.id + '"]')` mengasumsikan `msg.id` berupa angka integer primary key; selama berasal dari kolom auto-increment `chat_messages.id`, selektor ini aman dari injection sintaks CSS selector.
- Baris 265-269: Status `419` (CSRF token kedaluwarsa) di `sendMessage()` ditangani dengan reload otomatis 1,5 detik, tetapi tidak menyimpan draf pesan yang gagal terkirim di `sessionStorage`, sehingga pesan yang diketik sesaat sebelum sesi kedaluwarsa akan hilang setelah reload.
- Baris 321: Event `focus` memanggil `startPolling()` tanpa memeriksa apakah thread sudah ditandai `is_closed` di klien, sehingga memicu satu request polling ekstra setiap kali jendela kembali difokuskan pada obrolan yang sebenarnya sudah ditutup.
