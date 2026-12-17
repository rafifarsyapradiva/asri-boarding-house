[Kembali ke indeks master resources/](../kode-resources.md)

# Klaster 10: Views admin CMS dan profil (FAQ, gallery, peraturan, reviews, settings, profile)

Dokumen ini membedah tuntas 18 file Blade di bawah `resources/views/admin/` yang menangani pengelolaan konten publik dan akun administrator di `asri-boarding-house`. Cakupannya terbagi ke enam modul: FAQ (`faq/`), galeri foto (`gallery/`), peraturan dan tata tertib (`peraturan/`), ulasan pelanggan (`reviews/`), pengaturan konten landing page (`settings/index.blade.php`), serta profil admin (`profile/edit.blade.php`).

Semua halaman memakai komponen layout `<x-app-layout>` (`resources/views/layouts/app.blade.php`) sebagai kerangka utama, lengkap dengan navigasi, aset Vite, dan listener JavaScript untuk atribut `data-confirm` (di `app.blade.php` sekitar baris 384). Sebelum masuk ke detail per file, ada beberapa pola menarik yang langsung terlihat saat membandingkan keenam modul ini. Pertama, empat modul CRUD memakai tiga gaya partial form yang berbeda: `faq/_form.blade.php` membungkus seluruh tag `<form>` lengkap dengan `@props`, `gallery/partials/form.blade.php` dan `peraturan/_form.blade.php` hanya berisi isi field plus tombol (dan `@csrf`), sedangkan `reviews/partials/form.blade.php` murni berisi input field tanpa `@csrf` maupun tombol aksi. Kedua, gaya tombol aksi dan header masih sedikit belang antara tema neo-brutalist (garis tepi `border-4` dan bayangan keras) dan gaya teks polos di `gallery`/`peraturan` serta header tipis di `faq/create` dan `faq/edit`. Ketiga, halaman `settings/index.blade.php` dan `profile/edit.blade.php` menyentuh area paling sensitif di klaster ini karena mengatur rekening transfer manual, diskon promo, iframe Google Maps, serta perubahan email dan kata sandi admin tanpa meminta kata sandi lama.

---

## `resources/views/admin/faq/index.blade.php` (147 baris)

**Konteks File**
Halaman daftar FAQ pada panel admin yang dikembalikan oleh `App\Http\Controllers\Admin\FaqController::index()` lewat `return view('admin.faq.index', compact('faqs'))` (route `admin.faq.index`). Variabel `$faqs` adalah objek paginator Laravel berisi 10 baris per halaman yang sudah diurutkan menaik berdasarkan kolom `urutan` dan memanggil `withQueryString()`. File ini menyediakan pencarian teks, notifikasi flash sukses, tabel daftar FAQ dengan badge status aktif, tombol tambah/edit/hapus, serta tautan paginasi bergaya neo-brutalist.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Pembungkus layout, slot header, dan kontainer kartu
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Manajemen FAQ') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">
```
- Arti: Membungkus isi halaman dengan layout utama aplikasi, mengisi slot judul atas dengan "Manajemen FAQ", lalu menyiapkan wadah selebar maksimal `max-w-7xl` dan kartu `admin-card` dengan warna teks adaptif terang/gelap.
- Fungsi: Blade merender komponen `AppLayout`, menyisipkan blok `<h2>` ke area header topbar, menjalankan helper translasi `__()`, dan meletakkan seluruh isi halaman di `$slot`.
- Kegunaan: Menjaga konsistensi tampilan halaman manajemen FAQ dengan modul admin lainnya tanpa menulis ulang struktur HTML, sidebar, maupun tag pemuatan CSS/JS.
- Manfaat & Dampak: Jika `<x-app-layout>` dihapus, halaman tampil mentah tanpa navigasi, stylesheet Tailwind, maupun handler konfirmasi modal hapus dari `app.blade.php`.

#### Baris 13-22: Header bagian daftar dan tombol tambah FAQ
```blade
                    <!-- Header Section -->
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Daftar FAQ (Frequently Asked Questions)</h3>
                            <p class="admin-subtitle">Kelola daftar pertanyaan dan jawaban yang sering diajukan oleh calon penyewa kost.</p>
                        </div>
                        <a href="{{ route('admin.faq.create') }}" class="admin-btn-primary" data-testid="faq-btn-create">
                            <span class="text-sm" aria-hidden="true">+</span> Tambah FAQ Baru
                        </a>
                    </div>
```
- Arti: Membuat baris judul bagian di sisi kiri (berisi heading dan subjudul) dan tombol tautan "Tambah FAQ Baru" di sisi kanan yang otomatis menumpuk vertikal saat layar sempit.
- Fungsi: `route('admin.faq.create')` menghasilkan URL ke form pembuatan FAQ. Tanda `+` diberi `aria-hidden="true"` agar screen reader langsung membaca label tombol tanpa menyebut "plus", dan atribut `data-testid="faq-btn-create"` dipakai untuk selector pengujian otomatis.
- Kegunaan: Menjadi pintu masuk utama admin saat ingin menambahkan pertanyaan dan jawaban baru untuk halaman publik `/faq`.
- Manfaat & Dampak: Jika nama route `admin.faq.create` diubah di `routes/web.php` tanpa memperbarui baris 19, halaman ini langsung gagal dimuat dengan `RouteNotFoundException`.

#### Baris 24-41: Kotak pencarian dan input kata kunci
```blade
                    <!-- Search Bar -->
                    <div class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none mb-6 flex flex-wrap gap-4 items-center justify-between shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                        <form method="GET" action="{{ route('admin.faq.index') }}" class="flex flex-wrap gap-3 items-center w-full" data-testid="faq-search-form">
                            <div class="relative flex-grow max-w-md">
                                <label for="search-input" class="sr-only">Cari FAQ</label>
                                <input type="text" 
                                       name="search" 
                                       id="search-input" 
                                       class="admin-input !py-2 !pl-10 w-full" 
                                       placeholder="Cari pertanyaan, jawaban..."
                                       value="{{ request('search') }}"
                                       data-testid="faq-search-input">
                                <div class="absolute inset-y-0 left-3 flex items-center pointer-events-none text-slate-400">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                                    </svg>
                                </div>
                            </div>
```
- Arti: Membuka kotak pencarian bergaya neo-brutalist dengan form `GET` yang mengirim parameter `search`, input teks dengan ikon kaca pembesar di sebelah kiri, dan label tersembunyi `sr-only`.
- Fungsi: Saat form disubmit, browser memuat ulang `admin.faq.index?search=...`. Nilai `request('search')` dicetak kembali ke atribut `value` (sudah di-escape oleh `{{ }}`) supaya kata kunci tetap terlihat setelah pencarian. Kelas `pointer-events-none` pada ikon SVG mencegah ikon menghalangi klik pengguna ke dalam kotak input.
- Kegunaan: Memudahkan admin menyaring daftar FAQ berdasarkan isi kolom `pertanyaan` atau `jawaban` tanpa harus membuka halaman paginasi satu per satu.
- Manfaat & Dampak: Karena memakai `GET`, URL hasil pencarian bisa di-bookmark dan tidak perlu `@csrf`. Kalau `name="search"` diubah, kondisi `$request->filled('search')` di `FaqController::index()` tidak akan menangkap kata kunci.

#### Baris 42-53: Tombol submit pencarian dan tombol reset kondisional
```blade
                            <div class="flex gap-2">
                                <button type="submit" class="admin-btn-primary !py-2.5 !px-5" data-testid="faq-btn-search">
                                    Cari
                                </button>
                                @if(request('search'))
                                    <a href="{{ route('admin.faq.index') }}" class="admin-btn-secondary !py-2.5 !px-5" data-testid="faq-btn-reset">
                                        Reset
                                    </a>
                                @endif
                            </div>
                        </form>
                    </div>
```
- Arti: Menampilkan tombol "Cari" dan, khusus ketika ada nilai `search` di query string, memunculkan tombol tautan "Reset" untuk membersihkan filter.
- Fungsi: Blade mengevaluasi truthiness `request('search')`. Jika tidak kosong, tautan menuju `admin.faq.index` tanpa parameter query ikut dirender.
- Kegunaan: Memberi jalan pintas satu klik agar admin bisa kembali ke daftar FAQ lengkap setelah selesai mencari.
- Manfaat & Dampak: Menghilangkan kondisi `@if` tidak merusak fitur, tetapi tombol Reset bakal selalu nongol meski sedang tidak ada filter aktif. Catatan kecil: jika pengguna mengetik string `"0"`, di PHP `"0"` dianggap falsy sehingga tombol Reset tidak muncul (beda dengan `request()->filled('search')`).

#### Baris 55-63: Notifikasi flash pesan sukses
```blade
                    <!-- Alert Notifications -->
                    @if(session('success'))
                        <div class="mb-6 p-4 bg-emerald-300 dark:bg-emerald-950 text-black dark:text-white border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]" role="alert" data-testid="faq-alert-success">
                            <div class="flex items-center">
                                <span class="mr-2 font-black" aria-hidden="true">✅</span>
                                <span class="font-black text-sm">{{ session('success') }}</span>
                            </div>
                        </div>
                    @endif
```
- Arti: Menampilkan kotak pemberitahuan hijau saat ada pesan flash `success` di session Laravel.
- Fungsi: Mengecek `session('success')`, lalu mencetak teksnya lewat `{{ }}` di dalam kontainer dengan `role="alert"` supaya screen reader segera mengumumkannya. Pesan flash ini otomatis hilang pada request berikutnya.
- Kegunaan: Memberi umpan balik visual setelah admin berhasil menambah, memperbarui, atau menghapus data FAQ dari `FaqController`.
- Manfaat & Dampak: File ini tidak merender `session('error')`, jadi kalau suatu saat controller mengirim flash `error`, pesannya tidak akan tampil di sini.

#### Baris 65-77: Wadah tabel dan header kolom
```blade
                    <!-- FAQ Table Component -->
                    <div class="admin-table-container">
                        <table class="admin-table" data-testid="faq-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th scope="col" class="admin-table-th">Pertanyaan</th>
                                    <th scope="col" class="admin-table-th">Jawaban</th>
                                    <th scope="col" class="admin-table-th text-center">Urutan</th>
                                    <th scope="col" class="admin-table-th text-center">Status Aktif</th>
                                    <th scope="col" class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
```
- Arti: Membuka kontainer tabel dengan lima judul kolom: Pertanyaan, Jawaban, Urutan, Status Aktif, dan Aksi.
- Fungsi: Menggunakan kelas utilitas kustom proyek (`admin-table-container`, `admin-table`, `admin-table-th`) untuk scrolling horizontal dan gaya neo-brutalist, ditambah `scope="col"` untuk aksesibilitas pembaca layar.
- Kegunaan: Menata struktur penyajian data FAQ agar mudah dipindai admin.
- Manfaat & Dampak: Jumlah kolom di sini (5) harus sinkron dengan nilai `colspan="5"` di baris empty state (baris 127). Kalau menambah kolom baru tanpa mengubah `colspan`, tata letak tabel saat kosong akan miring.

#### Baris 78-99: Loop baris FAQ dan empat kolom data
```blade
                                @forelse($faqs as $faq)
                                    <tr class="admin-table-tr" data-testid="faq-row-{{ $faq->id }}">
                                        <!-- Pertanyaan -->
                                        <td class="admin-table-td !whitespace-normal font-bold text-slate-800 dark:text-slate-100 max-w-[250px] break-words" title="{{ $faq->pertanyaan }}">
                                            {{ \Illuminate\Support\Str::limit($faq->pertanyaan ?? '-', 80) }}
                                        </td>
                                        <!-- Jawaban -->
                                        <td class="admin-table-td !whitespace-normal text-slate-500 dark:text-slate-400 font-medium max-w-[350px] break-words" title="{{ $faq->jawaban }}">
                                            {{ \Illuminate\Support\Str::limit($faq->jawaban ?? '-', 100) }}
                                        </td>
                                        <!-- Urutan -->
                                        <td class="admin-table-td text-center font-bold text-slate-700 dark:text-slate-300">
                                            {{ $faq->urutan ?? 0 }}
                                        </td>
                                        <!-- Status Aktif (Badge) -->
                                        <td class="admin-table-td text-center">
                                            @if($faq->is_active)
                                                <span class="admin-badge admin-badge-success" data-testid="faq-status-active">Aktif</span>
                                            @else
                                                <span class="admin-badge admin-badge-danger" data-testid="faq-status-inactive">Non-Aktif</span>
                                            @endif
                                        </td>
```
- Arti: Mengulang setiap item di `$faqs` menjadi satu baris tabel yang memuat cuplikan pertanyaan, cuplikan jawaban, angka urutan, dan badge status aktif/non-aktif.
- Fungsi: `Str::limit()` memotong teks pertanyaan maksimal 80 karakter dan jawaban maksimal 100 karakter (menambah `...`), sambil menaruh versi lengkap di atribut `title` agar muncul sebagai tooltip saat cursor diarahkan. Operator `??` memberi nilai cadangan `-` atau `0` jika kolom bernilai `null`. Percabangan `@if($faq->is_active)` memilih kelas badge hijau atau merah.
- Kegunaan: Menjaga tinggi baris tabel tetap ringkas meskipun isi jawaban FAQ panjang, sekaligus langsung menunjukkan urutan tampil dan status publikasinya.
- Manfaat & Dampak: Tanpa `!whitespace-normal` dan `break-words`, teks panjang bisa melebar ke samping dan memaksa scroll horizontal jauh. Karena atribut `title` dan isi sel sama-sama memakai `{{ }}`, karakter HTML dari database tetap aman dari XSS.

#### Baris 100-124: Kolom aksi edit dan form hapus
```blade
                                        <!-- Aksi -->
                                        <td class="admin-table-td">
                                            <div class="flex items-center gap-2">
                                                <a href="{{ route('admin.faq.edit', $faq->id) }}" 
                                                   class="inline-flex items-center px-2 py-1 bg-cyan-300 hover:bg-cyan-400 text-black border-2 border-black dark:border-white font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_rgba(0,0,0,1)] dark:shadow-[1.5px_1.5px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] transition-all cursor-pointer"
                                                   data-testid="faq-btn-edit-{{ $faq->id }}">
                                                    Edit
                                                </a>
                                                <form action="{{ route('admin.faq.destroy', $faq->id) }}" 
                                                      method="POST" 
                                                      class="inline" 
                                                      data-confirm="Apakah Anda yakin ingin menghapus FAQ ini?" 
                                                      data-title="Hapus FAQ" 
                                                      data-confirm-danger="true">
                                                    @csrf
                                                    @method('DELETE')
                                                    <button type="submit" 
                                                            class="inline-flex items-center px-2 py-1 bg-red-400 hover:bg-red-500 text-white border-2 border-black dark:border-white font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_rgba(0,0,0,1)] dark:shadow-[1.5px_1.5px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] transition-all cursor-pointer"
                                                            data-testid="faq-btn-delete-{{ $faq->id }}">
                                                        Hapus
                                                    </button>
                                                </form>
                                            </div>
                                        </td>
                                    </tr>
```
- Arti: Menampilkan tombol "Edit" warna cyan (tautan ke halaman ubah) dan tombol "Hapus" warna merah (form `POST` yang disamarkan menjadi `DELETE`).
- Fungsi: `@csrf` menyisipkan token keamanan CSRF, sedangkan `@method('DELETE')` menambahkan input hidden `_method=DELETE` agar route resource `admin.faq.destroy` menerima request. Atribut `data-confirm`, `data-title`, dan `data-confirm-danger="true"` dicegat oleh skrip global di `resources/views/layouts/app.blade.php` untuk menampilkan modal konfirmasi sebelum submit benar-benar dikirim.
- Kegunaan: Mengizinkan admin mengubah atau menghapus satu item FAQ secara aman dari salah klik.
- Manfaat & Dampak: Menghapus `@csrf` memicu error `419 Page Expired`, dan menghapus `@method('DELETE')` memicu `405 Method Not Allowed`. Jika atribut `data-confirm` dihapus, klik "Hapus" langsung menghapus baris FAQ di database tanpa dialog peringatan.

#### Baris 125-134: State kosong dan penutup tabel
```blade
                                @empty
                                    <tr>
                                        <td colspan="5" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic" data-testid="faq-empty-state">
                                            Belum ada data FAQ yang terdaftar.
                                        </td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>
```
- Arti: Menampilkan satu baris pesan miring di tengah tabel ketika `$faqs` kosong, lalu menutup `<tbody>`, `<table>`, dan kontainer tabel.
- Fungsi: Blok `@empty` milik Blade `@forelse` hanya dirender jika jumlah item koleksi adalah 0.
- Kegunaan: Memberi kejelasan kepada admin bahwa data memang kosong, bukan tabel yang gagal dimuat.
- Manfaat & Dampak: Pesannya bersifat tetap dan belum membedakan antara tabel yang benar-benar kosong dengan hasil pencarian yang tidak menemukan kecocokan, sehingga admin yang salah ketik kata kunci bisa sempat mengira seluruh FAQ terhapus.

#### Baris 136-147: Paginasi dan penutup kontainer
```blade
                    <!-- Pagination -->
                    @if($faqs->hasPages())
                        <div class="mt-6" data-testid="faq-pagination">
                            {{ $faqs->links('vendor.pagination.neo-brutalist') }}
                        </div>
                    @endif

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Menampilkan navigasi halaman kustom `neo-brutalist` hanya jika jumlah data melebihi satu halaman, lalu menutup seluruh tag pembungkus dan layout.
- Fungsi: `$faqs->hasPages()` mengembalikan `true` jika total data lebih dari 10 (batas di `FaqController::index()`). `$faqs->links(...)` merender template `resources/views/vendor/pagination/neo-brutalist.blade.php`.
- Kegunaan: Memungkinkan perpindahan antar halaman daftar FAQ dengan parameter pencarian tetap terbawa berkat `withQueryString()` di controller.
- Manfaat & Dampak: Pengecekan `hasPages()` mencegah munculnya `<div class="mt-6">` kosong saat data sedikit. Jika view `vendor.pagination.neo-brutalist` dihapus atau diganti namanya, halaman FAQ dengan lebih dari 10 data akan error `View not found`.

**Catatan Baris Kritis**
- Baris 108-115: Jalur penghapusan permanen data FAQ (`admin.faq.destroy`). Wajib mempertahankan `@csrf`, `@method('DELETE')`, dan atribut `data-confirm` agar aman dari serangan CSRF serta penghapusan tidak sengaja.
- Baris 46: Kondisi `@if(request('search'))` mengevaluasi truthiness PHP, sehingga kata kunci `"0"` tidak akan memunculkan tombol Reset meski controller tetap memfilternya.

---

## `resources/views/admin/faq/create.blade.php` (31 baris)

**Konteks File**
Halaman penambahan FAQ baru yang dikembalikan oleh `App\Http\Controllers\Admin\FaqController::create()` (route `admin.faq.create`). File ini sengaja dibuat sangat tipis karena seluruh field dan tag `<form>` diserahkan ke partial `resources/views/admin/faq/_form.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Layout, slot header, dan kontainer selebar `max-w-3xl`
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-semibold text-xl text-gray-800 dark:text-gray-200 leading-tight">
            {{ __('Tambah FAQ Baru') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-3xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">
```
- Arti: Membungkus halaman dalam `<x-app-layout>`, mengatur judul topbar "Tambah FAQ Baru", dan membatasi lebar kartu form ke `max-w-3xl` agar nyaman dibaca.
- Fungsi: Merender kerangka aplikasi standar dengan ukuran wadah lebih sempit dibanding halaman tabel (`max-w-7xl`).
- Kegunaan: Memberi ruang fokus yang pas untuk form satu kolom pada pembuatan FAQ.
- Manfaat & Dampak: Perhatikan bahwa kelas `<h2>` di baris 3 memakai gaya bawaan Breeze (`font-semibold text-gray-800 dark:text-gray-200`), berbeda dari `faq/index.blade.php` dan modul lain yang memakai `font-black text-black uppercase tracking-wider`. Secara fungsi aman, hanya konsistensi visual yang sedikit berbeda.

#### Baris 13-19: Judul internal form
```blade
                    <!-- Header Section -->
                    <div class="mb-6 border-b border-slate-100 dark:border-slate-700/50 pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span aria-hidden="true">❓</span> Form FAQ Baru
                        </h3>
                        <p class="admin-subtitle">Silakan isi detail pertanyaan dan jawaban FAQ untuk dipublikasikan.</p>
                    </div>
```
- Arti: Menampilkan judul kecil "Form FAQ Baru" dengan emoji tanda tanya dan deskripsi singkat, dipisahkan garis tipis di bawahnya.
- Fungsi: Emoji dibungkus `<span aria-hidden="true">` agar tidak mengganggu pembaca layar.
- Kegunaan: Memberi konteks singkat kepada admin sebelum mengisi formulir.
- Manfaat & Dampak: Garis pemisah di baris 14 masih memakai `border-b border-slate-100` (tipis), bukan `border-b-4 border-black` seperti di `gallery` dan `peraturan`.

