[Kembali ke indeks master resources/](../kode-resources.md)

# Klaster 09: Views admin keuangan dan layanan (tagihan, pengeluaran, laporan, keluhan, guest chats, notifikasi)

Dokumen ini membedah 13 file Blade di bawah `resources/views/admin/` (total 2.724 baris kode) yang menangani sisi keuangan dan komunikasi pengelola `asri-boarding-house`. Cakupannya mulai dari daftar serta detail tagihan, pencatatan arus kas keluar (CRUD pengeluaran), rekap laporan plus ekspor PDF/Excel, penanganan keluhan penyewa, obrolan langsung calon penyewa (guest chat), hingga broadcast pengumuman dan log audit notifikasi. Semua halaman dibungkus `<x-app-layout>` (`resources/views/layouts/app.blade.php`) yang ikut menyediakan helper JavaScript global seperti pemformat `.rupiah-input`, `window.brutalistConfirm`, `window.showToast`, dan listener konfirmasi `data-confirm`.

Saat menelusuri kode aslinya, ada beberapa catatan teknis nyata yang langsung kelihatan di permukaan:
- Halaman `admin/guest-chats/index.blade.php` memakai mesin polling vanilla JS dengan token `pollGeneration` untuk membuang respons lama, tetapi sebagian besar URL endpoint-nya di-hardcode ke `/admin/guest-chats/...` dan fallback saat `window.brutalistConfirm` tidak tersedia langsung mengeksekusi hapus/tutup tanpa dialog konfirmasi.
- Form konfirmasi tunai di `admin/tagihan/show.blade.php` belum dipasangi atribut `data-confirm`, sehingga sekali klik langsung mengirim `POST` ke server.
- Form broadcast di `admin/notifikasi/index.blade.php` belum mempertahankan input lama (`old()`) dan state `postToWeb` selalu mulai dari `false`, jadi jika validasi gagal maka pesan yang sudah diketik hilang dan kotak judul ikut tersembunyi.
- Ekspor di `admin/pengeluaran/index.blade.php` memakai allowlist `request()->only(...)`, sedangkan `admin/laporan/index.blade.php` meneruskan seluruh `request()->all()` termasuk parameter paginasi, serta masih membaca kolom mentah `$itemTagihan->status` alih-alih accessor `computed_status`.

---

## `resources/views/admin/tagihan/index.blade.php` (120 baris)

**Konteks File**
Halaman indeks daftar tagihan bulanan yang dikembalikan oleh `App\Http\Controllers\Admin\TagihanController::index()` lewat `return view('admin.tagihan.index', compact('tagihan'))`. Data `$tagihan` berasal dari `TagihanService::getFilteredPaginatedTagihan()` berupa objek paginator yang sudah membawa `withQueryString()`. File ini melayani route `admin.tagihan.index` dan menjadi pintu masuk menuju detail setiap tagihan (`admin.tagihan.show`).

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Kerangka layout, header, dan kartu pembungkus
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Daftar Tagihan Kost') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">
```
- Arti: Membungkus halaman dengan layout utama admin, mengisi slot judul atas bertuliskan "Daftar Tagihan Kost", lalu membuka wadah konten selebar maksimal `max-w-7xl` dengan komponen kartu bergaya `admin-card`.
- Fungsi: Blade merender `resources/views/layouts/app.blade.php`, menaruh `<h2>` ke bagian topbar lewat named slot `header`, dan meneruskan isi halaman ke `$slot`.
- Kegunaan: Memberi bingkai navigasi, aset Vite, dan gaya warna dasar terang/gelap yang konsisten di halaman daftar tagihan.
- Manfaat & Dampak: Kalau `<x-app-layout>` dihapus, seluruh navigasi sidebar, CSS Tailwind, serta skrip global dari layout induk ikut hilang.

#### Baris 13-20: Komponen flash message dan judul bagian
```blade
                    <!-- Alert message component -->
                    <x-flash-message />

                    <!-- Header Section -->
                    <div class="mb-8">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Semua Tagihan Bulanan</h3>
                        <p class="admin-subtitle">Daftar tagihan sewa kamar untuk seluruh penyewa aktif.</p>
                    </div>
```
- Arti: Menyisipkan komponen notifikasi kilat `<x-flash-message />` diikuti subjudul dan deskripsi singkat tabel tagihan.
- Fungsi: Komponen anonim Blade `flash-message` membaca key session (seperti `success` atau `error`) dan merendernya jika ada; di bawahnya teks statis memberi konteks isi kartu.
- Kegunaan: Menampilkan umpan balik ketika admin dialihkan kembali ke halaman tagihan dengan pesan status di session.
- Manfaat & Dampak: Memakai komponen terpusat menghindari duplikasi markup alert (berbeda dengan `pengeluaran/index.blade.php` yang menulis blok `@if(session(...))` secara manual).

#### Baris 22-47: Form filter server-side (pencarian dan status)
```blade
                    <!-- Filter Bar (Server-side) -->
                    <form method="GET" action="{{ route('admin.tagihan.index') }}" class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none mb-6 flex flex-wrap gap-4 items-end shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                        <div class="flex-1 min-w-[250px]">
                            <label for="search-input" class="admin-label">Cari Tagihan</label>
                            <input type="text" id="search-input" name="search" class="admin-input !py-1.5" placeholder="Cari Order ID, nama penyewa, nomor kamar..." value="{{ request('search') }}">
                        </div>
                        <div class="min-w-[150px]">
                            <label for="status-filter" class="admin-label">Status Pembayaran</label>
                            <select id="status-filter" name="status" class="admin-select !py-1.5 w-full">
                                <option value="">Semua Status</option>
                                <option value="LUNAS" {{ request('status') === 'LUNAS' ? 'selected' : '' }}>LUNAS</option>
                                <option value="PENDING" {{ request('status') === 'PENDING' ? 'selected' : '' }}>PENDING</option>
                                <option value="TERLAMBAT" {{ request('status') === 'TERLAMBAT' ? 'selected' : '' }}>TERLAMBAT</option>
                                <option value="GAGAL" {{ request('status') === 'GAGAL' ? 'selected' : '' }}>GAGAL</option>
                                <option value="KADALUARSA" {{ request('status') === 'KADALUARSA' ? 'selected' : '' }}>KADALUARSA</option>
                            </select>
                        </div>
                        <div class="flex gap-2">
                            <button type="submit" class="admin-btn-primary !py-2 !px-4">
                                Filter
                            </button>
                            <a href="{{ route('admin.tagihan.index') }}" class="admin-btn-secondary !py-2 !px-4">
                                Reset
                            </a>
                        </div>
                    </form>
```
- Arti: Baris filter `GET` yang mengirim query string `search` dan `status` kembali ke route `admin.tagihan.index`, lengkap dengan tombol "Filter" dan tautan "Reset" tanpa parameter.
- Fungsi: Nilai `search` diisi ulang dari `request('search')` (otomatis di-escape oleh `{{ }}`). Dropdown `status` membandingkan `request('status')` secara ketat (`===`) dengan huruf kapital (`LUNAS`, `PENDING`, `TERLAMBAT`, `GAGAL`, `KADALUARSA`) untuk memasang atribut `selected`.
- Kegunaan: Memudahkan admin mencari tagihan berdasarkan Order ID, nama penyewa, nomor kamar, atau status pembayaran.
- Manfaat & Dampak: Karena memakai `GET`, hasil filter bisa di-bookmark dan aman di-refresh. Namun perbandingan ketat `===` dengan huruf besar berarti jika URL diakses dengan `?status=lunas` (huruf kecil), dropdown terlihat seperti "Semua Status" meskipun backend tetap memfilternya lewat `strtolower()`. Selain itu, di `TagihanService::getFilteredPaginatedTagihan()`, filter `status` langsung mengecek kolom mentah `where('status', strtolower(...))`, bukan `scopeTerlambat()`, sehingga tagihan yang status DB-nya masih `pending` padahal sudah lewat jatuh tempo (tampil sebagai `TERLAMBAT` di tabel) tidak ikut terjaring saat admin memilih `TERLAMBAT`.

#### Baris 49-63: Wadah tabel dan header 9 kolom
```blade
                    <div class="admin-table-container">
                        <table class="admin-table" id="tagihan-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th class="admin-table-th">Order ID</th>
                                    <th class="admin-table-th">Penyewa</th>
                                    <th class="admin-table-th">Kamar</th>
                                    <th class="admin-table-th">Periode</th>
                                    <th class="admin-table-th">Jatuh Tempo</th>
                                    <th class="admin-table-th">Total Tagihan</th>
                                    <th class="admin-table-th">Status</th>
                                    <th class="admin-table-th">Metode</th>
                                    <th class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
```
- Arti: Membuka kontainer scroll horizontal `.admin-table-container` dan tabel `#tagihan-table` dengan 9 judul kolom.
- Fungsi: Merender struktur `<thead>` standar HTML agar sel data di `<tbody>` sejajar dan dapat digulir ke samping pada layar sempit.
- Kegunaan: Menyajikan ringkasan atribut tagihan: Order ID, penyewa, kamar, periode, jatuh tempo, total, status, metode pembayaran, dan tombol aksi.
- Manfaat & Dampak: Jumlah kolom `9` ini menjadi patokan langsung atribut `colspan="9"` pada baris kosong `@empty` di baris 101. Kalau ada kolom ditambah tanpa memperbarui `colspan`, lebar baris kosong akan meleset.

#### Baris 64-98: Loop baris tagihan (`@forelse`)
```blade
                            <tbody class="admin-table-tbody">
                                @forelse ($tagihan as $tgh)
                                    <tr class="admin-table-tr" data-status="{{ strtoupper($tgh->computed_status) }}">
                                        <td class="admin-table-td font-extrabold text-slate-800 dark:text-slate-100 search-field">
                                            {{ $tgh->order_id }}
                                        </td>
                                        <td class="admin-table-td font-semibold text-slate-800 dark:text-slate-200 search-field">
                                            {{ $tgh->penyewa?->user?->nama ?? '-' }}
                                        </td>
                                        <td class="admin-table-td font-bold text-slate-800 dark:text-slate-100 search-field">
                                            Kamar {{ $tgh->penyewa?->kamar?->nomor_kamar ?? '-' }}
                                        </td>
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                            {{ sprintf('%02d/%d', $tgh->periode_bulan, $tgh->periode_tahun) }}
                                        </td>
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                            {{ $tgh->tanggal_jatuh_tempo ? $tgh->tanggal_jatuh_tempo->format('d M Y') : '-' }}
                                        </td>
                                        <td class="admin-table-td font-extrabold text-slate-800 dark:text-slate-100">
                                            Rp {{ number_format($tgh->nominal_total, 0, ',', '.') }}
                                        </td>
                                        <td class="admin-table-td">
                                            <span class="admin-badge {{ $tgh->status_badge_class }}">
                                                {{ strtoupper($tgh->computed_status) }}
                                            </span>
                                        </td>
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-medium capitalize">
                                            {{ $tgh->metode_pembayaran ?: '-' }}
                                        </td>
                                        <td class="admin-table-td">
                                             <a href="{{ route('admin.tagihan.show', $tgh) }}" class="inline-flex items-center px-2 py-1 bg-cyan-300 hover:bg-cyan-400 text-black border-2 border-black dark:border-white font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_rgba(0,0,0,1)] dark:shadow-[1.5px_1.5px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] hover:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] active:translate-y-0 active:shadow-[1px_1px_0px_0px_rgba(0,0,0,1)] transition-all cursor-pointer">
                                                 Detail
                                             </a>
                                        </td>
                                    </tr>
```
- Arti: Melakukan iterasi setiap record `$tgh` dari `$tagihan`, menampilkan datanya ke 9 sel, dan memberi tombol "Detail" ke `admin.tagihan.show`.
- Fungsi: Operator nullsafe `?->` plus `?? '-'` melindungi akses berantai ke `penyewa->user->nama` dan `penyewa->kamar->nomor_kamar`. Periode diformat dua digit bulan lewat `sprintf('%02d/%d', ...)`, jatuh tempo diformat `d M Y` jika tidak null, dan total memakai `number_format(..., 0, ',', '.')`. Status badge memanfaatkan dua accessor dari model `App\Models\Tagihan`: `computed_status` dan `status_badge_class`. Atribut `data-status` dan class `search-field` ikut terpasang di markup (kemungkinan sisa filter sisi klien sebelum dipindah ke server-side, karena tidak ada `<script>` di file ini).
- Kegunaan: Menampilkan daftar tagihan yang mudah dibaca, termasuk tagihan yang penyewanya sudah di-soft-delete atau datanya terputus.
- Manfaat & Dampak: Memakai `computed_status` membuat status `pending` yang sudah lewat `tanggal_jatuh_tempo` langsung muncul sebagai `TERLAMBAT` dengan warna merah tanpa perlu menunggu cronjob mengubah kolom `status` di database. Route model binding `route('admin.tagihan.show', $tgh)` langsung mengekstrak key model `$tgh`.

#### Baris 99-120: State kosong, paginasi, dan penutup tag
```blade
                                @empty
                                    <tr>
                                        <td colspan="9" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">
                                            Tidak ada data tagihan.
                                        </td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>

                    <!-- Pagination -->
                    <div class="mt-6">
                        {{ $tagihan->links('vendor.pagination.neo-brutalist') }}
                    </div>
                </div>
            </div>
        </div>
    </div>


</x-app-layout>
```
- Arti: Menampilkan pesan "Tidak ada data tagihan." jika koleksi kosong, lalu merender tombol paginasi kustom `vendor.pagination.neo-brutalist` sebelum menutup seluruh container dan layout.
- Fungsi: Cabang `@empty` jalan saat `$tagihan` tidak punya item. Method `links()` hanya mengeluarkan HTML bila jumlah halaman lebih dari 1, tetap menyisakan `div.mt-6` kosong jika hanya 1 halaman.
- Kegunaan: Memberi indikasi jelas saat pencarian tidak cocok dan menyediakan navigasi halaman untuk data tagihan banyak.
- Manfaat & Dampak: Karena `TagihanService` memanggil `->withQueryString()`, berpindah ke halaman 2 otomatis membawa parameter `search` dan `status` yang sedang aktif.

**Catatan Baris Kritis**
- Baris 30-37: Nilai `<option>` ditulis huruf besar (`TERLAMBAT`, `PENDING`, dll.) dengan perbandingan ketat `===`. Di sisi backend (`TagihanService.php:59`), filter ini hanya mencocokkan kolom mentah `status` setelah `strtolower()`, sehingga tidak sinkron dengan `computed_status` (baris 87) untuk tagihan `pending` yang sudah melewati jatuh tempo.
- Baris 71 dan 74: Pemakaian `?->` dan `?? '-'` mencegah crash jika relasi `penyewa`, `user`, atau `kamar` bernilai `null`.

---

## `resources/views/admin/tagihan/show.blade.php` (253 baris)

**Konteks File**
Halaman rincian satu tagihan yang dirender oleh `App\Http\Controllers\Admin\TagihanController::show(Tagihan $tagihan)` setelah melakukan eager loading `['penyewa.user', 'penyewa.kamar', 'pembayaran.dikonfirmasiOleh']`. Layout-nya terbagi 3 kolom pada layar desktop (`lg:grid-cols-3`): 2 kolom kiri untuk informasi tagihan, timeline eskalasi, rincian nominal, dan data penyewa; 1 kolom kanan untuk aksi konfirmasi pembayaran tunai (`admin.tagihan.konfirmasiCash`) atau riwayat pembayaran lunas beserta tautan cetak nota (`admin.nota.cetak`).

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Layout, header dinamis, flash message, dan grid utama
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Detail Tagihan: ' . $tagihan->order_id) }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
            
            <!-- Alert Notifications -->
            <x-flash-message />

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- Left panel: Detail Tagihan & Detail Penyewa -->
                <div class="lg:col-span-2 space-y-6">
