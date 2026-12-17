[Kembali ke indeks master resources/](../kode-resources.md)

# Klaster 08: Views admin operasional (dashboard, kalender, kamar, fasilitas, penyewa, reservasi)

Dokumen ini membedah 17 file Blade di bawah `resources/views/admin/` yang dipakai pengelola kos setiap hari untuk memantau okupansi, mengatur jadwal, mengelola kamar beserta fasilitasnya, mencatat penyewa sampai proses checkout, serta memverifikasi reservasi masuk. Seluruh halaman di klaster ini dibungkus komponen layout `<x-app-layout>` (`resources/views/layouts/app.blade.php`) dan menggunakan gaya neo-brutalist dengan garis tepi tebal hitam/putih serta bayangan keras. Dua temuan langsung yang muncul saat membaca kode aslinya: halaman kalender (`calendar/index.blade.php`) tidak memakai library FullCalendar melainkan grid 42 sel buatan sendiri berbasis Alpine.js, dan di modul penyewa belum ada tombol atau form Blade untuk memanggil fitur perpanjangan manual (`PenyewaController::perpanjang`) yang sudah tersedia di backend.

---

## `resources/views/admin/dashboard.blade.php` (458 baris)

**Konteks File**
Halaman utama portal admin yang dikembalikan oleh `App\Http\Controllers\Admin\DashboardController::index()` lewat `return view('admin.dashboard', $metrics)`. File ini merangkum metrik kamar, arus kas bulan berjalan, tagihan menunggak, reservasi masuk, dan klik WhatsApp, lalu menampilkan dua grafik berbasis Chart.js serta tabel paginasi tagihan terbaru. Skrip inisialisasi grafiknya disuntikkan ke stack `@stack('scripts')` milik `resources/views/layouts/app.blade.php`.

### Bedah Per Baris / Blok Kode

#### Baris 1-10: Pembungkus layout, slot header, dan container utama
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Dashboard Admin') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
```
- Arti: Memakai kerangka halaman aplikasi utama, mengisi slot judul atas dengan teks "Dashboard Admin", lalu membuka wadah konten selebar maksimal `max-w-7xl` dengan jarak vertikal antar blok `space-y-6`.
- Fungsi: Blade merender sidebar, topbar, dan tag `<head>` dari komponen `AppLayout`, kemudian menempatkan `<h2>` ke bagian header topbar dan menaruh isi dashboard di dalam `$slot` dengan fungsi translasi `__()`.
- Kegunaan: Menjaga tampilan halaman admin tetap seragam dengan modul lain tanpa mengulang markup HTML navigasi dan pemuatan aset Vite.
- Manfaat & Dampak: Kalau `<x-app-layout>` dilepas, halaman kehilangan CSS, Alpine.js, navigasi, dan wadah `@stack('scripts')` sehingga seluruh Chart.js di bagian bawah tidak pernah dieksekusi.

#### Baris 11-50: Kartu ringkasan 1 (Total Kamar) dan kartu 2 (Kamar Tersedia)
```blade
            <!-- Summary Cards Section -->
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 xl:grid-cols-4 gap-6">
                <!-- Card 1: Total Kamar -->
                <div data-testid="stat-total-kamar" class="bg-cyan-300 dark:bg-cyan-950 p-5 rounded-none border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] ...">
                    ...
                    <div class="text-3xl font-black text-black dark:text-white">{{ $totalKamar }} Unit</div>
                    <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-cyan-200 font-extrabold">
                        <span>{{ $kamarTerisi }} Terisi</span>
                        <span class="px-1.5 py-0.5 border border-black dark:border-white bg-white dark:bg-slate-800 text-black dark:text-white font-black">{{ $occupancyRate }}% Hunian</span>
                    </div>
                </div>

                <!-- Card 2: Kamar Tersedia -->
                <div data-testid="stat-kamar-tersedia" class="bg-emerald-300 dark:bg-emerald-950 p-5 ...">
                    ...
                    <div class="text-3xl font-black text-black dark:text-white">{{ $kamarTersedia }} Unit</div>
                    <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-emerald-200 font-extrabold">
                        <span class="text-black dark:text-emerald-100 font-black">Siap disewakan</span>
                        <span>{{ $kamarMaintenance }} Maintenance</span>
                    </div>
                </div>
```
- Arti: Membuka grid responsif dari 1 kolom di ponsel hingga 4 kolom di layar `xl`, lalu menampilkan dua kartu inventaris kamar berwarna cyan dan emerald lengkap dengan ikon SVG inline.
- Fungsi: Blade meng-escape dan mencetak lima variabel numerik dari `$metrics` (`$totalKamar`, `$kamarTerisi`, `$occupancyRate`, `$kamarTersedia`, `$kamarMaintenance`). Setiap kartu punya atribut `data-testid` agar selector pengujian otomatis tidak rapuh terhadap perubahan kelas CSS.
- Kegunaan: Memberi gambaran cepat jumlah kamar yang ada, berapa persen yang sedang terisi, berapa yang siap ditawarkan, dan berapa yang sedang diperbaiki.
- Manfaat & Dampak: Tidak ada operator `?? 0` pada variabel di kedua kartu ini, jadi jika `DashboardController` lupa mengirim salah satu kunci di array `$metrics`, Laravel langsung melempar `Undefined variable` saat halaman dibuka.

#### Baris 51-106: Kartu ringkasan 3 sampai 5 (Pemasukan, Pengeluaran, Keuntungan Bersih)
```blade
                <!-- Card 3: Total Pemasukan -->
                <div data-testid="stat-pemasukan" class="bg-yellow-300 dark:bg-yellow-950 p-5 ...">
                    ...
                    <div class="text-xl font-black text-black dark:text-white leading-none">Rp {{ number_format($totalPemasukan, 0, ',', '.') }}</div>
                    ...
                </div>

                <!-- Card 4: Total Pengeluaran -->
                <div data-testid="stat-pengeluaran" class="bg-rose-300 dark:bg-rose-950 p-5 ...">
                    ...
                    <div class="text-xl font-black text-black dark:text-white leading-none">Rp {{ number_format($totalPengeluaran, 0, ',', '.') }}</div>
                    ...
                </div>

                <!-- Card 5: Keuntungan Bersih -->
                <div data-testid="stat-keuntungan-bersih" class="bg-violet-300 dark:bg-violet-950 p-5 ...">
                    ...
                    <div class="text-xl font-black text-black dark:text-white leading-none">Rp {{ number_format($keuntunganBersih, 0, ',', '.') }}</div>
                    ...
                </div>
```
- Arti: Tiga kartu finansial berurutan (kuning, rose, violet) yang menampilkan total pemasukan, total pengeluaran, dan laba bersih bulan berjalan.
- Fungsi: Fungsi PHP `number_format($nilai, 0, ',', '.')` memformat angka mentah menjadi format rupiah Indonesia tanpa angka desimal, memakai titik sebagai pemisah ribuan. Ukuran huruf diturunkan ke `text-xl` (dibanding `text-3xl` pada kartu unit) supaya nominal jutaan hingga puluhan juta tetap muat satu baris.
- Kegunaan: Memudahkan pemilik kos mengecek kondisi kas bulan aktif langsung setelah login tanpa membuka menu laporan keuangan.
- Manfaat & Dampak: Memakai `number_format` di view menjaga controller tetap mengirim angka murni yang mudah diuji. Jika suatu saat `$keuntunganBersih` bernilai negatif, tanda minus akan muncul di antara `Rp ` dan angka, dan jika nilainya `null`, PHP 8.1+ akan memicu peringatan deprecated saat masuk ke `number_format`.

#### Baris 108-139: Kartu ringkasan 6 (Tagihan Belum Lunas dan breakdown keterlambatan)
```blade
                <!-- Card 6: Tagihan Belum Lunas -->
                <div data-testid="stat-tagihan-belum-lunas" class="bg-orange-300 dark:bg-orange-950 p-5 ...">
                    ...
                    <div class="mt-3">
                        <div class="text-2xl font-black text-black dark:text-white leading-none">{{ $tagihanBelumLunas }} Tagihan</div>
                        <div class="mt-3 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-orange-100 grid grid-cols-2 gap-1.5 font-extrabold">
                            <div class="flex items-center justify-between bg-white/40 dark:bg-black/20 px-1.5 py-0.5 border border-black dark:border-white">
                                <span>Pending:</span>
                                <span class="text-black dark:text-white font-black">{{ $breakdownTerlambat['pending'] ?? 0 }}</span>
                            </div>
                            <div class="flex items-center justify-between bg-white/40 dark:bg-black/20 px-1.5 py-0.5 border border-black dark:border-white">
                                <span>L1 (1B):</span>
                                <span class="text-black dark:text-white font-black">{{ $breakdownTerlambat['1_bulan'] ?? 0 }}</span>
                            </div>
                            <div class="flex items-center justify-between bg-white/40 dark:bg-black/20 px-1.5 py-0.5 border border-black dark:border-white">
                                <span>L2 (2B):</span>
                                <span class="text-black dark:text-white font-black">{{ $breakdownTerlambat['2_bulan'] ?? 0 }}</span>
                            </div>
                            <div class="flex items-center justify-between bg-white/40 dark:bg-black/20 px-1.5 py-0.5 border border-black dark:border-white">
                                <span>L3+ (3B+):</span>
                                <span class="text-red-700 dark:text-red-400 font-black">{{ $breakdownTerlambat['3_bulan_plus'] ?? 0 }}</span>
                            </div>
                        </div>
                    </div>
                </div>
```
- Arti: Kartu oranye yang menampilkan jumlah tagihan belum dibayar beserta rincian 4 kotak kecil (`Pending`, `L1 (1B)`, `L2 (2B)`, dan `L3+ (3B+)`).
- Fungsi: Mencetak `$tagihanBelumLunas` dan membaca empat kunci dari array `$breakdownTerlambat` dengan fallback null coalescing `?? 0`. Angka pada level keterlambatan 3 bulan ke atas diberi warna merah (`text-red-700 dark:text-red-400`).
- Kegunaan: Menunjukkan tingkat eskalasi tunggakan sewa sesuai aturan denda kos (belum jatuh tempo, telat 1 bulan, 2 bulan, atau 3 bulan ke atas yang sudah kena denda).
- Manfaat & Dampak: Pemakaian `?? 0` mencegah error `Undefined array key` saat salah satu kelompok tunggakan kosong dan tidak ikut dikembalikan dari query `GROUP BY` di backend.

#### Baris 141-191: Kartu ringkasan 7 (Reservasi Masuk) dan kartu 8 (Klik WhatsApp + popover)
```blade
                <!-- Card 7: Reservasi Masuk -->
                <div data-testid="stat-reservasi" class="bg-teal-300 dark:bg-teal-950 p-5 ...">
                    ...
                    <div class="text-2xl font-black text-black dark:text-white leading-none">{{ $reservasiPendingKonfirmasi }} Pending</div>
                    <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-teal-200 font-extrabold">
                        <span class="text-black dark:text-teal-100 font-black">Bulan berjalan</span>
                        <span>{{ $reservasiDikonfirmasiBulanIni }} Dikonfirmasi</span>
                    </div>
                </div>

                <!-- Card 8: Klik WhatsApp (Conversion) -->
                <div data-testid="stat-wa-clicks" class="bg-indigo-300 dark:bg-indigo-950 p-5 ... relative group">
                    ...
                    <div class="text-3xl font-black text-black dark:text-white">{{ $totalWaClicksBulanIni }} Klik</div>
                    <div class="flex items-center justify-between mt-2 pt-2 border-t-2 border-black dark:border-white text-[10px] text-black dark:text-indigo-200 font-extrabold">
                        <span>Bulan berjalan</span>
                        <span class="underline cursor-help" title="Detail sumber klik">Hover detail &rarr;</span>
                    </div>

                    <!-- Popover Tooltip for Breakdown -->
                    <div class="absolute bottom-full left-0 mb-2 w-56 p-3 bg-white dark:bg-slate-900 border-4 border-black dark:border-white text-black dark:text-white text-[10px] shadow-[4px_4px_0px_0px_#000000] dark:shadow-[4px_4px_0px_0px_#ffffff] hidden group-hover:block z-50">
                        <div class="font-black uppercase border-b-2 border-black dark:border-white pb-1.5 mb-1.5 tracking-wider">Breakdown Sumber:</div>
                        @forelse($waClicksBreakdown as $breakdownItem)
                            <div class="flex justify-between font-bold py-0.5">
                                <span class="capitalize">{{ str_replace('_', ' ', $breakdownItem->source) }}:</span>
                                <span class="font-black">{{ $breakdownItem->count }}</span>
                            </div>
                        @empty
                            <div class="text-slate-400 dark:text-slate-500 font-semibold italic text-center py-1">Belum ada klik terdeteksi.</div>
                        @endforelse
                    </div>
                </div>
            </div>
```
- Arti: Kartu ketujuh menampilkan jumlah reservasi menunggu konfirmasi dan yang sudah dikonfirmasi bulan ini. Kartu kedelapan menampilkan total klik tombol WhatsApp beserta kotak popover yang muncul di atas kartu saat kursor diarahkan ke kartu tersebut.
- Fungsi: Kelas `relative group` pada kartu WhatsApp berpasangan dengan `absolute bottom-full hidden group-hover:block z-50` pada popover, jadi transisi tampil-sembunyinya murni CSS tanpa JavaScript. Di dalamnya, `@forelse` mengulang `$waClicksBreakdown`, mengubah garis bawah pada properti `source` menjadi spasi lewat `str_replace('_', ' ', ...)`, lalu menampilkan pesan kosong bila belum ada data.
- Kegunaan: Memantau antrean calon penyewa dan melacak sumber tombol WhatsApp mana di halaman publik (misalnya hero, footer, atau detail kamar) yang paling banyak menghasilkan klik.
- Manfaat & Dampak: Karena mengandalkan `group-hover:block` tanpa handler klik, popover ini sulit dibuka dengan nyaman di perangkat layar sentuh seperti ponsel atau tablet. Selain itu, bila `$waClicksBreakdown` kosong, `@empty` menjaga tampilan tetap rapi tanpa kotak kosong.

#### Baris 193-210: Wadah kanvas Chart.js (Bar dan Doughnut)
```blade
            <!-- Chart.js Section -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- Bar Chart: Pemasukan 12 Bulan Terakhir -->
                <div class="lg:col-span-2 admin-card">
                    <h3 class="text-base font-extrabold text-slate-800 dark:text-slate-100 mb-4">Tren Pemasukan (12 Bulan Terakhir)</h3>
                    <div class="relative" style="height: 250px;">
                        <canvas id="chartPemasukan" data-testid="chart-pemasukan"></canvas>
                    </div>
                </div>

                <!-- Doughnut Chart: Status Kamar -->
                <div class="admin-card">
                    <h3 class="text-base font-extrabold text-slate-800 dark:text-slate-100 mb-4">Status Kamar</h3>
                    <div class="relative" style="height: 250px;">
                        <canvas id="chartStatusKamar" data-testid="chart-status-kamar"></canvas>
                    </div>
                </div>
            </div>
```
- Arti: Membagi area grafik menjadi 3 kolom pada layar `lg`: dua kolom untuk grafik tren 12 bulan (`#chartPemasukan`) dan satu kolom untuk grafik proporsi status kamar (`#chartStatusKamar`).
- Fungsi: Membungkus tiap `<canvas>` di dalam `<div class="relative" style="height: 250px;">` karena opsi Chart.js di bawah mengaktifkan `responsive: true` dengan `maintainAspectRatio: false`. Dalam mode itu, Chart.js mengukur tinggi elemen induk yang berposisi `relative`.
- Kegunaan: Menyediakan titik mount DOM bagi dua grafik analitik utama di dashboard admin.
- Manfaat & Dampak: Jika `style="height: 250px;"` dihapus, Chart.js bisa menyusut ke tinggi default atau terus membesar saat jendela diubah ukurannya. Perhatikan juga judul `Tren Pemasukan (12 Bulan Terakhir)` sedikit kurang presisi karena skrip di baris 301-316 sebenarnya menggambar dua dataset sekaligus: pemasukan dan pengeluaran.

#### Baris 212-270: Tabel tagihan terbaru dan paginasi
```blade
            <!-- Tabel Tagihan Terbaru Section -->
            <div class="admin-card">
                <div class="mb-6 border-b border-slate-100 dark:border-slate-700/50 pb-4">
                    <h3 class="text-base font-extrabold text-slate-800 dark:text-slate-100">Tagihan Terbaru</h3>
                    <p class="admin-subtitle">Daftar transaksi tagihan terbaru sistem.</p>
                </div>
                
                <div class="admin-table-container">
                    <table class="admin-table" data-testid="table-latest-tagihan">
                        <thead class="admin-table-thead">
                            <tr>
                                <th class="admin-table-th">Periode</th>
                                <th class="admin-table-th">Penyewa</th>
                                <th class="admin-table-th">Nomor Kamar</th>
                                <th class="admin-table-th text-right">Nominal Total</th>
                                <th class="admin-table-th">Metode</th>
                                <th class="admin-table-th">Status</th>
                            </tr>
                        </thead>
                        <tbody class="admin-table-tbody">
                            @forelse($latestTagihan as $tagihan)
                                <tr class="admin-table-tr" data-testid="row-tagihan-{{ $tagihan->id }}">
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                        {{ sprintf('%02d/%d', $tagihan->periode_bulan, $tagihan->periode_tahun) }}
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 font-semibold">
                                        {{ $tagihan->penyewa?->user?->nama ?? '-' }}
                                    </td>
                                    <td class="admin-table-td text-slate-800 dark:text-slate-100 font-bold">
                                        Kamar {{ $tagihan->penyewa?->kamar?->nomor_kamar ?? '-' }}
                                    </td>
                                    <td class="admin-table-td text-right font-extrabold text-slate-800 dark:text-slate-100">
                                        Rp {{ number_format($tagihan->nominal_total, 0, ',', '.') }}
                                    </td>
                                    <td class="admin-table-td text-slate-500 dark:text-slate-400 capitalize font-medium">
                                        {{ $tagihan->metode_pembayaran ?: '-' }}
                                    </td>
                                    <td class="admin-table-td">
                                        <span class="admin-badge {{ $tagihan->status_badge_class }}">
                                            {{ strtoupper($tagihan->status) }}
                                        </span>
                                    </td>
                                </tr>
                            @empty
                                <tr>
                                    <td colspan="6" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada transaksi tagihan.</td>
                                </tr>
                            @endforelse
                        </tbody>
                    </table>
                </div>

                <div class="mt-4">
                    {{ $latestTagihan->links('vendor.pagination.neo-brutalist') }}
                </div>
            </div>

        </div>
    </div>
```
- Arti: Menampilkan daftar 6 kolom transaksi tagihan terbaru lengkap dengan tombol navigasi halaman bergaya neo-brutalist di bagian bawah.
- Fungsi: `sprintf('%02d/%d', ...)` memaksa bulan selalu 2 digit (misalnya `03/2026`). Operator nullsafe `?->` dipakai saat menelusuri relasi `penyewa?->user?->nama` dan `penyewa?->kamar?->nomor_kamar` agar tidak error jika data penyewa atau kamar sudah dihapus (soft delete). Operator Elvis `?: '-'` mengubah string kosong atau `null` pada `metode_pembayaran` menjadi tanda hubung. Warna badge diambil dari accessor `$tagihan->status_badge_class`.
- Kegunaan: Memberi admin akses pantau cepat terhadap tagihan yang baru masuk atau berubah status tanpa harus pindah ke menu Tagihan.
- Manfaat & Dampak: Penggunaan nullsafe sangat aman untuk tabel transaksi historis. Namun jika `$latestTagihan` diganti menjadi `Collection` biasa alih-alih `LengthAwarePaginator`, pemanggilan `->links(...)` di baris 265 akan gagal dengan `BadMethodCallException`.

#### Baris 272-293: Pemasangan CDN Chart.js, serialisasi data `@json`, dan tema warna
```blade
    <!-- Chart.js Initialization Script via Asset Stack -->
    @push('scripts')
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', function () {
            const chartData = {
                labelsBulan: @json($labelsBulan),
                dataPemasukan: @json($dataPemasukan),
                dataPengeluaran: @json($dataPengeluaran),
                statusKamar: @json([$kamarTersedia, $kamarTerisi, $kamarMaintenance])
            };

            const isDark = document.documentElement.classList.contains('dark');
            const chartBorderColor = isDark ? '#ffffff' : '#000000';
            const chartGridColor = isDark ? 'rgba(255, 255, 255, 0.1)' : 'rgba(0, 0, 0, 0.15)';
            const chartTextColor = isDark ? '#ffffff' : '#000000';
            const fontSettings = {
                family: "'Space Grotesk', sans-serif",
                size: 11,
                weight: 'bold'
            };
```
- Arti: Mendorong tag `<script>` ke stack `scripts` milik layout, memuat library Chart.js dari CDN jsDelivr, lalu menyalin data PHP ke objek JavaScript `chartData` setelah DOM selesai dimuat.
- Fungsi: Direktif `@json(...)` memanggil `json_encode` dengan flag aman agar array label bulan dan angka tidak memutus sintaks JavaScript atau membuka celah injeksi skrip. Kode lalu mengecek apakah elemen `<html>` memiliki kelas `dark` untuk menentukan warna border, grid, dan teks, serta menyiapkan konfigurasi font `Space Grotesk`.
- Kegunaan: Menjembatani data analitik server-side dari Laravel ke Chart.js sambil menyamakan warna grafik dengan tema terang/gelap yang aktif.
- Manfaat & Dampak: URL CDN `https://cdn.jsdelivr.net/npm/chart.js` tidak mengunci versi (tanpa `@4.x.x`) dan tanpa atribut `integrity`, jadi jika offline grafik tidak tampil dan jika Chart.js merilis versi mayor baru konfigurasi bisa rusak. Selain itu, `isDark` hanya dibaca sekali saat halaman dimuat; jika admin menekan toggle dark mode tanpa reload, warna garis dan teks grafik tetap memakai tema lama.

#### Baris 294-356: Inisialisasi grouped bar chart pemasukan dan pengeluaran (dataset dan sumbu)
```javascript
            // [1] Grouped Bar Chart — Pemasukan & Pengeluaran 12 Bulan Terakhir
            const ctxPemasukan = document.getElementById('chartPemasukan');
            if (ctxPemasukan) {
                new Chart(ctxPemasukan, {
                    type: 'bar',
                    data: {
                        labels: chartData.labelsBulan,
                        datasets: [
                            {
                                label: 'Pemasukan (Rp)',
                                data: chartData.dataPemasukan,
                                backgroundColor: '#60A5FA',
                                borderColor: chartBorderColor,
                                borderWidth: 3
                            },
                            {
                                label: 'Pengeluaran (Rp)',
                                data: chartData.dataPengeluaran,
                                backgroundColor: '#F87171',
                                borderColor: chartBorderColor,
                                borderWidth: 3
                            }
                        ]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        scales: {
                            x: {
                                grid: {
                                    color: chartGridColor,
                                    tickColor: chartBorderColor,
                                    width: 2
                                },
                                ticks: {
                                    color: chartTextColor,
                                    font: fontSettings
                                },
                                border: {
                                    color: chartBorderColor,
                                    width: 3
                                }
                            },
                            y: {
                                beginAtZero: true,
                                grid: {
                                    color: chartGridColor,
                                    tickColor: chartBorderColor,
                                    width: 2
                                },
                                ticks: {
                                    color: chartTextColor,
                                    font: fontSettings,
                                    callback: function(value) {
                                        return 'Rp ' + value.toLocaleString('id-ID');
                                    }
                                },
                                border: {
                                    color: chartBorderColor,
                                    width: 3
                                }
                            }
                        },
```
- Arti: Membuat grafik batang berkelompok pada kanvas `chartPemasukan` dengan batang biru (`#60A5FA`) untuk pemasukan dan batang merah (`#F87171`) untuk pengeluaran, berbingkai tebal 3px.
- Fungsi: Mengecek keberadaan `ctxPemasukan` terlebih dahulu agar tidak melempar `TypeError` jika elemen hilang. Sumbu Y dimulai dari nol (`beginAtZero: true`) dan memformat angka label memakai `toLocaleString('id-ID')` berawalan `'Rp '`. Garis tepi sumbu X dan Y diatur 3px agar konsisten dengan gaya neo-brutalist.
- Kegunaan: Membandingkan arus kas masuk dan keluar bulan demi bulan selama setahun terakhir dalam satu pandangan.
- Manfaat & Dampak: Di Chart.js v4, properti untuk ketebalan garis grid adalah `lineWidth`, bukan `width` (baris 326 dan 342); jadi `width: 2` di dalam `grid` diabaikan dan tetap memakai ketebalan bawaan 1px. `beginAtZero: true` mencegah perbedaan kecil terlihat terlalu dramatis pada skala batang.

#### Baris 357-400: Plugin legend dan tooltip kustom rupiah pada bar chart
```javascript
                        plugins: {
                            legend: {
                                labels: {
                                    color: chartTextColor,
                                    font: fontSettings
                                }
                            },
                            tooltip: {
                                backgroundColor: isDark ? '#1e293b' : '#ffffff',
                                titleColor: chartTextColor,
                                bodyColor: chartTextColor,
                                borderColor: chartBorderColor,
                                borderWidth: 3,
                                borderRadius: 0,
                                titleFont: {
                                    family: "'Space Grotesk', sans-serif",
                                    size: 12,
                                    weight: 'bold'
                                },
                                bodyFont: {
                                    family: "'Plus Jakarta Sans', sans-serif",
                                    size: 11,
                                    weight: 'bold'
                                },
                                padding: 10,
                                displayColors: true,
                                boxPadding: 4,
                                callbacks: {
                                    label: function(context) {
                                        let label = context.dataset.label || '';
                                        if (label) {
                                            label += ': ';
                                        }
                                        if (context.parsed.y !== null) {
                                            label += new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 }).format(context.parsed.y);
                                        }
                                        return label;
                                    }
                                }
                            }
                        }
                    }
                });
            }
```
- Arti: Mengatur tampilan legenda dan kotak tooltip kotak tajam (`borderRadius: 0`, border 3px) yang muncul saat admin mengarahkan kursor ke batang grafik.
- Fungsi: Callback `label` mengambil nama dataset (`context.dataset.label`), lalu memformat nilai Y dengan `Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 })` sehingga nilai tampil seperti `Pemasukan (Rp): Rp 5.000.000`.
- Kegunaan: Membantu admin membaca angka pasti tiap bulan saat batang grafik hanya menunjukkan perkiraan garis sumbu Y.
- Manfaat & Dampak: Pengecekan `context.parsed.y !== null` mencegah hasil `Rp 0` palsu atau error ketika ada titik data kosong. Di sisi lain, karena label dataset sudah memuat `(Rp)` dan `Intl.NumberFormat` juga menambahkan `Rp`, teks di tooltip muncul sedikit berulang (`Pemasukan (Rp): Rp...`).

#### Baris 402-458: Doughnut chart status kamar, penutup stack, dan komentar akhir
```blade
            // [2] Doughnut Chart — Status Kamar (tersedia/terisi/maintenance)
            const ctxStatusKamar = document.getElementById('chartStatusKamar');
            if (ctxStatusKamar) {
                new Chart(ctxStatusKamar, {
                    type: 'doughnut',
                    data: { 
                        labels: ['Tersedia', 'Terisi', 'Maintenance'],
                        datasets: [{ 
                            data: chartData.statusKamar,
                            backgroundColor: ['#34D399', '#60A5FA', '#FBBF24'],
                            borderColor: chartBorderColor,
                            borderWidth: 3
                        }] 
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: {
                                position: 'bottom',
                                labels: {
                                    color: chartTextColor,
                                    font: fontSettings
                                }
                            },
                            tooltip: {
                                backgroundColor: isDark ? '#1e293b' : '#ffffff',
                                titleColor: chartTextColor,
                                bodyColor: chartTextColor,
                                borderColor: chartBorderColor,
                                borderWidth: 3,
                                borderRadius: 0,
                                titleFont: { ... },
                                bodyFont: { ... },
                                padding: 10,
                                displayColors: true,
                                boxPadding: 4
                            }
                        }
                    }
                });
            }
        });
    </script>
    @endpush
</x-app-layout>


{{-- Admin Portal: Operational overview of room occupancy, pending invoices, and complaints --}}
```
- Arti: Membuat grafik donat tiga segmen (`Tersedia`, `Terisi`, `Maintenance`) dengan warna hijau, biru, dan kuning, meletakkan legenda di bawah, lalu menutup `@push('scripts')` dan `<x-app-layout>`. Baris 458 berisi komentar Blade yang tidak dikirim ke browser.
- Fungsi: `chartData.statusKamar` diisi urutan `[$kamarTersedia, $kamarTerisi, $kamarMaintenance]` dari baris 281, tepat sejajar dengan urutan array `labels` di baris 408. Opsi tooltip memakai gaya neo-brutalist yang sama dengan bar chart, tanpa callback format mata uang karena satuannya jumlah unit.
- Kegunaan: Memberi visualisasi perbandingan rasio kamar kosong, dihuni, dan dalam perbaikan di samping grafik arus kas.
- Manfaat & Dampak: Urutan elemen pada `statusKamar` (baris 281), `labels` (baris 408), dan `backgroundColor` (baris 411) saling terikat secara posisi; menukar salah satu tanpa menyesuaikan dua lainnya akan membuat warna dan label kamar tertukar. Konfigurasi `tooltip` juga diduplikasi mentah dari bar chart (bisa diekstrak ke satu variabel bersama agar lebih mudah dirawat).

**Catatan Baris Kritis**
- Baris 274: `<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>` memuat versi terbaru tanpa pin versi maupun Subresource Integrity (`integrity`); lingkungan tanpa akses internet atau rilis mayor Chart.js yang berubah API akan mematikan kedua grafik.
- Baris 278-281: Variabel `$labelsBulan`, `$dataPemasukan`, `$dataPengeluaran`, serta tiga hitungan kamar wajib dikirim oleh `DashboardController::index()` dan diserialisasi lewat `@json(...)`; jangan menggantinya dengan `{!! json_encode(...) !!}` karena `@json` menjaga escaping aman terhadap karakter HTML/script.
- Baris 284: Deteksi `isDark` hanya dijalankan sekali pada `DOMContentLoaded`, sehingga pergantian tema dark mode secara dinamis di browser tidak memperbarui warna teks, border, dan grid grafik sampai halaman dimuat ulang.
- Baris 179-189: Popover breakdown klik WhatsApp hanya memakai CSS `group-hover:block`, jadi pengguna mobile tidak punya mekanisme tap yang andal untuk membukanya.
- Baris 326 & 342: Opsi `grid.width: 2` bukan properti Chart.js v4 (yang benar `grid.lineWidth`), sehingga ketebalan garis grid tetap 1px.

---

## `resources/views/admin/calendar/index.blade.php` (444 baris)

**Konteks File**
Halaman "Kalender Kontrol Visual" yang dikembalikan oleh `App\Http\Controllers\Admin\AdminCalendarController::index()`. Meskipun komentar di bagian akhir `AdminCalendarController.php` menyebut "FullCalendar json payload", file view ini sama sekali tidak memakai FullCalendar; seluruh tampilan kalender dibangun sendiri memakai matriks grid 42 sel (6 baris x 7 kolom) dengan Alpine.js (`calendarController`) dan Tailwind CSS. Data agenda ditarik secara asinkron lewat `fetch()` ke route `admin.calendar.events` (`AdminCalendarController::getEvents()`).

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Layout, inisialisasi Alpine `calendarController`, dan panel judul
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-extrabold text-2xl text-black leading-tight uppercase tracking-wider">
            {{ __('Kalender Kontrol Visual') }}
        </h2>
    </x-slot>

    <div class="py-8 text-black dark:text-white" x-data="calendarController('{{ route('admin.calendar.events') }}')">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">

            <!-- Title Info Panel -->
            <div class="bg-cyan-300 dark:bg-cyan-950 p-6 rounded-none border-4 border-black dark:border-white shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] dark:shadow-[4px_4px_0px_0px_rgba(255,255,255,1)]">
                <h3 class="text-lg font-black uppercase tracking-wider text-black dark:text-cyan-200">Dashboard Visual Control Center</h3>
                <p class="text-xs font-bold text-black/80 dark:text-cyan-300/80 mt-1">
                    Radar Jatuh Tempo Pembayaran & Timeline Hunian. Pantau tagihan bulanan (generate tgl 1, jatuh tempo tgl 10), eskalasi denda keterlambatan sewa (Bulan 1, 2, atau 3+), jadwal check-in/check-out, serta survei lokasi dari calon penyewa secara real-time.
                </p>
            </div>
```
- Arti: Membuka layout admin, menyalakan state Alpine.js di wrapper utama dengan memanggil fungsi `calendarController(...)` yang menerima URL API event dari Laravel, lalu menampilkan banner penjelas aturan radar kalender.
- Fungsi: Blade mengisi URL endpoint JSON `route('admin.calendar.events')` langsung sebagai argumen string ke fungsi `calendarController` yang didefinisikan di baris 240. Saat Alpine menginisialisasi elemen ini, method `init()` otomatis terpanggil.
- Kegunaan: Memberi konteks singkat kepada admin tentang jadwal tanggal 1 (generate tagihan), tanggal 10 (jatuh tempo), eskalasi denda, dan jenis agenda yang tampil di grid.
- Manfaat & Dampak: Menyuntikkan URL lewat `route()` dari Blade menjaga skrip JavaScript bebas dari path hardcode seperti `/admin/calendar/events`. Jika route di `routes/web.php` diganti namanya, error akan langsung ketahuan saat halaman dirender.

#### Baris 19-50: Panel legenda status dan aturan denda
```blade
            <!-- Legends Panel -->
            <div class="bg-white dark:bg-slate-900 border-4 border-black dark:border-white p-5 ...">
                <div class="text-xs font-black uppercase tracking-widest text-slate-500 mb-3 border-b-2 border-dashed border-slate-300 dark:border-slate-700 pb-1.5">
                    Legenda Status & Aturan Denda Bisnis
                </div>
                <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-8 gap-3 text-[10px] font-black uppercase">
                    <div class="flex items-center gap-1.5 p-1.5 bg-blue-200 text-blue-900 border border-black">
                        <span>🔑</span> Check-in
                    </div>
                    <div class="flex items-center gap-1.5 p-1.5 bg-purple-200 text-purple-900 border border-black">
                        <span>🚪</span> Check-out
                    </div>
                    <div class="flex items-center gap-1.5 p-1.5 bg-amber-200 text-amber-900 border border-black">
                        <span>📍</span> Survei Lokasi
                    </div>
                    <div class="flex items-center gap-1.5 p-1.5 bg-slate-200 text-slate-900 border border-black">
                        <span>💸</span> Tagihan Normal
                    </div>
                    <div class="flex items-center gap-1.5 p-1.5 bg-green-300 text-green-900 border border-black">
                        <span>🟢</span> Telat M1 (Reminder)
                    </div>
                    <div class="flex items-center gap-1.5 p-1.5 bg-yellow-300 text-yellow-900 border border-black">
                        <span>🟡</span> Telat M2 (WA Wali)
                    </div>
                    <div class="flex items-center gap-1.5 p-1.5 bg-red-400 text-red-900 border border-black">
                        <span>🔴</span> Telat M3+ (Denda 5%)
                    </div>
                    <div class="flex items-center gap-1.5 p-1.5 bg-sky-200 text-sky-950 border border-black">
                        <span>📆</span> Auto-Pin Radar
                    </div>
                </div>
            </div>