#### Baris 21-31: Penyertaan partial `_form` dan penutup
```blade
                    <!-- Reusable Form Partial -->
                    @include('admin.faq._form', [
                        'action' => route('admin.faq.store'),
                        'submitLabel' => 'Simpan FAQ'
                    ])

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Menyisipkan template `resources/views/admin/faq/_form.blade.php` dengan dua data: URL tujuan `action` dan teks tombol `submitLabel`, lalu menutup semua elemen pembungkus.
- Fungsi: `@include` merender partial dengan meneruskan array data tambahan. Karena `method`, `faq`, dan `cancelRoute` tidak dikirim, partial akan mengandalkan nilai default-nya (`POST`, `null`, dan route `admin.faq.index`).
- Kegunaan: Menghindari duplikasi kode form antara halaman tambah dan halaman edit FAQ.
- Manfaat & Dampak: Kunci `'action'` wajib dikirim karena di `_form.blade.php` tidak punya nilai default. Jika dihapus, Blade langsung melempar `Undefined variable $action`.

**Catatan Baris Kritis**
- File ini murni pembungkus tipis untuk `admin.faq._form` tanpa jalur keamanan kritis; validasi, token CSRF, dan penyimpanan seluruhnya ada di `_form.blade.php` dan `FaqController::store()`.

---

## `resources/views/admin/faq/edit.blade.php` (33 baris)

**Konteks File**
Halaman pengubahan FAQ yang dikembalikan oleh `App\Http\Controllers\Admin\FaqController::edit(Faq $faq)` lewat `return view('admin.faq.edit', compact('faq'))` (route `admin.faq.edit`). Strukturnya hampir identik dengan `create.blade.php`, dengan tambahan parameter `method`, model `$faq`, dan target URL `admin.faq.update`.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Layout, header, dan judul form edit
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-semibold text-xl text-gray-800 dark:text-gray-200 leading-tight">
            {{ __('Edit FAQ') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-3xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="mb-6 border-b border-slate-100 dark:border-slate-700/50 pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span aria-hidden="true">✏️</span> Form Edit FAQ
                        </h3>
                        <p class="admin-subtitle">Silakan ubah detail pertanyaan dan jawaban FAQ di bawah ini.</p>
                    </div>
```
- Arti: Membuka layout utama dengan judul "Edit FAQ", kartu selebar `max-w-3xl`, dan heading "Form Edit FAQ" beserta subjudulnya.
- Fungsi: Sama seperti `create.blade.php`, merender slot header dan teks pengantar dengan `aria-hidden="true"` pada emoji pensil.
- Kegunaan: Membedakan secara visual bahwa admin sedang mengubah data yang sudah ada, bukan membuat entri baru.
- Manfaat & Dampak: Masih mewarisi perbedaan gaya heading non-neo-brutalist (`font-semibold`) dan garis bawah tipis `border-b` seperti `create.blade.php`.

#### Baris 21-33: Penyertaan partial `_form` untuk mode update dan penutup
```blade
                    <!-- Reusable Form Partial -->
                    @include('admin.faq._form', [
                        'action' => route('admin.faq.update', $faq->id),
                        'method' => 'PUT',
                        'faq' => $faq,
                        'submitLabel' => 'Perbarui FAQ'
                    ])

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Memanggil `admin.faq._form` dengan URL update berdasarkan `$faq->id`, metode `PUT`, objek model `$faq` untuk mengisi nilai awal input, dan label tombol "Perbarui FAQ".
- Fungsi: Blade menyuntikkan empat variabel tersebut ke partial. Partial lalu menyisipkan `@method('PUT')` karena nilai `$method` bukan `POST`.
- Kegunaan: Menampilkan form FAQ yang sudah terisi data lama agar admin tinggal merevisi bagian yang perlu diubah.
- Manfaat & Dampak: Jika `'method' => 'PUT'` dihilangkan, form akan mengirim `POST` ke URL `admin/faq/{id}` dan Laravel menolak dengan error `405 Method Not Allowed`. Jika `$faq` tidak dikirim dari controller, ekspresi `$faq->id` di baris 23 langsung gagal.

**Catatan Baris Kritis**
- Baris 23-24: Pasangan `route('admin.faq.update', $faq->id)` dan `'method' => 'PUT'` mengarahkan perubahan ke baris database tertentu; jika `'method'` terhapus atau typo, proses simpan gagal total dengan HTTP 405.

---

## `resources/views/admin/faq/_form.blade.php` (114 baris)

**Konteks File**
Partial form bersama yang di-include oleh `resources/views/admin/faq/create.blade.php` dan `edit.blade.php`. Berbeda dari partial modul lain di klaster ini, file ini memegang kendali penuh atas tag `<form>`, token CSRF, method spoofing, seluruh input (`pertanyaan`, `jawaban`, `urutan`, `is_active`), dan tombol aksi. Partial ini juga paling lengkap dalam hal atribut aksesibilitas (`aria-*`, `role="alert"`) dan `data-testid`.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Deklarasi `@props` dan resolusi rute batal
```blade
@props([
    'faq' => null,
    'action',
    'method' => 'POST',
    'submitLabel' => 'Simpan FAQ',
    'cancelRoute' => null,
])

@php
    $resolvedCancelRoute = $cancelRoute ?? route('admin.faq.index');
@endphp
```
- Arti: Mendefinisikan lima parameter yang diharapkan partial (dengan nilai default untuk empat di antaranya) dan menghitung URL fallback tombol "Batal".
- Fungsi: `@props` pada dasarnya adalah direktif untuk komponen Blade anonim (`resources/views/components/`). Di blok `@php`, jika `$cancelRoute` bernilai `null`, `$resolvedCancelRoute` diisi `route('admin.faq.index')`.
- Kegunaan: Membuat form cukup fleksibel untuk dipakai di halaman tambah maupun edit, termasuk jika nanti ingin mengarahkan tombol Batal ke halaman lain.
- Manfaat & Dampak: Karena file ini dipanggil lewat `@include` (bukan `<x-...>`), penggunaan `@props` bergantung pada konteks variabel `$attributes` yang kebetulan terbawa dari `<x-app-layout>`. Jika suatu hari partial ini di-include di luar komponen Blade tanpa `$attributes`, Laravel bisa melempar `Undefined variable $attributes`. Memindahkan default ke `@php` atau mengubahnya jadi komponen anonim murni akan lebih aman.

#### Baris 13-17: Pembukaan tag `<form>`, CSRF, dan method spoofing
```blade
<form method="POST" action="{{ $action }}" class="space-y-6" data-testid="faq-form">
    @csrf
    @if(strtoupper($method) !== 'POST')
        @method($method)
    @endif
```
- Arti: Membuka form `POST` menuju `$action`, menambahkan token CSRF, dan menyisipkan input hidden `_method` jika `$method` bukan `POST`.
- Fungsi: `strtoupper($method)` memastikan perbandingan tetap akurat walaupun pemanggil mengirim `'put'` huruf kecil. HTML form hanya mendukung `GET` dan `POST`, sehingga Laravel butuh `@method('PUT')` untuk rute update.
- Kegunaan: Menyatukan mekanisme kirim data untuk mode create (`POST`) dan edit (`PUT`/`PATCH`) dalam satu file.
- Manfaat & Dampak: Menghapus `@csrf` menyebabkan setiap submit ditolak middleware CSRF (HTTP 419). Menghapus blok `@if` membuat mode edit tidak bisa mencapai `FaqController::update()`.

#### Baris 19-40: Input teks `pertanyaan`
```blade
    <!-- Pertanyaan -->
    <div>
        <label for="pertanyaan" class="admin-label">
            Pertanyaan <span class="text-red-500">*</span>
        </label>
        <input type="text" 
               id="pertanyaan" 
               name="pertanyaan" 
               value="{{ old('pertanyaan', $faq->pertanyaan ?? '') }}" 
               placeholder="Masukkan pertanyaan FAQ" 
               class="admin-input @error('pertanyaan') border-red-500 focus:ring-red-100 @enderror"
               required
               aria-required="true"
               @error('pertanyaan')
                   aria-invalid="true"
                   aria-describedby="pertanyaan-error"
               @enderror
               data-testid="faq-input-pertanyaan">
        @error('pertanyaan')
            <span id="pertanyaan-error" class="text-red-500 text-xs mt-1.5 block font-bold" role="alert">⚠️ {{ $message }}</span>
        @enderror
    </div>
```
- Arti: Field input satu baris wajib diisi untuk judul pertanyaan FAQ, lengkap dengan penanda bintang merah, pemulihan input lama, dan pesan error validasi.
- Fungsi: `old('pertanyaan', $faq->pertanyaan ?? '')` memprioritaskan input dari submit sebelumnya yang gagal validasi, lalu nilai database saat edit, lalu string kosong. Ketika validasi gagal, `@error('pertanyaan')` menambahkan border merah, `aria-invalid="true"`, dan `aria-describedby="pertanyaan-error"` yang terhubung ke `<span>` error ber-`role="alert"`.
- Kegunaan: Menangkap teks pertanyaan FAQ yang akan tampil di accordion/daftar FAQ publik.
- Manfaat & Dampak: Pemakaian `aria-describedby` dan `role="alert"` membantu pengguna pembaca layar tahu persis field mana yang bermasalah. Jika `old()` dihapus, ketikan admin langsung hilang tiap kali field lain gagal validasi.

#### Baris 42-61: Textarea `jawaban`
```blade
    <!-- Jawaban -->
    <div>
        <label for="jawaban" class="admin-label">
            Jawaban <span class="text-red-500">*</span>
        </label>
        <textarea id="jawaban" 
                  name="jawaban" 
                  placeholder="Masukkan jawaban FAQ..." 
                  class="admin-textarea @error('jawaban') border-red-500 focus:ring-red-100 @enderror !h-36"
                  required
                  aria-required="true"
                  @error('jawaban')
                      aria-invalid="true"
                      aria-describedby="jawaban-error"
                  @enderror
                  data-testid="faq-input-jawaban">{{ old('jawaban', $faq->jawaban ?? '') }}</textarea>
        @error('jawaban')
            <span id="jawaban-error" class="text-red-500 text-xs mt-1.5 block font-bold" role="alert">⚠️ {{ $message }}</span>
        @enderror
    </div>
```
- Arti: Kotak teks multi-baris setinggi `!h-36` untuk mengisi jawaban FAQ.
- Fungsi: Berbeda dari `<input>`, nilai awal `<textarea>` ditaruh langsung di antara tag buka dan tutup tanpa spasi tambahan agar tidak muncul indentasi hantu. Atribut validasi dan aksesibilitasnya identik dengan field `pertanyaan`.
- Kegunaan: Menyimpan jawaban lengkap untuk pertanyaan yang sering ditanyakan calon penyewa.
- Manfaat & Dampak: Jika seseorang memformat ulang kode dengan memberi baris baru di antara `<textarea>` dan `{{ old(...) }}`, spasi indentasi akan ikut tersimpan ke database saat disubmit.

#### Baris 63-88: Input angka `urutan`
```blade
    <!-- Urutan Tampil -->
    <div>
        <label for="urutan" class="admin-label">
            Urutan Tampil <span class="text-red-500">*</span>
        </label>
        <input type="number" 
               id="urutan" 
               name="urutan" 
               value="{{ old('urutan', $faq->urutan ?? 0) }}" 
               min="0" 
               placeholder="Contoh: 1 (Urutan tampil paling atas)" 
               class="admin-input @error('urutan') border-red-500 focus:ring-red-100 @enderror"
               required
               aria-required="true"
               @error('urutan')
                   aria-invalid="true"
                   aria-describedby="urutan-error"
               @enderror
               data-testid="faq-input-urutan">
        <p class="text-xs text-slate-400 dark:text-slate-500 mt-1.5">
            Mengatur posisi tampil FAQ. Angka lebih kecil akan tampil lebih dulu.
        </p>
        @error('urutan')
            <span id="urutan-error" class="text-red-500 text-xs mt-1.5 block font-bold" role="alert">⚠️ {{ $message }}</span>
        @enderror
    </div>
```
- Arti: Input numerik untuk menentukan urutan tampil FAQ dengan nilai minimum `0` dan default `0`.
- Fungsi: Membatasi input browser ke angka bulat (`type="number"`, default `step="1"`) tidak kurang dari `0`, sambil menampilkan teks bantuan dan pesan error bila validasi gagal.
- Kegunaan: Mengendalikan urutan tampilan di tabel admin maupun halaman publik (`orderBy('urutan', 'asc')`).
- Manfaat & Dampak: Di `FaqController`, aturan validasi `urutan` hanya `['required', 'integer']` tanpa `min:0`. Jadi pembatasan `min="0"` di baris 72 hanya bekerja di sisi browser dan masih bisa dilewati lewat request manual (misalnya cURL/DevTools).

#### Baris 90-103: Checkbox status aktif dengan input hidden cadangan
```blade
    <!-- Status Aktif (Hidden default 0 + Checkbox 1 for correct POST handling on unchecking) -->
    <div class="flex items-center gap-3 py-2">
        <input type="hidden" name="is_active" value="0">
        <input type="checkbox" 
               id="is_active" 
               name="is_active" 
               value="1" 
               {{ old('is_active', $faq->is_active ?? true) ? 'checked' : '' }} 
               class="admin-checkbox"
               data-testid="faq-checkbox-is-active">
        <label for="is_active" class="text-sm font-bold text-slate-700 dark:text-slate-200 cursor-pointer">
            Aktif / Tampilkan di Halaman Publik
        </label>
    </div>
```
- Arti: Checkbox untuk menyalakan atau mematikan tampilan FAQ di halaman publik, didahului input tersembunyi bernilai `0` dengan `name` yang sama.
- Fungsi: Dalam spesifikasi HTML, checkbox yang tidak dicentang tidak dikirim ke server. Input hidden `value="0"` memastikan `is_active=0` tetap terkirim saat admin melepas centang; jika dicentang, input kedua (`value="1"`) menimpanya. Saat validasi gagal setelah dilepas centang, `old('is_active')` berisi string `'0'` yang bersifat falsy di PHP, sehingga checkbox tetap tidak tercentang (tidak balik ke `true`).
- Kegunaan: Memungkinkan admin menyimpan draf FAQ atau menyembunyikan FAQ sementara tanpa menghapusnya.
- Manfaat & Dampak: Urutan kedua input ini wajib dipertahankan (hidden dulu, baru checkbox). Jika dibalik, nilai `0` dari input hidden akan selalu menimpa `1` sehingga FAQ tidak pernah bisa diaktifkan.

#### Baris 105-114: Tombol batal dan submit
```blade
    <!-- Action Buttons -->
    <div class="flex items-center justify-end gap-3 pt-4 border-t border-slate-100 dark:border-slate-700/50">
        <a href="{{ $resolvedCancelRoute }}" class="admin-btn-secondary" data-testid="faq-btn-cancel">
            Batal
        </a>
        <button type="submit" class="admin-btn-primary" data-testid="faq-btn-submit">
            {{ $submitLabel }}
        </button>
    </div>
</form>
```
- Arti: Baris tombol rata kanan di bagian bawah form berisi tautan "Batal" dan tombol submit dinamis, lalu menutup `</form>`.
- Fungsi: Tautan "Batal" mengarahkan ke `$resolvedCancelRoute` tanpa mengirim data. Tombol submit memicu validasi HTML5 browser lalu mengirim form.
- Kegunaan: Memberi jalan keluar aman bagi admin jika batal mengisi/mengedit, serta tombol simpan dengan label sesuai konteks ("Simpan FAQ" atau "Perbarui FAQ").
- Manfaat & Dampak: Menggunakan `<a>` untuk tombol Batal (bukan `<button type="reset">`) menjaga perilaku konsisten dengan kembali ke daftar FAQ.

**Catatan Baris Kritis**
- Baris 1-7: Direktif `@props` dipakai di dalam partial yang dipanggil dengan `@include`, bukan komponen Blade anonim. Jika suatu saat file ini di-include di luar `<x-app-layout>` (atau konteks komponen lain), `$attributes` bisa tidak terdefinisi dan memicu error runtime.
- Baris 14-17: Titik `@csrf` dan `@method($method)` untuk form create/update FAQ.
- Baris 92-97: Urutan `<input type="hidden" name="is_active" value="0">` sebelum `<input type="checkbox" name="is_active" value="1">` menjaga nilai `old('is_active')` saat validasi gagal dan nilai saat uncheck; jangan ditukar posisinya.

---

## `resources/views/admin/gallery/index.blade.php` (159 baris)

**Konteks File**
Halaman manajemen daftar foto galeri yang dikembalikan oleh `App\Http\Controllers\Admin\GalleryController::index()` lewat `return view('admin.gallery.index', compact('galleries'))` (route `admin.gallery.index`). Dibanding modul FAQ, halaman ini menambahkan dropdown filter status (`active`/`inactive`), kolom nomor urut otomatis, serta thumbnail pratinjau gambar dari accessor `fotoUrl` milik model `App\Models\Gallery`.

### Bedah Per Baris / Blok Kode

#### Baris 1-22: Layout, slot header, dan judul bagian daftar galeri
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Manajemen Galeri') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Daftar Galeri Kost</h3>
                            <p class="admin-subtitle">Kelola foto-foto suasana dan kamar Kost Asri yang ditampilkan di landing page.</p>
                        </div>
                        <a href="{{ route('admin.gallery.create') }}" class="admin-btn-primary">
                            <span class="text-sm">+</span> Tambah Foto Galeri
                        </a>
                    </div>
```
- Arti: Membungkus halaman di `<x-app-layout>`, menampilkan judul topbar "Manajemen Galeri" bergaya huruf besar tebal, lalu menyusun heading "Daftar Galeri Kost" sejajar dengan tombol "Tambah Foto Galeri".
- Fungsi: `route('admin.gallery.create')` mengarahkan admin ke form unggah foto baru. Berbeda dari `faq/index.blade.php`, tombol di sini tidak memiliki `data-testid` maupun `aria-hidden="true"` pada tanda `+`.
- Kegunaan: Menyediakan titik masuk utama bagi admin untuk menambah dokumentasi foto kost yang tampil di landing page.
- Manfaat & Dampak: Jika route `admin.gallery.create` tidak terdaftar, halaman akan gagal dirender saat Laravel mengevaluasi helper `route()`.

#### Baris 24-32: Alert notifikasi sukses
```blade
                    <!-- Alert Notifications -->
                    @if(session('success'))
                        <div class="p-4 mb-6 bg-emerald-400 dark:bg-emerald-800 border-4 border-black dark:border-white text-black dark:text-white font-extrabold shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                            <div class="flex items-center">
                                <span class="mr-2">✅</span>
                                <span class="font-semibold text-sm">{{ session('success') }}</span>
                            </div>
                        </div>
                    @endif
```
- Arti: Menampilkan banner hijau berbingkai tebal ketika session membawa flash `success`.
- Fungsi: Posisinya ditaruh di atas kotak pencarian (berbeda dari `faq/index.blade.php` yang menaruhnya di bawah kotak pencarian) dengan warna `bg-emerald-400` dan tanpa `role="alert"`.
- Kegunaan: Mengabarkan keberhasilan operasi tambah, ubah, atau hapus foto galeri dari `GalleryController`.
- Manfaat & Dampak: Sama seperti FAQ, blok ini tidak membaca `session('error')`, jadi error non-validasi tidak akan tampil lewat komponen ini.

#### Baris 34-59: Form pencarian dan dropdown filter status
```blade
                    <!-- Search Bar & Filters -->
                    <div class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none mb-6 flex flex-wrap gap-4 items-center justify-between shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                        <form method="GET" action="{{ route('admin.gallery.index') }}" class="flex flex-wrap gap-3 items-center w-full">
                            <div class="relative flex-grow max-w-md">
                                <label for="search-input" class="sr-only">Cari Galeri</label>
                                <input type="text" 
                                       name="search" 
                                       id="search-input" 
                                       class="admin-input !py-2 !pl-10 w-full" 
                                       placeholder="Cari judul, deskripsi..."
                                       value="{{ request('search') }}"
                                       aria-label="Cari judul atau deskripsi galeri">
                                <div class="absolute inset-y-0 left-3 flex items-center pointer-events-none text-slate-400">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                                    </svg>
                                </div>
                            </div>
                            <div class="relative w-44">
                                <label for="status-filter" class="sr-only">Filter Status</label>
                                <select id="status-filter" name="status" class="admin-input !py-2 w-full" aria-label="Filter status galeri">
                                    <option value="">Semua Status</option>
                                    <option value="active" @selected(request('status') === 'active')>Aktif</option>
                                    <option value="inactive" @selected(request('status') === 'inactive')>Non-Aktif</option>
                                </select>
                            </div>
```
- Arti: Membuat kotak filter `GET` berisi input kata kunci (`search`) untuk judul/deskripsi dan dropdown `status` dengan tiga opsi: semua, aktif, dan non-aktif.
- Fungsi: Direktif Blade `@selected(...)` (tersedia sejak Laravel 9+) otomatis mencetak atribut `selected` bila query `status` persis sama dengan `'active'` atau `'inactive'`. Input dan select punya label `sr-only` sekaligus `aria-label`.
- Kegunaan: Mempermudah admin memilah foto mana yang masih tampil di landing page dan mana yang sudah disembunyikan.
- Manfaat & Dampak: Di `GalleryController::index()` baris 28, query memakai `$query->where('is_active', $status === 'active')`. Artinya nilai `value="active"` harus persis sama dengan yang dicek controller; kalau diganti jadi `"1"`, semua filter status akan terbaca sebagai non-aktif.

#### Baris 60-71: Tombol filter dan reset kondisional
```blade
                            <div class="flex gap-2">
                                <button type="submit" class="admin-btn-primary !py-2.5 !px-5">
                                    Filter
                                </button>
                                @if(request('search') || (request('status') !== null && request('status') !== ''))
                                    <a href="{{ route('admin.gallery.index') }}" class="admin-btn-secondary !py-2.5 !px-5">
                                        Reset
                                    </a>
                                @endif
                            </div>
                        </form>
                    </div>
```
- Arti: Menampilkan tombol "Filter" dan memunculkan tautan "Reset" bila parameter `search` terisi atau `status` dipilih (bukan `null` dan bukan string kosong).
- Fungsi: Kondisi `request('status') !== null && request('status') !== ''` dibuat ketat agar opsi "Semua Status" (`value=""`) tidak dianggap filter aktif, lalu tetap sinkron dengan pengecekan `when(...)` di `GalleryController::index()` baris 26.
- Kegunaan: Mengembalikan daftar galeri ke kondisi awal tanpa filter dengan satu klik.
- Manfaat & Dampak: Sama seperti FAQ, `request('search')` masih memakai pengecekan truthiness, jadi pencarian `"0"` tanpa filter status tidak akan menampilkan tombol Reset.