```
- Arti: Menampilkan judul halaman berisi Order ID tagihan, komponen flash message, lalu membuka grid 3 kolom dengan panel kiri selebar 2 kolom di layar `lg` ke atas.
- Fungsi: `__('Detail Tagihan: ' . $tagihan->order_id)` menggabungkan string sebelum diterjemahkan, lalu hasilnya di-escape oleh `{{ }}`. `<x-flash-message />` menampilkan pesan sukses/gagal setelah admin menekan konfirmasi tunai.
- Kegunaan: Memisahkan data baca-saja (kiri) dari panel aksi/status pembayaran (kanan).
- Manfaat & Dampak: Pada layar ponsel, grid otomatis turun menjadi 1 kolom sehingga panel konfirmasi tunai berada tepat di bawah informasi penyewa.

#### Baris 18-56: Kartu informasi tagihan (6 atribut utama)
```blade
                    <!-- Detail Tagihan Card -->
                    <div class="admin-card">
                        <div class="flex justify-between items-center mb-6 border-b-2 border-black dark:border-white pb-4">
                            <div>
                                <h3 class="text-lg font-black text-black dark:text-white uppercase tracking-wider">Informasi Tagihan</h3>
                                <p class="admin-subtitle">Rincian detail tagihan bulanan yang diterbitkan sistem.</p>
                            </div>
                            <a href="{{ route('admin.tagihan.index') }}" class="admin-btn-secondary !py-1 px-3 !text-xs">&larr; Kembali</a>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Order ID</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">{{ $tagihan->order_id }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Periode Tagihan</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">{{ sprintf('%02d/%d', $tagihan->periode_bulan, $tagihan->periode_tahun) }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Tanggal Terbit</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">{{ $tagihan->tanggal_tagihan ? $tagihan->tanggal_tagihan->format('d M Y') : '-' }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Jatuh Tempo</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">{{ $tagihan->tanggal_jatuh_tempo ? $tagihan->tanggal_jatuh_tempo->format('d M Y') : '-' }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Keterlambatan</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">{{ $tagihan->bulan_keterlambatan }} Bulan</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Status Pembayaran</span>
                                <div class="mt-1">
                                    <span class="admin-badge {{ $tagihan->status_badge_class }}">
                                        {{ strtoupper($tagihan->computed_status) }}
                                    </span>
                                </div>
                            </div>
                        </div>
```
- Arti: Header kartu dengan tombol kembali ke `admin.tagihan.index`, diikuti grid 2 kolom berisi Order ID, periode, tanggal terbit, jatuh tempo, jumlah bulan keterlambatan, dan badge status.
- Fungsi: Mengecek keberadaan `tanggal_tagihan` dan `tanggal_jatuh_tempo` sebelum memanggil `->format('d M Y')`. Status badge memakai accessor `status_badge_class` dan `computed_status` agar sejalan dengan halaman daftar.
- Kegunaan: Memberi admin ringkasan identitas dan tenggat waktu tagihan sebelum memutuskan penagihan atau konfirmasi tunai.
- Manfaat & Dampak: Pengecekan ternary pada kedua kolom tanggal mencegah fatal error `Call to a member function format() on null` bila ada data tagihan tanpa tanggal.

#### Baris 58-95: Timeline eskalasi keterlambatan 3 tahap
```blade
                        <!-- Timeline Eskalasi Keterlambatan (Bulan 1, Bulan 2, Bulan 3+) -->
                        <div class="mt-6 border-4 border-black dark:border-white p-4 rounded-none bg-white dark:bg-slate-950 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
                            <span class="admin-label font-black mb-3">Tingkat Eskalasi Keterlambatan</span>
                            <div class="grid grid-cols-3 gap-2">
                                <!-- Tahap 1: Bulan 1 -->
                                <div class="border-2 border-black p-2 rounded-none text-center {{ $tagihan->bulan_keterlambatan >= 1 ? 'bg-yellow-300 text-black font-black' : 'bg-slate-100 dark:bg-slate-800 text-slate-400 dark:text-slate-500' }}">
                                    <div class="text-[10px] uppercase font-black">Bulan 1</div>
                                    <div class="text-[9px] font-bold">Reminder WA</div>
                                </div>
                                <!-- Tahap 2: Bulan 2 -->
                                <div class="border-2 border-black p-2 rounded-none text-center {{ $tagihan->bulan_keterlambatan >= 2 ? 'bg-orange-400 text-black font-black' : 'bg-slate-100 dark:bg-slate-800 text-slate-400 dark:text-slate-500' }}">
                                    <div class="text-[10px] uppercase font-black">Bulan 2</div>
                                    <div class="text-[9px] font-bold">Notifikasi Wali</div>
                                </div>
                                <!-- Tahap 3: Bulan 3+ -->
                                <div class="border-2 border-black p-2 rounded-none text-center {{ $tagihan->bulan_keterlambatan >= 3 ? 'bg-red-500 text-white font-black' : 'bg-slate-100 dark:bg-slate-800 text-slate-400 dark:text-slate-500' }}">
                                    <div class="text-[10px] uppercase font-black">Bulan 3+</div>
                                    <div class="text-[9px] font-bold">Denda 5% / Bln</div>
                                </div>
                            </div>
                            
                            @if($tagihan->bulan_keterlambatan > 0)
                                <p class="text-[10px] text-slate-600 dark:text-slate-300 mt-3 font-bold leading-relaxed">
                                    * Status saat ini: 
                                    @if($tagihan->bulan_keterlambatan == 1)
                                        Terlambat 1 bulan. Tagihan dibebaskan dari denda. Reminder dikirimkan langsung ke penyewa.
                                    @elseif($tagihan->bulan_keterlambatan == 2)
                                        Terlambat 2 bulan. Tagihan dibebaskan dari denda. Pesan peringatan eskalasi dikirimkan ke Wali ({{ $tagihan->penyewa?->nama_wali ?? '-' }}).
                                    @else
                                        Terlambat {{ $tagihan->bulan_keterlambatan }} bulan. Denda aktif akumulatif sebesar 5% per bulan keterlambatan (Total denda: Rp {{ number_format($tagihan->nominal_denda, 0, ',', '.') }}).
                                    @endif
                                </p>
                            @else
                                <p class="text-[10px] text-slate-500 dark:text-slate-400 mt-3 font-semibold italic">
                                    * Tagihan belum mengalami keterlambatan pembayaran.
                                </p>
                            @endif
                        </div>
```
- Arti: Indikator visual 3 kotak sejajar untuk eskalasi keterlambatan (Bulan 1 kuning, Bulan 2 oranye, Bulan 3+ merah) lengkap dengan penjelasan teks di bawahnya.
- Fungsi: Mengevaluasi `$tagihan->bulan_keterlambatan` secara kumulatif (`>= 1`, `>= 2`, `>= 3`), sehingga saat terlambat 2 bulan maka kotak 1 dan 2 sama-sama menyala. Blok `@if/@elseif/@else` mencetak keterangan kebijakan yang sesuai, termasuk nama wali (`?->nama_wali`) pada bulan 2 dan nominal denda pada bulan 3 ke atas.
- Kegunaan: Membantu admin melihat posisi kebijakan penagihan Kost Asri saat berhadapan dengan penyewa yang menunggak.
- Manfaat & Dampak: Perlu diperhatikan bahwa kotak ini hanya membaca angka `bulan_keterlambatan` tanpa memeriksa apakah tagihan sudah `lunas`. Jadi jika penyewa melunasi tagihan yang sempat telat 2 bulan, timeline tetap menampilkan riwayat eskalasi 2 bulan dan teks "Status saat ini: Terlambat 2 bulan".

#### Baris 97-124: Rincian nominal dan keterangan tambahan
```blade
                        <div class="mt-8 border-t-2 border-black dark:border-white pt-6 space-y-3 bg-slate-50 dark:bg-slate-900 border-2 border-black dark:border-white p-5 rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                            <div class="flex justify-between items-center text-sm">
                                <span class="text-slate-500 dark:text-slate-400 font-extrabold uppercase text-xs">Harga Pokok Kamar:</span>
                                <span class="font-black text-slate-800 dark:text-slate-100">Rp {{ number_format($tagihan->nominal_pokok_display, 0, ',', '.') }}</span>
                            </div>
                            @if($tagihan->nominal_deposit > 0)
                                <div class="flex justify-between items-center text-sm">
                                    <span class="text-slate-500 dark:text-slate-400 font-extrabold uppercase text-xs">Uang Deposit Jaminan:</span>
                                    <span class="font-black text-slate-800 dark:text-slate-100">+ Rp {{ number_format($tagihan->nominal_deposit, 0, ',', '.') }}</span>
                                </div>
                            @endif
                            <div class="flex justify-between items-center text-sm">
                                <span class="text-slate-500 dark:text-slate-400 font-extrabold uppercase text-xs">Denda Keterlambatan:</span>
                                <span class="font-black text-red-600 dark:text-red-400">+ Rp {{ number_format($tagihan->nominal_denda, 0, ',', '.') }}</span>
                            </div>
                            <div class="flex justify-between items-center border-t-2 border-black dark:border-white pt-3 text-base font-black">
                                <span class="text-slate-800 dark:text-slate-100 uppercase tracking-wider text-sm">Total Tagihan:</span>
                                <span class="text-blue-600 dark:text-blue-400 text-lg">Rp {{ number_format($tagihan->nominal_total, 0, ',', '.') }}</span>
                            </div>
                        </div>

                        @if($tagihan->keterangan)
                            <div class="mt-6 p-4 bg-slate-50 dark:bg-slate-900 border-2 border-black dark:border-white rounded-none shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)]">
                                <span class="admin-label font-black">Keterangan Tambahan</span>
                                <p class="text-sm text-slate-700 dark:text-slate-300 mt-1 leading-relaxed font-bold">{{ $tagihan->keterangan }}</p>
                            </div>
                        @endif
                    </div>
```
- Arti: Kotak rincian biaya (pokok, deposit opsional, denda, total) dan kotak keterangan tambahan bila kolom `keterangan` terisi.
- Fungsi: Harga pokok memakai accessor `nominal_pokok_display` dari `Tagihan.php:62` (yang otomatis menghitung `nominal_total - nominal_denda` untuk invoice lama bertipe full payment multi-bulan). Baris deposit hanya tampil jika `nominal_deposit > 0`.
- Kegunaan: Memberi transparansi komponen tagihan sebelum admin menerima uang tunai dari penyewa.
- Manfaat & Dampak: Menggunakan `nominal_pokok_display` menjaga data historis full payment tidak tampak timpang dengan totalnya, meskipun pada baris 97 terdapat class `border-t-2` yang tumpang tindih dengan `border-2` (keduanya sama-sama 2px).

#### Baris 126-157: Kartu informasi penyewa dan wali
```blade
                    <!-- Detail Penyewa Card -->
                    <div class="admin-card">
                        <h3 class="text-lg font-black text-black dark:text-white uppercase tracking-wider mb-6 border-b-2 border-black dark:border-white pb-4">Informasi Penyewa</h3>
                        
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Nama Penyewa</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">{{ $tagihan->penyewa?->user?->nama ?? '-' }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Kamar & Tipe</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">Kamar {{ $tagihan->penyewa?->kamar?->nomor_kamar ?? '-' }} ({{ ucfirst($tagihan->penyewa?->kamar?->tipe ?? '-') }})</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Email</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">{{ $tagihan->penyewa?->user?->email ?? '-' }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">No. HP</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">{{ $tagihan->penyewa?->user?->no_hp ?? '-' }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Nama Wali</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">{{ $tagihan->penyewa?->nama_wali ?? '-' }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">No. HP Wali</span>
                                <p class="text-sm font-bold text-slate-800 dark:text-slate-100 mt-0.5">{{ $tagihan->penyewa?->no_wali ?? '-' }}</p>
                            </div>
                        </div>
                    </div>
                </div>
```
- Arti: Kartu kedua di panel kiri yang menampilkan identitas penyewa (nama, kamar dan tipe, email, nomor HP) beserta kontak wali.
- Fungsi: Seluruh akses relasi menggunakan `?->` dan fallback `'-'`, lalu `ucfirst()` mengkapitalisasi huruf awal tipe kamar.
- Kegunaan: Memudahkan admin memverifikasi siapa pemilik tagihan dan menghubungi penyewa atau wali saat terjadi tunggakan.
- Manfaat & Dampak: Karena `Tagihan::penyewa()` memakai `->withTrashed()`, data penyewa yang sudah checkout tetap bisa dibaca, sementara jika akun `user`-nya terhapus permanen halaman tetap tidak crash.

#### Baris 159-184: Panel kanan cabang 1 - form konfirmasi pembayaran tunai
```blade
                <!-- Right panel: Aksi Konfirmasi / Detail Pembayaran -->
                <div>
                    @if($tagihan->canBeConfirmedManually())
                        <!-- Form Konfirmasi Cash -->
                        <div class="admin-card bg-amber-100 dark:bg-amber-950/40">
                            <h3 class="text-lg font-black text-black dark:text-white uppercase tracking-wider mb-4 flex items-center gap-2 border-b-2 border-black dark:border-white pb-2">
                                <span class="text-amber-500">💵</span>
                                Konfirmasi Cash
                            </h3>
                            <p class="text-xs text-slate-700 dark:text-slate-300 leading-relaxed mb-6 font-bold">
                                Gunakan form ini jika penyewa membayar sewa kost secara tunai langsung kepada admin.
                            </p>
                            <form action="{{ route('admin.tagihan.konfirmasiCash', $tagihan) }}" method="POST" class="space-y-4">
                                @csrf
                                <div>
                                    <label for="catatan" class="admin-label">Catatan Internal (Opsional)</label>
                                    <textarea id="catatan" name="catatan" class="admin-textarea !h-24" placeholder="Contoh: Pembayaran cash diterima oleh penjaga kost, lunas tanpa denda.">{{ old('catatan') }}</textarea>
                                    @error('catatan')
                                        <span class="text-red-500 text-xs mt-1 block">{{ $message }}</span>
                                    @enderror
                                </div>
                                <button type="submit" class="admin-btn-success w-full mt-2">
                                    Konfirmasi Pembayaran Cash
                                </button>
                            </form>
                        </div>
```
- Arti: Form `POST` berwarna kuning amber untuk mengonfirmasi pembayaran tunai, hanya muncul ketika `$tagihan->canBeConfirmedManually()` bernilai `true`.
- Fungsi: Di `Tagihan.php:209`, `canBeConfirmedManually()` mengecek `in_array($this->computed_status, ['pending', 'terlambat'])`. Form mengirim token `@csrf` dan input opsional `catatan` (mempertahankan `old('catatan')` serta menampilkan `@error('catatan')`) ke `TagihanController::konfirmasiCash()`. Controller juga memvalidasi ulang `canBeConfirmedManually()` di server sebelum menandai lunas.
- Kegunaan: Mencatat pembayaran sewa tunai yang diserahkan langsung kepada admin atau penjaga kos, bukan lewat Midtrans.
- Manfaat & Dampak: Di backend proteksinya sudah berlapis (CSRF + `KonfirmasiCashRequest` + cek ulang status). Namun di sisi UI, `<form>` pada baris 171 tidak memasang atribut `data-confirm` dan tombol submit-nya tidak dinonaktifkan saat dikirim. Satu kali klik tidak sengaja langsung mengeksekusi pelunasan penuh sebesar `nominal_total` tanpa dialog "Apakah Anda yakin?".

#### Baris 185-239: Panel kanan cabang 2 - detail pembayaran lunas dan cetak nota
```blade
                    @elseif($tagihan->computed_status === 'lunas')
                        <!-- Informasi Pembayaran Sukses -->
                        <div class="admin-card bg-emerald-100 dark:bg-emerald-950/40">
                            <h3 class="text-lg font-black text-emerald-800 dark:text-emerald-400 mb-6 flex items-center gap-2 border-b-2 border-black dark:border-white pb-2">
                                <span>✅</span>
                                Pembayaran Lunas
                            </h3>

                            @forelse($tagihan->pembayaran as $p)
                                <div class="space-y-4 text-sm border-t-2 border-black dark:border-white pt-4 mt-4 first:border-t-0 first:pt-0 first:mt-0 font-bold">
                                    <div>
                                        <span class="text-xs text-slate-400 font-bold uppercase">ID Transaksi</span>
                                        <p class="text-sm font-black text-slate-800 dark:text-slate-100 mt-0.5">{{ $p->transaction_id }}</p>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-bold uppercase">Tipe Pembayaran</span>
                                        <p class="text-sm font-black text-slate-800 dark:text-slate-100 uppercase mt-0.5">{{ $p->payment_type ?: '-' }}</p>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-bold uppercase">Jumlah Dibayar</span>
                                        <p class="text-sm font-black text-slate-800 dark:text-slate-100 mt-0.5">Rp {{ number_format($p->nominal, 0, ',', '.') }}</p>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-bold uppercase">Tanggal Bayar</span>
                                        <p class="text-sm font-black text-slate-800 dark:text-slate-100 mt-0.5">{{ $p->tanggal_bayar ? ($p->tanggal_bayar instanceof \Carbon\Carbon ? $p->tanggal_bayar : \Carbon\Carbon::parse($p->tanggal_bayar))->format('d M Y H:i') : '-' }}</p>
                                    </div>
                                    @if($p->payment_type === 'cash')
                                        <div>
                                            <span class="text-xs text-slate-400 font-bold uppercase">Dikonfirmasi Oleh</span>
                                            <p class="text-sm font-black text-slate-800 dark:text-slate-100 mt-0.5">{{ $p->dikonfirmasiOleh->nama ?? 'Admin' }}</p>
                                        </div>
                                    @else
                                        @if($p->bank)
                                            <div>
                                                <span class="text-xs text-slate-400 font-bold uppercase">Bank</span>
                                                <p class="text-sm font-black text-slate-800 dark:text-slate-100 uppercase mt-0.5">{{ $p->bank }}</p>
                                            </div>
                                        @endif
                                        @if($p->va_number)
                                            <div>
                                                <span class="text-xs text-slate-400 font-bold uppercase">VA Number</span>
                                                <p class="text-sm font-black text-slate-800 dark:text-slate-100 mt-0.5">{{ $p->va_number }}</p>
                                            </div>
                                        @endif
                                    @endif
                                    <div class="pt-2">
                                        <a href="{{ route('admin.nota.cetak', $p->id) }}" target="_blank" rel="noopener noreferrer" class="admin-btn-secondary w-full gap-2">
                                            <span>📄</span> Cetak / Download Nota PDF
                                        </a>
                                    </div>
                                </div>
                            @empty
                                <p class="text-sm text-slate-400 italic font-bold">Pembayaran lunas via modifikasi admin.</p>
                            @endforelse
                        </div>
```
- Arti: Jika tagihan sudah `lunas`, kartu hijau ini menampilkan daftar seluruh record `$tagihan->pembayaran` beserta tombol "Cetak / Download Nota PDF" untuk masing-masing pembayaran.
- Fungsi: `tanggal_bayar` dicek defensif apakah sudah berupa instance `Carbon` atau masih string sebelum dipanggil `->format('d M Y H:i')`. Untuk tipe `cash`, ditampilkan nama admin pengonfirmasi (`$p->dikonfirmasiOleh->nama ?? 'Admin'`); untuk metode lain, ditampilkan `bank` dan `va_number` bila ada. Tautan nota mengarah ke `admin.nota.cetak` (`TagihanController::cetakNota()`) yang sebenarnya merender view HTML `nota.cetak` dengan pembuat PDF sisi klien `html2pdf.js`, dibuka di tab baru dengan `rel="noopener noreferrer"`.
- Kegunaan: Menyediakan bukti audit transaksi yang sudah masuk dan akses cetak kuitansi resmi.
- Manfaat & Dampak: Cabang `@empty` menangani kasus tagihan yang statusnya diubah langsung ke `lunas` tanpa baris di tabel `pembayaran`. Atribut `rel="noopener noreferrer"` mencegah tab baru memanipulasi objek `window.opener` halaman admin.

#### Baris 240-253: Panel kanan cabang 3 - status gagal atau kadaluarsa dan penutup
```blade
                    @else
                        <!-- Status Lainnya (Gagal, Kadaluarsa) -->
                        <div class="admin-card bg-red-100 dark:bg-red-950/40">
                            <h3 class="text-lg font-black text-red-800 dark:text-red-400 mb-2 border-b-2 border-black dark:border-white pb-2">Status: {{ ucfirst($tagihan->computed_status) }}</h3>
                            <p class="text-xs text-slate-700 dark:text-slate-300 leading-relaxed font-bold">
                                Tagihan ini sudah kadaluarsa atau gagal diproses oleh sistem payment gateway. Silakan hubungi penyewa untuk melakukan generate tagihan ulang atau konfirmasi pembayaran manual jika diperlukan.
                            </p>
                        </div>
                    @endif
                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Kartu merah untuk status selain `pending`, `terlambat`, dan `lunas` (yaitu `gagal` atau `kadaluarsa`), diikuti penutup seluruh div dan `<x-app-layout>`.
- Fungsi: Mencetak nama status dengan huruf awal kapital dan teks instruksi singkat tanpa form aksi apa pun.
- Kegunaan: Memberi tahu admin bahwa transaksi payment gateway tidak berhasil atau habis masa berlakunya.
- Manfaat & Dampak: Teks di baris 245 menyarankan "atau konfirmasi pembayaran manual jika diperlukan", padahal form konfirmasi tunai disembunyikan pada cabang ini dan `TagihanController::konfirmasiCash()` juga menolak status selain `pending`/`terlambat`. Ketidaksesuaian teks ini bisa membingungkan admin baru.

**Catatan Baris Kritis**
- Baris 171-183: Form konfirmasi pembayaran tunai (`admin.tagihan.konfirmasiCash`) tidak memiliki atribut `data-confirm` maupun proteksi klik ganda di sisi klien. Meskipun aman dari CSRF (`@csrf`) dan dicek ulang di server, klik tidak sengaja langsung melunaskan tagihan.
- Baris 79-89: Timeline eskalasi hanya mengecek `bulan_keterlambatan` tanpa memeriksa apakah status sudah `lunas`, sehingga pesan "Status saat ini: Terlambat ..." tetap tampil pada tagihan lunas yang pernah menunggak.
- Baris 209: Parsing `Carbon::parse()` defensif tetap bisa melempar exception bila `tanggal_bayar` berisi string format rusak, walaupun aman untuk format tanggal normal.
- Baris 245: Kalimat petunjuk menyinggung "konfirmasi pembayaran manual", sementara `canBeConfirmedManually()` melarang konfirmasi manual untuk status `gagal` dan `kadaluarsa`.

---

## `resources/views/admin/pengeluaran/index.blade.php` (187 baris)

**Konteks File**
Halaman utama daftar pengeluaran operasional yang dikembalikan oleh `App\Http\Controllers\Admin\PengeluaranController::index()` lewat `return view('admin.pengeluaran.index', compact('pengeluaran'))`. Variabel `$pengeluaran` berisi paginator 10 data per halaman yang sudah diurutkan dari `tanggal_pengeluaran` terbaru dengan `withQueryString()`. File ini menyediakan filter server-side, tombol ekspor PDF/Excel yang meneruskan filter terpilih, tombol tambah pengeluaran, serta aksi detail, edit, dan hapus per baris.

### Bedah Per Baris / Blok Kode

#### Baris 1-29: Layout, header, dan alert session manual
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Pencatatan Pengeluaran (Arus Kas Keluar)') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
            
            <!-- Notification Alerts -->
            @if(session('success'))
                <div class="p-4 bg-emerald-300 dark:bg-emerald-950 text-black dark:text-white border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                    <div class="flex items-center">
                        <span class="mr-2 font-black">✅</span>
                        <span class="font-black text-sm">{{ session('success') }}</span>
                    </div>
                </div>
            @endif

            @if(session('error'))
                <div class="p-4 bg-red-400 dark:bg-red-950 text-white dark:text-red-200 border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                    <div class="flex items-center">
                        <span class="mr-2 font-black">❌</span>
                        <span class="font-black text-sm">{{ session('error') }}</span>
                    </div>
                </div>
            @endif
```
- Arti: Membuka layout utama dengan judul "Pencatatan Pengeluaran (Arus Kas Keluar)", lalu mengecek session `success` dan `error` untuk menampilkan kotak notifikasi hijau atau merah.
- Fungsi: Dua blok `@if(session(...))` mencetak isi flash message dengan `{{ }}` (otomatis di-escape) langsung di dalam markup halaman, tanpa memakai komponen `<x-flash-message />`.
- Kegunaan: Memberi konfirmasi visual setelah admin menambah, mengubah, atau menghapus data pengeluaran.
- Manfaat & Dampak: Berfungsi persis seperti flash alert biasa, tetapi jika suatu saat tim mengubah gaya alert global di `<x-flash-message />`, blok ini tidak ikut berubah kecuali diedit terpisah.

#### Baris 30-53: Header kartu, filter allowlist, dan tombol ekspor/tambah
```blade
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Daftar Pengeluaran Operasional Kost</h3>
                            <p class="admin-subtitle">Kelola pencatatan arus kas keluar, perbaikan fasilitas, utilitas, dan lainnya.</p>
                        </div>
                        <div class="flex flex-wrap gap-2">
                            @php
                                $filterParams = request()->only(['search', 'kategori', 'tanggal_mulai', 'tanggal_selesai']);
                            @endphp
                            <a href="{{ route('admin.pengeluaran.exportPdf', $filterParams) }}" class="admin-btn-danger">
                                📄 Export PDF
                            </a>
                            <a href="{{ route('admin.pengeluaran.exportExcel', $filterParams) }}" class="admin-btn-success">
                                📊 Export Excel
                            </a>
                            <a href="{{ route('admin.pengeluaran.create') }}" class="admin-btn-primary">
                                <span class="text-sm">+</span> Tambah Pengeluaran
                            </a>
                        </div>
                    </div>
```
- Arti: Menampilkan judul bagian di kiri dan tiga tombol aksi di kanan (Export PDF, Export Excel, dan Tambah Pengeluaran).
- Fungsi: Blok `@php` menyusun `$filterParams` memakai `request()->only(['search', 'kategori', 'tanggal_mulai', 'tanggal_selesai'])`, lalu memasukkannya sebagai query string ke route `admin.pengeluaran.exportPdf` dan `admin.pengeluaran.exportExcel`.
- Kegunaan: Menjaga hasil unduhan PDF dan Excel tetap mengikuti filter yang sedang aktif di tabel tanpa membawa parameter liar seperti `page`.
- Manfaat & Dampak: Pendekatan allowlist `only()` ini lebih rapi dibandingkan `request()->all()` di halaman laporan karena mencegah kebocoran parameter tak terpakai ke URL ekspor.

#### Baris 55-91: Form filter server-side (4 kriteria)
```blade
                    <!-- Filter Bar (Server-side) -->
                    <form method="GET" action="{{ route('admin.pengeluaran.index') }}" class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none mb-8 flex flex-wrap gap-4 items-end shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                        <div class="flex-1 min-w-[200px]">
                            <label for="search" class="admin-label">Cari Pengeluaran</label>
                            <input type="text" id="search" name="search" class="admin-input !py-1.5" placeholder="Cari nama pengeluaran..." value="{{ request('search') }}">
                        </div>

                        <div class="min-w-[150px]">
                            <label for="kategori" class="admin-label">Kategori</label>
                            <select id="kategori" name="kategori" class="admin-select !py-1.5">
                                <option value="">Semua Kategori</option>
                                <option value="maintenance" {{ request('kategori') == 'maintenance' ? 'selected' : '' }}>Maintenance</option>
                                <option value="utilitas" {{ request('kategori') == 'utilitas' ? 'selected' : '' }}>Utilitas</option>
                                <option value="operasional" {{ request('kategori') == 'operasional' ? 'selected' : '' }}>Operasional</option>
                                <option value="lainnya" {{ request('kategori') == 'lainnya' ? 'selected' : '' }}>Lainnya</option>
                            </select>
                        </div>

                        <div class="min-w-[150px]">
                            <label for="tanggal_mulai" class="admin-label">Tanggal Mulai</label>
                            <input type="date" id="tanggal_mulai" name="tanggal_mulai" class="admin-input !py-1.5" value="{{ request('tanggal_mulai') }}">
                        </div>

                        <div class="min-w-[150px]">
                            <label for="tanggal_selesai" class="admin-label">Tanggal Selesai</label>
                            <input type="date" id="tanggal_selesai" name="tanggal_selesai" class="admin-input !py-1.5" value="{{ request('tanggal_selesai') }}">
                        </div>

                        <div class="flex gap-2">
                            <button type="submit" class="admin-btn-primary !py-2 !px-4">
                                Filter
                            </button>
                            <a href="{{ route('admin.pengeluaran.index') }}" class="admin-btn-secondary !py-2 !px-4">
                                Reset
                            </a>
                        </div>
                    </form>
```
- Arti: Form `GET` berisi input pencarian teks, dropdown kategori (`maintenance`, `utilitas`, `operasional`, `lainnya`), rentang `tanggal_mulai` sampai `tanggal_selesai`, serta tombol Filter dan Reset.
- Fungsi: Setiap input memulihkan nilainya dari helper `request(...)` sehingga pilihan filter tetap tampak setelah halaman dimuat ulang. Dropdown kategori membandingkan `request('kategori')` dengan operator `==`.
- Kegunaan: Membantu admin menyaring arus kas keluar berdasarkan kata kunci, jenis biaya, atau rentang tanggal tertentu sebelum mengecek tabel atau mengekspor.
- Manfaat & Dampak: Keempat nama field ini cocok persis dengan daftar `only()` di baris 41. Kalau ada kategori baru di database atau `_form.blade.php`, daftar `<option>` di baris 66-69 dan `match` badge di baris 121 perlu ikut diperbarui karena keduanya masih ditulis manual.

#### Baris 93-106: Header tabel 7 kolom
```blade
                    <!-- Table -->
                    <div class="admin-table-container">
                        <table class="admin-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th class="admin-table-th">Tanggal</th>
                                    <th class="admin-table-th">Nama Pengeluaran</th>
                                    <th class="admin-table-th">Kategori</th>
                                    <th class="admin-table-th text-right">Nominal</th>
                                    <th class="admin-table-th">Nota</th>
                                    <th class="admin-table-th">Keterangan</th>
                                    <th class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
```
- Arti: Membuka kontainer tabel dan 7 kolom header dengan kolom `Nominal` rata kanan (`text-right`).
- Fungsi: Menyiapkan struktur kolom agar sel angka nominal sejajar ke kanan sehingga mudah dibandingkan secara vertikal.
- Kegunaan: Menampilkan tabel ringkas seluruh transaksi pengeluaran.
- Manfaat & Dampak: Jumlah 7 kolom ini harus selaras dengan `colspan="7"` pada baris `@empty` (baris 171).

#### Baris 107-149: Loop baris data pengeluaran (kolom 1 sampai 6)
```blade
                            <tbody class="admin-table-tbody">
                                @forelse($pengeluaran as $p)
                                    <tr class="admin-table-tr">
                                        <!-- Tanggal -->
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                            {{ $p->tanggal_pengeluaran->format('d M Y') }}
                                        </td>
                                        <!-- Nama -->
                                        <td class="admin-table-td font-bold text-slate-800 dark:text-slate-100">
                                            {{ $p->nama_pengeluaran }}
                                        </td>
                                        <!-- Kategori -->
                                        <td class="admin-table-td">
                                            @php
                                                $badgeClass = match($p->kategori) {
                                                    'maintenance' => 'admin-badge-warning',
                                                    'utilitas' => 'admin-badge-info',
                                                    'operasional' => 'admin-badge-success',
                                                    default => 'admin-badge-neutral',
                                                };
                                            @endphp
                                            <span class="admin-badge {{ $badgeClass }}">
                                                {{ strtoupper($p->kategori) }}
                                            </span>
                                        </td>
                                        <!-- Nominal -->
                                        <td class="admin-table-td text-right font-extrabold text-slate-800 dark:text-slate-100">
                                            Rp {{ number_format($p->nominal, 0, ',', '.') }}
                                        </td>
                                        <!-- Nota -->
                                        <td class="admin-table-td">
                                            @if($p->bukti_nota)
                                                <a href="{{ asset('storage/' . $p->bukti_nota) }}" target="_blank" rel="noopener noreferrer" class="text-blue-600 dark:text-blue-400 hover:underline inline-flex items-center gap-1 font-semibold text-xs">
                                                    🖼️ Lihat Nota
                                                </a>
                                            @else
                                                <span class="text-slate-400 dark:text-slate-500 italic text-xs">Tidak ada</span>
                                            @endif
                                        </td>
                                        <!-- Keterangan -->
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 text-xs truncate max-w-[200px]" title="{{ $p->keterangan }}">
                                            {{ $p->keterangan ?: '-' }}
                                        </td>
```
- Arti: Merender 6 kolom data pertama untuk setiap pengeluaran: tanggal, nama, badge kategori, nominal Rupiah, tautan bukti nota, dan cuplikan keterangan.
- Fungsi: `tanggal_pengeluaran->format('d M Y')` memformat instance Carbon secara langsung. Ekspresi `match` PHP 8 memetakan kategori ke class warna badge. Bila `bukti_nota` ada, dibuat tautan ke `asset('storage/' . $p->bukti_nota)` di tab baru (`rel="noopener noreferrer"`). Keterangan dipotong dengan `truncate max-w-[200px]` dan teks penuhnya ditaruh di atribut `title="{{ $p->keterangan }}"` (escape satu kali oleh `{{ }}`).
- Kegunaan: Memperlihatkan data pengeluaran beserta akses cepat melihat foto struk tanpa harus membuka halaman detail.
- Manfaat & Dampak: Baris 112 memanggil `->format()` tanpa pengecekan null (mengandalkan kolom `tanggal_pengeluaran` yang wajib diisi). Tautan `asset('storage/...')` bergantung pada symlink `php artisan storage:link`; jika symlink belum dibuat, file nota akan mengembalikan 404.

#### Baris 150-187: Kolom aksi (detail, edit, hapus), state kosong, dan paginasi
```blade
                                        <!-- Aksi -->
                                        <td class="admin-table-td">
                                            <div class="flex items-center gap-2">
                                                <a href="{{ route('admin.pengeluaran.show', $p->id) }}" class="inline-flex items-center px-2 py-1 bg-slate-200 hover:bg-slate-300 dark:bg-slate-700 dark:text-slate-100 dark:hover:bg-slate-600 text-black border-2 border-black dark:border-white rounded-none font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_rgba(0,0,0,1)] dark:shadow-[1.5px_1.5px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] hover:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] active:translate-y-0 active:shadow-[1px_1px_0px_0px_rgba(0,0,0,1)] transition-all cursor-pointer">
                                                    Detail
                                                </a>
                                                <a href="{{ route('admin.pengeluaran.edit', $p->id) }}" class="inline-flex items-center px-2 py-1 bg-cyan-300 hover:bg-cyan-400 text-black border-2 border-black dark:border-white rounded-none font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_rgba(0,0,0,1)] dark:shadow-[1.5px_1.5px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] hover:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] active:translate-y-0 active:shadow-[1px_1px_0px_0px_rgba(0,0,0,1)] transition-all cursor-pointer">
                                                    Edit
                                                </a>
                                                <form action="{{ route('admin.pengeluaran.destroy', $p->id) }}" method="POST" class="inline" data-confirm="Apakah Anda yakin ingin menghapus pencatatan pengeluaran ini?" data-title="Hapus Pengeluaran" data-confirm-danger="true">
                                                    @csrf
                                                    @method('DELETE')
                                                    <button type="submit" class="inline-flex items-center px-2 py-1 bg-red-400 hover:bg-red-500 text-white border-2 border-black dark:border-white rounded-none font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_rgba(0,0,0,1)] dark:shadow-[1.5px_1.5px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] hover:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] active:translate-y-0 active:shadow-[1px_1px_0px_0px_rgba(0,0,0,1)] transition-all cursor-pointer">
                                                        Hapus
                                                    </button>
                                                </form>
                                            </div>
                                        </td>
                                    </tr>
                                @empty
                                    <tr>
                                        <td colspan="7" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada data pengeluaran kost.</td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>

                    <!-- Pagination -->
                    <div class="mt-6">
                        {{ $pengeluaran->links('vendor.pagination.neo-brutalist') }}
                    </div>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Tiga aksi per baris (tautan Detail, tautan Edit, dan form DELETE Hapus), baris kosong jika data nihil, lalu paginasi `vendor.pagination.neo-brutalist`.
- Fungsi: Form hapus memakai `method="POST"` dengan `@csrf` dan spoofing `@method('DELETE')`. Atribut `data-confirm`, `data-title`, dan `data-confirm-danger="true"` dicegat oleh listener global di `resources/views/layouts/app.blade.php:384` untuk membuka modal `window.brutalistConfirm` sebelum submit benar-benar dikirim.
- Kegunaan: Memberi alur CRUD lengkap dari satu tabel sekaligus mencegah penghapusan catatan keuangan karena salah klik.
- Manfaat & Dampak: Jika atribut `data-confirm` dihapus, tombol Hapus langsung mengirim request `DELETE` permanen ke server tanpa konfirmasi.

**Catatan Baris Kritis**
- Baris 41: Allowlist `request()->only(['search', 'kategori', 'tanggal_mulai', 'tanggal_selesai'])` menjaga URL ekspor PDF/Excel tetap bersih dan terbatasi pada 4 filter yang valid.
- Baris 112: `$p->tanggal_pengeluaran->format('d M Y')` tidak memakai operator nullsafe; akan melempar error jika ada record legacy dengan `tanggal_pengeluaran` bernilai `null`.
- Baris 139: Bukti nota dibuka dari disk publik `storage/`; siapa pun yang tahu URL file bisa membukanya tanpa login admin.
- Baris 159-161: Form hapus sudah lengkap (`@csrf`, `@method('DELETE')`, `data-confirm`, `data-confirm-danger="true"`).

---

## `resources/views/admin/pengeluaran/create.blade.php` (51 baris)

**Konteks File**
Halaman tambah pengeluaran baru yang dikembalikan oleh `App\Http\Controllers\Admin\PengeluaranController::create()` lewat `return view('admin.pengeluaran.create')` tanpa variabel tambahan. File ini hanya berperan sebagai cangkang form: menampilkan ringkasan error global, membungkus tag `<form>` multipart ke `admin.pengeluaran.store`, dan meng-include partial `admin.pengeluaran._form`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Layout, header, dan subheader kartu
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Tambah Pengeluaran Baru') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">
                    
                    <div class="mb-8 flex justify-between items-center border-b-2 border-black dark:border-white pb-4">
                        <div>
                            <h3 class="text-lg font-black text-black dark:text-white uppercase tracking-wider">Form Catat Pengeluaran</h3>
                            <p class="admin-subtitle">Masukkan detail pengeluaran operasional atau maintenance untuk pembukuan kas.</p>
                        </div>
                        <a href="{{ route('admin.pengeluaran.index') }}" class="admin-btn-secondary !py-1 px-3 !text-xs">&larr; Kembali</a>
                    </div>
```
- Arti: Layout utama dengan lebar kartu lebih ramping (`max-w-4xl`), judul "Form Catat Pengeluaran", dan tautan kembali ke daftar pengeluaran.
- Fungsi: Merender wadah form yang fokus di tengah layar agar input tidak terlalu melebar di monitor besar.
- Kegunaan: Memberi navigasi dan identitas halaman input arus kas keluar.
- Manfaat & Dampak: Pembatasan `max-w-4xl` membuat grid 2 kolom di dalam `_form.blade.php` tetap nyaman dibaca.

#### Baris 21-31: Blok ringkasan error validasi global
```blade
                    <!-- Display Global Validation Errors -->
                    @if ($errors->any())
                        <div class="mb-6 p-4 bg-red-500 text-white border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                            <div class="font-black text-sm mb-2 uppercase tracking-wider">Terjadi kesalahan input:</div>
                            <ul class="list-disc pl-5 text-xs space-y-1 font-bold">
                                @foreach ($errors->all() as $error)
                                    <li>{{ $error }}</li>
                                @endforeach
                            </ul>
                        </div>
                    @endif
```
- Arti: Kotak merah yang muncul di atas form apabila ada minimal satu kegagalan validasi dari `StorePengeluaranRequest`.
- Fungsi: Mengecek `$errors->any()` lalu meloop `$errors->all()` sebagai daftar `<li>` dengan `{{ $error }}`.
- Kegunaan: Memudahkan admin melihat semua kesalahan input sekaligus tanpa harus mencari field satu per satu (karena tiap field di `_form.blade.php` juga punya `@error(...)` sendiri).
- Manfaat & Dampak: Di file ini kotak error tidak memakai varian dark mode (`bg-red-500 text-white`), sedikit berbeda dengan `edit.blade.php` baris 23 yang menambahkan `dark:bg-red-950`.

#### Baris 33-51: Form submit multipart, include partial, dan tombol aksi
```blade
                    <form action="{{ route('admin.pengeluaran.store') }}" method="POST" enctype="multipart/form-data" class="space-y-6">
                        @include('admin.pengeluaran._form')

                        <!-- Action Buttons -->
                        <div class="flex justify-end gap-4 mt-8">
                            <a href="{{ route('admin.pengeluaran.index') }}" class="admin-btn-secondary">
                                Batal
                            </a>
                            <button type="submit" class="admin-btn-primary">
                                Simpan Pengeluaran
                            </button>
                        </div>
                    </form>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Form `POST` menuju `admin.pengeluaran.store` dengan `enctype="multipart/form-data"`, menyertakan isi field dari `_form.blade.php`, lalu tombol Batal dan Simpan.
- Fungsi: Atribut `enctype="multipart/form-data"` memberi tahu browser agar mengirim file biner `bukti_nota` bersama field teks. Direktif `@csrf` berada di baris 1 `admin/pengeluaran/_form.blade.php`.
- Kegunaan: Mengirim data pengeluaran baru beserta foto nota ke `PengeluaranController::store()`.
- Manfaat & Dampak: Jika `enctype="multipart/form-data"` dihapus, browser hanya mengirim nama file sebagai string sehingga `$request->hasFile('bukti_nota')` selalu bernilai `false`.

**Catatan Baris Kritis**
- Baris 33-34: `enctype="multipart/form-data"` wajib ada agar unggah `bukti_nota` berjalan, dan `@csrf` bergantung sepenuhnya pada partial `admin.pengeluaran._form` (jangan menghapus `@csrf` dari partial tanpa memindahkannya ke `create` dan `edit`).

---

## `resources/views/admin/pengeluaran/edit.blade.php` (52 baris)

**Konteks File**
Halaman ubah data pengeluaran yang dirender oleh `App\Http\Controllers\Admin\PengeluaranController::edit(Pengeluaran $pengeluaran)` lewat `return view('admin.pengeluaran.edit', compact('pengeluaran'))`. Strukturnya hampir identik dengan `create.blade.php`, hanya berbeda pada route tujuan (`admin.pengeluaran.update`), spoofing `@method('PUT')`, passing variabel `$pengeluaran` ke partial `_form`, dan kelas dark mode pada kotak error.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Layout, header, dan subheader kartu
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Edit Pencatatan Pengeluaran') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">
                    
                    <div class="mb-8 flex justify-between items-center border-b-2 border-black dark:border-white pb-4">
                        <div>
                            <h3 class="text-lg font-black text-black dark:text-white uppercase tracking-wider">Form Edit Pengeluaran</h3>
                            <p class="admin-subtitle">Perbarui detail pengeluaran operasional atau maintenance untuk pembukuan kas.</p>
                        </div>
                        <a href="{{ route('admin.pengeluaran.index') }}" class="admin-btn-secondary !py-1 px-3 !text-xs">&larr; Kembali</a>
                    </div>
```
- Arti: Wadah layout `max-w-4xl` dengan judul "Edit Pencatatan Pengeluaran" dan tautan kembali ke indeks pengeluaran.
- Fungsi: Menyediakan kerangka halaman edit yang seragam dengan `create.blade.php`.
- Kegunaan: Memberi tahu admin bahwa ia sedang mengubah record lama, bukan membuat catatan baru.
- Manfaat & Dampak: Konsistensi tata letak mengurangi kebingungan saat admin berpindah antara alur tambah dan ubah.

#### Baris 21-31: Blok error validasi global (dengan `dark:bg-red-950`)
```blade
                    <!-- Display Global Validation Errors (Perbaikan typo bg-red-955 -> bg-red-950) -->
                    @if ($errors->any())
                        <div class="mb-6 p-4 bg-red-500 dark:bg-red-950 text-white border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                            <div class="font-black text-sm mb-2 uppercase tracking-wider">Terjadi kesalahan input:</div>
                            <ul class="list-disc pl-5 text-xs space-y-1 font-bold">
                                @foreach ($errors->all() as $error)
                                    <li>{{ $error }}</li>
                                @endforeach
                            </ul>
                        </div>
                    @endif
```
- Arti: Daftar error validasi global dari `UpdatePengeluaranRequest`, sudah dilengkapi `dark:bg-red-950` untuk mode gelap (komentar mencatat perbaikan typo `bg-red-955`).
- Fungsi: Merender semua pesan gagal validasi sebagai `<ul>` bila `$errors->any()` bernilai `true`.
- Kegunaan: Menampilkan kesalahan input sekaligus saat admin gagal memperbarui pengeluaran.
- Manfaat & Dampak: Warna `dark:bg-red-950` membuat kotak error tidak terlalu menyilaukan pada tema gelap dibandingkan `create.blade.php`.

#### Baris 33-52: Form PUT multipart, include partial dengan `$pengeluaran`, dan tombol aksi
```blade
                    <form action="{{ route('admin.pengeluaran.update', $pengeluaran->id) }}" method="POST" enctype="multipart/form-data" class="space-y-6">
                        @method('PUT')
                        @include('admin.pengeluaran._form', ['pengeluaran' => $pengeluaran])

                        <!-- Action Buttons -->
                        <div class="flex justify-end gap-4 mt-8">
                            <a href="{{ route('admin.pengeluaran.index') }}" class="admin-btn-secondary">
                                Batal
                            </a>
                            <button type="submit" class="admin-btn-primary">
                                Perbarui Pengeluaran
                            </button>
                        </div>
                    </form>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Form `POST` dengan spoofing `@method('PUT')` menuju `admin.pengeluaran.update`, meneruskan model `$pengeluaran` ke partial `_form`, serta tombol Batal dan "Perbarui Pengeluaran".
- Fungsi: Laravel membaca input tersembunyi `_method=PUT` untuk mengarahkan request ke `PengeluaranController::update()`. Partial `_form` menerima `$pengeluaran` secara eksplisit untuk mengisi nilai default tiap input dan menampilkan thumbnail `bukti_nota` lama. Token `@csrf` ikut dirender dari baris 1 `_form`.
- Kegunaan: Memperbarui detail pengeluaran yang sudah tersimpan termasuk mengganti foto bukti nota jika admin mengunggah file baru.
- Manfaat & Dampak: Jika `@method('PUT')` dihapus, Laravel akan mengembalikan error 405 Method Not Allowed karena `Route::resource('pengeluaran', ...)` menerima `PUT`/`PATCH` untuk endpoint update.

**Catatan Baris Kritis**
- Baris 33-35: Menggabungkan `enctype="multipart/form-data"`, `@method('PUT')`, dan `@csrf` (dari dalam `_form`). Menghapus salah satunya akan mematahkan unggah file, routing update (405), atau validasi CSRF (419).

---

## `resources/views/admin/pengeluaran/show.blade.php` (121 baris)

**Konteks File**
Halaman detail satu transaksi pengeluaran yang dikembalikan oleh `App\Http\Controllers\Admin\PengeluaranController::show(Pengeluaran $pengeluaran)` lewat `return view('admin.pengeluaran.show', compact('pengeluaran'))`. Halaman ini menampilkan pratinjau foto bukti nota di kolom kiri, rincian transaksi di kolom kanan, blok keterangan penuh di bawahnya (memakai `{!! nl2br(e(...)) !!}`), serta tombol hapus, kembali, dan edit di bagian footer.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Layout, header, dan judul kartu
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Detail Pencatatan Pengeluaran') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header -->
                    <div class="flex justify-between items-center mb-8 border-b-2 border-black dark:border-white pb-4">
                        <div>
                            <h3 class="text-lg font-black text-black dark:text-white uppercase tracking-wider">Detail Pengeluaran Operasional</h3>
                            <p class="admin-subtitle">Rincian pencatatan kas keluar untuk operasional, maintenance, atau utilitas kost.</p>
                        </div>
                        <a href="{{ route('admin.pengeluaran.index') }}" class="admin-btn-secondary !py-1 px-3 !text-xs">&larr; Kembali ke Daftar</a>
                    </div>
```
- Arti: Wadah layout `max-w-4xl` dengan judul halaman, subheader kartu, dan tautan kembali ke `admin.pengeluaran.index`.
- Fungsi: Membentuk kepala halaman detail pengeluaran yang sejajar dengan `create` dan `edit`.
- Kegunaan: Memberi orientasi halaman dan jalan pintas kembali ke tabel daftar.
- Manfaat & Dampak: Tidak ada logika kondisional di sini; seluruh teks statis.

#### Baris 22-41: Kolom kiri - pratinjau bukti nota atau placeholder kosong
```blade
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                        <!-- Left: Bukti Nota -->
                        <div>
                            <h4 class="font-black text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">Bukti Nota / Kuitansi</h4>
                            @if($pengeluaran->bukti_nota)
                                <div class="relative group rounded-none overflow-hidden border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)] bg-slate-50 dark:bg-slate-900">
                                    <img src="{{ asset('storage/' . $pengeluaran->bukti_nota) }}" alt="Bukti Nota {{ $pengeluaran->nama_pengeluaran }}" class="w-full h-72 object-cover transition-transform duration-300">
                                    <div class="absolute inset-0 flex items-center justify-center bg-slate-900/40 opacity-0 group-hover:opacity-100 transition-opacity">
                                        <a href="{{ asset('storage/' . $pengeluaran->bukti_nota) }}" target="_blank" rel="noopener noreferrer" class="admin-btn-secondary !py-2 !px-4">
                                            Buka Gambar Penuh
                                        </a>
                                    </div>
                                </div>
                            @else
                                <div class="w-full h-72 rounded-none border-4 border-dashed border-slate-300 dark:border-slate-700 flex flex-col items-center justify-center p-6 text-slate-400 dark:text-slate-500">
                                    <span class="text-4xl mb-2">🧾</span>
                                    <p class="text-xs font-bold uppercase tracking-wider">Tidak ada bukti nota</p>
                                </div>
                            @endif
                        </div>
```
- Arti: Menampilkan foto kuitansi setinggi `h-72` dengan overlay tombol "Buka Gambar Penuh" saat kursor diarahkan (`group-hover:opacity-100`), atau kotak garis putus-putus jika `bukti_nota` kosong.
- Fungsi: Mengecek `$pengeluaran->bukti_nota`. Tag `<img>` memuat gambar dari `asset('storage/' . $pengeluaran->bukti_nota)` dengan `alt` berisi nama pengeluaran yang di-escape, dan tautan overlay membuka file asli di tab baru memakai `rel="noopener noreferrer"`.
- Kegunaan: Memeriksa keabsahan struk fisik belanja atau perbaikan langsung dari halaman detail.
- Manfaat & Dampak: Di perangkat sentuh (HP), overlay berbasis `group-hover` baru muncul saat gambar diketuk, sementara `object-cover` bisa memotong pinggir struk yang tinggi sehingga tombol "Buka Gambar Penuh" tetap dibutuhkan untuk membaca angka kecil.

#### Baris 43-87: Kolom kanan - kotak informasi transaksi
```blade
                        <!-- Right: Rincian Pengeluaran -->
                        <div class="space-y-6">
                            <div>
                                <h4 class="font-black text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">Informasi Transaksi</h4>
                                <div class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none space-y-4 shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                                    
                                    <div class="flex justify-between items-start text-sm">
                                        <span class="text-slate-500 dark:text-slate-400 font-extrabold uppercase text-xs shrink-0">Nama Pengeluaran</span>
                                        <span class="font-black text-slate-800 dark:text-slate-100 text-right ml-4">{{ $pengeluaran->nama_pengeluaran }}</span>
                                    </div>
                                    
                                    <div class="flex justify-between items-center text-sm border-t-2 border-black dark:border-white pt-3">
                                        <span class="text-slate-500 dark:text-slate-400 font-extrabold uppercase text-xs">Kategori</span>
                                        <div>
                                            @php
                                                $badgeClass = match($pengeluaran->kategori) {
                                                    'maintenance' => 'admin-badge-warning',
                                                    'utilitas' => 'admin-badge-info',
                                                    'operasional' => 'admin-badge-success',
                                                    default => 'admin-badge-neutral',
                                                };
                                            @endphp
                                            <span class="admin-badge {{ $badgeClass }}">
                                                {{ strtoupper($pengeluaran->kategori) }}
                                            </span>
                                        </div>
                                    </div>

                                    <div class="flex justify-between items-center text-sm border-t-2 border-black dark:border-white pt-3">
                                        <span class="text-slate-500 dark:text-slate-400 font-extrabold uppercase text-xs">Tanggal Transaksi</span>
                                        <span class="font-black text-slate-800 dark:text-slate-100">
                                            {{ $pengeluaran->tanggal_pengeluaran->format('d F Y') }}
                                        </span>
                                    </div>

                                    <div class="flex justify-between items-center text-sm border-t-2 border-black dark:border-white pt-3">
                                        <span class="text-slate-500 dark:text-slate-400 font-extrabold uppercase text-xs">Nominal Transaksi</span>
                                        <span class="font-black text-lg text-slate-900 dark:text-white">
                                            Rp {{ number_format($pengeluaran->nominal, 0, ',', '.') }}
                                        </span>
                                    </div>

                                </div>
                            </div>
                        </div>
```
- Arti: Menampilkan empat baris ringkasan: nama pengeluaran, badge kategori, tanggal transaksi lengkap (`d F Y`), dan nominal transaksi.
- Fungsi: Ekspresi `match` mengulang pemetaan badge kategori yang sama seperti di `pengeluaran/index.blade.php`. `format('d F Y')` menampilkan nama bulan penuh dalam bahasa Inggris bawaan PHP Carbon (bukan `translatedFormat`).
- Kegunaan: Menyajikan metadata utama pengeluaran secara berdampingan dengan foto bukti nota.
- Manfaat & Dampak: Karena logika `match` diduplikasi di `index.blade.php`, `show.blade.php`, dan `laporan/index.blade.php`, idealnya suatu saat dipindah ke accessor model `Pengeluaran` agar cukup dirawat di satu tempat.

#### Baris 89-96: Blok keterangan tambahan dengan `{!! nl2br(e(...)) !!}`
```blade
                        <!-- Keterangan Tambahan -->
                        <div class="md:col-span-2">
                            <h4 class="font-black text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">Keterangan Tambahan</h4>
                            <div class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none text-sm text-slate-700 dark:text-slate-300 leading-relaxed min-h-[80px] shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)] font-bold">
                                {!! nl2br(e($pengeluaran->keterangan)) ?: '<span class="text-slate-400 dark:text-slate-500 italic font-semibold">Tidak ada keterangan tambahan yang dicantumkan.</span>' !!}
                            </div>
                        </div>
                    </div>
```
- Arti: Kotak lebar penuh (`md:col-span-2`) yang menampilkan teks keterangan multibaris, atau kalimat miring abu-abu jika kosong.
- Fungsi: Blade `{!! !!}` mencetak HTML mentah. Namun di sini helper `e($pengeluaran->keterangan)` dijalankan lebih dulu untuk mengubah karakter HTML berbahaya (`<`, `>`, `"`, `'`, `&`) menjadi entitas, baru kemudian `nl2br()` mengubah baris baru menjadi `<br />`. Jika hasilnya string kosong (falsy), operator `?:` mengembalikan `<span>` statis.
- Kegunaan: Menjaga paragraf atau daftar poin yang diketik admin di textarea tetap turun baris saat dibaca ulang.
- Manfaat & Dampak: Urutan `nl2br(e(...))` aman dari XSS selama `e()` tetap berada di dalam `nl2br()`. Jangan sampai dibalik atau `e()` dilepas, karena `{!! !!}` tidak melakukan auto-escape. Alternatif lain yang lebih aman secara bawaan adalah `class="whitespace-pre-line"` dengan `{{ }}` seperti di `keluhan/show.blade.php`.

#### Baris 98-121: Tombol aksi footer (hapus, kembali, edit) dan penutup
```blade
                    <!-- Footer Action Buttons -->
                    <div class="flex justify-between items-center mt-10 pt-6 border-t-2 border-black dark:border-white">
                        <form action="{{ route('admin.pengeluaran.destroy', $pengeluaran->id) }}" method="POST" data-confirm="Apakah Anda yakin ingin menghapus pencatatan pengeluaran ini secara permanen?" data-title="Hapus Pengeluaran" data-confirm-danger="true">
                            @csrf
                            @method('DELETE')
                            <button type="submit" class="admin-btn-danger">
                                Hapus Catatan
                            </button>
                        </form>
                        <div class="flex gap-3">
                            <a href="{{ route('admin.pengeluaran.index') }}" class="admin-btn-secondary">
                                Kembali
                            </a>
                            <a href="{{ route('admin.pengeluaran.edit', $pengeluaran->id) }}" class="admin-btn-primary">
                                Edit Pengeluaran
                            </a>
                        </div>
                    </div>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Baris tombol bawah dengan form hapus permanen di sisi kiri serta tautan Kembali dan Edit di sisi kanan.
- Fungsi: Form hapus dilengkapi `@csrf`, `@method('DELETE')`, `data-confirm`, `data-title`, dan `data-confirm-danger="true"` yang memicu modal konfirmasi dari `layouts/app.blade.php`.
- Kegunaan: Memungkinkan admin langsung mengedit atau menghapus catatan setelah selesai memeriksa detail dan foto notanya.
- Manfaat & Dampak: Menaruh tombol Hapus terpisah jauh di kiri (via `justify-between`) mengurangi risiko salah pencet saat admin hendak menekan Kembali atau Edit.

**Catatan Baris Kritis**
- Baris 93: Pemakaian `{!! nl2br(e($pengeluaran->keterangan)) ... !!}` aman dari XSS karena `e()` dipanggil sebelum `nl2br()` dan fallback-nya string statis; tetap sensitif jika ada refactor yang tidak sengaja melepas `e()`.
- Baris 74: `$pengeluaran->tanggal_pengeluaran->format('d F Y')` tidak memiliki guard nullsafe.
- Baris 100-102: Form penghapusan permanen sudah dilindungi `@csrf`, `@method('DELETE')`, dan `data-confirm`.

---

## `resources/views/admin/pengeluaran/_form.blade.php` (113 baris)

**Konteks File**
Partial form yang dipakai bersama oleh `admin/pengeluaran/create.blade.php` (tanpa `$pengeluaran`) dan `admin/pengeluaran/edit.blade.php` (dengan `['pengeluaran' => $pengeluaran]`). File ini memuat `@csrf` plus enam field input: nama pengeluaran, kategori, nominal (dengan pola input ganda untuk pemformat `.rupiah-input`), tanggal pengeluaran, unggah foto bukti nota, dan keterangan tambahan.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Token CSRF dan input nama pengeluaran
```blade
@csrf

<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
    <!-- Nama Pengeluaran -->
    <div class="md:col-span-2">
        <label for="nama_pengeluaran" class="admin-label">Nama Pengeluaran <span class="text-red-500">*</span></label>
        <input id="nama_pengeluaran" 
               name="nama_pengeluaran" 
               type="text" 
               class="admin-input @error('nama_pengeluaran') !border-red-500 @enderror" 
               value="{{ old('nama_pengeluaran', $pengeluaran->nama_pengeluaran ?? '') }}" 
               placeholder="Contoh: Perbaikan Pintu Kamar 102, Pembayaran Listrik" 
               required 
               autofocus />
        @error('nama_pengeluaran')
            <p class="text-xs text-red-500 font-bold mt-1">{{ $message }}</p>
        @enderror
    </div>
```
- Arti: Menyisipkan token CSRF, membuka grid 2 kolom, lalu merender field teks `nama_pengeluaran` selebar penuh (`md:col-span-2`) yang wajib diisi dan otomatis fokus.
- Fungsi: `old('nama_pengeluaran', $pengeluaran->nama_pengeluaran ?? '')` memprioritaskan input lama setelah error validasi, lalu nilai model saat mode edit, lalu string kosong saat mode create. Direktif `@error` memberi border merah dan pesan kesalahan tepat di bawah input.
- Kegunaan: Menangkap judul ringkas pengeluaran seperti pembelian token listrik atau perbaikan pintu.
- Manfaat & Dampak: Menaruh `@csrf` di baris 1 partial membuat `create` dan `edit` tidak perlu mengulangnya, tetapi kalau partial ini pernah dipakai di luar `<form>` maka token ikut tercetak.

#### Baris 20-42: Dropdown kategori dengan fallback default
```blade
    <!-- Kategori -->
    <div>
        <label for="kategori" class="admin-label">Kategori <span class="text-red-500">*</span></label>
        <select id="kategori" name="kategori" class="admin-select @error('kategori') !border-red-500 @enderror" required>
            <option value="" disabled {{ old('kategori', $pengeluaran->kategori ?? '') == '' ? 'selected' : '' }}>-- Pilih Kategori --</option>
            @php
                $categoryOptions = $categories ?? [
                    'maintenance' => 'Maintenance',
                    'utilitas' => 'Utilitas',
                    'operasional' => 'Operasional',
                    'lainnya' => 'Lainnya'
                ];
            @endphp
            @foreach($categoryOptions as $key => $label)
                <option value="{{ $key }}" {{ old('kategori', $pengeluaran->kategori ?? '') == $key ? 'selected' : '' }}>
                    {{ $label }}
                </option>
            @endforeach
        </select>
        @error('kategori')
            <p class="text-xs text-red-500 font-bold mt-1">{{ $message }}</p>
        @enderror
    </div>
```
- Arti: Dropdown kategori wajib pilih dengan placeholder disabled "-- Pilih Kategori --" dan 4 opsi bawaan.
- Fungsi: `$categories ?? [...]` menerima daftar kategori dari controller bila ada; saat ini `PengeluaranController::create()` dan `edit()` tidak mengirim `$categories`, sehingga array fallback 4 item selalu dipakai.
- Kegunaan: Mengelompokkan jenis arus kas keluar agar bisa difilter di halaman daftar dan direkap di laporan.
- Manfaat & Dampak: Opsi `value=""` yang diberi `disabled` memaksa browser menolak submit jika admin belum memilih salah satu kategori valid.

#### Baris 44-61: Input nominal ganda (tersembunyi dan tampilan `.rupiah-input`)
```blade
    <!-- Nominal -->
    <div>
        <label for="nominal_display" class="admin-label">Nominal Pengeluaran (Rp) <span class="text-red-500">*</span></label>
        @php
            $rawNominal = old('nominal', isset($pengeluaran) ? (int) $pengeluaran->nominal : '');
        @endphp
        <input type="hidden" name="nominal" id="nominal" value="{{ $rawNominal }}">
        <input id="nominal_display" 
               type="text" 
               class="admin-input rupiah-input @error('nominal') !border-red-500 @enderror" 
               data-target="nominal" 
               value="{{ $rawNominal }}" 
               placeholder="Contoh: 150.000" 
               required />
        @error('nominal')
            <p class="text-xs text-red-500 font-bold mt-1">{{ $message }}</p>
        @enderror
    </div>
```
- Arti: Dua elemen `<input>` untuk satu field nominal: input tersembunyi `name="nominal"` berisi angka mentah, dan input teks `nominal_display` (tanpa atribut `name`) yang diformat dengan pemisah ribuan.
- Fungsi: `$rawNominal` mengonversi `$pengeluaran->nominal` menjadi `(int)` agar angka desimal `.00` dari kolom decimal database tidak ikut masuk sebagai digit tambahan. Skrip `.rupiah-input` di `resources/views/layouts/app.blade.php:172` memformat isi `nominal_display` (misalnya `150.000`) dan menyalin angka bersihnya ke `#nominal` lewat `data-target="nominal"`.
- Kegunaan: Membuat admin nyaman mengetik nominal besar dengan titik pemisah ribuan sambil tetap mengirim integer bersih ke backend.
- Manfaat & Dampak: Karena `nominal_display` tidak punya atribut `name`, browser hanya mengirim `nominal` yang sudah bersih. Namun jika JavaScript di browser mati atau gagal dimuat, mengetik di `nominal_display` tidak akan memperbarui input tersembunyi `#nominal`, sehingga validasi `nominal` di server gagal.

#### Baris 63-75: Input tanggal pengeluaran
```blade
    <!-- Tanggal Pengeluaran -->
    <div>
        <label for="tanggal_pengeluaran" class="admin-label">Tanggal Pengeluaran <span class="text-red-500">*</span></label>
        <input id="tanggal_pengeluaran" 
               name="tanggal_pengeluaran" 
               type="date" 
               class="admin-input @error('tanggal_pengeluaran') !border-red-500 @enderror" 
               value="{{ old('tanggal_pengeluaran', isset($pengeluaran) ? $pengeluaran->tanggal_pengeluaran->format('Y-m-d') : now()->toDateString()) }}" 
               required />
        @error('tanggal_pengeluaran')
            <p class="text-xs text-red-500 font-bold mt-1">{{ $message }}</p>
        @enderror
    </div>
```
- Arti: Input pemilih tanggal HTML5 yang otomatis terisi tanggal hari ini saat membuat pengeluaran baru, atau tanggal tersimpan saat mengedit.
- Fungsi: Menggunakan format `Y-m-d` sesuai standar atribut `value` pada `<input type="date">`, dengan fallback `now()->toDateString()` untuk mode create.
- Kegunaan: Menentukan tanggal pencatatan kas keluar yang nanti dipakai untuk pengurutan dan filter laporan bulanan.
- Manfaat & Dampak: Pengisian otomatis tanggal hari ini mempercepat input harian, tetapi admin tetap bisa memilih tanggal mundur untuk nota yang baru sempat dicatat.

#### Baris 77-100: Input unggah foto bukti nota dan pratinjau file lama
```blade
    <!-- Upload Bukti Nota -->
    <div class="md:col-span-2">
        <label for="bukti_nota" class="admin-label">Foto Bukti Nota (Maksimal 2MB - JPG/JPEG/PNG)</label>
        <input id="bukti_nota" 
               name="bukti_nota" 
               type="file" 
               class="w-full text-sm text-slate-500 dark:text-slate-400 file:mr-4 file:py-2 file:px-4 file:rounded-none file:border-2 file:border-black dark:file:border-white file:text-xs file:font-black file:bg-yellow-300 file:text-black hover:file:bg-yellow-400 file:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:file:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] hover:file:translate-y-[-1px] active:file:translate-y-0 transition-all cursor-pointer @error('bukti_nota') !border-red-500 @enderror" 
               accept="image/jpeg,image/png,image/jpg" />
        @error('bukti_nota')
            <p class="text-xs text-red-500 font-bold mt-1">{{ $message }}</p>
        @enderror

        @if(isset($pengeluaran) && $pengeluaran->bukti_nota)
            <div class="mt-3">
                <p class="text-xs text-slate-500 dark:text-slate-400 mb-1 font-bold">Bukti nota saat ini:</p>
                <a href="{{ asset('storage/' . $pengeluaran->bukti_nota) }}" target="_blank" rel="noopener noreferrer" class="inline-block relative group border-2 border-black dark:border-white rounded-none shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] transition-all cursor-pointer">
                    <img src="{{ asset('storage/' . $pengeluaran->bukti_nota) }}" alt="Bukti Nota" class="w-32 h-20 object-cover rounded-none hover:opacity-90">
                    <div class="absolute inset-0 flex items-center justify-center bg-slate-900/40 opacity-0 group-hover:opacity-100 transition-opacity">
                        <span class="text-[10px] font-black text-white uppercase tracking-wider">Perbesar</span>
                    </div>
                </a>
            </div>
        @endif
    </div>
```
- Arti: Input file opsional (tanpa `required`) yang membatasi dialog pemilih file ke JPG/JPEG/PNG, ditambah thumbnail "Bukti nota saat ini" saat mode edit jika nota sudah ada.
- Fungsi: Atribut `accept="image/jpeg,image/png,image/jpg"` menyaring pilihan file di sisi browser (validasi ukuran 2MB dan MIME sebenarnya tetap dilakukan di `StorePengeluaranRequest`/`UpdatePengeluaranRequest`). Thumbnail membuka file penuh di tab baru dengan `rel="noopener noreferrer"`.
- Kegunaan: Melampirkan foto struk pembelian tanpa memaksa admin mengunggah ulang saat mengedit kolom lain.
- Manfaat & Dampak: Tidak ada opsi checkbox "Hapus nota saat ini" di partial ini, jadi admin hanya bisa mengganti foto nota lama dengan file baru atau membiarkannya tetap terpasang.

#### Baris 102-113: Textarea keterangan tambahan dan penutup grid
```blade
    <!-- Keterangan -->
    <div class="md:col-span-2">
        <label for="keterangan" class="admin-label">Keterangan Tambahan (Opsional)</label>
        <textarea id="keterangan" 
                  name="keterangan" 
                  class="admin-textarea @error('keterangan') !border-red-500 @enderror" 
                  placeholder="Tulis rincian lebih detail jika diperlukan...">{{ old('keterangan', $pengeluaran->keterangan ?? '') }}</textarea>
        @error('keterangan')
            <p class="text-xs text-red-500 font-bold mt-1">{{ $message }}</p>
        @enderror
    </div>
</div>
```
- Arti: Textarea opsional selebar penuh untuk catatan tambahan, diikuti penutup `<div>` grid utama.
- Fungsi: Nilai default diambil dari `old('keterangan', $pengeluaran->keterangan ?? '')` dan di-escape oleh `{{ }}`.
- Kegunaan: Mencatat detail ekstra seperti nama toko, nomor kamar yang diperbaiki, atau nama tukang.
- Manfaat & Dampak: Penulisan `{{ ... }}` tepat di antara tag buka dan tutup `<textarea>` (tanpa spasi/baris baru ekstra) menghindari munculnya whitespace awal yang tidak diinginkan saat textarea diedit.

**Catatan Baris Kritis**
- Baris 48-57: Input nominal ganda bergantung pada skrip `.rupiah-input` di `resources/views/layouts/app.blade.php:172` untuk menyinkronkan angka ke `#nominal`. Cast `(int)` pada baris 48 juga membuang bagian desimal jika suatu saat nominal menyimpan sen.
- Baris 70: Memanggil `$pengeluaran->tanggal_pengeluaran->format('Y-m-d')` tanpa nullsafe check saat `$pengeluaran` ada.
- Baris 84: `accept="image/jpeg,image/png,image/jpg"` hanya petunjuk UI browser; keamanan unggahan tetap bergantung pada validasi MIME dan batas ukuran di server.

---

## `resources/views/admin/laporan/index.blade.php` (291 baris)

**Konteks File**
Halaman rekap keuangan bulanan yang dikembalikan oleh `App\Http\Controllers\Admin\LaporanController::index()`. Controller mengirim lima variabel: `$tagihan` (paginator 10 baris dengan nama query `page_tagihan`), `$pengeluaran` (paginator 10 baris dengan nama query `page_pengeluaran`), serta tiga angka ringkasan dari `calculateCashFlowSummary()` yaitu `$totalMasuk`, `$totalKeluar`, dan `$saldoBersih`. Halaman ini berisi bar filter plus tombol ekspor PDF/Excel (`admin.laporan.exportPdf`, `admin.laporan.exportExcel`), tiga kartu neraca kas, tabel riwayat tagihan, dan tabel rekap pengeluaran.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Layout, header, dan judul kartu filter
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Laporan Penagihan Bulanan') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">

            <!-- Filter Bar -->
            <div class="admin-card">
                <div class="mb-6 border-b border-slate-100 dark:border-slate-700/50 pb-4">
                    <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Filter & Ekspor Laporan</h3>
                    <p class="admin-subtitle">Saring data penagihan berdasarkan periode dan status, atau unduh laporan dalam format dokumen.</p>
                </div>
```
- Arti: Membuka layout utama dengan judul "Laporan Penagihan Bulanan", container `max-w-7xl`, dan kartu pertama untuk filter serta ekspor laporan.
- Fungsi: Tidak ada `<x-flash-message />` atau `<x-toast />` di file ini karena halaman ini murni baca-saja (GET dan unduh file).
- Kegunaan: Menjadi pembuka halaman rekap arus kas bagi admin atau pemilik kos.
- Manfaat & Dampak: Jarak `space-y-6` memisahkan kartu filter, deretan kartu neraca kas, tabel tagihan, dan tabel pengeluaran secara rapi.

#### Baris 18-65: Form filter periode (bulan, tahun) dan status
```blade
                <form method="GET" action="{{ route('admin.laporan.index') }}" class="flex flex-wrap gap-4 items-end">
                    <div class="flex-1 min-w-[150px]">
                        <label for="bulan" class="admin-label">Bulan</label>
                        <select id="bulan" name="bulan" class="admin-select !py-2">
                            <option value="">Semua Bulan</option>
                            @php
                                $daftarBulan = [
                                    1 => 'Januari', 2 => 'Februari', 3 => 'Maret', 4 => 'April',
                                    5 => 'Mei', 6 => 'Juni', 7 => 'Juli', 8 => 'Agustus',
                                    9 => 'September', 10 => 'Oktober', 11 => 'November', 12 => 'Desember'
                                ];
                            @endphp
                            @foreach ($daftarBulan as $angkaBulan => $namaBulan)
                                <option value="{{ $angkaBulan }}" {{ request('bulan') == $angkaBulan ? 'selected' : '' }}>
                                    {{ $namaBulan }}
                                </option>
                            @endforeach
                        </select>
                    </div>

                    <div class="flex-1 min-w-[150px]">
                        <label for="tahun" class="admin-label">Tahun</label>
                        <select id="tahun" name="tahun" class="admin-select !py-2">
                            <option value="">Semua Tahun</option>
                            @php
                                $tahunSekarang = (int) date('Y');
                                $tahunMulai = $tahunSekarang - 3;
                                $tahunSelesai = $tahunSekarang + 1;
                            @endphp
                            @for ($tahun = $tahunMulai; $tahun <= $tahunSelesai; $tahun++)
                                <option value="{{ $tahun }}" {{ request('tahun') == $tahun ? 'selected' : '' }}>
                                    {{ $tahun }}
                                </option>
                            @endfor
                        </select>
                    </div>

                    <div class="flex-1 min-w-[150px]">
                        <label for="status" class="admin-label">Status</label>
                        <select id="status" name="status" class="admin-select !py-2">
                            <option value="">Semua Status</option>
                            @foreach(['pending' => 'Pending', 'terlambat' => 'Terlambat', 'lunas' => 'Lunas', 'gagal' => 'Gagal', 'kadaluarsa' => 'Kadaluarsa'] as $keyStatus => $labelStatus)
                                <option value="{{ $keyStatus }}" {{ request('status') == $keyStatus ? 'selected' : '' }}>
                                    {{ $labelStatus }}
                                </option>
                            @endforeach
                        </select>
                    </div>
```
- Arti: Tiga dropdown filter `GET`: `bulan` (1 sampai 12 berlabel bahasa Indonesia), `tahun` (dinamis dari 3 tahun lalu sampai tahun depan), dan `status` (huruf kecil: `pending`, `terlambat`, `lunas`, `gagal`, `kadaluarsa`).
- Fungsi: Perbandingan `selected` memakai `==` (loose comparison), cocok karena `request('bulan')` bertipe string (`"4"`) sedangkan key array/loop bertipe integer (`4`). Di `LaporanController::getTagihanQuery()`, filter `bulan` dan `tahun` menyaring `periode_bulan`/`periode_tahun` tagihan serta tanggal pengeluaran, sedangkan filter `status` hanya berlaku untuk tabel tagihan (dengan cabang khusus untuk `terlambat` yang mengecek `status = 'pending'`, `tanggal_jatuh_tempo < today()`, dan `bulan_keterlambatan > 0`).
- Kegunaan: Memungkinkan admin memeriksa laporan per bulan, per tahun, atau hanya tagihan dengan status tertentu.
- Manfaat & Dampak: Rentang tahun `date('Y') - 3` sampai `date('Y') + 1` tidak perlu diubah manual tiap pergantian tahun, tetapi data lebih lama dari 3 tahun tidak muncul di dropdown (hanya bisa diakses dengan mengetik `?tahun=...` manual di URL). Berbeda dari `tagihan/index.blade.php` yang mengirim huruf besar, di sini nilai `status` sudah huruf kecil sesuai nilai di database.

#### Baris 67-85: Tombol filter, reset, dan ekspor PDF/Excel
```blade
                    <div class="flex gap-2">
                        <button type="submit" class="admin-btn-primary !py-2.5 !px-5">
                            Filter
                        </button>
                        <a href="{{ route('admin.laporan.index') }}" class="admin-btn-secondary !py-2.5 !px-5">
                            Reset
                        </a>
                    </div>

                    <div class="ml-auto flex gap-2">
                        <a href="{{ route('admin.laporan.exportPdf', request()->all()) }}" class="inline-flex items-center justify-center bg-rose-400 hover:bg-rose-500 text-black font-black py-2.5 px-5 border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)] hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[6px_6px_0px_0px_rgba(255,255,255,1)] active:translate-x-[0px] active:translate-y-[0px] active:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] transition-all duration-150 text-xs uppercase tracking-wider gap-2 cursor-pointer">
                            <span>📄</span> PDF
                        </a>
                        <a href="{{ route('admin.laporan.exportExcel', request()->all()) }}" class="inline-flex items-center justify-center bg-emerald-400 hover:bg-emerald-500 text-black font-black py-2.5 px-5 border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)] hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[6px_6px_0px_0px_rgba(255,255,255,1)] active:translate-x-[0px] active:translate-y-[0px] active:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] transition-all duration-150 text-xs uppercase tracking-wider gap-2 cursor-pointer">
                            <span>📊</span> Excel
                        </a>
                    </div>
                </form>
            </div>
```
- Arti: Tombol submit "Filter", tautan "Reset" ke URL bersih, serta dua tautan ekspor PDF (merah muda `bg-rose-400`) dan Excel (hijau `bg-emerald-400`) yang didorong ke kanan dengan `ml-auto`.
- Fungsi: Kedua tautan ekspor meneruskan `request()->all()` ke `admin.laporan.exportPdf` dan `admin.laporan.exportExcel`. Karena ekspor memakai `<a>` yang dirender di server, parameter yang dikirim adalah filter yang sudah disubmit sebelumnya (bukan pilihan dropdown yang baru digeser sebelum menekan "Filter").
- Kegunaan: Mengunduh dokumen laporan yang selaras dengan hasil saringan yang sedang ditampilkan.
- Manfaat & Dampak: Berbeda dengan `pengeluaran/index.blade.php:41` yang memakai allowlist `request()->only(...)`, penggunaan `request()->all()` ikut membawa `page_tagihan`, `page_pengeluaran`, dan query string asing apa pun ke URL ekspor. Controller saat ini memang hanya membaca `bulan`, `tahun`, dan `status`, tetapi menggantinya ke `request()->only(['bulan', 'tahun', 'status'])` jauh lebih rapi dan aman dari parameter injection.

#### Baris 87-148: Tiga kartu neraca kas sederhana (masuk, keluar, saldo bersih)
```blade
            <!-- Neraca Kas Sederhana Section -->
            @php
                $isPositif = $saldoBersih >= 0;
                $cardBgSaldo = $isPositif ? 'bg-emerald-300 dark:bg-emerald-950' : 'bg-red-300 dark:bg-red-950';
                $textColorSaldo = $isPositif ? 'dark:text-emerald-200' : 'dark:text-red-200';
            @endphp

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Card: Arus Kas Masuk -->
                <div class="bg-blue-300 dark:bg-blue-950 p-5 rounded-none border-4 border-black dark:border-white ...">
                    ...
                        <div class="text-2xl font-black text-black dark:text-white">Rp {{ number_format($totalMasuk, 0, ',', '.') }}</div>
                        <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-blue-200 font-extrabold">
                            <span>Total penerimaan dari tagihan lunas</span>
                        </div>
                    ...
                </div>

                <!-- Card: Arus Kas Keluar -->
                <div class="bg-rose-300 dark:bg-rose-950 p-5 rounded-none border-4 border-black dark:border-white ...">
                    ...
                        <div class="text-2xl font-black text-black dark:text-white">Rp {{ number_format($totalKeluar, 0, ',', '.') }}</div>
                        <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-rose-200 font-extrabold">
                            <span>Total pengeluaran operasional & lainnya</span>
                        </div>
                    ...
                </div>

                <!-- Card: Saldo Bersih Akhir -->
                <div class="{{ $cardBgSaldo }} p-5 rounded-none border-4 border-black dark:border-white ...">
                    ...
                        <div class="text-2xl font-black text-black dark:text-white">Rp {{ number_format($saldoBersih, 0, ',', '.') }}</div>
                        <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black {{ $textColorSaldo }} font-extrabold">
                            <span>Sisa kas (Pemasukan - Pengeluaran)</span>
                        </div>
                    ...
                </div>
            </div>
```
*(Catatan: ketiga kartu di baris 94-148 punya pola HTML Tailwind identik berupa judul, ikon SVG 20x20, nominal `Rp`, dan footer teks; kelas hover/shadow dan path SVG diringkas di atas agar langsung fokus ke nilai dinamisnya.)*
- Arti: Tiga kartu ringkasan sejajar: "Total Arus Kas Masuk" (biru, `$totalMasuk`), "Total Arus Kas Keluar" (merah muda, `$totalKeluar`), dan "Saldo Bersih Akhir" (`$saldoBersih`) yang warnanya berubah hijau jika `>= 0` atau merah jika minus.
- Fungsi: Blok `@php` baris 88-92 menyiapkan `$cardBgSaldo` dan `$textColorSaldo` berdasarkan tanda `$saldoBersih`. Semua nominal diformat via `number_format(..., 0, ',', '.')`.
- Kegunaan: Memberi gambaran instan apakah keuangan kos sedang surplus atau defisit pada periode terpilih.
- Manfaat & Dampak: Subtitle kartu pertama (baris 108) berbunyi "Total penerimaan dari tagihan lunas", padahal di `LaporanController::calculateCashFlowSummary()` (baris 146) nilai `$totalMasuk` sebenarnya menjumlahkan `$totalMasukPokok + $totalReservasiDp + $totalReservasiFull` (termasuk pemasukan DP dan pembayaran penuh reservasi). Jika admin membandingkan angka kartu biru dengan total manual tabel tagihan di bawahnya, selisihnya berasal dari reservasi tersebut.

#### Baris 150-213: Tabel riwayat keuangan (tagihan) dan paginasinya
```blade
            <!-- Table -->
            <div class="admin-card">
                <div class="mb-6 border-b border-slate-100 dark:border-slate-700/50 pb-4">
                    <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Riwayat Keuangan Kost</h3>
                    <p class="admin-subtitle">Data transaksi keuangan yang masuk ke sistem sesuai filter yang aktif.</p>
                </div>

                <div class="admin-table-container">
                    <table class="admin-table">
                        <thead class="admin-table-thead">
                            <tr>
                                <th class="admin-table-th">Order ID</th>
                                <th class="admin-table-th">Periode</th>
                                <th class="admin-table-th">Penyewa</th>
                                <th class="admin-table-th">Nomor Kamar</th>
                                <th class="admin-table-th text-right">Total Tagihan</th>
                                <th class="admin-table-th">Metode</th>
                                <th class="admin-table-th">Status</th>
                            </tr>
                        </thead>
                        <tbody class="admin-table-tbody">
                            @forelse($tagihan as $itemTagihan)
                                <tr class="admin-table-tr">
                                    <td class="admin-table-td font-extrabold text-slate-800 dark:text-slate-100">{{ $itemTagihan->order_id }}</td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                        {{ sprintf('%02d/%d', $itemTagihan->periode_bulan, $itemTagihan->periode_tahun) }}
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">{{ $itemTagihan->penyewa?->user?->nama ?? '-' }}</td>
                                    <td class="admin-table-td text-slate-800 dark:text-slate-100 font-bold">Kamar {{ $itemTagihan->penyewa?->kamar?->nomor_kamar ?? '-' }}</td>
                                    <td class="admin-table-td text-right font-extrabold text-slate-800 dark:text-slate-100">
                                        Rp {{ number_format($itemTagihan->nominal_total, 0, ',', '.') }}
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 capitalize font-medium">{{ $itemTagihan->metode_pembayaran ?: '-' }}</td>
                                    <td class="admin-table-td">
                                        @php
                                            $badgeClass = match($itemTagihan->status) {
                                                'lunas' => 'admin-badge-success',
                                                'pending' => 'admin-badge-warning',
                                                'terlambat' => 'admin-badge-danger',
                                                'gagal' => 'admin-badge-danger',
                                                'kadaluarsa' => 'admin-badge-neutral',
                                                default => 'admin-badge-neutral',
                                            };
                                        @endphp
                                        <span class="admin-badge {{ $badgeClass }}">
                                            {{ strtoupper($itemTagihan->status) }}
                                        </span>
                                    </td>
                                </tr>
                            @empty
                                <tr>
                                    <td colspan="7" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Tidak ada data tagihan untuk filter ini.</td>
                                </tr>
                            @endforelse
                        </tbody>
                    </table>
                </div>

                @if($tagihan->hasPages())
                    <div class="mt-6">
                        {{ $tagihan->links('vendor.pagination.neo-brutalist') }}
                    </div>
                @endif
            </div>
```
- Arti: Tabel 7 kolom berisi daftar tagihan terfilter tanpa kolom Aksi, plus paginasi yang hanya dibungkus `div.mt-6` jika `$tagihan->hasPages()` bernilai `true`.
- Fungsi: Merender `order_id`, `periode_bulan/periode_tahun`, relasi nullsafe penyewa dan kamar, `nominal_total`, `metode_pembayaran`, dan badge status lewat blok `match`. Karena controller memberi nama parameter paginasi `page_tagihan`, berpindah halaman di tabel ini tidak menggeser halaman tabel pengeluaran di bawahnya.
- Kegunaan: Menampilkan rincian per transaksi tagihan sebelum admin mengunduh laporan.
- Manfaat & Dampak: Baris 185 dan 195 membaca `$itemTagihan->status` (kolom mentah database) alih-alih `$itemTagihan->computed_status`. Akibatnya, saat admin memfilter "Terlambat" (yang di controller menyaring baris `status = 'pending'` yang lewat jatuh tempo dan `bulan_keterlambatan > 0`), badge yang tercetak di tabel malah bertuliskan `PENDING` berwarna kuning, bukan `TERLAMBAT` merah.

#### Baris 215-291: Tabel rekapitulasi pengeluaran, paginasi, dan penutup
```blade
            <!-- Table Pengeluaran -->
            <div class="admin-card">
                <div class="mb-6 border-b border-slate-100 dark:border-slate-700/50 pb-4">
                    <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Rekapitulasi Pengeluaran Operasional</h3>
                    <p class="admin-subtitle">Data transaksi pengeluaran kas kost sesuai filter periode yang aktif.</p>
                </div>

                <div class="admin-table-container">
                    <table class="admin-table">
                        <thead class="admin-table-thead">
                            <tr>
                                <th class="admin-table-th">Tanggal</th>
                                <th class="admin-table-th">Nama Pengeluaran</th>
                                <th class="admin-table-th">Kategori</th>
                                <th class="admin-table-th text-right">Nominal</th>
                                <th class="admin-table-th">Bukti Nota</th>
                                <th class="admin-table-th">Keterangan</th>
                            </tr>
                        </thead>
                        <tbody class="admin-table-tbody">
                            @forelse($pengeluaran as $itemPengeluaran)
                                <tr class="admin-table-tr">
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                        {{ $itemPengeluaran->tanggal_pengeluaran ? $itemPengeluaran->tanggal_pengeluaran->format('d M Y') : '-' }}
                                    </td>
                                    <td class="admin-table-td font-bold text-slate-800 dark:text-slate-100">
                                        {{ $itemPengeluaran->nama_pengeluaran }}
                                    </td>
                                    <td class="admin-table-td">
                                        @php
                                            $kategoriBadge = match($itemPengeluaran->kategori) {
                                                'maintenance' => 'admin-badge-warning',
                                                'utilitas' => 'admin-badge-info',
                                                'operasional' => 'admin-badge-success',
                                                'lainnya' => 'admin-badge-neutral',
                                                default => 'admin-badge-neutral',
                                            };
                                        @endphp
                                        <span class="admin-badge {{ $kategoriBadge }}">
                                            {{ ucfirst($itemPengeluaran->kategori ?? '-') }}
                                        </span>
                                    </td>
                                    <td class="admin-table-td text-right font-extrabold text-slate-800 dark:text-slate-100">
                                        Rp {{ number_format($itemPengeluaran->nominal, 0, ',', '.') }}
                                    </td>
                                    <td class="admin-table-td">
                                        @if($itemPengeluaran->bukti_nota)
                                            <a href="{{ asset('storage/' . $itemPengeluaran->bukti_nota) }}" target="_blank" rel="noopener noreferrer" class="text-blue-600 dark:text-blue-400 hover:underline inline-flex items-center gap-1 font-semibold text-xs">
                                                🖼️ Lihat Nota
                                            </a>
                                        @else
                                            <span class="text-slate-400 dark:text-slate-500 italic text-xs">Tidak ada</span>
                                        @endif
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 text-xs truncate max-w-[200px]" title="{{ e($itemPengeluaran->keterangan) }}">
                                        {{ $itemPengeluaran->keterangan ?: '-' }}
                                    </td>
                                </tr>
                            @empty
                                <tr>
                                    <td colspan="6" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Tidak ada data pengeluaran untuk filter ini.</td>
                                </tr>
                            @endforelse
                        </tbody>
                    </table>
                </div>

                @if($pengeluaran->hasPages())
                    <div class="mt-6">
                        {{ $pengeluaran->links('vendor.pagination.neo-brutalist') }}
                    </div>
                @endif
            </div>

        </div>
    </div>
</x-app-layout>
```
- Arti: Tabel 6 kolom berisi rekap pengeluaran sesuai filter periode (`bulan` dan `tahun`), dengan paginasi terpisah `page_pengeluaran`, diikuti penutup seluruh halaman.
- Fungsi: `tanggal_pengeluaran` dicek null dulu sebelum `->format('d M Y')` (lebih defensif dibandingkan `pengeluaran/index.blade.php`). Bukti nota dibuka di tab baru dengan `rel="noopener noreferrer"`. Pada baris 269, `title="{{ e($itemPengeluaran->keterangan) }}"` memanggil `e()` di dalam kurung kurawal Blade `{{ }}`.
- Kegunaan: Memberi rincian sisi arus kas keluar tepat di bawah tabel tagihan.
- Manfaat & Dampak: Karena `{{ }}` di Blade sudah otomatis memanggil `e()` dengan `doubleEncode = true`, menulis `{{ e(...) }}` di baris 269 menyebabkan double-escaping. Jika keterangan mengandung tanda `&` atau tanda kutip `"`, tooltip browser akan menampilkan teks mentah seperti `&amp;` atau `&quot;`. Cukup tulis `title="{{ $itemPengeluaran->keterangan }}"`.

**Catatan Baris Kritis**
- Baris 77 dan 80: Kedua tautan ekspor memakai `request()->all()` alih-alih `request()->only(['bulan', 'tahun', 'status'])`, sehingga ikut menyertakan parameter `page_tagihan`, `page_pengeluaran`, dan query string tambahan lain.
- Baris 108: Teks "Total penerimaan dari tagihan lunas" tidak menyebutkan bahwa `$totalMasuk` di controller juga menghitung pemasukan reservasi DP dan full payment.
- Baris 185 dan 195: Membaca `$itemTagihan->status` mentah alih-alih accessor `computed_status`, membuat badge tagihan terlambat yang masih berstatus `pending` di DB tampak sebagai `PENDING`.
- Baris 269: `title="{{ e($itemPengeluaran->keterangan) }}"` menghasilkan double-escaping HTML pada tooltip saat teks mengandung karakter khusus.

---

## `resources/views/admin/keluhan/index.blade.php` (132 baris)

**Konteks File**
Halaman daftar keluhan dan pengaduan penyewa yang dirender oleh `App\Http\Controllers\Admin\KeluhanController::index()` lewat `return view('admin.keluhan.index', compact('keluhan', 'status'))`. Variabel `$keluhan` adalah paginator dengan `withQueryString()`, sedangkan `$status` menyimpan nilai filter status aktif (`null`/kosong, `'pending'`, `'diproses'`, atau `'selesai'`). Halaman ini memakai `<x-toast />` untuk notifikasi, tab status berbasis tautan `GET`, pencarian server-side yang mempertahankan status aktif, serta tabel menuju `admin.keluhan.show`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Layout, header, toast, dan judul bagian
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Manajemen Keluhan & Pengaduan') }}
        </h2>
    </x-slot>

    <!-- Include Toast Notifications -->
    <x-toast />

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="mb-8">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Daftar Pengaduan Masuk</h3>
                        <p class="admin-subtitle">Semua keluhan penyewa dan laporan kerusakan fasilitas Kost Asri.</p>
                    </div>
```
- Arti: Membuka layout utama, menyisipkan komponen notifikasi `<x-toast />`, lalu menampilkan kartu dengan judul "Daftar Pengaduan Masuk".
- Fungsi: `<x-toast />` merender pop-up toast mengambang dari flash session (gaya berbeda dari `<x-flash-message />` di modul tagihan).
- Kegunaan: Memberi umpan balik singkat setelah admin memperbarui tanggapan keluhan dan diarahkan kembali ke halaman ini.
- Manfaat & Dampak: Tidak memakan ruang vertikal di atas tabel seperti banner alert biasa.

#### Baris 22-44: Tab filter status berbasis tautan GET
```blade
                    <!-- Status Filter Tabs & Search -->
                    <div class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none mb-6 flex flex-wrap gap-4 items-center justify-between shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                        <!-- Tabs -->
                        <div class="flex flex-wrap gap-2">
                            @php
                                $tabs = [
                                    '' => ['label' => 'Semua Keluhan', 'activeBg' => 'bg-cyan-300'],
                                    'pending' => ['label' => 'Pending', 'activeBg' => 'bg-amber-300'],
                                    'diproses' => ['label' => 'Diproses', 'activeBg' => 'bg-blue-300'],
                                    'selesai' => ['label' => 'Selesai', 'activeBg' => 'bg-emerald-300'],
                                ];
                                $baseTabStyle = 'inline-flex items-center justify-center px-4 py-2 border-4 border-black dark:border-white rounded-none transition-all duration-150 text-xs uppercase tracking-wider gap-2 cursor-pointer font-black shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)]';
                                $inactiveTabStyle = 'bg-slate-100 hover:bg-slate-200 dark:bg-slate-700 dark:text-slate-200 dark:hover:bg-slate-600 text-slate-900 hover:translate-x-[-1px] hover:translate-y-[-1px] hover:shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[3px_3px_0px_0px_rgba(255,255,255,1)]';
                            @endphp

                            @foreach($tabs as $key => $tab)
                                @php $isActive = $status === $key || (empty($key) && !$status); @endphp
                                <a href="{{ route('admin.keluhan.index', array_filter(['status' => $key, 'search' => request('search')])) }}" 
                                   class="{{ $baseTabStyle }} {{ $isActive ? "{$tab['activeBg']} text-black" : $inactiveTabStyle }}">
                                    {{ $tab['label'] }}
                                </a>
                            @endforeach
                        </div>
```
- Arti: Empat tombol tab (Semua Keluhan, Pending, Diproses, Selesai) yang tiap kliknya berpindah URL sambil mempertahankan kata kunci pencarian yang sedang aktif.
- Fungsi: `array_filter(['status' => $key, 'search' => request('search')])` membuang parameter kosong agar URL tetap bersih (misalnya tab "Semua Keluhan" tanpa pencarian mengarah tepat ke `/admin/keluhan`). Ekspresi `$isActive` menandai tab "Semua Keluhan" aktif baik saat `$status` bernilai `null` maupun `''`.
- Kegunaan: Mempermudah admin memilah antrean keluhan yang belum ditangani (`pending`) dari yang sedang berjalan atau selesai.
- Manfaat & Dampak: Karena `page` tidak ikut dimasukkan ke array `route()`, berpindah tab otomatis kembali ke halaman 1 sehingga tidak terjebak di halaman kosong.

#### Baris 46-66: Form pencarian server-side
```blade
                        <!-- Server-side Search Input Form -->
                        <form method="GET" action="{{ route('admin.keluhan.index') }}" class="relative w-full md:w-72 flex gap-2">
                            @if($status)
                                <input type="hidden" name="status" value="{{ $status }}">
                            @endif
                            <div class="relative flex-grow">
                                <input type="text" name="search" id="search-input" 
                                       class="admin-input !py-2 !pl-10 w-full" 
                                       placeholder="Cari penyewa, kamar, judul..."
                                       value="{{ request('search') }}">
                                <div class="absolute inset-y-0 left-3 flex items-center pointer-events-none text-slate-400">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                                    </svg>
                                </div>
                            </div>
                            <button type="submit" class="admin-btn-primary !py-2 !px-4">
                                Cari
                            </button>
                        </form>
                    </div>
```
- Arti: Form pencarian `GET` dengan ikon kaca pembesar di sisi kiri input, input tersembunyi `status` jika tab tertentu sedang aktif, dan tombol "Cari".
- Fungsi: Menyisipkan `<input type="hidden" name="status" value="{{ $status }}">` menjaga pencarian tetap berada di dalam tab status yang sedang dibuka.
- Kegunaan: Mencari keluhan tertentu berdasarkan nama penyewa, nomor kamar, atau judul laporan.
- Manfaat & Dampak: Tidak ada tombol "Reset" khusus di samping tombol Cari; untuk menghapus pencarian, admin harus mengosongkan kolom teks lalu menekan Cari (atau klik menu navigasi Keluhan).

#### Baris 68-132: Tabel 7 kolom, state kosong, paginasi, dan penutup
```blade
                    <!-- Table -->
                    <div class="admin-table-container">
                        <table class="admin-table" id="keluhan-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th class="admin-table-th">Penyewa</th>
                                    <th class="admin-table-th">Kamar</th>
                                    <th class="admin-table-th">Judul Laporan</th>
                                    <th class="admin-table-th">Kategori</th>
                                    <th class="admin-table-th">Tanggal Lapor</th>
                                    <th class="admin-table-th">Status</th>
                                    <th class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                @forelse ($keluhan as $k)
                                    <tr class="admin-table-tr select-row">
                                        <td class="admin-table-td font-extrabold text-slate-900 dark:text-slate-200">
                                            {{ $k->penyewa?->user?->nama ?? '-' }}
                                        </td>
                                        <td class="admin-table-td font-bold text-slate-900 dark:text-slate-100">
                                            Kamar {{ $k->penyewa?->kamar?->nomor_kamar ?? '-' }}
                                        </td>
                                        <td class="admin-table-td font-semibold text-slate-800 dark:text-slate-200">
                                            {{ $k->judul ?? '-' }}
                                        </td>
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold capitalize">
                                            {{ $k->kategori_label ?? '-' }}
                                        </td>
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                            {{ $k->created_at ? $k->created_at->format('d M Y H:i') : '-' }}
                                        </td>
                                        <td class="admin-table-td">
                                            <span class="admin-badge {{ $k->status_badge_class }}">
                                                {{ strtoupper($k->status ?? '') }}
                                            </span>
                                        </td>
                                        <td class="admin-table-td">
                                            <a href="{{ route('admin.keluhan.show', $k) }}" class="inline-flex items-center px-2 py-1 bg-cyan-300 hover:bg-cyan-400 text-black border-2 border-black dark:border-white font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_rgba(0,0,0,1)] dark:shadow-[1.5px_1.5px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] hover:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] active:translate-y-0 active:shadow-[1px_1px_0px_0px_rgba(0,0,0,1)] transition-all cursor-pointer">
                                                Detail
                                            </a>
                                        </td>
                                    </tr>
                                @empty
                                    <tr>
                                        <td colspan="7" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">
                                            Tidak ada data keluhan.
                                        </td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>

                    @if($keluhan->hasPages())
                        <div class="mt-6">
                            {{ $keluhan->links('vendor.pagination.neo-brutalist') }}
                        </div>
                    @endif

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Merender 7 kolom data keluhan menggunakan accessor model (`kategori_label` dan `status_badge_class`), baris kosong `colspan="7"`, dan paginasi bersyarat `hasPages()`.
- Fungsi: Semua akses relasi dan properti memakai `?->` dan `??`. Tautan "Detail" menuju `admin.keluhan.show` dengan route model binding `$k`.
- Kegunaan: Memberi daftar pengaduan yang siap dibuka untuk ditanggapi admin.
- Manfaat & Dampak: Berbeda dari `laporan/index.blade.php` yang mengulang blok `match` di Blade, file ini menyerahkan pemetaan warna badge dan label kategori ke accessor model `App\Models\Keluhan`, sehingga tampilannya otomatis seragam dengan `keluhan/show.blade.php`.

**Catatan Baris Kritis**
- Baris 39: `array_filter()` menghapus nilai falsy (`''`, `null`, `'0'`). Jika admin kebetulan mencari kata kunci `"0"`, `array_filter()` tanpa callback akan ikut membuang `search=0` saat berpindah tab (kasus tepi kecil). Tidak ada form mutasi atau output HTML mentah di file ini.

---

## `resources/views/admin/keluhan/show.blade.php` (165 baris)

**Konteks File**
Halaman detail dan form tanggapan satu keluhan yang dirender oleh `App\Http\Controllers\Admin\KeluhanController::show(Keluhan $keluhan)` lewat `return view('admin.keluhan.show', compact('keluhan'))`. Bagian atas menampilkan metadata pelapor, deskripsi masalah, dan foto bukti kerusakan; bagian bawah memuat form `PUT` menuju `admin.keluhan.update` agar admin dapat mengubah status tindak lanjut dan mengisi tanggapan.

### Bedah Per Baris / Blok Kode

#### Baris 1-32: Layout, header, toast, dan kepala laporan
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Tanggapi Keluhan') }}
        </h2>
    </x-slot>

    <!-- Include Toast Notifications -->
    <x-toast />

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header -->
                    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between mb-8 pb-6 border-b border-slate-100 dark:border-slate-800 gap-4">
                        <div>
                            <span class="text-xs font-bold text-slate-400 dark:text-slate-500 uppercase tracking-widest">
                                Detail Laporan #{{ $keluhan->id }}
                            </span>
                            <h3 class="text-xl font-extrabold text-slate-800 dark:text-slate-100 mt-1">
                                {{ $keluhan->judul }}
                            </h3>
                        </div>
                        <div>
                            <span class="admin-badge {{ $keluhan->status_badge_class }} text-sm py-1 px-3">
                                {{ strtoupper($keluhan->status) }}
                            </span>
                        </div>
                    </div>
```
- Arti: Wadah `max-w-4xl` dengan `<x-toast />`, nomor laporan `#{{ $keluhan->id }}`, judul keluhan, dan badge status di pojok kanan atas.
- Fungsi: Mencetak ID, judul, dan status secara aman dengan `{{ }}` serta class warna dari accessor `status_badge_class`.
- Kegunaan: Menampilkan konteks instan atas tiket pengaduan yang sedang dibuka.
- Manfaat & Dampak: Tidak ada tombol kembali di bagian header kartu ini; tombol "Batal" untuk kembali ke `admin.keluhan.index` baru ada di bagian bawah form (baris 151).

#### Baris 33-89: Kolom kiri - informasi pelapor dan deskripsi keluhan
```blade
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-8">
                        <!-- Left Side: Detail & Description -->
                        <div class="md:col-span-2 space-y-6">
                            <div>
                                <h4 class="text-xs font-extrabold text-slate-400 dark:text-slate-500 uppercase tracking-wider mb-2">
                                    Informasi Pelapor & Keluhan
                                </h4>
                                <div class="bg-slate-50 dark:bg-slate-900 rounded-none p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)] grid grid-cols-2 gap-4 text-sm font-bold">
                                    <div>
                                        <p class="text-xs font-extrabold text-slate-500 dark:text-slate-400 uppercase">Nama Penyewa</p>
                                        <p class="text-slate-900 dark:text-slate-100 mt-0.5">
                                            {{ $keluhan->penyewa?->user?->nama ?? '-' }}
                                        </p>
                                    </div>
                                    <div>
                                        <p class="text-xs font-extrabold text-slate-500 dark:text-slate-400 uppercase">Kamar</p>
                                        <p class="text-slate-900 dark:text-slate-100 mt-0.5">
                                            Kamar {{ $keluhan->penyewa?->kamar?->nomor_kamar ?? '-' }} 
                                            @if($keluhan->penyewa?->kamar?->lantai)
                                                (Lantai {{ $keluhan->penyewa->kamar->lantai }})
                                            @endif
                                        </p>
                                    </div>
                                    <div>
                                        <p class="text-xs font-extrabold text-slate-500 dark:text-slate-400 uppercase">Kategori</p>
                                        <p class="text-slate-900 dark:text-slate-100 mt-0.5 capitalize">
                                            {{ $keluhan->kategori_label }}
                                        </p>
                                    </div>
                                    <div>
                                        <p class="text-xs font-extrabold text-slate-500 dark:text-slate-400 uppercase">Tanggal Lapor</p>
                                        <p class="text-slate-900 dark:text-slate-100 mt-0.5">
                                            {{ $keluhan->created_at?->format('d M Y H:i') ?? '-' }}
                                        </p>
                                    </div>
                                    @if($keluhan->tanggal_selesai)
                                        <div class="col-span-2 border-t-2 border-black dark:border-white pt-3">
                                            <p class="text-xs font-extrabold text-slate-500 dark:text-slate-400 uppercase">Tanggal Selesai</p>
                                            <p class="text-slate-900 dark:text-slate-100 mt-0.5">
                                                {{ $keluhan->tanggal_selesai->format('d M Y H:i') }}
                                            </p>
                                        </div>
                                    @endif
                                </div>
                            </div>

                            <div>
                                <h4 class="text-xs font-extrabold text-slate-400 dark:text-slate-500 uppercase tracking-wider mb-2">
                                    Deskripsi Keluhan
                                </h4>
                                <div class="bg-slate-50 dark:bg-slate-900 rounded-none p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                                    <p class="text-sm font-semibold text-slate-900 dark:text-slate-100 whitespace-pre-line leading-relaxed">
                                        {{ $keluhan->deskripsi }}
                                    </p>
                                </div>
                            </div>
                        </div>
```
- Arti: Dua kotak di kolom kiri (2 dari 3 kolom desktop): metadata pelapor (nama, kamar beserta lantai jika ada, kategori, tanggal lapor, dan tanggal selesai bila sudah selesai) serta isi deskripsi keluhan.
- Fungsi: `whitespace-pre-line` di baris 84 mempertahankan jeda baris milik penyewa sambil tetap merender teks lewat `{{ $keluhan->deskripsi }}` yang otomatis ter-escape.
- Kegunaan: Memberi informasi lengkap tentang lokasi dan kronologi masalah sebelum admin memanggil teknisi atau membalas.
- Manfaat & Dampak: Menggunakan `whitespace-pre-line` + `{{ }}` lebih aman secara default dibandingkan `{!! nl2br(e(...)) !!}` karena sama sekali tidak membuka mode output HTML mentah.

#### Baris 91-111: Kolom kanan - foto bukti kerusakan
```blade
                        <!-- Right Side: Foto Bukti -->
                        <div class="space-y-6">
                            <h4 class="text-xs font-extrabold text-slate-400 dark:text-slate-500 uppercase tracking-wider">
                                Foto Bukti Kerusakan
                            </h4>
                            @if($keluhan->foto_bukti)
                                <div class="border-4 border-black dark:border-white rounded-none overflow-hidden shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)] bg-slate-50 dark:bg-slate-900">
                                    <a href="{{ asset('storage/' . $keluhan->foto_bukti) }}" target="_blank" rel="noopener noreferrer" title="Klik untuk memperbesar">
                                        <img src="{{ asset('storage/' . $keluhan->foto_bukti) }}" alt="Bukti Masalah" class="w-full h-auto object-cover max-h-72 hover:scale-105 transition duration-300">
                                    </a>
                                </div>
                            @else
                                <div class="flex flex-col items-center justify-center p-8 border-4 border-dashed border-black dark:border-white rounded-none text-slate-400 dark:text-slate-500 bg-slate-50 dark:bg-slate-900">
                                    <svg class="w-8 h-8 mb-2 text-black dark:text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                    </svg>
                                    <span class="text-xs font-extrabold text-black dark:text-white">Tidak ada foto bukti</span>
                                </div>
                            @endif
                        </div>
                    </div>
```
- Arti: Menampilkan foto lampiran dari penyewa yang bisa diklik langsung untuk dibuka di tab baru, atau kotak placeholder bergaris putus-putus jika penyewa tidak mengunggah foto.
- Fungsi: Memuat file dari `asset('storage/' . $keluhan->foto_bukti)` dengan `rel="noopener noreferrer"` dan efek zoom halus `hover:scale-105`.
- Kegunaan: Memverifikasi tingkat kerusakan (misalnya kebocoran atau kunci rusak) secara visual.
- Manfaat & Dampak: Seluruh gambar dibungkus `<a>`, jadi di HP admin bisa langsung mengetuk gambar tanpa perlu mencari tombol overlay seperti di `pengeluaran/show.blade.php`.

#### Baris 113-165: Form tanggapan admin dan penutup
```blade
                    <!-- Form Tanggapan Admin -->
                    <div class="mt-8 pt-8 border-t border-slate-100 dark:border-slate-800">
                        <h4 class="text-lg font-extrabold text-slate-800 dark:text-slate-100 mb-4">
                            Berikan Tanggapan & Perbarui Status
                        </h4>

                        <form action="{{ route('admin.keluhan.update', $keluhan) }}" method="POST" class="space-y-6">
                            @csrf
                            @method('PUT')

                            <!-- Status Dropdown -->
                            <div class="max-w-xs">
                                <label for="status" class="admin-label">Status Tindak Lanjut</label>
                                <select name="status" id="status" class="admin-select w-full @error('status') border-red-500 @enderror" required>
                                    @if($keluhan->status === 'pending')
                                        <option value="pending" {{ old('status', $keluhan->status) === 'pending' ? 'selected' : '' }}>PENDING</option>
                                    @endif
                                    <option value="diproses" {{ old('status', $keluhan->status) === 'diproses' ? 'selected' : '' }}>DIPROSES</option>
                                    <option value="selesai" {{ old('status', $keluhan->status) === 'selesai' ? 'selected' : '' }}>SELESAI</option>
                                </select>
                                @error('status')
                                    <p class="text-red-500 text-xs mt-1 font-semibold">{{ $message }}</p>
                                @enderror
                            </div>

                            <!-- Tanggapan Admin Textarea -->
                            <div>
                                <label for="tanggapan_admin" class="admin-label">Tanggapan / Respon Pengelola</label>
                                <textarea name="tanggapan_admin" id="tanggapan_admin" rows="4" 
                                    class="admin-input @error('tanggapan_admin') border-red-500 @enderror" 
                                    placeholder="Jelaskan tindakan yang akan atau telah dilakukan (contoh: kran toilet rusak sedang diproses teknisi atau telah diperbaiki)..." required>{{ old('tanggapan_admin', $keluhan->tanggapan_admin) }}</textarea>
                                @error('tanggapan_admin')
                                    <p class="text-red-500 text-xs mt-1 font-semibold">{{ $message }}</p>
                                @enderror
                            </div>

                            <!-- Action Buttons -->
                            <div class="flex items-center justify-end gap-3 pt-4 border-t border-slate-100 dark:border-slate-800">
                                <a href="{{ route('admin.keluhan.index') }}" class="admin-btn-secondary">
                                    Batal
                                </a>
                                <button type="submit" class="admin-btn-primary">
                                    Simpan Tanggapan
                                </button>
                            </div>
                        </form>
                    </div>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Form `PUT` menuju `admin.keluhan.update` berisi dropdown `status` (dengan opsi `pending` hanya tampil saat status sekarang masih `pending`), textarea wajib `tanggapan_admin`, serta tombol Batal dan Simpan Tanggapan.
- Fungsi: Menyertakan `@csrf` dan `@method('PUT')`. Kedua field mempertahankan input lama via `old()` dengan fallback nilai `$keluhan` saat ini dan menampilkan `@error` masing-masing.
- Kegunaan: Memperbarui status penyelesaian pengaduan dan mencatat respon tertulis yang bisa dibaca penyewa di portalnya.
- Manfaat & Dampak: Menyembunyikan opsi `pending` setelah status berubah membuat alur keluar dari `pending` bersifat satu arah di UI (meskipun dari `selesai` masih bisa dipilih kembali ke `diproses`). Kelas `@error` pada baris 126 dan 142 memakai `border-red-500` tanpa `!` (`!border-red-500`), jadi bisa kalah prioritas jika `.admin-select`/`.admin-input` sudah mendefinisikan border tebal sendiri.

**Catatan Baris Kritis**
- Baris 119-121: Form mutasi sudah memakai `@csrf` dan `@method('PUT')`.
- Baris 127-129: Pembatasan opsi `pending` hanya di level tampilan; transisi status tetap harus divalidasi di `KeluhanController::update()`.
- Baris 98: `foto_bukti` diakses langsung dari disk publik `storage/` (tidak diproteksi autentikasi).

---

## `resources/views/admin/guest-chats/index.blade.php` (556 baris)

**Konteks File**
Halaman obrolan langsung admin dengan calon penyewa (guest) yang dikembalikan oleh `App\Http\Controllers\Admin\GuestChatController::index()` lewat `return view('admin.guest-chats.index')` tanpa membawa data awal. Seluruh isi daftar percakapan, pesan, pengiriman balasan, penutupan, dan penghapusan dijalankan oleh skrip vanilla JavaScript di dalam file ini lewat 5 endpoint JSON (`listThreads`, `fetchMessages`, `sendMessage`, `closeThread`, `destroy`). File ini juga memakai helper global `window.brutalistConfirm` dan `window.showToast` dari `resources/views/layouts/app.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-31: Layout, header, dan kolom kiri daftar thread
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Obrolan Guest (Calon Penyewa)') }}
        </h2>
    </x-slot>

    <div class="py-12 text-black dark:text-white">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                
                <!-- Left Column: Chat Threads List -->
                <div class="lg:col-span-1 flex flex-col">
                    <div class="admin-card flex-1 flex flex-col min-h-[500px]">
                        <div class="border-b-2 border-black dark:border-white pb-3 mb-4">
                            <h3 class="text-sm font-black uppercase tracking-wider">Daftar Pertanyaan Guest</h3>
                            <p class="admin-subtitle">Pengunjung publik yang menanyakan informasi kost.</p>
                        </div>

                        <!-- Threads List Scrollable Container -->
                        <div id="threads-container" class="flex-grow overflow-y-auto space-y-3 pr-1 max-h-[520px]">
                            <!-- Loadings/Threads render here via JS -->
                            <div class="text-center py-12 text-xs font-bold text-slate-400 uppercase tracking-widest">
                                Memuat daftar chat...
                            </div>
                        </div>

                        <!-- Pagination Container -->
                        <div id="threads-pagination-container" class="mt-4 pt-3 border-t-2 border-black dark:border-white shrink-0"></div>
                    </div>
                </div>
```
- Arti: Membuka grid 3 kolom dengan kolom kiri (1 kolom di desktop) berisi wadah scrollable `#threads-container` bertuliskan "Memuat daftar chat..." dan wadah paginasi kosong `#threads-pagination-container`.
- Fungsi: Kedua `<div>` ber-ID ini menjadi target injeksi DOM bagi `renderThreads()` dan `renderPagination()`. Tinggi panel dijaga minimal `500px` dengan daftar yang bisa digulir hingga `max-h-[520px]`.
- Kegunaan: Menampilkan daftar calon penyewa yang pernah mengirim pertanyaan dari halaman publik (10 thread per halaman dari `GuestChatController::listThreads()`).
- Manfaat & Dampak: Tidak ada data sensitif yang langsung ditanam di HTML awal; daftar baru ditarik lewat `fetch` setelah event `DOMContentLoaded`.

#### Baris 33-68: Kolom kanan - state kosong dan header panel obrolan aktif
```blade
                <!-- Right Column: Active Chat Box -->
                <div class="lg:col-span-2 flex flex-col">
                    <!-- State A: No Chat Selected -->
                    <div id="no-active-chat" class="admin-card flex-1 min-h-[500px] flex flex-col justify-center items-center text-center p-8 bg-slate-50 dark:bg-slate-900 border-4 border-dashed border-black dark:border-white">
                        <span class="text-4xl mb-3">💬</span>
                        <h4 class="font-black uppercase tracking-wider text-xs sm:text-sm">Pilih Obrolan</h4>
                        <p class="text-[11px] font-bold text-slate-500 dark:text-slate-400 mt-1 max-w-xs leading-relaxed">
                            Silakan klik salah satu nama guest di panel sebelah kiri untuk memulai sesi tanya jawab secara langsung.
                        </p>
                    </div>

                    <!-- State B: Active Chat Window -->
                    <div id="active-chat-panel" class="admin-card flex-grow min-h-[500px] flex flex-col hidden">
                        <!-- Chat Header -->
                        <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3 border-b-4 border-black dark:border-white pb-4 mb-4 shrink-0">
                            <div>
                                <h3 id="chat-header-name" class="text-sm sm:text-base font-black uppercase tracking-wider">-</h3>
                                <p id="chat-header-phone" class="text-xs font-bold text-slate-500 dark:text-slate-400 mt-0.5">-</p>
                            </div>
                            
                            <!-- Action Buttons -->
                            <div class="flex flex-wrap gap-2">
                                <a id="chat-wa-link" href="#" target="_blank" rel="noopener noreferrer"
                                   class="inline-block px-2.5 py-1.5 bg-green-500 hover:bg-green-600 text-white border-2 border-black dark:border-white font-black text-[10px] uppercase tracking-wider shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] hover:translate-x-[1px] hover:translate-y-[1px] hover:shadow-[1px_1px_0px_0px_#000000] dark:hover:shadow-[1px_1px_0px_0px_#ffffff] transition">
                                    📲 Hubungi WA
                                </a>
                                <button type="button" id="close-thread-btn" 
                                        class="px-2.5 py-1.5 bg-yellow-400 hover:bg-yellow-300 text-black border-2 border-black dark:border-white font-black text-[10px] uppercase tracking-wider shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] hover:translate-x-[1px] hover:translate-y-[1px] hover:shadow-[1px_1px_0px_0px_#000000] dark:hover:shadow-[1px_1px_0px_0px_#ffffff] transition cursor-pointer">
                                    🔒 Tandai Selesai
                                </button>
                                <button type="button" id="delete-thread-btn" 
                                        class="px-2.5 py-1.5 bg-red-500 hover:bg-red-600 text-white border-2 border-black dark:border-white font-black text-[10px] uppercase tracking-wider shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] hover:translate-x-[1px] hover:translate-y-[1px] hover:shadow-[1px_1px_0px_0px_#000000] dark:hover:shadow-[1px_1px_0px_0px_#ffffff] transition cursor-pointer">
                                    🗑️ Hapus
                                </button>
                            </div>
                        </div>
```
- Arti: Kolom kanan (2 kolom di desktop) punya dua panel yang saling bergantian: `#no-active-chat` (tampil awal) dan `#active-chat-panel` (tersembunyi lewat `hidden`). Header panel aktif memuat nama guest, nomor HP, tautan "Hubungi WA", tombol "Tandai Selesai", dan tombol "Hapus".
- Fungsi: JavaScript menukar kelas `hidden` antara kedua panel saat admin mengklik thread atau menghapus thread. Tautan `#chat-wa-link` sudah memasang `target="_blank" rel="noopener noreferrer"`.
- Kegunaan: Menyediakan kontrol percakapan di satu baris atas, termasuk jalan pintas memindahkan obrolan ke WhatsApp.
- Manfaat & Dampak: Kedua tombol aksi memakai `type="button"` agar tidak memicu perilaku submit tak sengaja.

#### Baris 70-94: Wadah pesan, alert obrolan ditutup, dan input balasan
```blade
                        <!-- Chat Messages Container -->
                        <div id="chat-messages-container" class="flex-grow overflow-y-auto p-4 space-y-4 bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white min-h-[300px] max-h-[360px] flex flex-col">
                            <!-- Messages render dynamically -->
                        </div>

                        <!-- Alert Closed Thread -->
                        <div id="chat-closed-alert" class="hidden bg-red-100 dark:bg-slate-800 text-red-600 dark:text-red-400 border-4 border-black dark:border-white p-2.5 text-center text-xs font-black uppercase tracking-wider my-3 shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]">
                            🔒 Obrolan ini telah ditutup secara permanen.
                        </div>

                        <!-- Admin Input Form -->
                        <div id="admin-chat-input-container" class="mt-4 flex gap-3 items-center shrink-0">
                            <input type="text" id="admin-message-input" placeholder="Tulis balasan pesan Anda..." autocomplete="off" maxlength="1000"
                                   class="flex-grow px-3 py-2.5 border-4 border-black bg-white dark:bg-slate-950 text-xs sm:text-sm font-bold text-black dark:text-white placeholder-slate-400 focus:outline-none focus:ring-4 focus:ring-yellow-400">
                            <button id="admin-send-btn"
                                    class="bg-black dark:bg-yellow-400 hover:bg-yellow-400 dark:hover:bg-yellow-400 text-white dark:text-black font-black h-[48px] px-5 border-4 border-black dark:border-white shadow-[3px_3px_0px_0px_#000000] dark:shadow-[3px_3px_0px_0px_#ffffff] active:translate-x-[1px] active:translate-y-[1px] active:shadow-[2px_2px_0px_0px_#000000] dark:active:shadow-[2px_2px_0px_0px_#ffffff] transition text-xs uppercase tracking-wider cursor-pointer">
                                Kirim ✈️
                            </button>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>
```
- Arti: Area scrollable `#chat-messages-container` (tinggi 300-360px), banner `#chat-closed-alert` yang tersembunyi, serta baris input teks `#admin-message-input` (`maxlength="1000"`) dan tombol `#admin-send-btn`.
- Fungsi: Saat status thread `'closed'`, JS menyembunyikan `#admin-chat-input-container` dan menampilkan `#chat-closed-alert`. Baris input tidak dibungkus tag `<form>`; pengiriman diatur lewat listener klik tombol dan tombol Enter.
- Kegunaan: Tempat admin membaca riwayat pesan dan mengetik balasan hingga 1.000 karakter.
- Manfaat & Dampak: Batas `maxlength="1000"` di HTML lebih ketat daripada validasi backend `max:2000` (`GuestChatController.php:107`). Selain itu, teks alert baris 77 menyebut "telah ditutup secara permanen", padahal di backend `GuestChatController::sendMessage()` (baris 116-120) akan membuka kembali thread yang `closed` menjadi `active` bila menerima request POST balasan secara langsung.

#### Baris 96-118: Pembuka IIFE dan caching referensi DOM
```html
    <!-- Modularized JavaScript Engine -->
    <script>
    (function () {
        'use strict';

        // DOM Elements
        const threadsContainer = document.getElementById('threads-container');
        const paginationContainer = document.getElementById('threads-pagination-container');
        const noActiveChat = document.getElementById('no-active-chat');
        const activeChatPanel = document.getElementById('active-chat-panel');
        
        const chatHeaderName = document.getElementById('chat-header-name');
        const chatHeaderPhone = document.getElementById('chat-header-phone');
        const chatWaLink = document.getElementById('chat-wa-link');
        const closeThreadBtn = document.getElementById('close-thread-btn');
        const deleteThreadBtn = document.getElementById('delete-thread-btn');
        
        const msgContainer = document.getElementById('chat-messages-container');
        const adminMsgInput = document.getElementById('admin-message-input');
        const adminSendBtn = document.getElementById('admin-send-btn');
        const adminInputContainer = document.getElementById('admin-chat-input-container');
        const closedAlert = document.getElementById('chat-closed-alert');
```
- Arti: Membungkus seluruh skrip dalam IIFE (Immediately Invoked Function Expression) bermode ketat `'use strict'`, lalu menyimpan referensi 14 elemen DOM ke dalam konstanta.
- Fungsi: IIFE mencegah seluruh variabel state (`activeThreadId`, `pollGeneration`, dll.) bocor ke scope global `window`. Karena `<script>` diletakkan di bawah markup HTML, seluruh `document.getElementById` langsung menemukan elemennya saat dieksekusi.
- Kegunaan: Menghindari query DOM berulang kali setiap kali polling berjalan.
- Manfaat & Dampak: Isolasi scope mencegah tabrakan nama variabel dengan skrip lain seperti Alpine.js atau widget chat publik.

#### Baris 119-129: State aplikasi dan konstanta interval polling
```js
        // Application State
        let activeThreadId = null;
        let lastMsgId = 0;
        let msgPollTimeout = null;
        let isSending = false;
        let currentThreadsPage = 1;
        let pollGeneration = 0;
        let currentPollInterval = 4000;
        const MIN_POLL_INTERVAL = 4000;
        const MAX_POLL_INTERVAL = 8000;
        let emptyPollCount = 0;
```
- Arti: Mendeklarasikan 10 variabel/konstanta pengendali siklus hidup chat: ID thread aktif, ID pesan terakhir, handle timer, flag pengiriman, halaman daftar thread, counter `pollGeneration`, serta pengaturan jeda polling 4.000 ms (4 detik) hingga 8.000 ms (8 detik).
- Fungsi: `lastMsgId` dipakai sebagai cursor `?after=` agar server hanya mengirim pesan baru. `pollGeneration` bertambah setiap kali siklus polling lama perlu dibatalkan (ganti thread, kirim pesan, tutup/hapus thread, atau pindah tab). `emptyPollCount` menghitung berapa kali berturut-turut polling tidak mendapat pesan baru.
- Kegunaan: Mengatur sinkronisasi real-time secara hemat bandwidth sekaligus mencegah pesan dari thread lama nyasar ke thread baru.
- Manfaat & Dampak: Kombinasi `pollGeneration` + `clearTimeout(msgPollTimeout)` menangani race condition yang sering terjadi ketika respons jaringan dari request lama tiba lebih lambat daripada request baru.

#### Baris 131-144: Helper `escapeHtml(text)` untuk pencegahan XSS
```js
        /**
         * Helper: Escape HTML special characters to prevent XSS
         */
        function escapeHtml(text) {
            if (text === null || text === undefined) return '';
            const map = {
                '&': '&amp;',
                '<': '&lt;',
                '>': '&gt;',
                '"': '&quot;',
                "'": '&#039;'
            };
            return String(text).replace(/[&<>"']/g, (m) => map[m]);
        }
```
- Arti: Fungsi utilitas yang mengubah lima karakter khusus HTML (`&`, `<`, `>`, `"`, `'`) menjadi entitas aman sebelum string dimasukkan ke `innerHTML`.
- Fungsi: Mengembalikan string kosong bila `text` bernilai `null` atau `undefined`, mengonversi tipe lain (seperti angka atau boolean) lewat `String(text)`, lalu mengganti semua kemunculan lima karakter tersebut menggunakan regex global `/[&<>"']/g`.
- Kegunaan: Melindungi panel admin dari serangan Stored XSS yang dikirim pengunjung publik lewat kolom nama, nomor HP, atau isi pesan chat.
- Manfaat & Dampak: Karena nama dan pesan berasal dari pengunjung anonim tanpa login, kelima karakter ini wajib di-escape setiap kali disisipkan ke dalam template literal `innerHTML`. Urutan penggantian satu kali jalan (single-pass regex) juga aman dari double-escaping `'` atau `"` menjadi `&amp;quot;`.

#### Baris 146-163: `fetchThreads(page = 1)`
```js
        /**
         * Fetch thread list from server
         */
        async function fetchThreads(page = 1) {
            currentThreadsPage = page;
            try {
                const res = await fetch(`{{ route("admin.guest-chats.threads") }}?page=${page}`, {
                    headers: { 'Accept': 'application/json' }
                });
                if (!res.ok) throw new Error(`HTTP Error: ${res.status}`);
                
                const data = await res.json();
                renderThreads(data.threads.data);
                renderPagination(data.threads);
            } catch (e) {
                console.error('Error fetching threads:', e);
            }
        }
```
- Arti: Mengambil daftar thread terpaginasi dari route `admin.guest-chats.threads` untuk nomor halaman tertentu, lalu memanggil `renderThreads` dan `renderPagination`.
- Fungsi: URL dasar dihasilkan oleh helper Blade `{{ route("admin.guest-chats.threads") }}`. Header `Accept: application/json` memastikan Laravel membalas JSON jika terjadi error autentikasi (401). Jika `fetch` gagal atau status HTTP bukan 2xx, error hanya dicatat ke `console.error`.
- Kegunaan: Dipakai saat muat awal, klik paginasi, ganti thread, setelah kirim/tutup/hapus, serta refresh otomatis setiap 10 detik.
- Manfaat & Dampak: Bila terjadi error pada muat pertama (misalnya koneksi putus atau sesi habis), `threadsContainer` akan terus menampilkan teks "Memuat daftar chat..." tanpa pesan error atau tombol coba ulang.

#### Baris 165-205: `renderThreads(threads)`
```js
        /**
         * Render threads to side panel
         */
        function renderThreads(threads) {
            if (!threads || threads.length === 0) {
                threadsContainer.innerHTML = '<div class="text-center py-12 text-xs font-bold text-slate-400 dark:text-slate-500 uppercase tracking-widest">Tidak ada obrolan guest.</div>';
                return;
            }

            threadsContainer.innerHTML = '';
            threads.forEach(t => {
                const isSelected = activeThreadId === t.id;
                const card = document.createElement('div');
                card.className = `p-3.5 border-4 border-black dark:border-white shadow-[3px_3px_0px_0px_#000000] dark:shadow-[3px_3px_0px_0px_#ffffff] transition cursor-pointer hover:bg-slate-50 dark:hover:bg-slate-800 relative
                    ${isSelected ? 'bg-yellow-400 dark:bg-yellow-400 text-black dark:text-black font-extrabold shadow-[1px_1px_0px_0px_#000000] translate-x-[2px] translate-y-[2px]' : 'bg-white dark:bg-slate-900 text-black dark:text-white'}`;
                
                card.addEventListener('click', () => selectThread(t));

                const unreadBadge = t.unread_count > 0 
                    ? `<span class="absolute top-2 right-2 px-1.5 py-0.5 bg-red-500 text-white font-black text-[9px] border border-black shadow-[1px_1px_0px_0px_#000000] rounded-none">${t.unread_count}</span>` 
                    : '';

                const statusSymbol = t.status === 'closed' ? '🔒' : '⚡';

                // Robust XSS escaping on all dynamic properties
                card.innerHTML = `
                    <div class="pr-6">
                        <div class="flex justify-between items-center mb-1">
                            <h4 class="text-xs font-black uppercase tracking-wider truncate max-w-[150px]">${escapeHtml(t.name)}</h4>
                            <span class="text-[9px] font-black opacity-60">${escapeHtml(t.updated_at)}</span>
                        </div>
                        <p class="text-[10px] font-bold text-slate-500 dark:text-slate-400 truncate mb-1.5">${escapeHtml(t.no_hp)}</p>
                        <p class="text-[10px] truncate ${isSelected ? 'text-black opacity-90' : 'text-slate-400 dark:text-slate-300'}">
                            <span class="mr-0.5 text-xs">${statusSymbol}</span> ${escapeHtml(t.last_message)}
                        </p>
                    </div>
                    ${unreadBadge}
                `;
                threadsContainer.appendChild(card);
            });
        }
```
- Arti: Membangun ulang kartu-kartu daftar thread di kolom kiri, menandai kartu yang sedang aktif dengan latar kuning `bg-yellow-400`, serta menampilkan badge merah `unread_count` bila ada pesan belum dibaca.
- Fungsi: Menggunakan `card.addEventListener('click', () => selectThread(t))` sehingga tidak ada atribut inline `onclick="..."` yang rentan injeksi tanda kutip. Semua string dinamis dari guest (`t.name`, `t.updated_at`, `t.no_hp`, `t.last_message`) dilewatkan ke `escapeHtml()`. `statusSymbol` hanya memilih dua literal statis (`'🔒'` atau `'⚡'`).
- Kegunaan: Memperbarui preview pesan terakhir dan hitungan pesan belum dibaca setiap kali `fetchThreads()` selesai.
- Manfaat & Dampak: Satu properti yang tidak dibungkus `escapeHtml()` adalah `${t.unread_count}` di baris 184 (aman selama backend selalu mengembalikan integer dari `withCount`, meski `Number(t.unread_count)` atau `escapeHtml()` lebih defensif). Selain itu, `threadsContainer.innerHTML = ''` menghancurkan seluruh node lama setiap 10 detik (tidak membocorkan listener karena node ikut dibuang oleh GC).

#### Baris 207-250: `renderPagination(paginator)` dan event delegation
```js
        /**
         * Render pagination with Event Delegation
         */
        function renderPagination(paginator) {
            if (!paginationContainer) return;
            if (paginator.last_page <= 1) {
                paginationContainer.innerHTML = '';
                return;
            }

            paginationContainer.innerHTML = `
                <div class="flex items-center justify-between gap-2">
                    ${paginator.current_page > 1 ? `
                        <button data-page="${paginator.current_page - 1}" class="js-page-btn px-2 py-1 bg-white dark:bg-slate-800 text-black dark:text-white border-2 border-black dark:border-white font-black text-[10px] uppercase shadow-[1.5px_1.5px_0px_0px_#000000] dark:shadow-[1.5px_1.5px_0px_0px_#ffffff] hover:bg-[#FACC15] hover:text-black transition cursor-pointer">
                            ◀
                        </button>
                    ` : `
                        <span class="px-2 py-1 bg-gray-100 dark:bg-slate-900 text-gray-400 dark:text-gray-600 border-2 border-black dark:border-slate-700 font-black text-[10px] uppercase cursor-not-allowed select-none">◀</span>
                    `}

                    <span class="text-[10px] font-black uppercase tracking-wider text-black dark:text-white">
                        Hal ${paginator.current_page} / ${paginator.last_page}
                    </span>

                    ${paginator.current_page < paginator.last_page ? `
                        <button data-page="${paginator.current_page + 1}" class="js-page-btn px-2 py-1 bg-white dark:bg-slate-800 text-black dark:text-white border-2 border-black dark:border-white font-black text-[10px] uppercase shadow-[1.5px_1.5px_0px_0px_#000000] dark:shadow-[1.5px_1.5px_0px_0px_#ffffff] hover:bg-[#FACC15] hover:text-black transition cursor-pointer">
                            ▶
                        </button>
                    ` : `
                        <span class="px-2 py-1 bg-gray-100 dark:bg-slate-900 text-gray-400 dark:text-gray-600 border-2 border-black dark:border-slate-700 font-black text-[10px] uppercase cursor-not-allowed select-none">▶</span>
                    `}
                </div>
            `;
        }

        // Handle pagination click via Delegation
        if (paginationContainer) {
            paginationContainer.addEventListener('click', function (e) {
                const btn = e.target.closest('.js-page-btn');
                if (btn && btn.dataset.page) {
                    fetchThreads(parseInt(btn.dataset.page, 10));
                }
            });
        }
```
- Arti: Merender navigasi panah kiri/kanan beserta label `Hal X / Y` jika halaman lebih dari 1, lalu memasang satu listener klik permanen di induk `paginationContainer`.
- Fungsi: `e.target.closest('.js-page-btn')` menangkap klik pada tombol panah yang baru disisipkan lewat `innerHTML`, membaca `dataset.page`, mengubahnya ke integer basis 10, dan memanggil `fetchThreads()`.
- Kegunaan: Memungkinkan admin menelusuri riwayat obrolan guest di halaman berikutnya tanpa reload penuh.
- Manfaat & Dampak: Event delegation cukup dipasang sekali di awal sehingga tidak menumpuk listener setiap kali daftar thread direfresh.

#### Baris 252-291: `selectThread(thread)` (pindah thread dan sanitasi tautan WA)
```js
        /**
         * Select and open thread
         */
        function selectThread(thread) {
            pollGeneration++;
            if (msgPollTimeout) {
                clearTimeout(msgPollTimeout);
                msgPollTimeout = null;
            }
            activeThreadId = thread.id;
            lastMsgId = 0;
            currentPollInterval = MIN_POLL_INTERVAL;
            emptyPollCount = 0;
            msgContainer.innerHTML = '<div class="text-center py-12 text-xs font-bold text-slate-400 uppercase tracking-widest">Memuat pesan...</div>';
            
            noActiveChat.classList.add('hidden');
            activeChatPanel.classList.remove('hidden');
            
            chatHeaderName.textContent = thread.name;
            chatHeaderPhone.textContent = thread.no_hp;
            
            let waNumber = (thread.no_hp || '').replace(/[^0-9]/g, '');
            if (waNumber.startsWith('0')) {
                waNumber = '62' + waNumber.substring(1);
            }
            chatWaLink.href = `https://wa.me/${waNumber}?text=Halo%20Kak%20${encodeURIComponent(thread.name)},%20saya%20Admin%20Asri%20Boarding%20House.%20Ada%20yang%20bisa%20kami%20bantu%20terkait%20pertanyaan%20Kakak%20sebelumnya%3F%20Terima%20kasih.`;
            
            if (thread.status === 'closed') {
                closedAlert.classList.remove('hidden');
                closeThreadBtn.classList.add('hidden');
                if (adminInputContainer) adminInputContainer.classList.add('hidden');
            } else {
                closedAlert.classList.add('hidden');
                closeThreadBtn.classList.remove('hidden');
                if (adminInputContainer) adminInputContainer.classList.remove('hidden');
            }

            fetchThreads(currentThreadsPage);
            pollMessages();
        }
```
- Arti: Membuka obrolan yang diklik admin, membatalkan polling thread sebelumnya, mengisi header dan link WhatsApp, mengatur tampilan status aktif/tertutup, lalu memuat ulang daftar thread dan memulai polling pesan.
- Fungsi: `pollGeneration++` dan `clearTimeout` langsung menghentikan timer lama. Header nama dan nomor HP ditulis lewat `textContent` (bukan `innerHTML`), jadi mustahil memicu XSS. Nomor WhatsApp dibersihkan dengan `.replace(/[^0-9]/g, '')` dan awalan `0` diubah menjadi `62`; skema URL dikunci ke `https://wa.me/` sehingga input guest tidak bisa menyisipkan `javascript:`. Nama guest di dalam parameter `?text=` di-encode dengan `encodeURIComponent(thread.name)`.
- Kegunaan: Menyiapkan jendela chat kanan segera setelah admin memilih satu calon penyewa.
- Manfaat & Dampak: Di baris 289-290, `fetchThreads(currentThreadsPage)` dipanggil bersamaan dengan `pollMessages()` tanpa menunggu `pollMessages()` selesai. Padahal penandaan pesan sebagai terbaca (`is_read = true`) terjadi di dalam `GuestChatController::fetchMessages()`. Akibatnya, jika `fetchThreads` selesai lebih dulu daripada `pollMessages`, badge merah angka unread pada thread yang baru diklik masih tetap tampil sampai siklus refresh 10 detik berikutnya. Selain itu, jika `thread.no_hp` kosong maka `chatWaLink.href` menjadi `https://wa.me/?text=...`, dan jika `thread.name` null maka muncul kata `null` di sapaan WA.

#### Baris 293-317: `pollMessages()` bagian 1 - guard, snapshot generasi, dan fetch
```js
        /**
         * Message Polling Engine with exponential backoff
         */
        async function pollMessages() {
            if (!activeThreadId) return;
            const threadIdAtRequest = activeThreadId;
            const generationAtRequest = pollGeneration;

            if (document.visibilityState === 'hidden') {
                msgPollTimeout = setTimeout(pollMessages, MIN_POLL_INTERVAL);
                return;
            }

            try {
                const res = await fetch(`/admin/guest-chats/${threadIdAtRequest}/messages?after=${lastMsgId}`, {
                    headers: { 'Accept': 'application/json' }
                });
                
                if (!res.ok) throw new Error(`HTTP ${res.status}`);

                const data = await res.json();
                
                // Discard stale responses from previous thread switches
                if (pollGeneration !== generationAtRequest || activeThreadId !== threadIdAtRequest) return;
```
- Arti: Mengambil pesan baru secara inkremental (`?after=${lastMsgId}`) untuk thread aktif, melewati request saat tab tersembunyi, dan membuang respons yang sudah basi.
- Fungsi: Menyalin `activeThreadId` dan `pollGeneration` ke konstanta lokal sebelum `await`. Setelah `fetch` dan `res.json()` selesai, baris 316 membandingkan apakah `pollGeneration` atau `activeThreadId` sudah berubah di tengah jalan; jika ya, fungsi langsung `return` tanpa menyentuh DOM maupun `lastMsgId`. Pada `lastMsgId === 0`, backend mengembalikan 50 pesan terakhir secara kronologis.
- Kegunaan: Menjaga pesan dari thread A tidak pernah tercampur ke jendela thread B ketika admin mengklik beberapa thread secara cepat di koneksi lambat.
- Manfaat & Dampak: Berbeda dengan baris 152 yang memakai `{{ route(...) }}`, URL baris 307 ditulis hardcode `/admin/guest-chats/${threadIdAtRequest}/messages`. Jika aplikasi dipasang di subdirektori (misalnya `http://localhost/asri-boarding-house/public`), path absolut ini akan mengarah ke root domain dan gagal 404. Pola hardcode yang sama muncul juga di baris 400 (`/send`), 439 (`/close`), dan 475 (`DELETE`).

#### Baris 318-361: `pollMessages()` bagian 2 - render pesan, sentinel penutup, dan backoff
```js
                if (data.messages && data.messages.length > 0) {
                    if (lastMsgId === 0) msgContainer.innerHTML = '';

                    data.messages.forEach(msg => {
                        if (msg.message === '___CHAT_CLOSED___') {
                            const sysMsg = document.createElement('div');
                            sysMsg.className = 'w-full text-center py-1 text-[9px] font-black text-slate-400 uppercase tracking-widest my-1 border-t border-b border-dashed border-slate-300 dark:border-slate-700';
                            sysMsg.textContent = '🔒 Chat ditutup oleh Admin';
                            msgContainer.appendChild(sysMsg);
                        } else {
                            msgContainer.appendChild(renderMessage(msg));
                        }
                        lastMsgId = msg.id;
                    });
                    msgContainer.scrollTop = msgContainer.scrollHeight;

                    currentPollInterval = MIN_POLL_INTERVAL;
                    emptyPollCount = 0;
                } else {
                    if (lastMsgId === 0) {
                        msgContainer.innerHTML = '<div class="text-center py-12 text-xs font-bold text-slate-400 dark:text-slate-500 uppercase tracking-widest italic">Belum ada obrolan. Balas di bawah untuk menyapa.</div>';
                    }

                    emptyPollCount++;
                    if (emptyPollCount >= 3) {
                        currentPollInterval = Math.min(currentPollInterval + 2000, MAX_POLL_INTERVAL);
                    }
                }

                if (data.status === 'closed') {
                    closedAlert.classList.remove('hidden');
                    closeThreadBtn.classList.add('hidden');
                    if (adminInputContainer) adminInputContainer.classList.add('hidden');
                }

            } catch (e) {
                console.error('Error polling messages:', e);
                currentPollInterval = Math.min(currentPollInterval + 4000, MAX_POLL_INTERVAL);
            } finally {
                if (pollGeneration === generationAtRequest && activeThreadId === threadIdAtRequest) {
                    msgPollTimeout = setTimeout(pollMessages, currentPollInterval);
                }
            }
        }
```
- Arti: Menambahkan pesan baru ke DOM (membedakan penanda khusus `___CHAT_CLOSED___`), menggulir otomatis ke bawah, memperlambat interval polling saat tidak ada pesan baru atau saat error, lalu menjadwalkan polling berikutnya di `finally`.
- Fungsi: Jika pesan baru ada, `currentPollInterval` dikembalikan ke 4.000 ms dan `emptyPollCount` di-reset ke 0. Jika kosong sebanyak 3 kali berturut-turut, interval naik `+ 2000` ms per siklus (4s -> 6s -> mentok 8s). Jika terjadi error, interval langsung ditambah `+ 4000` ms hingga maksimal 8s. Blok `finally` hanya memasang `setTimeout` baru jika generasi dan thread masih sama, sehingga mencegah terbentuknya dua rantai polling sekaligus.
- Kegunaan: Menghemat beban server saat percakapan sedang sepi, tetapi langsung responsif kembali begitu ada pesan masuk.
- Manfaat & Dampak: Ada tiga detail menarik di blok ini. Pertama, komentar di baris 294 menyebut "exponential backoff", padahal rumus aktual di baris 343 adalah kenaikan linear (`+ 2000` ms). Kedua, pengecekan `msg.message === '___CHAT_CLOSED___'` (baris 322) tidak memeriksa `msg.sender_type === 'admin'`; jika pengunjung publik mengetik teks persis `___CHAT_CLOSED___`, layar admin akan merendernya sebagai garis sistem "Chat ditutup oleh Admin" (meski kolom input tetap terbuka karena `data.status` masih `'active'`). Ketiga, `msgContainer.scrollTop = msgContainer.scrollHeight` selalu menarik tampilan ke bawah setiap ada pesan baru, meskipun admin sedang menggulir ke atas membaca pesan lama.

#### Baris 363-385: `renderMessage(msg)`
```js
        /**
         * Render Chat Message Bubble
         */
        function renderMessage(msg) {
            const isAdmin = msg.sender_type === 'admin';
            const bubble = document.createElement('div');
            bubble.className = `flex ${isAdmin ? 'justify-end' : 'justify-start'} w-full mb-1`;
            
            const bubbleClass = isAdmin 
                ? 'bg-yellow-400 text-black border-2 border-black shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]' 
                : 'bg-white text-black border-2 border-black shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]';

            bubble.innerHTML = `
                <div class="max-w-[75%] px-3.5 py-2.5 text-xs font-bold leading-normal ${bubbleClass}">
                    <p class="text-[9px] uppercase font-black opacity-70 mb-1 ${isAdmin ? 'text-black' : 'text-yellow-600'}">
                        ${escapeHtml(msg.sender_name)}
                    </p>
                    <p class="break-words font-medium leading-relaxed whitespace-pre-wrap">${escapeHtml(msg.message)}</p>
                    <p class="text-[8px] text-right font-black opacity-60 mt-1">${escapeHtml(msg.created_at)}</p>
                </div>
            `;
            return bubble;
        }
```
- Arti: Membuat elemen gelembung chat: kuning rata kanan untuk admin, putih rata kiri untuk guest, dengan lebar maksimal 75%.
- Fungsi: Seluruh isi dinamis (`msg.sender_name`, `msg.message`, `msg.created_at`) dibungkus `escapeHtml()`. Kelas `break-words` mencegah kata atau URL panjang merusak lebar panel, sementara `whitespace-pre-wrap` menjaga spasi dan baris baru.
- Kegunaan: Menampilkan setiap pesan dalam format percakapan yang mudah dibedakan antara pengelola dan calon penyewa.
- Manfaat & Dampak: Semua data teks sudah di-escape sebelum masuk `innerHTML`, sehingga payload seperti `<img src=x onerror=alert(1)>` tampil sebagai teks biasa.

#### Baris 387-431: `sendMessage()`
```js
        /**
         * Send message handler
         */
        async function sendMessage() {
            if (isSending || !activeThreadId) return;
            const msg = adminMsgInput.value.trim();
            if (!msg) return;

            isSending = true;
            adminMsgInput.disabled = true;
            adminSendBtn.disabled = true;

            try {
                const response = await fetch(`/admin/guest-chats/${activeThreadId}/send`, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                        'Accept': 'application/json',
                        'X-CSRF-TOKEN': '{{ csrf_token() }}'
                    },
                    body: JSON.stringify({ message: msg })
                });

                const data = await response.json();
                if (data.success) {
                    adminMsgInput.value = '';
                    pollGeneration++;
                    currentPollInterval = MIN_POLL_INTERVAL;
                    emptyPollCount = 0;
                    if (msgPollTimeout) clearTimeout(msgPollTimeout);
                    await pollMessages();
                    fetchThreads(currentThreadsPage);
                } else {
                    if (window.showToast) window.showToast(data.message || 'Gagal mengirim pesan.', 'error');
                }
            } catch (e) {
                console.error(e);
                if (window.showToast) window.showToast('Gagal mengirim pesan. Coba lagi.', 'error');
            } finally {
                isSending = false;
                adminMsgInput.disabled = false;
                adminSendBtn.disabled = false;
                adminMsgInput.focus();
            }
        }
```
- Arti: Mengirim balasan admin sebagai JSON via `POST`, mengunci input dan tombol selama pengiriman berlangsung, lalu segera memicu `pollMessages()` dan `fetchThreads()` saat berhasil.
- Fungsi: Flag `isSending` plus `disabled = true` mencegah pengiriman ganda saat admin menekan Enter atau tombol Kirim berturut-turut. Header `X-CSRF-TOKEN` diisi token Blade `{{ csrf_token() }}`. Di cabang sukses, input dikosongkan, generasi polling dinaikkan, interval di-reset ke 4 detik, dan `pollMessages()` dipanggil langsung agar pesan segera tampil tanpa menunggu timer.
- Kegunaan: Membalas pertanyaan calon penyewa tanpa reload halaman.
- Manfaat & Dampak: Token CSRF dicetak statis saat halaman dimuat pertama kali (bukan dibaca ulang dari meta tag), dan `response.json()` dipanggil tanpa mengecek `response.ok` terlebih dahulu. Jika server mengembalikan 419/422 dalam format JSON, cabang `else` akan menampilkan `data.message` lewat `window.showToast`; namun jika server mengembalikan halaman error HTML (misalnya 502/503), `response.json()` akan melempar error ke blok `catch`.

#### Baris 433-467: Listener `closeThreadBtn` (tandai selesai)
```js
        // Close thread listener
        closeThreadBtn.addEventListener('click', function () {
            if (!activeThreadId) return;
            
            const doClose = async () => {
                try {
                    const response = await fetch(`/admin/guest-chats/${activeThreadId}/close`, {
                        method: 'POST',
                        headers: {
                            'Accept': 'application/json',
                            'X-CSRF-TOKEN': '{{ csrf_token() }}'
                        }
                    });
                    const data = await response.json();
                    if (data.success) {
                        pollGeneration++;
                        currentPollInterval = MIN_POLL_INTERVAL;
                        emptyPollCount = 0;
                        if (msgPollTimeout) clearTimeout(msgPollTimeout);
                        await pollMessages();
                        fetchThreads(currentThreadsPage);
                        if (window.showToast) window.showToast('Obrolan berhasil ditandai selesai.', 'success');
                    }
                } catch (e) {
                    console.error(e);
                    if (window.showToast) window.showToast('Gagal menutup chat.', 'error');
                }
            };

            if (window.brutalistConfirm) {
                window.brutalistConfirm('Tandai Selesai', 'Tandai obrolan ini sebagai selesai/closed?', doClose, { isDanger: false });
            } else {
                doClose();
            }
        });
```
- Arti: Menutup obrolan yang sedang dibuka lewat `POST /admin/guest-chats/{id}/close` setelah meminta konfirmasi modal `window.brutalistConfirm`.
- Fungsi: Setelah `data.success`, polling dijalankan ulang agar pesan sistem `___CHAT_CLOSED___` dan status `'closed'` dari backend langsung memperbarui UI (menyembunyikan input dan tombol tutup).
- Kegunaan: Menandai pertanyaan guest sudah beres agar guest tidak lagi mengirim pesan di widget publik.
- Manfaat & Dampak: Jika `window.brutalistConfirm` tidak terdefinisi, blok `else` (baris 464-466) langsung memanggil `doClose()` tanpa konfirmasi apa pun (tidak memakai `window.confirm()`). Selain itu, tidak ada cabang `else` saat `data.success` bernilai `false`, jadi kegagalan JSON dari server (misalnya 419/404) tidak memunculkan toast error.

#### Baris 469-506: Listener `deleteThreadBtn` (hapus permanen)
```js
        // Delete thread listener
        deleteThreadBtn.addEventListener('click', function () {
            if (!activeThreadId) return;

            const doDelete = async () => {
                try {
                    const response = await fetch(`/admin/guest-chats/${activeThreadId}`, {
                        method: 'DELETE',
                        headers: {
                            'Accept': 'application/json',
                            'X-CSRF-TOKEN': '{{ csrf_token() }}'
                        }
                    });
                    const data = await response.json();
                    if (data.success) {
                        pollGeneration++;
                        activeThreadId = null;
                        if (msgPollTimeout) clearTimeout(msgPollTimeout);
                        msgPollTimeout = null;
                        
                        noActiveChat.classList.remove('hidden');
                        activeChatPanel.classList.add('hidden');
                        
                        fetchThreads(currentThreadsPage);
                        if (window.showToast) window.showToast('Obrolan berhasil dihapus.', 'success');
                    }
                } catch (e) {
                    console.error(e);
                    if (window.showToast) window.showToast('Gagal menghapus chat.', 'error');
                }
            };

            if (window.brutalistConfirm) {
                window.brutalistConfirm('Hapus Obrolan', 'Apakah Anda yakin ingin menghapus obrolan ini secara permanen?', doDelete, { isDanger: true });
            } else {
                doDelete();
            }
        });
```
- Arti: Menghapus thread beserta seluruh pesannya secara permanen lewat `DELETE /admin/guest-chats/{id}`, lalu mengembalikan panel kanan ke state kosong.
- Fungsi: Menghentikan polling (`pollGeneration++`, `activeThreadId = null`, `clearTimeout`), menukar `hidden` kembali ke `#active-chat-panel`, dan memuat ulang daftar thread.
- Kegunaan: Membersihkan obrolan spam atau percakapan lama yang tidak lagi diperlukan.
- Manfaat & Dampak: Sama seperti `closeThreadBtn`, baris 503-505 langsung menjalankan `doDelete()` tanpa dialog konfirmasi bila `window.brutalistConfirm` gagal dimuat. Untuk aksi hapus permanen, fallback `if (confirm(...)) doDelete()` jauh lebih aman. Cabang `!data.success` juga belum ditangani dengan toast error.

#### Baris 508-523: Listener input, tombol kirim, dan percepatan polling saat mengetik
```js
        // Event Listeners for Input & Sending
        adminSendBtn.addEventListener('click', sendMessage);
        adminMsgInput.addEventListener('keypress', function (e) {
            if (e.key === 'Enter') sendMessage();
        });

        adminMsgInput.addEventListener('input', function () {
            if (currentPollInterval > MIN_POLL_INTERVAL) {
                currentPollInterval = MIN_POLL_INTERVAL;
                emptyPollCount = 0;
                if (msgPollTimeout) {
                    clearTimeout(msgPollTimeout);
                    msgPollTimeout = setTimeout(pollMessages, currentPollInterval);
                }
            }
        });
```
- Arti: Menghubungkan tombol Kirim dan tombol `Enter` ke `sendMessage()`, serta membangunkan kembali interval polling ke 4 detik ketika admin mulai mengetik.
- Fungsi: Jika sebelumnya polling sedang melambat (6 atau 8 detik), event `input` mengembalikan `currentPollInterval` ke `MIN_POLL_INTERVAL` (4.000 ms), meng-nol-kan `emptyPollCount`, membatalkan timer lama, dan menjadwalkan timer baru 4 detik dari sekarang.
- Kegunaan: Membuat obrolan terasa lebih sigap saat admin aktif berinteraksi, tanpa harus selalu polling cepat ketika layar dibiarkan diam.
- Manfaat & Dampak: Event `keypress` di baris 510 secara resmi sudah deprecated di standar DOM (sebaiknya `keydown`), meski seluruh browser modern masih mendukungnya.

#### Baris 525-540: Listener `visibilitychange` (jeda saat pindah tab)
```js
        // Smart background polling & page lifecycle protection
        document.addEventListener('visibilitychange', function () {
            if (!activeThreadId) return;
            if (document.visibilityState === 'hidden') {
                pollGeneration++;
                if (msgPollTimeout) {
                    clearTimeout(msgPollTimeout);
                    msgPollTimeout = null;
                }
            } else if (document.visibilityState === 'visible') {
                pollGeneration++;
                currentPollInterval = MIN_POLL_INTERVAL;
                emptyPollCount = 0;
                pollMessages();
            }
        });
```
- Arti: Menghentikan polling pesan saat tab browser diminimalkan atau ditinggal, lalu langsung memanggil `pollMessages()` ketika admin kembali membuka tab tersebut.
- Fungsi: Saat `hidden`, `pollGeneration++` dan `clearTimeout` menghentikan siklus aktif. Saat `visible`, interval di-reset ke 4 detik dan `pollMessages()` dipanggil langsung tanpa menunggu 4 detik pertama.
- Kegunaan: Menghemat CPU browser, baterai, dan jumlah request ke server ketika admin membuka tab lain.
- Manfaat & Dampak: Pada cabang `visible` (baris 534-539), `clearTimeout(msgPollTimeout)` tidak dipanggil sebelum `pollMessages()`. Dalam siklus normal `hidden -> visible`, `msgPollTimeout` memang sudah `null`; namun jika event `visible` pernah terpicu tanpa didahului `hidden` saat timer masih antre, timer lama bisa ikut menyala dan membaca nilai `pollGeneration` yang baru saat dieksekusi.

#### Baris 542-556: Inisialisasi `DOMContentLoaded` dan refresh berkala daftar thread
```js
        // Initial Load
        document.addEventListener('DOMContentLoaded', function () {
            fetchThreads(1);
            
            // Background thread list refresh (only when tab visible)
            setInterval(() => {
                if (document.visibilityState === 'visible') {
                    fetchThreads(currentThreadsPage);
                }
            }, 10000);
        });

    })();
    </script>
</x-app-layout>
```
- Arti: Memuat halaman pertama daftar thread begitu DOM siap, lalu menyalakan `setInterval` setiap 10.000 ms (10 detik) untuk menyegarkan daftar thread aktif hanya ketika tab sedang terlihat.
- Fungsi: Memanggil `fetchThreads(currentThreadsPage)` sehingga admin tetap berada di halaman paginasi yang sedang dilihat saat refresh otomatis berjalan.
- Kegunaan: Memunculkan pertanyaan guest baru atau penambahan badge unread secara otomatis tanpa admin perlu menekan F5.
- Manfaat & Dampak: Karena memakai `setInterval`, jika satu request `fetchThreads` macet lebih dari 10 detik, request berikutnya tetap bisa berangkat berbarengan (berbeda dari `pollMessages` yang memakai `setTimeout` rekursif di `finally`).

**Catatan Baris Kritis**
- Baris 134-144, 190-202, dan 375-383: `escapeHtml()` melindungi semua teks dari guest (`name`, `no_hp`, `last_message`, `updated_at`, `sender_name`, `message`, `created_at`) sebelum masuk ke `innerHTML`. Hanya `t.unread_count` (baris 184) dan angka paginator (baris 220, 228, 232) yang tidak di-escape karena diandalkan sebagai integer dari Laravel.
- Baris 273-277: Tautan WA aman dari skema `javascript:` karena dikunci ke `https://wa.me/`, nomor disaring `[^0-9]`, dan nama di-encode via `encodeURIComponent()`.
- Baris 307, 400, 439, 475: Path endpoint di-hardcode mulai dari `/admin/guest-chats/...` alih-alih memakai helper `route()` seperti baris 152; akan gagal 404 jika aplikasi berjalan di subfolder URL.
- Baris 322: Pengecekan sentinel `'___CHAT_CLOSED___'` tidak memverifikasi `msg.sender_type === 'admin'`, sehingga guest bisa meniru tampilan pesan sistem penutupan obrolan.
- Baris 405, 443, 479: `X-CSRF-TOKEN` dicetak statis oleh Blade sekali saat halaman dimuat dan `response.json()` tidak mengecek `response.ok` terlebih dahulu.
- Baris 464-466 dan 503-505: Fallback ketika `window.brutalistConfirm` tidak ada langsung mengeksekusi `doClose()` dan `doDelete()` (hapus permanen) tanpa konfirmasi apa pun.
- Baris 289-290: `fetchThreads()` tidak menunggu `pollMessages()` menandai `is_read = true` di server, sehingga badge unread thread yang baru dibuka berpotensi baru hilang pada refresh 10 detik berikutnya.
- Baris 343: Backoff aktual bersifat linear (`+ 2000` ms, dari 4s ke 6s lalu 8s), bukan eksponensial seperti tertulis di komentar baris 294.

---

## `resources/views/admin/notifikasi/index.blade.php` (425 baris)

**Konteks File**
Pusat pengelolaan notifikasi dan pengumuman yang dikembalikan oleh `App\Http\Controllers\Admin\NotifikasiController::index()` lewat `return view('admin.notifikasi.index', compact('logs', 'pengumumanList', 'penyewaAktif'))`. Satu halaman ini memuat tiga tab yang dikendalikan komponen Alpine.js `notifikasiPageManager`: tab "Kirim Broadcast / Pengumuman" (`admin.notifikasi.broadcast`), tab "Pengumuman Web" (`admin.notifikasi.destroyPengumuman`), dan tab "Log Riwayat Notifikasi" (filter server-side, aksi retry `admin.notifikasi.retry`, serta modal detail log berbasis Alpine `x-text`).

### Bedah Per Baris / Blok Kode

#### Baris 1-30: Layout, inisialisasi Alpine `x-data`, dan flash alerts manual
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Manajemen Notifikasi & Pengumuman Global') }}
        </h2>
    </x-slot>

    <div class="py-12" x-data="notifikasiPageManager({
        defaultTab: '{{ request()->hasAny(['page', 'search', 'channel', 'status']) ? 'logs' : 'broadcast' }}'
    })">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            
            <!-- Global Flash Alerts -->
            @if(session('success'))
                <div class="mb-6 p-4 bg-emerald-300 dark:bg-emerald-950 text-black dark:text-white border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                    <div class="flex items-center">
                        <span class="mr-2 font-black">✅</span>
                        <span class="font-black text-sm">{{ session('success') }}</span>
                    </div>
                </div>
            @endif

            @if(session('error'))
                <div class="mb-6 p-4 bg-red-300 dark:bg-red-950 text-black dark:text-white border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                    <div class="flex items-center">
                        <span class="mr-2 font-black">❌</span>
                        <span class="font-black text-sm">{{ session('error') }}</span>
                    </div>
                </div>
            @endif
