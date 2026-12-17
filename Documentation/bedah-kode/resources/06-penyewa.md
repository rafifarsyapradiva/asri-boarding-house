[Kembali ke indeks master resources/](../kode-resources.md)

# Bedah kode Klaster 06: Views portal penyewa

Dokumen ini membedah tuntas 13 file Blade di bawah `resources/views/penyewa/` dari baris pertama sampai penutup file. Isinya mencakup halaman utama penyewa aktif dan calon penyewa yang masih menunggu reservasi, ruang obrolan beserta riwayatnya, pengelolaan akun, daftar peraturan kost, riwayat pembayaran, modul keluhan, log notifikasi, sampai rincian tagihan dengan tombol bayar Midtrans Snap.

---

## `resources/views/penyewa/dashboard.blade.php` (435 baris)

**Konteks File**
File ini menjadi beranda utama penyewa yang status huniannya sudah aktif di rute `GET /penyewa/dashboard` (`penyewa.dashboard`). `App\Http\Controllers\Penyewa\DashboardController::index()` merendernya setelah melewati grup middleware `auth`, `role:penyewa`, `ensure.profile.complete`, `ensure.password.changed`, dan `ensure.tenant.active`. Tampilannya menumpang pada layout `<x-app-layout>`, memakai accessor model `App\Models\Tagihan` (termasuk `banner_status`), memuat Chart.js untuk dua grafik, serta menyisipkan Midtrans Snap yang menembak endpoint `POST /penyewa/pembayaran/{tagihan}/token` (`penyewa.pembayaran.token`).

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Pembuka layout dan slot judul halaman
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-extrabold text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Dashboard Penyewa') }}
        </h2>
    </x-slot>



    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
```
- Arti: Halaman ini membungkus seluruh kontennya memakai komponen layout utama aplikasi, mengisi bagian header dengan judul tebal huruf kapital, lalu membuka wadah konten selebar `max-w-7xl`.
- Fungsi: Blade merender `resources/views/layouts/app.blade.php`, melewatkan blok `header` ke variabel `$header` (yang otomatis masuk ke pita kuning Neo-Brutalism bila `$isBrutalistHeader` aktif), dan memanggil helper lokalisasi `__()` untuk teks judul.
- Kegunaan: Menjaga konsistensi sidebar, topbar, skrip toast global, serta dukungan mode gelap dengan seluruh halaman portal lainnya.
- Manfaat & Dampak: Kelas `space-y-6` memberi jarak vertikal otomatis antar seksi tanpa perlu menulis margin manual di tiap blok. Jika `<x-app-layout>` dilepas, halaman kehilangan CSS Vite, Alpine.js, token CSRF, dan helper `window.showToast` yang dibutuhkan skrip pembayaran di bawah.

#### Baris 13-35: Banner pengumuman sistem dari pengelola
```blade
            <!-- Announcement Banners (System Notifications) -->
            @if(isset($pengumuman) && $pengumuman->isNotEmpty())
                <div class="space-y-4">
                    @foreach($pengumuman as $p)
                        <div class="bg-yellow-200 dark:bg-yellow-950/40 border-4 border-black dark:border-white p-5 text-black dark:text-yellow-200 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] transition-all duration-200 hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000000] dark:hover:shadow-[6px_6px_0px_0px_#ffffff]">
                            <div class="flex items-start gap-4">
                                <span class="text-2xl bg-white dark:bg-slate-900 border-2 border-black dark:border-white p-2 shrink-0 shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff]">
                                    📢
                                </span>
                                <div class="flex-1">
                                    <div class="flex items-center justify-between gap-4">
                                        <h3 class="text-sm font-black uppercase tracking-wider text-slate-900 dark:text-slate-100">{{ $p->judul }}</h3>
                                        <span class="text-[9px] font-extrabold text-slate-500 dark:text-slate-400">{{ $p->created_at->diffForHumans() }}</span>
                                    </div>
                                    <p class="text-xs font-bold text-slate-800 dark:text-slate-300 mt-2 whitespace-pre-line leading-relaxed">
                                        {{ $p->isi }}
                                    </p>
                                </div>
                            </div>
                        </div>
                    @endforeach
                </div>
            @endif
```
- Arti: Blok ini mengecek apakah variabel `$pengumuman` ada dan tidak kosong, lalu mencetak setiap pengumuman aktif dalam kotak kuning bergaris tepi tebal.
- Fungsi: `@if` mencegah render wadah kosong, sementara `@foreach` menelusuri koleksi `Pengumuman` yang dikirim controller (diambil lewat `Pengumuman::where('is_active', true)->latest()->get()`). Semua teks di-escape memakai `{{ }}`, dan `diffForHumans()` mengubah timestamp Carbon menjadi selisih waktu relatif.
- Kegunaan: Menyampaikan info siaran kost seperti jadwal pemadaman listrik, pembersihan tangki air, atau aturan sementara tepat di bagian paling atas dashboard.
- Manfaat & Dampak: Kelas `whitespace-pre-line` mempertahankan baris baru yang diketik admin tanpa harus memakai `{!! !!}` yang rawan XSS. Namun, baris 25 memanggil `$p->created_at->diffForHumans()` tanpa operator null-safe `?->`; bila suatu saat ada baris `pengumuman` dengan `created_at` bernilai `null`, halaman langsung lempar `Error: Call to a member function diffForHumans() on null`.

#### Baris 37-74: Kartu ringkasan kamar dan tipe kamar
```blade
             <!-- Summary Cards Section -->
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 xl:grid-cols-5 gap-4">
                <!-- Card 1: Kamar Saya -->
                <div class="bg-blue-300 dark:bg-blue-950 p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] transition-all duration-200 hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000000] dark:hover:shadow-[6px_6px_0px_0px_#ffffff]">
                    <!-- header & ikon kunci -->
                    <div class="mt-3">
                        <div class="text-2xl font-black text-black dark:text-white tracking-tight">Kamar {{ $nomorKamar }}</div>
                        <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-slate-300 font-extrabold">
                            <span>Lantai {{ $lantaiKamar }}</span>
                            <span class="px-1.5 py-0.5 border-2 border-black dark:border-white bg-white text-black text-[9px] uppercase font-black">Aktif</span>
                        </div>
                    </div>
                </div>

                <!-- Card 2: Tipe Kamar -->
                <div class="bg-emerald-300 dark:bg-emerald-950 p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] transition-all duration-200 hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000000] dark:hover:shadow-[6px_6px_0px_0px_#ffffff]">
                    <!-- header & ikon gedung -->
                    <div class="mt-3">
                        <div class="text-2xl font-black text-black dark:text-white tracking-tight capitalize">{{ $tipeKamar }}</div>
                        <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-slate-300 font-extrabold">
                            <span class="font-black">Rp {{ number_format($hargaSewa, 0, ',', '.') }}/bln</span>
                        </div>
                    </div>
                </div>
```
- Arti: Membuka grid responsif yang melebar dari 1 kolom di ponsel hingga 5 kolom di layar `xl`, lalu mengisi dua kartu pertama untuk nomor kamar beserta lantainya serta tipe kamar beserta tarif sewa bulanan.
- Fungsi: Blade menyisipkan `$nomorKamar`, `$lantaiKamar`, `$tipeKamar`, dan memformat angka `$hargaSewa` dengan `number_format(..., 0, ',', '.')` agar tampil memakai pemisah ribuan titik tanpa desimal. Baris 43 menambahkan `animate-pulse` pada kotak ikon kunci SVG.
- Kegunaan: Memberi rangkuman cepat identitas kamar yang sedang ditempati penyewa dan biaya sewa rutinnya.
- Manfaat & Dampak: Nilai fallback `'-'` dan `0` sudah disiapkan di `DashboardController::index()` sehingga `number_format()` aman menerima angka. Perhatikan bahwa lencana `Aktif` di baris 53 ditulis statis (hardcode), bukan membaca `$penyewa->status`; selama middleware `ensure.tenant.active` terpasang, label ini selalu cocok, tetapi bisa menyesatkan jika view ini pernah dipakai ulang untuk akun non-aktif.

#### Baris 76-129: Kartu uang jaminan, tagihan belum lunas, dan total terbayar
```blade
                <!-- Card 3: Uang Jaminan -->
                <div class="bg-purple-300 dark:bg-purple-950 p-5 border-4 border-black dark:border-white ...">
                    <!-- baris 78-85: label Uang Jaminan & ikon gembok SVG -->
                    <div class="mt-3">
                        <div class="text-xl font-black text-black dark:text-white tracking-tight leading-none">Rp {{ number_format($depositAmount, 0, ',', '.') }}</div>
                        <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-slate-300 font-extrabold">
                            <span>Status: Lunas</span>
                        </div>
                    </div>
                </div>

                <!-- Card 4: Belum Lunas -->
                <div class="bg-amber-300 dark:bg-amber-950 p-5 border-4 border-black dark:border-white ...">
                    <!-- baris 96-103: label Belum Lunas & ikon peringatan SVG -->
                    <div class="mt-3">
                        <div class="text-2xl font-black text-black dark:text-white tracking-tight">{{ $tagihanBelumLunas }} Tagihan</div>
                        <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[9px] text-black dark:text-slate-300 font-extrabold">
                            <span>{{ $activeTagihan ? 'Tempo: ' . $activeTagihan->tanggal_jatuh_tempo->format('d/m') : 'Semua Lunas' }}</span>
                        </div>
                    </div>
                </div>

                <!-- Card 5: Total Terbayar -->
                <div class="bg-teal-300 dark:bg-teal-950 p-5 border-4 border-black dark:border-white ...">
                    <!-- baris 114-121: label Total Terbayar & ikon centang SVG -->
                    <div class="mt-3">
                        <div class="text-xl font-black text-black dark:text-white tracking-tight leading-none">{{ $lunasCount }} Invoice</div>
                        <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-slate-300 font-extrabold">
                            <span>Rp {{ number_format($totalPaidAmount, 0, ',', '.') }}</span>
                        </div>
                    </div>
                </div>
            </div>