```
- Arti: Menampilkan 8 kotak legenda warna statis dalam grid responsif (2 kolom di mobile, 4 di tablet, 8 di desktop) untuk menjelaskan arti tiap badge agenda.
- Fungsi: Markup HTML/Tailwind murni tanpa direktif Blade atau Alpine. Kelas warnanya selaras secara manual dengan output `App\Services\CalendarStyleHelper::getColorClasses()` yang dipakai backend.
- Kegunaan: Membantu admin membedakan sekilas antara survei, check-in, check-out, tagihan normal, dan tiga level keterlambatan pembayaran.
- Manfaat & Dampak: Karena warna ditulis manual, perubahan warna di `CalendarStyleHelper` tidak otomatis ikut berubah di sini. Ada satu perbedaan kecil juga: pin jatuh tempo tanggal 10 di baris 371 memakai `bg-rose-200`, sedangkan legenda hanya menampilkan `bg-sky-200` untuk `Auto-Pin Radar`.

#### Baris 52-95: Panel kontrol navigasi bulan, spinner loading, dan filter kategori
```blade
            <!-- Controls Panel -->
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 bg-white dark:bg-slate-900 border-4 border-black dark:border-white p-5 ...">
                <div class="flex items-center gap-3">
                    <button @click="prevMonth()" class="bg-yellow-400 hover:bg-yellow-500 text-black font-black p-3 border-2 border-black ...">
                        ◀
                    </button>
                    <span class="text-xl font-black uppercase text-black dark:text-white px-2 tracking-wider min-w-[200px] text-center" x-text="monthNames[currentMonth] + ' ' + currentYear"></span>
                    <button @click="nextMonth()" class="bg-yellow-400 hover:bg-yellow-500 text-black font-black p-3 border-2 border-black ...">
                        ▶
                    </button>

                    <!-- Loading Spinner -->
                    <div x-show="isLoading" class="ml-4 flex items-center gap-2 text-xs font-bold text-slate-500 uppercase tracking-widest animate-pulse" x-cloak>
                        <svg class="animate-spin h-5 w-5 text-black dark:text-white" fill="none" viewBox="0 0 24 24">...</svg>
                        <span>Sinkronisasi data...</span>
                    </div>
                </div>
                
                <!-- Filters -->
                <div class="flex flex-wrap items-center gap-3 text-[10px] font-black uppercase">
                    <span class="text-slate-500 mr-1">Filter Tampilan:</span>
                    <label class="...">
                        <input type="checkbox" x-model="filters['check-in']" class="rounded-none border-2 border-black text-blue-600 focus:ring-0">
                        <span class="text-blue-900 dark:text-blue-200">🔑 Check-in</span>
                    </label>
                    <label class="...">
                        <input type="checkbox" x-model="filters['check-out']" class="rounded-none border-2 border-black text-purple-600 focus:ring-0">
                        <span class="text-purple-900 dark:text-purple-200">🚪 Check-out</span>
                    </label>
                    <label class="...">
                        <input type="checkbox" x-model="filters['survey']" class="rounded-none border-2 border-black text-amber-600 focus:ring-0">
                        <span class="text-amber-900 dark:text-amber-200">📍 Survei</span>
                    </label>
                    <label class="...">
                        <input type="checkbox" x-model="filters['tagihan']" class="rounded-none border-2 border-black text-slate-600 focus:ring-0">
                        <span class="text-slate-900 dark:text-slate-200">💸 Tagihan</span>
                    </label>
                </div>
            </div>
```
- Arti: Baris kontrol dengan tombol mundur/maju bulan, label nama bulan dan tahun aktif, indikator loading kecil, serta empat checkbox untuk menyalakan atau mematikan jenis agenda tertentu.
- Fungsi: `@click` memanggil `prevMonth()` dan `nextMonth()`, sementara `x-text` merender teks seperti `DESEMBER 2026`. Empat checkbox diikat dua arah dengan `x-model` ke properti objek `filters`. `x-cloak` menyembunyikan spinner sebelum Alpine selesai melakukan inisialisasi agar tidak berkedip saat halaman baru dibuka.
- Kegunaan: Memungkinkan admin berpindah bulan dan menyaring tampilan kalender secara instan di sisi klien (tanpa memuat ulang API) saat hanya ingin fokus pada jadwal check-in atau tagihan saja.
- Manfaat & Dampak: Tidak ada checkbox untuk `static-pin`, jadi pin tanggal 1 dan tanggal 10 tetap tampil walau keempat filter dimatikan. Juga belum ada tombol "Hari Ini" untuk langsung melompat balik ke bulan aktif setelah menelusuri beberapa bulan.

#### Baris 97-160: Overlay loading dan matriks grid kalender 42 sel
```blade
            <!-- Calendar Matrix Wrapper -->
            <div class="relative">
                <!-- Brutalist Loading Overlay -->
                <div x-show="isLoading" x-cloak
                     class="absolute inset-0 bg-yellow-300/90 dark:bg-yellow-950/90 z-50 flex items-center justify-center p-4 border-4 border-black dark:border-white ...">
                     <div class="bg-yellow-400 text-black border-4 border-black p-6 font-black text-base md:text-lg uppercase tracking-wider shadow-[6px_6px_0px_0px_#000000] select-none text-center">
                         ⚡ SEDANG MENARIK DATA KOST...
                     </div>
                </div>

                <!-- Calendar Month Grid Container (42 Cells Matrix) -->
                <div class="grid grid-cols-7 border-2 border-black dark:border-white ... bg-white dark:bg-slate-900 rounded-none overflow-hidden text-black dark:text-white">
                    
                    <!-- Day Headers -->
                    <template x-for="dayName in daysOfWeek" :key="dayName">
                        <div class="bg-black text-white font-black rounded-none border-2 border-black dark:border-white text-center py-3 text-xs tracking-widest select-none uppercase">
                            <span x-text="dayName"></span>
                        </div>
                    </template>
                    
                    <!-- Day Grid Cells (42 cells matrix) -->
                    <template x-for="day in daysGrid" :key="day.dateString">
                        <div :class="[
                                 day.isCurrentMonth 
                                     ? 'bg-white text-black border-2 border-black dark:bg-slate-900 dark:text-white dark:border-white' 
                                     : 'bg-gray-100 border-dashed border-2 border-black text-gray-400 dark:bg-slate-800 dark:border-slate-700 dark:text-slate-500',
                                 getVisibleEvents(day.dateString).length > 0
                                     ? 'cursor-pointer hover:bg-yellow-50/20 dark:hover:bg-slate-800'
                                     : 'cursor-default'
                             ]"
                             class="min-h-[120px] max-h-[140px] p-2 relative flex flex-col justify-between group overflow-y-auto transition-all select-none"
                             @click="getVisibleEvents(day.dateString).length > 0 && openDayModal(day.dateString)">
                             
                             <!-- Cell Header: Date Number -->
                             <div class="flex justify-between items-center mb-1.5">
                                 <span :class="isToday(day.dateString) ? 'bg-black text-white dark:bg-white dark:text-black px-1.5 py-0.5 rounded-none shadow-[1px_1px_0px_0px_#000000] dark:shadow-[1px_1px_0px_0px_#ffffff]' : 'text-slate-800 dark:text-slate-200'" 
                                       class="text-sm font-black"
                                       x-text="day.dayNum"></span>
                             </div>
                             
                             <!-- Visible Event badges (up to 2 maximum) -->
                             <div class="flex-1 flex flex-col gap-1 overflow-hidden">
                                 <template x-for="event in getVisibleEvents(day.dateString).slice(0, 2)" :key="event.id">
                                     <a :href="event.url || '#'"
                                        @click.stop="if (event.url) { window.location.href = event.url; } else { openDayModal(day.dateString); }"
                                        :class="event.color"
                                        class="px-1.5 py-0.5 border border-black text-[9px] font-black truncate rounded-none ... block cursor-pointer"
                                        :title="event.title"
                                        x-text="event.title">
                                     </a>
                                 </template>
                                 
                                 <!-- Overflow Counter indicator -->
                                 <template x-if="getVisibleEvents(day.dateString).length > 2">
                                     <div @click.stop="openDayModal(day.dateString)"
                                          class="bg-black text-white text-[9px] font-black uppercase rounded-none cursor-pointer px-1.5 py-0.5 text-center mt-1 block select-none">
                                         <span x-text="'+' + (getVisibleEvents(day.dateString).length - 2) + ' agenda lainnya'"></span>
                                     </div>
                                 </template>
                             </div>
                        </div>
                    </template>
                </div>
            </div>
```
- Arti: Menampilkan grid 7 kolom berisi baris header hari (`MIN` sampai `SAB`) dan 42 kotak tanggal, ditutup overlay kuning `SEDANG MENARIK DATA KOST...` ketika `isLoading` bernilai `true`. Setiap kotak menampilkan maksimal 2 badge agenda dan satu tombol penghitung sisa (`+N agenda lainnya`) jika lebih dari 2.
- Fungsi: Alpine merender 42 node lewat `x-for="day in daysGrid"`. Hari di luar bulan aktif dibedakan dengan background abu-abu dan border putus-putus (`border-dashed`), sedangkan hari ini (`isToday`) ditandai kotak kontras hitam/putih. Klik pada kotak tanggal memanggil `openDayModal()`, sementara klik pada badge `<a>` memakai `.stop` agar tidak ikut memicu klik sel induk.
- Kegunaan: Memberi tampilan kalender bulanan penuh dengan tinggi sel seragam (`min-h-[120px] max-h-[140px]`) agar tanggal yang punya banyak tagihan jatuh tempo tidak merusak proporsi baris.
- Manfaat & Dampak: Pada baris 140-141, `@click.stop` tidak memakai modifier `.prevent`. Saat admin mengklik pin statis yang tidak punya `event.url` (`href="#"`), modal memang terbuka tetapi browser tetap menjalankan aksi tautan `#` yang menggulir halaman ke paling atas. Selain itu, `getVisibleEvents(day.dateString)` dipanggil berulang kali di dalam satu sel (untuk `:class`, `@click`, `slice(0, 2)`, `x-if`, dan hitung sisa), dan `overflow-x-auto` tidak dipasang di pembungkus grid sehingga 7 kolom akan sangat sempit di layar ponsel.

#### Baris 162-236: Modal detail agenda harian
```blade
            <!-- Custom Modal Detail Event -->
            <div x-show="modalOpen" 
                 x-cloak
                 class="fixed inset-0 z-[9999] flex items-center justify-center p-4 bg-black/70 backdrop-blur-sm"
                 style="display: none;"
                 @keydown.escape.window="modalOpen = false">
                <div class="w-full max-w-lg bg-white dark:bg-slate-900 border-4 border-black dark:border-white ... p-6 rounded-none relative flex flex-col max-h-[85vh]"
                     @click.away="modalOpen = false">
                    <button @click="modalOpen = false" class="absolute top-4 right-4 ...">✕</button>
                    <h3 class="text-base font-black ...">
                        <span>📅</span> Agenda Kost - <span x-text="formatHumanDate(selectedDate)"></span>
                    </h3>
                    <div class="flex-1 overflow-y-auto pr-1 space-y-4 max-h-[50vh]">
                        <template x-if="selectedDateEvents.length === 0">
                            <p class="text-xs font-bold text-slate-500 italic text-center py-8">Tidak ada agenda atau tagihan pada tanggal ini.</p>
                        </template>
                        
                        <template x-for="event in selectedDateEvents" :key="event.id">
                            <div class="p-4 border-2 border-black dark:border-white bg-slate-50 dark:bg-slate-950 ...">
                                <div class="flex items-start justify-between gap-2">
                                    <span :class="event.color" class="px-2 py-0.5 border border-black text-[9px] font-black uppercase ..." x-text="event.title"></span>
                                    <span class="text-[9px] font-black uppercase text-slate-500" x-text="event.status"></span>
                                </div>
                                <p class="text-xs font-bold text-slate-800 dark:text-slate-200 mt-1 leading-relaxed" x-text="event.description"></p>
                                
                                <!-- Meta fields details -->
                                <template x-if="event.type !== 'static-pin'">
                                    <div class="text-[10px] font-bold text-slate-500 dark:text-slate-400 grid grid-cols-2 gap-2 mt-2 pt-2 border-t border-dashed border-slate-300 dark:border-slate-800">
                                        <div>Penyewa: <span class="text-slate-800 dark:text-slate-200 font-extrabold" x-text="event.metadata.penyewa_nama || '-'"></span></div>
                                        <div>Nomor Kamar: <span class="text-slate-800 dark:text-slate-200 font-extrabold" x-text="event.metadata.kamar_nomor || '-'"></span></div>
                                        <template x-if="event.metadata.status_tagihan">
                                            <div>Status Tagihan: <span class="text-slate-800 dark:text-slate-200 font-extrabold capitalize" x-text="event.metadata.status_tagihan"></span></div>
                                        </template>
                                        <template x-if="event.metadata.status_reservasi">
                                            <div>Status Reservasi: <span class="text-slate-800 dark:text-slate-200 font-extrabold capitalize" x-text="event.metadata.status_reservasi"></span></div>
                                        </template>
                                    </div>
                                </template>
                                
                                <!-- Action button links to Laravel Show view -->
                                <template x-if="event.metadata && event.metadata.url">
                                    <div class="mt-2.5 flex justify-end">
                                        <a :href="event.metadata.url" class="inline-flex items-center justify-center bg-yellow-400 ...">
                                            Lihat Detail Rinci &rarr;
                                        </a>
                                    </div>
                                </template>
                            </div>
                        </template>
                    </div>
                    <div class="mt-4 border-t-2 border-black dark:border-white pt-4 flex justify-end">
                        <button @click="modalOpen = false" class="...">Tutup</button>
                    </div>
                </div>
            </div>
```
- Arti: Dialog pop-up yang muncul saat tanggal atau tombol `+N agenda lainnya` diklik, menampilkan seluruh agenda pada tanggal tersebut lengkap dengan deskripsi, metadata penyewa/kamar, dan tautan "Lihat Detail Rinci".
- Fungsi: Modal bisa ditutup lewat tiga cara: tombol `✕`/`Tutup`, tombol keyboard Escape (`@keydown.escape.window`), atau klik di luar kotak (`@click.away`). Untuk agenda bertipe selain `static-pin`, grid metadata menampilkan `penyewa_nama`, `kamar_nomor`, serta `status_tagihan` atau `status_reservasi`. `style="display: none;"` menjadi pengaman ganda di samping `x-cloak` agar modal tidak sempat terlihat sebelum CSS dimuat.
- Kegunaan: Menampung daftar agenda penuh (dengan scroll vertikal `max-h-[50vh]`) dan memberi jalan pintas menuju halaman detail reservasi (`admin.reservasi.show`) atau tagihan (`admin.tagihan.show`).
- Manfaat & Dampak: Di baris 201-208, akses `event.metadata.penyewa_nama` tidak memakai optional chaining (`event.metadata?.penyewa_nama`) meski baris 213 memakainya (`event.metadata && event.metadata.url`); bila payload API suatu saat mengembalikan event tanpa objek `metadata`, Alpine akan melempar `TypeError`. Perhatikan juga badge di grid membaca `event.url` sedangkan tombol modal membaca `event.metadata.url` (keduanya saat ini memang dikirim oleh `AdminCalendarController::getEvents`).

#### Baris 238-265: Deklarasi `calendarController`, state awal, dan `init()`
```javascript
    @push('scripts')
    <script>
        function calendarController(eventsApiUrl) {
            const TOTAL_GRID_CELLS = 42;

            return {
                apiUrl: eventsApiUrl,
                currentYear: new Date().getFullYear(),
                currentMonth: new Date().getMonth(), // 0-indexed (0 = Jan, 11 = Des)
                monthNames: ['Januari', 'Februari', 'Maret', 'April', 'Mei', 'Juni', 'Juli', 'Agustus', 'September', 'Oktober', 'November', 'Desember'],
                daysOfWeek: ['MIN', 'SEN', 'SEL', 'RAB', 'KAM', 'JUM', 'SAB'],
                daysGrid: [], 
                rawEventsMap: {}, 
                filters: {
                    'check-in': true,
                    'check-out': true,
                    'survey': true,
                    'tagihan': true,
                },
                selectedDate: '',
                selectedDateEvents: [],
                modalOpen: false,
                isLoading: false,

                init() {
                    this.generateGrid();
                },
```
- Arti: Mendefinisikan fungsi factory Alpine.js yang mengembalikan seluruh state reaktif kalender dan langsung memanggil `generateGrid()` saat komponen dipasang.
- Fungsi: `currentYear` dan `currentMonth` mengambil waktu lokal browser (bulan 0-indexed: 0 untuk Januari, 11 untuk Desember). `TOTAL_GRID_CELLS = 42` mengunci matriks pada 6 minggu penuh agar tinggi kalender tidak meloncat-loncat antara bulan 5 minggu dan 6 minggu. Semua filter dinyalakan (`true`) secara default.
- Kegunaan: Menjadi pusat state halaman kalender tanpa perlu state manager eksternal.
- Manfaat & Dampak: Karena `init()` adalah lifecycle hook bawaan Alpine.js, grid langsung terbentuk dan request API pertama langsung berjalan begitu halaman siap. Jika jam perangkat admin melenceng jauh dari tanggal server, bulan awal dan sorotan "hari ini" akan mengikuti perangkat admin, bukan zona waktu server.

#### Baris 266-318: `generateGrid()` membangun matriks 42 sel dan memicu fetch
```javascript
                generateGrid() {
                    this.daysGrid = [];
                    
                    // Hari pertama dari bulan aktif
                    const firstDayIndex = new Date(this.currentYear, this.currentMonth, 1).getDay();
                    
                    // Jumlah hari di bulan aktif
                    const totalDaysCurrentMonth = new Date(this.currentYear, this.currentMonth + 1, 0).getDate();
                    
                    // Jumlah hari di bulan sebelumnya
                    const totalDaysPrevMonth = new Date(this.currentYear, this.currentMonth, 0).getDate();

                    // 1. Isi hari-hari sisa dari bulan sebelumnya
                    for (let i = firstDayIndex - 1; i >= 0; i--) {
                        const dayNum = totalDaysPrevMonth - i;
                        const d = new Date(this.currentYear, this.currentMonth - 1, dayNum);
                        this.daysGrid.push({
                            date: d,
                            dateString: this.formatDateString(d),
                            dayNum: dayNum,
                            isCurrentMonth: false
                        });
                    }

                    // 2. Isi hari-hari bulan berjalan
                    for (let i = 1; i <= totalDaysCurrentMonth; i++) {
                        const d = new Date(this.currentYear, this.currentMonth, i);
                        this.daysGrid.push({
                            date: d,
                            dateString: this.formatDateString(d),
                            dayNum: i,
                            isCurrentMonth: true
                        });
                    }

                    // 3. Isi hari-hari sisa untuk melengkapi grid 42 cells (6 baris x 7 kolom)
                    const remainingCells = TOTAL_GRID_CELLS - this.daysGrid.length;
                    for (let i = 1; i <= remainingCells; i++) {
                        const d = new Date(this.currentYear, this.currentMonth + 1, i);
                        this.daysGrid.push({
                            date: d,
                            dateString: this.formatDateString(d),
                            dayNum: i,
                            isCurrentMonth: false
                        });
                    }

                    // Hitung rentang start dan end date dari seluruh grid yang digambar
                    const startDate = this.daysGrid[0].dateString;
                    const endDate = this.daysGrid[this.daysGrid.length - 1].dateString;
                    
                    this.fetchEvents(startDate, endDate);
                },
```
- Arti: Menghitung hari-hari sisa bulan lalu, seluruh hari bulan ini, dan hari awal bulan depan hingga pas 42 sel, lalu meminta data event untuk rentang tanggal sel pertama sampai sel ke-42.
- Fungsi: `new Date(year, month + 1, 0).getDate()` adalah trik standar JavaScript untuk mendapatkan jumlah hari terakhir suatu bulan (termasuk tahun kabisat Februari 29). Tiga loop `for` menyusun array `daysGrid` dengan objek `{ date, dateString, dayNum, isCurrentMonth }`. Lalu `fetchEvents(startDate, endDate)` mengambil seluruh event yang terlihat di grid, bukan cuma tanggal 1 sampai 31.
- Kegunaan: Memastikan kotak abu-abu bulan sebelumnya dan bulan berikutnya yang tampak di tepi kalender juga tetap terisi agenda nyata.
- Manfaat & Dampak: Mengambil rentang penuh 42 hari mencegah admin mengira tanggal akhir bulan lalu atau awal bulan depan kosong padahal sebenarnya ada tagihan atau check-in. JavaScript `Date` otomatis menangani overflow bulan (misalnya `month - 1` saat Januari jadi Desember tahun sebelumnya).

#### Baris 320-347: `fetchEvents()` mengambil dan mengelompokkan event JSON
```javascript
                fetchEvents(startDate, endDate) {
                    this.isLoading = true;
                    fetch(`${this.apiUrl}?start_date=${startDate}&end_date=${endDate}`)
                        .then(response => {
                            if (!response.ok) {
                                throw new Error('Response API error');
                            }
                            return response.json();
                        })
                        .then(data => {
                            const grouped = {};
                            data.forEach(event => {
                                if (!grouped[event.date]) {
                                    grouped[event.date] = [];
                                }
                                grouped[event.date].push(event);
                            });
                            this.rawEventsMap = grouped;
                            this.isLoading = false;
                        })
                        .catch(err => {
                            console.error('Gagal memuat event kalender:', err);
                            this.isLoading = false;
                            if (typeof window.showToast === 'function') {
                                window.showToast('Gagal memuat data agenda kalender', 'error');
                            }
                        });
                },
```
- Arti: Mengirim request GET ke endpoint kalender dengan parameter `start_date` dan `end_date`, lalu mengelompokkan array hasil JSON ke dalam object map `rawEventsMap` dengan kunci tanggal (`YYYY-MM-DD`).
- Fungsi: Menyalakan `isLoading = true` sebelum `fetch`. Jika HTTP status bukan 2xx (`!response.ok`), promise dilempar ke `.catch`. Jika sukses, array flat diubah menjadi dictionary agar pencarian event per tanggal berjalan O(1). Jika gagal, error dicatat ke console dan toast error dipanggil lewat `window.showToast` (dari `layouts/app.blade.php`).
- Kegunaan: Memuat agenda reservasi dan tagihan dari database secara dinamis tanpa reload penuh setiap kali admin ganti bulan.
- Manfaat & Dampak: Tidak ada `AbortController` atau pengecekan ID request. Bila admin menekan tombol `▶` dengan cepat tiga kali dan respon bulan pertama datang paling lambat, `rawEventsMap` bisa tertimpa data bulan yang salah. Selain itu, saat request gagal, `rawEventsMap` lama tidak dibersihkan (tetap menyimpan map bulan sebelumnya).

#### Baris 349-387: `getVisibleEvents()` menyisipkan auto-pin radar dan memfilter tipe
```javascript
                getVisibleEvents(dateStr) {
                    const list = [];

                    // Menambahkan Pin Radar Jatuh Tempo Otomatis (Tanggal 1 dan 10)
                    const parts = dateStr.split('-');
                    const dayNum = parseInt(parts[2], 10);
                    
                    if (dayNum === 1) {
                        list.push({
                            id: `static-pin-${dateStr}-generate`,
                            title: '📆 Radar: Generate Tagihan',
                            type: 'static-pin',
                            color: 'bg-sky-200 text-sky-950 border-sky-400',
                            status: 'Sistem Terjadwal',
                            description: 'Radar Jatuh Tempo: Tanggal generate invoice sewa bulanan secara massal otomatis.',
                            metadata: {}
                        });
                    } else if (dayNum === 10) {
                        list.push({
                            id: `static-pin-${dateStr}-due`,
                            title: '⏰ Batas Jatuh Tempo',
                            type: 'static-pin',
                            color: 'bg-rose-200 text-rose-950 border-rose-400',
                            status: 'Sistem Terjadwal',
                            description: 'Radar Jatuh Tempo: Batas akhir pelunasan pembayaran sewa sebelum denda berjalan.',
                            metadata: {}
                        });
                    }

                    // Menambahkan data agenda dari database
                    const dayEvents = this.rawEventsMap[dateStr] || [];
                    dayEvents.forEach(evt => {
                        if (this.filters[evt.type] === true) {
                            list.push(evt);
                        }
                    });

                    return list;
                },
```
- Arti: Menghasilkan daftar agenda yang boleh tampil pada satu tanggal tertentu, dimulai dari pin pengingat otomatis pada tanggal 1 dan 10, diikuti agenda database yang lolos checkbox filter.
- Fungsi: Memecah string `YYYY-MM-DD` untuk mengambil angka hari tanpa membuat objek `Date` baru. Pin statis selalu dimasukkan di urutan pertama (`list[0]`) sebelum event database, dan event database hanya masuk jika `this.filters[evt.type] === true`.
- Kegunaan: Memberi pengingat tetap setiap tanggal 1 (jadwal cron generate tagihan massal) dan tanggal 10 (batas jatuh tempo sebelum denda).
- Manfaat & Dampak: Karena pin statis ditaruh paling atas dan sel kalender hanya menampilkan `.slice(0, 2)`, pada tanggal 10 (saat banyak tagihan jatuh tempo), pin radar selalu memakan 1 dari 2 slot badge yang tampak langsung, sehingga hanya 1 tagihan prioritas yang terlihat sebelum klik `+N agenda lainnya`.

#### Baris 389-444: Navigasi bulan, formatter tanggal, `openDayModal()`, dan `isToday()`
```javascript
                prevMonth() {
                    if (this.currentMonth === 0) {
                        this.currentMonth = 11;
                        this.currentYear--;
                    } else {
                        this.currentMonth--;
                    }
                    this.generateGrid();
                },

                nextMonth() {
                    if (this.currentMonth === 11) {
                        this.currentMonth = 0;
                        this.currentYear++;
                    } else {
                        this.currentMonth++;
                    }
                    this.generateGrid();
                },

                formatDateString(date) {
                    const y = date.getFullYear();
                    const m = String(date.getMonth() + 1).padStart(2, '0');
                    const d = String(date.getDate()).padStart(2, '0');
                    return `${y}-${m}-${d}`;
                },

                openDayModal(dateStr) {
                    const visibleEvents = this.getVisibleEvents(dateStr);
                    if (visibleEvents.length === 0) {
                        return; // Empty state protection
                    }
                    this.selectedDate = dateStr;
                    this.selectedDateEvents = visibleEvents;
                    this.modalOpen = true;
                },

                formatHumanDate(dateStr) {
                    if (!dateStr) return '';
                    const parts = dateStr.split('-');
                    const d = parseInt(parts[2], 10);
                    const m = this.monthNames[parseInt(parts[1], 10) - 1];
                    const y = parts[0];
                    return `${d} ${m} ${y}`;
                },

                isToday(dateStr) {
                    const today = this.formatDateString(new Date());
                    return today === dateStr;
                }
            };
        }
    </script>
    @endpush
</x-app-layout>
```
- Arti: Kumpulan fungsi bantu untuk pindah bulan (dengan rollover pergantian tahun), memformat objek `Date` ke string `YYYY-MM-DD`, membuka modal harian, memformat tanggal menjadi bahasa Indonesia (`10 Desember 2026`), dan mengecek apakah suatu sel adalah hari ini.
- Fungsi: `formatDateString` merangkai `getFullYear()`, `getMonth() + 1`, dan `getDate()` secara manual dengan `padStart(2, '0')` supaya terhindar dari pergeseran hari akibat konversi zona waktu UTC pada `toISOString()`. `openDayModal` menolak membuka modal jika `visibleEvents.length === 0`.
- Kegunaan: Menjaga konsistensi kunci tanggal antara grid JavaScript (WIB/WITA/WIT lokal) dan format kolom `DATE` MySQL dari Laravel.
- Manfaat & Dampak: Jika `formatDateString` diganti `date.toISOString().slice(0, 10)`, di zona waktu WIB (UTC+7) semua tanggal akan mundur satu hari (tanggal 10 berubah menjadi tanggal 9). Perhatikan pula bahwa `selectedDateEvents` di-snapshot saat modal dibuka; jika suatu saat ada filter yang bisa diubah saat modal terbuka, isinya tidak berubah otomatis.

**Catatan Baris Kritis**
- Baris 8 & 240: File ini memakai komponen custom Alpine.js 42 sel, bukan FullCalendar (berbeda dari komentar lama di baris 222 `AdminCalendarController.php`).
- Baris 140-141: `@click.stop` tanpa `.prevent` pada `<a :href="event.url || '#'">` menyebabkan klik pada pin statis tanggal 1 dan 10 ikut melompatkan scroll halaman ke atas saat membuka modal.
- Baris 201-208: Akses `event.metadata.penyewa_nama` tanpa pengecekan null (`event.metadata?.`) rawan error bila endpoint API mengembalikan item non-`static-pin` tanpa properti `metadata`.
- Baris 322-346: `fetchEvents()` tidak memiliki `AbortController` atau pelacak urutan request, sehingga klik cepat tombol bulan bisa memicu race condition yang menampilkan data bulan lama di grid bulan baru.
- Baris 409-414: Penghindaran `toISOString()` di `formatDateString()` menjaga tanggal tidak bergeser satu hari di zona waktu Indonesia (UTC+7).

---

## `resources/views/admin/kamar/index.blade.php` (446 baris)

**Konteks File**
Halaman daftar dan pemantauan unit kamar yang dipanggil dari `App\Http\Controllers\Admin\KamarController::index()` dengan lima variabel: `$kamar` (paginator), `$allFloors`, `$stats`, `$occupancyRate`, dan `$allKamarGrouped`. Berbeda dari modul penyewa dan reservasi yang memakai `<x-flash-message />`, halaman ini memasang komponen `<x-toast />` untuk menampilkan notifikasi flash. Admin bisa melihat data dalam dua mode: tabel berpaginasi atau denah visual grid yang dikelompokkan per lantai.

### Bedah Per Baris / Blok Kode

#### Baris 1-28: Layout, komponen toast, header halaman, dan tombol aksi atas
```blade
<x-app-layout>
    <x-toast />
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Manajemen Kamar') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Component: Judul halaman dan Tombol '+ Tambah Kamar' -->
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Daftar & Kondisi Kamar Asri Boarding House</h3>
                            <p class="admin-subtitle">Pantau kondisi ketersediaan, status unit, serta kelola fasilitas dan tipe kamar.</p>
                        </div>
                        <div class="flex flex-wrap gap-3">
                            <a href="{{ route('admin.fasilitas.index') }}" class="admin-btn-secondary">
                                Kelola Fasilitas
                            </a>
                            <a href="{{ route('admin.kamar.create') }}" class="admin-btn-primary">
                                <span class="text-sm">+</span> Tambah Kamar
                            </a>
                        </div>
                    </div>
```
- Arti: Memasang layout aplikasi dan komponen notifikasi `<x-toast />`, mengisi judul header, lalu menampilkan tajuk kartu utama bersama dua tautan pintas ke halaman master fasilitas dan form tambah kamar.
- Fungsi: `route('admin.fasilitas.index')` dan `route('admin.kamar.create')` menerjemahkan nama route menjadi URL tujuan. Kelas utilitas kustom `admin-card`, `admin-subtitle`, `admin-btn-secondary`, dan `admin-btn-primary` ditarik dari CSS proyek (`resources/css/app.css`).
- Kegunaan: Memberi titik awal navigasi cepat bagi admin yang ingin menambah unit kamar baru atau merapikan daftar master fasilitas terlebih dahulu.
- Manfaat & Dampak: Kalau `<x-toast />` dihapus, pesan sukses atau gagal dari `KamarController` (seperti hasil ubah status atau restore) tetap tersimpan di session flash namun tidak pernah muncul ke layar.

#### Baris 30-108: Empat kartu statistik ringkasan yang bisa diklik sebagai filter
```blade
                    <!-- Stat Cards Ringkasan Status Kamar (Interactive Summary Cards) -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-4 mb-8">
                        <!-- Card 1: Total Kamar -->
                        <button type="button" onclick="filterKamarByStatus('')" class="... {{ !request('status') ? 'ring-4 ring-cyan-500' : '' }}">
                            ...
                            <div class="text-3xl font-black text-black dark:text-white">{{ $stats['total'] ?? 0 }} <span class="text-xs font-bold">Unit</span></div>
                            <div class="flex items-center justify-between ...">
                                <span>Tingkat Hunian</span>
                                <span class="...">{{ $occupancyRate ?? 0 }}%</span>
                            </div>
                        </button>

                        <!-- Card 2: Kamar Tersedia -->
                        <button type="button" onclick="filterKamarByStatus('tersedia')" class="... {{ request('status') === 'tersedia' ? 'ring-4 ring-emerald-500' : '' }}">
                            ...
                            <div class="text-3xl font-black text-black dark:text-white">{{ $stats['tersedia'] ?? 0 }} <span class="text-xs font-bold">Unit</span></div>
                            ...
                        </button>

                        <!-- Card 3: Kamar Terisi -->
                        <button type="button" onclick="filterKamarByStatus('terisi')" class="... {{ request('status') === 'terisi' ? 'ring-4 ring-blue-500' : '' }}">
                            ...
                            <div class="text-3xl font-black text-black dark:text-white">{{ $stats['terisi'] ?? 0 }} <span class="text-xs font-bold">Unit</span></div>
                            ...
                        </button>

                        <!-- Card 4: Kamar Maintenance -->
                        <button type="button" onclick="filterKamarByStatus('maintenance')" class="... {{ request('status') === 'maintenance' ? 'ring-4 ring-amber-500' : '' }}">
                            ...
                            <div class="text-3xl font-black text-black dark:text-white">{{ $stats['maintenance'] ?? 0 }} <span class="text-xs font-bold">Unit</span></div>
                            ...
                        </button>
                    </div>
```
- Arti: Empat tombol berbentuk kartu (Total Kamar, Tersedia, Terisi, Maintenance) dengan warna cyan, emerald, biru, dan amber yang sekaligus berfungsi sebagai pintasan filter status.
- Fungsi: Setiap `<button type="button">` memanggil `filterKamarByStatus(...)` saat diklik. Blade mengecek `request('status')` untuk menyalakan cincin sorotan `ring-4` pada kartu yang sedang aktif. Semua angka dibungkus fallback `?? 0`.
- Kegunaan: Memungkinkan admin langsung menyaring daftar kamar ke status tertentu dengan satu klik pada angka ringkasan, sambil melihat persentase hunian di kartu pertama.
- Manfaat & Dampak: Penggunaan elemen `<button type="button">` alih-alih `<div>` membuat kartu lebih ramah aksesibilitas keyboard (bisa difokus dengan Tab dan diaktifkan dengan Enter/Spasi).