#### Baris 73-93: Header tabel, loop `@forelse`, dan nomor urut paginasi
```blade
                    <!-- Gallery Table Component -->
                    <div class="admin-table-container">
                        <table class="admin-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th scope="col" class="admin-table-th text-center w-12">No.</th>
                                    <th scope="col" class="admin-table-th">Foto</th>
                                    <th scope="col" class="admin-table-th">Judul</th>
                                    <th scope="col" class="admin-table-th">Deskripsi</th>
                                    <th scope="col" class="admin-table-th text-center">Urutan</th>
                                    <th scope="col" class="admin-table-th text-center">Status Aktif</th>
                                    <th scope="col" class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                @forelse($galleries as $gallery)
                                    <tr class="admin-table-tr" data-testid="gallery-row-{{ $gallery->id }}">
                                        <!-- No. -->
                                        <td class="admin-table-td text-center font-bold text-slate-500 dark:text-slate-400">
                                            {{ $loop->iteration + $galleries->firstItem() - 1 }}
                                        </td>
```
- Arti: Membuka tabel 7 kolom, memulai iterasi `@forelse` dengan `data-testid="gallery-row-{id}"`, dan mencetak nomor baris berkelanjutan lintas halaman.
- Fungsi: Rumus `$loop->iteration + $galleries->firstItem() - 1` membuat baris pertama halaman 2 bernomor 11 (bukan kembali ke 1) karena tiap halaman berisi 10 item.
- Kegunaan: Membantu admin menghitung posisi foto secara cepat saat menelusuri beberapa halaman paginasi.
- Manfaat & Dampak: Rumus ini aman dari error `null` karena berada di dalam cabang data `@forelse` (ketika kosong, `@empty` yang dijalankan). Namun jika controller suatu saat mengirim `Collection` biasa alih-alih `LengthAwarePaginator`, pemanggilan `firstItem()` akan melempar `BadMethodCallException`.

#### Baris 94-123: Pratinjau foto, judul, deskripsi, urutan, dan status aktif
```blade
                                        <!-- Foto Preview -->
                                        <td class="admin-table-td">
                                            @if($gallery->foto_url)
                                                <img src="{{ $gallery->foto_url }}" alt="{{ $gallery->judul }}" class="w-16 h-16 object-cover rounded-none border-4 border-black dark:border-white shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] dark:shadow-[3px_3px_0px_0px_rgba(255,255,255,1)]">
                                            @else
                                                <div class="w-16 h-16 bg-slate-100 dark:bg-slate-800 border-4 border-dashed border-black dark:border-white rounded-none flex items-center justify-center text-xs text-slate-400 dark:text-slate-500 font-bold shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] dark:shadow-[3px_3px_0px_0px_rgba(255,255,255,1)]">
                                                    No Image
                                                </div>
                                            @endif
                                        </td>
                                        <!-- Judul -->
                                        <td class="admin-table-td !whitespace-normal font-bold text-slate-800 dark:text-slate-100 max-w-[200px] break-words" title="{{ $gallery->judul }}">
                                            {{ $gallery->judul }}
                                        </td>
                                        <!-- Deskripsi -->
                                        <td class="admin-table-td !whitespace-normal text-slate-500 dark:text-slate-400 font-medium max-w-[300px] break-words" title="{{ $gallery->deskripsi }}">
                                            {{ $gallery->deskripsi ?? '-' }}
                                        </td>
                                        <!-- Urutan -->
                                        <td class="admin-table-td text-center font-bold text-slate-700 dark:text-slate-300">
                                            {{ $gallery->urutan }}
                                        </td>
                                        <!-- Status Aktif -->
                                        <td class="admin-table-td text-center">
                                            @if($gallery->is_active)
                                                <span class="admin-badge admin-badge-success">Aktif</span>
                                            @else
                                                <span class="admin-badge admin-badge-danger">Non-Aktif</span>
                                            @endif
                                        </td>
```
- Arti: Menampilkan thumbnail kotak 64x64 (`w-16 h-16`) atau placeholder "No Image", diikuti judul, deskripsi (dengan fallback `-`), angka urutan, dan badge status aktif/non-aktif.
- Fungsi: `$gallery->foto_url` memanggil accessor `fotoUrl()` di model `Gallery` untuk mengubah path lokal `storage` atau mempertahankan URL eksternal. Kelas `object-cover` menjaga proporsi gambar tidak gepeng. Tidak ada pemotongan `Str::limit()` pada `judul` maupun `deskripsi`, hanya pembatasan lebar `max-w-[200px]`/`max-w-[300px]` dengan `break-words`.
- Kegunaan: Memberi admin gambaran visual langsung dari foto yang terdaftar tanpa harus membuka halaman edit satu per satu.
- Manfaat & Dampak: Jika deskripsi galeri sangat panjang, tinggi baris akan ikut memanjang. Selain itu, bila link eksternal rusak (404), browser tetap menampilkan ikon gambar pecah karena `$gallery->foto_url` hanya mengecek nilai string, bukan status HTTP gambarnya.

#### Baris 124-139: Kolom aksi edit dan form hapus
```blade
                                        <!-- Aksi -->
                                        <td class="admin-table-td">
                                            <div class="flex items-center gap-4">
                                                <a href="{{ route('admin.gallery.edit', $gallery->id) }}" class="text-xs font-bold text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-300 transition duration-150">
                                                    Edit
                                                </a>
                                                <form action="{{ route('admin.gallery.destroy', $gallery->id) }}" method="POST" class="inline" data-confirm="Apakah Anda yakin ingin menghapus foto galeri ini?" data-title="Hapus Galeri" data-confirm-danger="true">
                                                    @csrf
                                                    @method('DELETE')
                                                    <button type="submit" class="text-xs font-bold text-red-600 hover:text-red-800 dark:text-red-400 dark:hover:text-red-300 transition duration-150">
                                                        Hapus
                                                    </button>
                                                </form>
                                            </div>
                                        </td>
                                    </tr>
```
- Arti: Menampilkan tautan teks "Edit" berwarna biru dan tombol teks "Hapus" berwarna merah yang dibungkus form `DELETE`.
- Fungsi: Form hapus membawa `@csrf`, `@method('DELETE')`, serta atribut `data-confirm` untuk memicu modal konfirmasi global di `app.blade.php`. Saat dikonfirmasi, `GalleryController::destroy()` juga akan menghapus file lokal di disk `public` (kecuali jika fotonya berupa URL `http`).
- Kegunaan: Menyediakan kontrol ubah dan hapus untuk setiap item galeri.
- Manfaat & Dampak: Gaya tombol di sini berupa teks polos tanpa kotak border, berbeda dari `faq/index.blade.php` dan `reviews/index.blade.php` yang memakai tombol kotak neo-brutalist.

#### Baris 140-159: State kosong, paginasi, dan penutup layout
```blade
                                @empty
                                    <tr>
                                        <td colspan="7" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada foto galeri yang terdaftar.</td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>

                    @if($galleries->hasPages())
                        <div class="mt-6">
                            {{ $galleries->links('vendor.pagination.neo-brutalist') }}
                        </div>
                    @endif

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Menampilkan pesan kosong selebar 7 kolom jika `$galleries` kosong, merender paginasi bila lebih dari satu halaman, lalu menutup seluruh kontainer.
- Fungsi: `colspan="7"` menutup seluruh kolom tabel dari `No.` sampai `Aksi`. Paginasi memakai view `vendor.pagination.neo-brutalist`.
- Kegunaan: Menjaga tampilan tetap rapi saat galeri belum diisi maupun saat halaman sudah banyak.
- Manfaat & Dampak: Seperti FAQ, pesan kosong tidak membedakan antara data kosong dan hasil filter `search`/`status` yang tidak cocok.

**Catatan Baris Kritis**
- Baris 96-97: `src="{{ $gallery->foto_url }}"` merender URL eksternal yang disimpan admin (jika bukan upload file). Karena `GalleryController` memvalidasi `foto_url` dengan aturan `'url'` umum tanpa membatasi skema `http`/`https`, URL dengan skema aneh tetap lolos validasi bila disubmit manual.
- Baris 130-132: Form penghapusan permanen data galeri beserta file fisik di disk `public`; wajib mempertahankan `@csrf`, `@method('DELETE')`, dan `data-confirm`.

---

## `resources/views/admin/gallery/create.blade.php` (30 baris)

**Konteks File**
Halaman tambah foto galeri yang dikembalikan oleh `App\Http\Controllers\Admin\GalleryController::create()` (route `admin.gallery.create`). File ini membungkus tag `<form>` lengkap dengan `enctype="multipart/form-data"` lalu menyertakan `resources/views/admin/gallery/partials/form.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Layout, header neo-brutalist, dan judul form
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Tambah Foto Galeri Baru') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-3xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>🖼️</span> Form Galeri Baru
                        </h3>
                        <p class="admin-subtitle">Silakan isi detail foto galeri untuk dipublikasikan di halaman depan.</p>
                    </div>
```
- Arti: Membuka kerangka halaman dengan judul topbar "Tambah Foto Galeri Baru", kartu selebar `max-w-3xl`, dan heading "Form Galeri Baru" bergaris bawah tebal `border-b-4`.
- Fungsi: Konsisten dengan tema neo-brutalist di seluruh portal admin (tidak seperti `faq/create.blade.php` yang masih memakai heading tipis).
- Kegunaan: Menjadi bingkai visual halaman input galeri baru.
- Manfaat & Dampak: Murni tampilan; emoji bingkai foto belum memakai `aria-hidden="true"`.

#### Baris 21-30: Tag `<form>` multipart, `@include` partial, dan penutup
```blade
                    <!-- Form -->
                    <form method="POST" action="{{ route('admin.gallery.store') }}" enctype="multipart/form-data" class="space-y-6">
                        @include('admin.gallery.partials.form')
                    </form>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Membuka form `POST` ke `admin.gallery.store` dengan mode unggah file (`multipart/form-data`), menyisipkan partial `admin.gallery.partials.form`, lalu menutup form dan layout.
- Fungsi: Atribut `enctype="multipart/form-data"` memerintahkan browser mengemas isi biner `<input type="file" name="foto">` ke body request. Direktif `@csrf` dan tombol submit sudah diletakkan di dalam partial.
- Kegunaan: Memungkinkan admin mengunggah file gambar dari perangkat ataupun mengirim URL gambar eksternal.
- Manfaat & Dampak: Jika `enctype="multipart/form-data"` terhapus, browser hanya mengirim nama file sebagai teks biasa sehingga `$request->hasFile('foto')` di `GalleryController::store()` selalu bernilai `false` dan validasi `required_without:foto_url` gagal.

**Catatan Baris Kritis**
- Baris 22: Atribut `enctype="multipart/form-data"` tidak boleh dihapus karena tanpa itu unggahan file foto tidak akan pernah terbaca oleh Laravel.

---

## `resources/views/admin/gallery/edit.blade.php` (31 baris)

**Konteks File**
Halaman edit foto galeri yang dikembalikan oleh `App\Http\Controllers\Admin\GalleryController::edit(Gallery $gallery)` (route `admin.gallery.edit`). Membungkus `<form>` multipart dengan `@method('PUT')` dan mengirim variabel `$gallery` ke `admin.gallery.partials.form`.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Layout, header, dan judul form edit galeri
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Edit Foto Galeri') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-3xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>✏️</span> Form Edit Galeri
                        </h3>
                        <p class="admin-subtitle">Perbarui detail foto galeri di bawah ini.</p>
                    </div>
```
- Arti: Membuka halaman `<x-app-layout>` dengan judul "Edit Foto Galeri" dan header kartu "Form Edit Galeri" bergaris bawah tebal.
- Fungsi: Menyiapkan tata letak kartu selebar `max-w-3xl` yang seragam dengan `create.blade.php`.
- Kegunaan: Menandai mode pengubahan data foto galeri yang sudah tersimpan.
- Manfaat & Dampak: Tidak ada logika bisnis pada blok ini.

#### Baris 21-31: Form update multipart, `@method('PUT')`, dan `@include`
```blade
                    <!-- Form -->
                    <form method="POST" action="{{ route('admin.gallery.update', $gallery->id) }}" enctype="multipart/form-data" class="space-y-6">
                        @method('PUT')
                        @include('admin.gallery.partials.form', ['gallery' => $gallery])
                    </form>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Membuka form `POST` multipart menuju `admin.gallery.update` dengan `$gallery->id`, menyelipkan `@method('PUT')`, dan memuat partial form bersama dengan mengirimkan `$gallery`.
- Fungsi: Laravel mencocokkan request `POST` + `_method=PUT` ke route resource `update`. Atribut `enctype="multipart/form-data"` tetap dipasang agar admin bisa mengganti foto lama dengan file baru. Variabel `$gallery` membuat partial masuk ke mode edit (menampilkan pratinjau foto saat ini, mengisi nilai awal, dan mengganti teks tombol menjadi "Simpan Perubahan").
- Kegunaan: Memungkinkan pembaruan judul, deskripsi, foto (file atau URL), urutan, maupun status aktif foto galeri.
- Manfaat & Dampak: Di PHP, request `PUT` murni tidak mengisi `$_FILES`, jadi kombinasi `method="POST"` + `@method('PUT')` + `enctype="multipart/form-data"` adalah pola yang wajib dipakai agar file unggahan tetap terbaca.

**Catatan Baris Kritis**
- Baris 22-23: Kombinasi `method="POST"`, `enctype="multipart/form-data"`, dan `@method('PUT')` harus utuh agar upload penggantian foto pada mode edit berjalan dan mengarah ke `GalleryController::update()`.

---

## `resources/views/admin/gallery/partials/form.blade.php` (124 baris)

**Konteks File**
Partial form yang di-include oleh `admin/gallery/create.blade.php` dan `admin/gallery/edit.blade.php`. File ini tidak memiliki tag `<form>` pembuka/penutup sendiri, tetapi berisi `@csrf`, seluruh input galeri (termasuk pratinjau foto saat edit dan pilihan ganda antara upload file atau URL eksternal), serta tombol Batal dan Simpan.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Token CSRF dan input `judul`
```blade
@csrf

<!-- Judul -->
<div>
    <label for="judul" class="admin-label">Judul Foto <span class="text-red-500">*</span></label>
    <input type="text" 
           id="judul" 
           name="judul" 
           value="{{ old('judul', $gallery->judul ?? '') }}" 
           placeholder="Contoh: Suasana Kamar VIP" 
           class="admin-input @error('judul') !border-red-500 @enderror"
           data-testid="input-judul"
           required>
    @error('judul')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Menyisipkan token CSRF di baris pertama partial, diikuti input teks wajib untuk `judul` foto dengan pemulihan `old()` dan tampilan error validasi.
- Fungsi: `@csrf` masuk ke dalam `<form>` milik view pemanggil (`create`/`edit`). Prefix `!border-red-500` memakai `!important` Tailwind agar menimpa border default hitam milik kelas `.admin-input`.
- Kegunaan: Menangkap judul foto galeri (maksimal 100 karakter di `GalleryController`, walau atribut HTML `maxlength="100"` belum dipasang di sini).
- Manfaat & Dampak: Karena `@csrf` ditaruh di dalam partial, view pemanggil tidak perlu menulisnya lagi; namun jika partial ini suatu saat disisipkan ke form yang sudah punya `@csrf`, input `_token` bakal ganda.

#### Baris 19-30: Textarea `deskripsi` (opsional)
```blade
<!-- Deskripsi -->
<div>
    <label for="deskripsi" class="admin-label">Deskripsi / Keterangan</label>
    <textarea id="deskripsi" 
              name="deskripsi" 
              placeholder="Masukkan deskripsi singkat tentang foto ini..." 
              class="admin-textarea @error('deskripsi') !border-red-500 @enderror !h-24"
              data-testid="input-deskripsi">{{ old('deskripsi', $gallery->deskripsi ?? '') }}</textarea>
    @error('deskripsi')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Kotak teks multi-baris opsional setinggi `!h-24` untuk keterangan foto.
- Fungsi: Tidak memiliki atribut `required`, cocok dengan aturan `nullable` di `GalleryController`. Nilai awal dicetak rapat di antara tag `<textarea>` tanpa spasi.
- Kegunaan: Memberi keterangan tambahan yang membantu calon penyewa memahami konteks foto.
- Manfaat & Dampak: Jika admin mengosongkannya, kolom `deskripsi` tersimpan sebagai `null` dan halaman index menampilkannya sebagai `-`.

#### Baris 32-43: Pratinjau foto saat ini pada mode edit
```blade
<!-- Preview Foto Saat Ini (Jika Mode Edit) -->
@if(isset($gallery) && $gallery->foto_url)
<div>
    <label class="admin-label">Foto Saat Ini</label>
    <div class="mt-2 mb-4">
        <img src="{{ $gallery->foto_url }}" 
             alt="{{ $gallery->judul }}" 
             class="w-48 h-32 object-cover rounded-none border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]"
             data-testid="img-current-preview">
    </div>
</div>
@endif
```
- Arti: Khusus di mode edit (ketika `$gallery` ada dan `$gallery->foto_url` terisi), tampilkan gambar pratinjau berukuran 192x128 (`w-48 h-32`).
- Fungsi: Mengecek `isset($gallery)` dulu agar tidak memicu error di halaman `create`, lalu mengakses accessor `$gallery->foto_url`.
- Kegunaan: Memastikan admin melihat foto mana yang sedang aktif sebelum memutuskan menggantinya atau membiarkannya tetap sama.
- Manfaat & Dampak: Tidak ada live preview JavaScript saat admin memilih file baru; pratinjau baru berubah setelah form disimpan.

#### Baris 45-62: Input unggah file foto
```blade
<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
    <!-- Foto Upload -->
    <div>
        <label for="foto" class="admin-label">
            {{ isset($gallery) ? 'Ganti Foto (File)' : 'Unggah Foto (File)' }} 
            <span class="text-xs text-slate-400 font-normal">(Opsional jika URL diisi)</span>
        </label>
        <input type="file" 
               id="foto" 
               name="foto" 
               class="admin-input @error('foto') !border-red-500 @enderror" 
               accept="image/*"
               data-testid="input-foto-file">
        <p class="text-xs text-slate-400 dark:text-slate-500 mt-1.5">Format: JPG, PNG, WEBP. Maksimal 2MB.</p>
        @error('foto')
            <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
        @enderror
    </div>
```
- Arti: Kolom kiri dari grid 2 kolom yang berisi input upload file `foto` dengan label berubah antara "Ganti Foto" dan "Unggah Foto".
- Fungsi: `accept="image/*"` menyaring dialog file OS agar hanya menampilkan gambar. Tidak ada `required` karena pada mode create admin bisa memilih mengisi URL, dan pada mode edit admin bisa mempertahankan foto lama.
- Kegunaan: Mengunggah file foto dari komputer/HP ke `storage/app/public/galleries/`.
- Manfaat & Dampak: `accept="image/*"` masih mengizinkan admin memilih GIF, BMP, atau SVG di dialog browser, padahal backend `GalleryController` hanya menerima `jpeg,png,jpg,webp` maksimal 2MB. Jika file tidak sesuai dipilih, validasi baru menolak setelah file selesai diunggah.

#### Baris 64-82: Input alternatif URL foto eksternal
```blade
    <!-- Foto URL -->
    <div>
        <label for="foto_url" class="admin-label">
            Atau {{ isset($gallery) ? 'Ganti dengan' : 'Gunakan' }} URL Foto 
            <span class="text-xs text-slate-400 font-normal">(Opsional)</span>
        </label>
        <input type="url" 
               id="foto_url" 
               name="foto_url" 
               value="{{ old('foto_url', (isset($gallery) && str_starts_with($gallery->foto ?? '', 'http')) ? $gallery->foto : '') }}" 
               placeholder="https://example.com/image.jpg" 
               class="admin-input @error('foto_url') !border-red-500 @enderror"
               data-testid="input-foto-url">
        <p class="text-xs text-slate-400 dark:text-slate-500 mt-1.5">Gunakan link gambar eksternal (misal dari Unsplash).</p>
        @error('foto_url')
            <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
        @enderror
    </div>
</div>
```
- Arti: Kolom kanan yang menerima URL gambar eksternal (`type="url"`).
- Fungsi: Pada mode edit, atribut `value` hanya diisi otomatis jika kolom mentah `$gallery->foto` diawali `'http'` (memakai `str_starts_with()`). Jika foto sebelumnya berasal dari file lokal (misalnya `galleries/abc.jpg`), kotak URL dibiarkan kosong.
- Kegunaan: Mengizinkan admin memakai gambar yang di-host di luar server (seperti Unsplash) tanpa memakan ruang disk.
- Manfaat & Dampak: Jika admin mengisi file sekaligus URL bersamaan, `GalleryController` memprioritaskan file (`if ($request->hasFile('foto')) ... elseif ($request->filled('foto_url'))`). Perhatikan juga jika foto saat ini berupa URL dan admin mengosongkan input `foto_url` tanpa mengunggah file baru, `GalleryController::update()` baris 127 menolak dan mengembalikan pesan error pada `foto_url`.