```
- Arti: Membuka layout utama, memasang komponen Alpine `notifikasiPageManager` dengan nilai awal `defaultTab` yang dipilih berdasarkan ada tidaknya query string filter/paginasi log, lalu merender alert session `success` dan `error`.
- Fungsi: Jika URL mengandung salah satu dari `page`, `search`, `channel`, atau `status`, `defaultTab` diisi `'logs'` agar halaman langsung membuka tab ketiga setelah filter atau pindah halaman. Selain itu, halaman membuka tab `'broadcast'`.
- Kegunaan: Mempertahankan posisi tab saat admin menyaring atau menelusuri halaman log riwayat notifikasi.
- Manfaat & Dampak: Karena hanya ada dua nilai balik (`'logs'` atau `'broadcast'`), setelah admin menghapus pengumuman di tab `'pengumuman'` lalu di-redirect kembali, halaman otomatis melompat ke tab `'broadcast'`. Hal yang sama terjadi saat admin menekan tombol "Reset" di tab `'logs'` (baris 236).

#### Baris 32-54: Tiga tombol navigasi tab
```blade
            <!-- Navigation Tabs (Neo-Brutalism Style) -->
            <div class="flex flex-wrap gap-2 mb-6">
                <!-- Tab: Broadcast -->
                <button @click="activeTab = 'broadcast'" 
                        :class="activeTab === 'broadcast' ? 'bg-yellow-400 text-black border-4 border-black shadow-[3px_3px_0px_0px_#000]' : 'bg-white dark:bg-slate-800 text-slate-800 dark:text-slate-200 border-2 border-slate-300 dark:border-slate-700 hover:border-black dark:hover:border-white shadow-none'"
                        class="px-5 py-2.5 font-extrabold text-sm uppercase tracking-wider transition-all duration-150 cursor-pointer">
                    📣 Kirim Broadcast / Pengumuman
                </button>

                <!-- Tab: Pengumuman Web -->
                <button @click="activeTab = 'pengumuman'" 
                        :class="activeTab === 'pengumuman' ? 'bg-yellow-400 text-black border-4 border-black shadow-[3px_3px_0px_0px_#000]' : 'bg-white dark:bg-slate-800 text-slate-800 dark:text-slate-200 border-2 border-slate-300 dark:border-slate-700 hover:border-black dark:hover:border-white shadow-none'"
                        class="px-5 py-2.5 font-extrabold text-sm uppercase tracking-wider transition-all duration-150 cursor-pointer">
                    🖥️ Pengumuman Web ({{ $pengumumanList->count() }})
                </button>

                <!-- Tab: Log Riwayat -->
                <button @click="activeTab = 'logs'" 
                        :class="activeTab === 'logs' ? 'bg-yellow-400 text-black border-4 border-black shadow-[3px_3px_0px_0px_#000]' : 'bg-white dark:bg-slate-800 text-slate-800 dark:text-slate-200 border-2 border-slate-300 dark:border-slate-700 hover:border-black dark:hover:border-white shadow-none'"
                        class="px-5 py-2.5 font-extrabold text-sm uppercase tracking-wider transition-all duration-150 cursor-pointer">
                    📁 Log Riwayat Notifikasi
                </button>
            </div>