#### Baris 110-142: Baris pill filter status cepat dan tombol switch mode Tabel/Grid
```blade
                    <!-- Quick Status Pills Navigation & Mode Switcher -->
                    <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4 mb-6 pb-4 border-b-2 border-black dark:border-white">
                        <div class="flex flex-wrap items-center gap-2">
                            <span class="text-xs font-black text-slate-700 dark:text-slate-300 uppercase tracking-wide mr-1">Filter Status:</span>
                            <button onclick="filterKamarByStatus('')" class="... {{ !request('status') ? 'bg-black text-white dark:bg-white dark:text-black' : 'bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:text-white' }}">
                                Semua ({{ $stats['total'] ?? 0 }})
                            </button>
                            <button onclick="filterKamarByStatus('tersedia')" class="... {{ request('status') === 'tersedia' ? 'bg-emerald-400 text-black' : '...' }}">
                                🟢 Tersedia ({{ $stats['tersedia'] ?? 0 }})
                            </button>
                            <button onclick="filterKamarByStatus('terisi')" class="... {{ request('status') === 'terisi' ? 'bg-blue-400 text-black' : '...' }}">
                                🔵 Terisi ({{ $stats['terisi'] ?? 0 }})
                            </button>
                            <button onclick="filterKamarByStatus('maintenance')" class="... {{ request('status') === 'maintenance' ? 'bg-amber-400 text-black' : '...' }}">
                                🟡 Maintenance ({{ $stats['maintenance'] ?? 0 }})
                            </button>
                            @if(($stats['deleted'] ?? 0) > 0)
                                <button onclick="filterKamarByStatus('deleted')" class="... {{ request('status') === 'deleted' ? 'bg-rose-500 text-white' : '...' }}">
                                    🗑️ Terhapus ({{ $stats['deleted'] }})
                                </button>
                            @endif
                        </div>

                        <!-- View Mode Toggle -->
                        <div class="flex items-center border-2 border-black dark:border-white bg-slate-100 dark:bg-slate-800 p-1 shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">
                            <button id="btnViewTable" onclick="switchViewMode('table')" class="px-3 py-1 text-xs font-black border border-black dark:border-white bg-white dark:bg-slate-900 text-black dark:text-white shadow-[1px_1px_0px_0px_rgba(0,0,0,1)]">
                                📋 Tabel
                            </button>
                            <button id="btnViewGrid" onclick="switchViewMode('grid')" class="px-3 py-1 text-xs font-black border border-transparent text-slate-600 dark:text-slate-300 hover:text-black dark:hover:text-white">
                                🗺️ Denah/Visual Grid
                            </button>
                        </div>
                    </div>
```
- Arti: Baris navigasi sekunder berisi tombol pill status (ditambah pill `Terhapus` jika ada kamar yang di-soft-delete) di sisi kiri, serta sakelar mode tampilan `Tabel` dan `Denah/Visual Grid` di sisi kanan.
- Fungsi: `@if(($stats['deleted'] ?? 0) > 0)` menyembunyikan tombol sampah ketika belum ada kamar terhapus. Tombol `#btnViewTable` dan `#btnViewGrid` memanggil `switchViewMode('table'|'grid')` yang didefinisikan di baris 408.
- Kegunaan: Memberi akses cepat ke daftar trash kamar dan memungkinkan admin mengganti gaya visual tanpa reload halaman.
- Manfaat & Dampak: Tombol-tombol `<button>` di blok ini tidak menyertakan atribut `type="button"`. Saat ini aman karena tidak berada di dalam tag `<form>`, tetapi jika suatu hari area ini dibungkus `<form>`, klik pill akan memicu submit tak terduga.

#### Baris 144-181: Panel filter dropdown (tipe, status, lantai) dan tombol reset
```blade
                    <!-- Filter Bar Component: Dropdown filter berdasarkan Tipe Kamar, Status Kamar, dan Lantai -->
                    <div class="bg-yellow-100 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none mb-8 flex flex-wrap gap-6 items-center ...">
                        <div class="flex flex-col min-w-[150px]">
                            <label for="filter_tipe" class="admin-label">Tipe Kamar</label>
                            <select id="filter_tipe" class="admin-select-sm" onchange="filterKamar()">
                                <option value="">Semua Tipe</option>
                                <option value="standar" {{ request('tipe') === 'standar' ? 'selected' : '' }}>Standar</option>
                                <option value="deluxe" {{ request('tipe') === 'deluxe' ? 'selected' : '' }}>Deluxe</option>
                                <option value="vip" {{ request('tipe') === 'vip' ? 'selected' : '' }}>VIP</option>
                            </select>
                        </div>
                        <div class="flex flex-col min-w-[150px]">
                            <label for="filter_status" class="admin-label">Status</label>
                            <select id="filter_status" class="admin-select-sm" onchange="filterKamar()">
                                <option value="">Semua Status</option>
                                <option value="tersedia" {{ request('status') === 'tersedia' ? 'selected' : '' }}>Tersedia</option>
                                <option value="terisi" {{ request('status') === 'terisi' ? 'selected' : '' }}>Terisi</option>
                                <option value="maintenance" {{ request('status') === 'maintenance' ? 'selected' : '' }}>Maintenance</option>
                                <option value="deleted" {{ request('status') === 'deleted' ? 'selected' : '' }}>Terhapus (Trash)</option>
                            </select>
                        </div>
                        <div class="flex flex-col min-w-[150px]">
                            <label for="filter_lantai" class="admin-label">Lantai</label>
                            <select id="filter_lantai" class="admin-select-sm" onchange="filterKamar()">
                                <option value="">Semua Lantai</option>
                                @foreach(($allFloors ?? []) as $l)
                                    <option value="{{ $l }}" {{ request('lantai') == $l ? 'selected' : '' }}>Lantai {{ $l }}</option>
                                @endforeach
                            </select>
                        </div>
                        @if(request('tipe') || request('status') || request('lantai'))
                            <div class="flex flex-col justify-end">
                                <a href="{{ route('admin.kamar.index') }}" class="px-3 py-2 text-xs font-black bg-rose-300 hover:bg-rose-400 text-black border-2 border-black shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]">
                                    Reset Filter
                                </a>
                            </div>
                        @endif
                    </div>
```
- Arti: Kotak filter berwarna kuning muda dengan tiga `<select>` (tipe kamar, status, lantai) yang langsung memicu fungsi `filterKamar()` saat nilainya berubah, ditambah tombol merah muda `Reset Filter` bila minimal satu parameter filter aktif.
- Fungsi: Daftar lantai dihasilkan dinamis lewat `@foreach(($allFloors ?? []) as $l)`. Perbandingan `request('lantai') == $l` sengaja longgar (`==`) karena query string HTTP selalu bertipe string (`"1"`) sementara `$l` dari database bisa integer (`1`).
- Kegunaan: Membantu admin menggabungkan filter berlapis, misalnya mencari kamar tipe `vip` yang `tersedia` di `Lantai 2`.
- Manfaat & Dampak: Berbeda dari pill status di atas yang menyembunyikan opsi terhapus saat kosong, dropdown `#filter_status` tetap menyediakan opsi `deleted` setiap saat. Karena filter bekerja via query string (server-side), URL hasil filter bisa di-bookmark atau dibagikan.

#### Baris 183-290: Mode tampilan 1, tabel daftar kamar dan aksi baris
```blade
                    <!-- VIEW MODE 1: Kamar Table Component -->
                    <div id="sectionTable" class="admin-table-container">
                        <table class="admin-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th scope="col" class="admin-table-th">Foto</th>
                                    <th scope="col" class="admin-table-th">No. Kamar</th>
                                    <th scope="col" class="admin-table-th">Lantai</th>
                                    <th scope="col" class="admin-table-th">Tipe</th>
                                    <th scope="col" class="admin-table-th">Fasilitas</th>
                                    <th scope="col" class="admin-table-th">Harga/Bulan</th>
                                    <th scope="col" class="admin-table-th">Status</th>
                                    <th scope="col" class="admin-table-th">Penyewa Aktif</th>
                                    <th scope="col" class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                @forelse($kamar as $k)
                                    <tr class="admin-table-tr" data-tipe="{{ strtolower($k->tipe) }}" data-status="{{ $k->status }}" data-lantai="{{ $k->lantai }}">
                                        <td class="admin-table-td">
                                            <img src="{{ $k->foto_url }}" alt="Kamar {{ $k->nomor_kamar }}" class="w-16 h-12 object-cover ...">
                                        </td>
                                        <td class="admin-table-td font-bold ...">Kamar {{ $k->nomor_kamar }}</td>
                                        <td class="admin-table-td ...">Lantai {{ $k->lantai }}</td>
                                        <td class="admin-table-td capitalize ...">{{ $k->tipe }}</td>
                                        <td class="admin-table-td">
                                            <div class="flex flex-wrap gap-1.5 max-w-[200px]">
                                                @foreach($k->fasilitas as $f)
                                                    <span class="px-2 py-0.5 text-[10px] font-black bg-cyan-300 ...">{{ $f->nama }}</span>
                                                @endforeach
                                            </div>
                                        </td>
                                        <td class="admin-table-td font-extrabold ...">Rp {{ number_format($k->harga_bulan, 0, ',', '.') }}</td>
                                        <td class="admin-table-td">
                                            @if($k->status === 'tersedia')
                                                <span class="admin-badge admin-badge-success">Tersedia</span>
                                            @elseif($k->status === 'terisi')
                                                <span class="admin-badge admin-badge-info">Terisi</span>
                                            @else
                                                <span class="admin-badge admin-badge-warning">Maintenance</span>
                                            @endif
                                        </td>
                                        <td class="admin-table-td">
                                            @if($k->penyewaAktif)
                                                <a href="{{ route('admin.penyewa.show', $k->penyewaAktif->id) }}" class="text-blue-600 ...">
                                                    {{ $k->penyewaAktif?->user?->nama ?? 'N/A' }}
                                                </a>
                                            @else
                                                <span class="text-slate-400 ... italic text-xs">Belum terisi</span>
                                            @endif
                                        </td>
                                        <td class="admin-table-td">
                                            <div class="flex items-center gap-3">
                                                @if($k->trashed())
                                                    <form action="{{ route('admin.kamar.restore', $k->id) }}" method="POST" class="inline">
                                                        @csrf
                                                        <button type="submit" class="... bg-emerald-600 ...">Restore</button>
                                                    </form>
                                                @else
                                                    <a href="{{ route('admin.kamar.show', $k->id) }}" class="...">Detail</a>
                                                    <a href="{{ route('admin.kamar.edit', $k->id) }}" class="...">Edit</a>
                                                    <!-- Ubah Status Dropdown -->
                                                    <form action="{{ route('admin.kamar.updateStatus', $k->id) }}" method="POST" class="inline">
                                                        @csrf
                                                        @method('PATCH')
                                                        <select name="status" onchange="this.form.submit()" class="admin-select-sm !py-1 !px-2 text-[10px]">
                                                            <option value="tersedia" {{ $k->status === 'tersedia' ? 'selected' : '' }}>Tersedia</option>
                                                            <option value="terisi" {{ $k->status === 'terisi' ? 'selected' : '' }}>Terisi</option>
                                                            <option value="maintenance" {{ $k->status === 'maintenance' ? 'selected' : '' }}>Maintenance</option>
                                                        </select>
                                                    </form>
                                                @endif
                                            </div>
                                        </td>
                                    </tr>
                                @empty
                                    <tr>
                                        <td colspan="9" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada data kamar kost.</td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>
```
- Arti: Menampilkan tabel 9 kolom untuk seluruh kamar pada halaman aktif, termasuk thumbnail foto, daftar tag fasilitas, link penyewa aktif, dan kolom aksi yang berubah tergantung apakah kamar sedang berada di trash.
- Fungsi: `$k->foto_url` memanggil accessor `Kamar::getFotoUrlAttribute()`. Loop `@foreach($k->fasilitas as $f)` merender badge nama fasilitas (mengandalkan eager loading dari controller agar tidak kena N+1 query). Di kolom aksi, `@if($k->trashed())` memeriksa status `SoftDeletes` untuk memunculkan form POST `admin.kamar.restore`; jika aktif, tampil link `Detail`, `Edit`, dan `<form>` kecil dengan `@csrf` serta `@method('PATCH')` yang langsung disubmit begitu nilai `<select name="status">` berubah.
- Kegunaan: Memberi admin antarmuka operasional padat untuk mengecek rincian kamar sekaligus mengganti status (misalnya dari `terisi` ke `tersedia` setelah penyewa checkout dan kamar dibersihkan) tanpa membuka halaman edit.
- Manfaat & Dampak: Karena `onchange="this.form.submit()"` langsung menembak PATCH tanpa modal konfirmasi, salah pilih status (misalnya tak sengaja mengubah kamar berpenghuni menjadi `tersedia`) langsung dikirim ke server dan bergantung sepenuhnya pada validasi bisnis di `KamarController::updateStatus`.

#### Baris 292-374: Mode tampilan 2, denah visual grid per lantai
```blade
                    <!-- VIEW MODE 2: Denah Visual Grid Section (Per Lantai Breakdown) -->
                    <div id="sectionGrid" class="hidden space-y-8">
                        @forelse(($allKamarGrouped ?? []) as $lantai => $kamarsInFloor)
                            <div class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-6 ...">
                                <div class="flex items-center justify-between mb-4 border-b-2 border-black dark:border-white pb-3">
                                    <h4 class="text-base font-black text-black dark:text-white flex items-center gap-2">
                                        <span>🏢 Lantai {{ $lantai }}</span>
                                        <span class="text-xs font-bold px-2 py-0.5 border border-black dark:border-white bg-yellow-300 text-black">
                                            {{ $kamarsInFloor->count() }} Unit
                                        </span>
                                    </h4>
                                    <div class="flex gap-3 text-xs font-black">
                                        <span class="text-emerald-600 dark:text-emerald-400">🟢 {{ $kamarsInFloor->where('status', 'tersedia')->count() }} Tersedia</span>
                                        <span class="text-blue-600 dark:text-blue-400">🔵 {{ $kamarsInFloor->where('status', 'terisi')->count() }} Terisi</span>
                                        <span class="text-amber-600 dark:text-amber-400">🟡 {{ $kamarsInFloor->where('status', 'maintenance')->count() }} Maint.</span>
                                    </div>
                                </div>

                                <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
                                    @foreach($kamarsInFloor as $km)
                                        <div class="border-3 border-black dark:border-white p-4 ... bg-white dark:bg-slate-800 flex flex-col justify-between space-y-3">
                                            ...
                                            <h5 class="text-lg font-black text-black dark:text-white">{{ $km->nomor_kamar }}</h5>
                                            <span class="...">{{ $km->tipe }}</span>
                                            ...
                                            <!-- Badge status & harga & penyewa aktif -->
                                            <div class="flex items-center justify-between border-t-2 border-black dark:border-white pt-2 text-[10px] font-black">
                                                <a href="{{ route('admin.kamar.show', $km->id) }}" class="...">Detail &rarr;</a>
                                                <form action="{{ route('admin.kamar.updateStatus', $km->id) }}" method="POST" class="inline">
                                                    @csrf
                                                    @method('PATCH')
                                                    <select name="status" onchange="this.form.submit()" class="admin-select-sm !py-0.5 !px-1 text-[10px] bg-slate-100 dark:bg-slate-900">
                                                        <option value="tersedia" {{ $km->status === 'tersedia' ? 'selected' : '' }}>Tersedia</option>
                                                        <option value="terisi" {{ $km->status === 'terisi' ? 'selected' : '' }}>Terisi</option>
                                                        <option value="maintenance" {{ $km->status === 'maintenance' ? 'selected' : '' }}>Maintenance</option>
                                                    </select>
                                                </form>
                                            </div>
                                        </div>
                                    @endforeach
                                </div>
                            </div>
                        @empty
                            <div class="p-8 text-center text-slate-400 italic border-2 border-black">Belum ada kamar terdaftar.</div>
                        @endforelse
                    </div>
```
- Arti: Wadah denah grid yang awalnya disembunyikan (`hidden`). Setiap lantai mendapat satu panel besar berisi jumlah unit total, hitungan status per lantai, dan kartu-kartu kamar (1 sampai 4 kolom) lengkap dengan harga, nama penyewa, tautan detail, serta dropdown ubah status.
- Fungsi: Melakukan loop pada `$allKamarGrouped` (Collection hasil `groupBy('lantai')`). Hitungan per status memakai method Collection in-memory `->where('status', ...)->count()`, jadi tidak memicu query database tambahan.
- Kegunaan: Memberi pandangan tata letak kamar berdasarkan lantai supaya admin gampang melihat lantai mana yang masih kosong tanpa terpotong paginasi.
- Manfaat & Dampak: Kedua DOM (`#sectionTable` dan `#sectionGrid`) selalu dirender oleh Blade sekaligus lalu disembunyikan dengan CSS `hidden`. Pada mode grid, tidak ada pengecekan `$km->trashed()` (berbeda dari mode tabel) dan tidak ada tombol `Edit` langsung. Selain itu, kelas `border-3` di baris 312 hanya valid di Tailwind v4 (bukan skala default Tailwind v3 yang hanya menyediakan `border`, `border-2`, `border-4`).

#### Baris 376-384: Paginasi mode tabel dan penutup container
```blade
                    <!-- Pagination (Table Mode) -->
                    <div id="sectionPagination" class="mt-6">
                        {{ $kamar->links('vendor.pagination.neo-brutalist') }}
                    </div>

                </div>
            </div>
        </div>
    </div>
```
- Arti: Menampilkan tombol paginasi kustom `neo-brutalist` di dalam `<div id="sectionPagination">` lalu menutup kartu utama dan wrapper halaman.
- Fungsi: `id="sectionPagination"` dipakai `switchViewMode()` agar kontrol halaman otomatis ikut hilang saat admin berpindah ke mode grid.
- Kegunaan: Memecah daftar kamar dalam mode tabel agar tidak terlalu panjang.
- Manfaat & Dampak: Bila `id="sectionPagination"` diubah tanpa memperbarui skrip di baris 411, paginasi akan tetap nongol di bawah mode grid walau grid menampilkan semua lantai sekaligus.

#### Baris 386-446: Skrip inline filter query string dan pengingat mode tampilan
```javascript
    <!-- Server-side filtering & View Switcher script -->
    <script>
        function filterKamarByStatus(status) {
            const el = document.getElementById('filter_status');
            if (el) el.value = status;
            filterKamar();
        }

        function filterKamar() {
            const tipe = document.getElementById('filter_tipe')?.value;
            const status = document.getElementById('filter_status')?.value;
            const lantai = document.getElementById('filter_lantai')?.value;
            
            const url = new URL(window.location.href);
            if (tipe) url.searchParams.set('tipe', tipe); else url.searchParams.delete('tipe');
            if (status) url.searchParams.set('status', status); else url.searchParams.delete('status');
            if (lantai) url.searchParams.set('lantai', lantai); else url.searchParams.delete('lantai');
            url.searchParams.set('page', '1');
            
            window.location.href = url.pathname + url.search;
        }

        function switchViewMode(mode) {
            const tableSec = document.getElementById('sectionTable');
            const gridSec = document.getElementById('sectionGrid');
            const pagSec = document.getElementById('sectionPagination');
            const btnTable = document.getElementById('btnViewTable');
            const btnGrid = document.getElementById('btnViewGrid');

            if (!tableSec || !gridSec) return;

            if (mode === 'grid') {
                tableSec.classList.add('hidden');
                gridSec.classList.remove('hidden');
                if (pagSec) pagSec.classList.add('hidden');
                
                btnGrid?.classList.add('bg-white', 'dark:bg-slate-900', 'text-black', 'dark:text-white', 'border', 'border-black', 'dark:border-white', 'shadow-[1px_1px_0px_0px_rgba(0,0,0,1)]');
                btnTable?.classList.remove('bg-white', 'dark:bg-slate-900', 'text-black', 'dark:text-white', 'border', 'border-black', 'dark:border-white', 'shadow-[1px_1px_0px_0px_rgba(0,0,0,1)]');
                btnTable?.classList.add('border-transparent', 'text-slate-600', 'dark:text-slate-300');
                localStorage.setItem('kamar_view_mode', 'grid');
            } else {
                tableSec.classList.remove('hidden');
                gridSec.classList.add('hidden');
                if (pagSec) pagSec.classList.remove('hidden');

                btnTable?.classList.add('bg-white', 'dark:bg-slate-900', 'text-black', 'dark:text-white', 'border', 'border-black', 'dark:border-white', 'shadow-[1px_1px_0px_0px_rgba(0,0,0,1)]');
                btnGrid?.classList.remove('bg-white', 'dark:bg-slate-900', 'text-black', 'dark:text-white', 'border', 'border-black', 'dark:border-white', 'shadow-[1px_1px_0px_0px_rgba(0,0,0,1)]');
                btnGrid?.classList.add('border-transparent', 'text-slate-600', 'dark:text-slate-300');
                localStorage.setItem('kamar_view_mode', 'table');
            }
        }

        // Restore user view preference
        document.addEventListener('DOMContentLoaded', () => {
            const savedMode = localStorage.getItem('kamar_view_mode');
            if (savedMode === 'grid') {
                switchViewMode('grid');
            }
        });
    </script>
</x-app-layout>
```
- Arti: Tiga fungsi global (`filterKamarByStatus`, `filterKamar`, `switchViewMode`) untuk memperbarui parameter URL dan mengganti tampilan antara tabel serta grid, ditambah listener `DOMContentLoaded` untuk memulihkan pilihan terakhir dari `localStorage`.
- Fungsi: `filterKamar()` membangun objek `URL`, mengisi atau menghapus `tipe`, `status`, dan `lantai`, lalu selalu mereset `page` ke `'1'` sebelum mengarahkan browser ke `url.pathname + url.search`. `switchViewMode()` menukar kelas `hidden` dan gaya tombol aktif, lalu menyimpan kunci `'kamar_view_mode'`.
- Kegunaan: Mengembalikan admin ke halaman 1 setiap kali filter berubah (mencegah halaman kosong saat sedang di halaman 3 lalu mempersempit filter) dan mengingat apakah admin lebih suka mode denah saat halaman dimuat ulang.
- Manfaat & Dampak: Di `switchViewMode`, saat `btnGrid` atau `btnTable` diaktifkan kembali, kelas `border-transparent` dan `text-slate-600` tidak dihapus dengan `classList.remove(...)`, sehingga bergantung pada urutan deklarasi CSS agar warna aktif menang. Perhatikan pula tag `<script>` ini ditaruh inline (tidak dibungkus `@push('scripts')`), sehingga posisinya berada di tengah `<body>` bukan di bawah layout.

**Catatan Baris Kritis**
- Baris 270-278 & 357-365: Dropdown ubah status kamar langsung men-submit request `PATCH` lewat `onchange="this.form.submit()"` tanpa dialog konfirmasi. Keamanan transisi status (misalnya melarang mengubah kamar yang masih punya penyewa aktif) sepenuhnya bergantung pada `KamarController::updateStatus`.
- Baris 255-261 vs 294-374: Mode tabel memeriksa `$k->trashed()` dan menampilkan tombol `Restore`, sedangkan mode grid tidak melakukannya; controller harus tetap memastikan kamar terhapus tidak bocor ke `$allKamarGrouped`.
- Baris 399-405: Navigasi memakai `url.pathname + url.search` (path relatif asal yang sama) dan mereset `page=1`, aman dari open redirect dan aman dari bug halaman paginasi kosong.
- Baris 422-433: `switchViewMode` tidak menghapus kelas `border-transparent` dan `text-slate-600` dari tombol yang baru diaktifkan.

---

## `resources/views/admin/kamar/create.blade.php` (135 baris)

**Konteks File**
Halaman formulir pembuatan unit kamar baru yang dikembalikan oleh `App\Http\Controllers\Admin\KamarController::create()` dengan variabel `$fasilitas`. File ini menyisipkan dua partial sekaligus: `admin.kamar.partials.facilities-checkboxes` untuk daftar centang fasilitas dan `admin.kamar.partials.facility-modal` untuk modal CRUD master fasilitas via AJAX (keduanya diberi `'kamar' => null`).

### Bedah Per Baris / Blok Kode

#### Baris 1-33: Layout, header, tombol kembali, dan blok error validasi
```blade
<x-app-layout>
    <x-toast />
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Tambah Kamar Baru') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">
                    
                    <div class="mb-8 flex justify-between items-center">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Form Tambah Kamar</h3>
                            <p class="admin-subtitle">Masukkan detail data unit kamar kost beserta fasilitas pendukungnya.</p>
                        </div>
                        <a href="{{ route('admin.kamar.index') }}" class="text-sm font-bold text-blue-600 ...">&larr; Kembali</a>
                    </div>

                    <!-- Display Validation Errors -->
                    @if ($errors->any())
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
- Arti: Membuka layout dengan `<x-toast />`, mempersempit lebar kartu menjadi `max-w-4xl` agar formulir nyaman dibaca, lalu merender kotak merah berisi seluruh pesan error validasi Laravel jika `$errors->any()` benar.
- Fungsi: `ViewErrorBag` (`$errors`) diisi otomatis oleh Laravel saat validasi di `KamarController::store()` gagal dan melakukan redirect balik.
- Kegunaan: Memberi umpan balik jelas field mana yang tidak lolos validasi (misalnya nomor kamar duplikat atau foto melebihi 2MB).
- Manfaat & Dampak: Di modul penyewa dan reservasi kotak error ini ditangani oleh `<x-flash-message />`, sedangkan di modul kamar ditulis manual. Kalau gaya alert diubah di satu tempat, halaman ini harus ikut diperbarui manual.

#### Baris 34-81: Pembuka form multipart dan seksi 1 (Spesifikasi Kamar)
```blade
                    <form action="{{ route('admin.kamar.store') }}" method="POST" enctype="multipart/form-data" class="space-y-8">
                        @csrf

                        <!-- Section 1: Informasi Unit Kamar -->
                        <div class="border-b border-slate-100 dark:border-slate-700/50 pb-6">
                            <h4 class="admin-section-title">1. Spesifikasi Kamar</h4>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <div>
                                    <label for="nomor_kamar" class="admin-label">Nomor Kamar</label>
                                    <input id="nomor_kamar" name="nomor_kamar" type="text" class="admin-input" value="{{ old('nomor_kamar') }}" placeholder="Contoh: 101, 102" required autofocus />
                                </div>
                                <div>
                                    <label for="lantai" class="admin-label">Lantai</label>
                                    <input id="lantai" name="lantai" type="number" class="admin-input" value="{{ old('lantai', 1) }}" min="1" required />
                                </div>
                                <div>
                                    <label for="tipe" class="admin-label">Tipe Kamar</label>
                                    <select id="tipe" name="tipe" class="admin-select" required>
                                        <option value="standar" {{ old('tipe') == 'standar' ? 'selected' : '' }}>Standar</option>
                                        <option value="deluxe" {{ old('tipe') == 'deluxe' ? 'selected' : '' }}>Deluxe</option>
                                        <option value="vip" {{ old('tipe') == 'vip' ? 'selected' : '' }}>VIP</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="luas_m2" class="admin-label">Luas Kamar (m²)</label>
                                    <input id="luas_m2" name="luas_m2" type="number" step="0.01" class="admin-input" value="{{ old('luas_m2') }}" placeholder="Contoh: 12.5" required />
                                </div>
                                <div>
                                    <label for="harga_bulan_display" class="admin-label">Harga per Bulan (Rp)</label>
                                    <input type="hidden" name="harga_bulan" id="harga_bulan" value="{{ old('harga_bulan') }}">
                                    <input id="harga_bulan_display" type="text" class="admin-input rupiah-input" data-target="harga_bulan" value="{{ old('harga_bulan') }}" placeholder="Contoh: 750.000" required />
                                </div>
                                <div>
                                    <label for="status" class="admin-label">Status Awal Kamar</label>
                                    <select id="status" name="status" class="admin-select">
                                        <option value="tersedia" {{ old('status') == 'tersedia' ? 'selected' : '' }}>Tersedia</option>
                                        <option value="terisi" {{ old('status') == 'terisi' ? 'selected' : '' }}>Terisi</option>
                                        <option value="maintenance" {{ old('status') == 'maintenance' ? 'selected' : '' }}>Maintenance</option>
                                    </select>
                                </div>
                            </div>
                        </div>
```
- Arti: Membuka form POST ke `admin.kamar.store` dengan dukungan upload file (`enctype="multipart/form-data"`) dan token `@csrf`, lalu menampilkan 6 field spesifikasi dalam grid 2 kolom.
- Fungsi: `old(...)` mempertahankan isian admin bila validasi gagal (dengan default lantai `1`). Untuk harga per bulan, dipakai pasangan dua input: `#harga_bulan_display` (kelas `.rupiah-input`, `data-target="harga_bulan"`, tanpa atribut `name`) yang diformat bertitik oleh skrip global di `resources/views/layouts/app.blade.php` baris 172, dan `#harga_bulan` (`type="hidden"`, `name="harga_bulan"`) yang mengirim angka bersih ke server. `luas_m2` memakai `step="0.01"` agar menerima pecahan seperti `12.5`.
- Kegunaan: Mengumpulkan data inti unit kamar dalam format yang enak dibaca manusia (`750.000`) sekaligus aman diolah database (`750000`).
- Manfaat & Dampak: Jika `enctype="multipart/form-data"` dihapus, browser tidak mengirim biner foto melainkan hanya nama filenya saja. Jika atribut `data-target="harga_bulan"` atau kelas `rupiah-input` terhapus, input hidden `harga_bulan` akan tetap kosong saat form disubmit.

#### Baris 83-98: Seksi 2 (Upload foto dan deskripsi)
```blade
                        <!-- Section 2: Foto & Deskripsi -->
                        <div class="border-b border-slate-100 dark:border-slate-700/50 pb-6">
                            <h4 class="admin-section-title">2. Tampilan & Deskripsi</h4>
                            <div class="grid grid-cols-1 gap-6">
                                <!-- Upload Foto -->
                                <div>
                                    <label for="foto" class="admin-label">Foto Kamar (Maksimal 2MB - JPG/JPEG/PNG/WEBP)</label>
                                    <input id="foto" name="foto" type="file" class="w-full text-sm text-slate-500 ... file:bg-yellow-400 ..." accept="image/*" />
                                </div>
                                <!-- Deskripsi -->
                                <div>
                                    <label for="deskripsi" class="admin-label">Deskripsi Kamar</label>
                                    <textarea id="deskripsi" name="deskripsi" class="admin-textarea" placeholder="Detail kondisi kamar, fasilitas spesifik, dll...">{{ old('deskripsi') }}</textarea>
                                </div>
                            </div>
                        </div>
```
- Arti: Input file untuk mengunggah foto kamar (opsional) dengan tombol file bergaya kuning neo-brutalist, serta `<textarea>` untuk deskripsi bebas.
- Fungsi: `accept="image/*"` memfilter dialog pemilih file OS agar menampilkan gambar. Nilai lama deskripsi dipulihkan lewat `old('deskripsi')`.
- Kegunaan: Melengkapi katalog kamar yang akan tampil baik di halaman admin maupun landing page publik.
- Manfaat & Dampak: `accept="image/*"` cuma petunjuk UI di browser (tidak membatasi ukuran 2MB atau format hanya JPG/PNG/WEBP), jadi validasi MIME dan batas ukuran wajib tetap dijaga di `KamarController::store()`. Juga karena aturan keamanan browser, input `type="file"` tidak bisa dipulihkan dengan `old()`.

#### Baris 100-135: Seksi 3 (Fasilitas terpasang), tombol aksi, dan include modal
```blade
                        <!-- Section 3: Fasilitas Kamar -->
                        <div class="pb-6">
                            <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-4">
                                <div>
                                    <h4 class="admin-section-title !mb-0">3. Fasilitas Terpasang</h4>
                                    <p class="text-xs text-slate-400 dark:text-slate-500">Centang fasilitas yang terpasang di kamar ini.</p>
                                </div>
                                <button type="button" id="btn-add-facility" class="admin-btn-primary !py-1.5 !px-3 text-xs">
                                    + Tambah Fasilitas Baru
                                </button>
                            </div>
                            
                            <div id="facilities-list-container" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
                                @include('admin.kamar.partials.facilities-checkboxes', ['fasilitas' => $fasilitas, 'kamar' => null])
                            </div>
                        </div>

                        <!-- Action Buttons -->
                        <div class="flex justify-end gap-4 mt-8">
                            <a href="{{ route('admin.kamar.index') }}" class="admin-btn-secondary">
                                Batal
                            </a>
                            <button type="submit" class="admin-btn-primary">
                                Simpan Kamar
                            </button>
                        </div>
                    </form>

                </div>
            </div>
        </div>
    </div>

    <!-- Reusable Partial Modal & Script -->
    @include('admin.kamar.partials.facility-modal', ['kamar' => null])
</x-app-layout>
```
- Arti: Menampilkan grid checkbox fasilitas, tombol `+ Tambah Fasilitas Baru` (`#btn-add-facility`), tombol `Batal`/`Simpan Kamar`, lalu meletakkan partial modal fasilitas di luar tag `<form>` utama.
- Fungsi: `#btn-add-facility` dan `#facilities-list-container` menjadi hook DOM wajib yang dicari oleh skrip di `facility-modal.blade.php`. Meletakkan `@include('admin.kamar.partials.facility-modal', ...)` **di luar** `<form>` kamar mencegah HTML nested form (form di dalam form tidak valid menurut spesifikasi HTML dan akan merusak submit tombol).
- Kegunaan: Mengizinkan admin menambah master fasilitas baru di tengah pengisian form kamar tanpa kehilangan data kamar yang sudah diketik.
- Manfaat & Dampak: Tidak ada pelindung double-submit pada tombol `Simpan Kamar` (berbeda dengan form penyewa yang memakai `onsubmit` disable). Jika admin mengklik dua kali dengan cepat saat upload foto lambat, dua request POST dikirim sekaligus (menunggu proteksi aturan `unique:kamar,nomor_kamar` di backend).