#### Baris 84-100: Input angka `urutan`
```blade
<!-- Urutan -->
<div>
    <label for="urutan" class="admin-label">Urutan Tampil <span class="text-red-500">*</span></label>
    <input type="number" 
           id="urutan" 
           name="urutan" 
           value="{{ old('urutan', $gallery->urutan ?? 0) }}" 
           min="0" 
           placeholder="Contoh: 1 (Urutan tampil paling kiri/awal)" 
           class="admin-input @error('urutan') !border-red-500 @enderror"
           data-testid="input-urutan"
           required>
    <p class="text-xs text-slate-400 dark:text-slate-500 mt-1.5">Mengatur urutan foto. Angka lebih kecil akan tampil lebih dulu.</p>
    @error('urutan')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Field angka wajib untuk mengatur urutan tampil foto dengan nilai minimal `0` dan default `0`.
- Fungsi: Sama seperti modul FAQ, membatasi input lewat atribut HTML5 `min="0"` dan `required`.
- Kegunaan: Menentukan urutan foto galeri di tabel admin maupun di halaman depan (`orderBy('urutan', 'asc')`).
- Manfaat & Dampak: Di `GalleryController`, aturan `urutan` hanya `['required', 'integer']` tanpa `min:0`, jadi angka negatif tetap bisa lolos bila dikirim langsung tanpa melewati browser.

#### Baris 102-114: Checkbox status aktif (tanpa input hidden `0`)
```blade
<!-- Status Aktif -->
<div class="flex items-center gap-3 py-2">
    <input type="checkbox" 
           id="is_active" 
           name="is_active" 
           value="1" 
           @checked(old('is_active', $gallery->is_active ?? true)) 
           class="admin-checkbox"
           data-testid="checkbox-is-active">
    <label for="is_active" class="text-sm font-bold text-slate-700 dark:text-slate-200 cursor-pointer">
        Aktif / Tampilkan di Landing Page
    </label>
</div>
```
- Arti: Checkbox `is_active` untuk menentukan apakah foto ditampilkan di landing page, dengan nilai bawaan tercentang (`true`) pada data baru.
- Fungsi: Memakai direktif `@checked(...)`. Berbeda dari `faq/_form.blade.php`, tidak ada `<input type="hidden" name="is_active" value="0">` di atasnya.
- Kegunaan: Mengatur visibilitas foto galeri di sisi publik.
- Manfaat & Dampak: Saat validasi lolos, melepas centang tetap tersimpan sebagai `false` karena `GalleryController` memakai `$request->boolean('is_active')`. Namun ada bug UX halus saat validasi gagal: bila admin melepas centang lalu submit dengan `judul` kosong atau URL tidak valid, `old('is_active')` bernilai `null` (bukan `'0'`), sehingga `old('is_active', $gallery->is_active ?? true)` jatuh kembali ke `true` dan diam-diam mencentang ulang kotak tersebut.

#### Baris 116-124: Tombol batal dan submit
```blade
<!-- Action Buttons -->
<div class="flex items-center justify-end gap-3 pt-4 border-t-4 border-black dark:border-white">
    <a href="{{ route('admin.gallery.index') }}" class="admin-btn-secondary" data-testid="btn-cancel">
        Batal
    </a>
    <button type="submit" class="admin-btn-primary" data-testid="btn-submit">
        {{ isset($gallery) ? 'Simpan Perubahan' : 'Simpan Galeri' }}
    </button>
</div>
```
- Arti: Baris tombol rata kanan dengan garis pemisah tebal `border-t-4`, tautan "Batal" ke daftar galeri, dan tombol submit dengan teks sesuai mode.
- Fungsi: Mengecek `isset($gallery)` untuk memilih label "Simpan Perubahan" (edit) atau "Simpan Galeri" (create).
- Kegunaan: Menyelesaikan atau membatalkan proses pengisian form galeri.
- Manfaat & Dampak: Tidak perlu mengirim parameter `$submitLabel` dari view pemanggil karena sudah diturunkan langsung dari keberadaan `$gallery`.

**Catatan Baris Kritis**
- Baris 1: `@csrf` berada di dalam partial, bukan di `create.blade.php`/`edit.blade.php`. Jangan dihapus kecuali dipindahkan ke kedua file induknya.
- Baris 70-73: Input `foto_url` mengandalkan `str_starts_with($gallery->foto ?? '', 'http')` untuk membedakan URL eksternal dari path file lokal; pola yang sama dipakai controller saat menentukan apakah file lama di `Storage` boleh dihapus.
- Baris 104-110: Ketiadaan `<input type="hidden" name="is_active" value="0">` membuat checkbox `is_active` kembali tercentang secara otomatis bila admin melepas centang lalu form gagal validasi.

---

## `resources/views/admin/peraturan/index.blade.php` (139 baris)

**Konteks File**
Halaman daftar peraturan dan tata tertib kost yang dikembalikan oleh `App\Http\Controllers\Admin\PeraturanController::index()` lewat `return view('admin.peraturan.index', compact('peraturan'))` (route `admin.peraturan.index`). Data yang dikelola di sini langsung dipakai di halaman `/peraturan` milik penyewa (`PenyewaDashboardController::peraturan`). Tidak ada toggle `is_active` pada modul ini; setiap aturan yang tersimpan otomatis aktif dan diurutkan naik berdasarkan `urutan`.

### Bedah Per Baris / Blok Kode

#### Baris 1-32: Layout, header, tombol tambah, dan alert sukses
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Kelola Peraturan & Tata Tertib Kost') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Daftar Peraturan & Tata Tertib</h3>
                            <p class="admin-subtitle">Kelola aturan resmi kost putri Asri Boarding House agar tampil dinamis di halaman penyewa.</p>
                        </div>
                        <a href="{{ route('admin.peraturan.create') }}" class="admin-btn-primary">
                            <span class="text-sm">+</span> Tambah Peraturan
                        </a>
                    </div>

                    <!-- Alert Notifications -->
                    @if(session('success'))
                        <div class="p-4 mb-6 bg-emerald-400 dark:bg-emerald-800 border-4 border-black dark:border-white text-black dark:text-white font-extrabold shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                            <div class="flex items-center">
                                <span class="mr-2">✅</span>
                                <span class="font-semibold text-sm">{{ session('success') }}</span>
                            </div>
                        </div>
                    @endif
```
- Arti: Membuka layout utama dengan judul "Kelola Peraturan & Tata Tertib Kost", header kartu dengan tombol "Tambah Peraturan", serta banner hijau flash `success` di atas kotak pencarian.
- Fungsi: Strukturnya mengikuti pola `gallery/index.blade.php` (alert ditaruh sebelum search bar dan tanpa `role="alert"`).
- Kegunaan: Memberi akses cepat ke halaman tambah peraturan dan menampilkan konfirmasi setiap kali peraturan dibuat, diubah, atau dihapus.
- Manfaat & Dampak: Seperti `faq` dan `gallery`, hanya `session('success')` yang ditangani; flash `error` tidak dirender.

#### Baris 34-59: Kotak pencarian peraturan
```blade
                    <!-- Search Bar -->
                    <div class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none mb-6 flex flex-wrap gap-4 items-center justify-between shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                        <form method="GET" action="{{ route('admin.peraturan.index') }}" class="flex flex-wrap gap-3 items-center w-full">
                            <div class="relative flex-grow max-w-md">
                                <input type="text" name="search" id="search-input" 
                                       class="admin-input !py-2 !pl-10 w-full" 
                                       placeholder="Cari judul, deskripsi..."
                                       value="{{ request('search') }}">
                                <div class="absolute inset-y-0 left-3 flex items-center pointer-events-none text-slate-400">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                                    </svg>
                                </div>
                            </div>
                            <div class="flex gap-2">
                                <button type="submit" class="admin-btn-primary !py-2.5 !px-5">
                                    Cari
                                </button>
                                @if(request('search'))
                                    <a href="{{ route('admin.peraturan.index') }}" class="admin-btn-secondary !py-2.5 !px-5">
                                        Reset
                                    </a>
                                @endif
                            </div>
                        </form>
                    </div>
```
- Arti: Form `GET` pencarian satu kolom untuk menyaring `judul` dan `deskripsi` peraturan, dilengkapi tombol "Cari" serta tombol "Reset" kondisional.
- Fungsi: Mengirim parameter `search` ke `PeraturanController::index()` dan memulihkan nilainya di atribut `value`. Input tidak dilengkapi `<label class="sr-only">` maupun `aria-label`.
- Kegunaan: Memudahkan admin mencari aturan tertentu (misalnya aturan tamu atau jam malam) untuk direvisi.
- Manfaat & Dampak: Ketiadaan `<label>` mengurangi keterbacaan bagi pengguna screen reader. Sama seperti dua halaman index sebelumnya, pencarian `"0"` tidak menampilkan tombol Reset karena pengecekan truthiness di baris 52.

#### Baris 61-103: Tabel 6 kolom, loop peraturan, dan render komponen `<x-icon>`
```blade
                    <!-- Peraturan Table Component -->
                    <div class="admin-table-container">
                        <table class="admin-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th scope="col" class="admin-table-th text-center w-12">No.</th>
                                    <th scope="col" class="admin-table-th text-center w-16">Urutan</th>
                                    <th scope="col" class="admin-table-th w-24">Ikon</th>
                                    <th scope="col" class="admin-table-th w-64">Judul Peraturan</th>
                                    <th scope="col" class="admin-table-th">Deskripsi Aturan</th>
                                    <th scope="col" class="admin-table-th w-32">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                @forelse($peraturan as $p)
                                    <tr class="admin-table-tr">
                                        <!-- No. -->
                                        <td class="admin-table-td text-center font-bold text-slate-500 dark:text-slate-400">
                                            {{ $loop->iteration + $peraturan->firstItem() - 1 }}
                                        </td>
                                        <!-- Urutan -->
                                        <td class="admin-table-td text-center font-bold text-slate-500 dark:text-slate-400">
                                            {{ $p->urutan }}
                                        </td>
                                        <!-- Ikon -->
                                        <td class="admin-table-td">
                                            <div class="flex items-center gap-2">
                                                <span class="inline-flex items-center justify-center w-7 h-7 rounded-none {{ $p->badge_color_class }}">
                                                    <x-icon :name="$p->ikon" class="w-4 h-4 shrink-0" />
                                                </span>
                                                <span class="text-xs font-bold capitalize text-slate-700 dark:text-slate-300">
                                                    {{ $p->ikon_label }}
                                                </span>
                                            </div>
                                        </td>
                                        <!-- Judul -->
                                        <td class="admin-table-td !whitespace-normal font-extrabold text-slate-800 dark:text-slate-100">
                                            {{ $p->judul }}
                                        </td>
                                        <!-- Deskripsi -->
                                        <td class="admin-table-td !whitespace-normal text-slate-500 dark:text-slate-400 font-semibold text-xs leading-relaxed max-w-md break-words">
                                            {{ $p->deskripsi }}
                                        </td>
```
- Arti: Membuat tabel 6 kolom berisi nomor urut tabel, nomor `urutan` tampil, kotak ikon beserta labelnya, judul, dan deskripsi aturan.
- Fungsi: Nomor baris dihitung dengan `$loop->iteration + $peraturan->firstItem() - 1`. Di kolom Ikon, dua accessor model `App\Models\Peraturan` dipanggil: `$p->badge_color_class` (`getBadgeColorClassAttribute()`) untuk kelas warna latar/teks badge, dan `$p->ikon_label` (`getIkonLabelAttribute()`) untuk nama ramah ikonnya. Ikon SVG sendiri dirender lewat komponen Blade `<x-icon :name="$p->ikon" class="w-4 h-4 shrink-0" />` dengan tanda titik dua (`:name`) agar `$p->ikon` dievaluasi sebagai ekspresi PHP, bukan string literal `"$p->ikon"`.
- Kegunaan: Memperlihatkan tampilan ikon dan warna kategori aturan persis seperti yang akan dilihat penyewa, tanpa menaruh logika `switch`/`match` warna di dalam file Blade.
- Manfaat & Dampak: Kelas dinamis `{{ $p->badge_color_class }}` aman karena berasal dari accessor model (bukan input bebas user). Namun bila suatu saat developer menambah warna baru di accessor tersebut dan warna itu tidak muncul di file yang dipindai Tailwind, kelasnya bisa ikut ter-purge saat build produksi.

#### Baris 104-119: Kolom aksi edit dan form hapus
```blade
                                        <!-- Aksi -->
                                        <td class="admin-table-td">
                                            <div class="flex items-center gap-4">
                                                <a href="{{ route('admin.peraturan.edit', $p->id) }}" class="text-xs font-bold text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-300 transition duration-150">
                                                    Edit
                                                </a>
                                                <form action="{{ route('admin.peraturan.destroy', $p->id) }}" method="POST" class="inline" data-confirm="Apakah Anda yakin ingin menghapus peraturan ini?" data-title="Hapus Peraturan" data-confirm-danger="true">
                                                    @csrf
                                                    @method('DELETE')
                                                    <button type="submit" class="text-xs font-bold text-red-600 hover:text-red-800 dark:text-red-400 dark:hover:text-red-300 transition duration-150">
                                                        Hapus
                                                    </button>
                                                </form>
                                            </div>
                                        </td>
                                    </tr>
```
- Arti: Tautan teks "Edit" dan form tombol teks "Hapus" untuk tiap baris peraturan.
- Fungsi: Menggunakan `@csrf`, `@method('DELETE')`, dan atribut `data-confirm` agar modal konfirmasi global di `app.blade.php` muncul sebelum request hapus dikirim ke `PeraturanController::destroy()`.
- Kegunaan: Mengedit isi aturan atau menghapus aturan yang sudah tidak berlaku.
- Manfaat & Dampak: Karena modul peraturan tidak memiliki flag `is_active`, satu-satunya cara menyembunyikan aturan dari halaman penyewa adalah menghapusnya secara permanen lewat tombol ini.

#### Baris 120-139: State kosong, paginasi, dan penutup layout
```blade
                                @empty
                                    <tr>
                                        <td colspan="6" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada peraturan kost. Silakan tambahkan peraturan baru.</td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>

                    @if($peraturan->hasPages())
                        <div class="mt-6">
                            {{ $peraturan->links('vendor.pagination.neo-brutalist') }}
                        </div>
                    @endif

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Baris empty state selebar 6 kolom, paginasi kondisional `neo-brutalist`, dan penutup seluruh tag pembungkus.
- Fungsi: `colspan="6"` cocok dengan jumlah kolom `<th>`. Paginator di `PeraturanController::index()` membatasi 10 baris per halaman dan mempertahankan query string.
- Kegunaan: Menjaga tampilan saat daftar kosong maupun saat jumlah aturan lebih dari 10.
- Manfaat & Dampak: Pesan kosong masih statis dan belum memberi info khusus bila kosongnya disebabkan oleh kata kunci pencarian yang tidak cocok.

**Catatan Baris Kritis**
- Baris 88-89: Bergantung pada accessor `badge_color_class` dan komponen `<x-icon>`. Jika nilai kolom `ikon` di database diubah manual di luar daftar 9 ikon pada `PeraturanController::getAvailableIcons()`, pastikan `<x-icon>` punya fallback aman.
- Baris 110-112: Penghapusan permanen peraturan (tanpa soft delete atau toggle non-aktif); pertahankan `@csrf`, `@method('DELETE')`, dan `data-confirm`.

---

## `resources/views/admin/peraturan/create.blade.php` (30 baris)

**Konteks File**
Halaman tambah peraturan kost baru yang dikembalikan oleh `App\Http\Controllers\Admin\PeraturanController::create()` lewat `return view('admin.peraturan.create', compact('icons'))` (route `admin.peraturan.create`). Variabel `$icons` (array 9 ikon dari `getAvailableIcons()`) otomatis ikut terbaca oleh partial `admin.peraturan._form` yang di-include.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Layout, header, dan judul form peraturan baru
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Tambah Peraturan Kost Baru') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-3xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>📜</span> Form Peraturan Baru
                        </h3>
                        <p class="admin-subtitle">Silakan isi detail aturan kost baru untuk ditampilkan di halaman tata tertib penyewa.</p>
                    </div>
```
- Arti: Membungkus halaman di `<x-app-layout>`, memasang judul topbar "Tambah Peraturan Kost Baru", dan menampilkan heading kartu "Form Peraturan Baru" dengan garis bawah tebal.
- Fungsi: Mengikuti pola neo-brutalist yang sama persis dengan `gallery/create.blade.php`.
- Kegunaan: Memberi bingkai visual form pembuatan peraturan.
- Manfaat & Dampak: Murni markup tampilan; tidak ada logika pemrosesan data.

#### Baris 21-30: Tag `<form>` dan penyertaan partial `_form`
```blade
                    <!-- Form -->
                    <form method="POST" action="{{ route('admin.peraturan.store') }}" class="space-y-6">
                        @include('admin.peraturan._form')
                    </form>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Membuka form `POST` ke `admin.peraturan.store`, menyisipkan `admin.peraturan._form`, lalu menutup form dan layout.
- Fungsi: Tidak memakai `enctype="multipart/form-data"` karena peraturan hanya berisi teks, pilihan ikon, dan angka urutan. Dalam Blade, `@include` otomatis mewarisi seluruh variabel scope induk, sehingga `$icons` dari controller langsung tersedia di dalam partial tanpa perlu ditulis ulang `['icons' => $icons]`.
- Kegunaan: Mengirim aturan baru ke `PeraturanController::store()`.
- Manfaat & Dampak: Karena bergantung pada pewarisan scope, jika controller lupa mengirim `$icons`, partial akan gagal dengan `Undefined variable $icons`.

**Catatan Baris Kritis**
- File ini murni pembungkus form tanpa jalur keamanan kritis tersendiri; `@csrf`, input, dan validasi ada di `admin.peraturan._form` dan `PeraturanController::store()`.

---

## `resources/views/admin/peraturan/edit.blade.php` (31 baris)

**Konteks File**
Halaman pengubahan peraturan kost yang dikembalikan oleh `App\Http\Controllers\Admin\PeraturanController::edit(Peraturan $peraturan)` lewat `return view('admin.peraturan.edit', compact('peraturan', 'icons'))` (route `admin.peraturan.edit`). Kedua variabel `$peraturan` dan `$icons` diwariskan otomatis ke `admin.peraturan._form`.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Layout, header, dan judul form edit peraturan
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Edit Peraturan Kost') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-3xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>✏️</span> Edit Peraturan Kost
                        </h3>
                        <p class="admin-subtitle">Silakan sesuaikan isi detail aturan kost agar perubahan langsung diterapkan pada halaman tata tertib penyewa.</p>
                    </div>
```
- Arti: Membuka layout utama dengan judul "Edit Peraturan Kost" dan heading kartu beserta teks pengantar bahwa perubahan langsung tampil di halaman penyewa.
- Fungsi: Murni markup kerangka dengan lebar maksimal `max-w-3xl`.
- Kegunaan: Menginformasikan admin bahwa form sedang berada pada mode edit.
- Manfaat & Dampak: Tidak ada dampak fungsional jika hanya teks pengantarnya diubah.

#### Baris 21-31: Form update dengan `@method('PUT')` dan `@include`
```blade
                    <!-- Form -->
                    <form method="POST" action="{{ route('admin.peraturan.update', $peraturan->id) }}" class="space-y-6">
                        @method('PUT')
                        @include('admin.peraturan._form')
                    </form>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Membuka form `POST` menuju `admin.peraturan.update` dengan `$peraturan->id`, menambahkan `@method('PUT')`, lalu menyisipkan `admin.peraturan._form`.
- Fungsi: Partial mewarisi `$peraturan` dan `$icons` dari scope induk. Keberadaan `$peraturan` membuat partial mengisi nilai lama setiap input dan mengubah teks tombol submit menjadi "Perbarui Peraturan".
- Kegunaan: Memperbarui data satu peraturan kost.
- Manfaat & Dampak: Jika `@method('PUT')` dihapus, request `POST` ke `admin/peraturan/{id}` akan ditolak dengan HTTP 405.

**Catatan Baris Kritis**
- Baris 22-23: Target `route('admin.peraturan.update', $peraturan->id)` bersama `@method('PUT')` menentukan record yang diubah dan memastikan routing mengarah ke `PeraturanController::update()`.

---

## `resources/views/admin/peraturan/_form.blade.php` (63 baris)

**Konteks File**
Partial form bersama yang di-include oleh `admin/peraturan/create.blade.php` dan `admin/peraturan/edit.blade.php`. Polanya sama dengan `gallery/partials/form.blade.php`: tidak membuka tag `<form>`, tetapi memegang `@csrf`, seluruh input (`judul`, `ikon`, `urutan`, `deskripsi`), serta tombol Batal dan Simpan.

### Bedah Per Baris / Blok Kode

#### Baris 1-13: Token CSRF dan input `judul`
```blade
@csrf

<!-- Judul Peraturan -->
<div>
    <label for="judul" class="admin-label">Judul Peraturan <span class="text-red-500">*</span></label>
    <input type="text" id="judul" name="judul" 
           value="{{ old('judul', $peraturan->judul ?? '') }}" 
           placeholder="Contoh: Kebersihan & Kerapian" 
           class="admin-input @error('judul') !border-red-500 @enderror" required>
    @error('judul')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Menyisipkan token CSRF di awal partial, lalu menampilkan field input wajib `judul` dengan pemulihan `old()` dan pesan error validasi.
- Fungsi: Memakai `admin-input` dan `!border-red-500` bila validasi `judul` gagal.
- Kegunaan: Menangkap judul singkat aturan kost (di `PeraturanController` dibatasi `max:100`, walau `maxlength="100"` belum dipasang di tag HTML).
- Manfaat & Dampak: Menghapus `@csrf` di baris 1 akan merusak submit untuk kedua halaman `create` dan `edit` (HTTP 419).