```
- Arti: Tiga tombol perpindahan tab di sisi klien dengan sorotan kuning (`bg-yellow-400 border-4`) untuk tab aktif dan jumlah pengumuman aktif `{{ $pengumumanList->count() }}` di label tab kedua.
- Fungsi: Klik mengubah properti reaktif `activeTab` milik Alpine tanpa reload halaman, lalu binding `:class` menukar kelas aktif/nonaktif secara langsung.
- Kegunaan: Menggabungkan tiga fitur notifikasi yang saling terkait dalam satu layar tanpa membagi ke tiga route terpisah.
- Manfaat & Dampak: Berpindah antara Broadcast dan Pengumuman Web berlangsung instan; namun tombol-tombol ini tidak memperbarui URL hash/query, sehingga menekan refresh mengembalikan admin ke `defaultTab`.

#### Baris 56-105: Tab 1 (Broadcast) bagian 1 - form, target penerima, dan saluran kirim
```blade
            <!-- Tab Content Container -->
            <div class="admin-card text-gray-900 dark:text-gray-100">

                <!-- TAB 1: FORM BROADCAST -->
                <div x-show="activeTab === 'broadcast'" class="space-y-6">
                    <div>
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Kirim Notifikasi & Pengumuman Massal</h3>
                        <p class="admin-subtitle">Kirim pesan pengumuman kustom secara langsung ke penyewa melalui saluran WhatsApp, Email, dan/atau posting langsung ke Dashboard Web Penyewa.</p>
                    </div>

                    <form action="{{ route('admin.notifikasi.broadcast') }}" method="POST" class="space-y-5">
                        @csrf

                        <!-- Field: Target Penerima -->
                        <div class="space-y-2">
                            <label for="target" class="block text-sm font-black uppercase tracking-wider text-slate-700 dark:text-slate-300">Target Penerima</label>
                            <select name="target" id="target" required class="w-full border-4 border-black p-3 bg-white dark:bg-slate-900 text-black dark:text-white font-extrabold shadow-[2px_2px_0px_0px_#000] focus:ring-0 focus:border-black">
                                <option value="all">Semua Penyewa Aktif ({{ $penyewaAktif->count() }} Penyewa)</option>
                                @foreach($penyewaAktif as $p)
                                    <option value="{{ $p->id }}">Kamar {{ $p->kamar->nomor_kamar ?? '-' }} - {{ $p->user->nama ?? 'Penyewa' }}</option>
                                @endforeach
                            </select>
                            @error('target')
                                <p class="text-xs font-bold text-red-500 mt-1">{{ $message }}</p>
                            @enderror
                        </div>

                        <!-- Field: Saluran Pengiriman -->
                        <div class="space-y-3">
                            <label class="block text-sm font-black uppercase tracking-wider text-slate-700 dark:text-slate-300">Saluran Pengiriman</label>
                            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                                <!-- Checkbox: WhatsApp -->
                                <label class="flex items-center gap-3 p-4 border-2 border-black bg-slate-50 dark:bg-slate-900/40 cursor-pointer shadow-[2px_2px_0px_0px_#000]">
                                    <input type="checkbox" name="send_wa" value="1" checked class="w-5 h-5 border-2 border-black text-black focus:ring-0">
                                    <div class="text-xs font-black uppercase tracking-wider">🟢 WhatsApp (Fonnte API)</div>
                                </label>

                                <!-- Checkbox: Email -->
                                <label class="flex items-center gap-3 p-4 border-2 border-black bg-slate-50 dark:bg-slate-900/40 cursor-pointer shadow-[2px_2px_0px_0px_#000]">
                                    <input type="checkbox" name="send_email" value="1" class="w-5 h-5 border-2 border-black text-black focus:ring-0">
                                    <div class="text-xs font-black uppercase tracking-wider">🔵 Email (Laravel Mail)</div>
                                </label>

                                <!-- Checkbox: Web Posting -->
                                <label class="flex items-center gap-3 p-4 border-2 border-black bg-slate-50 dark:bg-slate-900/40 cursor-pointer shadow-[2px_2px_0px_0px_#000]">
                                    <input type="checkbox" name="post_to_web" value="1" x-model="postToWeb" class="w-5 h-5 border-2 border-black text-black focus:ring-0">
                                    <div class="text-xs font-black uppercase tracking-wider">🟡 Posting Web (Dashboard)</div>
                                </label>
                            </div>
                        </div>