**Catatan Baris Kritis**
- Baris 34-35: `enctype="multipart/form-data"` dan `@csrf` wajib ada agar unggah foto berhasil dan tidak ditolak middleware CSRF (419). Belum ada proteksi double-submit di sisi klien.
- Baris 68-69: Pola dual input `harga_bulan` (hidden) dan `harga_bulan_display` (`.rupiah-input`) bergantung pada listener JS di `resources/views/layouts/app.blade.php` baris 172; jika JS gagal dimuat, input hidden tetap kosong.
- Baris 134: Partial `facility-modal` wajib tetap berada di luar `<form>` utama agar tidak terjadi nested `<form>`.

---

## `resources/views/admin/kamar/edit.blade.php` (140 baris)

**Konteks File**
Halaman ubah data kamar yang dikembalikan oleh `App\Http\Controllers\Admin\KamarController::edit()` dengan variabel `$kamar` dan `$fasilitas`. Strukturnya nyaris identik dengan `create.blade.php`, dengan tambahan method spoofing `PUT`, pratinjau foto saat ini, konversi `intval()` pada harga, serta pengiriman objek `$kamar` ke kedua partial fasilitas.

### Bedah Per Baris / Blok Kode

#### Baris 1-37: Layout, header, kotak error validasi, dan form PUT
```blade
<x-app-layout>
    <x-toast />
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Edit Data Kamar') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">
                    
                    <div class="mb-8 flex justify-between items-center">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Form Edit Kamar</h3>
                            <p class="admin-subtitle">Perbarui informasi spesifikasi, fasilitas, foto, atau status unit Kamar {{ $kamar->nomor_kamar }}.</p>
                        </div>
                        <a href="{{ route('admin.kamar.index') }}" class="text-sm font-bold text-blue-600 ...">&larr; Kembali</a>
                    </div>

                    @if ($errors->any())
                        <div class="mb-6 p-4 bg-red-400 ...">
                            ...
                            @foreach ($errors->all() as $error)
                                <li>{{ $error }}</li>
                            @endforeach
                        </div>
                    @endif

                    <form action="{{ route('admin.kamar.update', $kamar->id) }}" method="POST" enctype="multipart/form-data" class="space-y-8">
                        @csrf
                        @method('PUT')
```
- Arti: Membuka halaman edit yang menampilkan nomor kamar di subjudul, kotak error validasi, dan form POST ke `admin.kamar.update` yang disamarkan menjadi HTTP `PUT`.
- Fungsi: Karena form HTML standar hanya mendukung GET dan POST, `@method('PUT')` menyisipkan `<input type="hidden" name="_method" value="PUT">` agar Laravel Router mengarahkan request ke method `update()`.
- Kegunaan: Memperbarui spesifikasi kamar tertentu tanpa membuat record baru.
- Manfaat & Dampak: Jika `@method('PUT')` dihapus, Laravel akan menolak request dengan status `405 Method Not Allowed`.

#### Baris 38-82: Seksi 1 (Spesifikasi Kamar terisi nilai lama dan `intval`)
```blade
                        <!-- Section 1: Informasi Unit Kamar -->
                        <div class="border-b border-slate-100 dark:border-slate-700/50 pb-6">
                            <h4 class="admin-section-title">1. Spesifikasi Kamar</h4>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <div>
                                    <label for="nomor_kamar" class="admin-label">Nomor Kamar</label>
                                    <input id="nomor_kamar" name="nomor_kamar" type="text" class="admin-input" value="{{ old('nomor_kamar', $kamar->nomor_kamar) }}" required />
                                </div>
                                <div>
                                    <label for="lantai" class="admin-label">Lantai</label>
                                    <input id="lantai" name="lantai" type="number" class="admin-input" value="{{ old('lantai', $kamar->lantai) }}" min="1" required />
                                </div>
                                <div>
                                    <label for="tipe" class="admin-label">Tipe Kamar</label>
                                    <select id="tipe" name="tipe" class="admin-select" required>
                                        <option value="standar" {{ old('tipe', $kamar->tipe) == 'standar' ? 'selected' : '' }}>Standar</option>
                                        <option value="deluxe" {{ old('tipe', $kamar->tipe) == 'deluxe' ? 'selected' : '' }}>Deluxe</option>
                                        <option value="vip" {{ old('tipe', $kamar->tipe) == 'vip' ? 'selected' : '' }}>VIP</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="luas_m2" class="admin-label">Luas Kamar (m²)</label>
                                    <input id="luas_m2" name="luas_m2" type="number" step="0.01" class="admin-input" value="{{ old('luas_m2', $kamar->luas_m2) }}" required />
                                </div>
                                <div>
                                    <label for="harga_bulan_display" class="admin-label">Harga per Bulan (Rp)</label>
                                    <input type="hidden" name="harga_bulan" id="harga_bulan" value="{{ old('harga_bulan', intval($kamar->harga_bulan)) }}">
                                    <input id="harga_bulan_display" type="text" class="admin-input rupiah-input" data-target="harga_bulan" value="{{ old('harga_bulan', intval($kamar->harga_bulan)) }}" required />
                                </div>
                                <div>
                                    <label for="status" class="admin-label">Status Kamar</label>
                                    <select id="status" name="status" class="admin-select">
                                        <option value="tersedia" {{ old('status', $kamar->status) == 'tersedia' ? 'selected' : '' }}>Tersedia</option>
                                        <option value="terisi" {{ old('status', $kamar->status) == 'terisi' ? 'selected' : '' }}>Terisi</option>
                                        <option value="maintenance" {{ old('status', $kamar->status) == 'maintenance' ? 'selected' : '' }}>Maintenance</option>
                                    </select>
                                </div>
                            </div>
                        </div>
```
- Arti: Enam field spesifikasi yang sama seperti halaman tambah, tetapi sudah terisi nilai eksisting dari `$kamar` sebagai argumen kedua `old()`.
- Fungsi: `old('field', $kamar->field)` memprioritaskan input session terakhir (jika baru saja gagal validasi), baru mengambil nilai database. Pada `harga_bulan` (baris 69-70), `intval()` membuang ekor desimal `.00` dari tipe kolom `DECIMAL` MySQL (misalnya `"750000.00"` menjadi `750000`).
- Kegunaan: Membiarkan admin mengubah satu field saja tanpa harus mengetik ulang seluruh informasi kamar.
- Manfaat & Dampak: Pemakaian `intval()` mencegah bug klasik formatter rupiah yang menghapus semua karakter non-digit: tanpa `intval()`, `"750000.00"` akan dibaca sebagai `75000000` (75 juta rupiah, naik 100 kali lipat!).

#### Baris 84-103: Seksi 2 (Pratinjau foto saat ini, ganti foto, dan deskripsi)
```blade
                        <!-- Section 2: Foto & Deskripsi -->
                        <div class="border-b border-slate-100 dark:border-slate-700/50 pb-6">
                            <h4 class="admin-section-title">2. Tampilan & Deskripsi</h4>
                            <div class="grid grid-cols-1 gap-6">
                                <!-- Upload Foto -->
                                <div>
                                    <label class="admin-label">Foto Kamar Saat Ini</label>
                                    <div class="my-3">
                                        <img src="{{ $kamar->foto_url }}" alt="Preview" class="w-40 h-28 object-cover rounded-none shadow-[2px_2px_0px_0px_#000000] border-2 border-black dark:border-white">
                                    </div>
                                    <label for="foto" class="admin-label">Ganti Foto Baru (Maksimal 2MB - JPG/JPEG/PNG/WEBP - Kosongkan jika tidak diganti)</label>
                                    <input id="foto" name="foto" type="file" class="w-full text-sm text-slate-500 ... file:bg-yellow-400 ..." accept="image/*" />
                                </div>
                                <!-- Deskripsi -->
                                <div>
                                    <label for="deskripsi" class="admin-label">Deskripsi Kamar</label>
                                    <textarea id="deskripsi" name="deskripsi" class="admin-textarea" placeholder="Detail kondisi kamar, fasilitas spesifik, dll...">{{ old('deskripsi', $kamar->deskripsi) }}</textarea>
                                </div>
                            </div>
                        </div>
```
- Arti: Menampilkan gambar thumbnail foto kamar yang sedang tersimpan, diikuti input file opsional untuk menggantinya dan textarea deskripsi yang sudah terisi.
- Fungsi: `src="{{ $kamar->foto_url }}"` memakai accessor model (yang juga menangani gambar placeholder bawaan bila kamar belum punya foto). Jika input file dibiarkan kosong, `KamarController::update()` mempertahankan foto lama.
- Kegunaan: Memastikan admin tahu foto apa yang sedang terpasang sebelum memutuskan menggantinya.
- Manfaat & Dampak: Belum ada pratinjau instan di browser (`FileReader` / `URL.createObjectURL`) setelah admin memilih foto baru, dan belum ada opsi menghapus foto tanpa menggantinya dengan file lain.

#### Baris 105-140: Seksi 3 (Fasilitas terpasang), tombol simpan, dan include modal
```blade
                        <!-- Section 3: Fasilitas Kamar -->
                        <div class="pb-6">
                            <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-4">
                                <div>
                                    <h4 class="admin-section-title !mb-0">3. Fasilitas Terpasang</h4>
                                    <p class="text-xs text-slate-400 dark:text-slate-500">Centang fasilitas yang terpasang di kamar ini.</p>
                                </div>
                                <button type="button" id="btn-add-facility" class="admin-btn-primary !py-1.5 !px-3 text-xs">
                                    + Tambah Fasilitas Baru
                                </button>
                            </div>
                            
                            <div id="facilities-list-container" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
                                @include('admin.kamar.partials.facilities-checkboxes', ['fasilitas' => $fasilitas, 'kamar' => $kamar])
                            </div>
                        </div>

                        <!-- Action Buttons -->
                        <div class="flex justify-end gap-4 mt-8">
                            <a href="{{ route('admin.kamar.index') }}" class="admin-btn-secondary">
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

    <!-- Reusable Partial Modal & Script -->
    @include('admin.kamar.partials.facility-modal', ['kamar' => $kamar])
</x-app-layout>
```
- Arti: Memuat daftar checkbox fasilitas yang sudah tercentang sesuai relasi `$kamar`, tombol `Batal` dan `Simpan Perubahan`, lalu menyisipkan partial modal fasilitas dengan konteks `$kamar`.
- Fungsi: Mengirim `'kamar' => $kamar` ke `facility-modal` membuat variabel JS `roomId` di baris 86 partial terisi ID kamar ini, sehingga saat daftar fasilitas di-refresh via AJAX (`admin.fasilitas.listHtml?kamar_id=...`), server tahu relasi kamar mana yang sedang diedit.
- Kegunaan: Memelihara status centang fasilitas kamar saat admin menambah, mengedit, atau menghapus master fasilitas dari dalam halaman edit.
- Manfaat & Dampak: Sama seperti `create.blade.php`, tidak ada guard double-submit pada tombol `Simpan Perubahan`. Jika `'kamar' => $kamar` diganti `null`, seluruh checkbox fasilitas yang sudah terpasang akan tampil kosong saat halaman dibuka.

**Catatan Baris Kritis**
- Baris 34-36: `enctype="multipart/form-data"`, `@csrf`, dan `@method('PUT')` wajib utuh agar pembaruan data dan upload foto diterima Laravel.
- Baris 69-70: `intval($kamar->harga_bulan)` mencegah nilai `DECIMAL` seperti `750000.00` berubah menjadi `75000000` saat dibersihkan oleh skrip `.rupiah-input`.
- Baris 118 & 139: Keduanya harus meneruskan `'kamar' => $kamar` agar status centang fasilitas awal dan hasil refresh AJAX tetap sinkron dengan database.

---

## `resources/views/admin/kamar/show.blade.php` (121 baris)

**Konteks File**
Halaman rincian satu unit kamar yang dikembalikan oleh `App\Http\Controllers\Admin\KamarController::show()` dengan variabel `$kamar`. File ini menampilkan foto besar, spesifikasi teknis, penyewa aktif (jika ada), daftar fasilitas terpasang, deskripsi, serta tombol aksi hapus dan edit di bagian bawah.

### Bedah Per Baris / Blok Kode

#### Baris 1-27: Layout, header, tombol kembali, dan kolom kiri foto kamar
```blade
<x-app-layout>
    <x-toast />
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Detail Kamar') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header -->
                    <div class="flex justify-between items-center mb-8 border-b border-slate-100 dark:border-slate-700/50 pb-4">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Detail Unit Kamar</h3>
                            <p class="admin-subtitle">Informasi spesifikasi teknis, fasilitas terpasang, dan status ketersediaan Kamar {{ $kamar->nomor_kamar }}.</p>
                        </div>
                        <a href="{{ route('admin.kamar.index') }}" class="text-sm font-bold text-blue-600 ...">&larr; Kembali ke Daftar</a>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                        <!-- Left: Foto Kamar -->
                        <div>
                            <img src="{{ $kamar->foto_url }}" alt="Foto Kamar {{ $kamar->nomor_kamar }}" class="w-full h-64 object-cover rounded-none shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] border-4 border-black dark:border-white">
                        </div>
```
- Arti: Membuka layout dengan `<x-toast />`, menampilkan judul `Detail Unit Kamar` dan tautan kembali ke daftar, lalu membuka grid 2 kolom dengan foto kamar di sisi kiri (`h-64 object-cover`).
- Fungsi: `{{ $kamar->foto_url }}` membaca URL foto dari accessor model `Kamar` dan `alt` menyisipkan nomor kamar secara ter-escape.
- Kegunaan: Memberi tampilan baca-saja yang bersih sebelum admin memutuskan mengubah atau menghapus kamar.
- Manfaat & Dampak: Pemakaian `object-cover` mencegah foto dengan rasio vertikal atau panorama terlihat gepeng, walau bagian tepi gambar bisa terpotong.

#### Baris 29-78: Kolom kanan, kotak spesifikasi unit dan link penyewa aktif
```blade
                        <!-- Right: Spesifikasi & Status -->
                        <div class="space-y-6">
                            <div>
                                <h4 class="font-bold text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">Spesifikasi Unit</h4>
                                <div class="bg-slate-50/50 dark:bg-slate-900/30 border-2 border-black dark:border-white p-5 rounded-none space-y-4 ...">
                                    <div class="flex justify-between items-center text-sm">
                                        <span class="text-slate-400 font-medium">Nomor Kamar</span>
                                        <span class="font-bold text-slate-800 dark:text-slate-100">Kamar {{ $kamar->nomor_kamar }}</span>
                                    </div>
                                    <div class="flex justify-between items-center text-sm">
                                        <span class="text-slate-400 font-medium">Lantai</span>
                                        <span class="font-bold text-slate-800 dark:text-slate-100">Lantai {{ $kamar->lantai }}</span>
                                    </div>
                                    <div class="flex justify-between items-center text-sm">
                                        <span class="text-slate-400 font-medium">Tipe Kamar</span>
                                        <span class="font-bold text-slate-800 dark:text-slate-100 capitalize">{{ $kamar->tipe }}</span>
                                    </div>
                                    <div class="flex justify-between items-center text-sm">
                                        <span class="text-slate-400 font-medium">Luas Kamar</span>
                                        <span class="font-bold text-slate-800 dark:text-slate-100">{{ $kamar->luas_m2 }} m²</span>
                                    </div>
                                    <div class="flex justify-between items-center text-sm">
                                        <span class="text-slate-400 font-medium">Harga per Bulan</span>
                                        <span class="font-extrabold text-blue-600 dark:text-blue-400">Rp {{ number_format($kamar->harga_bulan, 0, ',', '.') }}</span>
                                    </div>
                                    <div class="flex justify-between items-center text-sm">
                                        <span class="text-slate-400 font-medium">Status Kamar</span>
                                        <div>
                                            @if($kamar->status === 'tersedia')
                                                <span class="admin-badge admin-badge-success">Tersedia</span>
                                            @elseif($kamar->status === 'terisi')
                                                <span class="admin-badge admin-badge-info">Terisi</span>
                                            @else
                                                <span class="admin-badge admin-badge-warning">Maintenance</span>
                                            @endif
                                        </div>
                                    </div>
                                    @if($kamar->penyewaAktif)
                                        <div class="flex justify-between items-center text-sm border-t border-slate-200 dark:border-slate-700 pt-4 mt-2">
                                            <span class="text-slate-400 font-medium">Penyewa Aktif</span>
                                            <span class="font-bold">
                                                <a href="{{ route('admin.penyewa.show', $kamar->penyewaAktif->id) }}" class="text-blue-600 dark:text-blue-400 hover:underline font-black">
                                                    {{ $kamar->penyewaAktif?->user?->nama ?? 'N/A' }}
                                                </a>
                                            </span>
                                        </div>
                                    @endif
                                </div>
                            </div>
```
- Arti: Daftar baris key-value spesifikasi kamar (nomor, lantai, tipe, luas, harga bulanan, badge status) plus baris tautan ke profil penyewa aktif yang hanya muncul jika kamar sedang dihuni.
- Fungsi: Memeriksa `$kamar->status` secara ketat (`===`) dan menyembunyikan baris penyewa lewat `@if($kamar->penyewaAktif)`. Akses nama memakai `?->user?->nama ?? 'N/A'` sebagai jaring pengaman bila record user tidak ada.
- Kegunaan: Memudahkan admin melompat langsung dari halaman detail kamar ke halaman detail penyewa yang sedang menempatinya.
- Manfaat & Dampak: Semua nilai status selain `tersedia` dan `terisi` otomatis masuk cabang `@else` dan diberi label `Maintenance`; jika suatu saat ditambah status baru (misalnya `dipesan`), cabang ini akan salah melabelinya.

#### Baris 79-101: Daftar badge fasilitas kamar dan kotak deskripsi
```blade
                            <!-- Fasilitas -->
                            <div>
                                <h4 class="font-bold text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">Fasilitas Kamar</h4>
                                <div class="flex flex-wrap gap-2">
                                    @forelse($kamar->fasilitas as $f)
                                        <span class="px-3 py-1 text-xs font-black bg-blue-100 dark:bg-slate-800 text-black dark:text-white border-2 border-black dark:border-white rounded-none shadow-[1px_1px_0px_0px_rgba(0,0,0,1)]">
                                            {{ $f->nama }}
                                        </span>
                                    @empty
                                        <span class="text-xs text-slate-400 italic">Belum ada fasilitas khusus terpasang.</span>
                                    @endforelse
                                </div>
                            </div>
                        </div>

                        <!-- Deskripsi -->
                        <div class="md:col-span-2">
                            <h4 class="font-bold text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">Deskripsi Kamar</h4>
                            <div class="bg-white dark:bg-slate-900 border-2 border-black dark:border-white p-5 rounded-none text-sm text-slate-700 dark:text-slate-300 leading-relaxed font-bold">
                                {{ $kamar->deskripsi ?: 'Tidak ada deskripsi tambahan.' }}
                            </div>
                        </div>
                    </div>
```
- Arti: Menampilkan chip fasilitas kamar (atau teks miring jika kosong), lalu kotak deskripsi penuh selebar dua kolom (`md:col-span-2`).
- Fungsi: `@forelse` mengulang relasi many-to-many `$kamar->fasilitas` (hanya menampilkan `$f->nama`, tanpa emoji `$f->emoji`). `?:` mengganti deskripsi kosong/`null` dengan kalimat fallback.
- Kegunaan: Menyajikan informasi lengkap fasilitas dan catatan kamar untuk verifikasi admin.
- Manfaat & Dampak: Karena deskripsi dirender dengan `{{ ... }}` tanpa `nl2br(e(...))` atau kelas `whitespace-pre-line`, baris baru (Enter) yang diketik admin di form akan ditampilkan menyatu menjadi satu paragraf.

#### Baris 103-121: Tombol aksi bawah (Hapus dan Edit Kamar)
```blade
                    <!-- Footer Action Buttons -->
                    <div class="flex justify-end gap-4 mt-10 pt-6 border-t-2 border-black dark:border-white">
                        <form action="{{ route('admin.kamar.destroy', $kamar->id) }}" method="POST" data-confirm="Apakah Anda yakin ingin menghapus kamar ini secara permanen?" data-title="Hapus Kamar">
                            @csrf
                            @method('DELETE')
                            <button type="submit" class="admin-btn-danger">
                                Hapus Kamar
                            </button>
                        </form>
                        <a href="{{ route('admin.kamar.edit', $kamar->id) }}" class="admin-btn-primary">
                            Edit Kamar
                        </a>
                    </div>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Dua tombol di pojok kanan bawah: form DELETE untuk menghapus kamar (dilengkapi atribut `data-confirm` dan `data-title`) dan tautan menuju halaman edit kamar.
- Fungsi: Listener global di `resources/views/layouts/app.blade.php` baris 384 mencegat submit form yang punya `data-confirm` dan menampilkan modal `window.brutalistConfirm`. Karena `data-confirm-danger` tidak diset, default-nya dianggap `true` (gaya tombol bahaya). Saat admin menyetujui, request `DELETE` dikirim ke `admin.kamar.destroy`.
- Kegunaan: Mencegah penghapusan kamar akibat klik tidak sengaja, lalu menyediakan jalan langsung ke mode edit.
- Manfaat & Dampak: Pesan konfirmasi menyebut "menghapus kamar ini secara permanen", padahal model `Kamar` memakai `SoftDeletes` sehingga `KamarController::destroy()` memanggil `$kamar->delete()` (bisa dipulihkan lewat `Restore` di `kamar/index.blade.php`). Namun file foto di `Storage::disk('public')` memang benar-benar langsung dihapus oleh controller sebelum soft delete, jadi foto hilang permanen walau datanya di-restore.

**Catatan Baris Kritis**
- Baris 105-111: Teks `data-confirm` ("secara permanen") tidak sepenuhnya cocok dengan perilaku `KamarController::destroy()` yang melakukan soft delete pada baris database sambil menghapus file foto dari disk `public` secara permanen. Tombol `Hapus Kamar` juga tetap tampil meskipun `$kamar->penyewaAktif` masih ada, jadi perlindungan blokir hapus bergantung pada controller.

---

## `resources/views/admin/kamar/partials/facilities-checkboxes.blade.php` (40 baris)

**Konteks File**
Partial Blade pendek yang dipakai di tiga tempat sekaligus: di-`@include` oleh `admin/kamar/create.blade.php`, di-`@include` oleh `admin/kamar/edit.blade.php`, dan dikembalikan langsung sebagai fragmen HTML oleh `App\Http\Controllers\Admin\FasilitasController::listHtml()` (baris 158) setiap kali daftar fasilitas di-refresh lewat AJAX setelah tambah, edit, atau hapus dari modal.

### Bedah Per Baris / Blok Kode

#### Baris 1-3: Perhitungan ID fasilitas yang harus tercentang (`$selectedIds`)
```blade
@php
    $selectedIds = old('fasilitas', isset($kamar) && $kamar->relationLoaded('fasilitas') ? $kamar->fasilitas->pluck('id')->toArray() : (isset($kamar) ? $kamar->fasilitas()->pluck('id')->toArray() : []));
@endphp
```
- Arti: Menentukan array ID fasilitas mana saja yang harus diberi status `checked` lewat blok `@php` satu baris dengan tiga tingkat prioritas.
- Fungsi:
  1. Jika ada input lama di session (`old('fasilitas')`), pakai itu.
  2. Jika tidak ada dan `$kamar` ada serta relasi `fasilitas` sudah di-eager-load (`relationLoaded('fasilitas')`), ambil `id` dari koleksi di memori.
  3. Jika `$kamar` ada tapi relasi belum dimuat, jalankan query `$kamar->fasilitas()->pluck('id')->toArray()`.
  4. Jika `$kamar` bernilai `null` (halaman `create`), kembalikan array kosong `[]`.
- Kegunaan: Membuat satu partial yang sama bekerja untuk form tambah kamar baru, form edit kamar lama, dan render ulang setelah gagal validasi.
- Manfaat & Dampak: Pengecekan `relationLoaded` menghindari query berulang ketika controller sudah melakukan eager loading. Ada satu kasus tepi: saat admin di halaman `edit` **menghapus centang semua** fasilitas lalu submit dan form gagal validasi, browser tidak mengirim kunci `fasilitas` sama sekali, sehingga `old('fasilitas', ...)` jatuh ke argumen default dan mengembalikan centang lama dari database.

#### Baris 5-21: Loop checkbox fasilitas, emoji, dan badge status nonaktif
```blade
@foreach($fasilitas as $f)
    @php
        $isChecked = in_array($f->id, (array) $selectedIds);
    @endphp
    <div class="flex items-center justify-between p-3 bg-white dark:bg-slate-800 border-2 border-black dark:border-white shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] dark:shadow-[2px_2px_0px_0px_rgba(255,255,255,1)] rounded-none">
        <label class="inline-flex items-center space-x-3 text-sm text-slate-700 dark:text-slate-300 cursor-pointer select-none">
            <input type="checkbox" name="fasilitas[]" value="{{ $f->id }}" class="admin-checkbox" {{ $isChecked ? 'checked' : '' }}>
            <span class="font-bold flex items-center gap-1.5">
                <span class="text-base">
                    {{ $f->emoji }}
                </span>
                {{ $f->nama }}
                @if(!$f->is_active)
                    <span class="text-[9px] px-1 py-0.5 bg-red-100 text-red-800 dark:bg-red-950 dark:text-red-200 border border-red-400 font-extrabold uppercase">Nonaktif</span>
                @endif
            </span>
        </label>
```
- Arti: Merender satu kartu kecil untuk tiap master fasilitas berisi `<input type="checkbox" name="fasilitas[]">`, emoji, nama fasilitas, dan label merah `Nonaktif` bila `$f->is_active` bernilai falsy.
- Fungsi: `in_array($f->id, (array) $selectedIds)` memakai perbandingan longgar karena nilai dari `old()` bisa berupa string (`"3"`) sementara `$f->id` bertipe integer (`3`). `{{ $f->emoji }}` memanggil accessor `Fasilitas::getEmojiAttribute()`. Nama atribut `fasilitas[]` membuat PHP menerima semua checkbox terpilih sebagai array.
- Kegunaan: Memungkinkan admin memilih banyak fasilitas sekaligus untuk satu kamar, sekaligus tetap melihat fasilitas yang sedang dinonaktifkan di master.
- Manfaat & Dampak: Casting `(array) $selectedIds` mencegah `TypeError` jika suatu saat `old('fasilitas')` bukan array. Karena seluruh label membungkus checkbox, admin bisa mengklik teks nama fasilitas tanpa harus tepat mengenai kotak kecilnya.

#### Baris 23-40: Tombol inline Edit dan Hapus dengan atribut `data-*`
```blade
        <div class="flex items-center gap-2">
            <button type="button" 
                    class="btn-edit-facility text-[11px] font-bold text-blue-600 dark:text-blue-400 hover:underline"
                    data-id="{{ $f->id }}" 
                    data-nama="{{ $f->nama }}" 
                    data-ikon="{{ $f->ikon }}" 
                    data-deskripsi="{{ $f->deskripsi }}" 
                    data-active="{{ $f->is_active ? 1 : 0 }}">
                Edit
            </button>
            <button type="button" 
                    class="btn-delete-facility text-[11px] font-bold text-red-600 dark:text-red-400 hover:underline"
                    data-id="{{ $f->id }}">
                Hapus
            </button>
        </div>
    </div>
@endforeach
```
- Arti: Dua tombol kecil (`Edit` dan `Hapus`) di sisi kanan tiap kartu fasilitas yang menyimpan detail record di atribut `data-*`.
- Fungsi: Tidak ada event listener `onclick` per tombol. Sebaliknya, `facility-modal.blade.php` memasang satu event listener klik di `#facilities-list-container` (event delegation) yang mencari `.btn-edit-facility` atau `.btn-delete-facility` lalu membaca `editBtn.dataset.*`. Nilai atribut otomatis di-escape oleh `{{ ... }}` sehingga tanda kutip ganda di dalam `deskripsi` tidak memecah HTML.
- Kegunaan: Mengizinkan admin mengubah atau menghapus master fasilitas langsung dari halaman tambah/edit kamar, dan tetap berfungsi normal setelah `container.innerHTML` diganti fragmen HTML baru dari AJAX tanpa perlu mengikat ulang listener.
- Manfaat & Dampak: Keduanya wajib memiliki `type="button"` karena partial ini berada di dalam `<form>` utama kamar; jika `type="button"` hilang, mengklik `Edit` atau `Hapus` fasilitas justru akan men-submit form kamar.

**Catatan Baris Kritis**
- Baris 2: Kasus tepi saat semua checkbox di-uncheck lalu validasi gagal akan memulihkan centang lama dari database karena `old('fasilitas')` bernilai `null`.
- Baris 24 & 33: Atribut `type="button"` wajib dipertahankan agar tombol tidak memicu submit form induk kamar.
- Baris 26-30: Atribut `data-id`, `data-nama`, `data-ikon`, `data-deskripsi`, dan `data-active` adalah kontrak langsung dengan `facility-modal.blade.php` baris 243-247; mengganti salah satu nama atribut akan membuat modal edit terisi `undefined`.

---

## `resources/views/admin/kamar/partials/facility-modal.blade.php` (300 baris)

**Konteks File**
Partial modal CRUD master fasilitas yang digabung bersama skrip AJAX-nya dalam satu file, di-`@include` di bagian bawah `admin/kamar/create.blade.php` dan `admin/kamar/edit.blade.php`. File ini berkomunikasi dengan empat endpoint Laravel: `admin.fasilitas.store`, `admin.fasilitas.update`, `admin.fasilitas.destroy`, dan `admin.fasilitas.listHtml`. Setelah operasi berhasil, daftar checkbox di `#facilities-list-container` diperbarui tanpa reload halaman sambil menjaga centang yang sudah dipilih admin.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Backdrop modal, judul, alert error, dan pembuka form AJAX
```blade
<!-- Neo-Brutalist Reusable Modal for Facility CRUD -->
<div id="facility-modal" class="fixed inset-0 z-50 flex items-center justify-center hidden bg-black/60 p-4">
    <div class="w-full max-w-md bg-white dark:bg-slate-900 border-4 border-black dark:border-white shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] dark:shadow-[8px_8px_0px_0px_rgba(255,255,255,1)] p-6 relative">
        <h3 id="modal-title" class="text-lg font-black text-slate-900 dark:text-white mb-4 border-b-2 border-black dark:border-white pb-2">
            Tambah Fasilitas Baru
        </h3>
        
        <div id="modal-error-alert" class="hidden mb-4 p-3 bg-red-100 dark:bg-red-950 border-2 border-black dark:border-white text-red-900 dark:text-red-200 text-xs font-bold">
            <span class="block" id="modal-error-msg"></span>
        </div>

        <form id="facility-form" data-store-url="{{ route('admin.fasilitas.store') }}" data-update-url-pattern="{{ route('admin.fasilitas.update', ':id') }}" data-destroy-url-pattern="{{ route('admin.fasilitas.destroy', ':id') }}">
            @csrf
            <input type="hidden" id="facility-id" name="facility_id" value="">
```
- Arti: Wadah modal layar penuh (`fixed inset-0 z-50 hidden`), kotak pesan error tersembunyi `#modal-error-alert`, dan form `#facility-form` yang menyimpan pola URL backend di tiga atribut `data-*` serta satu input tersembunyi `#facility-id` untuk membedakan mode tambah (kosong) dan edit (terisi ID).
- Fungsi: `route('admin.fasilitas.update', ':id')` dan `route('admin.fasilitas.destroy', ':id')` mencetak template URL dari Laravel Router (misalnya `/admin/fasilitas/:id`) supaya JavaScript cukup melakukan `.replace(':id', id)` tanpa menebak prefix URL.
- Kegunaan: Menggunakan satu modal yang sama untuk aksi tambah maupun edit fasilitas dari halaman kamar.
- Manfaat & Dampak: Berbeda dari `admin/fasilitas/partials/modal.blade.php`, kotak `#modal-error-alert` di sini tidak memiliki kelas `whitespace-pre-line` (padahal baris 213 menggabungkan banyak error dengan `'\n'`), tidak ada tombol silang `X` di pojok kanan atas, dan belum memiliki atribut ARIA `role="dialog"` maupun `aria-modal="true"`.

#### Baris 16-63: Field input (nama, ikon, deskripsi, status aktif) dan tombol aksi
```blade
            <div class="space-y-4">
                <div>
                    <label for="fac-nama" class="admin-label">Nama Fasilitas <span class="text-red-500">*</span></label>
                    <input type="text" id="fac-nama" name="nama" class="admin-input" required placeholder="Contoh: Water Heater">
                </div>
                <div>
                    <label for="fac-ikon" class="admin-label">Ikon <span class="text-red-500">*</span></label>
                    <select id="fac-ikon" name="ikon" class="admin-select" required>
                        <option value="wifi">WiFi (📶)</option>
                        <option value="snowflake">AC / Snowflake (❄️)</option>
                        <option value="bolt">Listrik / Bolt (⚡)</option>
                        <option value="bath">Kamar Mandi Dalam / Bath (🛁)</option>
                        <option value="shower">Kamar Mandi Luar / Shower (🚿)</option>
                        <option value="door-closed">Lemari Pakaian / Door Closed (🚪)</option>
                        <option value="desktop">Meja Belajar / Desktop (🖥️)</option>
                        <option value="bed">Kasur / Bed (🛏️)</option>
                    </select>
                </div>
                <div>
                    <label for="fac-deskripsi" class="admin-label">Deskripsi <span class="text-red-500">*</span></label>
                    <textarea id="fac-deskripsi" name="deskripsi" class="admin-textarea !h-20" required placeholder="Tulis deskripsi singkat fasilitas..."></textarea>
                </div>
                <div>
                    <label class="inline-flex items-center space-x-3 text-sm text-slate-700 dark:text-slate-300 cursor-pointer select-none">
                        <input type="checkbox" id="fac-is-active" name="is_active" class="admin-checkbox" checked value="1">
                        <span class="font-bold">Status Aktif (Tampil di Landing Page & Kamar)</span>
                    </label>
                </div>
            </div>

            <div class="flex items-center justify-end gap-3 mt-6 border-t-2 border-black dark:border-white pt-4">
                <button type="button" id="btn-close-modal" class="admin-btn-secondary">Batal</button>
                <button type="submit" id="btn-submit-facility" class="admin-btn-primary">
                    <span id="btn-submit-text">Simpan Fasilitas</span>
                </button>
            </div>
        </form>
    </div>
</div>
```
- Arti: Empat input master fasilitas: nama (`required`), dropdown 8 pilihan ikon (`wifi`, `snowflake`, `bolt`, `bath`, `shower`, `door-closed`, `desktop`, `bed`), deskripsi (`required`), dan checkbox `is_active` yang default-nya tercentang, diikuti tombol `Batal` dan `Simpan Fasilitas`.
- Fungsi: Nilai `<option>` di `#fac-ikon` adalah kunci ikon yang dikenali `Fasilitas::getEmojiAttribute()` di backend. `id="btn-submit-text"` dipisah di dalam `<span ...>` agar skrip mudah mengganti teksnya menjadi `Memproses...`.
- Kegunaan: Menjaga input ikon tetap konsisten dengan daftar emoji yang didukung model dan validasi server.
- Manfaat & Dampak: Tidak ada atribut `maxlength="100"` pada `#fac-nama` (berbeda dengan `fasilitas/partials/modal.blade.php` baris 34). Juga daftar 8 ikon ditulis ulang (duplikat) di dua file partial modal; jika nanti ada ikon ke-9, keduanya harus diedit terpisah.