#### Baris 15-29: Dropdown pilihan `ikon`
```blade
<!-- Ikon Peraturan -->
<div>
    <label for="ikon" class="admin-label">Ikon / Visual Indikator <span class="text-red-500">*</span></label>
    <select id="ikon" name="ikon" class="admin-select @error('ikon') !border-red-500 @enderror" required>
        <option value="" disabled {{ old('ikon', $peraturan->ikon ?? '') == '' ? 'selected' : '' }}>Pilih Ikon</option>
        @foreach($icons as $key => $label)
            <option value="{{ $key }}" {{ old('ikon', $peraturan->ikon ?? '') == $key ? 'selected' : '' }}>
                {{ $label }}
            </option>
        @endforeach
    </select>
    @error('ikon')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Select wajib untuk memilih salah satu ikon indikator dari array `$icons` yang dikirim controller, diawali placeholder non-aktif "Pilih Ikon".
- Fungsi: Melakukan `@foreach($icons as $key => $label)` (9 item dari `PeraturanController::getAvailableIcons()`, misalnya `'sparkles' => 'Sparkles (Kebersihan / Kerapian)'`). Opsi placeholder dipilih jika `old('ikon', $peraturan->ikon ?? '') == ''`. Karena `value=""` dan atribut `required` terpasang di `<select>`, browser mencegah submit sebelum admin memilih salah satu ikon valid.
- Kegunaan: Menghubungkan tiap aturan dengan ikon SVG dan warna badge yang sudah terdaftar di sistem.
- Manfaat & Dampak: Di backend, nilai `ikon` dicek ketat dengan `Rule::in(array_keys($this->getAvailableIcons()))`, jadi opsi yang tidak ada di daftar akan ditolak.

#### Baris 31-42: Input angka `urutan` (mulai dari 1)
```blade
<!-- Urutan Tampilan -->
<div>
    <label for="urutan" class="admin-label">Nomor Urutan Tampilan <span class="text-red-500">*</span></label>
    <input type="number" id="urutan" name="urutan" 
           value="{{ old('urutan', $peraturan->urutan ?? 1) }}" 
           min="1" placeholder="Masukkan nomor urut (misal: 1, 2, 3)" 
           class="admin-input @error('urutan') !border-red-500 @enderror" required>
    <p class="text-xs text-slate-400 dark:text-slate-500 mt-1.5">Digunakan untuk menyortir urutan kartu aturan di halaman penyewa.</p>
    @error('urutan')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Field angka wajib untuk menentukan nomor urutan kartu aturan dengan default `1` dan batas bawah `min="1"`.
- Fungsi: Berbeda dari FAQ dan Galeri (yang memakai `min="0"` dan default `0`), di sini minimalnya `1` dan sudah sinkron dengan aturan backend `'min:1'` di `PeraturanController`.
- Kegunaan: Menyortir urutan tampil kartu peraturan di portal penyewa.
- Manfaat & Dampak: Tidak ada validasi unik (`unique`) pada kolom `urutan`, sehingga dua aturan boleh punya nomor urut sama dan urutan tampil keduanya mengikuti urutan default query database.

#### Baris 44-53: Textarea `deskripsi`
```blade
<!-- Deskripsi Peraturan -->
<div>
    <label for="deskripsi" class="admin-label">Deskripsi Peraturan <span class="text-red-500">*</span></label>
    <textarea id="deskripsi" name="deskripsi" 
              placeholder="Masukkan deskripsi detail atau penjabaran tata tertib..." 
              class="admin-textarea @error('deskripsi') !border-red-500 @enderror !h-36" required>{{ old('deskripsi', $peraturan->deskripsi ?? '') }}</textarea>
    @error('deskripsi')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Kotak teks multi-baris wajib setinggi `!h-36` untuk penjabaran detail peraturan.
- Fungsi: Mencetak `old('deskripsi', $peraturan->deskripsi ?? '')` rapat di dalam `<textarea>` tanpa whitespace tambahan.
- Kegunaan: Menyimpan isi lengkap tata tertib yang dibaca penyewa.
- Manfaat & Dampak: Jika dikosongkan, browser menahan submit via `required` dan backend juga menolak lewat `'deskripsi' => ['required', 'string']`.

#### Baris 55-63: Tombol batal dan submit dengan fallback label berlapis
```blade
<!-- Action Buttons -->
<div class="flex items-center justify-end gap-3 pt-4 border-t-4 border-black dark:border-white">
    <a href="{{ route('admin.peraturan.index') }}" class="admin-btn-secondary">
        Batal
    </a>
    <button type="submit" class="admin-btn-primary">
        {{ $submitLabel ?? (isset($peraturan) ? 'Perbarui Peraturan' : 'Simpan Peraturan') }}
    </button>
</div>
```
- Arti: Menampilkan tombol Batal (kembali ke `admin.peraturan.index`) dan tombol submit dengan logika label cadangan dua tingkat.
- Fungsi: Jika pemanggil mengirim `$submitLabel`, teks itu yang dipakai; jika tidak (seperti saat ini di `create` dan `edit`), Blade mengecek `isset($peraturan)` untuk memilih "Perbarui Peraturan" atau "Simpan Peraturan".
- Kegunaan: Menyediakan opsi kustomisasi label tombol tanpa mewajibkan view induk selalu mengirimnya.
- Manfaat & Dampak: Cukup fleksibel jika nanti partial dipakai ulang di halaman lain dengan teks tombol berbeda.

**Catatan Baris Kritis**
- Baris 1: `@csrf` berada di dalam partial; pastikan tidak terhapus selama `create.blade.php` dan `edit.blade.php` tidak memasangnya sendiri.
- Baris 20: Loop `@foreach($icons as ...)` mengasumsikan `$icons` selalu ada di scope; jangan me-render partial ini dari controller yang lupa mengirim `$icons`.

---

## `resources/views/admin/reviews/index.blade.php` (142 baris)

**Konteks File**
Halaman daftar testimoni pelanggan yang dikembalikan oleh `App\Http\Controllers\Admin\CustomerReviewController::index()` lewat `return view('admin.reviews.index', compact('reviews'))` (route `admin.reviews.index`). Data diurutkan dari yang terbaru (`latest()`), dipaginasi 10 baris per halaman, dan banyak memanfaatkan accessor dari model `App\Models\CustomerReview` (`fotoUrl`, `initials`, dan `pekerjaanFormatted`).

### Bedah Per Baris / Blok Kode

#### Baris 1-22: Layout, header, dan tombol tambah review
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Manajemen Review Pelanggan') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Daftar Review Pelanggan</h3>
                            <p class="admin-subtitle">Kelola testimoni penyewa kost untuk meningkatkan kepercayaan calon penyewa baru.</p>
                        </div>
                        <a href="{{ route('admin.reviews.create') }}" class="admin-btn-primary">
                            <span class="text-sm">+</span> Tambah Review Baru
                        </a>
                    </div>
```
- Arti: Membungkus halaman dalam `<x-app-layout>`, menampilkan judul topbar "Manajemen Review Pelanggan", lalu heading daftar dan tombol "Tambah Review Baru".
- Fungsi: `route('admin.reviews.create')` mengarah ke `CustomerReviewController::create()`.
- Kegunaan: Memberi akses bagi admin untuk menambahkan testimoni penyewa yang tampil di halaman depan.
- Manfaat & Dampak: Tidak ada atribut `data-testid` di halaman ini; penulisan tes E2E di masa depan perlu bergantung pada teks/peran atau menambahkan `data-testid` dulu.

#### Baris 24-49: Kotak pencarian ulasan
```blade
                    <!-- Search Bar -->
                    <div class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none mb-6 flex flex-wrap gap-4 items-center justify-between shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                        <form method="GET" action="{{ route('admin.reviews.index') }}" class="flex flex-wrap gap-3 items-center w-full">
                            <div class="relative flex-grow max-w-md">
                                <input type="text" name="search" id="search-input" 
                                       class="admin-input !py-2 !pl-10 w-full" 
                                       placeholder="Cari nama, pekerjaan, ulasan..."
                                       value="{{ request('search') }}">
                                <div class="absolute inset-y-0 left-3 flex items-center pointer-events-none text-slate-400">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                                    </svg>
                                </div>
                            </div>
                            <div class="flex gap-2">
                                <button type="submit" class="admin-btn-primary !py-2.5 !px-5">
                                    Cari
                                </button>
                                @if(request('search'))
                                    <a href="{{ route('admin.reviews.index') }}" class="admin-btn-secondary !py-2.5 !px-5">
                                        Reset
                                    </a>
                                @endif
                            </div>
                        </form>
                    </div>
```
- Arti: Form `GET` pencarian satu kolom untuk mencocokkan `nama`, `pekerjaan`, atau `ulasan` pelanggan, lengkap dengan tombol "Cari" dan "Reset" kondisional.
- Fungsi: Mengirim query `search` ke `CustomerReviewController::index()` dan memulihkan teksnya di input `value`. Seperti `peraturan/index.blade.php`, input ini belum memiliki `<label class="sr-only">` atau `aria-label`.
- Kegunaan: Mempercepat pencarian testimoni tertentu ketika daftar review sudah banyak.
- Manfaat & Dampak: Kondisi `@if(request('search'))` di baris 42 kembali memakai truthiness PHP sehingga kata kunci `"0"` tidak menampilkan tombol Reset.

#### Baris 51-59: Alert notifikasi sukses
```blade
                    <!-- Alert Notifications -->
                    @if(session('success'))
                        <div class="mb-6 p-4 bg-emerald-300 dark:bg-emerald-950 text-black dark:text-white border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                            <div class="flex items-center">
                                <span class="mr-2 font-black">✅</span>
                                <span class="font-black text-sm">{{ session('success') }}</span>
                            </div>
                        </div>
                    @endif
```
- Arti: Banner hijau berbingkai tebal ketika ada pesan flash `success`.
- Fungsi: Posisi dan warnanya (`bg-emerald-300` di bawah search bar) mengikuti `faq/index.blade.php`, tetapi tanpa `role="alert"`.
- Kegunaan: Menampilkan konfirmasi sukses setelah tambah, edit, atau hapus ulasan.
- Manfaat & Dampak: Tidak merender `session('error')`.

#### Baris 61-106: Tabel 6 kolom, avatar/inisial, rating bintang, dan ulasan
```blade
                    <!-- Review Table Component -->
                    <div class="admin-table-container">
                        <table class="admin-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th scope="col" class="admin-table-th">Foto</th>
                                    <th scope="col" class="admin-table-th">Nama Pelanggan</th>
                                    <th scope="col" class="admin-table-th">Pekerjaan / Status</th>
                                    <th scope="col" class="admin-table-th text-center">Rating</th>
                                    <th scope="col" class="admin-table-th">Komentar / Ulasan</th>
                                    <th scope="col" class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                @forelse($reviews as $review)
                                    <tr class="admin-table-tr">
                                        <!-- Foto (Menggunakan Model Accessor) -->
                                        <td class="admin-table-td">
                                            @if($review->foto_url)
                                                <img src="{{ $review->foto_url }}" alt="Foto {{ $review->nama }}" class="w-10 h-10 object-cover rounded-none border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)]">
                                            @else
                                                <div class="w-10 h-10 rounded-none bg-gradient-to-tr from-blue-600 to-indigo-600 flex items-center justify-center text-white border-2 border-black dark:border-white font-black text-sm shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)]">
                                                    {{ $review->initials }}
                                                </div>
                                            @endif
                                        </td>
                                        <!-- Nama -->
                                        <td class="admin-table-td font-bold text-slate-800 dark:text-slate-100">
                                            {{ $review->nama }}
                                        </td>
                                        <!-- Pekerjaan / Status -->
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold text-xs">
                                            {{ $review->pekerjaan_formatted }}
                                        </td>
                                        <!-- Rating -->
                                        <td class="admin-table-td text-center">
                                            <div class="flex items-center justify-center gap-0.5 text-amber-400">
                                                @for($i = 1; $i <= 5; $i++)
                                                    <span class="{{ $i <= $review->bintang ? '' : 'text-slate-200 dark:text-slate-700' }}">★</span>
                                                @endfor
                                            </div>
                                        </td>
                                        <!-- Komentar / Ulasan -->
                                        <td class="admin-table-td !whitespace-normal text-slate-600 dark:text-slate-300 max-w-[300px] break-words text-xs font-medium" title="{{ $review->ulasan }}">
                                            {{ $review->ulasan }}
                                        </td>
```
- Arti: Menampilkan 6 kolom ulasan: foto avatar (atau kotak inisial jika tidak ada foto), nama pelanggan, pekerjaan terformat, 5 ikon bintang dengan warna aktif/redup, dan teks ulasan utuh.
- Fungsi: Tiga accessor `App\Models\CustomerReview` dipanggil langsung: `$review->foto_url` untuk URL gambar, `$review->initials` untuk huruf inisial nama, dan `$review->pekerjaan_formatted` untuk label pekerjaan/fallback ketika kosong. Loop `@for($i = 1; $i <= 5; $i++)` mencetak 5 karakter `★`; bintang yang indeksnya lebih besar dari `$review->bintang` ditimpa warna `text-slate-200 dark:text-slate-700` agar tampak mati. Kolom ulasan tidak dipotong dengan `Str::limit()`, hanya dibatasi lebar `max-w-[300px]` dengan `break-words`.
- Kegunaan: Memberi gambaran cepat reputasi dan isi testimoni tanpa harus membuka form edit.
- Manfaat & Dampak: Karena ulasan dibatasi 1000 karakter di `CustomerReviewController`, testimoni panjang akan ditampilkan penuh dan mempertinggi baris tabel. Selain itu, lima karakter `★` tidak punya label teks tersembunyi (seperti `4 dari 5 bintang`), sehingga pembaca layar membacanya sebagai lima simbol bintang tanpa membedakan warna.

#### Baris 107-122: Kolom aksi edit dan form hapus bergaya neo-brutalist
```blade
                                        <!-- Aksi -->
                                        <td class="admin-table-td">
                                            <div class="flex items-center gap-2">
                                                <a href="{{ route('admin.reviews.edit', $review->id) }}" class="inline-flex items-center px-2 py-1 bg-cyan-300 hover:bg-cyan-400 text-black border-2 border-black dark:border-white font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_rgba(0,0,0,1)] dark:shadow-[1.5px_1.5px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] hover:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] active:translate-y-0 active:shadow-[1px_1px_0px_0px_rgba(0,0,0,1)] transition-all cursor-pointer">
                                                    Edit
                                                </a>
                                                <form action="{{ route('admin.reviews.destroy', $review->id) }}" method="POST" class="inline" data-confirm="Apakah Anda yakin ingin menghapus ulasan ini?" data-title="Hapus Review" data-confirm-danger="true">
                                                    @csrf
                                                    @method('DELETE')
                                                    <button type="submit" class="inline-flex items-center px-2 py-1 bg-red-400 hover:bg-red-500 text-white border-2 border-black dark:border-white font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_rgba(0,0,0,1)] dark:shadow-[1.5px_1.5px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] hover:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] active:translate-y-0 active:shadow-[1px_1px_0px_0px_rgba(0,0,0,1)] transition-all cursor-pointer">
                                                        Hapus
                                                    </button>
                                                </form>
                                            </div>
                                        </td>
                                    </tr>
```
- Arti: Tombol kotak "Edit" warna cyan dan "Hapus" warna merah lengkap dengan efek hover naik `-1px` dan efek tekan `active:translate-y-0`.
- Fungsi: Form hapus membawa `@csrf`, `@method('DELETE')`, dan atribut `data-confirm` yang dicegat `app.blade.php`. Saat dijalankan, `CustomerReviewController::destroy()` juga menghapus file foto di `storage/app/public/reviews/` jika ada.
- Kegunaan: Mengubah atau menghapus testimoni pelanggan.
- Manfaat & Dampak: Tombol di sini lebih serasi dengan `faq/index.blade.php` dibanding tautan teks polos di `gallery` dan `peraturan`, hanya saja kelas utilitasnya panjang dan diulang dua kali tanpa diekstrak ke kelas CSS bersama.

#### Baris 123-142: State kosong, paginasi, dan penutup layout
```blade
                                @empty
                                    <tr>
                                        <td colspan="6" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada review pelanggan.</td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>

                    @if($reviews->hasPages())
                        <div class="mt-6">
                            {{ $reviews->links('vendor.pagination.neo-brutalist') }}
                        </div>
                    @endif

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Pesan kosong selebar 6 kolom saat `$reviews` kosong, paginasi kondisional `neo-brutalist`, dan penutup tag pembungkus.
- Fungsi: `colspan="6"` sesuai jumlah kolom header. Paginasi aktif bila total ulasan melebihi 10.
- Kegunaan: Menjaga tampilan saat belum ada ulasan maupun saat data lebih dari satu halaman.
- Manfaat & Dampak: Pesan kosong belum membedakan hasil pencarian nihil dengan tabel yang memang kosong.

**Catatan Baris Kritis**
- Baris 113-115: Jalur hapus permanen review sekaligus file fotonya di disk `public`; wajib mempertahankan `@csrf`, `@method('DELETE')`, dan `data-confirm`.

---

## `resources/views/admin/reviews/create.blade.php` (43 baris)

**Konteks File**
Halaman tambah ulasan pelanggan yang dikembalikan oleh `App\Http\Controllers\Admin\CustomerReviewController::create()` (route `admin.reviews.create`). Berbeda dari `gallery` dan `peraturan`, file ini menaruh `@csrf` dan tombol aksi langsung di view induk, lalu memanggil `admin.reviews.partials.form` khusus untuk merender field inputnya.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Layout, header, dan judul form ulasan baru
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Tambah Review Pelanggan Baru') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-3xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="mb-6 border-b border-slate-100 dark:border-slate-700/50 pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>✍️</span> Form Ulasan Baru
                        </h3>
                        <p class="admin-subtitle">Silakan isi ulasan dari penyewa kost untuk dipublikasikan di halaman utama.</p>
                    </div>
```
- Arti: Membuka layout dengan judul topbar "Tambah Review Pelanggan Baru" bergaya neo-brutalist, kartu selebar `max-w-3xl`, dan heading "Form Ulasan Baru" dengan garis bawah tipis `border-b`.
- Fungsi: Murni kerangka visual halaman tambah review.
- Kegunaan: Memberi bingkai dan konteks sebelum admin mengisi testimoni baru.
- Manfaat & Dampak: Garis pemisah bawah di baris 14 memakai `border-b border-slate-100` (tipis), berbeda dengan `gallery` dan `peraturan` yang memakai `border-b-4 border-black`.

#### Baris 21-43: Form multipart, `@csrf`, `@include` partial, tombol aksi, dan penutup
```blade
                    <!-- Form -->
                    <form method="POST" action="{{ route('admin.reviews.store') }}" enctype="multipart/form-data" class="space-y-6">
                        @csrf

                        <!-- Include Shared Form Partial -->
                        @include('admin.reviews.partials.form')

                        <!-- Action Buttons -->
                        <div class="flex items-center justify-end gap-3 pt-4 border-t border-slate-100 dark:border-slate-700/50">
                            <a href="{{ route('admin.reviews.index') }}" class="admin-btn-secondary">
                                Batal
                            </a>
                            <button type="submit" class="admin-btn-primary">
                                Simpan Review
                            </button>
                        </div>
                    </form>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Membuka form `POST` multipart ke `admin.reviews.store`, menyisipkan `@csrf`, memuat `admin.reviews.partials.form`, menampilkan tombol Batal dan "Simpan Review", lalu menutup seluruh elemen.
- Fungsi: `enctype="multipart/form-data"` diperlukan untuk mengunggah input opsional `<input type="file" name="foto">`. Karena `$review` tidak dikirim, partial otomatis masuk ke mode create (`$isEdit = false`).
- Kegunaan: Mengirim ulasan pelanggan baru beserta foto profil opsional ke `CustomerReviewController::store()`.
- Manfaat & Dampak: Pola menaruh `@csrf` dan tombol aksi di file induk membuat partial `reviews/partials/form.blade.php` lebih murni (hanya input). Jika `enctype` dihapus, foto pelanggan yang dipilih tidak akan pernah tersimpan.

**Catatan Baris Kritis**
- Baris 22-23: Pasangan `enctype="multipart/form-data"` dan `@csrf` wajib tetap ada di file induk ini karena partial `admin.reviews.partials.form` tidak menyertakan `@csrf`.

---

## `resources/views/admin/reviews/edit.blade.php` (44 baris)

**Konteks File**
Halaman pengubahan ulasan pelanggan yang dikembalikan oleh `App\Http\Controllers\Admin\CustomerReviewController::edit(CustomerReview $review)` (route `admin.reviews.edit`). Polanya mencerminkan `create.blade.php` dengan tambahan `@method('PUT')` dan pengiriman `['review' => $review]` ke partial.

### Bedah Per Baris / Blok Kode

#### Baris 1-19: Layout, header, dan judul form edit ulasan
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Ubah Review Pelanggan') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-3xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="mb-6 border-b border-slate-100 dark:border-slate-700/50 pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>✏️</span> Edit Ulasan Pelanggan
                        </h3>
                        <p class="admin-subtitle">Silakan perbarui data ulasan di bawah ini.</p>
                    </div>
```
- Arti: Membuka layout dengan judul "Ubah Review Pelanggan" dan heading kartu "Edit Ulasan Pelanggan".
- Fungsi: Murni markup pembungkus kartu form selebar `max-w-3xl`.
- Kegunaan: Memberi penanda visual bahwa admin sedang mengubah ulasan yang sudah tersimpan.
- Manfaat & Dampak: Sama seperti `create.blade.php`, garis pemisah memakai `border-b` tipis.