```
- Arti: Bagian awal form broadcast `POST` menuju `admin.notifikasi.broadcast` dengan `@csrf`, dropdown `target` (semua penyewa aktif atau satu penyewa tertentu), serta 3 checkbox saluran (`send_wa` tercentang default, `send_email`, dan `post_to_web` yang diikat ke `x-model="postToWeb"`).
- Fungsi: Dropdown meloop `$penyewaAktif` dan menampilkan `Kamar {nomor} - {nama}`. Checkbox `post_to_web` mengendalikan tampil tidaknya kolom `judul` di bawahnya.
- Kegunaan: Memungkinkan admin mengirim pengumuman massal atau personal ke satu penyewa lewat kombinasi WhatsApp, email, dan papan pengumuman web.
- Manfaat & Dampak: Tidak satu pun dari `target`, `send_wa`, `send_email`, atau `post_to_web` yang memakai helper `old()`, jadi pilihan kembali ke default setelah error validasi. Form ini juga tidak memakai `data-confirm`, sehingga menekan kirim dengan target `all` langsung mengeksekusi broadcast ke semua penyewa aktif.

#### Baris 107-134: Tab 1 (Broadcast) bagian 2 - judul kondisional, isi pesan, dan tombol kirim
```blade
                        <!-- Field: Judul Pengumuman (Hanya jika Posting Web aktif) -->
                        <div class="space-y-2" x-show="postToWeb" x-cloak x-transition>
                            <label for="judul" class="block text-sm font-black uppercase tracking-wider text-slate-700 dark:text-slate-300">Judul Pengumuman Web</label>
                            <input type="text" name="judul" id="judul" placeholder="Contoh: Pengumuman Perbaikan Saluran Air Bersih" :required="postToWeb"
                                   class="w-full border-4 border-black p-3 bg-white dark:bg-slate-900 text-black dark:text-white font-extrabold shadow-[2px_2px_0px_0px_#000] focus:ring-0 focus:border-black">
                            @error('judul')
                                <p class="text-xs font-bold text-red-500 mt-1">{{ $message }}</p>
                            @enderror
                        </div>

                        <!-- Field: Isi Pesan -->
                        <div class="space-y-2">
                            <label for="pesan" class="block text-sm font-black uppercase tracking-wider text-slate-700 dark:text-slate-300">Isi Pengumuman / Pesan</label>
                            <textarea name="pesan" id="pesan" rows="6" required placeholder="Tulis isi pengumuman Anda di sini..."
                                      class="w-full border-4 border-black p-3 bg-white dark:bg-slate-900 text-black dark:text-white font-bold shadow-[2px_2px_0px_0px_#000] focus:ring-0 focus:border-black"></textarea>
                            @error('pesan')
                                <p class="text-xs font-bold text-red-500 mt-1">{{ $message }}</p>
                            @enderror
                        </div>

                        <!-- Submit Button -->
                        <div class="pt-2">
                            <button type="submit" class="admin-btn-primary w-full md:w-auto px-8 py-3 bg-yellow-400 text-black border-4 border-black font-extrabold text-sm uppercase tracking-widest shadow-[4px_4px_0px_0px_#000] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000] active:translate-y-0 active:shadow-[2px_2px_0px_0px_#000] transition-all cursor-pointer">
                                🚀 Kirim Broadcast Sekarang
                            </button>
                        </div>
                    </form>
                </div>