#### Baris 65-87: Inisialisasi referensi DOM dan `roomId`
```javascript
<script>
document.addEventListener('DOMContentLoaded', function() {
    const modal = document.getElementById('facility-modal');
    if (!modal) return;

    const modalTitle = document.getElementById('modal-title');
    const form = document.getElementById('facility-form');
    const modalErrorAlert = document.getElementById('modal-error-alert');
    const modalErrorMsg = document.getElementById('modal-error-msg');
    
    const inputId = document.getElementById('facility-id');
    const inputNama = document.getElementById('fac-nama');
    const inputIkon = document.getElementById('fac-ikon');
    const inputDeskripsi = document.getElementById('fac-deskripsi');
    const inputIsActive = document.getElementById('fac-is-active');
    
    const btnAdd = document.getElementById('btn-add-facility');
    const btnClose = document.getElementById('btn-close-modal');
    const btnSubmit = document.getElementById('btn-submit-facility');
    const btnSubmitText = document.getElementById('btn-submit-text');
    const container = document.getElementById('facilities-list-container');
    const roomId = "{{ isset($kamar) ? $kamar->id : '' }}";
```
- Arti: Menunggu DOM siap, memeriksa keberadaan `#facility-modal`, lalu menyimpan seluruh referensi elemen ke konstanta lokal beserta `roomId` dari Blade.
- Fungsi: Meng-cache node DOM sekali di awal agar tidak memanggil `document.getElementById` berulang kali. `roomId` menjadi string ID (misalnya `"12"`) di halaman edit, atau string kosong `""` di halaman tambah.
- Kegunaan: Menyiapkan handle untuk seluruh operasi modal di dalam closure `DOMContentLoaded` sehingga tidak mencemari scope global `window`.
- Manfaat & Dampak: Jika ID salah satu elemen diubah di markup atas tanpa mengubah skrip ini, variabelnya akan bernilai `null` dan memicu error saat modal dibuka atau disubmit.

#### Baris 88-117: Helper notifikasi `showNotification()` dengan fallback HTML toast
```javascript
    // Safe scoped toast notification helper
    function showNotification(message, type = 'success') {
        if (typeof window.showToast === 'function') {
            window.showToast(message, type);
            return;
        }

        const existingToast = document.getElementById('dynamic-toast');
        if (existingToast) existingToast.remove();

        const toastHtml = `
        <div id="dynamic-toast" class="fixed top-5 right-5 z-50 transform translate-y-[-20px] opacity-0 transition-all duration-500 ease-out pointer-events-auto">
            <div class="flex items-center gap-3 p-4 rounded-2xl shadow-2xl border backdrop-blur-md max-w-sm ${
                type === 'success' ? 'bg-emerald-600/95 border-emerald-500 text-white' : 'bg-rose-600/95 border-rose-500 text-white'
            }">
                <div class="flex-shrink-0 text-xl">${type === 'success' ? '✅' : '❌'}</div>
                <div class="flex-1">
                    <p class="text-xs font-extrabold tracking-wide uppercase opacity-75">${type === 'success' ? 'Sukses' : 'Gagal'}</p>
                    <p class="text-sm font-semibold">${message}</p>
                </div>
                <button type="button" onclick="document.getElementById('dynamic-toast').remove()" class="...">...</button>
            </div>
        </div>`;
        document.body.insertAdjacentHTML('beforeend', toastHtml);
        const toast = document.getElementById('dynamic-toast');
        setTimeout(() => toast?.classList.replace('opacity-0', 'opacity-100'), 10);
        setTimeout(() => toast?.remove(), 4000);
    }
```
- Arti: Memanggil `window.showToast` global jika tersedia; jika tidak, menyuntikkan elemen toast `#dynamic-toast` langsung ke akhir `<body>` dan menghapusnya otomatis setelah 4 detik.
- Fungsi: `window.showToast` sebenarnya selalu disediakan oleh `resources/views/layouts/app.blade.php` baris 319, sehingga blok fallback jarang tersentuh kecuali partial dirender di luar layout utama. Jika fallback jalan, ia menghapus toast lama dulu agar tidak menumpuk.
- Kegunaan: Memberi umpan balik sukses/gagal setelah menyimpan atau menghapus fasilitas via AJAX.
- Manfaat & Dampak: Pada baris 106, `${message}` disisipkan mentah ke `insertAdjacentHTML` tanpa escaping HTML. Bila jalur fallback aktif dan server mengembalikan pesan error berisi karakter HTML/script dari input user, ada risiko DOM-based XSS. Lebih aman memakai `textContent` pada elemen `<p>` yang dibuat lewat `document.createElement`.

#### Baris 119-145: `toggleModal()` dan listener buka/tutup
```javascript
    // Helper to show/hide modal
    function toggleModal(show) {
        if (show) {
            modal.classList.remove('hidden');
            modalErrorAlert.classList.add('hidden');
        } else {
            modal.classList.add('hidden');
            form.reset();
            inputId.value = '';
        }
    }
    
    // Open modal to add
    if (btnAdd) {
        btnAdd.addEventListener('click', function() {
            modalTitle.textContent = 'Tambah Fasilitas Baru';
            toggleModal(true);
        });
    }
    
    // Close modal
    if (btnClose) {
        btnClose.addEventListener('click', function() {
            toggleModal(false);
        });
    }
```
- Arti: Membuka atau menutup modal dengan menambah/menghapus kelas `hidden`, sekaligus mereset form dan mengosongkan `inputId` saat ditutup.
- Fungsi: `form.reset()` mengembalikan semua input ke nilai HTML awalnya (termasuk `fac-is-active` kembali tercentang), sedangkan `inputId.value = ''` dilakukan eksplisit agar mode tidak terjebak di edit setelah membuka form edit lalu menekan Batal.
- Kegunaan: Menjaga modal selalu bersih setiap kali dibuka untuk aksi baru.
- Manfaat & Dampak: Belum ada listener tombol Escape maupun klik di luar backdrop untuk menutup modal; satu-satunya cara menutup adalah tombol `Batal` atau sukses menyimpan.

#### Baris 146-173: `refreshFacilitiesList()` memuat ulang HTML checkbox sambil menjaga centang
```javascript
    // Refresh Facilities checklist HTML
    function refreshFacilitiesList(newlyCreatedId = null) {
        if (!container) return;
        const checkedIds = Array.from(container.querySelectorAll('input[name="fasilitas[]"]:checked')).map(cb => cb.value);
        if (newlyCreatedId) {
            checkedIds.push(newlyCreatedId.toString());
        }

        const baseUrl = "{{ route('admin.fasilitas.listHtml') }}";
        const url = roomId ? `${baseUrl}?kamar_id=${roomId}` : baseUrl;
        
        fetch(url)
            .then(res => {
                if (!res.ok) throw new Error('HTTP Status Error: ' + res.status);
                return res.text();
            })
            .then(html => {
                container.innerHTML = html;

                // Restore checked state
                container.querySelectorAll('input[name="fasilitas[]"]').forEach(cb => {
                    if (checkedIds.includes(cb.value.toString())) {
                        cb.checked = true;
                    }
                });
            })
            .catch(err => console.error('Gagal memuat ulang daftar fasilitas:', err));
    }
```
- Arti: Memotret ID semua checkbox yang sedang dicentang admin, menambahkan `newlyCreatedId` (jika ada), mengambil ulang fragmen HTML dari `admin.fasilitas.listHtml`, mengganti `container.innerHTML`, lalu memulihkan status centang tadi.
- Fungsi: Memanggil `FasilitasController::listHtml()` yang merender `facilities-checkboxes.blade.php`. Parameter `?kamar_id=${roomId}` dikirim jika berada di halaman edit kamar.
- Kegunaan: Memastikan pilihan fasilitas yang baru dicentang admin (belum disimpan ke kamar) tidak hilang ketika admin menambah fasilitas baru lewat modal, dan fasilitas baru tersebut langsung ikut tercentang otomatis.
- Manfaat & Dampak: Ada satu detail halus pada halaman edit: jika admin **menghapus centang** fasilitas A (yang sudah tersimpan di DB) lalu menambah fasilitas B lewat modal, HTML baru dari server akan membawa atribut `checked` untuk A dari DB, dan loop baris 166-170 hanya melakukan `cb.checked = true` tanpa meng-uncheck yang tidak ada di `checkedIds`. Akibatnya, A kembali tercentang otomatis. Selain itu, bila `fetch` gagal, error hanya masuk `console.error` tanpa memanggil `showNotification`.

#### Baris 175-233: Handler submit AJAX dengan proteksi double-submit dan method spoofing
```javascript
    // Double-Submit Protected Submit Form via AJAX
    form.addEventListener('submit', function(e) {
        e.preventDefault();
        
        const id = inputId.value;
        const isEdit = !!id;
        
        const storeUrl = form.dataset.storeUrl;
        const updateUrlPattern = form.dataset.updateUrlPattern;
        const url = isEdit ? updateUrlPattern.replace(':id', id) : storeUrl;
        const method = isEdit ? 'PUT' : 'POST';
        
        const csrfToken = document.querySelector('meta[name="csrf-token"]')?.content || '{{ csrf_token() }}';

        // Lock UI State
        btnSubmit.disabled = true;
        btnSubmitText.textContent = 'Memproses...';
        
        fetch(url, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'X-CSRF-TOKEN': csrfToken,
                'Accept': 'application/json'
            },
            body: JSON.stringify({
                nama: inputNama.value,
                ikon: inputIkon.value,
                deskripsi: inputDeskripsi.value,
                is_active: inputIsActive.checked ? 1 : 0,
                _method: method
            })
        })
        .then(async res => {
            const data = await res.json();
            if (!res.ok) {
                let errMsg = data.message || 'Terjadi kesalahan sistem.';
                if (data.errors) {
                    errMsg = Object.values(data.errors).flat().join('\n');
                }
                throw new Error(errMsg);
            }
            return data;
        })
        .then(data => {
            toggleModal(false);
            refreshFacilitiesList(data.data ? data.data.id : null);
            showNotification(data.message || 'Sukses menyimpan fasilitas!', 'success');
        })
        .catch(err => {
            modalErrorAlert.classList.remove('hidden');
            modalErrorMsg.textContent = err.message;
        })
        .finally(() => {
            // Unlock UI State
            btnSubmit.disabled = false;
            btnSubmitText.textContent = 'Simpan Fasilitas';
        });
    });
```
- Arti: Mencegat submit form, menentukan apakah aksi tambah (`POST`) atau ubah (`PUT`), mengunci tombol submit, mengirim JSON ke Laravel dengan header CSRF, lalu menampilkan error validasi di dalam modal atau menutup modal dan me-refresh daftar saat sukses.
- Fungsi: `isEdit = !!id` mengubah string ID menjadi boolean. Request selalu memakai HTTP `POST` dengan field `_method` di body JSON (yang didukung `FormMethodSpoofing` milik Symfony/Laravel). Header `Accept: application/json` memaksa Laravel mengembalikan respon validasi 422 dalam bentuk JSON (bukan redirect HTML). Error multi-field digabung dengan `Object.values(data.errors).flat().join('\n')`. Blok `.finally()` selalu membuka kembali tombol submit baik sukses maupun gagal.
- Kegunaan: Menyimpan atau memperbarui master fasilitas secara cepat tanpa meninggalkan halaman form kamar dan mencegah pengiriman ganda jika admin mengklik tombol berulang kali.
- Manfaat & Dampak: Di baris 221, `data.data ? data.data.id : null` dikirim ke `refreshFacilitiesList` bahkan saat `isEdit` bernilai `true`. Jika admin mengedit fasilitas yang **tidak** dicentang di kamar ini dan server mengembalikan `data.id`, fasilitas tersebut ikut tercentang otomatis. Selain itu, jika server mengembalikan halaman HTML error (misalnya 500 atau 502 proxy), `await res.json()` akan melempar `SyntaxError` yang langsung ditampilkan mentah di `#modal-error-msg`.

#### Baris 235-300: Event delegation untuk tombol Edit dan Hapus di dalam container
```javascript
    // Clean Event Delegation for Edit and Delete action buttons
    if (container) {
        container.addEventListener('click', function(e) {
            const editBtn = e.target.closest('.btn-edit-facility');
            const deleteBtn = e.target.closest('.btn-delete-facility');

            if (editBtn) {
                modalTitle.textContent = 'Edit Fasilitas';
                inputId.value = editBtn.dataset.id;
                inputNama.value = editBtn.dataset.nama;
                inputIkon.value = editBtn.dataset.ikon;
                inputDeskripsi.value = editBtn.dataset.deskripsi;
                inputIsActive.checked = editBtn.dataset.active == 1;
                toggleModal(true);
                return;
            }

            if (deleteBtn) {
                const id = deleteBtn.dataset.id;
                const destroyPattern = form.dataset.destroyUrlPattern;
                const deleteUrl = destroyPattern.replace(':id', id);
                const csrfToken = document.querySelector('meta[name="csrf-token"]')?.content || '{{ csrf_token() }}';
                
                const performDelete = () => {
                    fetch(deleteUrl, {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/json',
                            'X-CSRF-TOKEN': csrfToken,
                            'Accept': 'application/json'
                        },
                        body: JSON.stringify({
                            _method: 'DELETE'
                        })
                    })
                    .then(async res => {
                        const data = await res.json();
                        if (!res.ok) {
                            throw new Error(data.message || 'Gagal menghapus fasilitas.');
                        }
                        return data;
                    })
                    .then(data => {
                        refreshFacilitiesList();
                        showNotification(data.message || 'Fasilitas berhasil dihapus!', 'success');
                    })
                    .catch(err => {
                        showNotification(err.message, 'error');
                    });
                };

                if (window.brutalistConfirm) {
                    window.brutalistConfirm(
                        'Hapus Fasilitas Master',
                        'Apakah Anda yakin ingin menghapus fasilitas master ini? (Catatan: Fasilitas yang sedang digunakan oleh kamar tidak dapat dihapus)',
                        performDelete,
                        { isDanger: true }
                    );
                } else {
                    performDelete();
                }
            }
        });
    }
});
</script>
```
- Arti: Memasang satu listener klik di `#facilities-list-container`. Jika yang diklik tombol `.btn-edit-facility`, isi modal dengan data dari `dataset` lalu buka modal. Jika `.btn-delete-facility`, tampilkan dialog konfirmasi `window.brutalistConfirm` sebelum mengirim `POST` + `_method: 'DELETE'` ke `admin.fasilitas.destroy`.
- Fungsi: `e.target.closest(...)` memastikan klik tetap terdeteksi meski di dalam tombol ada elemen anak. Setelah hapus sukses, `refreshFacilitiesList()` dipanggil tanpa argumen sehingga daftar checkbox diperbarui dan item terhapus langsung lenyap.
- Kegunaan: Memungkinkan admin mengelola (edit/hapus) fasilitas master langsung dari form kamar, bahkan pada fasilitas yang baru saja ditambahkan via AJAX beberapa detik sebelumnya.
- Manfaat & Dampak: Di baris 286-295, cabang `else` langsung menjalankan `performDelete()` **tanpa** `window.confirm()` maupun dialog apa pun jika `window.brutalistConfirm` tidak terdefinisi. Jika skrip layout gagal dimuat, satu klik pada `Hapus` akan langsung menembak request hapus ke database tanpa konfirmasi.

**Catatan Baris Kritis**
- Baris 106: Fallback toast menyisipkan `${message}` lewat `insertAdjacentHTML` tanpa escaping (berisiko XSS jika `window.showToast` tidak ada dan pesan berasal dari input tak tepercaya).
- Baris 149-170: `refreshFacilitiesList()` hanya mencentang ulang (`cb.checked = true`) ID yang tersimpan di `checkedIds`, tidak mencopot centang fasilitas yang sengaja di-uncheck admin di halaman edit sebelum membuka modal.
- Baris 221: `refreshFacilitiesList(data.data ? data.data.id : null)` ikut mencentang fasilitas yang baru diedit walaupun sebelumnya tidak dicentang.
- Baris 286-295: Fallback `else` pada aksi hapus langsung memanggil `performDelete()` tanpa konfirmasi (`confirm()`) apabila `window.brutalistConfirm` tidak tersedia.

---

## `resources/views/admin/fasilitas/index.blade.php` (333 baris)

**Konteks File**
Halaman khusus "Kelola Master Fasilitas Kamar" yang dikembalikan oleh `App\Http\Controllers\Admin\FasilitasController::index()` dengan variabel paginator `$fasilitas`. Alih-alih mengarahkan ke halaman `create`/`edit` terpisah, seluruh operasi tambah, ubah, dan hapus dilakukan via AJAX memakai partial `admin.fasilitas.partials.modal`, lalu halaman dimuat ulang (`window.location.reload()`) 800 ms setelah operasi berhasil.

### Bedah Per Baris / Blok Kode

#### Baris 1-28: Layout, toast, header halaman, dan tombol aksi
```blade
<x-app-layout>
    <x-toast />
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Kelola Master Fasilitas Kamar') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header Section -->
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Daftar Master Fasilitas</h3>
                            <p class="admin-subtitle">Kelola nama, deskripsi, ikon emoji, dan status keaktifan fasilitas kamar kost.</p>
                        </div>
                        <div class="flex gap-3">
                            <a href="{{ route('admin.kamar.index') }}" class="admin-btn-secondary !py-1.5 !px-3 text-xs flex items-center" data-testid="btn-back-to-kamar">
                                &larr; Kembali ke Kamar
                            </a>
                            <button type="button" id="btn-add-facility" class="admin-btn-primary" data-testid="btn-add-facility">
                                <span class="text-sm">+</span> Tambah Fasilitas
                            </button>
                        </div>
                    </div>
```
- Arti: Membuka layout dengan `<x-toast />`, mengisi header atas, dan menampilkan judul kartu bersama tombol kembali ke Manajemen Kamar serta tombol `#btn-add-facility` untuk membuka modal tambah.
- Fungsi: Semua elemen kontrol dilengkapi `data-testid` untuk kebutuhan uji otomatis end-to-end.
- Kegunaan: Memberi halaman manajemen terpusat untuk daftar fasilitas yang tampil di landing page maupun form kamar.
- Manfaat & Dampak: Tidak ada kotak pencarian atau filter status aktif/nonaktif di halaman ini, jadi saat jumlah master fasilitas bertambah banyak admin harus menelusuri per halaman paginasi.

#### Baris 30-112: Tabel master fasilitas, paginasi, dan include modal
```blade
                    <!-- Fasilitas Table Component -->
                    <div class="admin-table-container">
                        <table class="admin-table" data-testid="table-facilities">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th scope="col" class="admin-table-th text-center w-20">Ikon</th>
                                    <th scope="col" class="admin-table-th w-64">Nama Fasilitas</th>
                                    <th scope="col" class="admin-table-th">Deskripsi</th>
                                    <th scope="col" class="admin-table-th w-32 text-center">Status</th>
                                    <th scope="col" class="admin-table-th w-40 text-center">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody" id="facilities-table-body">
                                @forelse($fasilitas as $facility)
                                    <tr class="admin-table-tr" data-testid="facility-row-{{ $facility->id }}">
                                        <td class="admin-table-td text-center text-2xl font-bold">{{ $facility->emoji }}</td>
                                        <td class="admin-table-td font-extrabold text-slate-800 dark:text-slate-100">{{ $facility->nama }}</td>
                                        <td class="admin-table-td !whitespace-normal text-slate-500 dark:text-slate-400 font-semibold text-xs leading-relaxed max-w-md break-words">{{ $facility->deskripsi }}</td>
                                        <td class="admin-table-td text-center">
                                            @if($facility->is_active)
                                                <span class="admin-badge admin-badge-success" data-testid="badge-status-active">Aktif</span>
                                            @else
                                                <span class="admin-badge admin-badge-warning" data-testid="badge-status-inactive">Nonaktif</span>
                                            @endif
                                        </td>
                                        <td class="admin-table-td text-center">
                                            <div class="flex justify-center gap-3">
                                                <button type="button" 
                                                        class="btn-edit-facility ..."
                                                        data-testid="btn-edit-facility-{{ $facility->id }}"
                                                        data-id="{{ $facility->id }}" 
                                                        data-nama="{{ $facility->nama }}" 
                                                        data-ikon="{{ $facility->ikon }}" 
                                                        data-deskripsi="{{ $facility->deskripsi }}" 
                                                        data-active="{{ $facility->is_active ? 1 : 0 }}"
                                                        data-update-url="{{ route('admin.fasilitas.update', $facility->id) }}">
                                                    Edit
                                                </button>
                                                <button type="button" 
                                                        class="btn-delete-facility ..."
                                                        data-testid="btn-delete-facility-{{ $facility->id }}"
                                                        data-id="{{ $facility->id }}"
                                                        data-delete-url="{{ route('admin.fasilitas.destroy', $facility->id) }}">
                                                    Hapus
                                                </button>
                                            </div>
                                        </td>
                                    </tr>
                                @empty
                                    <tr>
                                        <td colspan="5" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic" data-testid="empty-facilities-msg">
                                            Belum ada data fasilitas. Silakan tambahkan fasilitas baru.
                                        </td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>

                    <!-- Pagination -->
                    <div class="mt-6">
                        {{ $fasilitas->links('vendor.pagination.neo-brutalist') }}
                    </div>

                </div>
            </div>
        </div>
    </div>

    <!-- Neo-Brutalist Modal Partial -->
    @include('admin.fasilitas.partials.modal')
```
- Arti: Tabel 5 kolom (Ikon, Nama Fasilitas, Deskripsi, Status, Aksi) dengan paginasi di bawahnya dan pemanggilan partial modal `admin.fasilitas.partials.modal`.
- Fungsi: `{{ $facility->emoji }}` memanggil accessor emoji model `Fasilitas`. Kelas `!whitespace-normal` dan `break-words` pada kolom deskripsi menimpa gaya default `whitespace-nowrap` milik `admin-table-td` agar deskripsi panjang bisa turun baris. Tombol `Edit` dan `Hapus` membawa seluruh atribut `data-*` termasuk `data-update-url` dan `data-delete-url`.
- Kegunaan: Menampilkan daftar lengkap master fasilitas secara rapi dan menyediakan tombol aksi per baris untuk event delegation pada `<tbody id="facilities-table-body">`.
- Manfaat & Dampak: `data-update-url` sudah dicetak di baris 76 memakai helper `route()`, namun skrip submit di baris 222 justru tidak membacanya dan malah memakai path hardcode `/admin/fasilitas/${id}`.

#### Baris 113-175: Setup DOM, token CSRF, dan helper `showToast()` lokal
```javascript
    <script>
    document.addEventListener('DOMContentLoaded', function() {
        const modal = document.getElementById('facility-modal');
        const modalTitle = document.getElementById('modal-title');
        const form = document.getElementById('facility-form');
        const modalErrorAlert = document.getElementById('modal-error-alert');
        const modalErrorMsg = document.getElementById('modal-error-msg');
        
        const inputId = document.getElementById('facility-id');
        const inputNama = document.getElementById('fac-nama');
        const inputIkon = document.getElementById('fac-ikon');
        const inputDeskripsi = document.getElementById('fac-deskripsi');
        const inputIsActive = document.getElementById('fac-is-active');
        
        const btnAdd = document.getElementById('btn-add-facility');
        const btnClose = document.getElementById('btn-close-modal');
        const btnSubmit = document.getElementById('btn-submit-facility');
        const submitText = document.getElementById('submit-text');
        const submitSpinner = document.getElementById('submit-spinner');
        const tableBody = document.getElementById('facilities-table-body');
        
        const csrfToken = document.querySelector('meta[name="csrf-token"]')?.getAttribute('content') 
            || '{{ csrf_token() }}';

        // Reusable Toast Helper
        function showToast(message, type = 'success') {
            const existingToast = document.getElementById('dynamic-toast');
            if (existingToast) existingToast.remove();

            const toastHtml = `
            <div id="dynamic-toast" class="fixed top-5 right-5 z-50 transform translate-y-[-20px] opacity-0 transition-all duration-500 ease-out pointer-events-auto" data-testid="toast-notification">
                ...
                <p class="text-sm font-semibold">${message}</p>
                ...
            </div>`;
            document.body.insertAdjacentHTML('beforeend', toastHtml);
            const toast = document.getElementById('dynamic-toast');
            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-[-20px]', 'opacity-0');
                toast.classList.add('translate-y-0', 'opacity-100');
            });

            setTimeout(() => {
                if (toast) {
                    toast.classList.remove('translate-y-0', 'opacity-100');
                    toast.classList.add('translate-y-[-20px]', 'opacity-0');
                    setTimeout(() => toast.remove(), 500);
                }
            }, 4000);
        }
```
- Arti: Mengambil referensi elemen modal dan tabel, membaca token CSRF dari `<meta name="csrf-token">` (dengan fallback `{{ csrf_token() }}`), lalu mendefinisikan fungsi `showToast()` lokal beranimasi slide/fade menggunakan `requestAnimationFrame`.
- Fungsi: Toast lokal ini memiliki `data-testid="toast-notification"` (berguna bagi tes otomatis) dan otomatis menghilang setelah 4 detik plus 500 ms transisi fade-out.
- Kegunaan: Memberi notifikasi hasil simpan/hapus sebelum halaman dimuat ulang.
- Manfaat & Dampak: Berbeda dari `kamar/partials/facility-modal.blade.php`, fungsi `showToast()` di sini tidak mendelegasikan ke `window.showToast` global, jadi ia **selalu** menyuntikkan `${message}` lewat `insertAdjacentHTML` tanpa escaping HTML (potensi XSS jika pesan server mengandung HTML dari input user). Selain itu, variabel `btnClose` di baris 128 dideklarasikan tetapi tidak pernah dipakai karena listener tutup di baris 209 memilih semua `.btn-close-modal`.

#### Baris 177-213: `toggleModal()`, `setSubmittingState()`, dan listener buka/tutup
```javascript
        // Modal state management
        function toggleModal(show) {
            if (show) {
                modal.classList.remove('hidden');
                modalErrorAlert.classList.add('hidden');
            } else {
                modal.classList.add('hidden');
                form.reset();
                inputId.value = '';
                setSubmittingState(false);
            }
        }

        // Form submit state toggler (prevents click-spam)
        function setSubmittingState(isSubmitting) {
            btnSubmit.disabled = isSubmitting;
            if (isSubmitting) {
                submitSpinner.classList.remove('hidden');
                submitText.textContent = 'Memproses...';
            } else {
                submitSpinner.classList.add('hidden');
                submitText.textContent = 'Simpan Fasilitas';
            }
        }
        
        // Open modal to add facility
        btnAdd.addEventListener('click', function() {
            modalTitle.textContent = 'Tambah Fasilitas Baru';
            toggleModal(true);
        });
        
        // Close modal listeners (Batal & X button)
        document.querySelectorAll('.btn-close-modal').forEach(btn => {
            btn.addEventListener('click', function() {
                toggleModal(false);
            });
        });
```
- Arti: Mengatur tampil/sembunyi modal, mereset form dan state tombol saat ditutup, menyalakan spinner `#submit-spinner` selama request berjalan, serta mengikat klik tombol tambah dan semua tombol penutup (`.btn-close-modal`, yaitu tombol `Batal` dan `X`).
- Fungsi: `setSubmittingState(true)` menonaktifkan `btnSubmit` untuk mencegah klik ganda dan mengubah label menjadi `Memproses...`.
- Kegunaan: Menjaga konsistensi state modal antara mode tambah dan edit serta memberi sinyal visual saat request sedang diproses.
- Manfaat & Dampak: Sama seperti modal fasilitas di halaman kamar, tidak ada penanganan tombol Escape atau klik backdrop untuk menutup modal.

#### Baris 215-268: Submit simpan/ubah via AJAX dan reload 800 ms
```javascript
        // Submit store/update via AJAX
        form.addEventListener('submit', function(e) {
            e.preventDefault();
            
            const id = inputId.value;
            const isEdit = !!id;
            const targetUrl = isEdit 
                ? `/admin/fasilitas/${id}` 
                : form.dataset.storeUrl;
            const method = isEdit ? 'PUT' : 'POST';

            setSubmittingState(true);
            
            const formData = {
                nama: inputNama.value.trim(),
                ikon: inputIkon.value,
                deskripsi: inputDeskripsi.value.trim(),
                is_active: inputIsActive.checked ? 1 : 0
            };
            
            fetch(targetUrl, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'X-CSRF-TOKEN': csrfToken,
                    'Accept': 'application/json'
                },
                body: JSON.stringify({
                    ...formData,
                    _method: method
                })
            })
            .then(async res => {
                const data = await res.json();
                if (!res.ok) {
                    let errMsg = data.message || 'Terjadi kesalahan sistem.';
                    if (data.errors) {
                        errMsg = Object.values(data.errors).flat().join('\n');
                    }
                    throw new Error(errMsg);
                }
                return data;
            })
            .then(data => {
                toggleModal(false);
                showToast(data.message || 'Fasilitas berhasil disimpan!', 'success');
                setTimeout(() => window.location.reload(), 800);
            })
            .catch(err => {
                setSubmittingState(false);
                modalErrorAlert.classList.remove('hidden');
                modalErrorMsg.textContent = err.message;
            });
        });
```
- Arti: Mengirim payload JSON ke endpoint `store` atau `update` (dengan `.trim()` pada `nama` dan `deskripsi`), menampilkan error di dalam modal bila gagal, atau menutup modal, memunculkan toast, lalu me-reload halaman setelah 800 ms bila berhasil.
- Fungsi: Jeda 800 ms memberi waktu admin sempat melihat toast hijau sebelum browser menyegarkan tabel dan paginasi dari server.
- Kegunaan: Menyinkronkan tampilan tabel dengan data terbaru (termasuk urutan paginasi dan jumlah halaman) tanpa menulis logika manipulasi baris `<tr>` manual di JavaScript.
- Manfaat & Dampak: Path update di baris 222 di-hardcode sebagai `` `/admin/fasilitas/${id}` `` (bukan membaca `data-update-url` dari tombol edit). Jika aplikasi suatu saat dipasang di bawah subdirektori (misalnya `localhost/kos/admin/...`), request update akan meleset ke 404.

#### Baris 270-333: Event delegation Edit dan Hapus pada `#facilities-table-body`
```javascript
        // Event Delegation for Edit and Delete buttons
        if (tableBody) {
            tableBody.addEventListener('click', function(e) {
                const editBtn = e.target.closest('.btn-edit-facility');
                const deleteBtn = e.target.closest('.btn-delete-facility');

                if (editBtn) {
                    modalTitle.textContent = 'Edit Fasilitas';
                    inputId.value = editBtn.dataset.id;
                    inputNama.value = editBtn.dataset.nama;
                    inputIkon.value = editBtn.dataset.ikon;
                    inputDeskripsi.value = editBtn.dataset.deskripsi;
                    inputIsActive.checked = editBtn.dataset.active == 1;
                    toggleModal(true);
                    return;
                }

                if (deleteBtn) {
                    const id = deleteBtn.dataset.id;
                    const deleteUrl = deleteBtn.dataset.deleteUrl || `/admin/fasilitas/${id}`;

                    const executeDelete = function() {
                        fetch(deleteUrl, {
                            method: 'POST',
                            headers: {
                                'Content-Type': 'application/json',
                                'X-CSRF-TOKEN': csrfToken,
                                'Accept': 'application/json'
                            },
                            body: JSON.stringify({ _method: 'DELETE' })
                        })
                        .then(async res => {
                            const data = await res.json();
                            if (!res.ok) {
                                throw new Error(data.message || 'Gagal menghapus fasilitas.');
                            }
                            return data;
                        })
                        .then(data => {
                            showToast(data.message || 'Fasilitas berhasil dihapus!', 'success');
                            setTimeout(() => window.location.reload(), 800);
                        })
                        .catch(err => {
                            showToast(err.message, 'error');
                        });
                    };

                    if (typeof window.brutalistConfirm === 'function') {
                        window.brutalistConfirm(
                            'Hapus Fasilitas',
                            'Apakah Anda yakin ingin menghapus fasilitas master ini? (Catatan: Fasilitas yang sedang digunakan oleh kamar tidak dapat dihapus)',
                            executeDelete,
                            { isDanger: true }
                        );
                    } else {
                        executeDelete();
                    }
                }
            });
        }
    });
    </script>
</x-app-layout>
```
- Arti: Satu listener klik di `<tbody>` yang menangani pengisian form saat `Edit` diklik dan pemanggilan `window.brutalistConfirm` diikuti request `DELETE` saat `Hapus` diklik.
- Fungsi: Untuk hapus, skrip lebih dulu membaca `deleteBtn.dataset.deleteUrl` (hasil helper `route()`), baru jatuh ke `/admin/fasilitas/${id}`. Setelah sukses, toast tampil dan halaman di-reload setelah 800 ms.
- Kegunaan: Mengelola aksi edit dan hapus seluruh baris fasilitas tanpa memasang listener satu per satu.
- Manfaat & Dampak: Sama seperti `kamar/partials/facility-modal.blade.php`, cabang `else` di baris 324-326 langsung memanggil `executeDelete()` tanpa `window.confirm()` jika `window.brutalistConfirm` belum termuat. Secara arsitektur, seluruh blok CRUD modal ini (hampir 200 baris) juga sangat mirip dengan `kamar/partials/facility-modal.blade.php` sehingga perbaikan bug atau penambahan field harus dilakukan di dua tempat.