#### Baris 21-44: Form update multipart, `@csrf`, `@method('PUT')`, `@include`, tombol aksi, dan penutup
```blade
                    <!-- Form -->
                    <form method="POST" action="{{ route('admin.reviews.update', $review->id) }}" enctype="multipart/form-data" class="space-y-6">
                        @csrf
                        @method('PUT')

                        <!-- Include Shared Form Partial -->
                        @include('admin.reviews.partials.form', ['review' => $review])

                        <!-- Action Buttons -->
                        <div class="flex items-center justify-end gap-3 pt-4 border-t border-slate-100 dark:border-slate-700/50">
                            <a href="{{ route('admin.reviews.index') }}" class="admin-btn-secondary">
                                Batal
                            </a>
                            <button type="submit" class="admin-btn-primary">
                                Simpan Perubahan
                            </button>
                        </div>
                    </form>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Membuka form `POST` multipart menuju `admin.reviews.update` dengan `$review->id`, menyisipkan `@csrf` dan `@method('PUT')`, memuat partial dengan variabel `$review`, menampilkan tombol Batal dan "Simpan Perubahan", lalu menutup semua tag.
- Fungsi: Keberadaan `$review` membuat `$isEdit` di partial bernilai `true` sehingga pratinjau foto saat ini ikut dirender. Saat foto baru diunggah, `CustomerReviewController::update()` menghapus foto lama di disk `public`; jika dikosongkan, foto lama dipertahankan lewat `unset($validated['foto'])`.
- Kegunaan: Memperbarui data testimoni pelanggan tertentu.
- Manfaat & Dampak: Jika `@method('PUT')` dihapus, submit gagal dengan HTTP 405. Jika `enctype` dihapus, penggantian foto tidak akan masuk ke `$request->hasFile('foto')`.

**Catatan Baris Kritis**
- Baris 22-24: Kombinasi `enctype="multipart/form-data"`, `@csrf`, dan `@method('PUT')` harus dipertahankan utuh di file ini agar update teks maupun unggahan pengganti foto berhasil.

---

## `resources/views/admin/reviews/partials/form.blade.php` (94 baris)

**Konteks File**
Partial murni berisi field input ulasan pelanggan (`nama`, `pekerjaan`, `bintang`, `ulasan`, dan `foto`) yang di-include oleh `admin/reviews/create.blade.php` dan `admin/reviews/edit.blade.php`. File ini tidak berisi `<form>`, `@csrf`, maupun tombol submit.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Inisialisasi flag `$isEdit` dan daftar opsi rating
```blade
@php
    $isEdit = isset($review);
    $ratingOptions = [
        5 => '⭐⭐⭐⭐⭐ (5 Bintang)',
        4 => '⭐⭐⭐⭐ (4 Bintang)',
        3 => '⭐⭐⭐ (3 Bintang)',
        2 => '⭐⭐ (2 Bintang)',
        1 => '⭐ (1 Bintang)',
    ];
@endphp
```
- Arti: Menentukan apakah form sedang berada pada mode edit (`$isEdit`) dan menyiapkan array label pilihan rating dari 5 turun ke 1.
- Fungsi: Mengecek `isset($review)` sekali di atas agar tidak perlu mengulang `isset($review)` di banyak tempat di bawah.
- Kegunaan: Menyediakan sumber opsi dropdown rating yang rapi dan urutan tertinggi (5 bintang) di paling atas.
- Manfaat & Dampak: Memakai array PHP di blok `@php` menjaga template `<option>` tetap ringkas, meski secara rapi daftar opsi seperti ini juga bisa ditaruh di model atau controller.

#### Baris 12-39: Input `nama` (wajib) dan `pekerjaan` (opsional)
```blade
<!-- Nama Pelanggan -->
<div>
    <label for="nama" class="admin-label">Nama Pelanggan <span class="text-red-500">*</span></label>
    <input type="text" 
           id="nama" 
           name="nama" 
           value="{{ old('nama', $review->nama ?? '') }}" 
           placeholder="Masukkan nama lengkap pelanggan" 
           class="admin-input @error('nama') border-red-500 focus:ring-red-100 @enderror"
           required>
    @error('nama')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>

<!-- Pekerjaan / Status -->
<div>
    <label for="pekerjaan" class="admin-label">Pekerjaan / Status</label>
    <input type="text" 
           id="pekerjaan" 
           name="pekerjaan" 
           value="{{ old('pekerjaan', $review->pekerjaan ?? '') }}" 
           placeholder="Contoh: Mahasiswa UNDIP, Karyawan Swasta" 
           class="admin-input @error('pekerjaan') border-red-500 focus:ring-red-100 @enderror">
    @error('pekerjaan')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Dua input teks: `nama` yang wajib diisi dan `pekerjaan` yang bersifat opsional.
- Fungsi: Keduanya memulihkan nilai lewat `old(..., $review->... ?? '')` dan menambahkan kelas `border-red-500 focus:ring-red-100` saat validasi gagal. Perhatikan di sini tidak memakai prefix `!` (`!border-red-500`) seperti di `gallery` dan `peraturan`.
- Kegunaan: Mencatat identitas pemberi testimoni.
- Manfaat & Dampak: Di `CustomerReviewController`, kedua field dibatasi `max:100`, meski atribut HTML `maxlength="100"` belum dipasang. Jika `.admin-input` di CSS punya spesifisitas border lebih kuat, `border-red-500` tanpa `!` berpotensi tidak menimpa warna border hitam saat error.

#### Baris 41-55: Dropdown rating `bintang`
```blade
<!-- Rating Bintang -->
<div>
    <label for="bintang" class="admin-label">Rating / Bintang <span class="text-red-500">*</span></label>
    <select id="bintang" name="bintang" class="admin-select @error('bintang') border-red-500 focus:ring-red-100 @enderror" required>
        <option value="" disabled {{ old('bintang', $review->bintang ?? '') === '' ? 'selected' : '' }}>Pilih Rating Bintang</option>
        @foreach($ratingOptions as $val => $label)
            <option value="{{ $val }}" {{ (string) old('bintang', $review->bintang ?? 5) === (string) $val ? 'selected' : '' }}>
                {{ $label }}
            </option>
        @endforeach
    </select>
    @error('bintang')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Select wajib untuk memilih rating 1 sampai 5 bintang, dengan nilai bawaan `5` pada mode tambah.
- Fungsi: Melakukan loop pada `$ratingOptions` dan membandingkan nilai sebagai `(string)` agar tipe `int` (dari DB) dan `string` (dari `old()`) tetap cocok dengan `===`.
- Kegunaan: Menentukan skor bintang testimoni yang dirender di tabel admin dan halaman utama.
- Manfaat & Dampak: Ada kontradiksi kecil pada mode create (saat `old('bintang')` dan `$review` keduanya kosong): baris 45 menghasilkan `selected` pada `<option value="" disabled>` karena fallback-nya `''`, sementara baris 47 juga menghasilkan `selected` pada `<option value="5">` karena fallback-nya `5`. Hasil HTML-nya memiliki dua atribut `selected` di dalam satu `<select>` tunggal; browser modern memilih opsi `selected` terakhir (`5`), jadi secara visual tetap bekerja, walau markup-nya tidak valid menurut spesifikasi HTML.

#### Baris 57-68: Textarea `ulasan`
```blade
<!-- Isi Ulasan -->
<div>
    <label for="ulasan" class="admin-label">Isi Review / Komentar <span class="text-red-500">*</span></label>
    <textarea id="ulasan" 
              name="ulasan" 
              placeholder="Masukkan ulasan atau testimoni pelanggan..." 
              class="admin-textarea @error('ulasan') border-red-500 focus:ring-red-100 @enderror !h-36"
              required>{{ old('ulasan', $review->ulasan ?? '') }}</textarea>
    @error('ulasan')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Kotak teks multi-baris wajib setinggi `!h-36` untuk mengisi komentar testimoni.
- Fungsi: Mencetak isi `old('ulasan', $review->ulasan ?? '')` rapat di antara tag `<textarea>` dan menampilkan pesan error validasi jika ada.
- Kegunaan: Menampung isi testimoni penyewa (maksimal 1000 karakter di controller).
- Manfaat & Dampak: Belum ada penghitung karakter atau `maxlength="1000"`, jadi jika admin menempel teks lebih dari 1000 karakter, penolakan baru terjadi setelah submit.

#### Baris 70-94: Pratinjau foto (mode edit) dan input unggah `foto`
```blade
<!-- Foto Pelanggan -->
<div>
    @if($isEdit)
        <label class="admin-label">Foto Pelanggan Saat Ini</label>
        <div class="mb-3 flex items-center gap-3">
            @if($review->foto_url)
                <img src="{{ $review->foto_url }}" alt="Foto {{ $review->nama }}" class="w-16 h-16 object-cover rounded-none border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)]">
            @else
                <div class="w-16 h-16 rounded-none bg-gradient-to-tr from-blue-600 to-indigo-600 flex items-center justify-center text-white border-2 border-black dark:border-white font-black text-lg shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)]">
                    {{ $review->initials }}
                </div>
            @endif
            <div class="text-xs text-slate-500">
                {{ $review->foto_url ? 'Gambar ulasan telah diunggah.' : 'Belum ada gambar khusus untuk ulasan ini.' }}
            </div>
        </div>
    @endif

    <label for="foto" class="admin-label">{{ $isEdit ? 'Ganti Foto Pelanggan (Opsional)' : 'Foto Pelanggan (Opsional)' }}</label>
    <input type="file" id="foto" name="foto" class="admin-input @error('foto') border-red-500 focus:ring-red-100 @enderror" accept="image/*">
    <p class="text-xs text-slate-400 dark:text-slate-500 mt-1.5">Mendukung format JPG, JPEG, PNG, atau WEBP (Maksimal 2MB). {{ $isEdit ? 'Biarkan kosong jika tidak ingin mengubah foto.' : '' }}</p>
    @error('foto')
        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
    @enderror
</div>
```
- Arti: Di mode edit, menampilkan avatar saat ini (gambar 64x64 atau kotak inisial) beserta statusnya; lalu menampilkan input unggah file `foto` opsional dengan label dan teks bantuan yang menyesuaikan mode.
- Fungsi: Berbeda dari galeri, modul review hanya mendukung unggah file (tidak ada opsi URL eksternal). Aturan `CustomerReviewController` menerima `jpeg,png,jpg,webp` maksimal 2MB.
- Kegunaan: Memberi foto profil opsional untuk kartu testimoni agar tampil lebih meyakinkan.
- Manfaat & Dampak: Tidak ada opsi tombol untuk menghapus foto yang sudah terlanjur diunggah tanpa menggantinya dengan file lain. Selain itu, teks bantuan di baris 90 sudah akurat menyebut WEBP (sesuai rule `mimes:jpeg,png,jpg,webp`), sementara pesan error kustom di `CustomerReviewController` hanya menyebut `JPG/PNG`.

**Catatan Baris Kritis**
- Baris 45-47: Pada mode create, dua `<option>` sekaligus menerima atribut `selected` (placeholder kosong dan nilai `5`) karena perbedaan fallback `''` vs `5`. Sebaiknya fallback baris 45 disamakan atau atribut `selected` placeholder dihapus.
- Baris 89: Input `foto` memakai `accept="image/*"` (lebih longgar dari rule `mimes:jpeg,png,jpg,webp` di backend). Pastikan validasi server di `CustomerReviewController` tidak pernah dilonggarkan.

---

## `resources/views/admin/settings/index.blade.php` (399 baris)

**Konteks File**
Halaman tunggal pengaturan konten landing page dan konfigurasi umum kost yang dikembalikan oleh `App\Http\Controllers\Admin\SettingController::edit()` lewat `return view('admin.settings.index', compact('settings'))` pada route `admin.settings.edit` (`GET /pengaturan-konten`). Nama filenya `index.blade.php` meskipun nama route dan method controller-nya `edit`. Array `$settings` diisi dari seluruh kunci pada `App\Models\Setting::$defaults`. Di dalamnya ada tujuh kartu bagian (Branding, Hero Banner, Kontak, Google Maps, Rekening Transfer Manual, Paket Promo, dan Tentang Kami) dalam satu `<form>` besar yang disubmit via `POST` ke `admin.settings.update`, ditambah satu blok `<script>` inline di bawah untuk menyinkronkan batas durasi promo dengan `config/reservasi.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Layout, slot header, dan kontainer utama
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Pengaturan Konten Landing Page') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
```
- Arti: Membungkus halaman dalam `<x-app-layout>`, memberi judul topbar "Pengaturan Konten Landing Page", dan menyiapkan wadah selebar `max-w-7xl` dengan jarak antar kartu `space-y-6`.
- Fungsi: Lebar `max-w-7xl` dipilih (bukan `max-w-3xl` seperti form CRUD) karena beberapa bagian di dalam form memakai grid 2, 3, sampai 4 kolom.
- Kegunaan: Memberi ruang lega agar ketujuh kartu pengaturan bisa disusun rapi dalam satu halaman panjang.
- Manfaat & Dampak: Semua bagian terpisah menjadi `.admin-card` masing-masing di dalam satu kontainer, sehingga admin tidak perlu berpindah-pindah tab untuk menyimpan perubahan sekaligus.

#### Baris 11-28: Notifikasi flash `success` dan `error`
```blade
            <!-- Alert Notifications -->
            @if(session('success'))
                <div class="p-4 bg-emerald-400 dark:bg-emerald-800 border-4 border-black dark:border-white text-black dark:text-white font-extrabold shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                    <div class="flex items-center">
                        <span class="mr-2">✅</span>
                        <span class="font-semibold text-sm">{{ session('success') }}</span>
                    </div>
                </div>
            @endif

            @if(session('error'))
                <div class="p-4 bg-red-400 dark:bg-red-800 border-4 border-black dark:border-white text-black dark:text-white font-extrabold shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                    <div class="flex items-center">
                        <span class="mr-2">❌</span>
                        <span class="font-semibold text-sm">{{ session('error') }}</span>
                    </div>
                </div>
            @endif
```
- Arti: Menampilkan banner hijau untuk flash `success` dan banner merah untuk flash `error` bila tersedia di session.
- Fungsi: Ini satu-satunya halaman di antara 5 modul CMS yang mengecek `session('error')` selain `session('success')`. Kedua alert belum memakai `role="alert"`.
- Kegunaan: Memberi umpan balik setelah admin menekan "Simpan Semua Perubahan".
- Manfaat & Dampak: Di `SettingController::update()` saat ini hanya flash `success` yang dikirim (error validasi masuk ke `$errors`), tetapi blok `session('error')` tetap berguna bila middleware atau penanganan error di masa depan mengirim flash `error`.

#### Baris 30-58: Pembukaan form pengaturan dan Section 1 (Identitas dan branding kost)
```blade
            <form method="POST" action="{{ route('admin.settings.update') }}" class="space-y-6" enctype="multipart/form-data">
                @csrf

                <!-- Section 1: Branding -->
                <div class="admin-card">
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>🏡</span> Identitas & Branding Kost
                        </h3>
                        <p class="admin-subtitle">Atur nama brand dan ikon logo kost Anda yang tampil di navbar & footer.</p>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        <div class="md:col-span-2">
                            <label for="logo_text" class="admin-label">Nama Brand / Logo Kost <span class="text-red-500">*</span></label>
                            <input type="text" id="logo_text" name="logo_text" value="{{ old('logo_text', $settings['logo_text'] ?? '') }}" required class="admin-input @error('logo_text') !border-red-500 @enderror">
                            @error('logo_text')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>
                        <div>
                            <label for="logo_icon" class="admin-label">Ikon / Emoji Logo <span class="text-red-500">*</span></label>
                            <input type="text" id="logo_icon" name="logo_icon" value="{{ old('logo_icon', $settings['logo_icon'] ?? '') }}" required class="admin-input @error('logo_icon') !border-red-500 @enderror" placeholder="Contoh: 🏡 atau 🏢">
                            @error('logo_icon')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>
                    </div>
                </div>
```
- Arti: Membuka satu form `POST` multipart menuju `admin.settings.update` (tanpa `@method('PUT')`), lalu merender kartu pertama berisi dua input wajib: `logo_text` (lebar 2/3) dan `logo_icon` (lebar 1/3).
- Fungsi: Tidak memakai `@method('PUT')` karena di `routes/web.php` baris 134 rutenya memang didefinisikan sebagai `Route::post('/pengaturan-konten', ...)`. `enctype="multipart/form-data"` dipasang demi input file `hero_image` di Section 2.
- Kegunaan: Mengatur nama brand dan ikon/emoji logo yang tampil di navbar dan footer halaman publik.
- Manfaat & Dampak: Karena semua 7 section berada di satu form, bila satu field di bagian bawah gagal validasi (misalnya salah satu poin misi kosong), seluruh perubahan di section lain tidak ikut tersimpan sampai error tersebut diperbaiki (untungnya semua nilai dipertahankan oleh `old()`).

#### Baris 60-93: Section 2 bagian pertama (Hero tagline, judul, dan deskripsi)
```blade
                <!-- Section 2: Hero Banner -->
                <div class="admin-card">
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>✨</span> Hero Banner Section
                        </h3>
                        <p class="admin-subtitle">Atur kalimat promosi utama, judul, dan deskripsi singkat pada bagian atas landing page.</p>
                    </div>

                    <div class="space-y-6">
                        <div>
                            <label for="hero_tagline" class="admin-label">Tagline Banner Promosi <span class="text-red-500">*</span></label>
                            <input type="text" id="hero_tagline" name="hero_tagline" value="{{ old('hero_tagline', $settings['hero_tagline'] ?? '') }}" required class="admin-input @error('hero_tagline') !border-red-500 @enderror">
                            @error('hero_tagline')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>

                        <div>
                            <label for="hero_title" class="admin-label">Judul Utama (Header Title) <span class="text-red-500">*</span></label>
                            <input type="text" id="hero_title" name="hero_title" value="{{ old('hero_title', $settings['hero_title'] ?? '') }}" required class="admin-input @error('hero_title') !border-red-500 @enderror">
                            @error('hero_title')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>

                        <div>
                            <label for="hero_description" class="admin-label">Deskripsi Singkat Hunian <span class="text-red-500">*</span></label>
                            <textarea id="hero_description" name="hero_description" required class="admin-textarea @error('hero_description') !border-red-500 @enderror !h-28">{{ old('hero_description', $settings['hero_description'] ?? '') }}</textarea>
                            @error('hero_description')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>
```
- Arti: Tiga field teks wajib untuk bagian hero landing page: `hero_tagline`, `hero_title`, dan textarea `hero_description`.
- Fungsi: Setiap field membaca `$settings[key] ?? ''` melalui `old()`, menandai border merah via `!border-red-500` saat error, dan mencetak pesan validasi.
- Kegunaan: Mengubah copywriting promosi paling atas di halaman utama tanpa menyentuh file Blade landing page.
- Manfaat & Dampak: Di `SettingController::update()`, batas panjangnya masing-masing `max:200`, `max:250`, dan `max:1000`, namun belum dipasangi atribut `maxlength` pada HTML.

#### Baris 94-115: Section 2 bagian kedua (Pratinjau dan unggah `hero_image`)
```blade
                        <div>
                            <label for="hero_image" class="admin-label">Foto Background Hero (Faint/Samar)</label>
                            @if(!empty($settings['hero_image']))
                                <div class="mb-4">
                                    <p class="text-xs text-gray-500 dark:text-gray-400 mb-2">Preview Saat Ini:</p>
                                    <div class="h-28 w-56 border-2 border-black dark:border-white overflow-hidden bg-yellow-50">
                                        @php
                                            $heroImg = $settings['hero_image'];
                                            $heroUrl = str_starts_with($heroImg, 'http') ? $heroImg : asset('storage/' . ltrim($heroImg, '/'));
                                        @endphp
                                        <img src="{{ $heroUrl }}" alt="Hero Background Preview" class="w-full h-full object-cover">
                                    </div>
                                </div>
                            @endif
                            <input type="file" id="hero_image" name="hero_image" accept="image/jpeg,image/png,image/jpg" class="admin-input !p-2 @error('hero_image') !border-red-500 @enderror">
                            <p class="text-xs text-slate-400 dark:text-slate-500 mt-2">Format: JPG, JPEG, PNG (Maksimal 2MB). Gambar ini akan dirender secara samar di latar belakang bagian hero.</p>
                            @error('hero_image')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>
                    </div>
                </div>
```
- Arti: Menampilkan pratinjau gambar latar hero jika sudah ada, diikuti input unggah file `hero_image` opsional khusus format JPG/JPEG/PNG.
- Fungsi: Blok `@php` (baris 100-103) mengecek apakah `$settings['hero_image']` diawali `'http'` (URL eksternal) atau path lokal; jika lokal, dibungkus `asset('storage/' . ltrim($heroImg, '/'))` agar tidak ada garis miring ganda. Atribut `accept="image/jpeg,image/png,image/jpg"` lebih ketat daripada `image/*` di galeri dan review, dan cocok persis dengan aturan `mimes:jpg,jpeg,png` di `SettingController::update()`.
- Kegunaan: Mengganti foto latar belakang samar di bagian hero landing page.
- Manfaat & Dampak: Tidak ada tombol untuk menghapus `hero_image` kembali ke kosong, dan format WEBP memang sengaja tidak didukung di sini. Logika pembentukan `$heroUrl` ditulis langsung di Blade; jika dipakai di banyak view, lebih rapi ditaruh sebagai helper/method di model `Setting`.