```
- Arti: Input `judul` yang hanya muncul dan bersifat `:required="postToWeb"` saat checkbox Posting Web dicentang (dengan `x-cloak` dan `x-transition`), textarea wajib `pesan`, dan tombol submit "Kirim Broadcast Sekarang".
- Fungsi: Di `NotifikasiController::broadcast()` (baris 59-63), validasi `judul` memakai `required_if:post_to_web,1` (maksimal 150 karakter) dan `pesan` minimal 5 karakter.
- Kegunaan: Mencegah admin wajib mengisi judul saat hanya ingin mengirim pesan singkat lewat WhatsApp.
- Manfaat & Dampak: Karena `judul` tidak punya `value="{{ old('judul') }}"`, `pesan` tidak punya `{{ old('pesan') }}`, dan `postToWeb` di-hardcode `false` pada baris 413, kegagalan validasi (misalnya `pesan` kurang dari 5 karakter atau `judul` > 150 karakter) akan menghapus seluruh draf pesan admin sekaligus menyembunyikan kotak `judul` beserta pesan `@error('judul')` di dalamnya sampai admin mencentang ulang Posting Web.

#### Baris 136-188: Tab 2 (Pengumuman Web aktif)
```blade
                <!-- TAB 2: PENGUMUMAN WEB -->
                <div x-show="activeTab === 'pengumuman'" class="space-y-6">
                    <div>
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Daftar Pengumuman Web Aktif</h3>
                        <p class="admin-subtitle">Kelola pengumuman yang saat ini tampil di dashboard web masing-masing portal penyewa.</p>
                    </div>

                    <!-- Table component -->
                    <div class="admin-table-container">
                        <table class="admin-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th scope="col" class="admin-table-th">Judul</th>
                                    <th scope="col" class="admin-table-th">Isi Pengumuman</th>
                                    <th scope="col" class="admin-table-th text-center">Tanggal Posting</th>
                                    <th scope="col" class="admin-table-th text-center">Status</th>
                                    <th scope="col" class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                @forelse($pengumumanList as $p)
                                    <tr class="admin-table-tr">
                                        <td class="admin-table-td font-black text-slate-800 dark:text-slate-100 max-w-[200px] truncate" title="{{ $p->judul }}">
                                            {{ $p->judul }}
                                        </td>
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-bold max-w-[350px] truncate" title="{{ $p->isi }}">
                                            {{ $p->isi }}
                                        </td>
                                        <td class="admin-table-td text-center text-slate-500 dark:text-slate-400 font-semibold text-xs">
                                            {{ $p->created_at?->format('d M Y H:i') ?? '-' }}
                                        </td>
                                        <td class="admin-table-td text-center">
                                            <span class="admin-badge admin-badge-success">Aktif</span>
                                        </td>
                                        <td class="admin-table-td">
                                            <form action="{{ route('admin.notifikasi.destroyPengumuman', $p->id) }}" method="POST" class="inline" data-confirm="Apakah Anda yakin ingin menghapus postingan pengumuman ini?" data-title="Hapus Pengumuman" data-confirm-danger="true">
                                                @csrf
                                                @method('DELETE')
                                                <button type="submit" class="inline-flex items-center px-3 py-1 bg-red-400 hover:bg-red-500 text-white border-2 border-black dark:border-white font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_#000] dark:shadow-[1.5px_1.5px_0px_0px_#fff] hover:translate-y-[-1px] hover:shadow-[2px_2px_0px_0px_#000] transition-all cursor-pointer">
                                                    Hapus
                                                </button>
                                            </form>
                                        </td>
                                    </tr>
                                @empty
                                    <tr>
                                        <td colspan="5" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada pengumuman web aktif yang diposting.</td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>
                </div>