**Catatan Baris Kritis**
- Baris 152 & 161: `showToast()` lokal tidak mendelegasikan ke `window.showToast` dan langsung menyisipkan `${message}` ke `insertAdjacentHTML` tanpa escaping HTML (rawan XSS bila pesan error membawa input user).
- Baris 221-223: URL update di-hardcode `` `/admin/fasilitas/${id}` `` alih-alih memanfaatkan `data-update-url` yang sudah dirender di baris 76.
- Baris 317-326: Fallback `else` langsung menghapus fasilitas tanpa konfirmasi jika `window.brutalistConfirm` tidak tersedia.
- Baris 128: `const btnClose` tidak pernah digunakan (dead variable).

---

## `resources/views/admin/fasilitas/partials/modal.blade.php` (78 baris)

**Konteks File**
Partial markup modal murni (tanpa tag `<script>`) yang di-`@include` oleh `resources/views/admin/fasilitas/index.blade.php` pada baris 111. Dibandingkan `admin/kamar/partials/facility-modal.blade.php`, versi ini memisahkan HTML dari logika JavaScript, menambahkan atribut aksesibilitas ARIA, tombol silang `X`, `maxlength="100"`, `whitespace-pre-line`, dan spinner submit.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Backdrop modal ARIA, header dengan tombol `X`, dan kotak error
```blade
<!-- Neo-Brutalist Modal for Facility CRUD Partial -->
<div id="facility-modal" 
     class="fixed inset-0 z-50 flex items-center justify-center hidden bg-black/60 p-4" 
     role="dialog" 
     aria-modal="true" 
     aria-labelledby="modal-title" 
     data-testid="facility-modal">
    
    <div class="w-full max-w-md bg-white dark:bg-slate-900 border-4 border-black dark:border-white shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] dark:shadow-[8px_8px_0px_0px_rgba(255,255,255,1)] p-6 relative">
        
        <!-- Header & Close Icon Button -->
        <div class="flex items-center justify-between mb-4 border-b-2 border-black dark:border-white pb-2">
            <h3 id="modal-title" class="text-lg font-black text-slate-900 dark:text-white">
                Tambah Fasilitas Baru
            </h3>
            <button type="button" class="btn-close-modal text-slate-500 hover:text-slate-900 dark:text-slate-400 dark:hover:text-white text-xl font-bold leading-none" data-testid="btn-x-close-modal" aria-label="Tutup modal">
                &times;
            </button>
        </div>
        
        <!-- Error Alert Container -->
        <div id="modal-error-alert" class="hidden mb-4 p-3 bg-red-100 dark:bg-red-950 border-2 border-black dark:border-white text-red-900 dark:text-red-200 text-xs font-bold whitespace-pre-line" data-testid="modal-error-alert">
            <span class="block" id="modal-error-msg"></span>
        </div>
```
- Arti: Wadah dialog modal beratribut aksesibilitas (`role="dialog"`, `aria-modal="true"`, `aria-labelledby="modal-title"`), header judul dengan tombol tutup `&times;`, dan wadah error `#modal-error-alert`.
- Fungsi: `aria-labelledby` menghubungkan screen reader dengan teks judul dinamis `#modal-title`. Kelas `whitespace-pre-line` di baris 22 membuat karakter `\n` dari `Object.values(data.errors).flat().join('\n')` benar-benar tampil sebagai baris terpisah di layar.
- Kegunaan: Menyediakan kerangka dialog yang lebih rapi dan mudah diuji otomatis dibanding versi di folder `kamar/partials/`.
- Manfaat & Dampak: Kelas `.btn-close-modal` dipakai bersama oleh tombol `X` (baris 16) dan tombol `Batal` (baris 68), jadi satu loop `querySelectorAll('.btn-close-modal')` di `fasilitas/index.blade.php` langsung mengikat keduanya.

#### Baris 26-78: Form `#facility-form`, empat input, spinner, dan tombol footer
```blade
        <form id="facility-form" data-store-url="{{ route('admin.fasilitas.store') }}" data-testid="facility-form">
            @csrf
            <input type="hidden" id="facility-id" name="facility_id" value="">
            
            <div class="space-y-4">
                <div>
                    <label for="fac-nama" class="admin-label">Nama Fasilitas <span class="text-red-500">*</span></label>
                    <input type="text" id="fac-nama" name="nama" class="admin-input" required maxlength="100" placeholder="Contoh: Water Heater" data-testid="input-fac-nama">
                </div>
                <div>
                    <label for="fac-ikon" class="admin-label">Ikon <span class="text-red-500">*</span></label>
                    <select id="fac-ikon" name="ikon" class="admin-select" required data-testid="select-fac-ikon">
                        <option value="wifi">WiFi (📶)</option>
                        <option value="snowflake">AC / Snowflake (❄️)</option>
                        <option value="bolt">Listrik / Bolt (⚡)</option>
                        <option value="bath">Kamar Mandi Dalam / Bath (🛁)</option>
                        <option value="shower">Kamar Mandi Luar / Shower (🚿)</option>
                        <option value="door-closed">Lemari Pakaian / Door Closed (🚪)</option>
                        <option value="desktop">Meja Belajar / Desktop (🖥️)</option>
                        <option value="bed">Kasur / Bed (🛏️)</option>
                    </select>
                </div>
                <div>
                    <label for="fac-deskripsi" class="admin-label">Deskripsi <span class="text-red-500">*</span></label>
                    <textarea id="fac-deskripsi" name="deskripsi" class="admin-textarea !h-20" required placeholder="Tulis deskripsi singkat fasilitas..." data-testid="textarea-fac-deskripsi"></textarea>
                </div>
                <div>
                    <label class="inline-flex items-center space-x-3 text-sm text-slate-700 dark:text-slate-300 cursor-pointer select-none">
                        <input type="checkbox" id="fac-is-active" name="is_active" class="admin-checkbox" checked value="1" data-testid="checkbox-fac-active">
                        <span class="font-bold">Status Aktif (Tampil di Landing Page & Kamar)</span>
                    </label>
                </div>
            </div>

            <div class="flex items-center justify-end gap-3 mt-6 border-t-2 border-black dark:border-white pt-4">
                <button type="button" id="btn-close-modal" class="btn-close-modal admin-btn-secondary" data-testid="btn-close-modal">
                    Batal
                </button>
                <button type="submit" id="btn-submit-facility" class="admin-btn-primary" data-testid="btn-submit-facility">
                    <span id="submit-spinner" class="hidden animate-spin mr-1">🌀</span>
                    <span id="submit-text">Simpan Fasilitas</span>
                </button>
            </div>
        </form>
    </div>
</div>
```
- Arti: Form modal dengan `data-store-url`, token `@csrf`, hidden `#facility-id`, empat field fasilitas (`nama` dibatasi `maxlength="100"`, dropdown 8 ikon, `deskripsi`, checkbox `is_active`), serta tombol `Batal` dan `Simpan Fasilitas` yang berisi `#submit-spinner` dan `#submit-text`.
- Fungsi: Tidak memiliki atribut `action` maupun `method` karena pengiriman ditangani `fetch()` di `fasilitas/index.blade.php`.
- Kegunaan: Menampung input tambah dan edit master fasilitas pada halaman khusus fasilitas.
- Manfaat & Dampak: Berbeda dengan `kamar/partials/facility-modal.blade.php`, form ini hanya menyimpan `data-store-url` (tanpa `data-update-url-pattern` dan `data-destroy-url-pattern`), sehingga halaman induknya terpaksa menuliskan pola URL update secara hardcode. Karena file ini murni markup HTML, jika di-`@include` di halaman lain tanpa skrip pendampingnya, modal hanya akan diam tersembunyi.

**Catatan Baris Kritis**
- Baris 26: Tidak adanya `action`/`method` dan `data-update-url-pattern` membuat file ini bergantung erat pada skrip inline di `resources/views/admin/fasilitas/index.blade.php` (termasuk ID `#submit-spinner` dan `#submit-text`).
- Baris 41-48: Daftar 8 opsi ikon diduplikasi dengan `resources/views/admin/kamar/partials/facility-modal.blade.php` baris 27-34; penambahan ikon baru harus selalu menyamakan keduanya.

---

## `resources/views/admin/penyewa/index.blade.php` (174 baris)

**Konteks File**
Halaman daftar penyewa yang dikembalikan oleh `App\Http\Controllers\Admin\PenyewaController::index()` dengan paginator `$penyewa` (yang juga menyertakan `tagihan_count`). Halaman ini menyediakan tombol ekspor PDF dan Excel/CSV yang meneruskan query filter aktif, pencarian server-side, filter status (`aktif`, `nonaktif`, `deleted`), serta aksi per baris (restore, detail, edit, checkout, dan hapus bersyarat).

### Bedah Per Baris / Blok Kode

#### Baris 1-33: Layout, flash message, header, dan tombol ekspor PDF/CSV
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Manajemen Penyewa') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Alert message -->
                    <x-flash-message />

                    <!-- Header Section -->
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Daftar Penyewa Kost</h3>
                            <p class="admin-subtitle">Kelola informasi penyewa aktif, wali, tipe sewa, dan status checkout.</p>
                        </div>
                        <div class="flex flex-wrap gap-3 items-center w-full sm:w-auto">
                            <a id="btn-export-pdf" data-testid="btn-export-pdf" href="{{ route('admin.penyewa.exportPdf', request()->query()) }}" class="... bg-cyan-400 ...">
                                📄 Export PDF
                            </a>
                            <a id="btn-export-csv" data-testid="btn-export-csv" href="{{ route('admin.penyewa.exportCsv', request()->query()) }}" class="... bg-emerald-400 ...">
                                📊 Export Excel/CSV
                            </a>
                            <a href="{{ route('admin.penyewa.create') }}" data-testid="btn-tambah-penyewa" class="admin-btn-primary">
                                <span class="text-sm">+</span> Tambah Penyewa
                            </a>
                        </div>
                    </div>
```
- Arti: Membuka layout dengan `<x-flash-message />`, lalu menampilkan tajuk kartu dan tiga tombol aksi atas: `Export PDF`, `Export Excel/CSV`, dan `+ Tambah Penyewa`.
- Fungsi: `request()->query()` diteruskan langsung sebagai parameter kedua ke `route('admin.penyewa.exportPdf', ...)` dan `route('admin.penyewa.exportCsv', ...)`, sehingga seluruh query string aktif (`?search=...&status=...`) ikut menempel pada tautan unduhan.
- Kegunaan: Memungkinkan admin mengekspor hanya kelompok penyewa yang sedang difilter (misalnya daftar penyewa `aktif` saja atau hasil pencarian nama tertentu), bukan seluruh database.
- Manfaat & Dampak: Parameter `page` ikut terbawa bila admin sedang berada di halaman 2; di controller, method ekspor harus mengabaikan `page` dan tetap memanggil `->get()` (bukan `->paginate()`) agar seluruh data hasil filter ikut terunduh.

#### Baris 35-58: Form pencarian dan filter status server-side
```blade
                    <!-- Search Input & Live Filter -->
                    <form method="GET" action="{{ route('admin.penyewa.index') }}" class="bg-yellow-100 dark:bg-slate-900 border-4 border-black dark:border-white p-4 rounded-none mb-6 flex flex-wrap gap-4 items-center ...">
                        <div class="flex-1 min-w-[250px]">
                            <label for="search-input" class="admin-label">Cari Penyewa</label>
                            <div class="flex gap-2">
                                <input type="text" name="search" id="search-input" data-testid="search-input" value="{{ request('search') }}" class="admin-input !py-1.5" placeholder="Cari nama, email, nomor kamar, atau nomor HP...">
                                <button type="submit" class="admin-btn-primary !py-1.5">Cari</button>
                                @if(request()->anyFilled(['search', 'status']))
                                    <a href="{{ route('admin.penyewa.index') }}" class="admin-btn-secondary !py-1.5 !px-4 text-xs font-black">
                                        Reset
                                    </a>
                                @endif
                            </div>
                        </div>
                        <div class="min-w-[150px]">
                            <label for="status-filter" class="admin-label">Status Keaktifan</label>
                            <select id="status-filter" name="status" data-testid="status-filter" class="admin-select-sm w-full" onchange="this.form.submit()">
                                <option value="">Semua Status</option>
                                <option value="aktif" {{ request('status') === 'aktif' ? 'selected' : '' }}>Aktif</option>
                                <option value="nonaktif" {{ request('status') === 'nonaktif' ? 'selected' : '' }}>Nonaktif</option>
                                <option value="deleted" {{ request('status') === 'deleted' ? 'selected' : '' }}>Terhapus (Trash)</option>
                            </select>
                        </div>
                    </form>
```
- Arti: Form GET sederhana berisi kotak pencarian teks, tombol `Cari`, tombol `Reset` bersyarat, dan dropdown status keaktifan (`aktif`, `nonaktif`, `deleted`) yang langsung mengirim form ketika diubah.
- Fungsi: `request()->anyFilled(['search', 'status'])` memeriksa apakah salah satu parameter ada dan tidak kosong/spasi saja sebelum menampilkan tautan `Reset`. Karena tidak ada input `page`, setiap submit otomatis kembali ke halaman 1.
- Kegunaan: Mempermudah pencarian cepat penyewa berdasarkan nama, email, nomor kamar, atau nomor HP, serta mengakses daftar penyewa yang berada di trash.
- Manfaat & Dampak: Meskipun komentar baris 35 menulis "Live Filter" dan sel tabel memiliki kelas `search-field`, tidak ada JavaScript live-filtering di file ini; pencarian berjalan murni lewat HTTP GET ke server (jauh lebih akurat karena menyaring lintas seluruh halaman paginasi).

#### Baris 60-120: Tabel penyewa (kolom data dan status)
```blade
                    <!-- Table List -->
                    <div class="admin-table-container">
                        <table class="admin-table" id="tenant-table" data-testid="tenant-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th scope="col" class="admin-table-th">Nama / Kontak</th>
                                    <th scope="col" class="admin-table-th">Kamar</th>
                                    <th scope="col" class="admin-table-th">NIK</th>
                                    <th scope="col" class="admin-table-th">Tipe Sewa (Durasi)</th>
                                    <th scope="col" class="admin-table-th">Tanggal Masuk</th>
                                    <th scope="col" class="admin-table-th">Wali / HP Wali</th>
                                    <th scope="col" class="admin-table-th">Status</th>
                                    <th scope="col" class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                @forelse($penyewa as $penyewaItem)
                                    <tr class="admin-table-tr" data-status="{{ $penyewaItem->status }}" data-testid="penyewa-row-{{ $penyewaItem->id }}">
                                        <td class="admin-table-td">
                                            <div class="font-extrabold ... search-field">{{ $penyewaItem->user->nama ?? '-' }}</div>
                                            <div class="text-xs ... search-field">{{ $penyewaItem->user->email ?? '-' }}</div>
                                            <div class="text-xs ... search-field">{{ $penyewaItem->user->no_hp ?? '-' }}</div>
                                        </td>
                                        <td class="admin-table-td">
                                            @if($penyewaItem->kamar)
                                                <span class="font-bold ... search-field">Kamar {{ $penyewaItem->kamar->nomor_kamar }}</span>
                                                <div class="text-xs ... capitalize">{{ $penyewaItem->kamar->tipe }}</div>
                                            @else
                                                <span class="text-slate-400 italic text-xs">Belum ditentukan</span>
                                            @endif
                                        </td>
                                        <td class="admin-table-td ...">{{ $penyewaItem->nik }}</td>
                                        <td class="admin-table-td capitalize ...">
                                            {{ $penyewaItem->durasi_formatted ?? ($penyewaItem->tipe_sewa . ' (' . $penyewaItem->durasi . ')') }}
                                            <div class="text-xs text-slate-500 dark:text-slate-400 font-normal mt-0.5">
                                                Rp {{ number_format($penyewaItem->harga_sewa ?? ($penyewaItem->kamar ? $penyewaItem->kamar->harga_bulan : 0), 0, ',', '.') }}/bln
                                            </div>
                                        </td>
                                        <td class="admin-table-td ...">
                                            {{ \Carbon\Carbon::parse($penyewaItem->tanggal_masuk)->format('d M Y') }}
                                        </td>
                                        <td class="admin-table-td">
                                            <div class="font-bold">{{ $penyewaItem->nama_wali }}</div>
                                            <div class="text-xs text-slate-500">{{ $penyewaItem->no_wali }}</div>
                                        </td>
                                        <td class="admin-table-td">
                                            @if($penyewaItem->status === 'aktif')
                                                <span class="admin-badge admin-badge-success">Aktif</span>
                                            @else
                                                <span class="admin-badge admin-badge-danger">Nonaktif</span>
                                            @endif
                                        </td>
```
- Arti: Merender 7 kolom data pertama dari setiap baris penyewa: identitas kontak, kamar yang ditempati, NIK KTP 16 digit, durasi dan harga sewa, tanggal masuk, kontak wali, serta badge status.
- Fungsi: `$penyewaItem->durasi_formatted` memakai accessor `Penyewa::getDurasiFormattedAttribute()` dengan fallback string gabungan `tipe_sewa (durasi)`. Untuk harga, jika `harga_sewa` khusus penyewa `null`, jatuh ke `kamar->harga_bulan`, lalu `0`. Tanggal masuk di-parse via `\Carbon\Carbon::parse(...)->format('d M Y')`.
- Kegunaan: Memusatkan informasi kontak penyewa dan wali (dipakai admin untuk eskalasi keterlambatan) dalam satu baris tabel.
- Manfaat & Dampak: Di baris 95, NIK KTP ditampilkan penuh tanpa masking (wajar untuk panel admin internal, namun sensitif terhadap privasi jika layar dilihat orang lain). Pada baris 101, akhiran `/bln` selalu ditulis statis meski `tipe_sewa` bisa berupa `mingguan` atau `harian`.

#### Baris 121-174: Kolom aksi baris (Restore, Detail, Edit, Checkout, Hapus) dan paginasi
```blade
                                        <!-- Aksi -->
                                        <td class="admin-table-td">
                                            <div class="flex items-center gap-3">
                                                @if($penyewaItem->trashed())
                                                    <form action="{{ route('admin.penyewa.restore', $penyewaItem->id) }}" method="POST" class="inline-block">
                                                        @csrf
                                                        <button type="submit" class="... bg-emerald-600 ...">Restore</button>
                                                    </form>
                                                @else
                                                    <a href="{{ route('admin.penyewa.show', $penyewaItem->id) }}" class="...">Detail</a>
                                                    <a href="{{ route('admin.penyewa.edit', $penyewaItem->id) }}" class="...">Edit</a>
                                                     @if($penyewaItem->status === 'aktif')
                                                         <a href="{{ route('admin.penyewa.checkout.form', $penyewaItem->id) }}" class="text-xs font-bold text-red-600 ...">Checkout</a>
                                                     @endif
                                                    @if(($penyewaItem->tagihan_count ?? 0) == 0)
                                                        <form action="{{ route('admin.penyewa.destroy', $penyewaItem->id) }}" method="POST" class="inline-block" data-confirm="Apakah Anda yakin ingin menghapus permanen penyewa dan akun loginnya?" data-title="Hapus Penyewa" data-confirm-danger="true">
                                                            @csrf
                                                            @method('DELETE')
                                                            <button type="submit" class="text-xs font-bold text-red-600 ...">Hapus</button>
                                                        </form>
                                                    @endif
                                                @endif
                                            </div>
                                        </td>
                                    </tr>
                                @empty
                                    <tr>
                                        <td colspan="8" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">Belum ada data penyewa kost.</td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>

                    <!-- Pagination -->
                    <div class="mt-6">
                        {{ $penyewa->links('vendor.pagination.neo-brutalist') }}
                    </div>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Jika penyewa sedang berada di trash (`trashed()`), tampilkan hanya tombol `Restore`. Jika aktif/nonaktif normal, tampilkan `Detail`, `Edit`, tautan `Checkout` (khusus `aktif`), dan form `Hapus` (khusus bila belum punya tagihan sama sekali).
- Fungsi: `($penyewaItem->tagihan_count ?? 0) == 0` bergantung pada `withCount('tagihan')` di `PenyewaController::index()`. Form hapus memakai `data-confirm` dan `data-confirm-danger="true"` yang dicegat oleh `window.brutalistConfirm`.
- Kegunaan: Melindungi integritas riwayat keuangan dengan menyembunyikan tombol hapus bagi penyewa yang sudah pernah diterbitkan tagihan (penyewa seperti itu harus diselesaikan lewat `Checkout`, bukan dihapus).
- Manfaat & Dampak: Jika `withCount('tagihan')` lupa dipasang di controller, fallback `?? 0` akan membuat tombol `Hapus` muncul untuk **semua** penyewa (walau proteksi akhir tetap di controller). Juga perhatikan teks konfirmasi menyebut "menghapus permanen", sedangkan model `Penyewa` memakai `SoftDeletes` sehingga `PenyewaController::destroy()` menjalankan soft delete pada record `Penyewa`.

**Catatan Baris Kritis**
- Baris 23 & 26: `request()->query()` ikut meneruskan parameter `page` ke route ekspor; controller ekspor wajib memakai `get()` agar seluruh baris terfilter ikut keluar.
- Baris 143: Fallback `($penyewaItem->tagihan_count ?? 0) == 0` akan menampakkan tombol `Hapus` pada semua baris jika `withCount('tagihan')` sampai terlewat di query index.
- Baris 144: Copy `data-confirm` menyebut "menghapus permanen", padahal `Penyewa` memakai `SoftDeletes` (bisa di-restore lewat baris 125).
- Baris 106: `\Carbon\Carbon::parse($penyewaItem->tanggal_masuk)` mengasumsikan `tanggal_masuk` tidak `null`; jika `null`, Carbon akan mengembalikan tanggal hari ini secara diam-diam.

---

## `resources/views/admin/penyewa/create.blade.php` (169 baris)

**Konteks File**
Halaman registrasi penyewa baru secara manual oleh admin, dikembalikan oleh `App\Http\Controllers\Admin\PenyewaController::create()` dengan variabel `$kamar` (daftar kamar berstatus tersedia). Saat disubmit ke `admin.penyewa.store`, backend membuat akun user, menyimpan data penyewa beserta wali, dan mengirim kredensial login default melalui WhatsApp.

### Bedah Per Baris / Blok Kode

#### Baris 1-26: Layout, flash message, dan pembuka form dengan guard double-submit
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Registrasi Penyewa Baru') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">
                    
                    <div class="mb-8 flex justify-between items-center">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Form Registrasi Penyewa</h3>
                            <p class="admin-subtitle">Masukkan data diri penyewa, wali/orang tua, serta detail kamar yang disewa.</p>
                        </div>
                        <a href="{{ route('admin.penyewa.index') }}" class="text-sm font-bold text-blue-600 ...">&larr; Kembali</a>
                    </div>

                    <!-- Flash Messages & Validation Errors -->
                    <x-flash-message />

                    <form action="{{ route('admin.penyewa.store') }}" method="POST" class="space-y-8" onsubmit="if(this.checkValidity()){ this.querySelector('button[type=submit]').disabled=true; this.querySelector('button[type=submit]').innerText='Memproses...'; }">
                        @csrf
```
- Arti: Membuka layout, memasang `<x-flash-message />` untuk menampilkan error validasi maupun pesan error session, lalu membuka form POST ke `admin.penyewa.store` dengan skrip `onsubmit` inline yang menonaktifkan tombol submit setelah validasi HTML5 lolos.
- Fungsi: `this.checkValidity()` mengecek semua atribut `required`, `type="email"`, `minlength`, `maxlength`, dan `min` bawaan browser. Hanya jika valid, tombol submit dikunci (`disabled=true`) dan teksnya berubah jadi `'Memproses...'`.
- Kegunaan: Mencegah admin mengirim dua request registrasi sekaligus yang bisa memicu error duplikat email/NIK atau pengiriman pesan WhatsApp ganda.
- Manfaat & Dampak: Pengecekan `this.checkValidity()` mencegah tombol terkunci permanen saat ada field wajib yang belum diisi. Namun jika admin menekan submit lalu browser menolak karena koneksi putus atau menekan tombol Back (bfcache), tombol perlu dimuat ulang agar aktif kembali.

#### Baris 27-71: Seksi 1 (Data Diri Penyewa) dan seksi 2 (Data Wali / Orang Tua)
```blade
                        <!-- Section 1: Data Akun & Diri Penyewa -->
                        <div class="border-b border-slate-100 dark:border-slate-700/50 pb-6">
                            <h4 class="admin-section-title">1. Data Diri Penyewa</h4>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <div>
                                    <label for="nama" class="admin-label">Nama Lengkap</label>
                                    <input id="nama" name="nama" type="text" class="admin-input" value="{{ old('nama') }}" required autofocus />
                                </div>
                                <div>
                                    <label for="nik" class="admin-label">NIK (KTP - 16 Digit)</label>
                                    <input id="nik" name="nik" type="text" class="admin-input" value="{{ old('nik') }}" required maxlength="16" minlength="16" />
                                </div>
                                <div>
                                    <label for="email" class="admin-label">Alamat Email</label>
                                    <input id="email" name="email" type="email" class="admin-input" value="{{ old('email') }}" required />
                                </div>
                                <div>
                                    <label for="no_hp" class="admin-label">Nomor HP / WhatsApp</label>
                                    <input id="no_hp" name="no_hp" type="text" class="admin-input" value="{{ old('no_hp') }}" placeholder="Contoh: 081234567890" required />
                                    <p class="text-[10px] text-slate-400 mt-1">Digunakan untuk mengirimkan kredensial login default via WhatsApp.</p>
                                </div>
                            </div>
                        </div>

                        <!-- Section 2: Informasi Wali / Orang Tua -->
                        <div class="border-b border-slate-100 dark:border-slate-700/50 pb-6">
                            <h4 class="admin-section-title">2. Data Wali / Orang Tua</h4>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <div>
                                    <label for="nama_wali" class="admin-label">Nama Wali / Orang Tua</label>
                                    <input id="nama_wali" name="nama_wali" type="text" class="admin-input" value="{{ old('nama_wali') }}" required />
                                </div>
                                <div>
                                    <label for="no_wali" class="admin-label">Nomor HP Wali</label>
                                    <input id="no_wali" name="no_wali" type="text" class="admin-input" value="{{ old('no_wali') }}" placeholder="Contoh: 081234567890" required />
                                    <p class="text-[10px] text-slate-400 mt-1">Wajib digunakan untuk notifikasi eskalasi keterlambatan pembayaran.</p>
                                </div>
                            </div>
                        </div>
```
- Arti: Enam field identitas wajib (nama lengkap, NIK tepat 16 karakter, email, nomor HP penyewa, nama wali, nomor HP wali) dalam dua seksi 2 kolom, semuanya memulihkan nilai lewat `old()`.
- Fungsi: `nik` memakai `type="text"` (bukan `number`, agar angka nol di awal dan 16 digit tidak kehilangan presisi atau memunculkan panah spin), dengan `minlength="16"` dan `maxlength="16"`.
- Kegunaan: Menyiapkan data akun login penyewa dan nomor kontak darurat/wali untuk fitur eskalasi tagihan (telat 2 bulan via Fonnte).
- Manfaat & Dampak: Tidak ada atribut `pattern="[0-9]{16}"` maupun `inputmode="numeric"` pada `nik`, sehingga di sisi klien huruf sebanyak 16 karakter tetap lolos validasi HTML5 sebelum ditolak oleh aturan `digits:16` di backend.

#### Baris 73-145: Seksi 3 (Detail Kamar & Sewa), input rupiah opsional, dan tombol aksi
```blade
                        <!-- Section 3: Informasi Kamar & Sewa -->
                        <div class="pb-6">
                            <h4 class="admin-section-title">3. Detail Kamar & Sewa</h4>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <div>
                                    <label for="kamar_id" class="admin-label">Pilih Kamar (Yang Tersedia)</label>
                                    <select id="kamar_id" name="kamar_id" class="admin-select" required>
                                        <option value="">-- Pilih Kamar --</option>
                                        @foreach($kamar as $k)
                                            <option value="{{ $k->id }}" {{ old('kamar_id') == $k->id ? 'selected' : '' }}>
                                                Lantai {{ $k->lantai }} - Kamar {{ $k->nomor_kamar }} ({{ ucfirst($k->tipe) }} - Rp {{ number_format($k->harga_bulan, 0, ',', '.') }}/bln)
                                            </option>
                                        @endforeach
                                    </select>
                                </div>
                                <div>
                                    <label for="tanggal_masuk" class="admin-label">Tanggal Masuk</label>
                                    <input id="tanggal_masuk" name="tanggal_masuk" type="date" class="admin-input" value="{{ old('tanggal_masuk') }}" required />
                                </div>
                                <div>
                                    <label for="tipe_sewa" class="admin-label">Tipe Sewa</label>
                                    <select id="tipe_sewa" name="tipe_sewa" class="admin-select" required>
                                        <option value="bulanan" {{ old('tipe_sewa') == 'bulanan' ? 'selected' : '' }}>Bulanan</option>
                                        <option value="mingguan" {{ old('tipe_sewa') == 'mingguan' ? 'selected' : '' }}>Mingguan</option>
                                        <option value="harian" {{ old('tipe_sewa') == 'harian' ? 'selected' : '' }}>Harian</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="durasi" class="admin-label">Durasi Sewa</label>
                                    <input id="durasi" name="durasi" type="number" class="admin-input" value="{{ old('durasi', 1) }}" min="1" required />
                                    <p class="text-[10px] text-slate-400 mt-1" id="durasi-help">Menentukan jumlah satuan tipe sewa (misal: 3 untuk 3 bulan).</p>
                                </div>
                                <div>
                                    <label for="harga_sewa_display" class="admin-label">Harga Sewa per Bulan (Opsional)</label>
                                    <input type="hidden" name="harga_sewa" id="harga_sewa" value="{{ old('harga_sewa') }}">
                                    <input id="harga_sewa_display" type="text" class="admin-input rupiah-input" data-target="harga_sewa" value="{{ old('harga_sewa') }}" placeholder="Kosongkan untuk otomatis setara harga kamar" />
                                    <p class="text-[10px] text-slate-400 mt-1">Jika dikosongkan, default harga sewa disetarakan dengan kamar yang dipilih.</p>
                                </div>
                                <div>
                                    <label for="deposit_display" class="admin-label">Uang Jaminan (Deposit) - Opsional</label>
                                    <input type="hidden" name="deposit" id="deposit" value="{{ old('deposit') }}">
                                    <input id="deposit_display" type="text" class="admin-input rupiah-input" data-target="deposit" value="{{ old('deposit') }}" placeholder="Kosongkan untuk otomatis setara 1 bulan sewa" />
                                    <p class="text-[10px] text-slate-400 mt-1">Jika dikosongkan, default deposit disetara harga sewa 1 bulan kamar yang dipilih.</p>
                                </div>
                                <div class="md:col-span-2">
                                    <label for="catatan" class="admin-label">Catatan Tambahan (Opsional)</label>
                                    <textarea id="catatan" name="catatan" class="admin-textarea">{{ old('catatan') }}</textarea>
                                </div>
                            </div>
                        </div>

                        <div class="flex justify-end gap-4 mt-8">
                            <a href="{{ route('admin.penyewa.index') }}" class="admin-btn-secondary">Batal</a>
                            <button type="submit" class="admin-btn-primary">Daftarkan Penyewa</button>
                        </div>
                    </form>
```
- Arti: Tujuh field kontrak sewa: pilihan kamar tersedia, tanggal masuk, tipe sewa (`bulanan`, `mingguan`, `harian`), durasi (default `1`), harga sewa opsional, deposit opsional, dan catatan tambahan.
- Fungsi: `harga_sewa` dan `deposit` memakai pola dual input hidden + `.rupiah-input` (dikelola skrip `layouts/app.blade.php` baris 172), tanpa atribut `required` sehingga admin boleh mengosongkannya agar backend otomatis mengisi nilai setara harga kamar 1 bulan.
- Kegunaan: Memberi fleksibilitas saat ada kesepakatan harga khusus atau deposit berbeda tanpa memaksa admin menghitung ulang ketika tarifnya standar.
- Manfaat & Dampak: Tidak ada `<option>` khusus atau pesan peringatan bila `$kamar` kosong (semua kamar sedang terisi); dropdown hanya menampilkan `-- Pilih Kamar --`. Ada juga salah ketik kecil di teks bantu baris 121 ("disetara" alih-alih "disetarakan dengan").

#### Baris 147-169: Skrip dinamis teks bantuan `#durasi-help`
```javascript
    <!-- Script to dynamically update duration input label help based on selected tipe sewa -->
    <script>
        document.addEventListener('DOMContentLoaded', function () {
            const tipeSewa = document.getElementById('tipe_sewa');
            const durasiHelp = document.getElementById('durasi-help');

            function updateHelpText() {
                const selected = tipeSewa.value;
                if (selected === 'bulanan') {
                    durasiHelp.textContent = 'Durasi dalam satuan bulan (Maksimal 12 bulan).';
                } else if (selected === 'mingguan') {
                    durasiHelp.textContent = 'Durasi dalam satuan minggu (Maksimal 8 minggu).';
                } else if (selected === 'harian') {
                    durasiHelp.textContent = 'Durasi dalam satuan hari (Maksimal 30 hari).';
                }
            }

            tipeSewa.addEventListener('change', updateHelpText);
            updateHelpText(); // run on load

        });
    </script>
</x-app-layout>
```
- Arti: Mengganti isi paragraf `#durasi-help` setiap kali pilihan `#tipe_sewa` berubah (dan sekali saat halaman selesai dimuat) agar satuan serta batas maksimumnya sesuai (`12 bulan`, `8 minggu`, atau `30 hari`).
- Fungsi: Memakai `textContent` (aman dari XSS) untuk memperbarui teks bantuan berdasarkan nilai `tipeSewa.value`.
- Kegunaan: Memberi panduan aturan bisnis durasi sewa sebelum admin menekan submit.
- Manfaat & Dampak: Skrip ini **hanya** mengubah teks bantuan, tidak ikut mengatur atribut `max` pada `<input id="durasi">`. Jadi jika admin mengetik `99` bulan, HTML5 tetap meloloskannya dan baru ditolak oleh validasi backend.