#### Baris 117-153: Section 3 (Informasi kontak kost)
```blade
                <!-- Section 3: Kontak Info -->
                <div class="admin-card">
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>📞</span> Informasi Kontak Kost
                        </h3>
                        <p class="admin-subtitle">Kontak resmi yang akan dihubungi penyewa atau calon penyewa (tampil di footer & tombol WA).</p>
                    </div>

                    <div class="space-y-6">
                        <div>
                            <label for="contact_address" class="admin-label">Alamat Lengkap Kost <span class="text-red-500">*</span></label>
                            <textarea id="contact_address" name="contact_address" required class="admin-textarea @error('contact_address') !border-red-500 @enderror !h-24">{{ old('contact_address', $settings['contact_address'] ?? '') }}</textarea>
                            @error('contact_address')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <div>
                                <label for="contact_whatsapp" class="admin-label">Nomor WhatsApp Admin (Indonesia) <span class="text-red-500">*</span></label>
                                <input type="text" id="contact_whatsapp" name="contact_whatsapp" value="{{ old('contact_whatsapp', $settings['contact_whatsapp'] ?? '') }}" required placeholder="Contoh: 0812XXXXXXXX atau 62812XXXXXXXX" class="admin-input @error('contact_whatsapp') !border-red-500 @enderror">
                                @error('contact_whatsapp')
                                    <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                @enderror
                            </div>

                            <div>
                                <label for="contact_email" class="admin-label">Email Hubungi Kami <span class="text-red-500">*</span></label>
                                <input type="email" id="contact_email" name="contact_email" value="{{ old('contact_email', $settings['contact_email'] ?? '') }}" required class="admin-input @error('contact_email') !border-red-500 @enderror">
                                @error('contact_email')
                                    <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                @enderror
                            </div>
                        </div>
                    </div>
                </div>
```
- Arti: Kartu informasi kontak berisi textarea `contact_address`, input teks `contact_whatsapp`, dan input `contact_email` (`type="email"`).
- Fungsi: Sebelum divalidasi di `SettingController::update()`, `contact_whatsapp` diformat dulu lewat `Setting::formatWhatsapp()` lalu dicek dengan regex `/^(\+)?(0|62)8[0-9]{8,13}$/`. Sementara `contact_email` tidak dibatasi harus `@gmail.com` (beda dengan email login admin di `profile/edit.blade.php`).
- Kegunaan: Menyuplai alamat, nomor tombol WhatsApp, dan email resmi di footer serta tombol kontak halaman publik.
- Manfaat & Dampak: Salah ketik satu digit pada `contact_whatsapp` langsung membuat tombol chat WhatsApp di seluruh situs mengarah ke nomor orang lain atau nomor tidak aktif.

#### Baris 155-174: Section 4 (Integrasi Google Maps)
```blade
                <!-- Section 4: Google Maps Integration -->
                <div class="admin-card">
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>📍</span> Integrasi Google Maps
                        </h3>
                        <p class="admin-subtitle">Masukkan kode HTML iframe Embed Google Maps untuk menampilkan lokasi kost Anda di Landing Page.</p>
                    </div>

                    <div class="space-y-6">
                        <div>
                            <label for="google_maps_embed" class="admin-label">Kode Iframe Google Maps (Embed HTML) <span class="text-red-500">*</span></label>
                            <textarea id="google_maps_embed" name="google_maps_embed" required class="admin-textarea @error('google_maps_embed') !border-red-500 @enderror !h-28 font-mono text-xs">{{ old('google_maps_embed', $settings['google_maps_embed'] ?? '') }}</textarea>
                            <p class="text-xs text-slate-400 dark:text-slate-500 mt-2">Dapatkan kode ini dari Google Maps -> Bagikan (Share) -> Sematkan peta (Embed a map) -> Salin HTML.</p>
                            @error('google_maps_embed')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>
                    </div>
                </div>
```
- Arti: Textarea wajib berfont monospace (`font-mono text-xs`) untuk menempelkan kode HTML `<iframe>` embed dari Google Maps.
- Fungsi: Nilai di dalam `<textarea>` dicetak dengan `{{ }}` (aman dari eksekusi HTML di halaman admin). Saat disubmit, `SettingController::update()` memvalidasinya lewat `App\Rules\ValidGoogleMapsEmbed` (maksimal 2000 karakter) lalu membersihkannya dengan `Setting::sanitizeGoogleMapsEmbed()` sebelum disimpan.
- Kegunaan: Memungkinkan admin memperbarui pin lokasi kost di landing page tanpa mengedit kode sumber.
- Manfaat & Dampak: Karena field ini menerima potongan HTML mentah yang nantinya dirender di landing page, keamanan XSS-nya sangat bergantung pada `ValidGoogleMapsEmbed` dan `Setting::sanitizeGoogleMapsEmbed()`. Di form ini sendiri nilainya tetap aman karena tidak memakai `{!! !!}`.

#### Baris 176-212: Section 5 (Rekening pembayaran transfer manual)
```blade
                <!-- Section 5: Rekening Pembayaran Transfer Manual -->
                <div class="admin-card">
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>💳</span> Rekening Pembayaran Transfer Manual
                        </h3>
                        <p class="admin-subtitle">Atur detail rekening bank untuk menerima pembayaran transfer manual dari penyewa.</p>
                    </div>

                    <div class="space-y-6">
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                            <div>
                                <label for="bank_name" class="admin-label">Nama Bank <span class="text-red-500">*</span></label>
                                <input type="text" id="bank_name" name="bank_name" value="{{ old('bank_name', $settings['bank_name'] ?? '') }}" required placeholder="Contoh: Bank Mandiri, BCA, dll" class="admin-input @error('bank_name') !border-red-500 @enderror">
                                @error('bank_name')
                                    <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                @enderror
                            </div>

                            <div>
                                <label for="bank_account_number" class="admin-label">Nomor Rekening <span class="text-red-500">*</span></label>
                                <input type="text" id="bank_account_number" name="bank_account_number" value="{{ old('bank_account_number', $settings['bank_account_number'] ?? '') }}" required placeholder="Contoh: 123-456-7890" class="admin-input @error('bank_account_number') !border-red-500 @enderror">
                                @error('bank_account_number')
                                    <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                @enderror
                            </div>

                            <div>
                                <label for="bank_account_owner" class="admin-label">Nama Pemilik Rekening (Kost) <span class="text-red-500">*</span></label>
                                <input type="text" id="bank_account_owner" name="bank_account_owner" value="{{ old('bank_account_owner', $settings['bank_account_owner'] ?? '') }}" required placeholder="Contoh: Asri Boarding House" class="admin-input @error('bank_account_owner') !border-red-500 @enderror">
                                @error('bank_account_owner')
                                    <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                @enderror
                            </div>
                        </div>
                    </div>
                </div>
```
- Arti: Grid 3 kolom berisi tiga input teks wajib untuk rekening tujuan transfer manual: `bank_name`, `bank_account_number`, dan `bank_account_owner`.
- Fungsi: `bank_account_number` memakai `type="text"` (bukan `number`) agar tanda hubung atau nol di depan nomor rekening (misalnya `0123-456-7890`) tidak hilang atau dibulatkan browser. Di backend validasinya `string` (`max:100`, `max:50`, `max:150`).
- Kegunaan: Menjadi sumber informasi rekening tujuan pembayaran transfer manual yang ditampilkan kepada penyewa saat melunasi reservasi/tagihan.
- Manfaat & Dampak: Ini bagian paling berdampak finansial di halaman ini. Tidak ada konfirmasi kata sandi atau dialog `data-confirm` saat mengubah nomor rekening, jadi kalau akun admin bocor atau terjadi salah ketik, uang transfer penyewa bisa terkirim ke rekening keliru.

#### Baris 214-238: Section 6 bagian pertama (Header dan judul/subjudul promo)
```blade
                <!-- Section 6: Paket Promo & Diskon Kamar -->
                <div class="admin-card">
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>🎁</span> Paket Promo & Diskon Kamar (Marketing)
                        </h3>
                        <p class="admin-subtitle">Konfigurasikan 3 paket penawaran khusus yang akan tampil sebagai kotak promo di halaman tipe kamar.</p>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8 border-b-2 border-dashed border-gray-300 dark:border-slate-700 pb-6">
                        <div>
                            <label for="promo_section_title" class="admin-label">Judul Bagian Promo <span class="text-red-500">*</span></label>
                            <input type="text" id="promo_section_title" name="promo_section_title" value="{{ old('promo_section_title', $settings['promo_section_title'] ?? '') }}" required class="admin-input @error('promo_section_title') !border-red-500 @enderror" placeholder="Contoh: Paket Promo Spesial">
                            @error('promo_section_title')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>
                        <div>
                            <label for="promo_section_subtitle" class="admin-label">Subjudul Bagian Promo <span class="text-red-500">*</span></label>
                            <input type="text" id="promo_section_subtitle" name="promo_section_subtitle" value="{{ old('promo_section_subtitle', $settings['promo_section_subtitle'] ?? '') }}" required class="admin-input @error('promo_section_subtitle') !border-red-500 @enderror" placeholder="Contoh: Pilih paket sewa terbaik untuk hemat lebih banyak!">
                            @error('promo_section_subtitle')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>
                    </div>
```
- Arti: Membuka kartu konfigurasi paket promo dan menampilkan dua input wajib: `promo_section_title` dan `promo_section_subtitle`.
- Fungsi: Memisahkan judul/subjudul blok promo dari 3 kartu konfigurasi paket di bawahnya dengan garis putus-putus `border-dashed`.
- Kegunaan: Mengatur teks pembuka kotak promo di halaman tipe kamar publik.
- Manfaat & Dampak: Di backend, kedua field ini memakai `['sometimes', 'required', ...]`, sedangkan di HTML selalu terkirim dengan atribut `required`.

#### Baris 240-269: Section 6 bagian kedua (Loop 3 paket promo: nama paket dan tipe sewa)
```blade
                    <div class="space-y-10">
                        @for ($i = 1; $i <= 3; $i++)
                            <div class="border-4 border-black dark:border-white p-6 bg-yellow-50 dark:bg-slate-800 shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                                <h4 class="text-md font-extrabold text-black dark:text-white uppercase tracking-wider mb-4 flex items-center gap-2">
                                    <span class="bg-black text-white dark:bg-white dark:text-black w-6 h-6 flex items-center justify-center rounded-full text-xs font-black">{{ $i }}</span>
                                    Konfigurasi Paket {{ $i }}
                                </h4>

                                <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
                                    <div class="md:col-span-2">
                                        <label for="promo_pkg{{ $i }}_name" class="admin-label">Nama Paket <span class="text-red-500">*</span></label>
                                        <input type="text" id="promo_pkg{{ $i }}_name" name="promo_pkg{{ $i }}_name" value="{{ old('promo_pkg' . $i . '_name', $settings['promo_pkg' . $i . '_name'] ?? '') }}" required class="admin-input @error('promo_pkg' . $i . '_name') !border-red-500 @enderror" placeholder="Contoh: Paket Hemat 3 Bulan">
                                        @error('promo_pkg' . $i . '_name')
                                            <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                        @enderror
                                    </div>

                                    <div>
                                        <label for="promo_pkg{{ $i }}_type" class="admin-label">Tipe Sewa <span class="text-red-500">*</span></label>
                                        <select id="promo_pkg{{ $i }}_type" name="promo_pkg{{ $i }}_type" required class="admin-select @error('promo_pkg' . $i . '_type') !border-red-500 @enderror">
                                            @php $currentType = old('promo_pkg' . $i . '_type', $settings['promo_pkg' . $i . '_type'] ?? 'bulanan'); @endphp
                                            <option value="harian" {{ $currentType === 'harian' ? 'selected' : '' }}>Harian</option>
                                            <option value="mingguan" {{ $currentType === 'mingguan' ? 'selected' : '' }}>Mingguan</option>
                                            <option value="bulanan" {{ $currentType === 'bulanan' ? 'selected' : '' }}>Bulanan</option>
                                        </select>
                                        @error('promo_pkg' . $i . '_type')
                                            <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                        @enderror
                                    </div>
```
- Arti: Melakukan loop `@for ($i = 1; $i <= 3; $i++)` untuk merender 3 kotak kuning (`bg-yellow-50`) konfigurasi paket promo, dimulai dari input `promo_pkg{i}_name` dan dropdown `promo_pkg{i}_type` (`harian`, `mingguan`, `bulanan`).
- Fungsi: Jumlah paket di-hardcode tepat 3 (`1..3`). Variabel `$currentType` memakai default `'bulanan'` bila belum tersimpan. Atribut `id="promo_pkg{{ $i }}_type"` menjadi target listener `change` pada `<script>` di baris 372.
- Kegunaan: Memungkinkan admin mengatur 3 slot promo kamar dengan cepat tanpa menulis ulang markup tiga kali.
- Manfaat & Dampak: Jika `id` pada `<select>` diubah tanpa menyesuaikan `<script>` di baris 372, batas durasi maksimal tidak akan otomatis berubah saat tipe sewa diganti.

#### Baris 270-301: Section 6 bagian ketiga (Durasi, diskon, deskripsi paket, dan penutup loop)
```blade
                                    <div class="grid grid-cols-2 gap-4">
                                        <div>
                                            <label for="promo_pkg{{ $i }}_duration" class="admin-label">
                                                Durasi <span class="text-red-500">*</span>
                                                <span id="promo_pkg{{ $i }}_limit_label" class="text-xs text-slate-500 dark:text-slate-400 font-normal italic ml-1"></span>
                                            </label>
                                            <input type="number" id="promo_pkg{{ $i }}_duration" name="promo_pkg{{ $i }}_duration" value="{{ old('promo_pkg' . $i . '_duration', $settings['promo_pkg' . $i . '_duration'] ?? 1) }}" required min="1" max="30" class="admin-input @error('promo_pkg' . $i . '_duration') !border-red-500 @enderror">
                                            @error('promo_pkg' . $i . '_duration')
                                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                            @enderror
                                        </div>
                                        <div>
                                            <label for="promo_pkg{{ $i }}_discount" class="admin-label">Diskon (%) <span class="text-red-500">*</span></label>
                                            <input type="number" step="0.01" id="promo_pkg{{ $i }}_discount" name="promo_pkg{{ $i }}_discount" value="{{ old('promo_pkg' . $i . '_discount', $settings['promo_pkg' . $i . '_discount'] ?? 0) }}" required min="0" max="100" class="admin-input @error('promo_pkg' . $i . '_discount') !border-red-500 @enderror">
                                            @error('promo_pkg' . $i . '_discount')
                                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                            @enderror
                                        </div>
                                    </div>
                                </div>

                                <div class="mt-4">
                                    <label for="promo_pkg{{ $i }}_desc" class="admin-label">Deskripsi Singkat Paket <span class="text-red-500">*</span></label>
                                    <textarea id="promo_pkg{{ $i }}_desc" name="promo_pkg{{ $i }}_desc" required class="admin-textarea @error('promo_pkg' . $i . '_desc') !border-red-500 @enderror !h-16" placeholder="Contoh: Sewa 12 bulan sekaligus, diskon 1 bulan sewa penuh.">{{ old('promo_pkg' . $i . '_desc', $settings['promo_pkg' . $i . '_desc'] ?? '') }}</textarea>
                                    @error('promo_pkg' . $i . '_desc')
                                        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                    @enderror
                                </div>
                            </div>
                        @endfor
                    </div>
                </div>
```
- Arti: Melengkapi tiap kartu paket promo dengan input angka `duration` (awal `min="1" max="30"`), input angka desimal `discount` (`step="0.01"`, `0` sampai `100` persen), dan textarea `desc`, lalu menutup loop 3 paket.
- Fungsi: Elemen `<span id="promo_pkg{{ $i }}_limit_label">` awalnya kosong dan diisi oleh JavaScript di baris 389 (misalnya `(Maks: 12 bulan)`). `step="0.01"` memungkinkan diskon pecahan seperti `8.33%` (setara gratis 1 bulan dari 12 bulan).
- Kegunaan: Menentukan lama sewa paket dan persentase potongan harga yang ditampilkan serta dipakai saat perhitungan promo.
- Manfaat & Dampak: Di HTML, `max="30"` masih bersifat nilai awal sebelum JS menimpanya. Di sisi backend, `SettingController::update()` baris 106-117 memvalidasi ulang rentang terhadap `config("reservasi.min_durasi.{$type}")` dan `config("reservasi.max_durasi.{$type}")`, jadi meski JS dimatikan, durasi tidak valid tetap ditolak. Perhatikan bahwa `discount` boleh diisi sampai `100` (gratis 100%), sehingga admin perlu teliti agar tidak salah ketik `50` menjadi `100`.

#### Baris 303-335: Section 7 bagian pertama (Tentang Kami: judul, deskripsi, dan visi)
```blade
                <!-- Section 7: Tentang Kami -->
                <div class="admin-card">
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                            <span>⚡</span> Halaman Profil Tentang Kami
                        </h3>
                        <p class="admin-subtitle">Atur judul, deskripsi, visi, dan misi yang tampil di halaman Tentang Kami.</p>
                    </div>

                    <div class="space-y-6">
                        <div>
                            <label for="about_title" class="admin-label">Judul Utama Halaman Tentang Kami <span class="text-red-500">*</span></label>
                            <input type="text" id="about_title" name="about_title" value="{{ old('about_title', $settings['about_title'] ?? '') }}" required class="admin-input @error('about_title') !border-red-500 @enderror" placeholder="Contoh: Tentang Kami">
                            @error('about_title')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>

                        <div>
                            <label for="about_description" class="admin-label">Deskripsi Profil Kost <span class="text-red-500">*</span></label>
                            <textarea id="about_description" name="about_description" required class="admin-textarea @error('about_description') !border-red-500 @enderror !h-28">{{ old('about_description', $settings['about_description'] ?? '') }}</textarea>
                            @error('about_description')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>

                        <div>
                            <label for="about_visi" class="admin-label">Visi Kami <span class="text-red-500">*</span></label>
                            <textarea id="about_visi" name="about_visi" required class="admin-textarea @error('about_visi') !border-red-500 @enderror !h-24">{{ old('about_visi', $settings['about_visi'] ?? '') }}</textarea>
                            @error('about_visi')
                                <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                            @enderror
                        </div>
```
- Arti: Bagian awal kartu "Halaman Profil Tentang Kami" berisi input wajib `about_title`, textarea `about_description`, dan textarea `about_visi`.
- Fungsi: Masing-masing memakai `old(..., $settings[...] ?? '')` dan penanda error `!border-red-500`. Batas backend: `max:150`, `max:1500`, dan `max:1000`.
- Kegunaan: Mengelola konten utama halaman Tentang Kami di situs publik.
- Manfaat & Dampak: Semua field di sini wajib (`required`), sehingga admin tidak bisa mengosongkan visi jika ingin menonaktifkannya sementara.

#### Baris 337-351: Section 7 bagian kedua (Loop 4 poin misi)
```blade
                        <div class="border-t-2 border-dashed border-gray-300 dark:border-slate-700 pt-4 space-y-4">
                            <h4 class="text-sm font-extrabold text-black dark:text-white uppercase tracking-wider">Misi Kami (4 Poin Utama)</h4>
                            
                            @for ($m = 1; $m <= 4; $m++)
                                <div>
                                    <label for="about_misi_{{ $m }}" class="admin-label">Misi Poin {{ $m }} <span class="text-red-500">*</span></label>
                                    <input type="text" id="about_misi_{{ $m }}" name="about_misi_{{ $m }}" value="{{ old('about_misi_' . $m, $settings['about_misi_' . $m] ?? '') }}" required class="admin-input @error('about_misi_' . $m) !border-red-500 @enderror">
                                    @error('about_misi_' . $m)
                                        <span class="text-red-500 text-xs mt-1.5 block font-bold">⚠️ {{ $message }}</span>
                                    @enderror
                                </div>
                            @endfor
                        </div>
                    </div>
                </div>
```
- Arti: Loop `@for ($m = 1; $m <= 4; $m++)` yang membuat 4 input teks wajib `about_misi_1` sampai `about_misi_4`, lalu menutup kartu Section 7.
- Fungsi: Jumlah poin misi dipatok tetap 4 buah, sesuai aturan validasi `about_misi_1` hingga `about_misi_4` (`required`, `max:500`) di `SettingController::update()`.
- Kegunaan: Mengisi 4 poin misi pada halaman profil Tentang Kami.
- Manfaat & Dampak: Admin tidak bisa menambah poin ke-5 atau mengurangi jadi 3 poin lewat antarmuka tanpa mengubah `Setting::$defaults`, controller, dan halaman ini sekaligus.

#### Baris 353-361: Tombol simpan semua perubahan dan penutup form
```blade
                <!-- Submit Button -->
                <div class="flex justify-end pt-3">
                    <button type="submit" class="admin-btn-primary !px-8 !py-3">
                        💾 Simpan Semua Perubahan
                    </button>
                </div>
            </form>
        </div>
    </div>
```
- Arti: Satu tombol submit besar di paling bawah rata kanan untuk menyimpan seluruh 7 section sekaligus, diikuti penutup `</form>` dan dua `</div>`.
- Fungsi: Tidak ada tombol Batal dan tidak ada `data-confirm` pada form ini.
- Kegunaan: Mengirim semua input pengaturan dalam satu request `POST` ke `SettingController::update()`.
- Manfaat & Dampak: Karena hanya ada satu tombol di bagian paling bawah halaman yang panjang, admin yang hanya mengubah `logo_text` di Section 1 harus menggulir jauh ke bawah (atau menekan Enter di dalam input teks).