```
- Arti: Melengkapi tiga kartu ringkasan tersisa: nominal uang jaminan (deposit), jumlah tagihan yang belum lunas beserta tanggal jatuh temponya, dan total akumulasi invoice yang sudah dibayar.
- Fungsi: Ketiganya membaca angka hasil agregasi tunggal di `DashboardController::index()` (`$depositAmount`, `$tagihanBelumLunas`, `$lunasCount`, `$totalPaidAmount`). Pada baris 107, operator ternary memeriksa apakah `$activeTagihan` ada untuk mencetak format tanggal `d/m` atau teks `'Semua Lunas'`.
- Kegunaan: Memudahkan penyewa memantau kewajiban finansial berjalan dan catatan depositnya begitu masuk ke portal.
- Manfaat & Dampak: Ada dua titik rawan di sini. Pertama, `Status: Lunas` pada baris 89 ditulis mati; meski `$depositAmount` bernilai `0` atau penyewa masuk tanpa deposit, layar tetap menulis lunas. Kedua, baris 107 memanggil `->tanggal_jatuh_tempo->format('d/m')` tanpa cek null, padahal baris 144 mengecek null pada kolom yang sama. Jika ada tagihan aktif tanpa `tanggal_jatuh_tempo`, halaman ini akan meledak.

#### Baris 132-166: Banner peringatan tagihan aktif dan keterlambatan 3 tahap
```blade
            <!-- Active Tagihan Visual Alert Banner -->
            @if($activeTagihan)
                @php $banner = $activeTagihan->banner_status; @endphp
                <div class="admin-card {{ $banner['color'] }}">
                    <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
                        <div class="flex items-start gap-4">
                            <span class="w-12 h-12 border-2 border-black dark:border-white bg-white dark:bg-slate-900 shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] flex items-center justify-center text-xl shrink-0">
                                💳
                            </span>
                            <div>
                                <h3 class="text-base font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">{{ $banner['title'] }} (#{{ $activeTagihan->order_id }})</h3>
                                <p class="text-xs font-bold text-slate-700 dark:text-slate-300 mt-1">
                                    {{ $banner['message'] }} Jatuh tempo pada: <strong>{{ $activeTagihan->tanggal_jatuh_tempo ? $activeTagihan->tanggal_jatuh_tempo->format('d M Y') : '-' }}</strong>
                                </p>
                                @if($activeTagihan->nominal_denda > 0)
                                    <p class="text-xs font-bold text-red-600 dark:text-red-400 mt-1">
                                        Rincian: Pokok Rp {{ number_format($activeTagihan->nominal_pokok, 0, ',', '.') }} + Denda Rp {{ number_format($activeTagihan->nominal_denda, 0, ',', '.') }}
                                    </p>
                                @endif
                            </div>
                        </div>
                        <div class="flex items-center gap-3 shrink-0">
                            <span class="text-lg font-black text-slate-900 dark:text-slate-100 mr-2">
                                Rp {{ number_format($activeTagihan->nominal_total, 0, ',', '.') }}
                            </span>
                            <a href="{{ route('penyewa.tagihan.show', $activeTagihan) }}" class="admin-btn-secondary">
                                Detail
                            </a>
                            <button id="btn-bayar-dashboard" class="admin-btn-primary">
                                Bayar Sekarang
                            </button>
                        </div>
                    </div>
                </div>
            @endif
```
- Arti: Ketika penyewa punya satu tagihan aktif (berstatus `pending`, `terlambat`, atau `gagal`), blok ini menampilkan kartu peringatan berwarna dinamis lengkap dengan judul, pesan, tanggal jatuh tempo, rincian denda jika ada, total tagihan, tautan `Detail`, serta tombol `Bayar Sekarang`.
- Fungsi: Baris 134 memanggil accessor `$activeTagihan->banner_status` yang didefinisikan di `App\Models\Tagihan::getBannerStatusAttribute()` (baris 88-134). Accessor itu mengembalikan array `['color', 'title', 'message']` berdasarkan kondisi `$isLate` (`computed_status === 'terlambat' || bulan_keterlambatan > 0`) dan nilai `(int) $this->bulan_keterlambatan`:
  - Belum terlambat (`!$isLate`): warna `bg-yellow-100 dark:bg-yellow-950/40`, judul `Tagihan Menunggu Pembayaran`, pesan menghitung mundur hari menuju jatuh tempo (`$daysLeft > 0`), penanda hari terakhir (`$daysLeft === 0`), atau lewat batas.
  - Keterlambatan tahap 1 (`bulan_keterlambatan === 1`): warna `bg-orange-100 dark:bg-orange-950/40`, judul `Tagihan Terlambat (Bulan 1)`, pesan bahwa tagihan terlambat namun belum ada denda.
  - Keterlambatan tahap 2 (`bulan_keterlambatan === 2`): warna `bg-rose-100 dark:bg-rose-950/40`, judul `Tagihan Terlambat (Bulan 2)`, pesan bahwa wali atau orang tua sudah dihubungi terkait tunggakan.
  - Keterlambatan tahap 3+ (`default` di ekspresi `match`): warna `bg-red-200 dark:bg-red-950`, judul `Tagihan Terlambat (Bulan 3+)`, pesan bahwa denda keterlambatan 5% diberlakukan secara berkala.
- Kegunaan: Memberi eskalasi visual yang makin tegas sesuai lama tunggakan penyewa sekaligus menyediakan jalan pintas satu klik menuju popup pembayaran Midtrans Snap lewat `id="btn-bayar-dashboard"`.
- Manfaat & Dampak: Memindahkan logika 3 tahap keterlambatan ke accessor model membuat template Blade tetap tipis. Namun ada celah logika pada `match((int) $this->bulan_keterlambatan)`: kalau `tanggal_jatuh_tempo` baru lewat 1 hari sehingga `computed_status` berubah jadi `'terlambat'`, tetapi scheduler belum menaikkan `bulan_keterlambatan` (masih `0` atau `null`), `(int) 0` jatuh ke cabang `default` dan memunculkan banner merah `Tagihan Terlambat (Bulan 3+)`. Selain itu, baris 148 membaca `nominal_pokok` mentah, bukan `nominal_pokok_display` seperti di `tagihan/show.blade.php`.

#### Baris 168-182: Kartu pintasan lapor keluhan
```blade
            <!-- Quick Help / Complaint Card -->
            <div class="bg-cyan-300 dark:bg-cyan-800 border-4 border-black dark:border-white p-6 text-black dark:text-white shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] dark:shadow-[6px_6px_0px_0px_rgba(255,255,255,1)] flex flex-col md:flex-row items-center justify-between gap-6">
                <div class="flex items-center gap-4">
                    <span class="text-3xl bg-white dark:bg-slate-900 border-2 border-black dark:border-white p-2 shrink-0">🛠️</span>
                    <div>
                        <h3 class="text-lg font-black uppercase tracking-wider">Ada Fasilitas Rusak atau Bermasalah?</h3>
                        <p class="text-xs font-bold mt-1 text-slate-800 dark:text-slate-200">Laporkan kran bocor, wifi mati, kebersihan, atau masalah keamanan langsung ke pengelola.</p>
                    </div>
                </div>
                <div class="shrink-0">
                    <a href="{{ route('penyewa.keluhan.create') }}" class="admin-btn-primary bg-yellow-400 text-black">
                        Buat Laporan Keluhan
                    </a>
                </div>
            </div>
```
- Arti: Panel panggilan aksi berwarna cyan yang mengajak penyewa melapor jika menemukan kerusakan fasilitas, lengkap dengan tombol kuning menuju form pembuatan keluhan.
- Fungsi: `route('penyewa.keluhan.create')` menghasilkan URL `/penyewa/keluhan/create`. Layout berubah dari tumpukan vertikal di mobile menjadi sejajar kiri-kanan di breakpoint `md`.
- Kegunaan: Memotong jalur navigasi agar penyewa tidak harus membuka sidebar dulu saat ingin membuat tiket keluhan.
- Manfaat & Dampak: Menggunakan named route membuat tautan tetap valid jika prefix URL berubah. Jika kelas `shrink-0` pada wadah tombol dihapus, tombol bisa terpotong atau menyempit saat teks deskripsi di sisi kiri melebar.

#### Baris 184-201: Wadah kanvas dua grafik Chart.js
```blade
            <!-- Chart.js Section -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- Bar Chart: Pengeluaran 12 Bulan Terakhir -->
                <div class="lg:col-span-2 admin-card">
                    <h3 class="text-base font-black text-slate-900 dark:text-slate-100 mb-4 uppercase tracking-wide">Tren Pengeluaran Sewa (12 Bulan Terakhir)</h3>
                    <div class="relative" style="height: 250px;">
                        <canvas id="chartPemasukan"></canvas>
                    </div>
                </div>

                <!-- Doughnut Chart: Status Tagihan -->
                <div class="admin-card">
                    <h3 class="text-base font-black text-slate-900 dark:text-slate-100 mb-4 uppercase tracking-wide">Status Tagihan</h3>
                    <div class="relative" style="height: 250px;">
                        <canvas id="chartStatusKamar"></canvas>
                    </div>
                </div>
            </div>
```
- Arti: Membagi layar menjadi 3 kolom pada breakpoint `lg`; dua kolom pertama memuat elemen `<canvas>` untuk grafik batang pengeluaran sewa 12 bulan terakhir, sedangkan satu kolom sisanya memuat grafik donat status tagihan.
- Fungsi: Setiap `<canvas>` dibungkus `div` dengan `position: relative` dan tinggi tetap `250px`. Pengaturan ini wajib bagi Chart.js saat `maintainAspectRatio: false` diaktifkan agar grafik mengisi tinggi 250px tanpa memanjang terus.
- Kegunaan: Menyajikan visualisasi pola bayar bulanan dan proporsi status tagihan (`Lunas`, `Belum Lunas`, `Lainnya`).
- Manfaat & Dampak: Perhatikan nama ID `chartPemasukan` dan `chartStatusKamar` yang masih mewarisi istilah dashboard admin (diubah menjadi pengeluaran dan status tagihan di sisi penyewa). Jangan mengganti ID ini tanpa ikut memperbarui `document.getElementById(...)` pada baris 284 dan 331, kalau tidak Chart.js akan gagal inisialisasi.

#### Baris 203-275: Tabel tagihan terbaru dan tautan paginasi
```blade
            <!-- Tabel Tagihan Terbaru Section -->
            <div class="admin-card">
                <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                    <h3 class="text-base font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">Tagihan Terbaru</h3>
                    <p class="admin-subtitle">Daftar transaksi tagihan Anda.</p>
                </div>
                
                <div class="admin-table-container">
                    <table class="admin-table">
                        <!-- thead: Periode, Order ID, Jatuh Tempo, Nominal Total, Metode, Status, Aksi -->
                        <tbody class="admin-table-tbody">
                            @forelse($latestTagihan as $t)
                                <tr class="admin-table-tr">
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                        {{ sprintf('%02d/%d', $t->periode_bulan, $t->periode_tahun) }}
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-bold">
                                        #{{ $t->order_id }}
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                        {{ $t->tanggal_jatuh_tempo ? $t->tanggal_jatuh_tempo->format('d M Y') : '-' }}
                                    </td>
                                    <td class="admin-table-td text-right font-extrabold text-slate-800 dark:text-slate-100">
                                        Rp {{ number_format($t->nominal_total, 0, ',', '.') }}
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 capitalize font-medium">
                                        {{ $t->metode_pembayaran ?: '-' }}
                                    </td>
                                    <td class="admin-table-td">
                                        <span class="admin-badge {{ $t->status_badge_class }}">
                                            {{ strtoupper($t->status) }}
                                        </span>
                                    </td>
                                    <td class="admin-table-td">
                                        <div class="flex items-center gap-3">
                                            <a href="{{ route('penyewa.tagihan.show', $t) }}" class="text-xs font-bold text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-300">
                                                Detail
                                            </a>
                                            @if($t->status === 'lunas' && $t->pembayaran_terkonfirmasi)
                                                <a href="{{ route('penyewa.nota.cetak', $t->pembayaran_terkonfirmasi->id) }}" target="_blank" class="text-xs font-bold text-green-600 hover:text-green-800 dark:text-green-400 dark:hover:text-green-300">
                                                    Nota PDF
                                                </a>
                                            @endif
                                        </div>
                                    </td>
                                </tr>
                            @empty
                                <tr>
                                    <td colspan="7" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada transaksi tagihan.</td>
                                </tr>
                            @endforelse
                        </tbody>
                    </table>
                </div>
                @if($latestTagihan instanceof \Illuminate\Pagination\LengthAwarePaginator && $latestTagihan->hasPages())
                    <div class="mt-6">
                        {{ $latestTagihan->links('vendor.pagination.neo-brutalist') }}
                    </div>
                @endif
            </div>

        </div>
    </div>
```
- Arti: Menampilkan daftar 10 tagihan terakhir per halaman dalam tabel 7 kolom, lengkap dengan kondisi kosong (`@empty`), tombol `Detail`, tautan `Nota PDF` khusus yang sudah lunas, dan paginasi kustom Neo-Brutalist.
- Fungsi: `@forelse` melakukan iterasi atas `$latestTagihan`. Periode diformat dengan `sprintf('%02d/%d', ...)` agar bulan satu digit selalu mendapat nol di depan (misal `08/2026`). Baris 251 mengecek `$t->status === 'lunas'` sekaligus accessor `$t->pembayaran_terkonfirmasi` (yang mencari record pembayaran berstatus `settlement`, `capture`, atau `cash_confirmed`).
- Kegunaan: Memberi akses langsung ke riwayat invoice terbaru dan cetak bukti bayar tanpa harus pindah ke menu `Tagihan Saya`.
- Manfaat & Dampak: Ada tiga hal yang patut diperhatikan. Pertama, baris 242 memakai `status_badge_class` (berbasis `computed_status`), sementara baris 243 mencetak `strtoupper($t->status)` mentah dari database; akibatnya tagihan `pending` yang sudah lewat jatuh tempo bisa tampil sebagai badge merah bertuliskan `PENDING`. Kedua, `DashboardController::index()` tidak melakukan `->with('pembayaran')` pada `$latestTagihan`, sehingga setiap baris lunas memicu query tambahan (N+1) saat mengakses `$t->pembayaran_terkonfirmasi`. Ketiga, tautan `Nota PDF` (baris 252) memakai `target="_blank"` tanpa `rel="noopener noreferrer"`.

#### Baris 277-328: Stack skrip Chart.js dan konfigurasi grafik batang
```blade
@push('scripts')
    <!-- Load Chart.js with defer/async -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js" defer></script>
    <!-- Chart.js Initialization -->
    <script>
        document.addEventListener('DOMContentLoaded', function () {
            // [1] Bar Chart — Pengeluaran 12 Bulan Terakhir
            new Chart(document.getElementById('chartPemasukan'), {
                type: 'bar',
                data: { 
                    labels: @json($labelsBulan), 
                    datasets: [{ 
                        label: 'Pengeluaran Sewa (Rp)',
                        data: @json($dataPemasukan), 
                        backgroundColor: '#3B82F6', // Bold Blue
                        borderColor: '#000000',
                        borderWidth: 3
                    }] 
                },
                options: { 
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        x: {
                            ticks: {
                                font: {
                                    family: 'Space Grotesk',
                                    weight: 'bold'
                                }
                            }
                        },
                        y: {
                            ticks: {
                                font: {
                                    family: 'Space Grotesk',
                                    weight: 'bold'
                                }
                            }
                        }
                    },
                    plugins: {
                        legend: {
                            labels: {
                                font: {
                                    family: 'Space Grotesk',
                                    weight: 'bold'
                                }
                            }
                        }
                    }
                }
            });
```
- Arti: Mendorong tag `<script>` ke `@stack('scripts')` di akhir `layouts/app.blade.php` untuk memuat pustaka Chart.js dari CDN jsDelivr, lalu menginisialisasi grafik batang setelah DOM selesai diparsing.
- Fungsi: Direktif `@json()` mengubah array PHP `$labelsBulan` dan `$dataPemasukan` menjadi literal JSON yang aman di dalam JavaScript. Karena tag Chart.js memakai atribut `defer`, browser mengeksekusinya secara berurutan tepat sebelum event `DOMContentLoaded` ditembakkan.
- Kegunaan: Menggambar tren pembayaran sewa 12 bulan terakhir memakai warna biru solid (`#3B82F6`), garis tepi hitam 3px, dan font `Space Grotesk` agar serasi dengan tema Neo-Brutalism.
- Manfaat & Dampak: URL CDN tidak mengunci versi mayor/minor (misal `@4.4.x`) dan tidak menyertakan atribut Subresource Integrity (`integrity`). Jika jsDelivr merilis breaking change atau sedang down, halaman tidak punya pengecekan `typeof Chart !== 'undefined'` dan langsung memunculkan error di konsol.

#### Baris 330-359: Konfigurasi grafik donat status tagihan
```blade
            // [2] Doughnut Chart — Status Tagihan (Lunas/Belum Lunas/Lainnya)
            new Chart(document.getElementById('chartStatusKamar'), {
                type: 'doughnut',
                data: { 
                    labels: ['Lunas','Belum Lunas','Lainnya'],
                    datasets: [{ 
                        data: @json([$tersedia,$terisi,$maintenance]),
                        backgroundColor: ['#10B981', '#F59E0B', '#6B7280'], // Emerald, Amber, Gray
                        borderColor: '#000000',
                        borderWidth: 3
                    }] 
                },
                options: { 
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            labels: {
                                font: {
                                    family: 'Space Grotesk',
                                    weight: 'bold'
                                }
                            }
                        }
                    }
                }
            });
        });
    </script>
@endpush
```
- Arti: Membuat grafik donat kedua untuk memperlihatkan perbandingan jumlah tagihan yang lunas, belum lunas, dan lainnya (`kadaluarsa` atau `gagal`).
- Fungsi: Baris 336 membungkus tiga variabel integer `[$tersedia, $terisi, $maintenance]` menjadi array JSON. Di `DashboardController::index()` (baris 95-97), ketiganya adalah alias kompatibilitas dari `$lunasCount`, `$tagihanBelumLunas`, dan `$gagalKadaluarsaCount`.
- Kegunaan: Memberi ringkasan proporsi status invoice penyewa secara cepat dalam tiga warna kontras (emerald, amber, abu-abu).
- Manfaat & Dampak: Nama variabel `$tersedia`, `$terisi`, dan `$maintenance` bisa membingungkan developer baru karena terdengar seperti status kamar. Jika salah satu urutan di array diubah tanpa menyesuaikan `labels`, warna dan label grafik akan tertukar.

#### Baris 361-435: Integrasi Midtrans Snap di dashboard dan penutup file
```blade
    <!-- Midtrans Snap Script integration if there is an active invoice -->
    @if ($activeTagihan)
        <script src="{{ config('midtrans.snap_url') }}" data-client-key="{{ config('midtrans.client_key') }}"></script>
        <script>
            (function() {
                let isProcessing = false;
                const btn = document.getElementById('btn-bayar-dashboard');
                if (btn) {
                    btn.addEventListener('click', async function(e) {
                        e.preventDefault();
                        if (isProcessing) return;
                        isProcessing = true;
                        
                        this.disabled = true;
                        this.textContent = 'Memproses...';
                        
                        try {
                            const response = await fetch('{{ route("penyewa.pembayaran.token", $activeTagihan) }}', {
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
                                    if (typeof window.showToast === 'function') window.showToast('Pembayaran gagal: ' + (result.status_message || 'Silakan coba lagi.'), 'error');
                                    window.location.reload();
                                },
                                onClose: function() {
                                    isProcessing = false;
                                    const button = document.getElementById('btn-bayar-dashboard');
                                    if (button) {
                                        button.disabled = false;
                                        button.textContent = 'Bayar Sekarang';
                                    }
                                }
                            });
                        } catch (error) {
                            if (typeof window.showToast === 'function') window.showToast('Terjadi kesalahan: ' + error.message, 'error');
                            isProcessing = false;
                            this.disabled = false;
                            this.textContent = 'Bayar Sekarang';
                        }
                    });
                }
            })();
        </script>
    @endif
</x-app-layout>

{{-- Tenant Dashboard: Quick access to active invoices, Wi-Fi credentials, and room rules --}}
```
- Arti: Jika `$activeTagihan` ada, blok ini memuat skrip eksternal `snap.js` milik Midtrans dan memasang event listener `click` pada tombol `#btn-bayar-dashboard` di dalam fungsi IIFE agar variabel `isProcessing` tidak bocor ke scope global.
- Fungsi: Saat tombol diklik, kode mengunci tombol dan mengganti label menjadi `'Memproses...'` supaya klik ganda tidak mengirim request token dua kali. Selanjutnya `fetch()` mengirim `POST` ke `penyewa.pembayaran.token` (dibatasi `throttle:15,1`) sambil menyertakan header `X-CSRF-TOKEN`. Jika respons sukses dan berisi `data.snap_token`, `window.snap.pay()` membuka popup pembayaran Midtrans dengan empat callback (`onSuccess`, `onPending`, `onError`, `onClose`). Baris 435 hanyalah komentar Blade yang tidak dikirim ke browser.
- Kegunaan: Memungkinkan penyewa melunasi tagihan aktif langsung dari banner dashboard tanpa harus membuka halaman detail tagihan terlebih dulu.
- Manfaat & Dampak: Ada beberapa perbedaan dibanding implementasi di `tagihan/show.blade.php`. Pertama, blok ini berada di luar `@push('scripts')`, sehingga dieksekusi di tengah `<main>` sebelum `window.showToast` didefinisikan (aman selama user baru mengklik setelah halaman selesai dimuat). Kedua, tidak ada guard `typeof window.snap === 'undefined'`; jika AdBlock memblokir `snap.js`, error yang muncul berupa `TypeError` mentah dari browser. Ketiga, pada `onError` (baris 410-411), `window.showToast()` langsung diikuti `window.location.reload()`, sehingga notifikasi error hanya berkedip sekejap sebelum halaman dimuat ulang. Keempat, komentar baris 435 menyebut kredensial Wi-Fi padahal view ini sama sekali tidak menampilkannya.

**Catatan Baris Kritis**
- Baris 107: `$activeTagihan->tanggal_jatuh_tempo->format('d/m')` tidak memakai pengecekan null, berbeda dengan baris 144; berisiko fatal error bila `tanggal_jatuh_tempo` kosong.
- Baris 134: Accessor `banner_status` di `Tagihan.php` memasukkan `bulan_keterlambatan` bernilai `0` ke cabang `default` (`Bulan 3+`) saat `computed_status === 'terlambat'`, sehingga tagihan yang baru telat 1 hari bisa menampilkan peringatan denda 5% sebelum cron menaikkan hitungan bulan.
- Baris 242-243: Ketidaksinkronan antara `status_badge_class` (`computed_status`) dan teks `strtoupper($t->status)` (nilai mentah DB) bisa menghasilkan badge merah bertuliskan `PENDING`.
- Baris 251-252: Pemanggilan `$t->pembayaran_terkonfirmasi` memicu N+1 query untuk tiap baris lunas karena controller belum melakukan eager loading `pembayaran`; tautan `target="_blank"` juga belum menambahkan `rel="noopener noreferrer"`.
- Baris 279: CDN Chart.js tidak mengunci versi dan tidak punya atribut `integrity`.
- Baris 378-427: Jalur pembayaran Midtrans Snap belum mengecek ketersediaan `window.snap` sebelum memanggil `pay()`, dan `onError` langsung memanggil `reload()` setelah `showToast()` sehingga pesan gagal nyaris tidak terbaca.

---
## `resources/views/penyewa/dashboard-pending.blade.php` (189 baris)

**Konteks File**
Halaman ini menjadi beranda alternatif bagi akun `role:penyewa` yang belum berstatus penghuni aktif, baik yang baru mendaftar tanpa reservasi maupun yang sedang menunggu pembayaran atau verifikasi admin. `DashboardController::dashboardPending()` merendernya di rute `GET /penyewa/reservasi-dashboard` (`penyewa.reservasi.dashboard`) di bawah middleware `auth`, `role:penyewa`, `ensure.profile.complete`, dan `ensure.password.changed` (tanpa `ensure.tenant.active`). Controller mengirim `$user` dan `$latestReservasi` (status `pending`, `dp`, atau `lunas`), sedangkan kontak WhatsApp CS diambil langsung lewat model `App\Models\Setting`.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Header halaman dengan tombol balik ke beranda publik
```blade
<x-app-layout>
    <x-slot name="header">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
            <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
                {{ __('Dashboard Reservasi') }}
            </h2>
            <a href="{{ route('landing.index') }}" class="inline-flex items-center gap-1.5 px-3 py-1.5 border-2 border-black bg-white dark:bg-slate-800 text-black dark:text-white text-xs font-bold uppercase tracking-wider shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-1px] hover:shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[3px_3px_0px_0px_rgba(255,255,255,1)] transition-all shrink-0">
                &larr; Kembali ke Beranda
            </a>
        </div>
    </x-slot>

    <div class="py-12 bg-slate-50 dark:bg-slate-900 min-h-screen text-black dark:text-white">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
```
- Arti: Membungkus halaman dalam `<x-app-layout>`, menaruh judul `Dashboard Reservasi` di kiri header dan tombol kembali ke beranda di kanan, lalu membuka area konten utama.
- Fungsi: `route('landing.index')` mengarah ke halaman depan publik `/`. Entitas HTML `&larr;` menggambar panah ke kiri tanpa ketergantungan SVG.
- Kegunaan: Memberi jalan keluar cepat bagi calon penyewa yang masih ingin melihat katalog kamar atau info fasilitas di situs publik.
- Manfaat & Dampak: Kelas `shrink-0` menahan tombol agar teksnya tidak terlipat ke dua baris di layar desktop, sementara `flex-col sm:flex-row` menumpuknya rapi di layar ponsel.

#### Baris 16-34: Banner sambutan dinamis sesuai status reservasi
```blade
            <!-- Welcome Banner Card -->
            <div class="bg-cyan-300 dark:bg-cyan-800 border-4 border-black dark:border-white p-6 md:p-8 text-black dark:text-white shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] dark:shadow-[6px_6px_0px_0px_rgba(255,255,255,1)]">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
                    <div class="flex items-center gap-4">
                        <span class="text-4xl bg-white dark:bg-slate-900 border-2 border-black dark:border-white p-2 shrink-0">👋</span>
                        <div>
                            <h3 class="text-xl md:text-2xl font-black uppercase tracking-tight">Selamat Datang, {{ $user->nama }}!</h3>
                            @if($latestReservasi)
                                <p class="text-xs md:text-sm font-bold mt-1 text-slate-800 dark:text-slate-200">Terima kasih telah memilih Asri Boarding House. Silakan selesaikan pembayaran reservasi Anda untuk dapat menempati kamar.</p>
                            @else
                                <p class="text-xs md:text-sm font-bold mt-1 text-slate-800 dark:text-slate-200">Terima kasih telah bergabung dengan Asri Boarding House. Cari kamar impian Anda untuk mulai menyewa.</p>
                            @endif
                        </div>
                    </div>
                    <a href="{{ route('landing.index') }}" class="inline-flex items-center justify-center gap-1.5 px-4 py-2.5 border-4 border-black dark:border-white bg-white dark:bg-slate-900 text-black dark:text-white text-xs font-black uppercase tracking-wider shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[6px_6px_0px_0px_rgba(255,255,255,1)] transition-all shrink-0 text-center font-bold">
                        &larr; Kembali ke Beranda
                    </a>
                </div>
            </div>
```
- Arti: Kartu sambutan berwarna cyan yang menyapa nama pengguna (`$user->nama`) dengan teks ajakan berbeda tergantung apakah sudah ada reservasi aktif atau belum.
- Fungsi: `@if($latestReservasi)` bercabang ke pesan pengingat pembayaran jika ada pemesanan terbaru; jika `null`, tampil pesan ajakan mencari kamar. Tombol kedua ke `landing.index` diulang di sisi kanan banner.
- Kegunaan: Mencegah calon penyewa bingung saat diarahkan ke sini karena belum bisa mengakses dashboard penyewa aktif.
- Manfaat & Dampak: Teks di dalam `@if($latestReservasi)` tetap menyuruh "selesaikan pembayaran" meskipun status reservasi sudah `dp` atau `lunas` (yang sebenarnya tinggal menunggu aktivasi pengelola). Ada juga duplikasi kelas `font-black` dan `font-bold` pada baris 30, serta tombol `Kembali ke Beranda` yang muncul dua kali berdekatan dengan header.

#### Baris 36-97: Kartu detail reservasi kamar saat `$latestReservasi` tersedia
```blade
            <!-- Main Content Grid -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                
                <!-- Left: Reservation Detail Card (Col-span 2) -->
                <div class="lg:col-span-2 space-y-6">
                    @if($latestReservasi)
                    <div class="admin-card bg-white dark:bg-slate-800">
                        <div class="mb-6 border-b-4 border-black dark:border-white pb-3 flex items-center justify-between">
                            <div>
                                <h3 class="text-base font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">Detail Reservasi Kamar</h3>
                                <p class="admin-subtitle">Informasi kamar dan rincian pemesanan Anda.</p>
                            </div>
                            <span class="px-3 py-1 border-2 border-black dark:border-white bg-yellow-400 text-black text-xs font-black uppercase tracking-widest leading-none shadow-[2px_2px_0px_0px_#000000]">
                                {{ strtoupper($latestReservasi->status) }}
                            </span>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <!-- Room info -->
                            <div class="space-y-4">
                                <div>
                                    <span class="text-[10px] uppercase font-bold text-slate-400 block">Kamar Pilihan</span>
                                    <span class="text-lg font-black text-slate-900 dark:text-white">Kamar {{ $latestReservasi->kamar->nomor_kamar }} (Lantai {{ $latestReservasi->kamar->lantai }})</span>
                                </div>
                                <div>
                                    <span class="text-[10px] uppercase font-bold text-slate-400 block">Tipe Kamar</span>
                                    <span class="text-sm font-bold text-slate-700 dark:text-slate-200 capitalize">{{ $latestReservasi->kamar->tipe }}</span>
                                </div>
                                <div>
                                    <span class="text-[10px] uppercase font-bold text-slate-400 block">Harga Sewa Kamar</span>
                                    <span class="text-sm font-extrabold text-slate-800 dark:text-slate-200">Rp {{ number_format($latestReservasi->kamar->harga_bulan, 0, ',', '.') }}/bulan</span>
                                </div>
                            </div>

                            <!-- Rent Details -->
                            <div class="space-y-4">
                                <div>
                                    <span class="text-[10px] uppercase font-bold text-slate-400 block">Tanggal Masuk (Check-In)</span>
                                    <span class="text-sm font-bold text-slate-700 dark:text-slate-200">{{ \Carbon\Carbon::parse($latestReservasi->tanggal_mulai)->format('d F Y') }}</span>
                                </div>
                                <div>
                                    <span class="text-[10px] uppercase font-bold text-slate-400 block">Durasi Sewa</span>
                                    <span class="text-sm font-bold text-slate-700 dark:text-slate-200">{{ $latestReservasi->durasi }} Bulan</span>
                                </div>
                                <div>
                                    <span class="text-[10px] uppercase font-bold text-slate-400 block">Total Pembayaran Jaminan & Sewa</span>
                                    <span class="text-base font-black text-indigo-600 dark:text-indigo-400">Rp {{ number_format($latestReservasi->total_harga, 0, ',', '.') }}</span>
                                </div>
                            </div>
                        </div>

                        <!-- Proceed Button (CTA) -->
                        <div class="mt-8">
                            <a href="{{ route('penyewa.reservasi.pembayaran', $latestReservasi->id) }}" class="admin-btn-primary w-full text-center text-sm font-black uppercase tracking-wider block py-4 bg-yellow-400 text-black border-4 border-black shadow-[4px_4px_0px_0px_#000000] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000000] transition-all">
                                @if($latestReservasi->status === 'pending')
                                    Lanjutkan ke Pembayaran Reservasi &rarr;
                                @else
                                    Lihat Detail & Tunggu Konfirmasi Admin &rarr;
                                @endif
                            </a>
                        </div>
                    </div>
```
- Arti: Kolom kiri (2 dari 3 bagian grid) menampilkan ringkasan kamar yang dipesan, tanggal check-in, durasi, total harga, badge status kuning, serta tombol utama menuju halaman pembayaran reservasi.
- Fungsi: Membaca properti relasi `$latestReservasi->kamar` (`nomor_kamar`, `lantai`, `tipe`, `harga_bulan`), mem-parsing `tanggal_mulai` lewat `\Carbon\Carbon::parse(...)->format('d F Y')`, dan menukar label tombol berdasarkan `$latestReservasi->status === 'pending'`. Kedua cabang tombol tetap menuju route `penyewa.reservasi.pembayaran`.
- Kegunaan: Memberi satu titik rujukan untuk mengecek ulang rincian booking terakhir dan melanjutkan proses transaksi atau memantau konfirmasi admin.
- Manfaat & Dampak: Baris 58, 62, dan 66 mengakses `$latestReservasi->kamar->...` tanpa operator null-safe `?->`. Jika data kamar terhapus (termasuk soft delete) sehingga relasi mengembalikan `null`, halaman langsung error. Di sisi lain, baris 78 menambahkan kata `Bulan` secara statis, sehingga jika reservasi bertipe harian atau mingguan, label durasi ikut tercetak `Bulan`.

#### Baris 98-117: Keadaan kosong ketika belum ada reservasi
```blade
                    @else
                    <div class="admin-card bg-white dark:bg-slate-800 flex flex-col items-center justify-center text-center p-8 border-4 border-black dark:border-white shadow-[6px_6px_0px_0px_#000000] dark:shadow-[6px_6px_0px_0px_#ffffff]">
                        <div class="w-20 h-20 bg-yellow-300 dark:bg-yellow-400 border-4 border-black rounded-full flex items-center justify-center text-4xl mb-6 shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]">
                            🛏️
                        </div>
                        <h3 class="text-2xl font-black uppercase tracking-tight text-slate-900 dark:text-slate-100">Pemesanan Kamar Belum Ditemukan</h3>
                        <p class="text-sm font-bold text-slate-600 dark:text-slate-300 mt-2 max-w-md">
                            Anda belum memiliki reservasi kamar kost saat ini. Silakan cari dan pilih kamar kost putri terbaik kami untuk memulai proses penyewaan.
                        </p>
                        <div class="mt-8 flex flex-col sm:flex-row gap-4 w-full justify-center">
                            <a href="{{ route('landing.kamar') }}" class="admin-btn-primary px-6 text-center text-sm font-black uppercase tracking-wider block py-4 bg-yellow-400 text-black border-4 border-black shadow-[4px_4px_0px_0px_#000000] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000000] transition-all">
                                Cari & Booking Kamar &rarr;
                            </a>
                            <a href="{{ route('landing.index') }}" class="admin-btn-primary px-6 text-center text-sm font-black uppercase tracking-wider block py-4 bg-white dark:bg-slate-900 text-black dark:text-white border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000000] dark:hover:shadow-[6px_6px_0px_0px_#ffffff] transition-all">
                                Kembali ke Beranda
                            </a>
                        </div>
                    </div>
                    @endif
                </div>
```
- Arti: Cabang `@else` yang muncul bila calon penyewa belum punya reservasi berstatus `pending`, `dp`, atau `lunas`.
- Fungsi: Menampilkan kartu empty state dengan dua tautan: tombol kuning `Cari & Booking Kamar` ke `route('landing.kamar')` dan tombol putih `Kembali ke Beranda` ke `route('landing.index')`.
- Kegunaan: Mengarahkan pengguna baru yang baru selesai mendaftar akun atau yang reservasi sebelumnya sudah dibatalkan/kedaluwarsa agar langsung memilih kamar.
- Manfaat & Dampak: Tanpa cabang ini, mengakses `$latestReservasi->status` di baris 49 akan memicu error PHP `Attempt to read property on null`.

#### Baris 119-170: Checklist tahapan reservasi di kolom kanan
```blade
                <!-- Right: Step Progress Checklist -->
                <div>
                    <div class="admin-card bg-white dark:bg-slate-800">
                        <div class="mb-6 border-b-4 border-black dark:border-white pb-3">
                            <h3 class="text-base font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">Tahapan Reservasi</h3>
                            <p class="admin-subtitle">Langkah untuk mengaktifkan hunian.</p>
                        </div>

                        @php
                            if ($latestReservasi) {
                                $isPaid = in_array($latestReservasi->status, ['dp', 'lunas']);
                                $steps = [
                                    ['title' => '1. Registrasi Akun', 'desc' => 'Akun Anda telah berhasil dibuat dan terdaftar.', 'status' => 'done'],
                                    ['title' => '2. Selesaikan Pembayaran', 'desc' => 'Lakukan transfer deposit/sewa melalui gerbang Midtrans.', 'status' => $isPaid ? 'done' : 'active'],
                                    ['title' => '3. Aktivasi Pengelola', 'desc' => 'Pengelola akan melakukan pengecekan administrasi.', 'status' => $isPaid ? 'active' : 'pending'],
                                    ['title' => '4. Siap Ditempati', 'desc' => 'Serah terima kunci kamar dan Anda siap menghuni kamar.', 'status' => 'pending'],
                                ];
                            } else {
                                $steps = [
                                    ['title' => '1. Registrasi Akun', 'desc' => 'Akun Anda telah berhasil dibuat dan terdaftar.', 'status' => 'done'],
                                    ['title' => '2. Pilih & Booking Kamar', 'desc' => 'Silakan telusuri kamar yang tersedia dan lakukan pemesanan online.', 'status' => 'active'],
                                    ['title' => '3. Selesaikan Pembayaran', 'desc' => 'Lakukan transfer deposit/sewa melalui gerbang Midtrans.', 'status' => 'pending'],
                                    ['title' => '4. Aktivasi Pengelola', 'desc' => 'Pengelola akan melakukan pengecekan administrasi.', 'status' => 'pending'],
                                    ['title' => '5. Siap Ditempati', 'desc' => 'Serah terima kunci kamar dan Anda siap menghuni kamar.', 'status' => 'pending'],
                                ];
                            }
                        @endphp

                        <div class="space-y-6">
                            @foreach($steps as $idx => $step)
                                <div class="flex items-start gap-3 {{ $step['status'] === 'pending' ? 'opacity-60' : '' }}">
                                    @if($step['status'] === 'done')
                                        <div class="w-8 h-8 rounded-full border-2 border-black bg-emerald-300 flex items-center justify-center font-bold text-black shrink-0">
                                            ✓
                                        </div>
                                    @elseif($step['status'] === 'active')
                                        <div class="w-8 h-8 rounded-full border-2 border-black bg-yellow-300 flex items-center justify-center font-black text-black shrink-0">
                                            {{ $idx + 1 }}
                                        </div>
                                    @else
                                        <div class="w-8 h-8 rounded-full border-2 border-black bg-slate-200 dark:bg-slate-700 text-slate-500 flex items-center justify-center font-bold shrink-0">
                                            {{ $idx + 1 }}
                                        </div>
                                    @endif
                                    <div>
                                        <span class="text-xs font-black uppercase tracking-wide text-slate-900 dark:text-white">{{ $step['title'] }}</span>
                                        <p class="text-[10px] text-slate-500 font-semibold mt-0.5">{{ $step['desc'] }}</p>
                                    </div>
                                </div>
                            @endforeach
                        </div>
                    </div>
```
- Arti: Daftar langkah vertikal yang menandai progres penyewa menuju aktivasi kamar, memakai lingkaran hijau centang (`done`), kuning bernomor (`active`), dan abu-abu agak transparan (`pending`).
- Fungsi: Blok `@php` menyusun array `$steps` sebanyak 4 langkah jika sudah ada reservasi (menentukan `$isPaid` dari `in_array($latestReservasi->status, ['dp', 'lunas'])`) atau 5 langkah jika belum memilih kamar. `@foreach` merender tiap langkah sambil memakai indeks `$idx + 1` sebagai nomor lingkaran.
- Kegunaan: Memberi ekspektasi alur yang jelas sehingga calon penyewa tahu tahap mana yang sedang berjalan dan kenapa kamar belum langsung aktif setelah bayar.
- Manfaat & Dampak: Tahap terakhir (`Siap Ditempati`) sengaja dikunci pada status `'pending'` karena begitu pengelola mengaktifkan akun, pengguna tidak lagi mendarat di view ini melainkan di `penyewa.dashboard`.

#### Baris 172-189: Kartu bantuan WhatsApp CS dan penutup layout
```blade
                    <!-- Customer Support Info -->
                    <div class="mt-6 bg-yellow-100 dark:bg-yellow-950/20 border-4 border-black dark:border-white p-5 text-black dark:text-yellow-200 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
                        <h4 class="text-xs font-black uppercase tracking-wider text-slate-900 dark:text-slate-100">Butuh Bantuan?</h4>
                        @php
                            $waCs = \App\Models\Setting::get('contact_whatsapp', config('services.wa_owner', '6282219575575'));
                            $cleanWaCs = \App\Models\Setting::formatWhatsapp($waCs);
                        @endphp
                        <a href="https://wa.me/{{ $cleanWaCs }}" target="_blank" rel="noopener noreferrer" class="mt-3 inline-flex items-center gap-1.5 px-3 py-1.5 border-2 border-black bg-green-500 text-white text-[10px] font-black uppercase tracking-widest shadow-[1px_1px_0px_0px_#000000] hover:translate-y-[-1px] hover:shadow-[2px_2px_0px_0px_#000000] transition-all">
                            💬 Chat WhatsApp
                        </a>
                    </div>
                </div>

            </div>

        </div>
    </div>
</x-app-layout>
```
- Arti: Kotak bantuan kuning di bawah checklist yang berisi tombol `Chat WhatsApp` menuju nomor pengelola.
- Fungsi: `Setting::get('contact_whatsapp', ...)` mengambil nomor dari cache 24 jam (atau tabel `settings`), jatuh ke `config('services.wa_owner')`, lalu ke nomor literal `'6282219575575'`. `Setting::formatWhatsapp()` membuang karakter non-angka dan mengubah awalan `0` menjadi `62`.
- Kegunaan: Memberi jalur cepat ke customer service apabila calon penyewa mengalami kendala pembayaran atau ingin menanyakan kamar.
- Manfaat & Dampak: Tautan sudah menambahkan `rel="noopener noreferrer"` bersama `target="_blank"`. Namun menanam nomor telepon pribadi `'6282219575575'` langsung di template Blade menyulitkan rotasi nomor dan bisa membuka nomor lama jika pengaturan dan env sama-sama kosong.

**Catatan Baris Kritis**
- Baris 58, 62, 66: Akses `$latestReservasi->kamar->...` tanpa `?->` rawan memicu fatal error jika data kamar dihapus atau null; `DashboardController::dashboardPending()` juga tidak memanggil `->with('kamar')`.
- Baris 176: Nomor WhatsApp fallback `'6282219575575'` ditulis hardcode di dalam view, sebaiknya cukup diserahkan ke konfigurasi `.env` / tabel `settings`.

---

## `resources/views/penyewa/chat.blade.php` (36 baris)

**Konteks File**
File tipis ini menjadi halaman khusus ruang obrolan antara penyewa dan admin untuk satu reservasi tertentu di rute `GET /penyewa/reservasi/{reservasi}/chat` (`penyewa.reservasi.chat`). `App\Http\Controllers\Penyewa\ReservasiController::chat()` merendernya setelah memanggil `$this->authorize('chat', $reservasi)` untuk mencegah akses ke obrolan milik pengguna lain. Seluruh antarmuka pesan dan polling realtime didelegasikan ke partial `resources/views/reservasi/chat-box.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-11: Header obrolan dan tombol kembali ke detail reservasi
```blade
<x-app-layout>
    <x-slot name="header">
        <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 w-full">
            <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
                {{ __('Obrolan Reservasi') }}
            </h2>
            <a href="{{ route('penyewa.reservasi.pembayaran', $reservasi->id) }}" class="inline-block px-4 py-2 bg-white dark:bg-slate-800 hover:bg-yellow-400 dark:hover:bg-yellow-500 text-black dark:text-white dark:hover:text-black border-4 border-black dark:border-white font-black text-xs uppercase tracking-wider shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[2px_2px_0px_0px_#000000] dark:hover:shadow-[2px_2px_0px_0px_#ffffff] active:translate-x-[3px] active:translate-y-[3px] active:shadow-[0px_0px_0px_0px_#000000] transition duration-150 cursor-pointer text-center">
                ← Kembali ke Detail Reservasi
            </a>
        </div>
    </x-slot>
```
- Arti: Membuka layout aplikasi dengan judul `Obrolan Reservasi` dan tombol navigasi balik menuju halaman rincian/pembayaran reservasi yang bersangkutan.
- Fungsi: `route('penyewa.reservasi.pembayaran', $reservasi->id)` membentuk URL `/penyewa/reservasi/{id}/pembayaran`. Efek hover dan active menggeser tombol ke kanan-bawah sambil mengecilkan bayangan sehingga terasa seperti tombol ditekan.
- Kegunaan: Memudahkan penyewa kembali ke rincian tagihan booking setelah selesai bertanya ke admin.
- Manfaat & Dampak: Pemisahan halaman chat penuh ini membuat percakapan lebih lega di layar ponsel dibanding jendela chat kecil yang ditempel di samping form pembayaran.

#### Baris 13-36: Ringkasan reservasi dan penyisipan partial `reservasi.chat-box`
```blade
    <div class="py-12 bg-white dark:bg-slate-900 min-h-screen text-black dark:text-white">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            
            <div class="bg-white dark:bg-slate-800 border-4 border-black dark:border-white p-6 shadow-[6px_6px_0px_0px_#000000] dark:shadow-[6px_6px_0px_0px_#ffffff] space-y-6">
                <!-- Rincian Ringkas Reservasi -->
                <div class="bg-yellow-50 dark:bg-yellow-950/30 p-4 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] flex justify-between items-center flex-wrap gap-4 text-xs font-black uppercase tracking-wider text-black dark:text-white">
                    <div>
                        <span class="opacity-70">Kamar:</span> Kamar {{ $reservasi->kamar?->nomor_kamar ?? '-' }}
                    </div>
                    <div>
                        <span class="opacity-70">Order ID:</span> {{ $reservasi->order_id }}
                    </div>
                    <div>
                        <span class="opacity-70">Status:</span> {{ $reservasi->status }}
                    </div>
                </div>

                <!-- Obrolan Chat Box -->
                @include('reservasi.chat-box')
            </div>

        </div>
    </div>
</x-app-layout>
```
- Arti: Memasang kartu selebar `max-w-4xl` berisi pita kuning tipis yang meringkas nomor kamar, Order ID, dan status reservasi, lalu menempelkan komponen obrolan `reservasi.chat-box` tepat di bawahnya.
- Fungsi: Baris 20 memakai operator null-safe `$reservasi->kamar?->nomor_kamar ?? '-'` sehingga aman jika relasi kamar kosong. Direktif `@include('reservasi.chat-box')` mewarisi seluruh variabel di scope halaman ini (termasuk `$reservasi`), yang dipakai partial untuk menghubungi endpoint `api.chat.fetch` dan `api.chat.send`.
- Kegunaan: Memberi konteks cepat agar penyewa tidak salah ruang chat saat memiliki lebih dari satu riwayat reservasi.
- Manfaat & Dampak: Menggunakan ulang `@include('reservasi.chat-box')` menghindari duplikasi kode UI chat dan JavaScript polling. Jika variabel `$reservasi` diganti namanya di controller, partial ini akan ikut rusak karena bergantung secara implisit pada nama variabel tersebut.

**Catatan Baris Kritis**
- Baris 31: Partial `reservasi.chat-box` menerima `$reservasi` secara implisit dari scope induk; keamanan aksesnya sepenuhnya bergantung pada panggilan `$this->authorize('chat', $reservasi)` di `ReservasiController::chat()` agar penyewa tidak bisa mengintip chat reservasi orang lain lewat tebak ID URL.

---

## `resources/views/penyewa/kelola-akun.blade.php` (95 baris)

**Konteks File**
View ini menyediakan halaman pengaturan profil, hapus akun, dan ubah kata sandi khusus pengguna ber-role penyewa di rute `GET /penyewa/profile` (`penyewa.profile.edit`) maupun `GET /profile` (`profile.edit`). `App\Http\Controllers\ProfileController::edit()` memilih `penyewa.kelola-akun` ketika `$user->role === User::ROLE_PENYEWA`, sambil mengirim `$user`, `$isDeletable`, `$updateRoute`, dan `$deleteRoute`. Form di dalamnya memakai ulang tiga partial dari `resources/views/profile/partials/` dengan perpindahan tab berbasis Alpine.js.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Header dan inisialisasi state tab Alpine.js dengan query string URL
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Kelola Akun Saya') }}
        </h2>
    </x-slot>

    <div class="py-12 bg-slate-50 dark:bg-slate-900 min-h-screen" x-data="{ 
        activeTab: new URLSearchParams(window.location.search).get('tab') || 'profile',
        setTab(tab) {
            this.activeTab = tab;
            const url = new URL(window.location);
            url.searchParams.set('tab', tab);
            window.history.pushState({}, '', url);
        }
    }">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
```
- Arti: Membuka layout dengan judul `Kelola Akun Saya`, lalu memasang state Alpine.js untuk mengingat tab mana yang aktif (`profile` atau `password`) dan menyinkronkannya ke parameter `?tab=` pada address bar.
- Fungsi: Saat halaman dimuat, `URLSearchParams` membaca `?tab=` dan jatuh ke `'profile'` bila kosong. Method `setTab(tab)` memperbarui `activeTab`, mengubah objek `URL`, lalu memanggil `window.history.pushState({}, '', url)` agar URL ikut berganti tanpa reload halaman.
- Kegunaan: Memungkinkan tautan langsung (deep link) seperti `/penyewa/profile?tab=password` langsung membuka form ubah sandi.
- Manfaat & Dampak: Ada dua kekurangan kecil di sini. Pertama, nilai `tab` dari URL tidak divalidasi terhadap daftar `['profile', 'password']`; jika ada orang membuka `?tab=asal`, kedua panel konten menjadi tersembunyi semua. Kedua, karena tidak ada listener `@popstate.window`, menekan tombol Back/Forward browser mengubah URL di address bar tanpa memindahkan tab yang tampil.

#### Baris 19-44: Alert flash session untuk status sukses dan error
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

            @if(session('error'))
                <div 
                    role="alert"
                    aria-live="polite"
                    class="p-4 bg-red-300 dark:bg-red-950 text-black dark:text-white border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] font-extrabold flex items-center gap-2"
                >
                    <span class="text-lg" aria-hidden="true">❌</span>
                    <span class="text-sm">{{ session('error') }}</span>
                </div>
            @endif
```
- Arti: Menampilkan kotak notifikasi hijau ketika profil atau kata sandi baru saja diperbarui, serta kotak merah bila controller mengembalikan flash `error`.
- Fungsi: Mengecek key session standar Laravel Breeze (`profile-updated` dan `password-updated`) dan key `error` (misalnya ketika penghapusan akun ditolak karena penyewa masih aktif atau punya tunggakan). Atribut `role="alert"` dan `aria-live="polite"` membantu screen reader membacakan pesan otomatis, sedangkan emoji ikon diberi `aria-hidden="true"`.
- Kegunaan: Memberi umpan balik visual yang jelas setelah redirect dari aksi `PATCH` profil, `PUT` password, atau `DELETE` akun.
- Manfaat & Dampak: Berbeda dari `<x-toast />` yang otomatis hilang setelah 4,5 detik, banner inline ini tetap terlihat sampai halaman dimuat ulang sehingga penyewa sempat membaca pesan error yang agak panjang.

#### Baris 46-58: Tombol navigasi tab Profil Saya dan Ubah Password
```blade
            <!-- Brutalist Tabs Navigation -->
            <div class="flex flex-wrap gap-3 border-b-4 border-black dark:border-white pb-4">
                <button @click="setTab('profile')" 
                        :class="activeTab === 'profile' ? 'bg-yellow-400 text-black border-4 border-black shadow-[4px_4px_0px_0px_#000000] font-black' : 'bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-300 border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_rgba(0,0,0,0.1)] hover:translate-y-[-1px] font-bold'" 
                        class="px-5 py-3 text-sm uppercase tracking-wider transition-all duration-150 flex items-center gap-2 rounded-none cursor-pointer">
                    👤 {{ __('Profil Saya') }}
                </button>
                <button @click="setTab('password')" 
                        :class="activeTab === 'password' ? 'bg-yellow-400 text-black border-4 border-black shadow-[4px_4px_0px_0px_#000000] font-black' : 'bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-300 border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_rgba(0,0,0,0.1)] hover:translate-y-[-1px] font-bold'" 
                        class="px-5 py-3 text-sm uppercase tracking-wider transition-all duration-150 flex items-center gap-2 rounded-none cursor-pointer">
                    🔑 {{ __('Ubah Password') }}
                </button>
            </div>
```
- Arti: Dua tombol tab untuk beralih antara panel informasi profil dan panel ubah kata sandi.
- Fungsi: Alpine mengikat `@click="setTab(...)"` dan mengganti kelas Tailwind lewat `:class`; tab aktif mendapat latar kuning, border 4px, dan bayangan tegas, sedangkan tab non-aktif berwarna putih/gelap dengan border 2px.
- Kegunaan: Memecah form pengelolaan akun menjadi dua area terpisah agar halaman tidak terlalu panjang ke bawah.
- Manfaat & Dampak: Di cabang aktif, kelas `dark:border-white` tidak ditulis langsung karena sudah ditimpa aturan global `.dark .border-black { border-color: #ffffff !important; }` di `layouts/app.blade.php` baris 68.

#### Baris 60-95: Panel konten tab dan penyisipan tiga partial profil
```blade
            <!-- Tab Content 1: Profil Saya -->
            <div x-show="activeTab === 'profile'" x-cloak class="space-y-6">
                <!-- Card 1: Informasi Profil -->
                <div class="admin-card">
                    <div class="max-w-xl">
                        @include('profile.partials.update-profile-information-form', [
                            'user'        => $user ?? auth()->user(),
                            'updateRoute' => $updateRoute ?? null
                        ])
                    </div>
                </div>

                <!-- Card 2: Hapus Akun -->
                <div class="admin-card border-red-500 dark:border-red-600 shadow-[6px_6px_0px_0px_#ef4444] bg-red-50/10 dark:bg-red-950/5">
                    <div class="max-w-xl">
                        @include('profile.partials.delete-user-form', [
                            'isDeletable' => $isDeletable ?? true,
                            'deleteRoute' => $deleteRoute ?? null
                        ])
                    </div>
                </div>
            </div>

            <!-- Tab Content 3: Ubah Password -->
            <div x-show="activeTab === 'password'" x-cloak class="space-y-6">
                <!-- Card 1: Perbarui Password -->
                <div class="admin-card">
                    <div class="max-w-xl">
                        @include('profile.partials.update-password-form')
                    </div>
                </div>
            </div>

        </div>
    </div>
</x-app-layout>
```
- Arti: Menampilkan dua kartu di tab `profile` (ubah data profil dan zona bahaya hapus akun) serta satu kartu di tab `password` (ubah kata sandi).
- Fungsi: `x-show` mengatur tampilan (`display: none`) sementara `x-cloak` mencegah kedua panel berkedip sebelum Alpine selesai berjalan. Ketiga `@include` meneruskan data yang relevan; fallback `$isDeletable ?? true` dan `$user ?? auth()->user()` mencegah error undefined variable jika view dipanggil tanpa array lengkap.
- Kegunaan: Menggunakan kembali form Breeze yang sama dengan halaman `profile.edit`, tetapi mengarahkan submit ke route khusus penyewa (`penyewa.profile.update` dan `penyewa.profile.destroy`) lewat parameter `$updateRoute` dan `$deleteRoute`.
- Manfaat & Dampak: Komentar baris 83 bertuliskan `Tab Content 3` (sisa penomoran lama saat masih ada tab kedua). Selain itu, jika validasi di tab `password` gagal dan controller meredirect balik ke URL tanpa `?tab=password`, tampilan otomatis kembali ke tab `profile` sehingga penyewa harus mengklik tab `Ubah Password` lagi untuk melihat pesan `@error`. Perhatikan juga fallback `$isDeletable ?? true` di baris 76: jika suatu saat controller lupa mengirim `$isDeletable`, tombol hapus akun akan ikut muncul (meski proteksi sesungguhnya tetap harus dijaga di sisi server).

**Catatan Baris Kritis**
- Baris 9 & 14: Parameter `?tab=` tidak disaring terhadap whitelist dan tidak ada listener `popstate`, sehingga nilai acak menyembunyikan seluruh panel dan tombol Back browser tidak mengganti tab.
- Baris 76: Default `'isDeletable' => $isDeletable ?? true` bersifat permissive jika lupa dipasok controller; selalu pastikan `ProfileController::edit()` mengirim hasil `$user->isDeletable()` dan validasi ulang tetap berjalan di method `destroy()`.

---

## `resources/views/penyewa/peraturan.blade.php` (56 baris)

**Konteks File**
Halaman baca-saja ini menampilkan seluruh peraturan dan tata tertib kost kepada penyewa di rute `GET /penyewa/peraturan` (`penyewa.peraturan`). `DashboardController::peraturan()` mengambil data `Peraturan::orderBy('urutan', 'asc')->get()` dan dapat diakses baik oleh calon penyewa maupun penyewa aktif. Setiap kartu memanfaatkan accessor `badge_color_class` pada `App\Models\Peraturan` serta komponen ikon `<x-icon>`.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Header halaman dan banner panduan penghuni
```blade
<x-app-layout>
    <x-slot name="header">
        <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 w-full">
            <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
                {{ __('Peraturan & Tata Tertib') }}
            </h2>
        </div>
    </x-slot>

    <div class="py-12 bg-slate-50 dark:bg-slate-900 min-h-screen">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-8">
            
            <!-- Banner / Header Card -->
            <div class="bg-blue-300 dark:bg-blue-800 border-4 border-black dark:border-white p-8 md:p-10 text-black dark:text-white shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] dark:shadow-[6px_6px_0px_0px_rgba(255,255,255,1)] relative overflow-hidden">
                <div class="relative z-10 max-w-3xl">
                    <span class="px-3 py-1 bg-yellow-300 border-2 border-black dark:border-white text-xs font-black uppercase tracking-widest text-black">Panduan Penghuni</span>
                    <h1 class="text-2xl md:text-3xl font-black uppercase tracking-tight mt-4 mb-2">
                        Peraturan & Tata Tertib Kost Putri Asri Boarding House
                    </h1>
                    <p class="text-xs md:text-sm text-slate-800 dark:text-slate-200 leading-relaxed font-bold">
                        Demi kenyamanan, keamanan, dan keharmonisan bersama seluruh penghuni, mohon untuk memahami dan mematuhi tata tertib kost di bawah ini secara disiplin.
                    </p>
                </div>
            </div>
```
- Arti: Menampilkan judul halaman dan kartu pengantar biru dengan lencana kuning `Panduan Penghuni` serta pengantar singkat mengenai tata tertib kost putri.
- Fungsi: Seluruh blok ini berupa HTML statis dan utilitas Tailwind tanpa query atau logika PHP selain `__()`.
- Kegunaan: Memberi konteks dan nada resmi sebelum penyewa membaca daftar poin peraturan di bawahnya.
- Manfaat & Dampak: Pembungkus `max-w-3xl` pada teks pengantar menjaga panjang baris tetap enak dibaca di monitor lebar.

#### Baris 26-56: Grid kartu peraturan dari database dan catatan penutup
```blade
            <!-- Rules Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                @forelse($peraturan as $p)
                    <div class="bg-white dark:bg-slate-800 border-4 border-black dark:border-white p-6 shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)] hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[6px_6px_0px_0px_rgba(255,255,255,1)] transition-all duration-200 flex flex-col justify-between">
                        <div>
                            <div class="w-12 h-12 flex items-center justify-center mb-4 {{ $p->badge_color_class }}">
                                <x-icon :name="$p->ikon" class="w-6 h-6" />
                            </div>
                            <h3 class="text-base font-black text-slate-900 dark:text-slate-100 mb-2 uppercase tracking-wide">{{ $p->urutan }}. {{ $p->judul }}</h3>
                            <p class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed font-semibold">
                                {{ $p->deskripsi }}
                            </p>
                        </div>
                    </div>
                @empty
                    <div class="col-span-1 md:col-span-2 lg:col-span-3 text-center py-12 text-slate-400 dark:text-slate-500 italic font-bold">
                        Belum ada peraturan kost yang ditambahkan oleh pengelola.
                    </div>
                @endforelse
            </div>

            <!-- Footer Note -->
            <div class="text-center pt-8 border-t-4 border-black dark:border-white">
                <p class="text-sm italic text-slate-700 dark:text-slate-300 font-extrabold">
                    Salam hangat, Manajemen Asri Boarding House.
                </p>
            </div>

        </div>
    </div>
</x-app-layout>
```
- Arti: Merender setiap item `$peraturan` sebagai kartu dalam grid 1 sampai 3 kolom berisi kotak ikon berwarna, nomor urutan, judul, dan deskripsi; jika kosong, tampil satu baris pesan pengganti selebar grid.
- Fungsi: `$p->badge_color_class` memetakan nama ikon (misal `sparkles`, `bolt`, `moon`, `shield-alert`) ke kelas warna Tailwind lewat `match` di `Peraturan.php`. `<x-icon :name="$p->ikon" class="w-6 h-6" />` me-render SVG ikon terkait secara dinamis. Semua output teks melewati escaping `{{ }}`.
- Kegunaan: Memungkinkan pengelola menambah, mengedit, atau mengurutkan ulang tata tertib dari panel admin tanpa perlu mengubah file view.
- Manfaat & Dampak: Berbeda dengan `dashboard.blade.php` (baris 27) dan `keluhan/show.blade.php` (baris 66), paragraf `{{ $p->deskripsi }}` di baris 35-37 tidak memakai `whitespace-pre-line`. Jika admin memasukkan daftar bernomor atau jeda baris di deskripsi, browser akan meleburnya menjadi satu paragraf datar.

**Catatan Baris Kritis**
- File ini murni tampilan baca-saja dengan output ter-escape (`{{ }}`) tanpa form, input pengguna, atau jalur keamanan kritis; cukup perhatikan bahwa baris 32 bergantung pada daftar ikon valid yang didukung komponen `<x-icon>` dan baris 35 belum memakai `whitespace-pre-line` untuk jeda baris teks.

---
## `resources/views/penyewa/riwayat-chat.blade.php` (115 baris)

**Konteks File**
View ini mendaftar seluruh ruang percakapan reservasi milik penyewa yang sedang login di rute `GET /penyewa/reservasi/riwayat-chat` (`penyewa.chat.history`, dengan redirect lama dari `/penyewa/riwayat-chat`). `ReservasiController::riwayatChat()` memanggilnya bersama koleksi `$reservasi` yang sudah di-eager-load (`with(['kamar', 'latestChatMessage.sender'])`), ditambah hitungan `$totalChatRooms` dan `$activeChatRooms`. Setiap baris mengarah ke halaman chat `penyewa.reservasi.chat`.

### Bedah Per Baris / Blok Kode

#### Baris 1-40: Header dan dua kartu statistik obrolan
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Riwayat Chat') }}
        </h2>
    </x-slot>

    <div class="py-12 bg-white dark:bg-slate-900 min-h-screen">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">

            <!-- Statistics cards -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <!-- Card 1: Total Obrolan -->
                <div class="bg-purple-300 dark:bg-purple-950 p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] transition-all duration-200 hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000000] dark:hover:shadow-[6px_6px_0px_0px_#ffffff]">
                    <!-- header label Total Obrolan & emoji pesan -->
                    <div class="mt-3">
                        <div class="text-3xl font-black text-black dark:text-white tracking-tight">{{ $totalChatRooms }} Percakapan</div>
                        <div class="text-[10px] text-slate-800 dark:text-slate-300 font-extrabold mt-1">Seluruh log percakapan reservasi Anda</div>
                    </div>
                </div>

                <!-- Card 2: Obrolan Aktif -->
                <div class="bg-yellow-300 dark:bg-yellow-950 p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] transition-all duration-200 hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000000] dark:hover:shadow-[6px_6px_0px_0px_#ffffff]">
                    <!-- header label Obrolan Aktif & emoji petir -->
                    <div class="mt-3">
                        <div class="text-3xl font-black text-black dark:text-white tracking-tight">{{ $activeChatRooms }} Aktif</div>
                        <div class="text-[10px] text-slate-800 dark:text-slate-300 font-extrabold mt-1">Percakapan dengan status reservasi aktif</div>
                    </div>
                </div>
            </div>
```
- Arti: Membuka layout dengan judul `Riwayat Chat`, lalu menampilkan dua kartu ringkasan: total seluruh ruang percakapan reservasi (ungu) dan jumlah obrolan dengan reservasi yang masih aktif (kuning).
- Fungsi: Mencetak `$totalChatRooms` dan `$activeChatRooms` yang sudah dihitung di controller (`$activeChatRooms` menyaring status `pending`, `dp`, dan `lunas`).
- Kegunaan: Memberi gambaran sekilas berapa banyak thread komunikasi yang dimiliki penyewa dan mana yang masih berjalan.
- Manfaat & Dampak: Karena hitungan berasal dari koleksi yang sama tanpa query ekstra, render berlangsung cepat. Kedua kartu otomatis bersebelahan sejak breakpoint `sm`.

#### Baris 42-88: Tabel daftar percakapan dan cuplikan pesan terakhir
```blade
            <!-- Chat Room List Card -->
            <div class="admin-card">
                <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                    <h3 class="text-base font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">Daftar Percakapan Reservasi</h3>
                    <p class="admin-subtitle">Hubungi pengelola kost secara langsung terkait detail reservasi Anda.</p>
                </div>

                <div class="admin-table-container">
                    <table class="admin-table">
                        <thead class="admin-table-thead">
                            <tr>
                                <th class="admin-table-th">Order ID</th>
                                <th class="admin-table-th">Kamar</th>
                                <th class="admin-table-th">Status Reservasi</th>
                                <th class="admin-table-th">Pesan Terakhir</th>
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
                                    <td class="admin-table-td">
                                        <span class="admin-badge {{ $item->status_badge_class }}">
                                            {{ strtoupper($item->status) }}
                                        </span>
                                    </td>
                                    <td class="admin-table-td text-slate-600 dark:text-slate-400 font-medium">
                                        @if($lastMsg = $item->latestChatMessage)
                                            <div class="truncate max-w-[200px] sm:max-w-md">
                                                <span class="font-black text-black dark:text-white text-[10px] uppercase mr-1 bg-slate-200 dark:bg-slate-700 px-1 border border-black dark:border-white">
                                                    {{ $lastMsg->sender?->role === 'admin' ? 'Admin' : 'Anda' }}:
                                                </span>
                                                <span class="text-slate-700 dark:text-slate-300 text-xs">{{ $lastMsg->message }}</span>
                                            </div>
                                            <div class="text-[9px] text-slate-400 dark:text-slate-500 font-bold mt-1">
                                                {{ $lastMsg->created_at?->diffForHumans() ?? '-' }}
                                            </div>
                                        @else
                                            <span class="italic text-slate-400 dark:text-slate-500 text-xs">Belum ada obrolan</span>
                                        @endif
                                    </td>
```
- Arti: Mengulang setiap reservasi ke dalam baris tabel 5 kolom untuk memunculkan kode order, nomor kamar, badge status, dan potongan pesan paling baru beserta pengirim dan waktunya.
- Fungsi: Baris 64 memberi fallback `'RSV-' . $item->id` jika `order_id` belum terisi. Baris 75 melakukan penugasan sekaligus pengecekan `@if($lastMsg = $item->latestChatMessage)`. Di baris 78, operator ternary menentukan label `Admin` bila `$lastMsg->sender?->role === 'admin'`, sisanya dilabeli `Anda`. Kelas `truncate max-w-[200px] sm:max-w-md` memotong pesan panjang dengan elipsis agar kolom tidak meluber.
- Kegunaan: Membantu penyewa tahu pesan terakhir siapa yang mengirim dan kapan, tanpa harus membuka tiap ruang chat satu per satu.
- Manfaat & Dampak: Semua akses relasi (`kamar`, `sender`, `created_at`) sudah memakai `?->`, dan eager loading di controller menghindari N+1. Satu catatan: `ReservasiController::riwayatChat()` memanggil `->get()` tanpa paginasi, jadi kalau akun uji punya ratusan reservasi, seluruh baris dirender sekaligus di satu halaman.

#### Baris 89-115: Tombol aksi dinamis per status dan cabang kosong
```blade
                                    <td class="admin-table-td">
                                        @if(in_array($item->status, ['pending', 'dp', 'lunas']))
                                            <a href="{{ route('penyewa.reservasi.chat', $item->id) }}" class="admin-btn-primary py-1.5 px-4 text-xs">
                                                Buka Obrolan 💬
                                            </a>
                                        @else
                                            <a href="{{ route('penyewa.reservasi.chat', $item->id) }}" class="inline-flex items-center justify-center bg-slate-100 hover:bg-slate-200 dark:bg-slate-700 dark:text-slate-200 dark:hover:bg-slate-600 text-slate-900 font-extrabold py-1.5 px-4 text-xs border-2 border-black dark:border-white rounded-none shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] hover:translate-x-[-1px] hover:translate-y-[-1px] hover:shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[3px_3px_0px_0px_rgba(255,255,255,1)] active:translate-x-[0px] active:translate-y-[0px] active:shadow-[1px_1px_0px_0px_rgba(0,0,0,1)] transition-all duration-150 gap-2 cursor-pointer">
                                                Lihat Obrolan 📖
                                            </a>
                                        @endif
                                    </td>
                                </tr>
                            @empty
                                <tr>
                                    <td colspan="5" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">
                                        Anda belum memiliki obrolan reservasi kamar.
                                    </td>
                                </tr>
                            @endforelse
                        </tbody>
                    </table>
                </div>
            </div>

        </div>
    </div>
</x-app-layout>
```
- Arti: Merender tombol aksi menuju halaman chat serta baris kosong apabila penyewa belum pernah membuat reservasi.
- Fungsi: Kedua cabang `@if` / `@else` menunjuk ke route yang persis sama, `penyewa.reservasi.chat`. Bedanya hanya tampilan: reservasi berstatus `pending`, `dp`, atau `lunas` memakai tombol utama `admin-btn-primary` bertuliskan `Buka Obrolan`, sedangkan status lain (`dikonfirmasi`, `batal`, `kadaluarsa`) memakai tombol abu-abu bertuliskan `Lihat Obrolan`.
- Kegunaan: Membedakan secara visual mana obrolan aktif dan mana arsip lama.
- Manfaat & Dampak: Daftar status `['pending', 'dp', 'lunas']` di baris 90 harus dijaga tetap sinkron dengan filter `$activeChatRooms` di `ReservasiController::riwayatChat()` (baris 343) dan aturan read-only di dalam partial `reservasi.chat-box`.

**Catatan Baris Kritis**
- File ini murni daftar baca-saja dengan relasi yang sudah aman terhadap null dan teks yang di-escape `{{ }}`; satu-satunya hal yang perlu diperhatikan ada di baris 61 dan 90, karena daftar tidak dipaginasi dan larik status aktif `['pending', 'dp', 'lunas']` diduplikasi dari controller.

---

## `resources/views/penyewa/riwayat-pembayaran.blade.php` (196 baris)

**Konteks File**
Halaman ini menggabungkan dua histori transaksi penyewa sekaligus di rute `GET /penyewa/reservasi/pembayaran` (`penyewa.pembayaran`, dengan redirect lama dari `/penyewa/pembayaran`). `ReservasiController::riwayatPembayaran()` merendernya sambil mengirim tiga angka statistik (`$totalBookingPaid`, `$totalBillsPaid`, `$successTransCount`) serta dua paginator terpisah (`$reservasi` dengan query parameter `page_reservasi` dan `$tagihan` dengan `page_tagihan`). Bagian kedua hanya muncul ketika pengguna sudah memiliki relasi `penyewa`.

### Bedah Per Baris / Blok Kode

#### Baris 1-54: Header dan tiga kartu ringkasan total pembayaran
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Riwayat Pembayaran') }}
        </h2>
    </x-slot>

    <div class="py-12 bg-white dark:bg-slate-900 min-h-screen">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-10">

            <!-- Statistics Summary Cards -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <!-- Card 1: Booking Paid (bg-emerald-300, baris 14-25) -->
                <div class="text-2xl font-black text-black dark:text-white tracking-tight">Rp {{ number_format($totalBookingPaid, 0, ',', '.') }}</div>

                <!-- Card 2: Bills Paid (bg-purple-300, baris 28-39) -->
                <div class="text-2xl font-black text-black dark:text-white tracking-tight">Rp {{ number_format($totalBillsPaid, 0, ',', '.') }}</div>

                <!-- Card 3: Success Count (bg-yellow-300, baris 42-53) -->
                <div class="text-3xl font-black text-black dark:text-white tracking-tight">{{ $successTransCount }} Transaksi</div>
            </div>
```
- Arti: Membuka layout dengan judul `Riwayat Pembayaran` dan menata tiga kartu statistik sejajar di layar `md` ke atas: total uang yang sudah dibayarkan untuk booking awal, total tagihan sewa bulanan lunas, serta jumlah transaksi berhasil.
- Fungsi: Mencetak `$totalBookingPaid` dan `$totalBillsPaid` dalam format Rupiah serta `$successTransCount` sebagai bilangan bulat. Di `ReservasiController::riwayatPembayaran()` (baris 275-286), invoice yang keterangannya mengandung `'Full Payment'` sudah dikeluarkan dari `$totalBillsPaid` dan `$successTransCount` agar tidak terhitung ganda dengan pembayaran booking.
- Kegunaan: Memisahkan dana masuk dari reservasi pertama kali dengan pembayaran sewa bulanan rutin sehingga penyewa mudah melacak total pengeluarannya.
- Manfaat & Dampak: Jarak vertikal `space-y-10` di baris 9 lebih lebar dibanding halaman lain (`space-y-6`) supaya jarak antar dua tabel besar terasa lega.

#### Baris 56-120: Tabel bagian 1 untuk pembayaran booking kamar (reservasi)
```blade
            <!-- BAGIAN 1: Pembayaran Booking Kamar (Reservasi) -->
            <div class="admin-card">
                <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                    <h3 class="text-base font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">Pembayaran Booking Kamar (Reservasi)</h3>
                    <p class="admin-subtitle">Log pembayaran awal/DP ketika memesan kamar kost pertama kali.</p>
                </div>
                
                <div class="admin-table-container">
                    <table class="admin-table">
                        <!-- thead: Order ID, Kamar, Jenis Sewa, Total Pembayaran, Tanggal Update, Status, Aksi -->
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
                                        {{ $item->tipe_sewa }} ({{ $item->is_dp ? 'DP 30%' : 'Penuh' }})
                                    </td>
                                    <td class="admin-table-td text-right font-extrabold text-slate-800 dark:text-slate-100">
                                        Rp {{ number_format($item->is_dp ? $item->nominal_dp : $item->total_harga, 0, ',', '.') }}
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                        {{ $item->updated_at ? $item->updated_at->format('d M Y H:i') : '-' }}
                                    </td>
                                    <td class="admin-table-td">
                                        <span class="admin-badge {{ $item->status_badge_class }}">
                                            {{ strtoupper($item->status) }}
                                        </span>
                                    </td>
                                    <td class="admin-table-td">
                                        <a href="{{ route('penyewa.reservasi.pembayaran', $item->id) }}" class="admin-btn-primary py-1 px-3 text-[10px]">
                                            Rincian
                                        </a>
                                    </td>
                                </tr>
                            @empty
                                <tr>
                                    <td colspan="7" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">
                                        Tidak ada riwayat pembayaran booking kamar.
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
```
- Arti: Menampilkan riwayat pemesanan awal kamar dalam tabel 7 kolom lengkap dengan pembeda skema DP atau pembayaran penuh, nominal yang benar-benar ditagihkan saat booking, tanggal pembaruan, status, dan tombol `Rincian`.
- Fungsi: Baris 86 dan 89 memeriksa flag boolean `$item->is_dp`; bila bernilai true, nominal yang ditampilkan adalah `$item->nominal_dp` dengan label `DP 30%`, sedangkan bila false menampilkan `$item->total_harga` dengan label `Penuh`. Paginasi memakai view `vendor.pagination.neo-brutalist`.
- Kegunaan: Memberi penyewa catatan seluruh transaksi reservasi awal, baik yang sukses, masih pending, maupun batal.
- Manfaat & Dampak: Karena controller memanggil `paginate(10, ['*'], 'page_reservasi')->withQueryString()`, berpindah ke halaman 2 di tabel ini tidak mereset nomor halaman pada tabel tagihan bulanan di bawahnya. Catatan kecilnya, angka `30%` di baris 86 ditulis hardcode; bila aturan persentase DP di backend berubah, label ini akan tetap menulis `DP 30%`.

#### Baris 122-196: Tabel bagian 2 untuk tagihan bulanan khusus user yang punya profil penyewa
```blade
            <!-- BAGIAN 2: Pembayaran Tagihan Bulanan (Hanya Untuk Penyewa Aktif) -->
            @if(auth()->user()->penyewa)
                <div class="admin-card">
                    <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-base font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">Pembayaran Tagihan Bulanan</h3>
                        <p class="admin-subtitle">Log riwayat pembayaran tagihan sewa rutin bulanan Anda.</p>
                    </div>

                    <div class="admin-table-container">
                        <table class="admin-table">
                            <!-- thead: Invoice ID, Periode, Total Tagihan, Metode, Status, Tanggal Bayar, Aksi -->
                            <tbody class="admin-table-tbody">
                                @forelse($tagihan as $t)
                                    <tr class="admin-table-tr">
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-bold">
                                            {{ $t->order_id }}
                                        </td>
                                        <td class="admin-table-td text-slate-700 dark:text-slate-300 font-bold">
                                            {{ sprintf('%02d/%d', $t->periode_bulan, $t->periode_tahun) }}
                                        </td>
                                        <td class="admin-table-td text-right font-extrabold text-slate-800 dark:text-slate-100">
                                            Rp {{ number_format($t->nominal_total, 0, ',', '.') }}
                                        </td>
                                        <td class="admin-table-td capitalize text-slate-500 dark:text-slate-400 font-medium">
                                            {{ $t->metode_pembayaran ?: '-' }}
                                        </td>
                                        <td class="admin-table-td">
                                            <span class="admin-badge {{ $t->status_badge_class }}">
                                                {{ strtoupper($t->status) }}
                                            </span>
                                        </td>
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                            {{ $t->pembayaran_terkonfirmasi?->tanggal_bayar?->format('d M Y H:i') ?? '-' }}
                                        </td>
                                        <td class="admin-table-td">
                                            @if(auth()->user()->penyewa && auth()->user()->penyewa->status === 'aktif')
                                                <a href="{{ route('penyewa.tagihan.show', $t->id) }}" class="admin-btn-primary py-1 px-3 text-[10px]">
                                                    Detail
                                                </a>
                                            @else
                                                <span class="text-xs text-slate-400 font-semibold">-</span>
                                            @endif
                                        </td>
                                    </tr>
                                @empty
                                    <tr>
                                        <td colspan="7" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">
                                            Tidak ada riwayat tagihan bulanan.
                                        </td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>
                    @if($tagihan instanceof \Illuminate\Pagination\LengthAwarePaginator && $tagihan->hasPages())
                        <div class="mt-6">
                            {{ $tagihan->links('vendor.pagination.neo-brutalist') }}
                        </div>
                    @endif
                </div>
            @endif

        </div>
    </div>
</x-app-layout>
```
- Arti: Kartu kedua yang hanya muncul jika akun sudah memiliki record `penyewa` (termasuk mantan penyewa yang sudah keluar). Isinya tabel tagihan bulanan beserta tanggal bayar terkonfirmasi dan tombol `Detail` khusus penyewa berstatus `aktif`.
- Fungsi: Baris 123 memeriksa `auth()->user()->penyewa`. Baris 164 menggunakan rantai null-safe `$t->pembayaran_terkonfirmasi?->tanggal_bayar?->format('d M Y H:i') ?? '-'` (aman dari N+1 karena controller sudah memuat `->with(['penyewa.kamar', 'pembayaran'])`). Baris 167 mengecek ulang `status === 'aktif'` sebelum memunculkan link ke `penyewa.tagihan.show`.
- Kegunaan: Membiarkan mantan penyewa tetap bisa membaca rekam jejak invoice bulanannya tanpa terkena error redirect middleware `ensure.tenant.active` yang melindungi route `penyewa.tagihan.show`.
- Manfaat & Dampak: Sama seperti `dashboard.blade.php` baris 242-243, baris 159-160 memasangkan `status_badge_class` (`computed_status`) dengan teks `strtoupper($t->status)` mentah, jadi tagihan `pending` yang lewat jatuh tempo bisa tampil sebagai badge merah bertuliskan `PENDING`. Komentar HTML di baris 122 juga agak kurang tepat karena menulis "Hanya Untuk Penyewa Aktif", padahal tabelnya tetap tampil bagi penyewa berstatus `keluar`.

**Catatan Baris Kritis**
- Baris 86: Label `'DP 30%'` ditulis hardcode; jika nominal DP berasal dari persentase dinamis di masa depan, teks dan hitungan tidak akan cocok.
- Baris 159-160: Campuran `status_badge_class` (berbasis `computed_status`) dan `strtoupper($t->status)` (mentah DB) bisa menghasilkan ketidaksinkronan warna vs teks badge.
- Baris 167: Pengecekan `status === 'aktif'` menjaga konsistensi UI dengan middleware `ensure.tenant.active` di `routes/web.php` baris 224 agar tombol `Detail` tidak mengarah ke route terlarang bagi mantan penyewa.

---

## `resources/views/penyewa/keluhan/index.blade.php` (139 baris)

**Konteks File**
Halaman daftar tiket keluhan ini melayani rute `GET /penyewa/keluhan` (`penyewa.keluhan.index`) yang dirender oleh `App\Http\Controllers\Penyewa\KeluhanController::index()`. Route berada di grup penyewa umum (bukan di dalam `ensure.tenant.active`), sehingga penyewa non-aktif pun bisa membukanya untuk melihat arsip keluhan. View ini memuat komponen `<x-toast />`, menyediakan filter tab status (`pending`, `diproses`, `selesai`) dan kotak pencarian GET, lalu menampilkan tabel keluhan dengan paginasi.

### Bedah Per Baris / Blok Kode

#### Baris 1-30: Header, komponen toast flash, dan tombol buat keluhan baru
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Keluhan & Pengaduan Saya') }}
        </h2>
    </x-slot>

    <!-- Include Toast Notifications -->
    <x-toast />

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="flex flex-col md:flex-row md:items-center md:justify-between mb-8 gap-4 pb-4 border-b-4 border-black dark:border-white">
                        <div>
                            <h3 class="text-lg font-black text-slate-800 dark:text-slate-100 uppercase tracking-wide">Riwayat Keluhan Anda</h3>
                            <p class="admin-subtitle">Daftar keluhan atau kerusakan fasilitas kost yang Anda laporkan.</p>
                        </div>
                        <div>
                            <a href="{{ route('penyewa.keluhan.create') }}" class="admin-btn-primary">
                                <svg class="w-4 h-4 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M12 4v16m8-8H4" />
                                </svg>
                                Buat Keluhan Baru
                            </a>
                        </div>
                    </div>
```
- Arti: Membuka layout dengan judul `Keluhan & Pengaduan Saya`, menyisipkan toast notifikasi melayang, dan menampilkan kepala kartu berisi tombol `Buat Keluhan Baru`.
- Fungsi: `<x-toast />` (`resources/views/components/toast.blade.php`) otomatis muncul di pojok kanan atas selama 4,5 detik memakai Alpine.js apabila ada `session('success')` atau `session('error')`. Tombol plus mengarah ke `route('penyewa.keluhan.create')`.
- Kegunaan: Memberi umpan balik setelah pengiriman keluhan berhasil maupun saat akses pembuatan keluhan ditolak karena penyewa belum aktif.
- Manfaat & Dampak: Tombol `Buat Keluhan Baru` tetap ditampilkan meski penyewa belum berstatus `aktif`. Ketika diklik, `KeluhanController::create()` (baris 53-56) langsung melempar redirect kembali ke sini dengan flash `error`, yang lalu ditangkap `<x-toast />`. Jika `<x-toast />` dihapus, penyewa tidak akan melihat pesan sukses ataupun alasan penolakan tersebut.

#### Baris 32-80: Tab filter status dan formulir pencarian GET
```blade
                    <!-- Status Filter Tabs & Search -->
                    <div class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none mb-6 flex flex-wrap gap-4 items-center justify-between shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                        <!-- Clean Rendered Tabs -->
                        <div class="flex flex-wrap gap-2">
                            @php
                                $tabs = [
                                    '' => ['label' => 'Semua Keluhan', 'activeBg' => 'bg-cyan-300'],
                                    'pending' => ['label' => 'Pending', 'activeBg' => 'bg-amber-300'],
                                    'diproses' => ['label' => 'Diproses', 'activeBg' => 'bg-blue-300'],
                                    'selesai' => ['label' => 'Selesai', 'activeBg' => 'bg-emerald-300'],
                                ];
                                $currentStatus = (string) request('status', '');
                            @endphp

                            @foreach($tabs as $key => $tab)
                                @php
                                    $isActive = $currentStatus === (string) $key;
                                    $activeClass = $isActive 
                                        ? "{$tab['activeBg']} text-black shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)]" 
                                        : "bg-slate-100 hover:bg-slate-200 dark:bg-slate-700 dark:text-slate-200 dark:hover:bg-slate-600 text-slate-900 shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] hover:translate-x-[-1px] hover:translate-y-[-1px] hover:shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[3px_3px_0px_0px_rgba(255,255,255,1)]";
                                @endphp
                                <a href="{{ route('penyewa.keluhan.index', array_filter(['status' => $key, 'search' => request('search')])) }}" 
                                   class="inline-flex items-center justify-center px-4 py-2 border-4 border-black dark:border-white rounded-none transition-all duration-150 text-xs uppercase tracking-wider gap-2 cursor-pointer font-black {{ $activeClass }}">
                                    {{ $tab['label'] }}
                                </a>
                            @endforeach
                        </div>

                        <!-- Search Form -->
                        <form method="GET" action="{{ route('penyewa.keluhan.index') }}" class="relative w-full md:w-72 flex gap-2">
                            @if(request('status'))
                                <input type="hidden" name="status" value="{{ request('status') }}">
                            @endif
                            <div class="relative flex-grow">
                                <input type="text" name="search" id="search-input" 
                                       class="admin-input !py-2 !pl-10 w-full" 
                                       placeholder="Cari judul..."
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
- Arti: Bilah kontrol di atas tabel berisi empat tombol tab filter status dan satu kotak pencarian berbasis `GET`.
- Fungsi: Di sisi tab, `$currentStatus` diambil dari `(string) request('status', '')` lalu dibandingkan ketat dengan `$key`. Baris 53 membungkus parameter route dengan `array_filter(['status' => $key, 'search' => request('search')])` agar parameter kosong tidak ikut menghasilkan `?status=` di URL sambil tetap mempertahankan kata kunci `search`. Sebaliknya, form `GET` di baris 62 menyelipkan `<input type="hidden" name="status" ...>` supaya tab aktif tidak hilang saat pengguna menekan `Cari`.
- Kegunaan: Memungkinkan kombinasi filter status dan pencarian teks sekaligus lewat query string yang bisa di-bookmark atau di-refresh.
- Manfaat & Dampak: Form `GET` ini tidak butuh `@csrf` karena tidak mengubah state server. Placeholder di baris 68 menulis `Cari judul...`, padahal `KeluhanController::index()` (baris 37-38) sebenarnya mencari di kolom `judul` maupun `deskripsi`. Belum ada tombol `Reset` cepat untuk mengosongkan `search`; pengguna harus menghapus teks input secara manual lalu submit lagi.

#### Baris 82-139: Tabel data keluhan dan paginasi
```blade
                    <div class="admin-table-container">
                        <table class="admin-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th class="admin-table-th">Judul</th>
                                    <th class="admin-table-th">Kategori</th>
                                    <th class="admin-table-th">Tanggal Lapor</th>
                                    <th class="admin-table-th">Status</th>
                                    <th class="admin-table-th">Tanggapan Admin</th>
                                    <th class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                 @forelse ($keluhan as $k)
                                     <tr class="admin-table-tr">
                                         <td class="admin-table-td font-bold text-slate-800 dark:text-slate-100">
                                             {{ $k->judul ?? '-' }}
                                         </td>
                                         <td class="admin-table-td font-semibold text-slate-500 dark:text-slate-400 capitalize">
                                             {{ $k->kategori_label ?? '-' }}
                                         </td>
                                         <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                             {{ $k->created_at?->format('d M Y H:i') ?? '-' }}
                                         </td>
                                         <td class="admin-table-td">
                                             <span class="admin-badge {{ $k->status_badge_class ?? 'admin-badge-neutral' }}">
                                                 {{ strtoupper($k->status ?? '-') }}
                                             </span>
                                         </td>
                                         <td class="admin-table-td text-slate-600 dark:text-slate-400 font-medium max-w-xs truncate">
                                             {{ $k->tanggapan_admin ?: '-' }}
                                         </td>
                                         <td class="admin-table-td">
                                             <a href="{{ route('penyewa.keluhan.show', $k) }}" class="text-xs font-extrabold text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-300 transition duration-150 underline decoration-2">
                                                 Detail
                                             </a>
                                         </td>
                                     </tr>
                                @empty
                                    <tr>
                                        <td colspan="6" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic font-bold">
                                            Tidak ada data keluhan.
                                        </td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>
                </div>
                @if($keluhan instanceof \Illuminate\Pagination\LengthAwarePaginator && $keluhan->hasPages())
                    <div class="mt-6">
                        {{ $keluhan->links('vendor.pagination.neo-brutalist') }}
                    </div>
                @endif
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Mengulang setiap baris keluhan ke dalam tabel 6 kolom, memotong pratinjau tanggapan admin yang panjang, dan menyediakan tautan `Detail` ke masing-masing laporan beserta paginasi di bawahnya.
- Fungsi: Memakai accessor `kategori_label` (`ucwords(str_replace('_', ' ', $this->kategori))`) dan `status_badge_class` dari `App\Models\Keluhan`. Semua field dilapisi fallback `?? '-'`, `?: '-'`, atau `?->` untuk mencegah error pada data kosong.
- Kegunaan: Menjadi pusat pemantauan progres setiap laporan kerusakan yang sudah dikirim penyewa.
- Manfaat & Dampak: Karena `KeluhanController::index()` memanggil `->paginate(10)->withQueryString()`, klik ke halaman 2 atau 3 tetap membawa filter `status` dan `search` yang sedang aktif.

**Catatan Baris Kritis**
- Baris 53: `array_filter()` tanpa callback akan membuang string `'0'` jika pengguna kebetulan mencari angka nol; untuk filter `status` hal ini tidak masalah karena seluruh key valid berupa huruf.
- Baris 63 & 69: Nilai `request('status')` dan `request('search')` langsung dicetak ke atribut HTML `value` memakai `{{ }}`, sehingga tetap aman dari XSS karena Blade otomatis menjalankan `htmlspecialchars()`.

---
## `resources/views/penyewa/keluhan/create.blade.php` (159 baris)

**Konteks File**
Halaman formulir pengajuan keluhan baru ini melayani rute `GET /penyewa/keluhan/create` (`penyewa.keluhan.create`) yang dirender oleh `KeluhanController::create()`. Hanya penyewa dengan `status === 'aktif'` yang diizinkan masuk; akun lain langsung diredirect kembali ke `penyewa.keluhan.index` dengan flash error. Saat dikirim, form melakukan `POST` multipart ke `penyewa.keluhan.store` yang divalidasi oleh `App\Http\Requests\Penyewa\StoreKeluhanRequest`, sementara pratinjau dan pengecekan ukuran foto di browser ditangani fungsi Alpine.js `imagePreviewHandler()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-28: Header, pembuka kartu, dan deklarasi form multipart
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Buat Keluhan Baru') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-3xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header -->
                    <div class="mb-8 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-black text-slate-800 dark:text-slate-100 uppercase tracking-wide">
                            Laporkan Kerusakan / Masalah
                        </h3>
                        <p class="admin-subtitle">Silakan isi formulir di bawah ini dengan data yang valid untuk mempercepat penanganan.</p>
                    </div>

                    <!-- Form dengan Alpine.js State Management -->
                    <form action="{{ route('penyewa.keluhan.store') }}" 
                          method="POST" 
                          enctype="multipart/form-data" 
                          class="space-y-6"
                          x-data="imagePreviewHandler()">
                        @csrf
```
- Arti: Membungkus form di wadah ramping `max-w-3xl` supaya kolom isian tidak terlalu melebar, menetapkan target pengiriman `POST` beserta `enctype="multipart/form-data"`, menyertakan token CSRF, dan mengaktifkan komponen Alpine `imagePreviewHandler()`.
- Fungsi: `@csrf` menyisipkan input hidden `_token` agar lolos middleware proteksi CSRF Laravel. Atribut `enctype="multipart/form-data"` menyuruh browser mengirim biner berkas `foto_bukti` bersama field teks.
- Kegunaan: Menjadi pintu masuk laporan kerusakan fasilitas kamar, fasilitas bersama, kebersihan, keamanan, maupun masalah lainnya.
- Manfaat & Dampak: Jika `enctype="multipart/form-data"` terhapus, browser hanya mengirim string nama file dan `$request->hasFile('foto_bukti')` di `KeluhanController::store()` akan selalu bernilai `false`.

#### Baris 29-71: Input judul, pilihan kategori, dan textarea deskripsi
```blade
                        <!-- Judul -->
                        <div>
                            <label for="judul" class="admin-label">Judul Keluhan / Masalah</label>
                            <input type="text" name="judul" id="judul" value="{{ old('judul') }}" 
                                class="admin-input @error('judul') border-red-500 @enderror" 
                                placeholder="Contoh: Kran Kamar Mandi Bocor, Lampu Koridor Mati" required>
                            @error('judul')
                                <p class="text-red-500 text-xs mt-1 font-semibold">{{ $message }}</p>
                            @enderror
                        </div>

                        <!-- Kategori -->
                        <div>
                            <label for="kategori" class="admin-label">Kategori Keluhan</label>
                            <select name="kategori" id="kategori" class="admin-select w-full @error('kategori') border-red-500 @enderror" required>
                                <option value="" disabled {{ old('kategori') ? '' : 'selected' }}>Pilih Kategori</option>
                                @foreach([
                                    'kamar' => 'Masalah Kamar',
                                    'fasilitas_bersama' => 'Fasilitas Bersama',
                                    'kebersihan' => 'Kebersihan',
                                    'keamanan' => 'Keamanan',
                                    'lainnya' => 'Lainnya'
                                ] as $value => $label)
                                    <option value="{{ $value }}" {{ old('kategori') === $value ? 'selected' : '' }}>
                                        {{ $label }}
                                    </option>
                                @endforeach
                            </select>
                            @error('kategori')
                                <p class="text-red-500 text-xs mt-1 font-semibold">{{ $message }}</p>
                            @enderror
                        </div>

                        <!-- Deskripsi -->
                        <div>
                            <label for="deskripsi" class="admin-label">Deskripsi Masalah / Kerusakan</label>
                            <textarea name="deskripsi" id="deskripsi" rows="5" 
                                class="admin-input @error('deskripsi') border-red-500 @enderror" 
                                placeholder="Jelaskan detail masalah, lokasi tepat, dan kondisi kerusakan..." required>{{ old('deskripsi') }}</textarea>
                            @error('deskripsi')
                                <p class="text-red-500 text-xs mt-1 font-semibold">{{ $message }}</p>
                            @enderror
                        </div>
```
- Arti: Tiga field wajib (`judul`, `kategori`, `deskripsi`) yang masing-masing mempertahankan isian lama saat validasi gagal dan menandai border merah plus pesan error di bawahnya.
- Fungsi: `old()` mengambil data session flash setelah redirect gagal validasi; `@error('...')` menambah kelas `border-red-500` dan mencetak `$message` dari `StoreKeluhanRequest::messages()`. Lima key kategori pada baris 45-51 (`kamar`, `fasilitas_bersama`, `kebersihan`, `keamanan`, `lainnya`) cocok persis dengan konstanta `StoreKeluhanRequest::KATEGORI_ALLOWED`.
- Kegunaan: Mengumpulkan informasi inti keluhan agar pengelola bisa langsung mengklasifikasi dan menindaklanjuti laporan.
- Manfaat & Dampak: Di sisi server, `StoreKeluhanRequest::rules()` membatasi `judul` antara 5 sampai 150 karakter dan `deskripsi` antara 10 sampai 5000 karakter (serta membersihkan tag HTML lewat `trim(strip_tags(...))`). Field HTML di sini belum menyertakan `minlength` dan `maxlength`, sehingga penyewa yang mengetik judul 3 huruf baru tahu salah setelah request bolak-balik ke server.

#### Baris 73-119: Unggah foto bukti opsional, pratinjau Alpine.js, dan tombol aksi
```blade
                        <!-- Foto Bukti -->
                        <div>
                            <label class="admin-label">Foto Bukti Kerusakan (Opsional, Maks 2MB)</label>
                            <div class="mt-2 flex items-center gap-4">
                                <label for="foto_bukti" class="cursor-pointer inline-flex items-center px-4 py-2.5 bg-slate-800 hover:bg-slate-700 dark:bg-slate-700 dark:hover:bg-slate-600 text-white text-xs font-extrabold border-2 border-black rounded-none shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] hover:translate-x-[-1px] hover:translate-y-[-1px] hover:shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] active:translate-x-[0px] active:translate-y-[0px] active:shadow-[1px_1px_0px_0px_rgba(0,0,0,1)] transition-all duration-150 uppercase tracking-wider">
                                    Pilih Gambar Bukti
                                </label>
                                <input type="file" name="foto_bukti" id="foto_bukti" class="hidden" accept="image/*" @change="handleFileSelect($event)">
                                <span class="text-xs text-slate-500 dark:text-slate-400 font-bold" x-text="fileName"></span>
                            </div>
                            
                            <!-- Client Error Message (Menggantikan Alert) -->
                            <p x-show="errorMessage" x-text="errorMessage" class="text-red-500 text-xs mt-1 font-semibold" style="display: none;"></p>
                            
                            @error('foto_bukti')
                                <p class="text-red-500 text-xs mt-1 font-semibold">{{ $message }}</p>
                            @enderror

                            <!-- Image Preview Area -->
                            <div x-show="previewUrl" class="mt-4" style="display: none;">
                                <p class="text-xs font-bold text-slate-500 dark:text-slate-400 mb-2">Pratinjau Foto:</p>
                                <div class="relative w-full max-w-sm aspect-[4/3] border-4 border-black dark:border-white rounded-none overflow-hidden bg-slate-50/50 dark:bg-slate-900/30 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
                                    <img :src="previewUrl" alt="Preview" class="w-full h-full object-cover">
                                    <button type="button" @click="removeImage()" class="absolute top-2 right-2 p-1 bg-red-500 hover:bg-red-600 text-white border-2 border-black rounded-none shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] hover:translate-x-[-1px] hover:translate-y-[-1px] hover:shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] transition-all duration-150 cursor-pointer">
                                        <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12" />
                                        </svg>
                                    </button>
                                </div>
                            </div>
                        </div>

                        <!-- Action Buttons -->
                        <div class="flex items-center justify-end gap-3 pt-6 border-t-4 border-black dark:border-white">
                            <a href="{{ route('penyewa.keluhan.index') }}" class="admin-btn-secondary">
                                Batal
                            </a>
                            <button type="submit" class="admin-btn-primary">
                                Kirim Laporan
                            </button>
                        </div>
                    </form>

                </div>
            </div>
        </div>
    </div>
```
- Arti: Input file bawaan browser disembunyikan (`class="hidden"`) lalu diganti `<label for="foto_bukti">` bergaya tombol Neo-Brutalism. Di bawahnya ada nama file terpilih, slot pesan error sisi klien, slot `@error('foto_bukti')` dari server, kotak pratinjau rasio 4:3 dengan tombol hapus merah `X`, serta tombol `Batal` dan `Kirim Laporan`.
- Fungsi: Saat pengguna memilih berkas, `@change="handleFileSelect($event)"` memicu validasi ukuran dan pembacaan pratinjau. `x-text` menampilkan `fileName` dan `errorMessage` secara aman (tanpa parsing HTML). Tombol hapus di baris 96 memakai `type="button"` agar tidak ikut mengirimkan form.
- Kegunaan: Membuat proses lampiran foto terasa interaktif karena penyewa bisa langsung memeriksa gambar sebelum mengirim dan membatalkannya jika salah pilih.
- Manfaat & Dampak: Atribut `accept="image/*"` (baris 80) lebih longgar dibanding aturan server `mimes:jpeg,png,jpg,webp` di `StoreKeluhanRequest` baris 67, sehingga file GIF, SVG, atau HEIC masih bisa muncul di dialog pilih file sebelum akhirnya ditolak server. Perhatikan juga tombol `X` di baris 96 belum punya `aria-label` untuk screen reader. Selain itu, karena alasan keamanan browser, `foto_bukti` tidak bisa dipulihkan dengan `old()` ketika validasi field lain gagal.

#### Baris 121-159: Skrip inline `imagePreviewHandler()` untuk Alpine.js
```blade
    <!-- Alpine.js Component Script -->
    <script>
        function imagePreviewHandler() {
            return {
                fileName: 'Tidak ada berkas dipilih',
                previewUrl: null,
                errorMessage: '',
                handleFileSelect(event) {
                    const file = event.target.files[0];
                    this.errorMessage = '';
                    
                    if (!file) {
                        this.removeImage();
                        return;
                    }

                    if (file.size > 2 * 1024 * 1024) {
                        this.errorMessage = 'Ukuran gambar maksimal adalah 2MB. Silakan pilih gambar yang lebih kecil.';
                        this.removeImage();
                        return;
                    }

                    this.fileName = file.name;
                    const reader = new FileReader();
                    reader.onload = (e) => {
                        this.previewUrl = e.target.result;
                    };
                    reader.readAsDataURL(file);
                },
                removeImage() {
                    const input = document.getElementById('foto_bukti');
                    if (input) input.value = '';
                    this.fileName = 'Tidak ada berkas dipilih';
                    this.previewUrl = null;
                }
            };
        }
    </script>
</x-app-layout>
```
- Arti: Fungsi pabrik global yang mengembalikan objek state dan dua method (`handleFileSelect` dan `removeImage`) untuk dikonsumsi `x-data="imagePreviewHandler()"` pada tag `<form>`.
- Fungsi: Pertama, `handleFileSelect` mereset `errorMessage` lalu mengecek keberadaan file. Kedua, ia menolak berkas jika `file.size > 2 * 1024 * 1024` (2 MB) dan langsung memanggil `removeImage()` supaya file kebesaran itu tidak ikut terunggah saat form disubmit. Ketiga, ia memakai `FileReader.readAsDataURL(file)` untuk menghasilkan data URI Base64 dan menyimpannya ke `previewUrl`. Method `removeImage()` mengosongkan `input.value = ''` sehingga memilih file yang sama persis dua kali berturut-turut tetap memicu event `change`.
- Kegunaan: Memberi validasi ukuran instan di browser tanpa pop-up `alert()` yang mengganggu, sekaligus meminimalkan unggahan gagal ke server.
- Manfaat & Dampak: Tag `<script>` ini ditulis langsung di dalam slot (bukan `@push('scripts')`). Ini tetap berjalan karena bundle Vite `app.js` dimuat sebagai module (deferred) sehingga Alpine mulai menginisialisasi `x-data` setelah HTML selesai diparsing dan `window.imagePreviewHandler` sudah terdaftar. Untuk `removeImage()`, `errorMessage` sengaja tidak ikut dikosongkan agar pesan error dari baris 138 tidak langsung lenyap saat baris 139 dipanggil.

**Catatan Baris Kritis**
- Baris 24 & 27: Menghapus `enctype="multipart/form-data"` mematahkan fitur unggah `foto_bukti`, sedangkan menghapus `@csrf` memblokir semua pengiriman dengan HTTP 419.
- Baris 80 & 137: Validasi `accept="image/*"` dan `file.size > 2MB` di klien hanya pembantu UX; keamanan unggahan bergantung penuh pada `StoreKeluhanRequest` (`image|mimes:jpeg,png,jpg,webp|max:2048`) serta penghapusan rollback file di `KeluhanController::store()` jika transaksi DB gagal.
- Baris 96: Atribut `type="button"` wajib dipertahankan; jika hilang, tombol hapus gambar berubah jadi tombol submit form.

---

## `resources/views/penyewa/keluhan/show.blade.php` (136 baris)

**Konteks File**
View ini menampilkan detail lengkap satu tiket keluhan milik penyewa di rute `GET /penyewa/keluhan/{keluhan}` (`penyewa.keluhan.show`). `KeluhanController::show()` memanggil `$this->authorize('view', $keluhan)` (`KeluhanPolicy`) sebelum merendernya agar penyewa tidak bisa membuka laporan orang lain. Tampilannya membagi layar menjadi metadata plus deskripsi di kiri, foto bukti di kanan, dan kotak tanggapan pengelola di bawah.

### Bedah Per Baris / Blok Kode

#### Baris 1-28: Header halaman dan baris judul keluhan beserta badge status
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Detail Keluhan') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header -->
                    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between mb-8 pb-6 border-b-4 border-black dark:border-white gap-4">
                        <div>
                            <span class="text-xs font-black text-slate-500 dark:text-slate-400 uppercase tracking-widest">
                                Keluhan #{{ $keluhan->id }}
                            </span>
                            <h3 class="text-xl font-black text-slate-800 dark:text-slate-100 mt-1 uppercase tracking-wide">
                                {{ $keluhan->judul ?? '-' }}
                            </h3>
                        </div>
                        <div>
                            <span class="admin-badge {{ $keluhan->status_badge_class ?? 'admin-badge-neutral' }} text-sm py-1.5 px-4 font-black">
                                {{ strtoupper($keluhan->status ?? 'N/A') }}
                            </span>
                        </div>
                    </div>
```
- Arti: Membuka kartu utama selebar `max-w-4xl` dan menampilkan nomor ID keluhan (`#{{ $keluhan->id }}`), judul laporan, serta badge status (`PENDING`, `DIPROSES`, atau `SELESAI`) di sisi kanan.
- Fungsi: Warna badge berasal dari accessor `$keluhan->status_badge_class` (`admin-badge-warning`, `admin-badge-info`, `admin-badge-success`, atau `admin-badge-neutral`). Semua nilai teks dibungkus fallback `?? '-'` dan `?? 'N/A'`.
- Kegunaan: Memberi penanda instan apakah laporan yang dibuka sudah ditangani pengelola atau masih menunggu.
- Manfaat & Dampak: Pemakaian `flex-col sm:flex-row` mencegah badge status bertabrakan dengan judul yang panjang di layar ponsel.

#### Baris 30-71: Kolom kiri berisi metadata keluhan dan kotak deskripsi
```blade
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                        <!-- Left Side: Detail & Description -->
                        <div class="md:col-span-2 space-y-6">
                            <div>
                                <h4 class="text-xs font-black text-slate-900 dark:text-slate-200 uppercase tracking-wider mb-2">
                                    Informasi Keluhan
                                </h4>
                                <div class="bg-white dark:bg-slate-900 rounded-none p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] grid grid-cols-2 gap-4 text-sm font-semibold">
                                    <div>
                                        <p class="text-xs font-black text-slate-500 dark:text-slate-400 uppercase tracking-wide">Kategori</p>
                                        <p class="text-slate-800 dark:text-slate-200 mt-0.5 capitalize font-extrabold">
                                            {{ $keluhan->kategori_label ?? '-' }}
                                        </p>
                                    </div>
                                    <div>
                                        <p class="text-xs font-black text-slate-500 dark:text-slate-400 uppercase tracking-wide">Tanggal Lapor</p>
                                        <p class="text-slate-800 dark:text-slate-200 mt-0.5 font-extrabold">
                                            {{ $keluhan->created_at?->format('d M Y H:i') ?? '-' }}
                                        </p>
                                    </div>
                                    @if($keluhan->tanggal_selesai)
                                        <div class="col-span-2 border-t-2 border-black dark:border-white pt-3">
                                            <p class="text-xs font-black text-slate-500 dark:text-slate-400 uppercase tracking-wide">Tanggal Selesai</p>
                                            <p class="text-slate-800 dark:text-slate-200 mt-0.5 font-extrabold">
                                                {{ $keluhan->tanggal_selesai?->format('d M Y H:i') ?? '-' }}
                                            </p>
                                        </div>
                                    @endif
                                </div>
                            </div>

                            <div>
                                <h4 class="text-xs font-black text-slate-900 dark:text-slate-200 uppercase tracking-wider mb-2">
                                    Deskripsi Kerusakan / Keluhan
                                </h4>
                                <div class="bg-white dark:bg-slate-900 rounded-none p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
                                    <p class="text-sm font-bold text-slate-800 dark:text-slate-200 whitespace-pre-line leading-relaxed">
                                        {{ $keluhan->deskripsi ?? 'Tidak ada deskripsi.' }}
                                    </p>
                                </div>
                            </div>
                        </div>
```
- Arti: Dua dari tiga kolom grid diisi kotak metadata (kategori, tanggal lapor, dan tanggal selesai bila sudah ada) serta kotak uraian lengkap keluhan.
- Fungsi: `tanggal_selesai` di-cast sebagai `datetime` pada model `Keluhan`, sehingga `?->format('d M Y H:i')` langsung berjalan ketika `@if($keluhan->tanggal_selesai)` bernilai true. Baris 66 memakai `whitespace-pre-line` agar jeda baris yang ditulis penyewa di textarea tetap tampil rapi.
- Kegunaan: Menampilkan kronologi dan isi asli laporan tanpa terpotong seperti di halaman daftar.
- Manfaat & Dampak: Semua teks dirender via `{{ }}` yang aman dari XSS, cocok dengan sanitasi `strip_tags()` saat input disimpan.

#### Baris 73-93: Kolom kanan untuk foto bukti atau placeholder kosong
```blade
                        <!-- Right Side: Foto Bukti -->
                        <div class="space-y-6">
                            <h4 class="text-xs font-black text-slate-900 dark:text-slate-200 uppercase tracking-wider">
                                Foto Bukti
                            </h4>
                            @if($keluhan->foto_bukti)
                                <div class="border-4 border-black dark:border-white rounded-none overflow-hidden shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] bg-slate-50 dark:bg-slate-900/30">
                                    <a href="{{ asset('storage/' . $keluhan->foto_bukti) }}" target="_blank" rel="noopener noreferrer" title="Klik untuk memperbesar">
                                        <img src="{{ asset('storage/' . $keluhan->foto_bukti) }}" alt="Bukti Masalah" class="w-full aspect-[4/3] object-cover max-h-72 hover:scale-105 transition duration-300">
                                    </a>
                                </div>
                            @else
                                <div class="flex flex-col items-center justify-center p-8 border-4 border-dashed border-black dark:border-white rounded-none text-slate-500 dark:text-slate-400 bg-slate-50 dark:bg-slate-900/10 shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
                                    <svg class="w-8 h-8 mb-2 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                    </svg>
                                    <span class="text-xs font-black">Tidak ada foto bukti</span>
                                </div>
                            @endif
                        </div>
                    </div>
```
- Arti: Menampilkan gambar bukti kerusakan yang bisa diklik untuk dibuka ukuran penuh di tab baru; bila tidak ada foto yang diunggah, tampil kotak bergaris putus-putus dengan teks `Tidak ada foto bukti`.
- Fungsi: `asset('storage/' . $keluhan->foto_bukti)` menunjuk ke symlink `public/storage` yang terhubung ke `storage/app/public/keluhan/...`. Tautan pembungkus `<img>` memakai `target="_blank" rel="noopener noreferrer"`.
- Kegunaan: Memudahkan penyewa memastikan lampiran foto sudah tersimpan dan bisa dilihat oleh pengelola.
- Manfaat & Dampak: Jika symlink `php artisan storage:link` belum dijalankan di server produksi, gambar akan tampil pecah. Ada juga sedikit typo pada atribut `d` ikon SVG placeholder di baris 87 (`a2 2 0 00-2 2v12` yang kehilangan segmen atas `-2H6a2 2 0 00-2 2v12`), sehingga bingkai ikon gambar tampak sedikit terpotong.

#### Baris 95-136: Kotak tanggapan pengelola dan tombol kembali
```blade
                    <!-- Tanggapan Admin/Pengelola -->
                    <div class="mt-8 pt-8 border-t-4 border-black dark:border-white">
                        <h4 class="text-xs font-black text-slate-900 dark:text-slate-200 uppercase tracking-wider mb-3">
                            Tanggapan Pengelola / Admin
                        </h4>
                        @if($keluhan->tanggapan_admin)
                            <div class="p-5 bg-cyan-100 dark:bg-cyan-950 border-4 border-black dark:border-white text-black dark:text-white rounded-none shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
                                <div class="flex items-start gap-3">
                                    <span class="text-xl shrink-0">🛠</span>
                                    <div class="flex-1">
                                        <p class="text-xs font-black uppercase opacity-75 mb-1 text-black dark:text-slate-200 tracking-wide">Respon Pengelola Kost:</p>
                                        <p class="text-sm font-bold leading-relaxed text-black dark:text-slate-100">
                                            {{ $keluhan->tanggapan_admin }}
                                        </p>
                                        <p class="text-[10px] font-extrabold text-slate-600 dark:text-slate-400 mt-2 uppercase tracking-wider">
                                            Ditanggapi pada {{ $keluhan->updated_at?->format('d M Y H:i') ?? '-' }}
                                        </p>
                                    </div>
                                </div>
                            </div>
                        @else
                            <div class="p-5 bg-yellow-100 dark:bg-yellow-950/40 border-4 border-black dark:border-white text-black dark:text-white rounded-none shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff]">
                                <div class="flex items-center gap-3">
                                    <span class="text-xl shrink-0">⏳</span>
                                    <p class="text-sm font-extrabold">Keluhan belum ditanggapi oleh pengelola. Laporan Anda sedang dalam antrean.</p>
                                </div>
                            </div>
                        @endif
                    </div>

                    <!-- Footer Action -->
                    <div class="flex items-center justify-end mt-8 pt-6 border-t-4 border-black dark:border-white">
                        <a href="{{ route('penyewa.keluhan.index') }}" class="admin-btn-secondary">
                            Kembali ke Daftar
                        </a>
                    </div>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Menampilkan balasan resmi dari admin di kotak biru muda (cyan) jika sudah ada, atau kotak kuning bertuliskan laporan sedang dalam antrean jika belum, lalu ditutup tombol `Kembali ke Daftar`.
- Fungsi: `@if($keluhan->tanggapan_admin)` mencetak teks balasan dan menampilkan `$keluhan->updated_at?->format('d M Y H:i') ?? '-'` sebagai waktu tanggapan. Tombol footer menuju `route('penyewa.keluhan.index')`.
- Kegunaan: Menutup siklus komunikasi satu arah atas laporan kerusakan tanpa harus menelepon admin untuk menanyakan status.
- Manfaat & Dampak: Berbeda dari `deskripsi` di baris 66, `tanggapan_admin` di baris 106 tidak diberi kelas `whitespace-pre-line`, sehingga balasan multi-paragraf dari admin akan menyatu. Label `Ditanggapi pada` (baris 110) juga membaca `updated_at` model; jika nanti admin hanya mengubah status tanpa mengedit balasan, stempel waktu ini ikut bergeser.

**Catatan Baris Kritis**
- Baris 80-81: Foto bukti disimpan di disk `public` (`storage/app/public/keluhan`) dengan URL langsung `asset('storage/...')` tanpa pengecekan sesi; privasinya mengandalkan nama file acak hasil `store()` Laravel.
- Baris 107: Konten `tanggapan_admin` di-escape dengan `{{ }}`, aman dari XSS; pastikan otorisasi kepemilikan di `KeluhanController::show()` (`$this->authorize('view', $keluhan)`) tetap aktif agar detail keluhan tidak bocor lintas penyewa.

---

## `resources/views/penyewa/notifikasi/index.blade.php` (161 baris)

**Konteks File**
Halaman ini menampilkan log pemberitahuan resmi yang dikirim sistem ke penyewa melalui WhatsApp, email, atau sistem internal di rute `GET /penyewa/notifikasi` (`penyewa.notifikasi.index`). `App\Http\Controllers\Penyewa\NotifikasiController::index()` mengambil 10 data `LogNotifikasi` per halaman (`with(['tagihan.pembayaran'])`) dan mengisi teks `$log->pesan` yang kosong memakai `NotifikasiService::formatLogMessage()`. Modal pratinjau pesan penuh dikelola dengan Alpine.js dan payload yang disanitasi oleh `LogNotifikasi::toModalPayload()`.

### Bedah Per Baris / Blok Kode

#### Baris 1-25: Header, state modal Alpine.js, dan judul kartu
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Notifikasi Saya') }}
        </h2>
    </x-slot>

    <div class="py-12" x-data="{ 
        selectedLog: null,
        modalOpen: false,
        openDetail(log) {
            this.selectedLog = log;
            this.modalOpen = true;
        },
        closeDetail() {
            this.modalOpen = false;
        }
    }" @keydown.escape.window="closeDetail()">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card text-gray-900 dark:text-gray-100">
                <div class="mb-6 border-b-4 border-black dark:border-white pb-4">
                    <h3 class="text-lg font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">Riwayat Notifikasi Saya</h3>
                    <p class="admin-subtitle">Daftar semua pemberitahuan resmi yang dikirimkan oleh pengelola kost ke akun Anda.</p>
                </div>
```
- Arti: Membuka layout dengan judul `Notifikasi Saya` dan menginisialisasi dua state Alpine (`selectedLog` dan `modalOpen`) plus dua method pembantu (`openDetail` dan `closeDetail`), disertai shortcut tombol Escape untuk menutup modal.
- Fungsi: `@keydown.escape.window="closeDetail()"` mendengarkan penekanan tombol `Escape` di level `window`. Saat `openDetail(log)` dipanggil, objek payload disimpan ke `selectedLog` lalu `modalOpen` diubah menjadi `true`.
- Kegunaan: Memungkinkan satu elemen modal dipakai ulang untuk semua baris notifikasi di tabel tanpa harus merender 10 modal tersembunyi di DOM.
- Manfaat & Dampak: Di `layouts/app.blade.php` baris 299, fungsi global `window.toggleScrollLock()` sebenarnya sudah siap mendeteksi `[x-show="modalOpen"]`, tetapi `openDetail`/`closeDetail` di sini tidak memanggilnya (tidak ada `x-effect`). Akibatnya, di layar ponsel, latar halaman masih bisa di-scroll saat modal terbuka kecuali jendela di-resize.

#### Baris 26-98: Tabel riwayat notifikasi, tombol baca pesan, dan paginasi
```blade
                <!-- Table Container -->
                <div class="admin-table-container">
                    <table class="admin-table">
                        <thead class="admin-table-thead">
                            <tr>
                                <th scope="col" class="admin-table-th text-center">Saluran</th>
                                <th scope="col" class="admin-table-th">Jenis Pemberitahuan</th>
                                <th scope="col" class="admin-table-th text-center">Status Kirim</th>
                                <th scope="col" class="admin-table-th">Cuplikan Pesan</th>
                                <th scope="col" class="admin-table-th text-center">Tanggal Diterima</th>
                                <th scope="col" class="admin-table-th">Aksi</th>
                            </tr>
                        </thead>
                        <tbody class="admin-table-tbody">
                            @forelse($logs as $log)
                                <tr class="admin-table-tr">
                                    <!-- Saluran -->
                                    <td class="admin-table-td text-center">
                                        @if($log->channel === 'whatsapp')
                                            <span class="px-2 py-0.5 bg-emerald-100 text-emerald-800 border-2 border-emerald-800 text-[10px] font-black uppercase">WhatsApp</span>
                                        @elseif($log->channel === 'email')
                                            <span class="px-2 py-0.5 bg-sky-100 text-sky-800 border-2 border-sky-800 text-[10px] font-black uppercase">Email</span>
                                        @else
                                            <span class="px-2 py-0.5 bg-slate-100 text-slate-800 border-2 border-slate-800 text-[10px] font-black uppercase">Sistem</span>
                                        @endif
                                    </td>
                                    <!-- Event -->
                                    <td class="admin-table-td font-bold text-xs text-slate-600 dark:text-slate-300 uppercase">
                                        {{ $log->formatted_event }}
                                    </td>
                                    <!-- Status -->
                                    <td class="admin-table-td text-center">
                                        @if($log->status === 'sukses')
                                            <span class="admin-badge admin-badge-success">Diterima</span>
                                        @else
                                            <span class="admin-badge admin-badge-danger">Gagal</span>
                                        @endif
                                    </td>
                                    <!-- Pesan (Truncated) -->
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold max-w-[250px] truncate" title="{{ $log->pesan_display }}">
                                        {{ $log->pesan_display }}
                                    </td>
                                    <!-- Tanggal Kirim -->
                                    <td class="admin-table-td text-center text-xs text-slate-400 dark:text-slate-500 font-extrabold">
                                        {{ $log->formatted_created_at }}
                                    </td>
                                    <!-- Aksi -->
                                    <td class="admin-table-td">
                                        <!-- Detail Button -->
                                        <button @click="openDetail(@js($log->toModalPayload()))"
                                                type="button"
                                                class="inline-flex items-center px-2 py-1 bg-cyan-300 hover:bg-cyan-400 text-black border-2 border-black dark:border-white font-black text-xs uppercase shadow-[1.5px_1.5px_0px_0px_#000] hover:translate-y-[-1px] transition-all cursor-pointer">
                                            Baca Pesan
                                        </button>
                                    </td>
                                </tr>
                            @empty
                                <tr>
                                    <td colspan="6" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada riwayat notifikasi yang dikirimkan untuk Anda.</td>
                                </tr>
                            @endforelse
                        </tbody>
                    </table>
                </div>

                <!-- Pagination Links -->
                @if($logs instanceof \Illuminate\Pagination\LengthAwarePaginator && $logs->hasPages())
                    <div class="mt-6">
                        {{ $logs->links('vendor.pagination.neo-brutalist') }}
                    </div>
                @endif
            </div>
        </div>
```
- Arti: Merender tabel 6 kolom berisi badge saluran (WhatsApp hijau, Email biru, Sistem abu-abu), jenis event, status kirim (`Diterima` atau `Gagal`), cuplikan pesan terpotong dengan tooltip `title`, tanggal kirim, dan tombol `Baca Pesan`.
- Fungsi: Seluruh kolom teks memanfaatkan accessor `LogNotifikasi` (`formatted_event`, `pesan_display`, `formatted_created_at`). Bagian paling rapi ada di baris 75: `@click="openDetail(@js($log->toModalPayload()))"`. Direktif `@js()` mengonversi array menjadi `JSON.parse('...')` yang aman di dalam atribut HTML, sementara `toModalPayload()` hanya memilih 5 kunci (`channel`, `event`, `status`, `pesan`, `waktu`).
- Kegunaan: Memberi penyewa arsip komunikasi resmi beserta cara membaca pesan utuhnya tanpa menavigasi keluar dari halaman.
- Manfaat & Dampak: Karena `toModalPayload()` secara eksplisit menyaring kolom, field internal seperti `error_msg` (pesan galat gateway WhatsApp/SMTP) tidak pernah ikut terkirim ke DOM browser penyewa. Mengganti `@js()` dengan `{!! json_encode(...) !!}` bisa merusak atribut HTML atau membuka celah XSS bila isi pesan mengandung kutip ganda.

#### Baris 100-161: Modal detail notifikasi berbasis Alpine.js
```blade
        <!-- MODAL DETAIL NOTIFIKASI (Brutalist Style) -->
        <div x-show="modalOpen"
             x-cloak
             x-transition:enter="transition ease-out duration-200"
             x-transition:enter-start="opacity-0 scale-95"
             x-transition:enter-end="opacity-100 scale-100"
             x-transition:leave="transition ease-in duration-150"
             x-transition:leave-start="opacity-100 scale-100"
             x-transition:leave-end="opacity-0 scale-95"
             role="dialog"
             aria-modal="true"
             aria-labelledby="modal-notif-title"
             class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/60">
            
            <!-- Modal Body -->
            <div class="bg-white dark:bg-slate-900 border-4 border-black dark:border-white w-full max-w-xl p-6 shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] dark:shadow-[8px_8px_0px_0px_rgba(255,255,255,1)]"
                 @click.away="closeDetail()">
                
                <div class="flex justify-between items-start border-b-4 border-black dark:border-white pb-3 mb-4">
                    <h4 id="modal-notif-title" class="text-base font-black uppercase tracking-wider text-slate-800 dark:text-slate-100">
                        ✉️ Detail Pemberitahuan Kost
                    </h4>
                    <button @click="closeDetail()" 
                            type="button" 
                            aria-label="Tutup modal"
                            class="text-slate-400 hover:text-black dark:hover:text-white font-black text-xl cursor-pointer p-1">&times;</button>
                </div>

                <div class="space-y-4 text-xs font-bold text-slate-800 dark:text-slate-200">
                    <div class="grid grid-cols-3 gap-2 border-b border-slate-200 dark:border-slate-800 pb-2">
                        <span class="text-slate-400 uppercase font-black">Saluran & Event</span>
                        <span class="col-span-2 capitalize font-black" x-text="selectedLog ? selectedLog.channel + ' — ' + selectedLog.event : ''"></span>
                    </div>

                    <div class="grid grid-cols-3 gap-2 border-b border-slate-200 dark:border-slate-800 pb-2">
                        <span class="text-slate-400 uppercase font-black">Waktu & Status</span>
                        <span class="col-span-2 flex items-center gap-2">
                            <span :class="selectedLog && selectedLog.status === 'sukses' ? 'bg-emerald-300 text-black border border-black' : 'bg-red-400 text-white border border-black'"
                                  class="px-2 py-0.5 text-[10px] font-black uppercase" x-text="selectedLog && selectedLog.status === 'sukses' ? 'Diterima' : 'Gagal'"></span>
                            <span class="text-slate-500 font-extrabold" x-text="selectedLog ? selectedLog.waktu : ''"></span>
                        </span>
                    </div>

                    <!-- Full Message Text -->
                    <div class="flex flex-col gap-2 bg-slate-50 dark:bg-slate-950 p-4 border-2 border-black dark:border-white">
                        <span class="text-slate-400 uppercase text-[9px] font-black">Isi Pesan</span>
                        <p class="font-bold text-xs whitespace-pre-line text-slate-800 dark:text-slate-300 leading-relaxed" x-text="selectedLog ? selectedLog.pesan : ''"></p>
                    </div>
                </div>

                <!-- Modal Actions -->
                <div class="flex justify-end border-t-4 border-black dark:border-white pt-4 mt-6">
                    <button @click="closeDetail()" 
                            type="button"
                            class="px-4 py-2 border-2 border-black dark:border-white font-black text-xs uppercase hover:bg-slate-100 dark:hover:bg-slate-800 cursor-pointer">
                        Tutup
                    </button>
                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Overlay dialog di tengah layar yang muncul dengan animasi fade dan scale saat `modalOpen` bernilai true, menampilkan saluran dan event, status dan waktu kirim, isi pesan penuh yang menjaga baris baru, serta tombol tutup.
- Fungsi: Atribut aksesibilitas `role="dialog"`, `aria-modal="true"`, `aria-labelledby="modal-notif-title"`, dan `aria-label="Tutup modal"` sudah terpasang. Klik di luar kotak dialog menutup modal berkat `@click.away="closeDetail()"`. Seluruh data dinamis dirender memakai `x-text` dengan guard `selectedLog ? ... : ''` agar tidak lempar `TypeError` sebelum baris pertama diklik.
- Kegunaan: Memungkinkan penyewa membaca teks pengingat tagihan atau pengumuman panjang secara penuh tanpa memadati tabel.
- Manfaat & Dampak: Pemakaian `x-text` (bukan `x-html`) menjaga agar isi pesan yang kebetulan mengandung karakter `<` atau tag HTML tetap tampil sebagai teks biasa. Perhatikan juga saat `closeDetail()` dipanggil, `selectedLog` sengaja tidak langsung diset `null` supaya konten di dalam modal tidak mendadak kosong selama 150ms animasi penutupan berlangsung.

**Catatan Baris Kritis**
- Baris 75: `@js($log->toModalPayload())` adalah batas aman antara backend dan Alpine.js; jangan menggantinya dengan `$log` mentah agar kolom `error_msg` dan ID internal tidak bocor ke penyewa.
- Baris 131 & 146: Wajib tetap memakai `x-text`, bukan `x-html`, untuk mencegah DOM XSS dari isi pesan notifikasi.

---
## `resources/views/penyewa/tagihan/index.blade.php` (141 baris)

**Konteks File**
View ini menjadi halaman daftar seluruh tagihan sewa milik penyewa aktif di rute `GET /penyewa/tagihan` (`penyewa.tagihan.index`). `App\Http\Controllers\Penyewa\TagihanController::index()` merendernya di bawah perlindungan middleware `ensure.tenant.active`, mengirim empat angka agregat SQL (`$unpaidCount`, `$unpaidNominal`, `$paidCount`, `$paidNominal`) serta paginator `$tagihan` (10 baris per halaman). Setiap baris menautkan ke halaman `penyewa.tagihan.show` untuk melihat rincian atau melakukan pembayaran.

### Bedah Per Baris / Blok Kode

#### Baris 1-68: Header dan tiga kartu ringkasan tagihan
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Tagihan Saya') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">

            <!-- Summary Cards Section -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <!-- Card 1: Belum Lunas (bg-amber-300, baris 14-30) -->
                <div class="text-2xl font-black text-black dark:text-white tracking-tight">{{ $unpaidCount }} Tagihan</div>
                <span>Rp {{ number_format($unpaidNominal, 0, ',', '.') }}</span>

                <!-- Card 2: Tagihan Lunas (bg-emerald-300, baris 33-49) -->
                <div class="text-2xl font-black text-black dark:text-white tracking-tight">{{ $paidCount }} Tagihan</div>
                <span class="px-1.5 py-0.5 border border-black dark:border-white bg-white text-black text-[9px] uppercase font-black">Lancar</span>

                <!-- Card 3: Total Pengeluaran (bg-teal-300, baris 52-67) -->
                <div class="text-2xl font-black text-black dark:text-white tracking-tight">Rp {{ number_format($paidNominal, 0, ',', '.') }}</div>
            </div>
```
- Arti: Menampilkan judul `Tagihan Saya` diikuti tiga kartu ringkasan: jumlah tagihan belum lunas plus total nominal tunggakan, jumlah tagihan lunas, dan akumulasi total uang yang sudah dibayarkan.
- Fungsi: Keempat variabel berasal dari satu query `selectRaw()` di `TagihanController::index()` (baris 23-29) yang menjumlahkan baris `pending` dan `terlambat` sebagai belum lunas serta `lunas` sebagai terbayar. Tiap kartu membawa ikon SVG di pojok kanan atas dan efek angkat tipis saat di-hover.
- Kegunaan: Memberi penyewa ringkasan cepat berapa banyak tunggakan yang perlu segera diselesaikan dibanding total pembayaran yang sudah beres.
- Manfaat & Dampak: Badge `Lancar` di baris 46 ditulis statis (hardcode), bukan dikondisikan dengan `$unpaidCount === 0`. Jadi meski penyewa sedang menunggak 2 tagihan pada kartu pertama, kartu kedua di sebelahnya tetap melabeli status pembayaran sebagai `Lancar`.

#### Baris 70-141: Tabel riwayat tagihan sewa dan paginasi
```blade
            <!-- Table Card -->
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="mb-8 border-b-4 border-black dark:border-white pb-4">
                        <h3 class="text-lg font-black text-slate-800 dark:text-slate-100 uppercase tracking-wide">Riwayat Tagihan Sewa</h3>
                        <p class="admin-subtitle">Daftar semua tagihan sewa kamar Anda di Asri Boarding House.</p>
                    </div>

                    <div class="admin-table-container">
                        <table class="admin-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th class="admin-table-th">Order ID</th>
                                    <th class="admin-table-th">Periode</th>
                                    <th class="admin-table-th">Jatuh Tempo</th>
                                    <th class="admin-table-th text-right">Total Tagihan</th>
                                    <th class="admin-table-th">Status</th>
                                    <th class="admin-table-th">Metode</th>
                                    <th class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                @forelse ($tagihan as $item)
                                    <tr class="admin-table-tr">
                                        <td class="admin-table-td font-extrabold text-slate-800 dark:text-slate-100">
                                            #{{ $item->order_id }}
                                        </td>
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                            {{ $item->periode_formatted }}
                                        </td>
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                            {{ $item->tanggal_jatuh_tempo?->format('d M Y') ?? '-' }}
                                        </td>
                                        <td class="admin-table-td text-right font-extrabold text-slate-800 dark:text-slate-100">
                                            Rp {{ number_format($item->nominal_total, 0, ',', '.') }}
                                        </td>
                                        <td class="admin-table-td">
                                            <span class="admin-badge {{ $item->status_badge_class }}">
                                                {{ strtoupper($item->computed_status) }}
                                            </span>
                                        </td>
                                        <td class="admin-table-td text-slate-500 dark:text-slate-400 font-medium capitalize">
                                            {{ $item->metode_pembayaran ?: '-' }}
                                        </td>
                                        <td class="admin-table-td">
                                            <a href="{{ route('penyewa.tagihan.show', $item) }}" class="text-xs font-extrabold text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-300 transition duration-150 underline decoration-2">
                                                Detail / Bayar
                                            </a>
                                        </td>
                                    </tr>
                                @empty
                                    <tr>
                                        <td colspan="7" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic font-bold">
                                            Tidak ada data tagihan.
                                        </td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>
                    @if(method_exists($tagihan, 'hasPages') && $tagihan->hasPages())
                        <div class="mt-6">
                            {{ $tagihan->links('vendor.pagination.neo-brutalist') }}
                        </div>
                    @endif
                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Menampilkan tabel 7 kolom berisi seluruh tagihan milik penyewa urut dari yang terbaru, ditambah baris kosong saat belum ada data dan navigasi halaman Neo-Brutalist di bawahnya.
- Fungsi: Baris 100 memanggil accessor `$item->periode_formatted` (`sprintf('%02d/%d', ...)` di `Tagihan.php`). Baris 109-110 memasangkan `$item->status_badge_class` dengan `strtoupper($item->computed_status)` sehingga warna badge dan teksnya selalu sejalan. Di baris 132, pengecekan paginator memakai `method_exists($tagihan, 'hasPages')` alih-alih `instanceof LengthAwarePaginator`.
- Kegunaan: Menjadi pintu utama menuju halaman detail dan pembayaran setiap invoice sewa bulanan.
- Manfaat & Dampak: Pendekatan `computed_status` di sini jauh lebih konsisten ketimbang `dashboard.blade.php` dan `riwayat-pembayaran.blade.php`; saat jatuh tempo lewat sebelum cron jalan, warna badge berubah merah dan teksnya ikut berubah menjadi `TERLAMBAT`. Halaman ini juga menjadi tujuan redirect `onSuccess` setelah transaksi Midtrans berhasil di `tagihan/show.blade.php` (baris 211).

**Catatan Baris Kritis**
- File ini murni daftar baca-saja tanpa form atau query sensitif di dalam template; satu-satunya catatan kecil ada di baris 46 (`Lancar` yang ditulis hardcode meski `$unpaidCount > 0`) dan baris 132 yang gaya pengecekan paginatornya (`method_exists`) sedikit berbeda dari view lain (`instanceof LengthAwarePaginator`).

---

## `resources/views/penyewa/tagihan/show.blade.php` (289 baris)

**Konteks File**
View ini menampilkan rincian satu invoice lengkap beserta pilihan pembayaran online Midtrans Snap maupun transfer manual di rute `GET /penyewa/tagihan/{tagihan}` (`penyewa.tagihan.show`). `TagihanController::show()` memeriksa `$this->authorize('view', $tagihan)` (`TagihanPolicy`) lalu memuat relasi `['penyewa.kamar', 'pembayaran']` sebelum merendernya. Data rekening bank dan nomor WhatsApp konfirmasi dibaca dari `App\Models\Setting`, tombol bayar online menembak `POST /penyewa/pembayaran/{tagihan}/token` (`penyewa.pembayaran.token`), dan tombol cetak nota PDF mengarah ke `penyewa.nota.cetak` ketika tagihan sudah lunas.

### Bedah Per Baris / Blok Kode

#### Baris 1-27: Header dan banner flash session sukses atau error
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Detail Tagihan') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8 space-y-6">
            @if(session('success'))
                <div class="p-4 bg-emerald-400 dark:bg-emerald-800 border-4 border-black dark:border-white text-black dark:text-white font-extrabold shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                    <div class="flex items-center">
                        <span class="mr-2">✅</span>
                        <span class="font-bold text-sm">{{ session('success') }}</span>
                    </div>
                </div>
            @endif

            @if(session('error'))
                <div class="p-4 bg-red-400 dark:bg-red-800 border-4 border-black dark:border-white text-black dark:text-white font-extrabold shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                    <div class="flex items-center">
                        <span class="mr-2">❌</span>
                        <span class="font-bold text-sm">{{ session('error') }}</span>
                    </div>
                </div>
            @endif
```
- Arti: Membuka layout dengan wadah `max-w-4xl` dan menaruh dua kotak alert inline di atas kartu tagihan untuk menampilkan pesan flash `success` (hijau) atau `error` (merah) dari session.
- Fungsi: Mengecek `session('success')` dan `session('error')` secara terpisah dan mencetak nilainya memakai `{{ }}`.
- Kegunaan: Menampilkan hasil redirect dari aksi server, misalnya konfirmasi pembayaran atau error otorisasi cetak nota.
- Manfaat & Dampak: Berbeda dari `keluhan/index.blade.php` yang memakai `<x-toast />`, halaman ini memilih alert inline permanen sehingga pesan tidak keburu hilang saat penyewa sedang membaca rincian angka tagihan.

#### Baris 28-62: Kepala kartu tagihan dan kolom informasi kamar beserta tanggal
```blade
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100 space-y-6">
                    <div class="border-b-4 border-black dark:border-white pb-6 flex flex-wrap justify-between items-center gap-4">
                        <div>
                            <h3 class="text-lg font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">Tagihan #{{ $tagihan->order_id }}</h3>
                            <p class="admin-subtitle">Periode: {{ $tagihan->periode_formatted }}</p>
                        </div>
                        <div>
                            <span class="admin-badge {{ $tagihan->status_badge_class }} text-sm py-1.5 px-4 font-black">
                                {{ strtoupper($tagihan->computed_status) }}
                            </span>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                        <div class="lg:col-span-5 space-y-4">
                            <div>
                                <span class="admin-label">Kamar</span>
                                <span class="text-sm font-black text-slate-900 dark:text-slate-100 uppercase tracking-wide">
                                    Kamar {{ $tagihan->penyewa?->kamar?->nomor_kamar ?? '-' }} (Lantai {{ $tagihan->penyewa?->kamar?->lantai ?? '-' }})
                                </span>
                            </div>
                            <div>
                                <span class="admin-label">Tanggal Tagihan</span>
                                <span class="text-sm font-extrabold text-slate-800 dark:text-slate-200">
                                    {{ $tagihan->tanggal_tagihan?->format('d M Y') ?? '-' }}
                                </span>
                            </div>
                            <div>
                                <span class="admin-label">Jatuh Tempo</span>
                                <span class="text-sm font-extrabold text-slate-800 dark:text-slate-200">
                                    {{ $tagihan->tanggal_jatuh_tempo?->format('d M Y') ?? '-' }}
                                </span>
                            </div>
                        </div>
```
- Arti: Menampilkan kode order, periode tagihan, badge status di bagian atas kartu, lalu kolom kiri (5 dari 12 bagian grid) untuk nomor kamar beserta lantainya, tanggal terbit tagihan, dan tanggal jatuh tempo.
- Fungsi: Status badge memakai pasangan `status_badge_class` dan `computed_status` yang konsisten. Baris 47 memakai rantai null-safe ganda `$tagihan->penyewa?->kamar?->nomor_kamar ?? '-'` sehingga tetap aman meski record penyewa sudah di-soft-delete (`Penyewa::withTrashed()`) atau relasi kamar kosong.
- Kegunaan: Memberi konteks identitas invoice sebelum penyewa memeriksa komponen biaya.
- Manfaat & Dampak: Semua kolom tanggal (`tanggal_tagihan` dan `tanggal_jatuh_tempo`) ikut dilindungi `?->format(...) ?? '-'`, menghindari fatal error jika ada baris data lama tanpa tanggal.

#### Baris 64-93: Kotak rincian nominal pembayaran dan blok keterangan opsional
```blade
                        <div class="lg:col-span-7 space-y-4 bg-yellow-100 dark:bg-yellow-950/40 p-5 border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] text-black dark:text-white transition-all duration-200 hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_#000000] dark:hover:shadow-[6px_6px_0px_0px_#ffffff]">
                            <h4 class="font-black text-xs uppercase tracking-wider text-black dark:text-slate-200 mb-2">Rincian Pembayaran</h4>
                            <div class="flex justify-between text-xs font-bold uppercase tracking-wide">
                                <span>Harga Pokok Sewa</span>
                                <span>Rp {{ number_format($tagihan->nominal_pokok_display, 0, ',', '.') }}</span>
                            </div>
                            @if($tagihan->nominal_deposit > 0)
                                <div class="flex justify-between text-xs font-bold uppercase tracking-wide">
                                    <span>Uang Deposit Jaminan Kamar</span>
                                    <span>Rp {{ number_format($tagihan->nominal_deposit, 0, ',', '.') }}</span>
                                </div>
                            @endif
                            @if($tagihan->nominal_denda > 0)
                                <div class="flex justify-between text-xs font-bold text-red-600 dark:text-red-400 mt-1 uppercase tracking-wide">
                                    <span>Denda Keterlambatan</span>
                                    <span>Rp {{ number_format($tagihan->nominal_denda, 0, ',', '.') }}</span>
                                </div>
                            @endif
                            <div class="border-t-2 border-black dark:border-white my-3 pt-3 flex justify-between text-base font-black uppercase tracking-wide">
                                <span>Total Harus Dibayar</span>
                                <span class="text-blue-600 dark:text-blue-400">Rp {{ number_format($tagihan->nominal_total, 0, ',', '.') }}</span>
                            </div>
                        </div>
                    </div>

                    @if($tagihan->keterangan)
                        <div class="bg-cyan-100 dark:bg-cyan-950/40 border-2 border-black dark:border-white p-4 text-xs font-bold text-slate-900 dark:text-slate-100 shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">
                            <strong class="uppercase tracking-wide font-black block mb-1">Keterangan:</strong> {{ $tagihan->keterangan }}
                        </div>
                    @endif
```
- Arti: Kolom kanan (7 dari 12 bagian) memecah tagihan menjadi harga pokok sewa, baris deposit opsional, baris denda keterlambatan berwarna merah opsional, dan total akhir yang harus dibayar. Di bawah grid tampil kotak cyan untuk catatan `keterangan` bila tidak kosong.
- Fungsi: Baris 68 membaca `$tagihan->nominal_pokok_display` (`Tagihan.php` baris 62-69), bukan `nominal_pokok` mentah, supaya invoice historis `Full Payment` multi-bulan menampilkan total sewa yang akurat tanpa mengira selisihnya sebagai deposit. Baris 70 membaca accessor `$tagihan->nominal_deposit` yang otomatis mengembalikan `0` untuk invoice `Full Payment`.
- Kegunaan: Memberi transparansi penuh komponen biaya sebelum penyewa menekan tombol bayar.
- Manfaat & Dampak: Menggunakan `nominal_pokok_display` dan `nominal_deposit` mencegah penyewa kaget melihat "uang deposit" palsu pada tagihan pelunasan multi-bulan dari reservasi online. Jika diganti kembali ke `nominal_pokok`, angka rincian bisa tidak cocok dengan `nominal_total`.

#### Baris 95-147: Pilihan metode pembayaran (Midtrans Snap dan transfer manual / WA)
```blade
                    @if($tagihan->can_be_paid)
                        <div class="border-t-4 border-black dark:border-white pt-8 mt-6">
                            <h4 class="font-black text-slate-900 dark:text-slate-100 mb-4 uppercase tracking-wider text-xs">Pilih Metode Pembayaran</h4>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <!-- Pilihan 1: Bayar Online (Instan & Otomatis) -->
                                <div class="bg-blue-100 dark:bg-blue-950/40 border-4 border-black dark:border-white p-5 shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)] flex flex-col justify-between transition-all duration-200 hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[6px_6px_0px_0px_rgba(255,255,255,1)]">
                                    <div>
                                        <div class="flex items-center gap-2 mb-3">
                                            <span class="text-lg">💳</span>
                                            <h5 class="font-black text-slate-900 dark:text-slate-100 text-xs uppercase tracking-wide">Pembayaran Online Otomatis</h5>
                                        </div>
                                        <p class="text-[11px] font-bold text-slate-800 dark:text-slate-200 leading-relaxed mb-4">
                                            Bayar instan via <strong>Midtrans Snap</strong>. Mendukung Transfer Bank Virtual Account (BCA, Mandiri, BNI, BRI), QRIS (GoPay, OVO, ShopeePay), dan Kartu Kredit. Pembayaran Anda akan otomatis terverifikasi tanpa perlu kirim bukti transfer.
                                        </p>
                                    </div>
                                    <button id="btn-bayar" onclick="window.mulaiBayarOnline(this)" class="admin-btn-primary w-full mt-2 justify-center py-2.5 text-center font-black">
                                        Bayar Online Sekarang
                                    </button>
                                </div>

                                <!-- Pilihan 2: Transfer Manual / Tunai -->
                                <div class="bg-white dark:bg-slate-900 border-4 border-black dark:border-white p-5 shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)] flex flex-col justify-between transition-all duration-200 hover:translate-x-[-2px] hover:translate-y-[-2px] hover:shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[6px_6px_0px_0px_rgba(255,255,255,1)]">
                                    <div>
                                        <div class="flex items-center gap-2 mb-3">
                                            <span class="text-lg">💵</span>
                                            <h5 class="font-black text-slate-900 dark:text-slate-100 text-xs uppercase tracking-wide">Transfer Manual / Cash</h5>
                                        </div>
                                        <p class="text-[11px] font-bold text-slate-800 dark:text-slate-200 leading-relaxed mb-3">
                                            Lakukan transfer bank secara manual atau bayar tunai secara langsung ke pengelola kost:
                                        </p>
                                        <div class="bg-slate-100 dark:bg-slate-800 p-3 border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_#000000] dark:shadow-[2px_2px_0px_0px_#ffffff] mb-4 space-y-1.5 text-xs font-bold text-slate-800 dark:text-slate-200">
                                            <div class="flex justify-between items-center">
                                                <span>{{ \App\Models\Setting::get('bank_name', 'Bank Mandiri') }}</span>
                                                <div class="flex items-center gap-2">
                                                    <span id="norek" class="font-black text-black dark:text-white">{{ \App\Models\Setting::get('bank_account_number', '123-456-7890') }}</span>
                                                    <button id="btn-copy" type="button" class="text-[9px] px-2 py-0.5 border border-black dark:border-white bg-slate-200 dark:bg-slate-700 hover:bg-slate-300 dark:hover:bg-slate-600 font-extrabold uppercase transition-all duration-100 shadow-[1px_1px_0px_0px_#000000] dark:shadow-[1px_1px_0px_0px_#ffffff] active:translate-x-[1px] active:translate-y-[1px] active:shadow-none">
                                                        Salin
                                                    </button>
                                                </div>
                                            </div>
                                            <div class="flex justify-between">
                                                <span>Atas Nama</span>
                                                <span class="font-black text-black dark:text-white">{{ \App\Models\Setting::get('bank_account_owner', 'Asri Boarding House') }}</span>
                                            </div>
                                        </div>
                                    </div>
                                    <a href="https://wa.me/{{ \App\Models\Setting::formatWhatsapp(\App\Models\Setting::get('contact_whatsapp', config('services.wa_owner', ''))) }}?text={{ rawurlencode($tagihan->wa_confirmation_message) }}" target="_blank" rel="noopener noreferrer" class="admin-btn-success w-full mt-2 text-center justify-center py-2.5 font-black">
                                        💬 Kirim Bukti Ke WhatsApp
                                    </a>
                                </div>
                            </div>
                        </div>
                    @endif
```
- Arti: Hanya muncul saat `$tagihan->can_be_paid` bernilai true (`computed_status` adalah `pending`, `terlambat`, atau `gagal`). Menampilkan dua kartu berdampingan: pembayaran online Midtrans Snap di kiri dengan tombol `#btn-bayar`, serta transfer manual/tunai di kanan lengkap dengan info rekening, tombol `#btn-copy`, dan tautan kirim bukti ke WhatsApp.
- Fungsi:
  - Tombol `#btn-bayar` (baris 110) memakai atribut inline `onclick="window.mulaiBayarOnline(this)"`, berbeda dari `dashboard.blade.php` yang memasang `addEventListener` di dalam IIFE.
  - Info rekening (`bank_name`, `bank_account_number`, `bank_account_owner`) ditarik lewat `Setting::get()` (ter-cache 24 jam) dengan nilai fallback masing-masing `'Bank Mandiri'`, `'123-456-7890'`, dan `'Asri Boarding House'`.
  - Tautan WhatsApp (baris 141) menggabungkan `Setting::formatWhatsapp(...)` dan `rawurlencode($tagihan->wa_confirmation_message)` sehingga pesan konfirmasi otomatis berisi Order ID, periode, dan total tagihan.
- Kegunaan: Memberi fleksibilitas dua jalur pelunasan (otomatis via gateway atau manual dikonfirmasi admin) tanpa membebani invoice yang sudah lunas atau kedaluwarsa.
- Manfaat & Dampak: Ada dua potensi gangguan jika konfigurasi produksi lupa diisi. Pertama, jika `bank_account_number` kosong, penyewa akan melihat nomor contoh `'123-456-7890'`. Kedua, jika `contact_whatsapp` dan `services.wa_owner` sama-sama kosong `''`, `Setting::formatWhatsapp('')` mengembalikan `'62'` sehingga tombol mengarah ke `https://wa.me/62`. Untuk `rawurlencode()`, fungsinya tepat karena meng-encode spasi menjadi `%20` (bukan `+`), sesuai format API `wa.me`.

#### Baris 149-163: Tombol kembali dan tautan cetak nota PDF saat lunas
```blade
                    <div class="pt-6 border-t-4 border-black dark:border-white flex flex-wrap gap-4 items-center justify-end">
                        <a href="{{ route('penyewa.tagihan.index') }}" class="admin-btn-secondary">
                            Kembali
                        </a>

                        @if($tagihan->computed_status === 'lunas' && $tagihan->pembayaran_terkonfirmasi)
                            <a href="{{ route('penyewa.nota.cetak', $tagihan->pembayaran_terkonfirmasi->id) }}" target="_blank" class="admin-btn-success">
                                📄 Cetak / Unduh Nota Pembayaran (PDF)
                            </a>
                        @endif
                    </div>
                </div>
            </div>
        </div>
    </div>
```
- Arti: Baris aksi penutup kartu yang selalu menampilkan tombol `Kembali` ke daftar tagihan, ditambah tombol hijau `Cetak / Unduh Nota Pembayaran (PDF)` khusus ketika tagihan sudah lunas dan memiliki record pembayaran terkonfirmasi.
- Fungsi: Mengecek `$tagihan->computed_status === 'lunas'` sekaligus accessor `$tagihan->pembayaran_terkonfirmasi` (tidak memicu N+1 karena `TagihanController::show()` sudah memanggil `$tagihan->load(['penyewa.kamar', 'pembayaran'])`). Route `penyewa.nota.cetak` memanggil `TagihanController::cetakNota()` yang merender PDF di sisi klien memakai `html2pdf.js`.
- Kegunaan: Memungkinkan penyewa mengunduh kuitansi resmi begitu transaksi selesai.
- Manfaat & Dampak: Seperti di `dashboard.blade.php` baris 252, tautan `target="_blank"` di baris 155 belum menambahkan `rel="noopener noreferrer"`.

#### Baris 166-233: Skrip Midtrans Snap dan handler `window.mulaiBayarOnline()`
```blade
@push('scripts')
    @if($tagihan->can_be_paid)
        <script src="{{ config('midtrans.snap_url') }}" data-client-key="{{ config('midtrans.client_key') }}"></script>
        <script>
            window.isProcessingPayment = false;
            
            window.mulaiBayarOnline = async function(btn) {
                if (window.isProcessingPayment) return;
                window.isProcessingPayment = true;
                
                const originalText = btn.textContent;
                btn.disabled = true;
                btn.textContent = 'Memproses...';
                
                try {
                    const response = await fetch('{{ route("penyewa.pembayaran.token", $tagihan) }}', {
                        method: 'POST',
                        headers: {
                            'X-CSRF-TOKEN': '{{ csrf_token() }}',
                            'Content-Type': 'application/json',
                            'Accept': 'application/json'
                        }
                    });
                    
                    if (!response.ok) {
                        let errMsg = 'Gagal menghubungi server (HTTP ' + response.status + ').';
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
                    
                    if (typeof window.snap === 'undefined') {
                        throw new Error('Midtrans Snap tidak termuat. Periksa koneksi internet atau matikan AdBlock Anda.');
                    }
                    
                    window.snap.pay(data.snap_token, {
                        onSuccess: function() {
                            window.location.href = '{{ route("penyewa.tagihan.index") }}';
                        },
                        onPending: function() {
                            window.location.reload();
                        },
                        onError: function(result) {
                            if (typeof window.showToast === 'function') window.showToast('Pembayaran gagal: ' + (result.status_message || 'Silakan coba lagi.'), 'error');
                            window.location.reload();
                        },
                        onClose: function() {
                            window.isProcessingPayment = false;
                            btn.disabled = false;
                            btn.textContent = originalText;
                        }
                    });
                } catch (error) {
                    alert('Terjadi kesalahan: ' + error.message);
                    window.isProcessingPayment = false;
                    btn.disabled = false;
                    btn.textContent = originalText;
                }
            };
        </script>
```
- Arti: Dimasukkan ke `@stack('scripts')` di akhir `<body>` dan hanya dirender bila tagihan masih bisa dibayar. Bagian ini memuat `snap.js` dari Midtrans lalu mendefinisikan fungsi global `window.mulaiBayarOnline(btn)` untuk meminta token Snap dan membuka modal pembayaran.
- Fungsi:
  1. Baris 170-178 mengaktifkan kunci `window.isProcessingPayment`, menyimpan `originalText`, menonaktifkan tombol, dan mengganti label menjadi `'Memproses...'` untuk mencegah double submit.
  2. Baris 181-188 mengirim `POST` ke `penyewa.pembayaran.token` (dibatasi `throttle:15,1`) beserta header `X-CSRF-TOKEN`, `Content-Type`, dan `Accept: application/json`.
  3. Baris 190-203 mengecek `!response.ok` (menyertakan kode HTTP di pesan fallback dan mencoba membaca `errData.message` JSON) serta memastikan `data.snap_token` ada.
  4. Baris 205-207 mengecek `typeof window.snap === 'undefined'` dan melempar pesan ramah jika skrip Midtrans diblokir AdBlock atau gagal dimuat.
  5. Baris 209-225 membuka `window.snap.pay(data.snap_token, ...)`: `onSuccess` mengarahkan ke `penyewa.tagihan.index`, `onPending` me-reload halaman, `onError` memanggil `window.showToast` lalu langsung me-reload, dan `onClose` mengembalikan tombol serta flag `isProcessingPayment` ke kondisi semula.
  6. Baris 226-231 menangkap seluruh error di blok `catch`, menampilkannya lewat `alert()`, dan mereset tombol.
- Kegunaan: Menjalankan alur checkout Midtrans Snap secara aman tanpa menanam Server Key di sisi klien (hanya `client_key` publik yang muncul di atribut `data-client-key`).
- Manfaat & Dampak: Dibanding `dashboard.blade.php`, implementasi di sini lebih matang karena sudah masuk `@push('scripts')`, menyertakan status HTTP di error fallback, dan mengecek `typeof window.snap === 'undefined'`. Namun masih ada dua ketidakkonsistenan kecil: blok `catch` memakai `alert()` bawaan browser sementara `onError` memakai `window.showToast()`, dan sama seperti di dashboard, `onError` langsung memanggil `window.location.reload()` tanpa jeda setelah `showToast()` sehingga pesan gagal hampir tidak sempat terbaca. Karena `window.mulaiBayarOnline` dipasang di `onclick` inline (baris 110), mengetikkan Content-Security-Policy ketat tanpa `unsafe-inline` di masa depan juga perlu mengubahnya ke `addEventListener`.

#### Baris 235-289: Skrip IIFE salin nomor rekening dengan fallback `execCommand`
```blade
        <script>
            (function() {


                const btnCopy = document.getElementById('btn-copy');
                const norekElem = document.getElementById('norek');

                if (btnCopy && norekElem) {
                    btnCopy.addEventListener('click', function() {
                        const norek = norekElem.innerText.trim();
                        const oldText = btnCopy.textContent;

                        const updateButtonState = () => {
                            btnCopy.textContent = 'Tersalin! ✓';
                            btnCopy.classList.remove('bg-slate-200', 'dark:bg-slate-700');
                            btnCopy.classList.add('bg-emerald-300', 'dark:bg-emerald-700', 'text-black');
                            
                            setTimeout(() => {
                                btnCopy.textContent = oldText;
                                btnCopy.classList.remove('bg-emerald-300', 'dark:bg-emerald-700', 'text-black');
                                btnCopy.classList.add('bg-slate-200', 'dark:bg-slate-700');
                            }, 2000);
                        };

                        if (navigator.clipboard && navigator.clipboard.writeText) {
                            navigator.clipboard.writeText(norek).then(updateButtonState).catch(() => {
                                fallbackCopy(norek, updateButtonState);
                            });
                        } else {
                            fallbackCopy(norek, updateButtonState);
                        }
                    });
                }

                function fallbackCopy(text, callback) {
                    const textArea = document.createElement("textarea");
                    textArea.value = text;
                    textArea.style.position = "fixed";
                    document.body.appendChild(textArea);
                    textArea.focus();
                    textArea.select();
                    try {
                        document.execCommand('copy');
                        callback();
                    } catch (err) {
                        console.error('Fallback copy failed: ', err);
                    }
                    document.body.removeChild(textArea);
                }
            })();
        </script>
    @endif
@endpush
</x-app-layout>
```
- Arti: Fungsi IIFE kedua di dalam `@if($tagihan->can_be_paid)` yang menangani aksi klik tombol `#btn-copy` untuk menyalin isi teks `#norek` ke clipboard, lalu mengubah tampilan tombol menjadi hijau bertuliskan `Tersalin! ✓` selama 2 detik.
- Fungsi: Pertama, skrip mencoba API modern `navigator.clipboard.writeText(norek)`. Jika browser tidak mendukungnya atau halaman berjalan di HTTP non-localhost (konteks tidak aman) sehingga promise ditolak, skrip jatuh ke `fallbackCopy()` yang membuat `<textarea>` sementara dengan `position: fixed`, memfokuskannya, memilih teks, mengeksekusi `document.execCommand('copy')`, lalu segera menghapus elemen tersebut dari DOM.
- Kegunaan: Memperkecil risiko salah ketik nomor rekening saat penyewa memilih jalur transfer manual lewat mobile banking.
- Manfaat & Dampak: Menggunakan `position: fixed` pada `<textarea>` sementara mencegah halaman melompat ke bagian paling bawah saat `.focus()` dipanggil. Jika penyewa mengklik `#btn-copy` berkali-kali dalam rentang 2 detik, `oldText` pada klik kedua akan menangkap `'Tersalin! ✓'` sehingga teks tombol tidak lagi kembali ke `'Salin'` (mudah dihindari dengan menyimpan `const oldText = btnCopy.textContent` di luar listener klik).

**Catatan Baris Kritis**
- Baris 68 & 70: Wajib mempertahankan accessor `nominal_pokok_display` dan `nominal_deposit` agar invoice `Full Payment` multi-bulan tidak menampilkan deposit palsu.
- Baris 110 & 172: Pengikatan `onclick="window.mulaiBayarOnline(this)"` bergantung pada fungsi global di `@push('scripts')`; jika nama fungsi berubah atau skrip gagal dimuat sebelum klik, tombol bayar menghasilkan `TypeError` tanpa umpan balik ke pengguna.
- Baris 129 & 141: Fallback nomor rekening `'123-456-7890'` dan `config('services.wa_owner', '')` (yang jika kosong diubah `Setting::formatWhatsapp('')` menjadi `'62'`) wajib terisi dengan data asli di pengaturan admin atau `.env` sebelum tayang ke penyewa.
- Baris 155: Tautan `Nota PDF` dengan `target="_blank"` belum menyertakan `rel="noopener noreferrer"`.
- Baris 216-230: `onError` langsung memanggil `window.location.reload()` tepat setelah `window.showToast()` sehingga pesan gagal hanya berkedip sesaat, dan blok `catch` masih memakai `alert()` alih-alih `window.showToast()`.