**Catatan Baris Kritis**
- Baris 24: Guard `onsubmit` mengunci tombol submit lewat `disabled=true` hanya jika `this.checkValidity()` bernilai `true`, sehingga mencegah registrasi dan notifikasi WhatsApp ganda.
- Baris 112-120: Kedua input opsional (`harga_sewa` dan `deposit`) bergantung pada skrip `.rupiah-input` di `layouts/app.blade.php` untuk menyinkronkan angka bersih ke input hidden.
- Baris 153-162: Batas maksimal durasi (`12`/`8`/`30`) hanya ditampilkan sebagai teks di `#durasi-help`, belum diterapkan ke atribut `max` elemen `<input id="durasi">`.

---

## `resources/views/admin/penyewa/edit.blade.php` (185 baris)

**Konteks File**
Halaman ubah data penyewa yang dikembalikan oleh `App\Http\Controllers\Admin\PenyewaController::edit()` dengan variabel `$penyewa` dan `$kamar` (termasuk kamar yang sedang ditempati penyewa ini). Secara visual sama dengan `create.blade.php`, tetapi memakai `@method('PUT')`, mewajibkan `harga_sewa` dan `deposit` (dibungkus `intval()`), dan menambahkan kotak status baca-saja karena perubahan status hanya boleh lewat alur checkout.

### Bedah Per Baris / Blok Kode

#### Baris 1-27: Layout, flash message, dan pembuka form PUT dengan guard double-submit
```blade
<x-app-layout>
    ...
                    <div class="mb-8 flex justify-between items-center">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Form Edit Data Penyewa</h3>
                            <p class="admin-subtitle">Perbarui data diri, wali, atau alokasi kamar sewa untuk penyewa terpilih.</p>
                        </div>
                        <a href="{{ route('admin.penyewa.show', $penyewa->id) }}" class="text-sm font-bold text-blue-600 ...">&larr; Kembali ke Detail</a>
                    </div>

                    <x-flash-message />

                    <form action="{{ route('admin.penyewa.update', $penyewa->id) }}" method="POST" class="space-y-8" onsubmit="if(this.checkValidity()){ this.querySelector('button[type=submit]').disabled=true; this.querySelector('button[type=submit]').innerText='Memproses...'; }">
                        @csrf
                        @method('PUT')
```
- Arti: Membuka halaman edit dengan tautan kembali mengarah ke `admin.penyewa.show` (bukan `index`), menampilkan `<x-flash-message />`, dan membuka form `PUT` ke `admin.penyewa.update` dengan proteksi double-submit yang sama seperti halaman tambah.
- Fungsi: `@method('PUT')` memetakan request POST ke method `update()` di `PenyewaController`.
- Kegunaan: Memperbarui profil, kontak wali, kamar, atau nominal sewa penyewa eksisting.
- Manfaat & Dampak: Mengarahkan tombol kembali ke halaman detail membuat admin tidak kehilangan konteks penyewa yang baru saja dilihat.

#### Baris 28-120: Seksi 1, seksi 2, dan field kontrak seksi 3 yang terisi data lama
```blade
                        <!-- Section 1: Data Akun & Diri Penyewa -->
                        ...
                        <input id="nama" name="nama" type="text" ... value="{{ old('nama', $penyewa->user->nama ?? '') }}" required />
                        <input id="nik" name="nik" type="text" ... value="{{ old('nik', $penyewa->nik) }}" required maxlength="16" minlength="16" />
                        <input id="email" name="email" type="email" ... value="{{ old('email', $penyewa->user->email ?? '') }}" required />
                        <input id="no_hp" name="no_hp" type="text" ... value="{{ old('no_hp', $penyewa->user->no_hp ?? '') }}" required />

                        <!-- Section 2: Informasi Wali / Orang Tua -->
                        ...
                        <input id="nama_wali" name="nama_wali" ... value="{{ old('nama_wali', $penyewa->nama_wali) }}" required />
                        <input id="no_wali" name="no_wali" ... value="{{ old('no_wali', $penyewa->no_wali) }}" required />

                        <!-- Section 3: Informasi Kamar & Sewa -->
                        <select id="kamar_id" name="kamar_id" class="admin-select" required>
                            @foreach($kamar as $k)
                                <option value="{{ $k->id }}" {{ old('kamar_id', $penyewa->kamar_id) == $k->id ? 'selected' : '' }}>
                                    Lantai {{ $k->lantai }} - Kamar {{ $k->nomor_kamar }} ({{ ucfirst($k->tipe) }} - Rp {{ number_format($k->harga_bulan, 0, ',', '.') }}/bln)
                                </option>
                            @endforeach
                        </select>
                        <input id="tanggal_masuk" name="tanggal_masuk" type="date" ... value="{{ old('tanggal_masuk', \Carbon\Carbon::parse($penyewa->tanggal_masuk)->format('Y-m-d')) }}" required />
                        <select id="tipe_sewa" name="tipe_sewa" ... required>
                            <option value="bulanan" {{ old('tipe_sewa', $penyewa->tipe_sewa) == 'bulanan' ? 'selected' : '' }}>Bulanan</option>
                            <option value="mingguan" {{ old('tipe_sewa', $penyewa->tipe_sewa) == 'mingguan' ? 'selected' : '' }}>Mingguan</option>
                            <option value="harian" {{ old('tipe_sewa', $penyewa->tipe_sewa) == 'harian' ? 'selected' : '' }}>Harian</option>
                        </select>
                        <input id="durasi" name="durasi" type="number" ... value="{{ old('durasi', $penyewa->durasi) }}" min="1" required />
                        <input type="hidden" name="harga_sewa" id="harga_sewa" value="{{ old('harga_sewa', intval($penyewa->harga_sewa)) }}">
                        <input id="harga_sewa_display" type="text" class="admin-input rupiah-input" data-target="harga_sewa" value="{{ old('harga_sewa', intval($penyewa->harga_sewa)) }}" required />
                        <input type="hidden" name="deposit" id="deposit" value="{{ old('deposit', intval($penyewa->deposit)) }}">
                        <input id="deposit_display" type="text" class="admin-input rupiah-input" data-target="deposit" value="{{ old('deposit', intval($penyewa->deposit)) }}" required />
```
- Arti: Seluruh field data diri, wali, dan kontrak sewa sudah terisi otomatis dari model `$penyewa` (dan `$penyewa->user`).
- Fungsi: `tanggal_masuk` diformat ke `Y-m-d` karena `<input type="date">` HTML5 wajib menerima format ISO `YYYY-MM-DD`. `harga_sewa` dan `deposit` berstatus `required` (berbeda dengan halaman tambah) serta dibungkus `intval()` untuk membuang ekor `.00` sebelum diformat `.rupiah-input`. Dropdown `kamar_id` tidak lagi punya opsi placeholder `-- Pilih Kamar --`.
- Kegunaan: Memungkinkan admin memindahkan kamar penyewa, mengoreksi NIK/nomor wali, mengubah tarif sewa, atau menyesuaikan `tipe_sewa` dan `durasi`.
- Manfaat & Dampak: Karena belum ada antarmuka Blade untuk memanggil `PenyewaController::perpanjang()` (perpanjangan kontrak manual harian/mingguan), penyesuaian `durasi` secara manual di halaman ini menjadi satu-satunya cara mengubah angka durasi di UI, meskipun perubahan lewat `update()` tidak menjalankan alur `BillingService::perpanjangKontrakManual()` (tidak menerbitkan tagihan perpanjangan otomatis).

#### Baris 121-156: Kotak status baca-saja, catatan tambahan, dan tombol aksi
```blade
                                <!-- Status Keaktifan (Readonly — ubah status hanya via tombol Checkout) -->
                                <div>
                                    <label class="admin-label">Status Penyewa</label>
                                    <div class="admin-input flex items-center gap-2 bg-slate-50 cursor-not-allowed select-none">
                                        @if($penyewa->status === 'aktif')
                                            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-green-100 text-green-700 border border-green-200">
                                                <span class="w-1.5 h-1.5 rounded-full bg-green-500"></span>
                                                Aktif
                                            </span>
                                        @else
                                            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-500 border border-slate-200">
                                                <span class="w-1.5 h-1.5 rounded-full bg-slate-400"></span>
                                                Nonaktif
                                            </span>
                                        @endif
                                        <span class="text-xs text-slate-400 ml-1">Status hanya dapat diubah melalui tombol Checkout.</span>
                                    </div>
                                </div>
                                <!-- Catatan Tambahan -->
                                <div class="md:col-span-2">
                                    <label for="catatan" class="admin-label">Catatan Tambahan (Opsional)</label>
                                    <textarea id="catatan" name="catatan" class="admin-textarea">{{ old('catatan', $penyewa->catatan) }}</textarea>
                                </div>
                            </div>
                        </div>

                        <!-- Action Buttons -->
                        <div class="flex justify-end gap-4 mt-8">
                            <a href="{{ route('admin.penyewa.show', $penyewa->id) }}" class="admin-btn-secondary">Batal</a>
                            <button type="submit" class="admin-btn-primary">Simpan Perubahan</button>
                        </div>
                    </form>
```
- Arti: Menampilkan status penyewa (`Aktif` atau `Nonaktif`) dalam `<div>` berkelas `cursor-not-allowed` tanpa elemen `<input>`, diikuti textarea catatan dan tombol `Batal`/`Simpan Perubahan`.
- Fungsi: Karena tidak ada tag `<input name="status">` maupun `<select name="status">`, field `status` tidak ikut dikirim saat form disubmit.
- Kegunaan: Memaksa admin menempuh alur checkout resmi (yang mencatat pengembalian deposit, potongan kerusakan, dan tanggal keluar) alih-alih sekadar menonaktifkan status penyewa dari form edit.
- Manfaat & Dampak: Desain ini mencegah data yatim antara status penyewa, deposit, dan tanggal keluar. Secara visual, badge di blok ini memakai `rounded-full` (berbeda dari `admin-badge` sudut tajam neo-brutalist) dan tidak menambahkan varian `dark:bg-...` pada `bg-slate-50`, sehingga terlihat terlalu terang di dark mode.

#### Baris 163-185: Skrip dinamis `#durasi-help`
```javascript
    <!-- Script to dynamically update duration input label help based on selected tipe sewa -->
    <script>
        document.addEventListener('DOMContentLoaded', function () {
            const tipeSewa = document.getElementById('tipe_sewa');
            const durasiHelp = document.getElementById('durasi-help');

            function updateHelpText() {
                const selected = tipeSewa.value;
                if (selected === 'bulanan') {
                    durasiHelp.textContent = 'Durasi dalam satuan bulan (Maksimal 12 bulan).';
                } else if (selected === 'mingguan') {
                    durasiHelp.textContent = 'Durasi dalam satuan minggu (Maksimal 8 minggu).';
                } else if (selected === 'harian') {
                    durasiHelp.textContent = 'Durasi dalam satuan hari (Maksimal 30 hari).';
                }
            }

            tipeSewa.addEventListener('change', updateHelpText);
            updateHelpText(); // run on load

        });
    </script>
</x-app-layout>
```
- Arti: Salinan identik dari skrip `create.blade.php` baris 148-168 yang mengubah teks `#durasi-help` saat halaman dimuat dan ketika `#tipe_sewa` diganti.
- Fungsi: Menjaga teks bantuan satuan durasi tetap sesuai nilai `$penyewa->tipe_sewa` awal maupun setelah diubah.
- Kegunaan: Memberi info batas maksimum (`12`/`8`/`30`) pada halaman edit.
- Manfaat & Dampak: Sama seperti `create.blade.php`, tidak mengatur atribut `max` pada input `#durasi` dan tidak dibungkus `@push('scripts')`.

**Catatan Baris Kritis**
- Baris 110-118: `intval($penyewa->harga_sewa)` dan `intval($penyewa->deposit)` wajib ada agar angka desimal `.00` dari database tidak berlipat 100 kali ketika dibersihkan `.rupiah-input`.
- Baris 122-138: Status sengaja dijadikan tampilan baca-saja tanpa `<input>` untuk memaksa alur checkout; pastikan `PenyewaController::update()` juga tidak memasukkan `status` ke array yang boleh diubah (mass assignment/validation) agar tidak bisa disusupi via DevTools.
- Baris 124: Tidak ada kelas `dark:bg-...` pada `bg-slate-50`, membuat kotak status terlalu kontras di mode gelap.

---

## `resources/views/admin/penyewa/show.blade.php` (169 baris)

**Konteks File**
Halaman profil rinci satu penyewa yang dikembalikan oleh `App\Http\Controllers\Admin\PenyewaController::show()` (yang terlebih dulu memanggil `$penyewa->loadCount('tagihan')`). File ini menampilkan data diri, akun, wali, kamar, tarif sewa aktif, deposit, catatan internal, serta tombol `Hapus Penyewa` (jika belum punya tagihan), `Checkout Penyewa` (jika aktif), dan `Edit Data`. Meski `PenyewaController::perpanjang()` ada di backend (baris 529), halaman ini maupun view `admin/penyewa/` lainnya belum menyediakan tombol atau form untuk memanggilnya.

### Bedah Per Baris / Blok Kode

#### Baris 1-21: Layout, header, dan tautan kembali
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Detail Penyewa') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <!-- Header -->
                    <div class="flex justify-between items-center mb-8 border-b border-slate-100 dark:border-slate-700/50 pb-4">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Detail Profil Penyewa</h3>
                            <p class="admin-subtitle">Informasi lengkap data diri, kamar sewa, dan wali penyewa.</p>
                        </div>
                        <a href="{{ route('admin.penyewa.index') }}" class="text-sm font-bold text-blue-600 ...">&larr; Kembali ke Daftar</a>
                    </div>
```
- Arti: Membuka layout, mengisi header `Detail Penyewa`, dan menampilkan judul kartu bersama tautan kembali ke daftar penyewa.
- Fungsi: Membungkus profil dalam kontainer `max-w-4xl` dan `admin-card`.
- Kegunaan: Memberi orientasi dan jalan pulang ke daftar utama.
- Manfaat & Dampak: Berbeda dari `index`, `create`, `edit`, dan `checkout`, file `show.blade.php` **tidak** menyertakan `<x-flash-message />` maupun `<x-toast />`. Jika controller melakukan redirect balik ke `admin.penyewa.show` dengan pesan `with('success', ...)` (seperti setelah `update()` atau `checkout`), pesan flash tidak akan muncul di sini kecuali layout `app.blade.php` ikut menampilkannya.

#### Baris 22-73: Kolom kiri (Data Diri & Akun serta Wali / Orang Tua)
```blade
                    <!-- Main Grid -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-8">

                        <!-- Left Column: Data Diri & Akun -->
                        <div class="space-y-6">
                            <div>
                                <h4 class="font-bold text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">1. Data Diri & Akun</h4>
                                <div class="bg-white dark:bg-slate-900 border-2 border-black dark:border-white p-5 rounded-none space-y-4 ...">
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Nama Lengkap</span>
                                        <div class="text-sm font-bold ... mt-0.5">{{ $penyewa->user->nama ?? '-' }}</div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">NIK (KTP)</span>
                                        <div class="text-sm font-bold ... mt-0.5">{{ $penyewa->nik }}</div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Alamat Email</span>
                                        <div class="text-sm font-bold ... mt-0.5">{{ $penyewa->user->email ?? '-' }}</div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Nomor HP / WhatsApp</span>
                                        <div class="text-sm font-bold ... mt-0.5">{{ $penyewa->user->no_hp ?? '-' }}</div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Status Akun</span>
                                        <div class="mt-1.5">
                                            @if($penyewa->status === 'aktif')
                                                <span class="admin-badge admin-badge-success">Aktif</span>
                                            @else
                                                <span class="admin-badge admin-badge-danger">Nonaktif / Keluar</span>
                                            @endif
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- Data Wali -->
                            <div>
                                <h4 class="font-bold text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">2. Wali / Orang Tua</h4>
                                <div class="bg-white dark:bg-slate-900 border-2 border-black dark:border-white p-5 rounded-none space-y-4 ...">
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Nama Wali</span>
                                        <div class="text-sm font-bold ... mt-0.5">{{ $penyewa->nama_wali }}</div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Nomor HP Wali</span>
                                        <div class="text-sm font-bold ... mt-0.5">{{ $penyewa->no_wali }}</div>
                                    </div>
                                </div>
                            </div>
                        </div>
```
- Arti: Dua kotak berbingkai tebal di sisi kiri: kotak pertama memuat nama, NIK, email, nomor HP, dan badge status akun; kotak kedua memuat nama dan nomor HP wali.
- Fungsi: Memakai `?? '-'` untuk properti yang diambil lewat relasi `user`, serta membedakan badge hijau `Aktif` dan merah `Nonaktif / Keluar`.
- Kegunaan: Memudahkan admin mengecek identitas dan menyalin nomor telepon penyewa atau wali.
- Manfaat & Dampak: Semua data pribadi dicetak sebagai teks biasa (tanpa link `tel:` atau `mailto:`/`wa.me`), dan di-escape otomatis oleh `{{ ... }}`.

#### Baris 75-142: Kolom kanan (Informasi Kamar & Kontrak serta Catatan Internal)
```blade
                        <!-- Right Column: Kamar & Detail Sewa -->
                        <div class="space-y-6">
                            <div>
                                <h4 class="font-bold text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">3. Informasi Kamar & Kontrak</h4>
                                <div class="bg-white dark:bg-slate-900 border-2 border-black dark:border-white p-5 rounded-none space-y-4 ...">
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Nomor Kamar</span>
                                        <div class="text-sm font-bold ... mt-0.5">
                                            @if($penyewa->kamar)
                                                Kamar {{ $penyewa->kamar->nomor_kamar }} (Lantai {{ $penyewa->kamar->lantai }})
                                            @else
                                                <span class="text-slate-400 italic">Belum ditentukan</span>
                                            @endif
                                        </div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Tipe & Harga Pokok Kamar</span>
                                        <div class="text-sm font-bold ... capitalize mt-0.5">
                                            @if($penyewa->kamar)
                                                {{ $penyewa->kamar->tipe }} - Rp {{ number_format($penyewa->kamar->harga_bulan, 0, ',', '.') }}/bln
                                            @else
                                                <span class="text-slate-400 italic">-</span>
                                            @endif
                                        </div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Harga Sewa Aktif Penyewa</span>
                                        <div class="text-sm font-bold ... mt-0.5">
                                            Rp {{ number_format($penyewa->harga_sewa ?? ($penyewa->kamar ? $penyewa->kamar->harga_bulan : 0), 0, ',', '.') }}/bln
                                        </div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Tipe Sewa & Durasi</span>
                                        <div class="text-sm font-bold ... capitalize mt-0.5">
                                            {{ $penyewa->durasi_formatted ?? ($penyewa->tipe_sewa . ' (' . $penyewa->durasi . ')') }}
                                        </div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Tanggal Masuk</span>
                                        <div class="text-sm font-bold ... mt-0.5">
                                            {{ \Carbon\Carbon::parse($penyewa->tanggal_masuk)->format('d F Y') }}
                                        </div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Tanggal Keluar (Jika Sudah Checkout)</span>
                                        <div class="text-sm font-bold ... mt-0.5">
                                            {{ $penyewa->tanggal_keluar ? \Carbon\Carbon::parse($penyewa->tanggal_keluar)->format('d F Y') : 'Masih aktif' }}
                                        </div>
                                    </div>
                                    <div>
                                        <span class="text-xs text-slate-400 font-medium">Uang Jaminan (Deposit)</span>
                                        <div class="text-sm font-extrabold text-blue-600 dark:text-blue-400 mt-0.5">
                                            Rp {{ number_format($penyewa->deposit, 0, ',', '.') }}
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- Catatan -->
                            <div>
                                <h4 class="font-bold text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">Catatan Internal</h4>
                                <div class="bg-white dark:bg-slate-900 border-2 border-black dark:border-white p-5 rounded-none text-sm text-slate-700 dark:text-slate-300 leading-relaxed font-bold">
                                    {{ $penyewa->catatan ?: 'Tidak ada catatan tambahan.' }}
                                </div>
                            </div>
                        </div>
                    </div>
```
- Arti: Menampilkan rincian kamar, memisahkan "Harga Pokok Kamar" (dari tabel `kamar`) dengan "Harga Sewa Aktif Penyewa" (dari tabel `penyewa`), durasi sewa, tanggal masuk, tanggal keluar, deposit, dan kotak catatan internal.
- Fungsi: `tanggal_masuk` dan `tanggal_keluar` diformat dengan `Carbon::parse(...)->format('d F Y')` (nama bulan penuh, misalnya `17 December 2026` tergantung locale PHP). Jika `tanggal_keluar` kosong, tampil teks `Masih aktif`.
- Kegunaan: Memudahkan admin melihat apakah penyewa ini mendapat tarif negosiasi yang berbeda dari tarif standar kamar dan mengecek nominal deposit sebelum memproses checkout.
- Manfaat & Dampak: Pemisahan `harga_bulan` dan `harga_sewa` sangat membantu saat ada kenaikan harga kamar bagi penyewa baru sementara penyewa lama masih memakai tarif lama. Seperti di `kamar/show.blade.php`, kotak catatan tidak memakai `whitespace-pre-line`, sehingga baris baru menyatu.

#### Baris 144-169: Tombol aksi bawah (Hapus, Checkout, Edit)
```blade
                    <!-- Footer Action Buttons -->
                    <div class="flex justify-end gap-4 mt-10 pt-6 border-t-2 border-black dark:border-white">
                        @if(($penyewa->tagihan_count ?? 0) == 0)
                            <form action="{{ route('admin.penyewa.destroy', $penyewa->id) }}" method="POST" data-confirm="Apakah Anda yakin ingin menghapus permanen penyewa dan akun loginnya?" data-title="Hapus Penyewa" data-confirm-danger="true">
                                @csrf
                                @method('DELETE')
                                <button type="submit" class="admin-btn-danger !bg-red-600 hover:!bg-red-700">
                                    Hapus Penyewa
                                </button>
                            </form>
                        @endif
                        @if($penyewa->status === 'aktif')
                            <a href="{{ route('admin.penyewa.checkout.form', $penyewa->id) }}" class="admin-btn-danger inline-flex items-center justify-center">
                                Checkout Penyewa
                            </a>
                        @endif
                        <a href="{{ route('admin.penyewa.edit', $penyewa->id) }}" class="admin-btn-primary">
                            Edit Data
                        </a>
                    </div>

                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Hingga tiga tombol di pojok kanan bawah: `Hapus Penyewa` (tampil hanya bila `tagihan_count == 0`), `Checkout Penyewa` (tampil hanya bila `status === 'aktif'`), dan `Edit Data` (selalu tampil).
- Fungsi: `PenyewaController::show()` memuat `tagihan_count` lewat `$penyewa->loadCount('tagihan')` sehingga kondisi baris 146 tidak menjalankan query tambahan di view. Form hapus memakai `data-confirm` dan `data-confirm-danger="true"`.
- Kegunaan: Memisahkan aksi penghapusan data mentah (untuk penyewa salah input yang belum pernah ditagih) dari aksi penyelesaian sewa resmi (`Checkout Penyewa`).
- Manfaat & Dampak: Tidak ada tombol perpanjangan kontrak di sini; bila nanti fitur `PenyewaController::perpanjang()` (kontrak harian/mingguan) ingin dibuka ke admin, footer halaman ini adalah tempat paling alami untuk menaruh tombol/modalnya. Sama seperti di `penyewa/index.blade.php`, copy `data-confirm` menyebut "menghapus permanen" walau `Penyewa` memakai `SoftDeletes`.

**Catatan Baris Kritis**
- Baris 1-21: Halaman ini tidak menyertakan `<x-flash-message />` maupun `<x-toast />`, sehingga pesan flash setelah `update()` atau redirect ke `show` tidak ditampilkan di dalam view ini.
- Baris 146-154: Bergantung pada `$penyewa->loadCount('tagihan')` di `PenyewaController::show()`; copy `data-confirm` menyebut "permanen" sementara `Penyewa` memakai `SoftDeletes`.
- Baris 145-163: Belum ada UI (tombol/form) yang memanggil endpoint `PenyewaController::perpanjang()` meski method-nya sudah tersedia di backend.

---

## `resources/views/admin/penyewa/checkout.blade.php` (140 baris)

**Konteks File**
Halaman prosedur checkout dan penyelesaian uang jaminan (deposit) penyewa yang dikembalikan oleh `App\Http\Controllers\Admin\PenyewaController::checkoutForm()` (baris 399) dengan variabel `$penyewa`. Form ini mengirim POST multipart ke `admin.penyewa.checkout.process` dengan dua skenario: tanpa kerusakan (Skenario A, deposit kembali penuh) atau ada kerusakan (Skenario B, potongan biaya perbaikan, unggah bukti nota, dan rincian kerusakan).

### Bedah Per Baris / Blok Kode

#### Baris 1-42: Layout, flash message, dan kartu ringkas data hunian
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Prosedur Checkout Penyewa') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-4xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">
                    
                    <div class="mb-8 flex justify-between items-center border-b border-slate-100 dark:border-slate-700/50 pb-4">
                        <div>
                            <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Checkout Penyewa & Penyelesaian Finansial</h3>
                            <p class="admin-subtitle">Prosedur akhir masa sewa, penyesuaian uang jaminan (deposit), dan pelaporan kerusakan kamar.</p>
                        </div>
                        <a href="{{ route('admin.penyewa.show', $penyewa->id) }}" class="text-sm font-bold text-blue-600 ...">&larr; Batal & Kembali</a>
                    </div>

                    <!-- Display Server Success or Error Alerts -->
                    <x-flash-message />

                    <!-- Detail Penyewa Ringkas -->
                    <div class="mb-8 p-5 bg-slate-50 dark:bg-slate-900 border-2 border-black dark:border-white rounded-none ...">
                        <h4 class="font-bold text-xs text-blue-600 dark:text-blue-400 uppercase tracking-wider mb-3">Data Hunian Saat Ini</h4>
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 text-sm font-bold text-slate-800 dark:text-slate-100">
                            <div>
                                <span class="text-xs text-slate-400 font-medium block">Nama Penyewa</span>
                                {{ $penyewa->user->nama ?? '-' }}
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium block">Nomor Kamar</span>
                                Kamar {{ $penyewa->kamar->nomor_kamar ?? '-' }} ({{ ucfirst($penyewa->kamar->tipe ?? '-') }})
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium block">Jaminan Deposit Awal</span>
                                <span class="text-emerald-600 dark:text-emerald-400">Rp {{ number_format($penyewa->deposit, 0, ',', '.') }}</span>
                            </div>
                        </div>
                    </div>
```
- Arti: Membuka layout dengan `<x-flash-message />`, menampilkan judul prosedur checkout, tautan `Batal & Kembali` ke detail penyewa, dan satu kartu ringkas 3 kolom berisi nama penyewa, nomor/tipe kamar, serta nominal deposit awal berwarna hijau.
- Fungsi: Memberi referensi angka `$penyewa->deposit` tepat di atas form supaya admin tidak salah mengetik nominal potongan kerusakan.
- Kegunaan: Memverifikasi ulang identitas penyewa dan kamar sebelum mengeksekusi penutupan kontrak.
- Manfaat & Dampak: Fallback `?? '-'` melindungi render bila relasi `user` atau `kamar` tidak ada, namun `number_format($penyewa->deposit, ...)` mengasumsikan `deposit` bertipe numerik (bukan `null`).

#### Baris 43-68: Pembuka form checkout dan pilihan radio Skenario A / B
```blade
                    <!-- Form Checkout -->
                    <form action="{{ route('admin.penyewa.checkout.process', $penyewa->id) }}" method="POST" enctype="multipart/form-data" class="space-y-6" onsubmit="if(this.checkValidity()){ this.querySelector('button[type=submit]').disabled=true; this.querySelector('button[type=submit]').innerText='Memproses...'; }">
                        @csrf

                        <!-- Skenario Pilihan Kerusakan -->
                        <div>
                            <label class="admin-label block mb-2">Apakah terdapat kerusakan fasilitas kamar / denda keluar?</label>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                                <label class="flex items-center gap-3 p-4 bg-white dark:bg-slate-900 border-2 border-black dark:border-white cursor-pointer ...">
                                    <input type="radio" name="apakah_ada_kerusakan" value="0" {{ old('apakah_ada_kerusakan', '0') == '0' ? 'checked' : '' }} class="border-2 border-black focus:ring-0 text-blue-600 w-5 h-5" id="radio-no-damage">
                                    <div>
                                        <span class="block text-sm font-black text-slate-800 dark:text-white">Tidak Ada (Skenario A)</span>
                                        <span class="text-[10px] text-slate-400">Kamar steril. Uang jaminan deposit akan dikembalikan penuh (Rp {{ number_format($penyewa->deposit, 0, ',', '.') }}).</span>
                                    </div>
                                </label>

                                <label class="flex items-center gap-3 p-4 bg-white dark:bg-slate-900 border-2 border-black dark:border-white cursor-pointer ...">
                                    <input type="radio" name="apakah_ada_kerusakan" value="1" {{ old('apakah_ada_kerusakan') == '1' ? 'checked' : '' }} class="border-2 border-black focus:ring-0 text-blue-600 w-5 h-5" id="radio-has-damage">
                                    <div>
                                        <span class="block text-sm font-black text-slate-800 dark:text-white">Ada Kerusakan (Skenario B)</span>
                                        <span class="text-[10px] text-slate-400">Terdapat kerusakan fisik. Deposit akan dipotong untuk membiayai perbaikan.</span>
                                    </div>
                                </label>
                            </div>
                        </div>
```
- Arti: Form POST multipart dengan token `@csrf` dan guard `onsubmit` double-submit, berisi dua kartu radio `apakah_ada_kerusakan`: `0` (default, tanpa kerusakan) dan `1` (ada kerusakan).
- Fungsi: `old('apakah_ada_kerusakan', '0')` membuat `Tidak Ada (Skenario A)` terpilih saat halaman pertama kali dibuka, dan memulihkan pilihan `1` bila admin tadi memilih Skenario B lalu gagal validasi. `enctype="multipart/form-data"` diperlukan untuk unggah foto nota pada Skenario B.
- Kegunaan: Memisahkan jalur pengembalian deposit penuh dari jalur pencatatan potongan kerusakan dan pengeluaran perbaikan otomatis.
- Manfaat & Dampak: Berbeda dari tombol hapus dan konfirmasi reservasi, form checkout ini **tidak** memakai `data-confirm`. Begitu admin mengklik `Konfirmasi Checkout`, request langsung terkirim dan menonaktifkan penyewa.

#### Baris 69-96: Seksi dinamis detail kerusakan (Skenario B)
```blade
                        <!-- Dynamic Section for Repair Cost (Skenario B) -->
                        <div id="damage-details-section" class="{{ old('apakah_ada_kerusakan') == '1' ? 'block' : 'hidden' }} space-y-6 border-t-2 border-dashed border-slate-200 dark:border-slate-700 pt-6">
                            <h4 class="font-bold text-xs text-rose-600 dark:text-rose-400 uppercase tracking-wider">Detail Kerusakan & Potongan</h4>

                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <!-- Nominal Potongan -->
                                <div>
                                    <label for="nominal_potongan_display" class="admin-label">Nominal Potongan Biaya Perbaikan (Rp)</label>
                                    <input type="hidden" name="nominal_potongan" id="nominal_potongan" value="{{ old('nominal_potongan', 0) }}">
                                    <input id="nominal_potongan_display" type="text" class="admin-input rupiah-input" data-target="nominal_potongan" value="{{ old('nominal_potongan', 0) }}" placeholder="Contoh: 150.000" />
                                    <p class="text-[10px] text-slate-400 mt-1">Biaya perbaikan akan memotong deposit dan dicatat otomatis ke pengeluaran (kategori: perbaikan/fasilitas).</p>
                                </div>

                                <!-- Bukti Nota -->
                                <div>
                                    <label for="bukti_nota" class="admin-label">Unggah Foto Bukti Nota Perbaikan / Kerusakan</label>
                                    <input id="bukti_nota" name="bukti_nota" type="file" class="admin-input !p-1.5" accept="image/*" />
                                    <p class="text-[10px] text-slate-400 mt-1">Format gambar JPG, JPEG, PNG. Ukuran berkas maksimal 2MB.</p>
                                </div>
                            </div>

                            <!-- Keterangan Kerusakan -->
                            <div>
                                <label for="keterangan" class="admin-label">Keterangan / Rincian Kerusakan</label>
                                <textarea id="keterangan" name="keterangan" class="admin-textarea" placeholder="Contoh: Penggantian kunci pintu kamar yang patah dan cat ulang tembok tercoret.">{{ old('keterangan') }}</textarea>
                                <p class="text-[10px] text-slate-400 mt-1">Sebutkan secara mendalam item yang rusak agar laporan keuangan transparan.</p>
                            </div>
                        </div>
```
- Arti: Wadah `#damage-details-section` yang default-nya tersembunyi (`hidden`), kecuali `old('apakah_ada_kerusakan') == '1'`. Di dalamnya ada input nominal potongan (dual hidden + `.rupiah-input`, default `0`), upload foto bukti nota (`bukti_nota`), dan textarea rincian kerusakan (`keterangan`).
- Fungsi: Teks bantuan menjelaskan efek samping backend: nominal potongan mengurangi deposit yang dikembalikan sekaligus dicatat otomatis ke tabel pengeluaran kategori perbaikan/fasilitas.
- Kegunaan: Mendokumentasikan alasan pemotongan deposit secara transparan lengkap dengan bukti nota foto.
- Manfaat & Dampak: Ketiga field ini tidak memiliki atribut `required` yang dinyalakan secara dinamis saat Skenario B dipilih, dan tidak ada kalkulasi pratinjau `deposit - nominal_potongan` di sisi browser. Validasi bahwa potongan tidak melebihi deposit atau bukti nota wajib ada sepenuhnya bergantung pada controller.