#### Baris 363-399: Skrip inline sinkronisasi batas durasi promo dan penutup layout
```blade
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const durationLimits = {
                'harian': { max: {{ config('reservasi.max_durasi.harian', 30) }}, label: 'hari' },
                'mingguan': { max: {{ config('reservasi.max_durasi.mingguan', 8) }}, label: 'minggu' },
                'bulanan': { max: {{ config('reservasi.max_durasi.bulanan', 12) }}, label: 'bulan' }
            };

            for (let i = 1; i <= 3; i++) {
                const typeSelect = document.getElementById(`promo_pkg${i}_type`);
                const durationInput = document.getElementById(`promo_pkg${i}_duration`);
                const limitLabel = document.getElementById(`promo_pkg${i}_limit_label`);

                if (typeSelect && durationInput) {
                    const updateLimit = () => {
                        const type = typeSelect.value;
                        const limit = durationLimits[type] || { max: 30, label: 'unit' };
                        
                        durationInput.max = limit.max;
                        
                        const currentVal = parseInt(durationInput.value, 10);
                        if (!isNaN(currentVal) && currentVal > limit.max) {
                            durationInput.value = limit.max;
                        }

                        if (limitLabel) {
                            limitLabel.textContent = `(Maks: ${limit.max} ${limit.label})`;
                        }
                    };

                    typeSelect.addEventListener('change', updateLimit);
                    updateLimit();
                }
            }
        });
    </script>
</x-app-layout>
```
- Arti: Setelah DOM siap, skrip membaca batas maksimal durasi sewa dari `config/reservasi.php` (`harian: 30`, `mingguan: 8`, `bulanan: 12`), lalu memasang listener pada tiap dropdown tipe sewa paket 1-3 agar atribut `max`, nilai input (jika melebihi batas), dan label `(Maks: ...)` langsung diperbarui.
- Fungsi: `config('reservasi.max_durasi.*')` disisipkan Blade sebagai angka JavaScript literal. Fungsi `updateLimit()` langsung dipanggil sekali saat halaman dimuat (baris 394) agar label `(Maks: ...)` dan `max` langsung benar sejak awal, lalu dipanggil ulang setiap event `change`. Jika nilai durasi saat ini lebih besar dari `limit.max`, nilainya langsung diturunkan (clamp) ke `limit.max`.
- Kegunaan: Mencegah admin memasukkan durasi promo yang melampaui aturan reservasi (misalnya 20 bulan ketika batas bulanan 12 bulan) sekaligus memberi tahu batasnya secara langsung di samping label.
- Manfaat & Dampak: Ada dua catatan praktis. Pertama, tag `<script>` ditulis langsung di dalam slot `<x-app-layout>`, bukan memakai `@push('scripts')` (masih bekerja karena dibungkus `DOMContentLoaded`). Kedua, karena `updateLimit()` langsung memotong `durationInput.value` saat halaman dibuka, bila suatu saat terjadi error validasi durasi dari server (misalnya durasi `15` untuk `bulanan`), nilai `old()` langsung dikoreksi diam-diam ke `12` begitu halaman selesai dimuat.

**Catatan Baris Kritis**
- Baris 30-31: Form memakai `POST` langsung (tanpa `@method('PUT')`) sesuai `routes/web.php` baris 134, dengan `enctype="multipart/form-data"` untuk `hero_image` dan `@csrf`.
- Baris 138: `contact_whatsapp` langsung mengendalikan nomor tombol WhatsApp di situs publik; salah satu angka memutus kontak calon penyewa.
- Baris 167: `google_maps_embed` menerima kode HTML `<iframe>` mentah. Keamanannya bergantung pada `App\Rules\ValidGoogleMapsEmbed` dan `Setting::sanitizeGoogleMapsEmbed()` di `SettingController::update()`.
- Baris 188-209: `bank_name`, `bank_account_number`, dan `bank_account_owner` menentukan rekening tujuan transfer manual penyewa tanpa konfirmasi ulang atau verifikasi password admin.
- Baris 283: `promo_pkg{i}_discount` mengizinkan nilai `0` sampai `100` (`step="0.01"`); kesalahan ketik memengaruhi potongan harga yang tampil/dihitung pada paket promo.
- Baris 366-368: Penyisipan `{{ config(...) }}` langsung ke literal JavaScript aman karena nilainya integer dari file konfigurasi (`config/reservasi.php`), tetapi jangan pernah menggantinya dengan input user mentah tanpa `Js::from()`.

---

## `resources/views/admin/profile/edit.blade.php` (161 baris)

**Konteks File**
Halaman pengaturan akun administrator (pemilik kost) yang dikembalikan oleh `App\Http\Controllers\Admin\ProfileController::edit()` lewat `return view('admin.profile.edit', ['user' => $request->user()])` pada route `admin.profile.edit` (`GET /profil`). File ini terpisah dari profil pengguna/penyewa (`App\Http\Controllers\ProfileController`). Di antara seluruh 18 file di klaster ini, hanya halaman ini yang memanfaatkan komponen `<x-flash-message />`, `<x-input-error />`, serta Alpine.js (`x-data`, `:type`, `@click`, `<template x-if>`) untuk tombol lihat/sembunyikan kata sandi.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Layout, slot header, `<x-flash-message />`, dan grid 3 kolom
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Pengaturan Akun') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">

            <!-- Success / Error Notification -->
            <x-flash-message />

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
```
- Arti: Membungkus halaman dalam `<x-app-layout>`, memberi judul "Pengaturan Akun", menampilkan notifikasi flash lewat komponen `<x-flash-message />`, lalu membuka grid 3 kolom pada layar besar (`lg:grid-cols-3`).
- Fungsi: Komponen self-closing `<x-flash-message />` merender `resources/views/components/flash-message.blade.php` alih-alih menulis ulang blok `@if(session('success'))` secara manual seperti di lima modul CMS sebelumnya.
- Kegunaan: Menyajikan tata letak dua panel: 1 kolom kartu info di kiri dan 2 kolom kartu form di kanan (otomatis menumpuk 1 kolom di ponsel/tablet).
- Manfaat & Dampak: Pemakaian komponen `<x-flash-message />` membuat tampilan alert lebih konsisten dengan standar aplikasi. Jika file komponen tersebut diubah, halaman ini ikut terbarui otomatis.

#### Baris 15-48: Kartu informasi akun admin dan waktu pembaruan terakhir
```blade
                <!-- Info Section -->
                <div class="admin-card flex flex-col justify-between">
                    <div>
                        <div class="w-12 h-12 bg-blue-300 text-blue-950 border-2 border-black dark:border-white rounded-none flex items-center justify-center text-xl mb-4 shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">
                            ⚙️
                        </div>
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 mb-2">Informasi Akun Admin</h3>
                        <p class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed mb-4">
                            Sebagai Administrator utama (Pemilik Kost), Anda memiliki kontrol penuh atas sistem. Jaga kerahasiaan data profil, alamat email, dan kata sandi Anda.
                        </p>
                        <div class="space-y-3 pt-2 text-xs font-semibold text-slate-600 dark:text-slate-400">
                            <div class="flex items-center gap-2">
                                <span class="w-3.5 h-3.5 border border-black dark:border-white bg-blue-300"></span>
                                <span>Perubahan Email wajib berakhiran @gmail.com</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="w-3.5 h-3.5 border border-black dark:border-white bg-emerald-300"></span>
                                <span>Nama Lengkap maksimal 100 karakter</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="w-3.5 h-3.5 border border-black dark:border-white bg-indigo-300"></span>
                                <span>Nomor WhatsApp valid (format Indonesia)</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="w-3.5 h-3.5 border border-black dark:border-white bg-amber-300"></span>
                                <span>Kata Sandi baru minimal 8 karakter dengan huruf & angka</span>
                            </div>
                        </div>
                    </div>
                    
                    <div class="mt-6 pt-4 border-t-4 border-black dark:border-white text-xs font-bold text-slate-500 dark:text-slate-400">
                        Terakhir diperbarui: {{ $user->updated_at?->diffForHumans() ?? 'Belum pernah' }}
                    </div>
                </div>
```
- Arti: Panel samping kiri yang merangkum empat aturan validasi profil (email `@gmail.com`, nama maksimal 100 karakter, WA format Indonesia, kata sandi minimal 8 karakter huruf dan angka) serta timestamp terakhir kali akun diubah di bagian bawah.
- Fungsi: Empat poin teks tersebut akurat dan cocok dengan aturan di `Admin\ProfileController::update()`. Pada baris 46, operator nullsafe PHP 8 (`?->`) memanggil `diffForHumans()` milik Carbon hanya jika `$user->updated_at` tidak `null`, lalu operator `??` menampilkan `'Belum pernah'` jika kosong.
- Kegunaan: Memberi panduan aturan format sebelum admin menekan simpan, sekaligus menunjukkan kapan terakhir akun dimodifikasi.
- Manfaat & Dampak: Tanpa `?->`, baris 46 akan melempar `Call to a member function diffForHumans() on null` bila ada akun hasil seeder/insert manual dengan `updated_at` bernilai `null`.

#### Baris 50-55: Kontainer form dengan Alpine.js, `@csrf`, dan `@method('PATCH')`
```blade
                <!-- Form Section dengan Alpine.js untuk reactive password toggle -->
                <div class="lg:col-span-2 admin-card" x-data="{ showPassword: false, showConfirmPassword: false }">
                    <form method="POST" action="{{ route('admin.profile.update') }}" class="space-y-6">
                        @csrf
                        @method('PATCH')
```
- Arti: Membuka kartu form selebar 2 kolom yang menginisialisasi dua state reaktif Alpine.js (`showPassword` dan `showConfirmPassword`, keduanya `false`), lalu membuka form `POST` menuju `admin.profile.update` dengan `@csrf` dan `@method('PATCH')`.
- Fungsi: Alpine.js melacak status visibilitas masing-masing input kata sandi secara terpisah. `@method('PATCH')` menyesuaikan dengan `Route::patch('/profil', ...)` di `routes/web.php` baris 132. Tidak memakai `enctype="multipart/form-data"` karena profil admin tidak memiliki unggahan foto.
- Kegunaan: Mengirim perubahan identitas dan/atau kata sandi admin ke `Admin\ProfileController::update()`.
- Manfaat & Dampak: Jika `@method('PATCH')` diganti `PUT` atau dihapus, Laravel menolak request dengan HTTP 405 karena rutenya hanya menerima `PATCH`.

#### Baris 56-67: Input `nama` (nama lengkap)
```blade
                        <!-- Nama Lengkap -->
                        <div>
                            <label for="nama" class="admin-label">Nama Lengkap</label>
                            <div class="relative">
                                <span class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-400 pointer-events-none">
                                    👤
                                </span>
                                <input id="nama" type="text" name="nama" value="{{ old('nama', $user->nama) }}" required autocomplete="name"
                                    class="admin-input !pl-10 @error('nama') !border-red-500 @enderror">
                            </div>
                            <x-input-error :messages="$errors->get('nama')" class="mt-1.5" />
                        </div>
```
- Arti: Input teks wajib untuk `nama` admin dengan emoji orang di sisi kiri, `autocomplete="name"`, dan pesan error memakai komponen `<x-input-error />`.
- Fungsi: `old('nama', $user->nama)` tidak memakai `?? ''` karena `$user` selalu berupa pengguna yang sedang login. `$errors->get('nama')` mengembalikan array seluruh pesan error untuk field tersebut (bisa lebih dari satu bila ada beberapa aturan yang gagal).
- Kegunaan: Mengubah nama tampilan administrator.
- Manfaat & Dampak: Kelas `pointer-events-none` pada ikon emoji mencegah area kiri input sulit diklik. Di backend dibatasi `max:100`, meski atribut HTML `maxlength="100"` belum ditambahkan.

#### Baris 69-80: Input `no_hp` (nomor WhatsApp)
```blade
                        <!-- Nomor WhatsApp -->
                        <div>
                            <label for="no_hp" class="admin-label">Nomor WhatsApp</label>
                            <div class="relative">
                                <span class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-400 pointer-events-none">
                                    📞
                                </span>
                                <input id="no_hp" type="text" name="no_hp" value="{{ old('no_hp', $user->no_hp) }}" required autocomplete="tel"
                                    class="admin-input !pl-10 @error('no_hp') !border-red-500 @enderror">
                            </div>
                            <x-input-error :messages="$errors->get('no_hp')" class="mt-1.5" />
                        </div>
```
- Arti: Input teks wajib untuk nomor WhatsApp admin (`no_hp`) dengan `autocomplete="tel"`.
- Fungsi: Sebelum divalidasi di `Admin\ProfileController::update()` baris 84-90, semua karakter selain angka dibuang dan awalan `08` otomatis diubah menjadi `628`, lalu dicek dengan regex `/^628[0-9]{8,12}$/` dan aturan `unique:users,no_hp,{id}`.
- Kegunaan: Memperbarui nomor WhatsApp yang terikat pada akun administrator (terpisah dari `contact_whatsapp` di tabel `settings`).
- Manfaat & Dampak: Karena backend memanggil `$request->merge(['no_hp' => $cleaned])` sebelum `validate()`, saat validasi gagal (misalnya nomor sudah dipakai akun lain), nilai yang tampil kembali lewat `old('no_hp')` adalah versi yang sudah dibersihkan menjadi angka `628...`.

#### Baris 82-95: Input `email` (Gmail) dan garis pemisah
```blade
                        <!-- Email Address -->
                        <div>
                            <label for="email" class="admin-label">Email Administrator (Gmail)</label>
                            <div class="relative">
                                <span class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-400 pointer-events-none">
                                    📧
                                </span>
                                <input id="email" type="email" name="email" value="{{ old('email', $user->email) }}" required autocomplete="email"
                                    class="admin-input !pl-10 @error('email') !border-red-500 @enderror">
                            </div>
                            <x-input-error :messages="$errors->get('email')" class="mt-1.5" />
                        </div>

                        <hr class="border-b-4 border-black dark:border-white my-6" />
```
- Arti: Input wajib bertipe `email` untuk alamat Gmail administrator, diikuti garis horizontal tebal `<hr>` yang memisahkan data profil dari bagian ubah kata sandi.
- Fungsi: Di browser `type="email"` hanya mengecek format email umum; aturan wajib berakhiran `@gmail.com` (`ends_with:@gmail.com`) serta `unique:users,email,{id}` ditegakkan oleh `Admin\ProfileController::update()`.
- Kegunaan: Mengubah alamat email login akun administrator.
- Manfaat & Dampak: Tidak ada verifikasi email ulang atau permintaan `current_password` saat email diubah; begitu disimpan, admin harus login memakai email baru tersebut pada sesi berikutnya.

#### Baris 97-121: Input `password` baru dengan tombol toggle mata Alpine.js
```blade
                        <!-- Password -->
                        <div>
                            <label for="password" class="admin-label">Kata Sandi Baru</label>
                            <div class="relative">
                                <span class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-400 pointer-events-none">
                                    🔒
                                </span>
                                <input id="password" :type="showPassword ? 'text' : 'password'" name="password" autocomplete="new-password" placeholder="Kosongkan jika tidak ingin mengubah kata sandi"
                                    class="admin-input !pl-10 !pr-10 @error('password') !border-red-500 @enderror">
                                <button type="button" @click="showPassword = !showPassword" aria-label="Toggle kata sandi baru" class="absolute inset-y-0 right-0 flex items-center pr-3 text-slate-400 hover:text-slate-800 dark:hover:text-slate-200 transition duration-150 cursor-pointer">
                                    <template x-if="!showPassword">
                                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                                        </svg>
                                    </template>
                                    <template x-if="showPassword">
                                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M3.98 8.223A10.477 10.477 0 001.934 12C3.226 16.338 7.244 19.5 12 19.5c.993 0 1.953-.138 2.863-.395M6.228 6.228A10.45 10.45 0 0112 4.5c4.756 0 8.773 3.162 10.065 7.498a10.523 10.523 0 01-4.293 5.774M6.228 6.228L3 3m3.228 3.228l3.65 3.65m7.822 7.822L21 21m-2.228-2.228l-3.65-3.65m0 0a3 3 0 10-4.243-4.243m4.242 4.242L9.88 9.88" />
                                        </svg>
                                    </template>
                                </button>
                            </div>
                            <x-input-error :messages="$errors->get('password')" class="mt-1.5" />
                        </div>
```
- Arti: Input opsional untuk kata sandi baru (tanpa `required` dan tanpa `value="{{ old(...) }}"`), dengan binding Alpine.js `:type="showPassword ? 'text' : 'password'"` serta tombol ikon mata/mata-dicoret di sisi kanan.
- Fungsi: Mengklik tombol (`type="button"` agar tidak mensubmit form) membalik nilai `showPassword` dan mengganti SVG via `<template x-if>`. Padding `!pr-10` mencegah teks ketikan menabrak ikon mata. Atribut `autocomplete="new-password"` mencegah password manager mengisi kata sandi lama secara otomatis saat admin hanya ingin mengubah nama/email.
- Kegunaan: Memungkinkan admin mengganti kata sandi secara opsional (jika dikosongkan, `Admin\ProfileController::update()` tidak menyentuh kolom `password`).
- Manfaat & Dampak: Perhatikan bahwa tag `<input>` di baris 104 hanya memiliki `:type="..."` tanpa fallback statis `type="password"`. Jika Alpine.js gagal dimuat atau sedang diblokir, browser memperlakukan `<input>` tanpa atribut `type` sebagai `type="text"` sehingga kata sandi yang diketik langsung terlihat polos di layar.

#### Baris 123-147: Input `password_confirmation` dengan tombol toggle mata Alpine.js
```blade
                        <!-- Confirm Password -->
                        <div>
                            <label for="password_confirmation" class="admin-label">Konfirmasi Kata Sandi Baru</label>
                            <div class="relative">
                                <span class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-400 pointer-events-none">
                                    🔒
                                </span>
                                <input id="password_confirmation" :type="showConfirmPassword ? 'text' : 'password'" name="password_confirmation" autocomplete="new-password" placeholder="Ulangi kata sandi baru"
                                    class="admin-input !pl-10 !pr-10 @error('password_confirmation') !border-red-500 @enderror">
                                <button type="button" @click="showConfirmPassword = !showConfirmPassword" aria-label="Toggle konfirmasi kata sandi" class="absolute inset-y-0 right-0 flex items-center pr-3 text-slate-400 hover:text-slate-800 dark:hover:text-slate-200 transition duration-150 cursor-pointer">
                                    <template x-if="!showConfirmPassword">
                                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                                        </svg>
                                    </template>
                                    <template x-if="showConfirmPassword">
                                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M3.98 8.223A10.477 10.477 0 001.934 12C3.226 16.338 7.244 19.5 12 19.5c.993 0 1.953-.138 2.863-.395M6.228 6.228A10.45 10.45 0 0112 4.5c4.756 0 8.773 3.162 10.065 7.498a10.523 10.523 0 01-4.293 5.774M6.228 6.228L3 3m3.228 3.228l3.65 3.65m7.822 7.822L21 21m-2.228-2.228l-3.65-3.65m0 0a3 3 0 10-4.243-4.243m4.242 4.242L9.88 9.88" />
                                        </svg>
                                    </template>
                                </button>
                            </div>
                            <x-input-error :messages="$errors->get('password_confirmation')" class="mt-1.5" />
                        </div>
```
- Arti: Input opsional untuk mengulang kata sandi baru (`password_confirmation`) dengan toggle Alpine.js terpisah (`showConfirmPassword`).
- Fungsi: Nama field `password_confirmation` adalah konvensi Laravel untuk aturan `'confirmed'` pada `password`. Bila isinya tidak sama, Laravel menaruh pesan error pada kunci `'password'` (sehingga tampil di baris 120, bukan baris 146).
- Kegunaan: Mencegah salah ketik saat admin menetapkan kata sandi baru.
- Manfaat & Dampak: Sama seperti baris 104, belum memiliki atribut fallback statis `type="password"` jika Alpine.js gagal jalan.

#### Baris 149-161: Tombol simpan perubahan dan penutup layout
```blade
                        <!-- Action Button -->
                        <div class="flex justify-end pt-4 border-t-4 border-black dark:border-white">
                            <button type="submit" class="admin-btn-primary">
                                💾 Simpan Perubahan
                            </button>
                        </div>
                    </form>
                </div>
            </div>

        </div>
    </div>
</x-app-layout>
```
- Arti: Tombol submit rata kanan dengan garis pemisah tebal `border-t-4`, diikuti penutup `</form>`, empat `</div>`, dan `</x-app-layout>`.
- Fungsi: Mengirim request `PATCH` ke `admin.profile.update`. Jika berhasil, `Admin\ProfileController::update()` mengarahkan kembali ke `admin.profile.edit` dengan flash `success` `'Profil admin berhasil diperbarui!'` yang lalu ditangkap `<x-flash-message />`.
- Kegunaan: Menyelesaikan pembaruan data akun administrator.
- Manfaat & Dampak: Tidak ada tombol Batal ataupun dialog konfirmasi saat mengganti email/kata sandi.

**Catatan Baris Kritis**
- Baris 52-54: Memakai `@csrf` dan `@method('PATCH')` ke `admin.profile.update`. Baik view ini maupun `Admin\ProfileController::update()` tidak meminta `current_password` (kata sandi saat ini) ketika admin mengubah `email` atau `password`, sehingga siapa pun yang kebetulan mengakses sesi browser admin yang masih login bisa langsung mengambil alih akun.
- Baris 104 dan 130: Kedua input kata sandi hanya memakai `:type="..."` dari Alpine.js tanpa fallback statis `type="password"`. Menambahkan `type="password"` statis di samping `:type` disarankan agar kata sandi tidak terekspos sebagai teks biasa bila JavaScript gagal dimuat.
- Baris 89 dan 76: Perubahan `email` dan `no_hp` langsung menimpa kredensial/kontak admin utama (dengan sanitasi `08` ke `628` di controller) tanpa langkah verifikasi ulang.