```
- Arti: Tabel 5 kolom menampilkan seluruh pengumuman web yang aktif (tanpa paginasi karena controller memakai `Pengumuman::latest()->get()`), dengan tombol hapus berkonfirmasi per baris.
- Fungsi: Judul dan isi dipotong dengan `truncate` dan diberi tooltip `title="{{ ... }}"`. Badge "Aktif" ditulis statis untuk semua baris. Form hapus memakai `@csrf`, `@method('DELETE')`, `data-confirm`, `data-title`, dan `data-confirm-danger="true"`.
- Kegunaan: Menghapus pengumuman lama yang sudah tidak relevan agar tidak terus menumpuk di dashboard penyewa.
- Manfaat & Dampak: Baris 137 tidak memasang `x-cloak` (sama seperti tab 3 di baris 191), sehingga pada koneksi lambat seluruh isi tab 2 dan 3 sempat berkedip sesaat sebelum Alpine.js selesai inisialisasi.

#### Baris 190-243: Tab 3 (Log Riwayat) bagian 1 - form filter server-side
```blade
                <!-- TAB 3: RIWAYAT AUDIT LOG -->
                <div x-show="activeTab === 'logs'" class="space-y-6">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Log Riwayat Notifikasi</h3>
                            <p class="admin-subtitle">Pantau seluruh notifikasi yang terkirim dari sistem secara otomatis maupun siaran manual.</p>
                        </div>
                    </div>

                    <!-- Search & Filter Card -->
                    <div class="p-4 border-2 border-black bg-slate-50 dark:bg-slate-900/60 shadow-[2px_2px_0px_0px_#000]">
                        <form action="{{ route('admin.notifikasi.index') }}" method="GET" class="grid grid-cols-1 md:grid-cols-4 gap-4">
                            <!-- Search nama -->
                            <div class="flex flex-col gap-1">
                                <label for="search_nama" class="text-[10px] font-black uppercase text-slate-500">Nama Penyewa</label>
                                <input type="text" id="search_nama" name="search" value="{{ request('search') }}" placeholder="Cari nama..." 
                                       class="border-2 border-black p-2 text-xs bg-white dark:bg-slate-900 text-black dark:text-white font-bold focus:ring-0 focus:border-black">
                            </div>

                            <!-- Filter Channel -->
                            <div class="flex flex-col gap-1">
                                <label for="filter_channel" class="text-[10px] font-black uppercase text-slate-500">Saluran</label>
                                <select id="filter_channel" name="channel" class="border-2 border-black p-2 text-xs bg-white dark:bg-slate-900 text-black dark:text-white font-bold focus:ring-0 focus:border-black">
                                    <option value="">Semua Saluran</option>
                                    <option value="whatsapp" @selected(request('channel') === 'whatsapp')>WhatsApp</option>
                                    <option value="email" @selected(request('channel') === 'email')>Email</option>
                                    <option value="system" @selected(request('channel') === 'system')>Sistem</option>
                                </select>
                            </div>

                            <!-- Filter Status -->
                            <div class="flex flex-col gap-1">
                                <label for="filter_status" class="text-[10px] font-black uppercase text-slate-500">Status</label>
                                <select id="filter_status" name="status" class="border-2 border-black p-2 text-xs bg-white dark:bg-slate-900 text-black dark:text-white font-bold focus:ring-0 focus:border-black">
                                    <option value="">Semua Status</option>
                                    <option value="sukses" @selected(request('status') === 'sukses')>Sukses</option>
                                    <option value="gagal" @selected(request('status') === 'gagal')>Gagal</option>
                                </select>
                            </div>

                            <!-- Action Buttons -->
                            <div class="flex items-end gap-2">
                                <button type="submit" class="flex-1 p-2 bg-slate-950 text-white font-black text-xs uppercase border-2 border-black shadow-[1.5px_1.5px_0px_0px_#000] hover:translate-y-[-1px] transition-all cursor-pointer">
                                    Filter
                                </button>
                                @if(request()->hasAny(['search', 'channel', 'status']))
                                    <a href="{{ route('admin.notifikasi.index') }}" class="p-2 bg-slate-200 text-black font-black text-xs uppercase border-2 border-black shadow-[1.5px_1.5px_0px_0px_#000] hover:translate-y-[-1px] transition-all text-center">
                                        Reset
                                    </a>
                                @endif
                            </div>
                        </form>
                    </div>
```
- Arti: Form filter `GET` 4 kolom berisi pencarian nama penyewa (`search`), dropdown `channel` (`whatsapp`, `email`, `system`), dropdown `status` (`sukses`, `gagal`), serta tombol Filter dan tautan Reset yang hanya muncul saat ada parameter filter.
- Fungsi: Menggunakan direktif Blade `@selected(...)` (lebih ringkas daripada ternary `? 'selected' : ''`). Tautan Reset mengarah ke `route('admin.notifikasi.index')` tanpa query string.
- Kegunaan: Mempermudah pencarian log pengiriman tertentu, terutama mencari notifikasi berstatus `gagal` untuk dikirim ulang.
- Manfaat & Dampak: Karena Reset menghapus seluruh query string, `request()->hasAny(['page', 'search', 'channel', 'status'])` di baris 9 menjadi `false`, sehingga menekan Reset akan melempar admin kembali ke tab Broadcast alih-alih tetap di tab Log Riwayat.

#### Baris 244-346: Tab 3 (Log Riwayat) bagian 2 - tabel 8 kolom, tombol Detail `@js`, Retry, dan paginasi
```blade
                    <!-- Log Table -->
                    <div class="admin-table-container mt-4">
                        <table class="admin-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th scope="col" class="admin-table-th text-center w-12">No.</th>
                                    <th scope="col" class="admin-table-th">Penyewa / Kamar</th>
                                    <th scope="col" class="admin-table-th text-center">Saluran</th>
                                    <th scope="col" class="admin-table-th">Jenis Event</th>
                                    <th scope="col" class="admin-table-th text-center">Status</th>
                                    <th scope="col" class="admin-table-th">Cuplikan Pesan</th>
                                    <th scope="col" class="admin-table-th text-center">Waktu Kirim</th>
                                    <th scope="col" class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                @forelse($logs as $log)
                                    <tr class="admin-table-tr">
                                        <!-- No. -->
                                        <td class="admin-table-td text-center font-bold text-slate-500 dark:text-slate-400">
                                            {{ $loop->iteration + $logs->firstItem() - 1 }}
                                        </td>
                                        <!-- Penerima -->
                                        <td class="admin-table-td font-bold text-slate-800 dark:text-slate-100">
                                            <div>{{ $log->penyewa->user->nama ?? '-' }}</div>
                                            <div class="text-[10px] text-slate-400 dark:text-slate-500 font-extrabold uppercase">Kamar {{ $log->penyewa->kamar->nomor_kamar ?? '-' }}</div>
                                        </td>
                                        <!-- Saluran -->
                                        <td class="admin-table-td text-center">
                                            @if($log->channel === 'whatsapp')
                                                <span class="px-2 py-0.5 bg-emerald-100 text-emerald-800 border-2 border-emerald-800 text-[10px] font-black uppercase">WA</span>
                                            @elseif($log->channel === 'email')
                                                <span class="px-2 py-0.5 bg-sky-100 text-sky-800 border-2 border-sky-800 text-[10px] font-black uppercase">Email</span>
                                            @else
                                                <span class="px-2 py-0.5 bg-slate-100 text-slate-800 border-2 border-slate-800 text-[10px] font-black uppercase">System</span>
                                            @endif
                                        </td>
                                        <!-- Event -->
                                        <td class="admin-table-td font-bold text-xs text-slate-600 dark:text-slate-400 uppercase">
                                            {{ str_replace('_', ' ', $log->event) }}
                                        </td>
                                        <!-- Status -->
                                        <td class="admin-table-td text-center">
                                            @if($log->status === 'sukses')
                                                <span class="admin-badge admin-badge-success">Sukses</span>
                                            @else
                                                <span class="admin-badge admin-badge-danger">Gagal</span>
                                            @endif
                                        </td>
                                        <!-- Pesan (Truncated) -->
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold max-w-[200px] truncate" title="{{ $log->pesan }}">
                                            {{ $log->pesan ?? 'Notifikasi otomatis (Isi pesan dinamis)' }}
                                        </td>
                                        <!-- Waktu Kirim -->
                                        <td class="admin-table-td text-center text-xs text-slate-400 dark:text-slate-500 font-extrabold">
                                            {{ $log->created_at?->format('d M Y H:i') ?? '-' }}
                                        </td>
                                        <!-- Aksi -->
                                        <td class="admin-table-td">
                                            <div class="flex items-center gap-2">
                                                <!-- Button Detail (triggers Alpine Modal via safe method) -->
                                                <button type="button" 
                                                        @click="showDetail(@js([
                                                            'nama' => $log->penyewa->user->nama ?? 'Penyewa',
                                                            'kamar' => $log->penyewa->kamar->nomor_kamar ?? '-',
                                                            'channel' => $log->channel,
                                                            'event' => str_replace('_', ' ', $log->event),
                                                            'status' => $log->status,
                                                            'pesan' => $log->pesan ?? 'Notifikasi otomatis sistem (Isi pesan dinamis)',
                                                            'error_msg' => $log->error_msg,
                                                            'waktu' => $log->created_at?->format('d M Y H:i') ?? '-'
                                                        ]))"
                                                        class="inline-flex items-center px-2 py-1 bg-cyan-300 hover:bg-cyan-400 text-black border-2 border-black dark:border-white font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_#000] hover:translate-y-[-1px] transition-all cursor-pointer">
                                                    Detail
                                                </button>
                                                <!-- Button Kirim Ulang (Retry) if failed -->
                                                @if($log->status === 'gagal')
                                                    <form action="{{ route('admin.notifikasi.retry', $log->id) }}" method="POST" class="inline">
                                                        @csrf
                                                        <button type="submit" class="inline-flex items-center px-2 py-1 bg-yellow-300 hover:bg-yellow-400 text-black border-2 border-black dark:border-white font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_#000] hover:translate-y-[-1px] transition-all cursor-pointer">
                                                            Retry
                                                        </button>
                                                    </form>
                                                @endif
                                            </div>
                                        </td>
                                    </tr>
                                @empty
                                    <tr>
                                        <td colspan="8" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada riwayat pengiriman notifikasi.</td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>

                    <!-- Pagination Links -->
                    <div class="mt-4">
                        {{ $logs->links('vendor.pagination.neo-brutalist') }}
                    </div>
                </div>

            </div>
```
- Arti: Tabel 8 kolom berisi log notifikasi terbaru dengan nomor urut lintas halaman (`$loop->iteration + $logs->firstItem() - 1`), badge saluran (WA/Email/System), jenis event, status (Sukses/Gagal), cuplikan pesan, waktu kirim, dan tombol aksi Detail serta Retry (khusus `gagal`).
- Fungsi: Tombol Detail memanggil `showDetail(@js([...]))`. Direktif Blade `@js()` di Laravel mengonversi array PHP ke ekspresi `JSON.parse('...')` yang aman di dalam atribut HTML bertanda kutip ganda (`@click="..."`), sehingga pesan notifikasi yang berisi tanda kutip tunggal, tanda kutip ganda, newline, atau tag `<script>` tidak merusak atribut HTML maupun mengeksekusi JS. Tombol Retry mengirim `POST` ke `admin.notifikasi.retry` dengan `@csrf`.
- Kegunaan: Memantau keberhasilan pengiriman WA/Email dan mengirim ulang pesan yang sempat gagal tanpa perlu mengetik ulang broadcast.
- Manfaat & Dampak: Pemakaian `@js()` untuk menyalurkan data PHP ke Alpine jauh lebih aman daripada `@json()` mentah di dalam atribut HTML. Form Retry belum memakai `data-confirm`, jadi sekali klik langsung memicu pengiriman ulang ke penyewa.

#### Baris 348-406: Modal detail audit log
```blade
            <!-- MODAL DETAIL AUDIT LOG (Brutalist Style) -->
            <div x-show="modalOpen" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/60" x-cloak style="display: none;">
                <!-- Modal Body -->
                <div class="bg-white dark:bg-slate-900 border-4 border-black dark:border-white w-full max-w-xl p-6 shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] dark:shadow-[8px_8px_0px_0px_rgba(255,255,255,1)]"
                     @click.away="modalOpen = false">
                    
                    <div class="flex justify-between items-start border-b-4 border-black dark:border-white pb-3 mb-4">
                        <h4 class="text-base font-black uppercase tracking-wider text-slate-800 dark:text-slate-100">
                            🔍 Detail Riwayat Audit Notifikasi
                        </h4>
                        <button @click="modalOpen = false" class="text-slate-400 hover:text-black dark:hover:text-white font-black text-xl cursor-pointer p-1">&times;</button>
                    </div>

                    <div class="space-y-4 text-xs font-bold text-slate-800 dark:text-slate-200">
                        <div class="grid grid-cols-3 gap-2 border-b border-slate-200 dark:border-slate-800 pb-2">
                            <span class="text-slate-400 uppercase">Penerima</span>
                            <span class="col-span-2 font-black" x-text="selectedLog ? selectedLog.nama + ' (Kamar ' + selectedLog.kamar + ')' : ''"></span>
                        </div>

                        <div class="grid grid-cols-3 gap-2 border-b border-slate-200 dark:border-slate-800 pb-2">
                            <span class="text-slate-400 uppercase">Saluran & Event</span>
                            <span class="col-span-2 capitalize font-black" x-text="selectedLog ? selectedLog.channel + ' — ' + selectedLog.event : ''"></span>
                        </div>

                        <div class="grid grid-cols-3 gap-2 border-b border-slate-200 dark:border-slate-800 pb-2">
                            <span class="text-slate-400 uppercase">Status & Waktu</span>
                            <span class="col-span-2 flex items-center gap-2">
                                <span :class="selectedLog && selectedLog.status === 'sukses' ? 'bg-emerald-300 text-black border border-black' : 'bg-red-400 text-white border border-black'"
                                      class="px-2 py-0.5 text-[10px] font-black uppercase" x-text="selectedLog ? selectedLog.status : ''"></span>
                                <span class="text-slate-500 font-extrabold" x-text="selectedLog ? selectedLog.waktu : ''"></span>
                            </span>
                        </div>

                        <!-- Full Message Text -->
                        <div class="flex flex-col gap-2 bg-slate-50 dark:bg-slate-950 p-4 border-2 border-black">
                            <span class="text-slate-400 uppercase text-[10px]">Isi Pesan Lengkap</span>
                            <p class="font-black text-xs whitespace-pre-line text-slate-800 dark:text-slate-100 leading-relaxed" x-text="selectedLog ? selectedLog.pesan : ''"></p>
                        </div>

                        <!-- Error Message (If Failed) -->
                        <template x-if="selectedLog && selectedLog.error_msg">
                            <div class="flex flex-col gap-2 bg-red-50 dark:bg-red-950/20 p-4 border-2 border-red-500 text-red-600 dark:text-red-400">
                                <span class="uppercase text-[10px] font-black">Detail Kegagalan Error</span>
                                <p class="font-extrabold text-xs" x-text="selectedLog.error_msg"></p>
                            </div>
                        </template>
                    </div>

                    <!-- Modal Actions -->
                    <div class="flex justify-end gap-2 border-t-4 border-black dark:border-white pt-4 mt-6">
                        <button @click="modalOpen = false" class="px-4 py-2 border-2 border-black font-black text-xs uppercase hover:bg-slate-100 dark:hover:bg-slate-800 cursor-pointer">
                            Tutup
                        </button>
                    </div>
                </div>
            </div>

        </div>
    </div>