#### Baris 98-113: Kotak peringatan aturan keamanan kamar dan tombol submit
```blade
                        <!-- Important Warning Rule -->
                        <div class="p-4 bg-amber-50 dark:bg-amber-950/40 border-2 border-black dark:border-white text-xs font-bold text-amber-800 dark:text-amber-200 ...">
                            <span class="block font-black text-sm uppercase tracking-wider mb-1">⚠️ PENTING (ATURAN KEAMANAN KAMAR KOST PUTRI):</span>
                            Setelah tombol checkout ditekan, status penyewa akan diubah menjadi <strong class="underline">Nonaktif</strong>. Status kamar terkait akan tetap dipertahankan sebagai <strong class="underline">Terisi</strong> di database. Admin wajib mengubah status kamar menjadi <strong class="underline">Tersedia</strong> secara MANUAL melalui halaman Manajemen Kamar setelah kamar dibersihkan dan siap dipublikasikan kembali.
                        </div>

                        <!-- Action Buttons -->
                        <div class="flex justify-end gap-4 mt-8">
                            <a href="{{ route('admin.penyewa.show', $penyewa->id) }}" class="admin-btn-secondary">Batal</a>
                            <button type="submit" class="admin-btn-danger">Konfirmasi Checkout</button>
                        </div>
                    </form>
```
- Arti: Kotak peringatan amber yang menegaskan aturan bisnis kos putri: setelah checkout, status penyewa menjadi `Nonaktif` tetapi status kamar **tetap** `Terisi` sampai admin menggantinya manual menjadi `Tersedia`. Di bawahnya ada tombol `Batal` dan tombol merah `Konfirmasi Checkout`.
- Fungsi: Markup peringatan murni + tombol submit yang mengeksekusi form checkout.
- Kegunaan: Mencegah kamar yang baru ditinggalkan (dan belum dibersihkan atau dicek ulang) langsung muncul sebagai kamar kosong yang bisa dipesan orang lain di landing page publik.
- Manfaat & Dampak: Peringatan eksplisit ini mengurangi risiko admin bingung mengapa kamar belum otomatis berpindah ke `Tersedia` setelah checkout selesai.

#### Baris 120-140: Skrip toggle seksi kerusakan Skenario B
```javascript
    <!-- Script for Dynamic Skenario B Form Toggle & Currency Format -->
    <script>
        document.addEventListener('DOMContentLoaded', function () {
            const radioNoDamage = document.getElementById('radio-no-damage');
            const radioHasDamage = document.getElementById('radio-has-damage');
            const damageSection = document.getElementById('damage-details-section');

            function toggleDamageSection() {
                if (radioHasDamage.checked) {
                    damageSection.classList.remove('hidden');
                } else {
                    damageSection.classList.add('hidden');
                }
            }

            radioNoDamage.addEventListener('change', toggleDamageSection);
            radioHasDamage.addEventListener('change', toggleDamageSection);

        });
    </script>
</x-app-layout>
```
- Arti: Memasang listener `change` pada kedua tombol radio untuk menghapus atau menambahkan kelas `hidden` pada `#damage-details-section`.
- Fungsi: Mengatur visibilitas field kerusakan sesuai pilihan admin secara instan. Saat pertama kali dimuat setelah gagal validasi, state awal sudah ditangani oleh kelas Blade `{{ old('apakah_ada_kerusakan') == '1' ? 'block' : 'hidden' }}` di baris 70.
- Kegunaan: Menjaga form checkout tetap ringkas saat tidak ada kerusakan.
- Manfaat & Dampak: Saat admin memilih Skenario B, mengetik nominal `150.000`, lalu berubah pikiran kembali ke Skenario A, `#damage-details-section` hanya disembunyikan tanpa mereset `nominal_potongan` ke `0`; jadi backend wajib hanya memproses `nominal_potongan` jika `apakah_ada_kerusakan == 1`. Selain itu, jika Blade merender kelas `block` (saat kembali dari error validasi), `classList.add('hidden')` akan membuat elemen memiliki `block` sekaligus `hidden` bersamaan (tetap tersembunyi bila aturan CSS `hidden` dideklarasikan sesudah `block`).

**Catatan Baris Kritis**
- Baris 44: Form tidak memiliki `data-confirm`; satu klik pada `Konfirmasi Checkout` langsung mengirim POST dan memfinalisasi penutupan sewa (hanya dilindungi guard `disabled=true` setelah submit pertama).
- Baris 77-78: `nominal_potongan` tetap terkirim di body POST meskipun admin beralih balik ke Skenario A (karena tidak di-`disabled` atau di-reset); `PenyewaController::processCheckout()` wajib mengabaikannya saat `apakah_ada_kerusakan == 0`.
- Baris 70 & 128-132: Menambah `hidden` tanpa menghapus `block` (ketika kembali dari error validasi Skenario B) mengandalkan urutan spesifisitas stylesheet Tailwind; lebih bersih memakai `classList.toggle('hidden', !radioHasDamage.checked)` tanpa menuliskan kelas `block`.
- Baris 99-102: Mencerminkan kontrak bisnis bahwa status kamar sengaja dipertahankan `Terisi` pasca-checkout sampai admin mengubahnya manual.

---

## `resources/views/admin/reservasi/index.blade.php` (131 baris)

**Konteks File**
Halaman daftar reservasi kamar yang dikembalikan oleh `App\Http\Controllers\Admin\ReservasiController::index()` dengan paginator `$reservasi`. Halaman ini menyediakan filter pencarian dan status server-side, memakai komponen `<x-reservation-status-badge>` untuk badge warna status, dan menampilkan aksi `Restore` untuk data di trash atau `Detail` plus `Hapus` (khusus status `batal`).

### Bedah Per Baris / Blok Kode

#### Baris 1-46: Layout, flash message, header, dan form filter GET
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Daftar Reservasi Kamar') }}
        </h2>
    </x-slot>

    <div class="py-12">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
            <div class="admin-card">
                <div class="text-gray-900 dark:text-gray-100">

                    <x-flash-message />

                    <div class="mb-8">
                        <h3 class="text-lg font-extrabold text-slate-800 dark:text-slate-100">Manajemen Reservasi Calon Penyewa</h3>
                        <p class="admin-subtitle">Verifikasi pembayaran DP / lunas penuh reservasi kamar kost yang dilakukan calon penyewa.</p>
                    </div>

                    <!-- Filter Bar (Server-side) -->
                    <form method="GET" action="{{ route('admin.reservasi.index') }}" class="bg-slate-50 dark:bg-slate-900 border-4 border-black dark:border-white p-5 rounded-none mb-6 flex flex-wrap gap-4 items-end ...">
                        <div class="flex-1 min-w-[250px]">
                            <label for="search-input" class="admin-label">Cari Reservasi</label>
                            <input type="text" id="search-input" name="search" class="admin-input !py-1.5" placeholder="Cari Order ID, nama calon penyewa, nomor kamar..." value="{{ request('search') }}">
                        </div>
                        <div class="min-w-[150px]">
                            <label for="status-filter" class="admin-label">Status Reservasi</label>
                            <select id="status-filter" name="status" class="admin-select-sm w-full">
                                <option value="">Semua Status</option>
                                @foreach(['PENDING', 'DP', 'LUNAS', 'DIKONFIRMASI', 'BATAL'] as $st)
                                    <option value="{{ $st }}" {{ request('status') === $st ? 'selected' : '' }}>{{ $st }}</option>
                                @endforeach
                                <option value="deleted" {{ request('status') === 'deleted' ? 'selected' : '' }}>Terhapus (Trash)</option>
                            </select>
                        </div>
                        <div class="flex gap-2">
                            <button type="submit" class="admin-btn-primary !py-2 !px-4">Filter</button>
                            <a href="{{ route('admin.reservasi.index') }}" class="admin-btn-secondary !py-2 !px-4">Reset</a>
                        </div>
                    </form>
```
- Arti: Membuka layout dengan `<x-flash-message />`, judul kartu, dan form filter GET berisi input `search`, dropdown `status` (`PENDING`, `DP`, `LUNAS`, `DIKONFIRMASI`, `BATAL`, serta `deleted`), tombol `Filter`, dan tautan `Reset`.
- Fungsi: Daftar opsi status dibuat lewat loop `@foreach` atas array 5 huruf kapital, ditambah satu opsi manual `deleted`. Berbeda dari `penyewa/index.blade.php`, dropdown `#status-filter` di sini tidak auto-submit; admin harus menekan tombol `Filter`.
- Kegunaan: Memfokuskan admin pada antrean reservasi yang perlu segera diverifikasi (misalnya status `DP` atau `LUNAS`).
- Manfaat & Dampak: Nilai yang dikirim ke server berbentuk huruf besar (`DP`, `BATAL`), sementara di baris 95 status dibandingkan dengan huruf kecil (`strtolower($res->status) === 'batal'`). Jika `ReservasiController::index()` melakukan query pada database case-sensitive (seperti PostgreSQL) tanpa `strtolower()`, filter bisa gagal cocok; di MySQL dengan collation default `_ci` tetap cocok.

#### Baris 48-131: Tabel reservasi, badge status, aksi baris, dan paginasi
```blade
                    <div class="admin-table-container">
                        <table class="admin-table" id="reservasi-table">
                            <thead class="admin-table-thead">
                                <tr>
                                    <th class="admin-table-th">Order ID</th>
                                    <th class="admin-table-th">Calon Penyewa</th>
                                    <th class="admin-table-th">Kamar</th>
                                    <th class="admin-table-th">Tipe Sewa</th>
                                    <th class="admin-table-th">Mulai</th>
                                    <th class="admin-table-th">Status</th>
                                    <th class="admin-table-th">Aksi</th>
                                </tr>
                            </thead>
                            <tbody class="admin-table-tbody">
                                @forelse($reservasi as $res)
                                    <tr class="admin-table-tr">
                                        <td class="admin-table-td font-extrabold ...">{{ $res->order_id ?? 'RSV-' . $res->id }}</td>
                                        <td class="admin-table-td font-semibold ...">{{ $res->user?->nama ?? '-' }}</td>
                                        <td class="admin-table-td font-bold ...">Kamar {{ $res->kamar?->nomor_kamar ?? '-' }}</td>
                                        <td class="admin-table-td capitalize ...">{{ $res->tipe_sewa }}</td>
                                        <td class="admin-table-td ...">{{ $res->tanggal_mulai ? $res->tanggal_mulai->format('d M Y') : '-' }}</td>
                                        <td class="admin-table-td">
                                            <x-reservation-status-badge :status="$res->status" />
                                        </td>
                                        <td class="admin-table-td">
                                             <div class="flex items-center gap-2">
                                                 @if($res->trashed())
                                                     <form action="{{ route('admin.reservasi.restore', $res->id) }}" method="POST" class="inline-block">
                                                         @csrf
                                                         <button type="submit" class="... bg-emerald-600 ...">Restore</button>
                                                     </form>
                                                 @else
                                                     <a href="{{ route('admin.reservasi.show', $res->id) }}" class="... bg-cyan-300 ...">Detail</a>
                                                     @if(strtolower($res->status) === 'batal')
                                                         <form action="{{ route('admin.reservasi.destroy', $res->id) }}" method="POST" class="inline-block" data-confirm="Apakah Anda yakin ingin menghapus reservasi ini secara permanen dari database?" data-title="Konfirmasi Hapus" data-confirm-danger="true">
                                                             @csrf
                                                             @method('DELETE')
                                                             <button type="submit" class="... bg-red-400 ...">Hapus</button>
                                                         </form>
                                                     @endif
                                                 @endif
                                             </div>
                                         </td>
                                    </tr>
                                @empty
                                    <tr>
                                        <td colspan="7" class="px-6 py-8 text-center text-slate-400 dark:text-slate-500 italic">
                                            Tidak ada data reservasi masuk.
                                        </td>
                                    </tr>
                                @endforelse
                            </tbody>
                        </table>
                    </div>

                    <!-- Pagination -->
                    <div class="mt-6">
                        {{ $reservasi->links('vendor.pagination.neo-brutalist') }}
                    </div>
                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Tabel 7 kolom daftar reservasi diikuti paginasi `neo-brutalist`.
- Fungsi: `order_id` memakai fallback `'RSV-' . $res->id` bila belum punya kode transaksi Midtrans. `$res->tanggal_mulai` langsung dipanggil `->format('d M Y')` karena sudah di-cast ke Carbon di model `Reservasi` (dan dicek truthy dulu agar tidak error saat `null`). Status dirender komponen `<x-reservation-status-badge>`. Untuk reservasi yang sudah dibatalkan (`strtolower($res->status) === 'batal'`), muncul form `DELETE` ke `admin.reservasi.destroy`.
- Kegunaan: Memberi admin ringkasan cepat reservasi masuk dan akses ke halaman verifikasi (`Detail`), pemulihan (`Restore`), atau pembersihan reservasi batal (`Hapus`).
- Manfaat & Dampak: Berbeda dengan `kamar` dan `penyewa`, kalimat konfirmasi "secara permanen dari database" di baris 96 **benar-benar akurat** untuk status `batal`: di `ReservasiController::destroy()` baris 116-120, saat `$reservasi->status === 'batal'`, controller menghapus semua `chatMessages()` lalu menjalankan `$reservasi->forceDelete()`. Untuk status selain `batal` barulah ia memakai soft delete (`$reservasi->delete()`).

**Catatan Baris Kritis**
- Baris 32: Nilai opsi filter memakai huruf besar (`'PENDING'`, `'DP'`, `'LUNAS'`, `'DIKONFIRMASI'`, `'BATAL'`), berbeda dari nilai lowercase yang disimpan/dibandingkan di baris 95 (`'batal'`).
- Baris 95-103: Tombol `Hapus` hanya tampil untuk status `batal`, dan penghapusan pada status tersebut memicu `forceDelete()` permanen beserta seluruh riwayat chat di `ReservasiController::destroy()`.

---

## `resources/views/admin/reservasi/show.blade.php` (267 baris)

**Konteks File**
Halaman detail, verifikasi, obrolan chat, pembatalan, dan penghapusan satu reservasi yang dikembalikan oleh `App\Http\Controllers\Admin\ReservasiController::show()` dengan variabel `$reservasi`. Halaman ini memakai dua modal konfirmasi berbasis Alpine.js (`showCancelModal` dan `showDeleteModal`), menyisipkan widget chat `resources/views/reservasi/chat-box.blade.php`, serta menampilkan panel aksi kanan yang berubah mengikuti mesin status (`dp`/`lunas`, `pending`, atau status akhir seperti `dikonfirmasi`/`batal`).

### Bedah Per Baris / Blok Kode

#### Baris 1-25: Layout, scope Alpine dua modal, flash message, dan header kartu utama
```blade
<x-app-layout>
    <x-slot name="header">
        <h2 class="font-black text-xl text-black leading-tight uppercase tracking-wider">
            {{ __('Detail Reservasi') }}
        </h2>
    </x-slot>

    <div class="py-12" x-data="{ showCancelModal: false, showDeleteModal: false }">
        <div class="max-w-7xl mx-auto sm:px-6 lg:px-8 space-y-6">
            
            <!-- Alert Notifications Component -->
            <x-flash-message />

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- Section Data Calon Penyewa -->
                <div class="lg:col-span-2 space-y-6">
                    <div class="admin-card">
                        <div class="flex justify-between items-center mb-6 border-b-2 border-black dark:border-white pb-4">
                            <div>
                                <h3 class="text-lg font-black text-black dark:text-white uppercase tracking-wider">Informasi Reservasi</h3>
                                <p class="admin-subtitle">Rincian detail booking kamar yang diajukan calon penyewa.</p>
                            </div>
                            <a href="{{ route('admin.reservasi.index') }}" class="admin-btn-secondary !py-1 px-3 !text-xs">&larr; Kembali</a>
                        </div>
```
- Arti: Membuka layout, menginisialisasi dua flag boolean Alpine.js (`showCancelModal` dan `showDeleteModal`), menampilkan `<x-flash-message />`, lalu membagi halaman menjadi grid 3 kolom (`lg:col-span-2` di kiri untuk info reservasi + chat, 1 kolom di kanan untuk aksi verifikasi).
- Fungsi: Menaruh `x-data` di wrapper luar (baris 8) membuat tombol di kolom kanan maupun dua modal backdrop di baris 195 dan 231 bisa berbagi state yang sama tanpa perlu event bus.
- Kegunaan: Menyusun ruang kerja admin agar bisa membaca data booking dan riwayat chat sambil mengisi form verifikasi di sisi kanan.
- Manfaat & Dampak: Pemakaian `max-w-7xl` dan tata letak berdampingan mengurangi kebutuhan bolak-balik scroll saat memeriksa kelengkapan data calon penyewa.

#### Baris 26-94: Rincian data calon penyewa, skema DP/Full Payment, dan catatan
```blade
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Nama Lengkap</span>
                                <p class="text-sm font-bold ...">{{ $reservasi->user?->nama ?? '-' }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Email</span>
                                <p class="text-sm font-bold ...">{{ $reservasi->user?->email ?? '-' }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">No HP</span>
                                <p class="text-sm font-bold ...">{{ $reservasi->user?->no_hp ?? '-' }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Kamar</span>
                                <p class="text-sm font-bold ...">Kamar {{ $reservasi->kamar?->nomor_kamar ?? '-' }} (Lantai {{ $reservasi->kamar?->lantai ?? '-' }})</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Tipe Sewa & Durasi</span>
                                <p class="text-sm font-bold ... capitalize">{{ $reservasi->tipe_sewa }} ({{ $reservasi->durasi }} {{ $reservasi->tipe_sewa === 'harian' ? 'Hari' : ($reservasi->tipe_sewa === 'mingguan' ? 'Minggu' : 'Bulan') }})</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Rentang Sewa</span>
                                <p class="text-sm font-bold ...">
                                    {{ $reservasi->tanggal_mulai ? $reservasi->tanggal_mulai->format('d M Y') : '-' }} s/d 
                                    {{ $reservasi->tanggal_selesai ? $reservasi->tanggal_selesai->format('d M Y') : '-' }}
                                </p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Total Harga</span>
                                <p class="text-sm font-extrabold text-green-600 dark:text-green-400 ...">Rp {{ number_format($reservasi->total_harga, 0, ',', '.') }}</p>
                            </div>
                            <div>
                                <span class="text-xs text-slate-400 font-medium uppercase">Status Transaksi</span>
                                <div class="mt-1">
                                    <x-reservation-status-badge :status="$reservasi->status" />
                                </div>
                            </div>
                            @if($reservasi->is_dp)
                                <div>
                                    <span class="text-xs text-slate-400 font-medium uppercase">Skema Pembayaran</span>
                                    <p class="text-sm font-bold text-blue-600 dark:text-blue-400 ...">Uang Muka (DP): Rp {{ number_format($reservasi->nominal_dp, 0, ',', '.') }}</p>
                                </div>
                                <div>
                                    <span class="text-xs text-slate-400 font-medium uppercase">Sisa Pelunasan</span>
                                    <p class="text-sm font-bold text-red-600 dark:text-red-400 ...">Sisa Tagihan: Rp {{ number_format($reservasi->nominal_sisa, 0, ',', '.') }}</p>
                                </div>
                            @else
                                <div class="sm:col-span-2">
                                    <span class="text-xs text-slate-400 font-medium uppercase">Skema Pembayaran</span>
                                    <p class="text-sm font-bold text-green-600 dark:text-green-400 ...">Pelunasan Penuh (Full Payment)</p>
                                </div>
                            @endif
                        </div>

                        @if($reservasi->catatan_user)
                            <div class="bg-slate-50 dark:bg-slate-900 border-2 border-black dark:border-white p-4 ... mt-6">
                                <span class="admin-label">Catatan Calon Penyewa</span>
                                <p class="text-sm text-slate-700 dark:text-slate-300 mt-1 leading-relaxed font-bold">{{ $reservasi->catatan_user }}</p>
                            </div>
                        @endif

                        @if($reservasi->catatan_admin)
                            <div class="bg-cyan-50 dark:bg-cyan-950/30 border-2 border-black dark:border-white p-4 ... mt-6">
                                <span class="admin-label !text-cyan-800 dark:!text-cyan-400 font-black">Catatan Admin</span>
                                <p class="text-sm text-cyan-900 dark:text-cyan-200 mt-1 leading-relaxed font-bold">{{ $reservasi->catatan_admin }}</p>
                            </div>
                        @endif
                    </div>
```
- Arti: Grid 2 kolom berisi 8 informasi utama booking (nama, email, HP, kamar, tipe sewa + durasi, rentang tanggal, total harga, status), diikuti percabangan `@if($reservasi->is_dp)` yang memecah nominal DP dan sisa pelunasan (atau menampilkan `Pelunasan Penuh`), serta dua kotak catatan opsional (`catatan_user` dan `catatan_admin`).
- Fungsi: Operator nullsafe `?->` menjaga halaman tetap aman bila user atau kamar terhapus. Ternary bersarang di baris 45 menerjemahkan satuan `harian`/`mingguan`/lainnya menjadi `Hari`/`Minggu`/`Bulan`.
- Kegunaan: Memberi admin informasi lengkap tentang berapa yang sudah dibayar dan berapa sisa pelunasan sebelum mengaktifkan calon penyewa menjadi penghuni resmi.
- Manfaat & Dampak: Semua nilai nominal dicetak terpisah (`total_harga`, `nominal_dp`, `nominal_sisa`) langsung dari kolom database, jadi admin bisa langsung mendeteksi bila ada ketidaksesuaian angka sebelum konfirmasi.

#### Baris 96-100: Integrasi widget obrolan chat reservasi
```blade
                    <!-- Obrolan Chat Section -->
                    <div>
                        @include('reservasi.chat-box')
                    </div>
                </div>
```
- Arti: Menyisipkan partial bersama `resources/views/reservasi/chat-box.blade.php` tepat di bawah kartu informasi reservasi.
- Fungsi: Karena Blade meneruskan seluruh scope variabel saat ini ke `@include` tanpa argumen array, `chat-box.blade.php` otomatis menerima `$reservasi` lalu mengisi atribut `data-reservasi-id`, `data-user-role` (`auth()->user()->role`), `data-fetch-url` (`api.chat.fetch`), `data-send-url` (`api.chat.send`), dan `data-csrf-token`.
- Kegunaan: Memungkinkan admin berdiskusi langsung dengan calon penyewa (misalnya menanyakan jadwal survei, konfirmasi DP, atau permintaan khusus) di dalam konteks satu reservasi yang sama.
- Manfaat & Dampak: Widget chat ini juga dipakai ulang di sisi calon penyewa, sehingga perbaikan UI atau polling chat di `reservasi/chat-box.blade.php` otomatis berlaku untuk kedua pihak. Perhatikan chat-box tetap dirender walau status reservasi sudah `batal` atau `dikonfirmasi` (pembatasan kirim pesan ada di dalam partial/API).

#### Baris 102-161: Panel kanan, form konfirmasi dan aktivasi penyewa (status `dp` / `lunas`)
```blade
                <!-- Section Formulir Konfirmasi -->
                <div>
                    <div class="admin-card">
                        <h3 class="text-lg font-black text-black dark:text-white uppercase tracking-wider mb-6 border-b-2 border-black dark:border-white pb-2">Aksi Verifikasi</h3>
                        
                        @if(in_array(strtolower($reservasi->status), ['dp', 'lunas']))
                            <form action="{{ route('admin.reservasi.konfirmasi', $reservasi->id) }}" method="POST" class="space-y-5" data-confirm="Apakah Anda yakin data verifikasi sudah benar? Tindakan ini akan mengaktifkan penyewa dan mengubah status kamar menjadi Terisi." data-title="Konfirmasi Verifikasi" data-confirm-danger="false">
                                @csrf
                                
                                <div>
                                    <label for="nik" class="admin-label">NIK Calon Penyewa (16 Digit)</label>
                                    <input type="text" name="nik" id="nik" value="{{ old('nik', $reservasi->user?->nik ?? '') }}" required maxlength="16" minlength="16" class="admin-input">
                                    @error('nik')
                                        <span class="text-red-500 text-xs mt-1 block">{{ $message }}</span>
                                    @enderror
                                </div>

                                <div>
                                    <label for="nama_wali" class="admin-label">Nama Wali / Orang Tua</label>
                                    <input type="text" name="nama_wali" id="nama_wali" value="{{ old('nama_wali', $reservasi->user?->nama_wali ?? '') }}" required class="admin-input">
                                    @error('nama_wali')
                                        <span class="text-red-500 text-xs mt-1 block">{{ $message }}</span>
                                    @enderror
                                </div>

                                <div>
                                    <label for="no_wali" class="admin-label">No HP Wali / Orang Tua</label>
                                    <input type="text" name="no_wali" id="no_wali" value="{{ old('no_wali', $reservasi->user?->no_wali ?? '') }}" required placeholder="Contoh: 0812XXXXXXXX" class="admin-input">
                                    @error('no_wali')
                                        <span class="text-red-500 text-xs mt-1 block">{{ $message }}</span>
                                    @enderror
                                </div>

                                <div>
                                    <label for="deposit" class="admin-label">Uang Jaminan / Deposit (Opsional)</label>
                                    <input type="number" name="deposit" id="deposit" value="{{ old('deposit', 0) }}" min="0" placeholder="Contoh: 500000" class="admin-input">
                                    @error('deposit')
                                        <span class="text-red-500 text-xs mt-1 block">{{ $message }}</span>
                                    @enderror
                                </div>

                                <div>
                                    <label for="catatan_admin" class="admin-label">Catatan Tambahan Admin</label>
                                    <textarea name="catatan_admin" id="catatan_admin" class="admin-textarea !h-20">{{ old('catatan_admin') }}</textarea>
                                    @error('catatan_admin')
                                        <span class="text-red-500 text-xs mt-1 block">{{ $message }}</span>
                                    @enderror
                                </div>

                                <button type="submit" class="admin-btn-success w-full mt-2">
                                    Konfirmasi & Aktifkan Penyewa
                                </button>
                            </form>

                            <div class="mt-4 pt-4 border-t-2 border-black dark:border-white">
                                <button type="button" @click="showCancelModal = true" class="w-full admin-btn-danger">
                                    Batalkan Reservasi
                                </button>
                            </div>
```
- Arti: Ketika status reservasi adalah `dp` atau `lunas`, kolom kanan menampilkan form verifikasi ke `admin.reservasi.konfirmasi` (NIK, nama wali, no HP wali, deposit, catatan admin) lengkap dengan `@error` inline per field dan tombol `Batalkan Reservasi` di bawahnya.
- Fungsi: `data-confirm` dengan `data-confirm-danger="false"` memicu modal `window.brutalistConfirm` bergaya non-bahaya (karena aksinya konfirmasi aktivasi, bukan penghapusan). Nilai default NIK dan data wali diisi dari `$reservasi->user` bila calon penyewa sudah pernah melengkapinya.
- Kegunaan: Mengonversi reservasi yang sudah dibayar (DP/lunas) menjadi record `Penyewa` aktif sekaligus mengubah status kamar menjadi `terisi`.
- Manfaat & Dampak: Perhatikan inkonsistensi kecil pada input `deposit` (baris 137): di `kamar` dan `penyewa`, seluruh nominal uang memakai dual input `.rupiah-input` (bertitik ribuan), sedangkan di sini memakai `<input type="number" min="0">` polos tanpa pemisah ribuan, sehingga admin lebih rawan salah hitung jumlah angka nol (misalnya `50000` vs `500000`). Selain itu, `catatan_admin` tidak memakai nilai lama `$reservasi->catatan_admin` (hanya `old('catatan_admin')`).

#### Baris 162-191: Cabang panel kanan untuk status `pending` dan status lainnya (`dikonfirmasi`/`batal`)
```blade
                        @elseif(strtolower($reservasi->status) === 'pending')
                            <div class="space-y-4">
                                <div class="text-center py-5 px-4 text-slate-400 bg-slate-50 dark:bg-slate-950 border-4 border-black dark:border-white rounded-none ...">
                                    <div class="text-3xl mb-1">⏳</div>
                                    <p class="text-sm font-black text-black dark:text-white uppercase tracking-wider">Menunggu Pembayaran</p>
                                    <p class="text-xs mt-1 text-slate-500 dark:text-slate-400 font-bold">Calon penyewa belum melakukan pembayaran DP / lunas penuh.</p>
                                </div>

                                <button type="button" @click="showCancelModal = true" class="w-full admin-btn-danger">
                                    Batalkan Reservasi
                                </button>
                            </div>
                        @else
                            <div class="text-center py-8 px-4 text-slate-400 bg-slate-50 dark:bg-slate-950 border-4 border-black dark:border-white rounded-none ...">
                                <div class="text-3xl mb-2">ℹ️</div>
                                <p class="text-sm font-black text-black dark:text-white uppercase tracking-wider">Tidak Ada Aksi Verifikasi</p>
                                <p class="text-xs mt-1 text-slate-500 dark:text-slate-400 font-bold {{ strtolower($reservasi->status) === 'batal' ? 'mb-4' : '' }}">
                                    Reservasi saat ini berstatus <span class="font-black uppercase text-black dark:text-white">{{ $reservasi->status }}</span>.
                                </p>
                                @if(strtolower($reservasi->status) === 'batal')
                                    <button type="button" @click="showDeleteModal = true" class="w-full admin-btn-danger !py-2 !text-xs">
                                        Hapus Permanen Data Ini
                                    </button>
                                @endif
                            </div>
                        @endif
                    </div>
                </div>
            </div>
        </div>
```
- Arti: Jika status masih `pending`, tampilkan kartu info "Menunggu Pembayaran" dan tombol `Batalkan Reservasi`. Untuk status lain (`dikonfirmasi`, `batal`, dan sebagainya), tampilkan info "Tidak Ada Aksi Verifikasi", ditambah tombol `Hapus Permanen Data Ini` khusus jika status `batal`.
- Fungsi: Menyembunyikan form aktivasi penyewa saat pembayaran belum masuk atau reservasi sudah selesai/batal. Tombol `Batalkan Reservasi` menyalakan `showCancelModal = true`; tombol hapus menyalakan `showDeleteModal = true`.
- Kegunaan: Mencegah admin mengaktifkan penyewa yang belum membayar DP/lunas atau mengonfirmasi ulang reservasi yang sudah aktif.
- Manfaat & Dampak: Seluruh pengecekan memakai `strtolower($reservasi->status)` agar aman terhadap perbedaan huruf besar/kecil. Validasi yang sama tetap wajib dijaga di `ReservasiController::konfirmasi()` untuk mencegah bypass lewat request POST langsung.

#### Baris 194-267: Dua modal Alpine (Konfirmasi Pembatalan dan Konfirmasi Hapus)
```blade
        <!-- Single Shared Cancel Modal Backdrop -->
        <div x-show="showCancelModal" x-cloak style="display: none;"
            class="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4 animate-in fade-in duration-150">
            <div class="bg-white dark:bg-slate-800 p-6 sm:p-8 max-w-md w-full rounded-none border-4 border-black dark:border-white ...">
                <div class="text-center mb-6">
                    <span class="text-3xl block mb-2">⚠️</span>
                    <h3 class="text-xl font-black text-black dark:text-white uppercase tracking-wider">Konfirmasi Pembatalan</h3>
                </div>
                <p class="text-sm text-slate-700 dark:text-slate-300 mb-6 leading-relaxed text-center font-bold">
                    Apakah Anda yakin ingin membatalkan reservasi ini? Tindakan ini tidak dapat dibatalkan.
                </p>
                <div class="flex gap-4">
                    <button type="button" @click="showCancelModal = false" class="flex-1 admin-btn-secondary !py-2">
                        Tidak, Kembali
                    </button>
                    <form action="{{ route('admin.reservasi.batal', $reservasi->id) }}" method="POST" class="flex-1">
                        @csrf
                        <button type="submit" class="w-full admin-btn-danger !py-2">
                            Ya, Batalkan
                        </button>
                    </form>
                </div>
            </div>
        </div>

        <!-- Single Shared Delete Modal Backdrop -->
        <div x-show="showDeleteModal" x-cloak style="display: none;"
            class="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4 animate-in fade-in duration-150">
            <div class="bg-white dark:bg-slate-800 p-6 sm:p-8 max-w-md w-full rounded-none border-4 border-black dark:border-white ...">
                <div class="text-center mb-6">
                    <span class="text-3xl block mb-2">⚠️</span>
                    <h3 class="text-xl font-black text-black dark:text-white uppercase tracking-wider">Konfirmasi Hapus</h3>
                </div>
                <p class="text-sm text-slate-700 dark:text-slate-300 mb-6 leading-relaxed text-center font-bold">
                    Apakah Anda yakin ingin menghapus data reservasi ini secara permanen dari database?
                </p>
                <div class="flex gap-4">
                    <button type="button" @click="showDeleteModal = false" class="flex-1 admin-btn-secondary !py-2">
                        Tidak, Batal
                    </button>
                    <form action="{{ route('admin.reservasi.destroy', $reservasi->id) }}" method="POST" class="flex-1">
                        @csrf
                        @method('DELETE')
                        <button type="submit" class="w-full admin-btn-danger !py-2">
                            Ya, Hapus
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </div>
</x-app-layout>
```
- Arti: Dua dialog konfirmasi terpisah yang masing-masing men-submit form `POST` ke `admin.reservasi.batal` dan `DELETE` ke `admin.reservasi.destroy`. Keduanya memakai `x-cloak` plus `style="display: none;"` agar tidak berkedip saat halaman dimuat.
- Fungsi: Modal pembatalan dipakai bersama oleh cabang `dp`/`lunas` (baris 157) dan cabang `pending` (baris 170), jadi markup-nya tidak perlu diduplikasi dua kali.
- Kegunaan: Menahan aksi destruktif (membatalkan reservasi atau menghapus permanen reservasi batal beserta riwayat chat-nya) dengan satu langkah konfirmasi tegas.
- Manfaat & Dampak: Berbeda dari `calendar/index.blade.php`, kedua modal ini tidak memiliki `@keydown.escape.window` maupun `@click.away` untuk menutup cepat, dan tombol submit `Ya, Batalkan` / `Ya, Hapus` belum punya guard `disabled` terhadap klik ganda. Selain itu, proyek sudah menyediakan `data-confirm` + `window.brutalistConfirm` (bahkan dipakai sendiri di baris 108 file ini), sehingga dua modal Alpine tambahan ini sedikit menggandakan pola konfirmasi.

**Catatan Baris Kritis**
- Baris 98: `@include('reservasi.chat-box')` bergantung pada variabel `$reservasi` yang aktif di scope view dan mengekspos endpoint `api.chat.fetch` / `api.chat.send` serta token CSRF.
- Baris 107-154: Form konfirmasi mengubah calon penyewa menjadi penyewa aktif dan mengunci kamar menjadi `terisi`; belum ada guard double-submit setelah modal `data-confirm` disetujui.
- Baris 137: Input `deposit` memakai `type="number"` polos tanpa `.rupiah-input`, berbeda dari modul kamar dan penyewa sehingga lebih rawan salah ketik jumlah nol.
- Baris 219-225 & 255-262: Kedua modal Alpine tidak memiliki tutup via Escape/`@click.away` maupun guard double-submit; aksi `DELETE` pada status `batal` mengeksekusi `forceDelete()` permanen bersama seluruh `chatMessages()`.