```
- Arti: Modal overlay tunggal yang menampilkan detail lengkap `selectedLog`: penerima dan kamar, saluran dan event, badge status beserta waktu, isi pesan utuh (`whitespace-pre-line`), serta kotak merah `error_msg` yang hanya dirender saat `selectedLog.error_msg` ada.
- Fungsi: Backdrop memasang `x-show="modalOpen"`, `x-cloak`, dan `style="display: none;"` agar modal tidak pernah berkedip sebelum Alpine aktif. Klik di luar kotak modal menutupnya lewat `@click.away="modalOpen = false"`. Seluruh nilai dinamis disisipkan memakai `x-text` (bukan `x-html`), sehingga browser menulisnya sebagai teks polos dan kebal XSS.
- Kegunaan: Memungkinkan admin membaca pesan yang terpotong di tabel dan memeriksa pesan error dari Fonnte API atau Laravel Mail ketika pengiriman gagal.
- Manfaat & Dampak: Dibandingkan modal di `admin/notifikasi-khusus/index.blade.php` (baris 201-207), modal ini belum memasang listener tombol Escape (`@keydown.escape.window="modalOpen = false"`) maupun atribut aksesibilitas ARIA (`role="dialog"`, `aria-modal="true"`, `aria-labelledby`). Jika isi pesan sangat panjang, kotak modal juga tidak memiliki `max-h-[...] overflow-y-auto` sehingga tombol Tutup bisa keluar dari layar pada resolusi kecil.

#### Baris 408-425: Registrasi komponen Alpine `notifikasiPageManager`
```blade
    <!-- Alpine State Component Manager Script -->
    <script>
        document.addEventListener('alpine:init', () => {
            Alpine.data('notifikasiPageManager', (config) => ({
                activeTab: config.defaultTab || 'broadcast',
                postToWeb: false,
                selectedLog: null,
                modalOpen: false,

                showDetail(logData) {
                    this.selectedLog = logData;
                    this.modalOpen = true;
                }
            }));
        });
    </script>
</x-app-layout>
```
- Arti: Mendaftarkan komponen Alpine bernama `notifikasiPageManager` pada event `alpine:init` dengan 4 properti state (`activeTab`, `postToWeb`, `selectedLog`, `modalOpen`) dan 1 method `showDetail(logData)`.
- Fungsi: Ketika tombol Detail di baris log diklik, `showDetail` menyalin objek payload ke `selectedLog` lalu membuka modal (`modalOpen = true`).
- Kegunaan: Memisahkan logika state Alpine dari atribut HTML `x-data` di baris 8 agar template tetap bersih.
- Manfaat & Dampak: `postToWeb` selalu diinisialisasi `false` tanpa membaca `old('post_to_web')` dari `config`. Selain itu, jika file ini dirender setelah event `alpine:init` sudah terlewat (tidak terjadi pada Vite/defer normal), `Alpine.data` tidak akan terdaftar; pada setup Breeze/Vite Laravel 12 skrip inline ini berjalan sebelum `alpine:init` sehingga bekerja normal.

**Catatan Baris Kritis**
- Baris 66-125 dan 413: Form broadcast tidak memulihkan input lama `old()` (`target`, `send_wa`, `send_email`, `post_to_web`, `judul`, `pesan`) dan `postToWeb` di-hardcode `false`. Jika validasi gagal, draf pesan hilang dan `@error('judul')` ikut tersembunyi di dalam kontainer `x-show="postToWeb"`.
- Baris 66: Form broadcast ke `all` (semua penyewa aktif) tidak memiliki atribut `data-confirm`.
- Baris 137 dan 191: Panel tab 2 dan tab 3 tidak memiliki `x-cloak`, sehingga dapat berkedip sebentar sebelum Alpine memuat.
- Baris 236: Tautan Reset menghapus seluruh query string, sehingga `defaultTab` (baris 9) langsung memindahkan admin kembali ke tab `broadcast`.
- Baris 306-315 dan 364-392: Kombinasi `@js([...])` dan `x-text` aman dari XSS (tidak ada `x-html` atau `{!! !!}`).
- Baris 321: Form Retry pengiriman ulang belum memiliki `data-confirm`.

---

## `resources/views/admin/notifikasi-khusus/index.blade.php` (258 baris)

**Konteks File**
Halaman audit log aktivitas sistem (notifikasi khusus) yang dikembalikan oleh `App\Http\Controllers\Admin\NotifikasiKhususController::index()` lewat `return view('admin.notifikasi-khusus.index', compact('notifikasi', 'counts'))`. Variabel `$notifikasi` adalah paginator 10 entri per halaman dengan relasi `user`, sedangkan `$counts` berisi total hitungan global untuk `semua`, `reservasi`, `tagihan`, dan `admin`. File ini menampilkan tombol kosongkan semua log (`admin.notifikasi-khusus.clear`), tab sumber aktivitas, form pencarian dan rentang tanggal, tabel log, tombol hapus per baris (`admin.notifikasi-khusus.destroy`), serta modal detail payload JSON.

### Bedah Per Baris / Blok Kode

#### Baris 1-27: Layout, Alpine `x-data` inline, dan flash alert sukses
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Pusat Pemantauan & Notifikasi Khusus') }}
        </h2>
    </x-slot>

    <div class="py-12" x-data="{ 
        selectedLog: null,
        modalOpen: false,
        openDetail(logData) {
            this.selectedLog = logData;
            this.modalOpen = true;
        }
    }" @keydown.escape.window="modalOpen = false">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            
            <!-- Flash Alerts -->
            @if(session('success'))
                <div class="mb-6 p-4 bg-emerald-300 dark:bg-emerald-950 text-black dark:text-white border-4 border-black dark:border-white rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                    <div class="flex items-center">
                        <span class="mr-2 font-black">✅</span>
                        <span class="font-black text-sm">{{ session('success') }}</span>
                    </div>
                </div>
            @endif
```
- Arti: Membuka layout utama, mendefinisikan state Alpine.js secara inline (`selectedLog`, `modalOpen`, `openDetail`) plus shortcut tombol Escape global `@keydown.escape.window="modalOpen = false"`, dan menampilkan kotak hijau bila ada `session('success')`.
- Fungsi: Tidak seperti `notifikasi/index.blade.php` yang mendaftarkan `Alpine.data(...)` di tag `<script>`, halaman ini cukup menaruh objek `x-data` langsung di `<div>` pembungkus karena logikanya hanya membuka dan menutup satu modal.
- Kegunaan: Mengelola state modal detail log dan menampilkan pesan setelah admin menghapus satu entri atau membersihkan semua log.
- Manfaat & Dampak: Di halaman ini hanya ada pengecekan `session('success')` tanpa blok `session('error')`, sehingga jika suatu saat controller atau middleware mengirim flash error, pesannya tidak muncul.

#### Baris 28-47: Kartu judul dan tombol "Bersihkan Semua Log"
```blade
            <!-- Page Title Card -->
            <div class="mb-6 p-6 border-4 border-black dark:border-white bg-sky-100 dark:bg-slate-800/80 rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                    <div>
                        <h1 class="text-2xl font-black text-black dark:text-white uppercase tracking-wider">🚨 MONITOR AKTIVITAS SISTEM</h1>
                        <p class="mt-2 text-xs font-bold text-slate-700 dark:text-slate-300 leading-relaxed max-w-2xl">
                            Pantau riwayat eksekusi pengiriman notifikasi otomatis WhatsApp dan Email. Log di bawah ini mencatat payload lengkap untuk audit keamanan dan pemecahan masalah (troubleshooting).
                        </p>
                    </div>
                    @if($notifikasi->count() > 0)
                        <form action="{{ route('admin.notifikasi-khusus.clear') }}" method="POST" data-confirm="Apakah Anda yakin ingin menghapus seluruh riwayat audit log notifikasi khusus?" data-title="Bersihkan Semua Log" data-confirm-danger="true">
                            @csrf
                            @method('DELETE')
                            <button type="submit" class="px-4 py-2.5 bg-red-500 hover:bg-red-600 text-white border-2 border-black dark:border-white font-black text-xs uppercase tracking-wider shadow-[3px_3px_0px_0px_#000] dark:shadow-[3px_3px_0px_0px_#fff] hover:translate-y-[-2px] active:translate-y-0 transition-all cursor-pointer">
                                🗑️ Bersihkan Semua Log
                            </button>
                        </form>
                    @endif
                </div>
            </div>
```
- Arti: Banner biru muda berisi judul "MONITOR AKTIVITAS SISTEM", deskripsi singkat, dan tombol merah "Bersihkan Semua Log" yang hanya tampil bila `$notifikasi->count() > 0`.
- Fungsi: Form mengirim `DELETE` ke `admin.notifikasi-khusus.clear` (`NotifikasiKhususController::clearAll()`) yang menjalankan `NotifikasiKhusus::truncate()`. Sebelum terkirim, atribut `data-confirm` dan `data-confirm-danger="true"` memicu modal konfirmasi dari `layouts/app.blade.php`.
- Kegunaan: Memberi tombol sapu bersih bagi admin untuk mengosongkan tabel audit log notifikasi khusus.
- Manfaat & Dampak: Karena `$notifikasi` adalah paginator, `$notifikasi->count()` menghitung jumlah baris di halaman/filter aktif (bukan `$counts['semua']`). Sebaliknya, `clearAll()` menjalankan `truncate()` pada seluruh tabel tanpa memedulikan filter sumber atau tanggal yang sedang aktif. Teks konfirmasi memang sudah memperingatkan "menghapus seluruh riwayat", sehingga admin harus sadar bahwa tombol ini tidak hanya menghapus hasil filter. Selain itu, deskripsi baris 34 menyebut "notifikasi otomatis WhatsApp dan Email", padahal isi log sebenarnya mencakup seluruh aktivitas `reservasi`, `tagihan`, dan `admin` di model `NotifikasiKhusus`.

#### Baris 49-70: Panel filter - 4 tab sumber aktivitas dengan counter
```blade
            <!-- Search, Tabs & Filter Panel -->
            <div class="mb-6 p-6 border-4 border-black dark:border-white bg-white dark:bg-slate-900 rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                
                <!-- Filter Tabs -->
                <div class="flex flex-wrap gap-2 mb-6 border-b-4 border-black dark:border-slate-800 pb-4">
                    <a href="{{ route('admin.notifikasi-khusus.index', request()->except(['sumber', 'page'])) }}" 
                       class="px-4 py-2 font-black text-xs uppercase tracking-wider border-2 border-black transition-all {{ !request()->has('sumber') ? 'bg-yellow-400 text-black shadow-[2px_2px_0px_0px_#000]' : 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-800' }}">
                        🌐 Semua Sumber ({{ $counts['semua'] }})
                    </a>
                    <a href="{{ route('admin.notifikasi-khusus.index', array_merge(request()->except('page'), ['sumber' => 'reservasi'])) }}" 
                       class="px-4 py-2 font-black text-xs uppercase tracking-wider border-2 border-black transition-all {{ request('sumber') === 'reservasi' ? 'bg-emerald-400 text-black shadow-[2px_2px_0px_0px_#000]' : 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-800' }}">
                        🟢 User Reservasi ({{ $counts['reservasi'] }})
                    </a>
                    <a href="{{ route('admin.notifikasi-khusus.index', array_merge(request()->except('page'), ['sumber' => 'tagihan'])) }}" 
                       class="px-4 py-2 font-black text-xs uppercase tracking-wider border-2 border-black transition-all {{ request('sumber') === 'tagihan' ? 'bg-amber-400 text-black shadow-[2px_2px_0px_0px_#000]' : 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-800' }}">
                        🟡 User Tagihan ({{ $counts['tagihan'] }})
                    </a>
                    <a href="{{ route('admin.notifikasi-khusus.index', array_merge(request()->except('page'), ['sumber' => 'admin'])) }}" 
                       class="px-4 py-2 font-black text-xs uppercase tracking-wider border-2 border-black transition-all {{ request('sumber') === 'admin' ? 'bg-purple-400 text-white shadow-[2px_2px_0px_0px_#000] border-black dark:border-white' : 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-800' }}">
                        🟣 Admin Aksi ({{ $counts['admin'] }})
                    </a>
                </div>
```
- Arti: Empat tautan tab filter (`Semua Sumber`, `User Reservasi`, `User Tagihan`, `Admin Aksi`) lengkap dengan angka total `$counts` dari database.
- Fungsi: `request()->except('page')` mereset paginasi ke halaman 1 setiap kali admin berpindah tab, sambil mempertahankan `search`, `tanggal_mulai`, dan `tanggal_selesai`. Tab pertama juga membuang key `sumber`.
- Kegunaan: Memilah log audit berdasarkan sumber pemicunya dengan warna pembeda (kuning, hijau, amber, ungu).
- Manfaat & Dampak: Tab "Semua Sumber" mengecek `!request()->has('sumber')` (baris 55), bukan `!request()->filled('sumber')`. Jika URL diakses dengan `?sumber=` (kosong), controller tetap menampilkan semua sumber, tetapi tab "Semua Sumber" tidak ikut tersorot kuning.

#### Baris 72-107: Form pencarian kata kunci dan rentang tanggal
```blade
                <!-- Search Form -->
                <form action="{{ route('admin.notifikasi-khusus.index') }}" method="GET" class="grid grid-cols-1 md:grid-cols-4 gap-4">
                    @if(request()->has('sumber'))
                        <input type="hidden" name="sumber" value="{{ request('sumber') }}">
                    @endif

                    <div class="flex flex-col gap-1">
                        <label class="text-[10px] font-black uppercase text-slate-500">Kata Kunci Deskripsi</label>
                        <input type="text" name="search" value="{{ request('search') }}" placeholder="Cari isi aktivitas..." 
                               class="border-4 border-black p-2.5 text-xs bg-white dark:bg-slate-900 text-black dark:text-white font-bold shadow-[2px_2px_0px_0px_#000] focus:ring-0 focus:border-black">
                    </div>

                    <div class="flex flex-col gap-1">
                        <label class="text-[10px] font-black uppercase text-slate-500">Mulai Tanggal</label>
                        <input type="date" name="tanggal_mulai" value="{{ request('tanggal_mulai') }}"
                               class="border-4 border-black p-2.5 text-xs bg-white dark:bg-slate-900 text-black dark:text-white font-bold shadow-[2px_2px_0px_0px_#000] focus:ring-0 focus:border-black">
                    </div>

                    <div class="flex flex-col gap-1">
                        <label class="text-[10px] font-black uppercase text-slate-500">Sampai Tanggal</label>
                        <input type="date" name="tanggal_selesai" value="{{ request('tanggal_selesai') }}"
                               class="border-4 border-black p-2.5 text-xs bg-white dark:bg-slate-900 text-black dark:text-white font-bold shadow-[2px_2px_0px_0px_#000] focus:ring-0 focus:border-black">
                    </div>

                    <div class="flex items-end gap-2">
                        <button type="submit" class="flex-1 p-2.5 bg-black dark:bg-white text-white dark:text-black border-2 border-black dark:border-white font-black text-xs uppercase shadow-[2.5px_2.5px_0px_0px_#000] dark:shadow-[2.5px_2.5px_0px_0px_#fff] hover:translate-y-[-2px] transition-all cursor-pointer">
                            Filter Data
                        </button>
                        @if(request()->anyFilled(['search', 'tanggal_mulai', 'tanggal_selesai']))
                            <a href="{{ route('admin.notifikasi-khusus.index', request()->only('sumber')) }}" class="p-2.5 bg-slate-200 dark:bg-slate-800 text-black dark:text-white font-black text-xs uppercase border-2 border-black dark:border-slate-700 shadow-[2.5px_2.5px_0px_0px_#000] dark:shadow-[2.5px_2.5px_0px_0px_#fff] hover:translate-y-[-2px] transition-all text-center">
                                Reset
                            </a>
                        @endif
                    </div>
                </form>
            </div>
```
- Arti: Form `GET` berisi input tersembunyi `sumber` (bila ada), kotak pencarian `search`, `tanggal_mulai`, `tanggal_selesai`, tombol "Filter Data", dan tautan "Reset" yang hanya tampil saat salah satu dari tiga input terisi.
- Fungsi: Tautan Reset memakai `request()->only('sumber')` agar saat admin membersihkan pencarian dan tanggal, ia tetap berada di tab sumber yang sama (berbeda dari `notifikasi/index.blade.php` yang ikut mereset tab).
- Kegunaan: Mempermudah investigasi insiden pada rentang tanggal atau kata kunci aktivitas tertentu.
- Manfaat & Dampak: Ketiga tag `<label>` di baris 79, 85, dan 91 tidak memiliki atribut `for` (dan inputnya tidak memiliki `id`), sehingga mengklik label tidak otomatis memfokuskan input dan pembaca layar tidak menautkan keduanya secara eksplisit.

#### Baris 109-198: Tabel log audit 7 kolom, tombol Detail `Js::from`, Hapus, dan paginasi
```blade
            <!-- Monitoring Logs List -->
            <div class="p-6 border-4 border-black dark:border-white bg-white dark:bg-slate-900 rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                <div class="admin-table-container">
                    <table class="admin-table">
                        <thead class="admin-table-thead">
                            <tr>
                                <th scope="col" class="admin-table-th text-center w-12">No.</th>
                                <th scope="col" class="admin-table-th text-center w-24">Sumber</th>
                                <th scope="col" class="admin-table-th w-36">Aktivitas</th>
                                <th scope="col" class="admin-table-th">Deskripsi Kejadian</th>
                                <th scope="col" class="admin-table-th w-36">Pemicu</th>
                                <th scope="col" class="admin-table-th text-center w-36">Waktu Kejadian</th>
                                <th scope="col" class="admin-table-th text-center w-36">Aksi</th>
                            </tr>
                        </thead>
                        <tbody class="admin-table-tbody">
                            @forelse($notifikasi as $log)
                                <tr class="admin-table-tr hover:bg-slate-50 dark:hover:bg-slate-800/40">
                                    <td class="admin-table-td text-center font-bold text-slate-500 dark:text-slate-400">
                                        {{ $loop->iteration + $notifikasi->firstItem() - 1 }}
                                    </td>
                                    
                                    <!-- Sumber Badge via Accessor -->
                                    <td class="admin-table-td text-center">
                                        <span class="px-2 py-1 text-[10px] font-black uppercase tracking-wider border-2 {{ $log->sumber_badge_class }}">
                                            {{ ucfirst($log->sumber) }}
                                        </span>
                                    </td>

                                    <!-- Tipe Aktivitas via Accessor -->
                                    <td class="admin-table-td font-black text-xs text-slate-800 dark:text-slate-200 uppercase tracking-wider">
                                        {{ $log->formatted_tipe_aktivitas }}
                                    </td>

                                    <td class="admin-table-td text-slate-700 dark:text-slate-300 font-bold text-xs leading-relaxed">
                                        {{ $log->deskripsi }}
                                    </td>

                                    <!-- User Pemicu via Accessor -->
                                    <td class="admin-table-td font-black text-xs text-slate-800 dark:text-slate-100">
                                        @if($log->user)
                                            <div>{{ $log->user->nama }}</div>
                                            <div class="text-[9px] text-slate-400 dark:text-slate-500 font-bold uppercase">{{ $log->user->role }}</div>
                                        @else
                                            <span class="text-slate-400 dark:text-slate-400 italic">System / Webhook</span>
                                        @endif
                                    </td>

                                    <td class="admin-table-td text-center text-xs text-slate-500 dark:text-slate-400 font-extrabold">
                                        {{ $log->created_at->format('d M Y H:i') }}
                                        <div class="text-[9px] text-slate-400 dark:text-slate-550 font-medium">{{ $log->created_at->diffForHumans() }}</div>
                                    </td>

                                    <!-- Action Buttons -->
                                    <td class="admin-table-td text-center">
                                        <div class="flex items-center justify-center gap-1.5">
                                            <!-- Detail Button menggunakan \Illuminate\Support\Js::from -->
                                            <button @click="openDetail({{ \Illuminate\Support\Js::from($log->toDetailPayload()) }})"
                                                    class="px-2.5 py-1 bg-cyan-300 hover:bg-cyan-400 text-black border-2 border-black font-black text-[10px] uppercase shadow-[1.5px_1.5px_0px_0px_#000] hover:translate-y-[-1px] transition-all cursor-pointer"
                                                    title="Lihat Data Detail">
                                                🔍 Detail
                                            </button>

                                            <form action="{{ route('admin.notifikasi-khusus.destroy', $log->id) }}" method="POST" data-confirm="Apakah Anda yakin ingin menghapus entri log monitoring ini?" data-title="Hapus Log Aktivitas" data-confirm-danger="true">
                                                @csrf
                                                @method('DELETE')
                                                <button type="submit" class="px-2.5 py-1 bg-red-400 hover:bg-red-500 text-white border-2 border-black dark:border-white font-black text-[10px] uppercase shadow-[1.5px_1.5px_0px_0px_#000] dark:shadow-[1.5px_1.5px_0px_0px_#fff] hover:translate-y-[-1px] transition-all cursor-pointer">
                                                    Hapus
                                                </button>
                                            </form>
                                        </div>
                                    </td>
                                </tr>
                            @empty
                                <tr>
                                    <td colspan="7" class="px-6 py-12 text-center text-slate-400 dark:text-slate-550 italic font-bold">
                                        🚫 Belum ada data audit log yang terekam untuk kriteria filter ini.
                                    </td>
                                </tr>
                            @endforelse
                        </tbody>
                    </table>
                </div>

                @if($notifikasi->hasPages())
                    <div class="mt-6">
                        {{ $notifikasi->links('vendor.pagination.neo-brutalist') }}
                    </div>
                @endif
            </div>
```
- Arti: Tabel 7 kolom berisi nomor urut lintas halaman, badge sumber, tipe aktivitas, deskripsi, user pemicu (atau "System / Webhook"), waktu absolut plus relatif (`diffForHumans()`), serta tombol Detail dan form Hapus per baris.
- Fungsi: Badge sumber dan label aktivitas diambil dari accessor model `App\Models\NotifikasiKhusus` (`sumber_badge_class`, `formatted_tipe_aktivitas`). Tombol Detail di baris 166 memanggil `openDetail({{ \Illuminate\Support\Js::from($log->toDetailPayload()) }})` (yang secara internal ekuivalen dengan direktif `@js()`), mengirim objek terstruktur `{ id, sumber, tipe, deskripsi, user, waktu, detail }` dari `NotifikasiKhusus.php:78` secara aman ke dalam atribut HTML. Form hapus memakai `@csrf`, `@method('DELETE')`, dan `data-confirm`.
- Kegunaan: Menyajikan jejak audit yang ringkas di tabel sekaligus membuka jalan ke payload JSON mentah per kejadian.
- Manfaat & Dampak: Di baris 159 dan 184 tercantum kelas `dark:text-slate-550`, yang bukan angka skala warna bawaan Tailwind CSS (`500` lalu `600`), sehingga kemungkinan diabaikan saat kompilasi CSS dan tetap memakai warna fallback `text-slate-400`. Selain itu, `$log->created_at` pada baris 158 tidak memakai `?->`.

#### Baris 200-258: Modal detail audit log (aksesibel) dengan tampilan JSON dan penutup
```blade
            <!-- MODAL DETAIL AUDIT LOG (Accessible Brutalist Modal) -->
            <div x-show="modalOpen" 
                 class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/60" 
                 x-cloak 
                 style="display: none;"
                 role="dialog"
                 aria-modal="true"
                 aria-labelledby="modal-title">
                
                <div class="bg-white dark:bg-slate-900 border-4 border-black dark:border-white w-full max-w-2xl p-6 shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] dark:shadow-[8px_8px_0px_0px_rgba(255,255,255,1)]"
                     @click.away="modalOpen = false">
                    
                    <div class="flex justify-between items-start border-b-4 border-black dark:border-white pb-3 mb-4">
                        <h4 id="modal-title" class="text-base font-black uppercase tracking-wider text-black dark:text-white">
                            🔍 DATA DETAIL AUDIT LOG
                        </h4>
                        <button @click="modalOpen = false" class="text-slate-500 hover:text-black dark:hover:text-white font-black text-xl cursor-pointer p-1" aria-label="Tutup Modal">&times;</button>
                    </div>

                    <div class="space-y-3 text-xs font-bold text-slate-800 dark:text-slate-200">
                        <div class="grid grid-cols-3 gap-2 border-b border-slate-200 dark:border-slate-800 pb-2">
                            <span class="text-slate-400 dark:text-slate-500 uppercase">Sumber / Aktivitas</span>
                            <span class="col-span-2 font-black" x-text="selectedLog ? selectedLog.sumber + ' — ' + selectedLog.tipe : ''"></span>
                        </div>

                        <div class="grid grid-cols-3 gap-2 border-b border-slate-200 dark:border-slate-800 pb-2">
                            <span class="text-slate-400 dark:text-slate-500 uppercase">Waktu Kejadian</span>
                            <span class="col-span-2 font-black" x-text="selectedLog ? selectedLog.waktu : ''"></span>
                        </div>

                        <div class="grid grid-cols-3 gap-2 border-b border-slate-200 dark:border-slate-800 pb-2">
                            <span class="text-slate-400 dark:text-slate-500 uppercase">User Pemicu</span>
                            <span class="col-span-2 font-black" x-text="selectedLog ? selectedLog.user : ''"></span>
                        </div>

                        <div class="flex flex-col gap-2 bg-yellow-50 dark:bg-yellow-950/20 p-4 border-2 border-black text-black dark:text-yellow-100">
                            <span class="text-[10px] font-black uppercase tracking-widest text-slate-500">Deskripsi Kejadian</span>
                            <p class="font-bold text-xs whitespace-pre-line leading-relaxed" x-text="selectedLog ? selectedLog.deskripsi : ''"></p>
                        </div>

                        <div class="flex flex-col gap-2">
                            <span class="text-[10px] font-black uppercase tracking-widest text-slate-500">Payload Data JSON</span>
                            <div class="bg-slate-900 text-emerald-400 p-4 border-2 border-black overflow-x-auto rounded-none max-h-60 scrollbar-thin">
                                <pre class="font-mono text-[11px]" x-text="selectedLog && selectedLog.detail ? JSON.stringify(selectedLog.detail, null, 4) : 'Tidak ada data detail tambahan.'"></pre>
                            </div>
                        </div>
                    </div>

                    <div class="flex justify-end border-t-4 border-black dark:border-white pt-4 mt-6">
                        <button @click="modalOpen = false" class="px-5 py-2 border-2 border-black font-black text-xs uppercase bg-slate-100 dark:bg-slate-800 text-black dark:text-white hover:bg-slate-200 dark:hover:bg-slate-700 shadow-[2px_2px_0px_0px_#000] cursor-pointer">
                            Tutup Detail
                        </button>
                    </div>
                </div>
            </div>

        </div>
    </div>
</x-app-layout>
```
- Arti: Modal dialog selebar `max-w-2xl` yang sudah dilengkapi atribut ARIA (`role="dialog"`, `aria-modal="true"`, `aria-labelledby="modal-title"`, `aria-label="Tutup Modal"`), menampilkan metadata kejadian, kotak deskripsi kuning muda, serta blok terminal gelap berisi `JSON.stringify(selectedLog.detail, null, 4)` yang bisa digulir (`max-h-60 overflow-x-auto`).
- Fungsi: Seluruh data dirender memakai `x-text` sehingga aman dari XSS meskipun `data_detail` menyimpan payload mentah dari webhook atau input user. Modal dapat ditutup lewat klik tombol `&times;`, tombol "Tutup Detail", klik di luar kotak (`@click.away`), atau menekan tombol Escape (`@keydown.escape.window` di baris 15).
- Kegunaan: Memeriksa struktur data teknis (misalnya ID tagihan, ID reservasi, atau payload callback) saat melakukan troubleshooting tanpa harus membuka database.
- Manfaat & Dampak: Implementasi modal di sini lebih matang secara aksesibilitas dan keamanan tampilan dibandingkan modal di `notifikasi/index.blade.php` karena sudah memasang ARIA, listener Escape, serta batas tinggi `max-h-60` pada blok payload.

**Catatan Baris Kritis**
- Baris 37-45: Tombol "Bersihkan Semua Log" mengecek `$notifikasi->count() > 0` (jumlah baris halaman/filter saat ini), tetapi endpoint `admin.notifikasi-khusus.clear` menjalankan `NotifikasiKhusus::truncate()` yang menghapus seluruh isi tabel tanpa memedulikan filter aktif.
- Baris 55: Kondisi `!request()->has('sumber')` membuat tab "Semua Sumber" tidak aktif bila URL memiliki `?sumber=` kosong (sebaiknya `!request()->filled('sumber')`).
- Baris 166 dan 222-243: Kombinasi `\Illuminate\Support\Js::from($log->toDetailPayload())` dan `x-text` (termasuk `JSON.stringify`) aman dari XSS.
- Baris 172-174: Form hapus per baris sudah memasang `@csrf`, `@method('DELETE')`, dan `data-confirm`.
