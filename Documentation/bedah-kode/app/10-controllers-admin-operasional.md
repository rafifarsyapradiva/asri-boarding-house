[Kembali ke indeks master app/](../kode-app.md)

# Bedah kode klaster 10: controllers admin operasional dan keuangan

Klaster ini mencakup sembilan controller di dalam namespace `App\Http\Controllers\Admin` yang menangani operasional harian kost, kalender okupansi, manajemen kamar dan fasilitas, siklus hidup penyewa beserta checkout, konfirmasi reservasi, penagihan, pencatatan pengeluaran, sampai ekspor laporan keuangan. Seluruh rute menuju sembilan controller ini berada di dalam grup middleware `auth`, `role:admin`, `ensure.profile.complete`, dan `ensure.password.changed` pada `routes/web.php` dengan prefix URL `/admin`.

---

## `app/Http/Controllers/Admin/DashboardController.php` (26 baris)

**Konteks File**
Controller ini menjadi gerbang utama panel admin pada rute `GET /admin/dashboard` (`admin.dashboard`). Alih-alih menumpuk query statistik dan agregasi langsung di controller, kelas ini hanya bertindak sebagai perantara tipis yang menerima hasil kalkulasi dari `DashboardAnalyticsService` lalu meneruskannya ke view `admin.dashboard`.

### Bedah Per Baris / Blok Kode

#### Baris 1-8: Deklarasi namespace dan impor kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Services\DashboardAnalyticsService;
use Illuminate\View\View;
```
- Arti: Mendefinisikan lokasi kelas di `App\Http\Controllers\Admin` serta mengimpor kelas dasar `Controller`, layanan analitik `DashboardAnalyticsService`, dan tipe kembalian `View`.
- Fungsi: Memberi tahu autoloader PSR-4 tempat menemukan kelas ini dan menyediakan referensi singkat untuk dependency injection serta return type hinting.
- Kegunaan: Menyiapkan fondasi controller halaman ringkasan statistik admin di `asri-boarding-house`.
- Manfaat & Dampak: Mengimpor `View` secara eksplisit membuat kontrak tipe kembalian method `index()` jelas dibaca IDE maupun static analyzer. Jika baris `use App\Services\DashboardAnalyticsService` dihapus, Laravel akan gagal menyuntikkan service saat container me-resolve controller ini.

#### Baris 9-13: Definisi kelas dan constructor property promotion
```php
class DashboardController extends Controller
{
    public function __construct(
        protected DashboardAnalyticsService $analyticsService
    ) {}
```
- Arti: Membuat kelas `DashboardController` yang mewarisi `Controller` dan langsung mendeklarasikan properti `$analyticsService` lewat constructor property promotion PHP 8.
- Fungsi: Saat rute `/admin/dashboard` diakses, service container Laravel otomatis menginstansiasi `DashboardAnalyticsService` dan menyimpannya ke `$this->analyticsService`.
- Kegunaan: Memisahkan logika pengambilan metrik KPI (tingkat hunian, pendapatan, tunggakan, grafik) dari lapisan HTTP controller.
- Manfaat & Dampak: Controller tetap ramping dan mudah diuji dengan mock service di unit test. Kalau properti ini tidak disuntikkan dan query ditulis langsung di sini, file cepat membengkak dan sulit dipakai ulang oleh endpoint atau command lain.

#### Baris 15-26: Method index untuk menampilkan dashboard admin dan komentar penutup
```php
    /**
     * Display the admin dashboard with real-time statistics and charts.
     */
    public function index(): View
    {
        $metrics = $this->analyticsService->getDashboardMetrics();

        return view('admin.dashboard', $metrics);
    }
}

// Admin Dashboard Controller: Streamline KPI widget payload distribution.
```
- Arti: Method `index()` memanggil `getDashboardMetrics()` dari `$analyticsService`, lalu mengirim array hasil metrik tersebut langsung sebagai variabel ke template Blade `admin.dashboard`. Baris 26 adalah komentar penutup dokumentasi internal file.
- Fungsi: Menjalankan seluruh query statistik yang dibungkus di dalam `DashboardAnalyticsService` dan merender HTML dashboard admin menggunakan pasangan key-value array `$metrics` sebagai variabel Blade.
- Kegunaan: Menyediakan data real-time untuk kartu ringkasan okupansi kamar, arus kas, status tagihan, dan grafik di halaman utama admin.
- Manfaat & Dampak: Mengoper `$metrics` langsung sebagai argumen kedua `view()` menghindari penulisan `compact(...)` panjang di controller, selama key array yang dikembalikan `getDashboardMetrics()` selaras dengan nama variabel yang dibaca di `resources/views/admin/dashboard.blade.php`. Jika salah satu key di service berubah nama tanpa menyesuaikan view, Blade akan melempar error undefined variable.

**Catatan Baris Kritis**
- Baris 20-22: File ini murni controller tipis yang meneruskan payload array dari `DashboardAnalyticsService::getDashboardMetrics()` ke view tanpa logika mutasi database atau jalur keamanan khusus; seluruh validasi akses sudah ditangani grup middleware admin pada `routes/web.php`.

---

## `app/Http/Controllers/Admin/AdminCalendarController.php` (230 baris)

**Konteks File**
Controller ini melayani fitur kalender kontrol visual admin pada rute `GET /admin/kalender` (`admin.calendar.index`) dan endpoint JSON `GET /admin/kalender/events` (`admin.calendar.events`). Tugas utamanya menggabungkan data `Reservasi` (rencana survei, jadwal check-in, jadwal check-out) dan `Tagihan` (jatuh tempo beserta tingkat keterlambatan) ke dalam satu format event terurut untuk dirender oleh komponen kalender di sisi frontend.

### Bedah Per Baris / Blok Kode

#### Baris 1-14: Deklarasi namespace, impor dependensi, dan pembuka kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Reservasi;
use App\Models\Tagihan;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;
use Illuminate\Http\JsonResponse;
use Illuminate\View\View;

class AdminCalendarController extends Controller
{
```
- Arti: Mendeklarasikan namespace admin dan mengimpor model `Reservasi`, model `Tagihan`, `Request`, `Carbon` untuk manipulasi tanggal, serta tipe respons `JsonResponse` dan `View`.
- Fungsi: Mempersiapkan seluruh kelas yang dibutuhkan untuk merender halaman kalender dan menyusun payload event JSON.
- Kegunaan: Menjadi sumber data terpusat bagi tampilan kalender operasional admin kost.
- Manfaat & Dampak: Menggunakan `Illuminate\Support\Carbon` menjaga keseragaman objek tanggal dengan bawaan Eloquent Laravel.

#### Baris 15-21: Method index untuk merender kerangka halaman kalender
```php
    /**
     * Tampilkan halaman utama kalender kontrol visual.
     */
    public function index(): View
    {
        return view('admin.calendar.index');
    }
```
- Arti: Mengembalikan tampilan Blade `admin.calendar.index` tanpa membawa data event awal dari server.
- Fungsi: Merender kerangka halaman kalender yang selanjutnya akan memanggil endpoint `admin.calendar.events` secara asinkron (AJAX/fetch) dari browser.
- Kegunaan: Memisahkan pemuatan halaman awal dari pengambilan data rentang tanggal agar perpindahan bulan di kalender berlangsung cepat tanpa reload penuh.
- Manfaat & Dampak: Halaman terbuka ringan, lalu frontend bebas meminta bulan mana saja melalui parameter query string.

#### Baris 23-36: Parsing dan validasi rentang tanggal pada getEvents
```php
    /**
     * Ambil data reservasi dan tagihan untuk rentang tanggal tertentu (JSON).
     */
    public function getEvents(Request $request): JsonResponse
    {
        $startDateStr = $request->input('start_date');
        $endDateStr = $request->input('end_date');

        try {
            $startDate = $startDateStr ? Carbon::parse($startDateStr)->startOfDay() : Carbon::now()->startOfMonth()->startOfDay();
            $endDate = $endDateStr ? Carbon::parse($endDateStr)->endOfDay() : Carbon::now()->endOfMonth()->endOfDay();
        } catch (\Exception $e) {
            return response()->json(['error' => 'Format tanggal tidak valid.'], 400);
        }
```
- Arti: Membaca parameter `start_date` dan `end_date` dari request, mengubahnya menjadi objek `Carbon` awal hari (`00:00:00`) dan akhir hari (`23:59:59`), dengan fallback rentang bulan berjalan jika parameter tidak dikirim.
- Fungsi: Memvalidasi format tanggal sebelum dipakai di query database; bila `Carbon::parse()` gagal karena input rusak, endpoint langsung membalas status HTTP 400 dengan pesan JSON error.
- Kegunaan: Menentukan jendela waktu kalender yang sedang dilihat admin di browser (misalnya bulan aktif atau minggu tertentu).
- Manfaat & Dampak: Blok `try-catch` mencegah exception 500 ketika parameter query string diutak-atik manual. Tanpa fallback awal-akhir bulan, request tanpa parameter akan memicu kegagalan saat memanggil `toDateString()`.

#### Baris 38-47: Query reservasi aktif yang beririsan dengan rentang kalender
```php
        // 1. Ambil Reservasi (Check-in, Check-out, dan rencana Survei)
        // Kueri keyword sensitif untuk survei menggunakan LOWER
        $reservasis = Reservasi::with(['user', 'kamar'])
            ->where('status', '!=', 'batal')
            ->where('tanggal_mulai', '<=', $endDate->toDateString())
            ->where('tanggal_selesai', '>=', $startDate->toDateString())
            ->get();

        $events = [];
```
- Arti: Mengambil seluruh reservasi non-batal beserta relasi `user` dan `kamar` yang masa sewanya bersinggungan dengan rentang `[startDate, endDate]`, lalu menyiapkan array kosong `$events`.
- Fungsi: Menerapkan kondisi interval overlap (`tanggal_mulai <= endDate` dan `tanggal_selesai >= startDate`) agar reservasi yang mulai sebelum bulan ini tapi check-out di bulan ini tetap ikut terbaca. Eager loading `with(['user', 'kamar'])` menghindari N+1 query di dalam loop.
- Kegunaan: Menarik bahan baku event survei, check-in, dan check-out untuk kalender.
- Manfaat & Dampak: Meski komentar di baris 39 menyebut `LOWER`, pemfilteran kata survei sebenarnya dilakukan di sisi PHP pada baris 50 memakai `stripos()`. Jika kondisi overlap ini diganti dengan `whereBetween` pada satu kolom saja, jadwal check-out dari penyewa yang check-in bulan sebelumnya bisa hilang dari kalender.

#### Baris 48-75: Klasifikasi dan pemetaan event rencana survei
```php
        foreach ($reservasis as $r) {
            // Check if it's a survey: status pending ATAU catatan mengandung kata "surve"
            $isSurvey = ($r->status === 'pending' || (is_string($r->catatan_user) && stripos($r->catatan_user, 'surve') !== false));
            
            if ($isSurvey) {
                // Survei dipetakan ke tanggal_mulai
                $eventDate = $r->tanggal_mulai ? $r->tanggal_mulai->toDateString() : null;
                if ($eventDate && $eventDate >= $startDate->toDateString() && $eventDate <= $endDate->toDateString()) {
                    $kamarNo = $r->kamar ? $r->kamar->nomor_kamar : '-';
                    $userName = $r->user ? $r->user->nama : 'Tamu';
                    $events[] = [
                        'id' => "reservasi-{$r->id}-survey",
                        'title' => "📍 Survei Kamar {$kamarNo} - {$userName}",
                        'date' => $eventDate,
                        'type' => 'survey',
                        'color' => \App\Services\CalendarStyleHelper::getColorClasses('survey'),
                        'status' => 'Pending / Rencana Survei',
                        'description' => "Calon penyewa {$userName} menjadwalkan survei untuk Kamar {$kamarNo}. Catatan: " . ($r->catatan_user ?? '-'),
                        'url' => route('admin.reservasi.show', $r->id),
                        'metadata' => [
                            'id' => $r->id,
                            'penyewa_nama' => $userName,
                            'kamar_nomor' => $kamarNo,
                            'status_reservasi' => $r->status,
                            'url' => route('admin.reservasi.show', $r->id),
                        ]
                    ];
                }
```
- Arti: Mengecek apakah reservasi termasuk agenda survei (statusnya `pending` atau kolom `catatan_user` memuat potongan kata `surve` tanpa peduli huruf besar/kecil). Jika iya dan `tanggal_mulai` berada dalam rentang kalender, reservasi dipetakan sebagai satu item event bertipe `survey`.
- Fungsi: Mengambil kelas warna Tailwind dari `CalendarStyleHelper::getColorClasses('survey')`, menyusun judul, deskripsi, tautan detail `admin.reservasi.show`, dan objek `metadata` untuk modal detail kalender.
- Kegunaan: Membantu admin langsung membedakan calon penghuni yang baru mau survei lokasi versus penyewa yang sudah pasti masuk.
- Manfaat & Dampak: Pemakaian kata kunci `'surve'` sekaligus menangkap ejaan `survei` (Indonesia) maupun `survey` (Inggris). Namun karena kondisi `||`, reservasi berstatus `dp` atau `lunas` yang kebetulan memiliki kata "survei" di `catatan_user` juga akan masuk cabang `if ($isSurvey)` ini dan tidak dibuatkan pin check-in/check-out.

#### Baris 76-125: Pemetaan event check-in dan check-out untuk reservasi terkonfirmasi
```php
            } else {
                // Check-in (tanggal_mulai)
                $checkInDate = $r->tanggal_mulai ? $r->tanggal_mulai->toDateString() : null;
                if ($checkInDate && $checkInDate >= $startDate->toDateString() && $checkInDate <= $endDate->toDateString()) {
                    $kamarNo = $r->kamar ? $r->kamar->nomor_kamar : '-';
                    $userName = $r->user ? $r->user->nama : 'Penyewa';
                    $events[] = [
                        'id' => "reservasi-{$r->id}-checkin",
                        'title' => "🔑 Check-in Kamar {$kamarNo} - {$userName}",
                        'date' => $checkInDate,
                        'type' => 'check-in',
                        'color' => \App\Services\CalendarStyleHelper::getColorClasses('check-in'),
                        'status' => ucfirst($r->status),
                        'description' => "Jadwal masuk penyewa {$userName} untuk Kamar {$kamarNo}. Status pembayaran: " . ucfirst($r->status),
                        'url' => route('admin.reservasi.show', $r->id),
                        'metadata' => [
                            'id' => $r->id,
                            'penyewa_nama' => $userName,
                            'kamar_nomor' => $kamarNo,
                            'status_reservasi' => $r->status,
                            'url' => route('admin.reservasi.show', $r->id),
                        ]
                    ];
                }

                // Check-out (tanggal_selesai)
                $checkOutDate = $r->tanggal_selesai ? $r->tanggal_selesai->toDateString() : null;
                if ($checkOutDate && $checkOutDate >= $startDate->toDateString() && $checkOutDate <= $endDate->toDateString()) {
                    $kamarNo = $r->kamar ? $r->kamar->nomor_kamar : '-';
                    $userName = $r->user ? $r->user->nama : 'Penyewa';
                    $events[] = [
                        'id' => "reservasi-{$r->id}-checkout",
                        'title' => "🚪 Check-out Kamar {$kamarNo} - {$userName}",
                        'date' => $checkOutDate,
                        'type' => 'check-out',
                        'color' => \App\Services\CalendarStyleHelper::getColorClasses('check-out'),
                        'status' => ucfirst($r->status),
                        'description' => "Jadwal keluar penyewa {$userName} dari Kamar {$kamarNo}.",
                        'url' => route('admin.reservasi.show', $r->id),
                        'metadata' => [
                            'id' => $r->id,
                            'penyewa_nama' => $userName,
                            'kamar_nomor' => $kamarNo,
                            'status_reservasi' => $r->status,
                            'url' => route('admin.reservasi.show', $r->id),
                        ]
                    ];
                }
            }
        }
```
- Arti: Untuk reservasi selain survei (misalnya berstatus `dp`, `lunas`, atau `dikonfirmasi`), sistem membuat dua titik event terpisah: event `check-in` pada `tanggal_mulai` dan event `check-out` pada `tanggal_selesai`, masing-masing hanya dimasukkan jika tanggalnya jatuh di dalam rentang kalender yang diminta.
- Fungsi: Menghasilkan payload ber-ID unik (`reservasi-{id}-checkin` dan `reservasi-{id}-checkout`) lengkap dengan warna pembeda dari `CalendarStyleHelper` dan tautan langsung ke detail reservasi.
- Kegunaan: Memvisualisasikan kapan kamar mulai ditempati dan kapan kamar dijadwalkan kosong kembali agar admin bisa menyiapkan serah terima kunci atau pembersihan kamar.
- Manfaat & Dampak: Pengecekan null pada `$r->kamar` dan `$r->user` mencegah error apabila data relasi hilang. Pengecekan rentang ulang di level PHP memastikan hanya pin tanggal yang relevan dengan bulan aktif yang dikirim ke browser.

#### Baris 127-134: Query data tagihan pada rentang tanggal
```php
        // 2. Ambil Tagihan (Jatuh Tempo Pembayaran & Denda Keterlambatan)
        $tagihans = Tagihan::with(['penyewa.user', 'penyewa.kamar'])
            ->where(function ($query) use ($startDate, $endDate) {
                $query->whereBetween('tanggal_jatuh_tempo', [$startDate->toDateString(), $endDate->toDateString()])
                    ->orWhereBetween('tanggal_tagihan', [$startDate->toDateString(), $endDate->toDateString()]);
            })
            ->get();
```
- Arti: Mengambil data `Tagihan` beserta relasi bersarang `penyewa.user` dan `penyewa.kamar` yang `tanggal_jatuh_tempo` atau `tanggal_tagihan`-nya berada di antara `startDate` dan `endDate`.
- Fungsi: Membungkus dua kondisi `OR` di dalam closure `where(function ...)` agar scoping SQL rapi dan memanfaatkan eager loading untuk menghindari query berulang di dalam loop.
- Kegunaan: Mengumpulkan daftar tagihan sewa yang perlu dipantau admin pada periode kalender yang dibuka.
- Manfaat & Dampak: Query ini ikut menarik baris yang hanya cocok pada `tanggal_tagihan`, padahal di blok berikutnya (baris 141) hanya tagihan yang `tanggal_jatuh_tempo`-nya masuk rentang yang benar-benar dimasukkan ke `$events`. Akibatnya ada sedikit data berlebih yang ditarik dari database lalu tersaring di PHP, meski tidak sampai merusak tampilan.

#### Baris 135-181: Klasifikasi eskalasi keterlambatan dan pemetaan event tagihan
```php
        foreach ($tagihans as $t) {
            $penyewa = $t->penyewa;
            $userName = ($penyewa && $penyewa->user) ? $penyewa->user->nama : 'Penyewa';
            $kamarNo = ($penyewa && $penyewa->kamar) ? $penyewa->kamar->nomor_kamar : '-';
            
            $dueDate = $t->tanggal_jatuh_tempo ? $t->tanggal_jatuh_tempo->toDateString() : null;
            if ($dueDate && $dueDate >= $startDate->toDateString() && $dueDate <= $endDate->toDateString()) {
                $status = $t->status;
                $lateMonths = $t->bulan_keterlambatan;
                $color = \App\Services\CalendarStyleHelper::getColorClasses('tagihan', $status, $lateMonths);

                $statusText = 'Pending';
                if ($status === 'lunas') {
                    $statusText = 'Lunas';
                } elseif ($status === 'terlambat' || ($lateMonths > 0 && $t->tanggal_jatuh_tempo->isPast())) {
                    if ($lateMonths == 1) {
                        $statusText = 'Terlambat 1 Bulan - Reminder Aktif';
                    } elseif ($lateMonths == 2) {
                        $statusText = 'Terlambat 2 Bulan - Notifikasi Wali via Fonnte';
                    } elseif ($lateMonths >= 3) {
                        $statusText = "Terlambat {$lateMonths} Bulan - Denda 5% Pokok Berjalan";
                    }
                }

                $events[] = [
                    'id' => "tagihan-{$t->id}-tempo",
                    'title' => "💸 Jatuh Tempo: Rp " . number_format($t->nominal_total, 0, ',', '.') . " - {$userName}",
                    'date' => $dueDate,
                    'type' => 'tagihan',
                    'color' => $color,
                    'status' => $statusText,
                    'description' => "Tagihan Periode {$t->periode_bulan}/{$t->periode_tahun} untuk Kamar {$kamarNo} atas nama {$userName}. Jatuh tempo pada {$dueDate}. Pokok: Rp " . number_format($t->nominal_pokok, 0, ',', '.') . ", Denda: Rp " . number_format($t->nominal_denda, 0, ',', '.'),
                    'url' => route('admin.tagihan.show', $t->id),
                    'metadata' => [
                        'id' => $t->id,
                        'penyewa_nama' => $userName,
                        'kamar_nomor' => $kamarNo,
                        'nominal_total' => $t->nominal_total,
                        'nominal_denda' => $t->nominal_denda,
                        'periode' => "{$t->periode_bulan}/{$t->periode_tahun}",
                        'status_tagihan' => $status,
                        'bulan_keterlambatan' => $t->bulan_keterlambatan,
                        'url' => route('admin.tagihan.show', $t->id),
                    ]
                ];
            }
        }
```
- Arti: Melakukan iterasi pada setiap tagihan, memetakan tanggal jatuh tempo, mengambil warna eskalasi dari `CalendarStyleHelper`, dan menerjemahkan angka `bulan_keterlambatan` menjadi teks status bisnis (1 bulan reminder aktif, 2 bulan notifikasi wali via Fonnte, 3 bulan ke atas denda 5% pokok berjalan).
- Fungsi: Membentuk item event bertipe `tagihan` dengan format rupiah `number_format(..., 0, ',', '.')`, rincian pokok dan denda pada deskripsi, serta metadata lengkap untuk kebutuhan sorting dan pop-up detail.
- Kegunaan: Memberi admin visibilitas langsung atas jadwal penagihan bulanan dan status eskalasi tunggakan penyewa di kalender.
- Manfaat & Dampak: Pemetaan warna dan label keterlambatan mempermudah identifikasi tunggakan berat dalam sekejap. Perhatikan bahwa jika `status === 'terlambat'` namun `bulan_keterlambatan` masih 0, `$statusText` akan tetap tertinggal sebagai `'Pending'` karena ketiga cabang `if/elseif` di baris 150-156 hanya mengecek nilai 1, 2, atau `>= 3`.

#### Baris 183-230: Pengurutan prioritas event, respons JSON, dan komentar penutup
```php
        // Sort events based on business rule priorities:
        // Priority 1 (Critical): Tagihan Overdue
        // Priority 2 (Medium): Check-In & Survei Lokasi
        // Priority 3 (Low): Check-Out
        // Priority 4: Normal Invoices
        // Default: 99
        usort($events, function($a, $b) {
            $dateCompare = strcmp($a['date'], $b['date']);
            if ($dateCompare !== 0) {
                return $dateCompare;
            }

            $weightA = 99;
            if ($a['type'] === 'tagihan') {
                if (isset($a['metadata']['status_tagihan']) && 
                    ($a['metadata']['status_tagihan'] === 'terlambat' || ($a['metadata']['bulan_keterlambatan'] ?? 0) > 0)) {
                    $weightA = 1;
                } else {
                    $weightA = 4;
                }
            } elseif ($a['type'] === 'check-in' || $a['type'] === 'survey') {
                $weightA = 2;
            } elseif ($a['type'] === 'check-out') {
                $weightA = 3;
            }

            $weightB = 99;
            if ($b['type'] === 'tagihan') {
                if (isset($b['metadata']['status_tagihan']) && 
                    ($b['metadata']['status_tagihan'] === 'terlambat' || ($b['metadata']['bulan_keterlambatan'] ?? 0) > 0)) {
                    $weightB = 1;
                } else {
                    $weightB = 4;
                }
            } elseif ($b['type'] === 'check-in' || $b['type'] === 'survey') {
                $weightB = 2;
            } elseif ($b['type'] === 'check-out') {
                $weightB = 3;
            }

            return $weightA <=> $weightB;
        });

        return response()->json($events);
    }
}

// Calendar Controller: Feed FullCalendar json payload for visual lease occupancy inspection.
```
- Arti: Mengurutkan seluruh event secara kronologis berdasarkan string tanggal `YYYY-MM-DD` menggunakan `strcmp`, lalu bila dua event jatuh di tanggal yang sama, diurutkan lagi memakai bobot prioritas bisnis (1: tagihan terlambat, 2: check-in/survei, 3: check-out, 4: tagihan normal, 99: lainnya). Hasil akhirnya dikirim sebagai `JsonResponse`.
- Fungsi: Operator spaceship `<=>` membandingkan `$weightA` dan `$weightB` untuk mengembalikan -1, 0, atau 1 bagi `usort()`.
- Kegunaan: Memastikan pada kotak tanggal kalender yang padat (terbatas ruang tampilan per hari), agenda paling mendesak seperti tagihan menunggak selalu tampil paling atas sebelum jadwal check-out atau tagihan normal.
- Manfaat & Dampak: Pengurutan di backend menjamin urutan seragam di semua tampilan frontend. Karena format tanggal konsisten `Y-m-d`, perbandingan leksikografis `strcmp` ekuivalen dengan perbandingan kronologis.

**Catatan Baris Kritis**
- Baris 50: Kondisi `stripos($r->catatan_user, 'surve') !== false` dievaluasi lebih dulu dengan operator `||` bersama `$r->status === 'pending'`; jika calon penyewa pernah menulis kata "survei" di catatan lalu lanjut membayar DP atau lunas, reservasi tetap diklasifikasikan sebagai event `survey` dan kehilangan event `check-in` serta `check-out`.
- Baris 149-157: Tidak ada cabang `else` untuk status `terlambat` dengan `bulan_keterlambatan === 0`, sehingga label teks bisa tampil sebagai `'Pending'` jika ada ketidaksinkronan data antara status dan penghitung bulan keterlambatan.
- Baris 196-202: Pengurutan prioritas mengecek `status_tagihan === 'terlambat'` atau `bulan_keterlambatan > 0` tanpa mengecek apakah statusnya sudah `'lunas'`; tagihan yang dulu pernah terlambat lalu akhirnya dilunasi (bila `bulan_keterlambatan` tidak di-reset ke 0) masih bisa mendapat bobot prioritas 1.

---

## `app/Http/Controllers/Admin/KamarController.php` (232 baris)

**Konteks File**
Controller ini mengelola seluruh CRUD master data kamar kost melalui resource route `admin.kamar.*` ditambah dua rute kustom: `PATCH /admin/kamar/{kamar}/status` (`admin.kamar.updateStatus`) dan `POST /admin/kamar/{id}/restore` (`admin.kamar.restore`). Controller ini berinteraksi erat dengan model `Kamar`, relasi many-to-many `Fasilitas`, penyimpanan file `Storage` disk `public`, cache aplikasi, serta Form Request `StoreKamarRequest` dan `UpdateKamarRequest`.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace, impor dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Kamar;
use App\Models\Fasilitas;
use App\Http\Requests\StoreKamarRequest;
use App\Http\Requests\UpdateKamarRequest;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Facades\Cache;

class KamarController extends Controller
{
```
- Arti: Mengimpor model `Kamar` dan `Fasilitas`, dua kelas Form Request untuk validasi input, tipe respons HTTP, serta tiga facade Laravel (`DB`, `Storage`, `Cache`).
- Fungsi: Menyiapkan dukungan transaksi database, manajemen berkas foto kamar, dan pembersihan cache di seluruh method controller.
- Kegunaan: Menopang pengelolaan inventaris kamar dari halaman admin.
- Manfaat & Dampak: Pemisahan validasi ke `StoreKamarRequest` dan `UpdateKamarRequest` menjaga method `store()` dan `update()` lebih bersih dan fokus pada alur penyimpanan data serta file.

#### Baris 19-38: Query daftar kamar terpaginasi dan daftar lantai pada index
```php
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): View
    {
        $query = Kamar::withTrashed()
            ->with(['fasilitas', 'penyewaAktif.user'])
            ->filterStatus($request->input('status'));

        if ($request->filled('tipe')) {
            $query->where('tipe', $request->input('tipe'));
        }

        if ($request->filled('lantai')) {
            $query->where('lantai', $request->input('lantai'));
        }

        $kamar = $query->paginate(12)->withQueryString();
        $allFloors = Kamar::withoutTrashed()->pluck('lantai')->unique()->sort();
```
- Arti: Membangun query `Kamar` yang menyertakan data soft-deleted (`withTrashed()`), melakukan eager load `fasilitas` serta `penyewaAktif.user`, lalu menerapkan scope `filterStatus` serta filter opsional `tipe` dan `lantai`. Setelah dipaginasi 12 data per halaman, controller mengambil daftar nomor lantai unik yang masih aktif.
- Fungsi: `withQueryString()` mempertahankan parameter filter (`status`, `tipe`, `lantai`) saat admin berpindah halaman paginasi. Scope `filterStatus()` mengatur apakah data yang tampil hanya aktif, status tertentu, atau khusus yang terhapus (`deleted`).
- Kegunaan: Menyajikan daftar kamar beserta opsi dropdown filter lantai pada halaman manajemen kamar admin.
- Manfaat & Dampak: Eager loading mencegah N+1 query saat tabel kamar menampilkan daftar fasilitas dan nama penghuni aktif tiap kamar.

#### Baris 39-59: Agregasi statistik kamar dalam satu query SQL dan hitung okupansi
```php
        // Optimized single-pass aggregated query for stats header
        $statsData = Kamar::withTrashed()
            ->selectRaw("
                COUNT(CASE WHEN deleted_at IS NULL THEN 1 END) as total,
                COUNT(CASE WHEN deleted_at IS NULL AND status = 'tersedia' THEN 1 END) as tersedia,
                COUNT(CASE WHEN deleted_at IS NULL AND status = 'terisi' THEN 1 END) as terisi,
                COUNT(CASE WHEN deleted_at IS NULL AND status = 'maintenance' THEN 1 END) as maintenance,
                COUNT(CASE WHEN deleted_at IS NOT NULL THEN 1 END) as deleted
            ")
            ->first();

        $stats = [
            'total'       => (int) ($statsData->total ?? 0),
            'tersedia'    => (int) ($statsData->tersedia ?? 0),
            'terisi'      => (int) ($statsData->terisi ?? 0),
            'maintenance' => (int) ($statsData->maintenance ?? 0),
            'deleted'     => (int) ($statsData->deleted ?? 0),
        ];

        $occupancyRate = $stats['total'] > 0 ? round(($stats['terisi'] / $stats['total']) * 100, 1) : 0;
```
- Arti: Menghitung lima metrik kartu ringkasan (total aktif, tersedia, terisi, maintenance, dan terhapus) dalam satu kali pemindaian tabel menggunakan ekspresi kondisional `COUNT(CASE WHEN ...)`, kemudian menghitung persentase hunian `$occupancyRate` satu angka di belakang koma.
- Fungsi: Menggantikan lima query `COUNT(*)` terpisah menjadi satu query agregat, mengonversi nilai ke integer agar aman saat tabel kosong, dan mencegah division-by-zero lewat pengecekan `$stats['total'] > 0`.
- Kegunaan: Mengisi kartu KPI header dan indikator tingkat keterisian di atas daftar kamar.
- Manfaat & Dampak: Mengurangi beban round-trip database secara nyata. Kalau `$stats['total'] > 0` dihapus saat sistem baru diinstal dan belum ada kamar sama sekali, PHP akan melempar `DivisionByZeroError`.

#### Baris 60-79: Query tampilan grid denah kamar per lantai dan render view
```php
        $gridQuery = Kamar::withTrashed()
            ->with(['penyewaAktif.user'])
            ->filterStatus($request->input('status'));

        if ($request->filled('tipe')) {
            $gridQuery->where('tipe', $request->input('tipe'));
        }

        if ($request->filled('lantai')) {
            $gridQuery->where('lantai', $request->input('lantai'));
        }

        $allKamarGrouped = $gridQuery
            ->orderBy('lantai')
            ->orderBy('nomor_kamar')
            ->get()
            ->groupBy('lantai');

        return view('admin.kamar.index', compact('kamar', 'allFloors', 'stats', 'occupancyRate', 'allKamarGrouped'));
    }
```
- Arti: Membangun query kedua dengan filter identik namun tanpa paginasi, mengurutkannya berdasarkan `lantai` dan `nomor_kamar`, lalu mengelompokkan koleksinya berdasarkan lantai sebelum merender `admin.kamar.index`.
- Fungsi: Menyediakan data utuh untuk mode tampilan grid/denah visual per lantai berdampingan dengan mode tampilan tabel/kartu terpaginasi `$kamar`.
- Kegunaan: Memungkinkan admin beralih antara tampilan daftar terpaginasi dan tampilan peta kamar per lantai tanpa kehilangan filter aktif.
- Manfaat & Dampak: Pengelompokan per lantai membuat denah kamar tersusun rapi. Namun karena filter ditulis ulang dua kali (baris 24-34 dan 60-70), setiap penambahan kriteria filter baru harus disinkronkan di kedua tempat.

#### Baris 81-110: Form tambah kamar dan penyimpanan kamar baru beserta foto serta fasilitas
```php
    /**
     * Show the form for creating a new resource.
     */
    public function create(): View
    {
        $fasilitas = Fasilitas::all();
        return view('admin.kamar.create', compact('fasilitas'));
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(StoreKamarRequest $request): RedirectResponse
    {
        $data = $request->validated();
        if ($request->hasFile('foto')) {
            $data['foto'] = $request->file('foto')->store('kamar', 'public');
        }

        DB::transaction(function () use ($data, $request) {
            $k = Kamar::create($data);
            if ($request->has('fasilitas')) {
                $k->fasilitas()->sync($request->input('fasilitas'));
            }
        });

        Cache::forget('fasilitas_all');

        return redirect()->route('admin.kamar.index')->with('success', 'Kamar berhasil ditambahkan.');
    }
```
- Arti: `create()` memuat seluruh daftar `Fasilitas` untuk checkbox di formulir tambah kamar. `store()` menerima input tervalidasi dari `StoreKamarRequest`, menyimpan unggahan `foto` ke direktori `storage/app/public/kamar`, lalu di dalam `DB::transaction` membuat baris `Kamar` dan menyinkronkan tabel pivot fasilitas, kemudian menghapus cache `fasilitas_all`.
- Fungsi: Menjamin pembuatan baris kamar dan pengikatan relasi pivot `kamar_fasilitas` bersifat atomik (keduanya berhasil atau keduanya dibatalkan).
- Kegunaan: Menambah unit kamar baru ke sistem beserta foto dan daftar fasilitasnya.
- Manfaat & Dampak: `Cache::forget('fasilitas_all')` memaksa halaman publik memuat ulang data terbaru (termasuk hitungan atau relasi fasilitas jika dipakai di landing page). Namun upload file berjalan sebelum transaksi DB, sehingga jika query insert gagal karena error database, berkas foto yang sudah terlanjur tersimpan di disk `public` tidak otomatis dihapus.

#### Baris 112-127: Method show dan edit kamar
```php
    /**
     * Display the specified resource.
     */
    public function show(Kamar $kamar): View
    {
        return view('admin.kamar.show', compact('kamar'));
    }

    /**
     * Show the form for editing the specified resource.
     */
    public function edit(Kamar $kamar): View
    {
        $fasilitas = Fasilitas::all();
        return view('admin.kamar.edit', compact('kamar', 'fasilitas'));
    }
```
- Arti: Memanfaatkan Route Model Binding untuk otomatis memuat instance `Kamar` berdasarkan parameter rute, lalu menampilkannya ke view detail (`admin.kamar.show`) atau formulir ubah (`admin.kamar.edit`) lengkap dengan seluruh daftar `Fasilitas`.
- Fungsi: Jika ID kamar tidak ditemukan atau sudah soft-deleted, Laravel otomatis mengembalikan HTTP 404 sebelum masuk ke isi method.
- Kegunaan: Melihat detail kamar dan membuka form pengubahan atribut maupun fasilitas kamar.
- Manfaat & Dampak: Menghemat penulisan `Kamar::findOrFail()` berulang-ulang di setiap method.

#### Baris 129-154: Method update untuk memperbarui kamar, mengganti foto, dan sinkronisasi fasilitas
```php
    /**
     * Update the specified resource in storage.
     */
    public function update(UpdateKamarRequest $request, Kamar $kamar): RedirectResponse
    {
        $data = $request->validated();
        if ($request->hasFile('foto')) {
            if ($kamar->foto && Storage::disk('public')->exists($kamar->foto)) {
                Storage::disk('public')->delete($kamar->foto);
            }
            $data['foto'] = $request->file('foto')->store('kamar', 'public');
        }

        DB::transaction(function () use ($kamar, $data, $request) {
            $kamar->update($data);
            if ($request->has('fasilitas')) {
                $kamar->fasilitas()->sync($request->input('fasilitas'));
            } else {
                $kamar->fasilitas()->detach();
            }
        });

        Cache::forget('fasilitas_all');

        return redirect()->route('admin.kamar.index')->with('success', 'Kamar berhasil diperbarui.');
    }
```
- Arti: Memvalidasi data melalui `UpdateKamarRequest`, mengganti foto lama di disk `public` jika admin mengunggah foto baru, lalu di dalam transaksi DB memperbarui kolom kamar serta menyinkronkan checkbox fasilitas (atau melepaskan semua relasi fasilitas dengan `detach()` jika semua checkbox tidak dicentang).
- Fungsi: Menjaga agar penyimpanan disk tidak penuh oleh foto bekas dan memastikan status penghapusan seluruh fasilitas kamar benar-benar tersimpan ke tabel pivot.
- Kegunaan: Mengubah harga, tipe, foto, deskripsi, atau fasilitas kamar yang sudah ada.
- Manfaat & Dampak: Cabang `else { $kamar->fasilitas()->detach(); }` menangani sifat dasar HTML checkbox yang tidak mengirim field sama sekali ketika tidak ada kotak yang dicentang. Tanpa cabang `else` itu, admin tidak akan pernah bisa mengosongkan fasilitas sebuah kamar.

#### Baris 156-180: Method destroy dengan proteksi relasi aktif dan pengamanan unique key
```php
    /**
     * Remove the specified resource from storage.
     */
    public function destroy(Kamar $kamar): RedirectResponse
    {
        if ($kamar->penyewaAktif()->exists() || $kamar->reservasiAktif()->exists()) {
            return back()->with('error', 'Kamar tidak dapat dihapus karena memiliki riwayat reservasi atau data penyewa.');
        }

        if ($kamar->foto && Storage::disk('public')->exists($kamar->foto)) {
            Storage::disk('public')->delete($kamar->foto);
        }

        DB::transaction(function () use ($kamar) {
            $kamar->fasilitas()->detach();
            $kamar->update([
                'nomor_kamar' => $kamar->nomor_kamar . '_deleted_' . time(),
            ]);
            $kamar->delete();
        });

        Cache::forget('fasilitas_all');

        return redirect()->route('admin.kamar.index')->with('success', 'Kamar berhasil dihapus.');
    }
```
- Arti: Menolak penghapusan jika kamar masih memiliki `penyewaAktif` atau `reservasiAktif`. Jika aman, foto kamar dihapus dari disk `public`, lalu dalam transaksi DB relasi fasilitas dilepas, `nomor_kamar` diberi akhiran `_deleted_{timestamp}`, dan baris kamar di-soft-delete lewat `$kamar->delete()`.
- Fungsi: Membebaskan kolom `nomor_kamar` yang memiliki unique constraint di database supaya nomor kamar yang sama (misalnya `A01`) tetap bisa dipakai kamar baru meskipun arsip kamar lama masih tersimpan secara soft-delete.
- Kegunaan: Menonaktifkan/mengarsipkan kamar dari daftar aktif tanpa merusak integritas historis tagihan atau reservasi terdahulu.
- Manfaat & Dampak: Pengecekan relasi aktif melindungi operasional agar kamar yang sedang dihuni atau sedang dipesan tidak mendadak lenyap. Sebaliknya, karena foto langsung dihapus fisik dan fasilitas di-`detach()` sebelum soft delete, kamar yang kelak dipulihkan lewat `restore()` akan kehilangan foto serta relasi fasilitas sebelumnya.

#### Baris 182-206: Method restore untuk memulihkan kamar soft-deleted
```php
    /**
     * Restore the specified resource from storage.
     */
    public function restore(int $id): RedirectResponse
    {
        $kamar = Kamar::onlyTrashed()->findOrFail($id);

        $nomor = $kamar->nomor_kamar;
        $originalNomor = $nomor;
        if (str_contains($nomor, '_deleted_')) {
            $parts = explode('_deleted_', $nomor);
            $originalNomor = $parts[0];
        }

        if (Kamar::where('nomor_kamar', $originalNomor)->exists()) {
            return back()->with('error', 'Gagal memulihkan kamar. Nomor kamar ' . $originalNomor . ' sudah digunakan oleh kamar aktif lain.');
        }

        $kamar->nomor_kamar = $originalNomor;
        $kamar->restore();

        Cache::forget('fasilitas_all');

        return redirect()->route('admin.kamar.index')->with('success', 'Kamar berhasil dipulihkan.');
    }
```
- Arti: Mencari kamar berstatus soft-deleted dengan `onlyTrashed()->findOrFail($id)`, memotong akhiran `_deleted_{timestamp}` untuk mendapatkan nomor kamar asli, mengecek apakah nomor tersebut bentrok dengan kamar aktif lain, lalu mengembalikan nomor asli sekaligus memulihkan baris (`restore()`).
- Fungsi: Membalikkan efek soft delete yang dibuat oleh `destroy()` secara aman dari pelanggaran unique key SQL.
- Kegunaan: Memberi admin jalur pemulihan apabila sebuah kamar tidak sengaja dihapus.
- Manfaat & Dampak: Pengecekan `Kamar::where('nomor_kamar', $originalNomor)->exists()` memberi pesan error ramah ke user alih-alih melempar exception `Integrity constraint violation` 500 ke layar.

#### Baris 208-232: Method updateStatus manual dan komentar penutup
```php
    /**
     * Update status kamar secara manual oleh admin.
     */
    public function updateStatus(Request $request, Kamar $kamar): RedirectResponse
    {
        $request->validate([
            'status' => ['required', 'in:tersedia,terisi,maintenance'],
        ]);

        $newStatus = $request->input('status');
        if (in_array($newStatus, ['tersedia', 'maintenance'])) {
            if ($kamar->penyewaAktif()->exists()) {
                return back()->with('error', 'Gagal memperbarui status kamar. Kamar ini masih dihuni oleh penyewa aktif.');
            }
        }

        $kamar->update([
            'status' => $request->status,
        ]);

        return redirect()->route('admin.kamar.index')->with('success', 'Status kamar berhasil diperbarui.');
    }
}

// Kamar Controller: Handle room master data, facilities binding, and photo galleries.
```
- Arti: Memvalidasi input `status` agar hanya menerima `tersedia`, `terisi`, atau `maintenance`. Sebelum mengubah kamar ke `tersedia` atau `maintenance`, controller memastikan kamar tidak sedang memiliki `penyewaAktif`, lalu memperbarui kolom `status`.
- Fungsi: Menyediakan jalan pintas bagi admin untuk menandai kamar sedang perbaikan (`maintenance`) atau siap huni kembali tanpa harus membuka form edit penuh.
- Kegunaan: Menyelaraskan kondisi fisik kamar (misalnya AC rusak butuh servis) dengan status ketersediaan di halaman katalog publik.
- Manfaat & Dampak: Guard `$kamar->penyewaAktif()->exists()` mencegah admin secara tidak sengaja membuka kembali kamar yang masih dihuni penyewa aktif sehingga tidak terjadi double booking.

**Catatan Baris Kritis**
- Baris 96-105 & 135-149: Penyimpanan dan penghapusan file foto di `Storage::disk('public')` dijalankan di luar `DB::transaction()`. Jika transaksi DB gagal dan rollback, foto baru tetap tertinggal di disk atau foto lama sudah terlanjur terhapus.
- Baris 165-175: `destroy()` menghapus file foto secara permanen dan melepas pivot fasilitas dengan `detach()`, padahal record `Kamar` hanya di-soft-delete; ketika `restore()` dipanggil, data foto dan fasilitas tidak otomatis kembali.
- Baris 218-222: Guard pada `updateStatus()` hanya mengecek `penyewaAktif()`, belum mengecek `reservasiAktif()` (misalnya kamar sedang berstatus DP/dibooking); bila admin mengubah status ke `maintenance` saat sudah ada reservasi berjalan, status kamar bisa berbenturan dengan jadwal masuk.

---

## `app/Http/Controllers/Admin/FasilitasController.php` (160 baris)

**Konteks File**
Controller ini mengelola master data fasilitas kamar melalui rute resource `admin.fasilitas.*` (tanpa `create`, `show`, `edit`) serta rute parsial `GET /admin/fasilitas-list` (`admin.fasilitas.listHtml`). Karena manajemen fasilitas di `asri-boarding-house` bisa diakses baik lewat halaman manajemen fasilitas tersendiri maupun dari modal AJAX di dalam form tambah/edit kamar, hampir semua method di sini mendukung respons dual-mode (JSON untuk AJAX dan redirect untuk form biasa).

### Bedah Per Baris / Blok Kode

#### Baris 1-12: Namespace, impor dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Fasilitas;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use Illuminate\Support\Facades\Cache;

class FasilitasController extends Controller
{
```
- Arti: Mendefinisikan kelas `FasilitasController` di bawah namespace admin dan mengimpor model `Fasilitas`, `Request`, `JsonResponse`, serta facade `Cache`.
- Fungsi: Menyiapkan dependensi untuk CRUD fasilitas dan penghapusan cache katalog landing page.
- Kegunaan: Menjadi pusat pengelolaan fitur fasilitas kamar seperti Wi-Fi, AC, kamar mandi dalam, atau lemari.
- Manfaat & Dampak: Impor `JsonResponse` sebenarnya tidak dipakai sebagai return type hint pada signature method karena setiap method mengembalikan gabungan antara `JsonResponse`, `View`, atau `RedirectResponse`.

#### Baris 13-25: Method index dual-mode JSON dan Blade terpaginasi
```php
    /**
     * Display a listing of the resource (JSON).
     */
    public function index(Request $request)
    {
        if ($request->wantsJson()) {
            $fasilitas = Fasilitas::all();
            return response()->json($fasilitas);
        }
        
        $fasilitas = Fasilitas::paginate(10)->withQueryString();
        return view('admin.fasilitas.index', compact('fasilitas'));
    }
```
- Arti: Mengecek header `Accept` lewat `$request->wantsJson()`. Jika pemanggil meminta JSON, seluruh baris `Fasilitas` langsung dikirim sebagai array JSON; jika diakses browser biasa, data dipaginasi 10 baris per halaman dan dikirim ke view `admin.fasilitas.index`.
- Fungsi: Satu endpoint melayani dua konsumen berbeda: komponen JavaScript (misalnya modal pengelola fasilitas) dan halaman tabel admin reguler.
- Kegunaan: Menampilkan daftar fasilitas lengkap di modal maupun daftar terpaginasi di halaman khusus fasilitas.
- Manfaat & Dampak: Tidak perlu membuat endpoint API terpisah untuk sekadar memuat ulang daftar fasilitas di sisi klien.

#### Baris 27-62: Method store untuk validasi, penyimpanan fasilitas baru, dan invalidasi cache
```php
    /**
     * Store a newly created resource in storage (AJAX / Form).
     */
    public function store(Request $request)
    {
        $validated = $request->validate([
            'nama' => ['required', 'string', 'max:100', 'unique:fasilitas,nama'],
            'ikon' => ['required', 'string', 'in:wifi,snowflake,bolt,bath,shower,door-closed,desktop,bed'],
            'deskripsi' => ['required', 'string'],
        ], [
            'nama.required' => 'Nama fasilitas wajib diisi.',
            'nama.unique' => 'Nama fasilitas sudah terdaftar.',
            'nama.max' => 'Nama fasilitas maksimal 100 karakter.',
            'ikon.required' => 'Ikon wajib dipilih.',
            'ikon.in' => 'Ikon yang dipilih tidak valid.',
            'deskripsi.required' => 'Deskripsi wajib diisi.',
        ]);

        $validated['is_active'] = $request->has('is_active') ? $request->boolean('is_active') : false;

        $fasilitas = Fasilitas::create($validated);

        // Invalidate cache
        Cache::forget('fasilitas_all');
        Cache::forget('fasilitas_aktif_landing');

        if ($request->wantsJson() || $request->ajax()) {
            return response()->json([
                'success' => true,
                'message' => 'Fasilitas berhasil ditambahkan!',
                'data' => $fasilitas
            ]);
        }

        return redirect()->back()->with('success', 'Fasilitas berhasil ditambahkan!');
    }
```
- Arti: Memvalidasi `nama` (wajib, maks 100 karakter, unik di tabel `fasilitas`), `ikon` (harus salah satu dari 8 nama ikon FontAwesome/Heroicons yang diizinkan), dan `deskripsi` (wajib), lengkap dengan pesan error bahasa Indonesia. Setelah mengatur nilai boolean `is_active`, baris baru disimpan, dua kunci cache dihapus (`fasilitas_all` dan `fasilitas_aktif_landing`), lalu respons dikembalikan sebagai JSON atau `redirect()->back()`.
- Fungsi: Whitelist `in:wifi,snowflake,bolt,bath,shower,door-closed,desktop,bed` memastikan nilai ikon yang masuk ke database selalu cocok dengan daftar ikon yang didukung template Blade. Ekspresi `$request->has('is_active') ? $request->boolean('is_active') : false` menangani perbedaan payload antara checkbox form HTML (tidak terkirim jika tidak dicentang) dan payload JSON (`true`/`false`/`1`/`0`).
- Kegunaan: Menambahkan jenis fasilitas baru langsung dari modal kamar maupun dari halaman master fasilitas.
- Manfaat & Dampak: Invalidasi `fasilitas_aktif_landing` membuat perubahan fasilitas langsung terlihat di halaman depan publik tanpa menunggu TTL cache habis.

#### Baris 64-106: Method update dengan resolusi parameter rute defensif
```php
    /**
     * Update the specified resource in storage.
     */
    public function update(Request $request, $id)
    {
        // Resolve model instance safely handling both plural/singular parameter bindings
        $fasilitas = Fasilitas::find($id);
        if (!$fasilitas) {
            $routeParam = $request->route('fasilita') ?? $request->route('fasilitas');
            $fasilitas = $routeParam instanceof Fasilitas ? $routeParam : Fasilitas::findOrFail($routeParam);
        }
        
        $validated = $request->validate([
            'nama' => ['required', 'string', 'max:100', 'unique:fasilitas,nama,' . $fasilitas->id],
            'ikon' => ['required', 'string', 'in:wifi,snowflake,bolt,bath,shower,door-closed,desktop,bed'],
            'deskripsi' => ['required', 'string'],
        ], [
            'nama.required' => 'Nama fasilitas wajib diisi.',
            'nama.unique' => 'Nama fasilitas sudah terdaftar.',
            'nama.max' => 'Nama fasilitas maksimal 100 karakter.',
            'ikon.required' => 'Ikon wajib dipilih.',
            'ikon.in' => 'Ikon yang dipilih tidak valid.',
            'deskripsi.required' => 'Deskripsi wajib diisi.',
        ]);

        $validated['is_active'] = $request->has('is_active') ? $request->boolean('is_active') : false;

        $fasilitas->update($validated);

        // Invalidate cache
        Cache::forget('fasilitas_all');
        Cache::forget('fasilitas_aktif_landing');

        if ($request->wantsJson() || $request->ajax()) {
            return response()->json([
                'success' => true,
                'message' => 'Fasilitas berhasil diperbarui!',
                'data' => $fasilitas
            ]);
        }

        return redirect()->back()->with('success', 'Fasilitas berhasil diperbarui!');
    }
```
- Arti: Mencari model `Fasilitas` memakai `$id`, lalu apabila belum ketemu, melakukan fallback memeriksa parameter rute `fasilita` atau `fasilitas` sebelum memanggil `findOrFail`. Setelah itu input divalidasi dengan pengecualian unik terhadap ID fasilitas itu sendiri (`unique:fasilitas,nama,' . $fasilitas->id`), data diperbarui, dua cache dihapus, dan respons dikirim sesuai mode AJAX atau form reguler.
- Fungsi: Mengatasi keunikan inflector bahasa Inggris bawaan Laravel: saat mendaftarkan `Route::resource('fasilitas', ...)`, Laravel menyingkat kata berakhiran huruf `s` menjadi parameter tunggal `{fasilita}`, sehingga implicit binding sering tidak cocok bila tidak ditangani hati-hati.
- Kegunaan: Memperbarui nama, ikon, deskripsi, atau status tayang (`is_active`) dari fasilitas yang sudah ada.
- Manfaat & Dampak: Pengecualian `$fasilitas->id` pada aturan `unique` memungkinkan admin mengganti deskripsi atau ikon tanpa ditolak oleh validasi nama duplikat milik record itu sendiri.

#### Baris 108-144: Method destroy dengan proteksi keterikatan kamar
```php
    /**
     * Remove the specified resource from storage.
     */
    public function destroy(Request $request, $id)
    {
        $fasilitas = Fasilitas::find($id);
        if (!$fasilitas) {
            $routeParam = $request->route('fasilita') ?? $request->route('fasilitas');
            $fasilitas = $routeParam instanceof Fasilitas ? $routeParam : Fasilitas::findOrFail($routeParam);
        }

        // Safety constraint: Check if this facility is attached to any room
        if ($fasilitas->kamar()->exists()) {
            if ($request->wantsJson() || $request->ajax()) {
                return response()->json([
                    'success' => false,
                    'message' => 'Fasilitas tidak dapat dihapus karena sedang terpasang pada satu atau lebih kamar.'
                ], 422);
            }
            return redirect()->back()->with('error', 'Fasilitas tidak dapat dihapus karena sedang terpasang pada satu atau lebih kamar.');
        }

        $fasilitas->delete();

        // Invalidate cache
        Cache::forget('fasilitas_all');
        Cache::forget('fasilitas_aktif_landing');

        if ($request->wantsJson() || $request->ajax()) {
            return response()->json([
                'success' => true,
                'message' => 'Fasilitas berhasil dihapus!'
            ]);
        }

        return redirect()->back()->with('success', 'Fasilitas berhasil dihapus!');
    }
```
- Arti: Me-resolve instance `Fasilitas` dengan pola defensif yang sama seperti `update()`, lalu mengecek apakah relasi many-to-many `$fasilitas->kamar()->exists()` masih berisi data. Jika masih dipakai oleh minimal satu kamar, penghapusan dibatalkan dengan kode HTTP 422 (untuk JSON/AJAX) atau flash error. Jika aman, baris dihapus dan dua cache dibersihkan.
- Fungsi: Melindungi integritas data kamar agar fasilitas yang masih terpasang pada kamar aktif tidak mendadak hilang dari rincian kamar.
- Kegunaan: Menghapus item fasilitas yang sudah tidak dipakai dari daftar master.
- Manfaat & Dampak: Mengembalikan status 422 Unprocessable Entity pada request AJAX memudahkan frontend menampilkan alert penolakan yang jelas tanpa menganggapnya error server 500.

#### Baris 146-160: Method listHtml untuk merender ulang potongan checkbox fasilitas
```php
    /**
     * Return the rendered facilities checkboxes HTML partial.
     */
    public function listHtml(Request $request)
    {
        $fasilitas = Fasilitas::all();
        
        $kamar = null;
        if ($request->has('kamar_id')) {
            $kamar = \App\Models\Kamar::find($request->input('kamar_id'));
        }

        return view('admin.kamar.partials.facilities-checkboxes', compact('fasilitas', 'kamar'));
    }
}
```
- Arti: Mengambil semua data `Fasilitas`, secara opsional memuat model `Kamar` jika parameter `kamar_id` dikirim, lalu merender partial Blade `admin.kamar.partials.facilities-checkboxes`.
- Fungsi: Menghasilkan potongan HTML checkbox daftar fasilitas (lengkap dengan status tercentang bila `$kamar` ada) untuk disuntikkan ke DOM via AJAX.
- Kegunaan: Dipanggil oleh JavaScript pada halaman tambah/edit kamar sesaat setelah admin menambah atau menghapus fasilitas melalui modal cepat, sehingga daftar checkbox langsung segar tanpa reload halaman dan tanpa kehilangan isian form kamar lain.
- Manfaat & Dampak: Menjaga pengalaman input admin tetap lancar sekaligus memakai satu sumber template partial Blade yang sama dengan render awal server.

**Catatan Baris Kritis**
- Baris 70-74 & 113-117: Pola fallback `$request->route('fasilita') ?? $request->route('fasilitas')` menjadi pengaman utama terhadap parameterisasi resource Laravel atas kata berakhiran `s`; jika baris ini dihapus tanpa menambahkan `->parameters(['fasilitas' => 'fasilitas'])` di `routes/web.php`, rute update/destroy berisiko gagal menemukan model.
- Baris 120-128: Pengecekan `$fasilitas->kamar()->exists()` memakai relasi default (tanpa kamar soft-deleted). Jika suatu fasilitas masih tertaut di pivot oleh kamar yang sudah soft-deleted atau relasi DB memakai foreign key restrict, penghapusan bisa memicu error constraint bila pivot belum dibersihkan.

---

## `app/Http/Controllers/Admin/PenyewaController.php` (574 baris)

**Konteks File**
Controller ini merupakan salah satu pengatur operasional paling padat di panel admin. Ia melayani rute resource `admin.penyewa.*`, ekspor PDF (`admin.penyewa.exportPdf`), ekspor CSV streaming (`admin.penyewa.exportCsv`), formulir dan eksekusi checkout (`admin.penyewa.checkout.form` dan `admin.penyewa.checkout.process`), perpanjangan kontrak manual (`admin.penyewa.perpanjang`), serta pemulihan data soft-delete (`admin.penyewa.restore`). Untuk menjaga pemisahan tanggung jawab, sebagian alur pendaftaran dan pencarian didelegasikan ke `AdminPenyewaService`, pencetakan PDF ke `PdfGeneratorInterface`, dan perpanjangan kontrak ke `BillingService`, sementara mutasi perpindahan kamar dan proses checkout dengan row locking ditangani langsung di sini.

### Bedah Per Baris / Blok Kode

#### Baris 1-17: Namespace dan daftar impor kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Penyewa;
use App\Models\User;
use App\Models\Kamar;
use App\Http\Requests\StorePenyewaRequest;
use App\Http\Requests\UpdatePenyewaRequest;
use App\Services\NotifikasiService;
use App\Services\PdfGeneratorInterface;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;
use Illuminate\Support\Facades\DB;
```
- Arti: Mengimpor model `Penyewa`, `User`, `Kamar`, Form Request pendaftaran/pembaruan penyewa, interface generator PDF, `NotifikasiService`, kelas HTTP/View, serta facade `DB`.
- Fungsi: Menyediakan referensi kelas untuk seluruh method operasional penyewa.
- Kegunaan: Mendukung operasi CRUD, pindah kamar, checkout, ekspor laporan, dan pemulihan arsip penyewa.
- Manfaat & Dampak: Baris `use App\Services\NotifikasiService;` saat ini tidak dipakai di dalam tubuh kelas karena pengiriman notifikasi penyewa baru sudah dipindahkan ke `AdminPenyewaService` (melalui job `KirimWelcomeMessageJob`). Menghapus impor yang menganggur itu tidak akan mengganggu eksekusi kode.

#### Baris 18-27: Deklarasi kelas dan constructor dependency injection
```php
class PenyewaController extends Controller
{
    /**
     * Constructor for PenyewaController.
     */
    public function __construct(
        protected PdfGeneratorInterface $pdfGenerator,
        protected \App\Services\AdminPenyewaService $adminPenyewaService
    ) {
    }
```
- Arti: Menyuntikkan kontrak `PdfGeneratorInterface` dan layanan `AdminPenyewaService` lewat constructor property promotion.
- Fungsi: Container Laravel mengikat implementasi konkret PDF generator (misalnya Dompdf wrapper yang terdaftar di service provider) dan menyuntikkannya ke `$this->pdfGenerator`, begitu juga `AdminPenyewaService`.
- Kegunaan: Memisahkan detail engine pembuat PDF dan builder query filter penyewa agar konsisten dipakai di halaman daftar, ekspor PDF, dan ekspor CSV.
- Manfaat & Dampak: Bergantung pada interface `PdfGeneratorInterface` membuat penggantian pustaka PDF di masa depan tidak perlu mengubah kode di controller ini.

#### Baris 29-38: Method index untuk daftar penyewa terpaginasi
```php
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): View
    {
        $query = $this->adminPenyewaService->getPenyewaQuery($request->only(['search', 'status']));
        $penyewa = $query->paginate(10)->withQueryString();

        return view('admin.penyewa.index', compact('penyewa'));
    }
```
- Arti: Meminta query builder terfilter dari `adminPenyewaService->getPenyewaQuery()` dengan hanya mengoper parameter `search` dan `status`, lalu memaginasi 10 baris per halaman sambil mempertahankan query string.
- Fungsi: Menampilkan daftar penyewa beserta relasi `user`, `kamar`, dan `tagihan_count` (yang sudah di-eager-load di dalam `AdminPenyewaService::getPenyewaQuery`).
- Kegunaan: Menyajikan halaman utama manajemen penghuni kost di panel admin.
- Manfaat & Dampak: Memakai `$request->only(['search', 'status'])` memastikan hanya parameter filter yang diizinkan yang masuk ke service, sekaligus menjaga logika pencarian tetap seragam antara tabel web dan berkas ekspor.

#### Baris 40-66: Method exportPdf untuk mengunduh laporan penyewa format PDF
```php
    /**
     * Export list to PDF.
     */
    public function exportPdf(Request $request): \Symfony\Component\HttpFoundation\StreamedResponse
    {
        $penyewaList = $this->adminPenyewaService->getPenyewaQuery($request->only(['search', 'status']))->get();

        $totalDeposit = $penyewaList->sum('deposit');
        $dendaPersen = \App\Models\Setting::get('denda_flat_persen', 5);
        $appName = \App\Models\Setting::get('logo_text', 'Asri Boarding House');

        $pdfOutput = $this->pdfGenerator->generate(
            'pdf.laporan-penyewa',
            compact('penyewaList', 'totalDeposit', 'dendaPersen', 'appName'),
            'A4',
            'landscape'
        );

        $filename = 'laporan-penyewa-' . time() . '.pdf';

        return response()->streamDownload(function () use ($pdfOutput) {
            echo $pdfOutput;
        }, $filename, [
            'Content-Type' => 'application/pdf',
            'Content-Disposition' => 'attachment; filename="' . $filename . '"',
        ]);
    }
```
- Arti: Mengambil seluruh daftar penyewa sesuai filter aktif, menjumlahkan total kolom `deposit`, membaca konfigurasi `denda_flat_persen` dan `logo_text` dari tabel `settings`, lalu merender template `pdf.laporan-penyewa` ke ukuran A4 landscape melalui `$this->pdfGenerator` dan mengalirkannya sebagai file unduhan.
- Fungsi: Menghasilkan berkas biner PDF siap unduh dengan nama unik berbasis timestamp (`laporan-penyewa-{time}.pdf`) dan header HTTP `application/pdf`.
- Kegunaan: Memungkinkan admin mencetak atau mengarsipkan daftar penyewa aktif maupun riwayat lengkap beserta akumulasi deposit.
- Manfaat & Dampak: Penggunaan `AdminPenyewaService::getPenyewaQuery()` menjamin isi PDF persis sama dengan hasil filter pencarian yang sedang dilihat admin di layar.

#### Baris 68-100: Method exportCsv bagian header metadata dan kolom tabel
```php
    /**
     * Export list to CSV using memory-efficient streaming.
     */
    public function exportCsv(Request $request): \Symfony\Component\HttpFoundation\StreamedResponse
    {
        $filename = 'laporan-penyewa-' . time() . '.csv';

        return response()->streamDownload(function () use ($request) {
            echo "\xEF\xBB\xBF";

            $handle = fopen('php://output', 'w');

            fputcsv($handle, ["LAPORAN DATA PENYEWA KOST"]);
            fputcsv($handle, ["Tanggal Cetak", now()->format('d-m-Y H:i:s')]);
            fputcsv($handle, ["Filter - Kata Kunci", $request->search ?: 'Semua']);
            fputcsv($handle, ["Filter - Status Keaktifan", $request->status ? ucfirst(strtolower($request->status)) : 'Semua']);
            fputcsv($handle, []);

            fputcsv($handle, [
                "No", 
                "Nama Penyewa", 
                "Email", 
                "No. HP", 
                "Nomor Kamar", 
                "Tipe Kamar", 
                "NIK", 
                "Tipe Sewa", 
                "Durasi", 
                "Tanggal Masuk", 
                "Status", 
                "Deposit (Rp)"
            ]);
```
- Arti: Membuka respons unduhan streaming untuk file CSV, mencetak 3 byte UTF-8 BOM (`\xEF\xBB\xBF`), membuka stream `php://output`, lalu menulis baris judul laporan, informasi tanggal cetak, ringkasan filter aktif, baris pemisah kosong, dan 12 kolom header tabel.
- Fungsi: Byte Order Mark UTF-8 memberi sinyal kepada Microsoft Excel di Windows agar langsung membaca file dengan encoding UTF-8 sehingga karakter khusus tidak rusak saat dibuka.
- Kegunaan: Menyediakan laporan penyewa berformat spreadsheet untuk pengolahan lanjutan atau audit data penghuni.
- Manfaat & Dampak: Menulis langsung ke `php://output` menghindari pembuatan file sementara di disk server.

#### Baris 101-137: Method exportCsv bagian streaming cursor data dan baris total deposit
```php
            $index = 0;
            $totalDeposit = 0;

            foreach ($this->adminPenyewaService->getPenyewaQuery($request->only(['search', 'status']))->cursor() as $p) {
                $index++;
                $deposit = (int) ($p->deposit ?? 0);
                $totalDeposit += $deposit;

                fputcsv($handle, [
                    $index,
                    $p->user?->nama ?? '-',
                    $p->user?->email ?? '-',
                    $p->user?->no_hp ?? '-',
                    $p->kamar?->nomor_kamar ? 'Kamar ' . $p->kamar?->nomor_kamar : '-',
                    $p->kamar?->tipe ?? '-',
                    $p->nik ?? '-',
                    ucfirst($p->tipe_sewa ?? '-'),
                    $p->durasi ? $p->durasi . ' ' . ($p->tipe_sewa === 'harian' ? 'hari' : ($p->tipe_sewa === 'mingguan' ? 'minggu' : 'bulan')) : '-',
                    $p->tanggal_masuk ? \Carbon\Carbon::parse($p->tanggal_masuk)->format('Y-m-d') : '-',
                    ucfirst($p->status ?? '-'),
                    $deposit,
                ]);
            }

            fputcsv($handle, []);
            fputcsv($handle, [
                "Total Akumulasi Uang Jaminan", 
                "", "", "", "", "", "", "", "", "", "", 
                $totalDeposit
            ]);

            fclose($handle);
        }, $filename, [
            'Content-Type' => 'text/csv; charset=utf-8',
            'Content-Disposition' => 'attachment; filename="' . $filename . '"',
        ]);
    }
```
- Arti: Melakukan iterasi baris per baris menggunakan `->cursor()`, memformat nomor urut, atribut user dan kamar dengan nullsafe operator `?->`, satuan durasi (`hari`/`minggu`/`bulan`), tanggal `Y-m-d`, sambil mengakumulasi `$totalDeposit`. Di akhir loop, ditulis baris ringkasan total uang jaminan sejajar di kolom ke-12 lalu stream ditutup.
- Fungsi: `cursor()` mengambil satu record Eloquent per iterasi sehingga pemakaian RAM tetap rendah saat jumlah riwayat penyewa sangat besar.
- Kegunaan: Menjaga proses ekspor CSV tidak terkena kehabisan memori PHP saat dataset bertambah dari tahun ke tahun.
- Manfaat & Dampak: Catatan kecil pada `cursor()` Eloquent: ketika query memakai `with(['user', 'kamar'])`, `cursor()` di Laravel tidak menjalankan eager loading massal, sehingga akses `$p->user` dan `$p->kamar` di dalam loop tetap memicu lazy query per baris. Selain itu, NIK dan nomor HP ditulis apa adanya ke CSV tanpa awalan teks khusus, sehingga di Excel angka 16 digit NIK berpotensi berubah menjadi notasi ilmiah saat dibuka langsung.

#### Baris 139-169: Method create dan store pendaftaran penyewa manual oleh admin
```php
    /**
     * Show the form for creating a new resource.
     */
    public function create(): View
    {
        $kamar = Kamar::where('status', 'tersedia')->get();
        return view('admin.penyewa.create', compact('kamar'));
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(StorePenyewaRequest $request): RedirectResponse
    {
        try {
            $this->adminPenyewaService->registerPenyewa($request->validated(), (int) auth()->id());

            return redirect()->route('admin.penyewa.index')->with('success', 'Penyewa berhasil didaftarkan.');
        } catch (\Exception $e) {
            \Illuminate\Support\Facades\Log::error('Gagal meregistrasi penyewa baru: ' . $e->getMessage(), [
                'request' => $request->all(),
                'trace' => $e->getTraceAsString(),
            ]);

            $message = $e instanceof \Illuminate\Database\QueryException
                ? 'Terjadi kesalahan sistem database. Kemungkinan terdapat duplikasi data atau kesalahan format data internal.'
                : $e->getMessage();

            return back()->withInput()->with('error', 'Gagal mendaftarkan penyewa: ' . $message);
        }
    }
```
- Arti: `create()` menarik daftar kamar yang berstatus `tersedia` untuk dropdown pilihan kamar. `store()` memvalidasi input lewat `StorePenyewaRequest`, mendelegasikan transaksi pembuatan akun `User`, penguncian `Kamar`, pembuatan `Penyewa`, tagihan awal, dan pengiriman pesan selamat datang ke `adminPenyewaService->registerPenyewa()`. Bila gagal, exception dicatat ke log dan pesan error disanitasi jika berasal dari `QueryException`.
- Fungsi: Menyembunyikan pesan SQL mentah (nama tabel, kolom, constraint) dari tampilan browser saat terjadi `QueryException`, sambil tetap menampilkan pesan bisnis yang jelas (misalnya kamar sudah terisi) ketika exception biasa dilempar.
- Kegunaan: Memfasilitasi pendaftaran penyewa walk-in (datang langsung ke lokasi tanpa lewat alur reservasi online).
- Manfaat & Dampak: `back()->withInput()` menjaga isian form admin tidak hilang saat terjadi kegagalan. Namun perhatikan baris 159: `'request' => $request->all()` akan menulis seluruh payload formulir termasuk NIK dan kontak ke file log jika terjadi kegagalan.

#### Baris 171-187: Method show dan edit penyewa
```php
    /**
     * Display the specified resource.
     */
    public function show(Penyewa $penyewa): View
    {
        $penyewa->loadCount('tagihan');
        return view('admin.penyewa.show', compact('penyewa'));
    }

    /**
     * Show the form for editing the specified resource.
     */
    public function edit(Penyewa $penyewa): View
    {
        $kamar = Kamar::where('status', 'tersedia')->orWhere('id', $penyewa->kamar_id)->get();
        return view('admin.penyewa.edit', compact('penyewa', 'kamar'));
    }
```
- Arti: `show()` menghitung jumlah tagihan terkait penyewa melalui `loadCount('tagihan')` lalu membuka view detail. `edit()` mengambil daftar kamar berstatus `tersedia` ditambah kamar yang sedang ditempati penyewa saat ini (`orWhere('id', $penyewa->kamar_id)`).
- Fungsi: Menyertakan kamar eksisting milik penyewa di dropdown agar saat admin hanya mengedit nomor HP atau nama wali, pilihan kamar saat ini tetap tersedia dan terpilih di select box.
- Kegunaan: Memeriksa profil lengkap penghuni dan membuka form pembaruan data atau pemindahan kamar.
- Manfaat & Dampak: Tanpa `orWhere('id', $penyewa->kamar_id)`, kamar yang ditempati penyewa (berstatus `terisi`) tidak akan muncul di daftar dropdown edit, sehingga saat disimpan kamar penyewa bisa tidak sengaja berganti ke opsi pertama yang tersedia.

#### Baris 189-225: Method update bagian pembaruan user dan perpindahan kamar dengan anti-deadlock row lock
```php
    /**
     * Update the specified resource in storage.
     */
    public function update(UpdatePenyewaRequest $request, Penyewa $penyewa): RedirectResponse
    {
        try {
            DB::transaction(function () use ($request, $penyewa) {
                // Update User
                $penyewa->user->update([
                    'nama' => $request->input('nama'),
                    'email' => trim(strtolower($request->input('email'))),
                    'no_hp' => $request->input('no_hp'),
                ]);

                // Jika pindah kamar, update status kamar lama dan baru dengan row lock
                $oldKamarId = $penyewa->kamar_id;
                $newKamarId = $request->input('kamar_id');
                if ($oldKamarId != $newKamarId) {
                    // Prevent deadlock by sorting primary keys before acquiring row locks
                    $ids = [$oldKamarId, $newKamarId];
                    sort($ids);
                    
                    $lockedKamars = Kamar::whereIn('id', $ids)->lockForUpdate()->get()->keyBy('id');
                    $oldKamar = $lockedKamars->get($oldKamarId);
                    $newKamar = $lockedKamars->get($newKamarId);
                    
                    if ($newKamar && $newKamar->status !== 'tersedia') {
                        throw new \Exception('Kamar baru yang dipilih tidak tersedia (sudah diisi oleh proses lain).');
                    }
                    
                    if ($oldKamar) {
                        $oldKamar->update(['status' => 'tersedia']);
                    }
                    if ($newKamar) {
                        $newKamar->update(['status' => 'terisi']);
                    }
                }
```
- Arti: Membungkus seluruh pembaruan dalam `DB::transaction`. Pertama, data akun `User` diperbarui dengan menormalisasi email (`trim(strtolower(...))`). Jika `kamar_id` berubah (penyewa pindah kamar), dua ID kamar diurutkan naik lewat `sort($ids)`, lalu keduanya dikunci sekaligus memakai `SELECT ... FOR UPDATE` (`lockForUpdate()`). Setelah diverifikasi bahwa kamar baru masih berstatus `tersedia`, kamar lama dibebaskan ke `tersedia` dan kamar baru diubah ke `terisi`.
- Fungsi: Pengurutan primary key sebelum mengakuisisi pessimistic row lock mencegah deadlock (circular wait) seandainya dua admin secara bersamaan menukar kamar atau memindahkan dua penyewa yang melibatkan pasangan kamar yang sama.
- Kegunaan: Menangani mutasi pindah kamar penyewa secara aman tanpa risiko bentrok dengan reservasi online yang sedang berlangsung pada kamar tujuan.
- Manfaat & Dampak: Jika tanpa `lockForUpdate()` dan pengecekan ulang `$newKamar->status !== 'tersedia'`, dua proses paralel dapat menugaskan dua penyewa berbeda ke satu kamar kosong yang sama.

#### Baris 227-274: Method update bagian kalkulasi ulang jatuh tempo kontrak, penyimpanan penyewa, dan penanganan error
```php
                // CATATAN: Status penyewa TIDAK bisa diubah lewat form edit.
                // Perubahan status (aktif ↔ nonaktif) hanya dilakukan melalui tombol Checkout
                // agar semua logika bisnis (update kamar, reservasi, keuangan) berjalan dengan benar.
                // Status dipertahankan dari nilai yang ada di database.

                $tanggalMasuk = \Illuminate\Support\Carbon::parse($request->input('tanggal_masuk'));
                $tipeSewa = $request->input('tipe_sewa');
                $durasi = intval($request->input('durasi'));
                if ($tipeSewa === 'harian') {
                    $tanggalKeluarSeharusnya = $tanggalMasuk->copy()->addDays($durasi)->toDateString();
                } elseif ($tipeSewa === 'mingguan') {
                    $tanggalKeluarSeharusnya = $tanggalMasuk->copy()->addWeeks($durasi)->toDateString();
                } else {
                    $tanggalKeluarSeharusnya = $tanggalMasuk->copy()->addMonths($durasi)->toDateString();
                }

                // Update Penyewa — status dan tanggal_keluar TIDAK diubah dari sini
                $penyewa->update([
                    'kamar_id'                  => $newKamarId,
                    'harga_sewa'                => $request->input('harga_sewa'),
                    'nik'                       => $request->input('nik'),
                    'tanggal_masuk'             => $request->input('tanggal_masuk'),
                    'tanggal_keluar_seharusnya' => $tanggalKeluarSeharusnya,
                    'nama_wali'                 => $request->input('nama_wali'),
                    'no_wali'                   => $request->input('no_wali'),
                    'tipe_sewa'                 => $request->input('tipe_sewa'),
                    'durasi'                    => $request->input('durasi'),
                    'deposit'                   => $request->input('deposit'),
                    'catatan'                   => $request->input('catatan'),
                ]);
            });


            return redirect()->route('admin.penyewa.index')->with('success', 'Data penyewa berhasil diperbarui.');
        } catch (\Exception $e) {
            \Illuminate\Support\Facades\Log::error('Gagal memperbarui data penyewa: ' . $e->getMessage(), [
                'penyewa_id' => $penyewa->id,
                'request' => $request->all(),
                'trace' => $e->getTraceAsString(),
            ]);

            $message = $e instanceof \Illuminate\Database\QueryException
                ? 'Terjadi kesalahan sistem database. Kemungkinan terdapat duplikasi data atau kesalahan format data internal.'
                : $e->getMessage();

            return back()->withInput()->with('error', 'Gagal memperbarui data penyewa: ' . $message);
        }
    }
```
- Arti: Menghitung ulang `tanggal_keluar_seharusnya` dari `tanggal_masuk` ditambah `durasi` sesuai `tipe_sewa` (`harian`, `mingguan`, atau default bulanan), lalu memperbarui 11 field pada model `Penyewa` dengan sengaja mengecualikan kolom `status` dan `tanggal_keluar`. Jika ada error di dalam transaksi, seluruh perubahan (termasuk status kamar dan user) di-rollback, dicatat di log, dan pesan ramah dikembalikan ke form.
- Fungsi: Menjaga agar admin tidak bisa membypass prosedur checkout (pelunasan tunggakan, penyelesaian deposit, pencatatan pengeluaran) lewat form edit biasa.
- Kegunaan: Memastikan masa kontrak terhitung ulang otomatis ketika admin merevisi tanggal masuk, tipe sewa, atau durasi penghuni.
- Manfaat & Dampak: Pemakaian `$tanggalMasuk->copy()` mencegah mutasi pada objek Carbon asli bila sewaktu-waktu dipakai ulang di baris lain.

#### Baris 276-319: Method destroy dengan proteksi tagihan belum lunas dan suffix unique constraint
```php
    /**
     * Remove the specified resource from storage.
     */
    public function destroy(Penyewa $penyewa): RedirectResponse
    {
        if ($penyewa->tagihan()->where('status', '!=', 'lunas')->exists()) {
            return back()->with('error', 'Penyewa tidak dapat dihapus karena memiliki riwayat tagihan.');
        }

        try {
            DB::transaction(function () use ($penyewa) {
                $user = $penyewa->user;
                $timestamp = time();
                
                // Hapus log notifikasi terlebih dahulu agar tidak melanggar foreign key constraint
                \App\Models\LogNotifikasi::where('penyewa_id', $penyewa->id)->delete();

                // Ubah NIK untuk membebaskan unique constraint sebelum di-soft-delete
                $penyewa->update([
                    'nik' => $penyewa->nik . '_deleted_' . $timestamp,
                ]);
                $penyewa->delete();

                if ($user) {
                    // Ubah email, no_hp, & NIK untuk membebaskan unique constraint sebelum di-soft-delete
                    $user->update([
                        'email' => $user->email . '_deleted_' . $timestamp,
                        'no_hp' => $user->no_hp . '_deleted_' . $timestamp,
                        'nik' => $user->nik ? $user->nik . '_deleted_' . $timestamp : null,
                    ]);
                    $user->delete();
                }
            });

            return redirect()->route('admin.penyewa.index')->with('success', 'Penyewa berhasil dihapus.');
        } catch (\Exception $e) {
            \Illuminate\Support\Facades\Log::error('Gagal menghapus penyewa: ' . $e->getMessage(), [
                'penyewa_id' => $penyewa->id,
                'trace' => $e->getTraceAsString(),
            ]);

            return back()->with('error', 'Gagal menghapus penyewa: Terjadi kesalahan sistem saat menghapus data.');
        }
    }
```
- Arti: Mencegah penghapusan jika penyewa masih punya tagihan yang statusnya belum `'lunas'`. Jika seluruh tagihan sudah lunas (atau belum ada), transaksi DB menghapus baris `LogNotifikasi` milik penyewa, menempelkan suffix `_deleted_{timestamp}` pada `nik` penyewa lalu men-soft-delete `Penyewa`, kemudian melakukan hal yang sama pada `email`, `no_hp`, dan `nik` milik `User` sebelum men-soft-delete `User`.
- Fungsi: Membebaskan indeks unik di tabel `penyewa` dan `users` agar orang dengan NIK, email, atau nomor HP yang sama dapat didaftarkan ulang tanpa menabrak baris arsip soft-delete.
- Kegunaan: Mengarsipkan data penyewa lama dan menonaktifkan akses login akun terkait secara atomik.
- Manfaat & Dampak: Penggunaan satu variabel `$timestamp` memastikan penanda penghapusan antara `Penyewa` dan `User` seragam. Perlu diperhatikan bahwa method ini tidak mengecek apakah `$penyewa->status === 'aktif'` dan tidak mengosongkan status `Kamar` ke `tersedia`; jika admin menghapus penyewa yang masih berstatus aktif tanpa checkout lebih dulu, kamar terkait bisa tertinggal berstatus `terisi`.

#### Baris 321-388: Method restore untuk memulihkan penyewa beserta akun user tanpa bentrok kunci unik
```php
    /**
     * Restore the specified resource from storage.
     */
    public function restore(int $id): RedirectResponse
    {
        $penyewa = Penyewa::onlyTrashed()->findOrFail($id);
        
        $nik = $penyewa->nik;
        $originalNik = $nik;
        if (str_contains($nik, '_deleted_')) {
            $parts = explode('_deleted_', $nik);
            $originalNik = $parts[0];
        }
        
        // Check NIK collision
        if (Penyewa::where('nik', $originalNik)->exists()) {
            return back()->with('error', 'Gagal memulihkan penyewa. NIK ' . $originalNik . ' sudah digunakan oleh penyewa aktif lain.');
        }
        $penyewa->nik = $originalNik;

        try {
            DB::transaction(function () use ($penyewa) {
                $user = User::onlyTrashed()->find($penyewa->user_id);
                if ($user) {
                    $email = $user->email;
                    $originalEmail = $email;
                    if (str_contains($email, '_deleted_')) {
                        $parts = explode('_deleted_', $email);
                        $originalEmail = $parts[0];
                    }
                    if (User::where('email', $originalEmail)->exists()) {
                        throw new \Exception('Email ' . $originalEmail . ' sudah digunakan oleh pengguna aktif lain.');
                    }
                    $user->email = $originalEmail;
                    
                    $noHp = $user->no_hp;
                    $originalNoHp = $noHp;
                    if (str_contains($noHp, '_deleted_')) {
                        $parts = explode('_deleted_', $noHp);
                        $originalNoHp = $parts[0];
                    }
                    if (User::where('no_hp', $originalNoHp)->exists()) {
                        throw new \Exception('Nomor HP ' . $originalNoHp . ' sudah digunakan oleh pengguna aktif lain.');
                    }
                    $user->no_hp = $originalNoHp;

                    $userNik = $user->nik;
                    $originalUserNik = $userNik;
                    if ($userNik && str_contains($userNik, '_deleted_')) {
                        $parts = explode('_deleted_', $userNik);
                        $originalUserNik = $parts[0];
                    }
                    if ($originalUserNik && User::where('nik', $originalUserNik)->exists()) {
                        throw new \Exception('NIK ' . $originalUserNik . ' sudah digunakan oleh pengguna aktif lain.');
                    }
                    $user->nik = $originalUserNik;
                    
                    $user->restore();
                }
                
                $penyewa->restore();
            });
        } catch (\Exception $e) {
            return back()->with('error', 'Gagal memulihkan penyewa: ' . $e->getMessage());
        }

        return redirect()->route('admin.penyewa.index')->with('success', 'Penyewa berhasil dipulihkan.');
    }
```
- Arti: Mencari penyewa terhapus (`onlyTrashed()->findOrFail($id)`), memulihkan NIK asli sebelum `_deleted_` dan mengecek tabrakan di tabel `penyewa`. Lalu di dalam `DB::transaction`, mencari akun `User` terhapus yang terhubung, mengembalikan `email`, `no_hp`, dan `nik` asli sambil mengecek masing-masing terhadap potensi bentrok dengan pengguna aktif, kemudian memanggil `$user->restore()` dan `$penyewa->restore()`.
- Fungsi: Memastikan pemulihan `User` dan `Penyewa` selalu sepasang dan atomik; jika salah satu atribut (`email`, `no_hp`, atau `nik`) sudah terpakai akun aktif lain, transaksi di-rollback utuh dengan pesan penolakan yang spesifik.
- Kegunaan: Mengembalikan data penyewa yang tidak sengaja dihapus agar riwayat maupun akses portalnya pulih kembali.
- Manfaat & Dampak: Pengecekan eksplisit pada empat kolom unik mencegah crash SQL 500 sekaligus memberi tahu admin tepat kolom mana yang bentrok.

#### Baris 390-400: Method checkoutForm untuk menampilkan formulir checkout
```php
    /**
     * Menampilkan form checkout penyewa.
     */
    public function checkoutForm(Penyewa $penyewa): View
    {
        if ($penyewa->status !== 'aktif') {
            return redirect()->route('admin.penyewa.index')->with('error', 'Hanya penyewa aktif yang dapat di-checkout.');
        }

        return view('admin.penyewa.checkout', compact('penyewa'));
    }
```
- Arti: Memastikan hanya penyewa berstatus `'aktif'` yang bisa membuka halaman checkout `admin.penyewa.checkout`; bila tidak aktif, diarahkan kembali ke indeks dengan pesan error.
- Fungsi: Menyediakan halaman inspeksi kamar, input kerusakan (bila ada), nota perbaikan, serta ringkasan perhitungan sisa pengembalian deposit.
- Kegunaan: Menjadi tahap verifikasi visual admin sebelum mengeksekusi penutupan kontrak penghuni.
- Manfaat & Dampak: Perhatikan deklarasi return type `: View` pada baris 393 sementara baris 396 mengembalikan `RedirectResponse` (`redirect()->route(...)`). Di PHP 8, jika penyewa nonaktif mengakses URL ini, PHP akan melempar `TypeError` alih-alih menjalankan redirect karena return type seharusnya `View|RedirectResponse`.

#### Baris 402-460: Method processCheckout bagian validasi finansial, sanitasi rupiah, dan validasi kerusakan
```php
    /**
     * Memproses data checkout penyewa dengan validasi potongan deposit dan pencatatan keuangan.
     */
    public function processCheckout(Request $request, Penyewa $penyewa): RedirectResponse
    {
        if ($penyewa->status !== 'aktif') {
            return redirect()->route('admin.penyewa.index')->with('error', 'Hanya penyewa aktif yang dapat di-checkout.');
        }

        // VALIDASI STRICT FINANSIAL: Cegah checkout jika masih ada tagihan pending/terlambat
        $unpaidBillsCount = $penyewa->tagihan()->whereIn('status', ['pending', 'terlambat'])->count();
        if ($unpaidBillsCount > 0) {
            return redirect()->route('admin.penyewa.index')
                ->with('error', 'Penyewa tidak dapat di-checkout karena masih memiliki ' . $unpaidBillsCount . ' tagihan yang belum lunas. Selesaikan semua pembayaran terlebih dahulu.');
        }

        if ($request->has('nominal_potongan')) {
            $request->merge([
                'nominal_potongan' => $this->sanitizeCurrency($request->input('nominal_potongan')),
            ]);
        }

        $request->validate([
            'apakah_ada_kerusakan' => ['required', 'boolean'],
            'nominal_potongan' => [
                'required_if:apakah_ada_kerusakan,1',
                'nullable',
                'numeric',
                'min:0',
                function ($attribute, $value, $fail) use ($penyewa) {
                    if ($value > $penyewa->deposit) {
                        $fail('Nominal potongan perbaikan tidak boleh melebihi jaminan deposit awal penyewa (Rp ' . number_format($penyewa->deposit, 0, ',', '.') . ').');
                    }
                }
            ],
            'bukti_nota' => [
                'required_if:apakah_ada_kerusakan,1',
                'nullable',
                'image',
                'mimes:jpg,jpeg,png',
                'max:2048'
            ],
            'keterangan' => [
                'required_if:apakah_ada_kerusakan,1',
                'nullable',
                'string',
                'max:500'
            ],
        ], [
            'nominal_potongan.required_if' => 'Nominal potongan wajib diisi jika ada kerusakan.',
            'nominal_potongan.numeric' => 'Nominal potongan harus berupa angka.',
            'nominal_potongan.min' => 'Nominal potongan tidak boleh kurang dari 0.',
            'bukti_nota.required_if' => 'Unggahan berkas bukti nota wajib dilampirkan jika ada kerusakan.',
            'bukti_nota.image' => 'Bukti nota harus berupa berkas gambar.',
            'bukti_nota.mimes' => 'Format gambar bukti nota harus berupa jpg, jpeg, atau png.',
            'bukti_nota.max' => 'Ukuran berkas bukti nota maksimal adalah 2MB.',
            'keterangan.required_if' => 'Keterangan detail perbaikan wajib diisi jika ada kerusakan.',
            'keterangan.max' => 'Panjang keterangan maksimal 500 karakter.',
        ]);
```
- Arti: Melakukan tiga lapis pemeriksaan sebelum transaksi: status penyewa harus `aktif`, tidak boleh ada tagihan `pending` atau `terlambat`, lalu menormalisasi format rupiah `nominal_potongan` memakai `sanitizeCurrency()`. Kemudian memvalidasi seluruh field kerusakan secara kondisional (`required_if:apakah_ada_kerusakan,1`), termasuk closure kustom bahwa potongan tidak boleh melebihi saldo `$penyewa->deposit`, serta syarat gambar bukti nota (jpg/jpeg/png maksimal 2MB).
- Fungsi: Menegakkan aturan keuangan ketat agar penyewa tidak bisa keluar sementara tunggakan masih menggantung, serta mewajibkan bukti fisik nota setiap kali deposit dipotong.
- Kegunaan: Menjaga transparansi dan akuntabilitas pengelolaan uang jaminan penghuni kost.
- Manfaat & Dampak: Pembersihan format ribuan (`1.500.000` -> `1500000`) sebelum `$request->validate()` membuat rule `numeric` dan `min:0` bekerja normal meski frontend mengirim string berformat rupiah.

#### Baris 462-524: Method processCheckout bagian transaksi lockForUpdate, pencatatan pengeluaran deposit, dan update status
```php
        try {
            DB::transaction(function () use ($request, $penyewa) {
                // Kunci baris data penyewa untuk mencegah concurrency race condition
                $lockedPenyewa = Penyewa::where('id', $penyewa->id)->lockForUpdate()->firstOrFail();

                if ($lockedPenyewa->status !== 'aktif') {
                    throw new \Exception('Data penyewa sudah tidak aktif atau di-checkout oleh proses lain.');
                }

                $updateData = [
                    'status' => 'nonaktif',
                ];

                $remainingDeposit = (float) $lockedPenyewa->deposit;

                if ($request->input('apakah_ada_kerusakan') == '1') {
                    $nominalPotongan = (float) $request->input('nominal_potongan');
                    $pathNota = null;

                    if ($request->hasFile('bukti_nota')) {
                        $file = $request->file('bukti_nota');
                        $pathNota = $file->store('nota_pengeluaran', 'public');
                    }

                    $remainingDeposit = max(0, $remainingDeposit - $nominalPotongan);

                    \App\Models\Pengeluaran::create([
                        'nama_pengeluaran' => 'Perbaikan Kerusakan Kamar ' . ($lockedPenyewa->kamar->nomor_kamar ?? '-'),
                        'kategori' => 'maintenance',
                        'nominal' => $nominalPotongan,
                        'tanggal_pengeluaran' => now()->toDateString(),
                        'bukti_nota' => $pathNota,
                        'keterangan' => $request->input('keterangan'),
                    ]);
                }

                // Sisa deposit dikembalikan secara fisik dan dicatat dalam arus kas keluar
                if ($remainingDeposit > 0) {
                    \App\Models\Pengeluaran::create([
                        'nama_pengeluaran' => 'Pengembalian Jaminan Deposit Penyewa: ' . ($lockedPenyewa->user->nama ?? '-'),
                        'kategori' => 'operasional',
                        'nominal' => $remainingDeposit,
                        'tanggal_pengeluaran' => now()->toDateString(),
                        'keterangan' => 'Pengembalian sisa uang jaminan sewa (deposit) setelah dipotong biaya perbaikan kerusakan (jika ada).',
                    ]);
                }

                $updateData['deposit'] = 0; // Deposit diselesaikan (0) setelah dikembalikan / dipotong perbaikan

                $lockedPenyewa->update($updateData);
            });

            return redirect()->route('admin.penyewa.index')->with('success', 'Prosedur checkout penyewa berhasil diselesaikan.');
        } catch (\Exception $e) {
            \Illuminate\Support\Facades\Log::error('Gagal memproses checkout penyewa: ' . $e->getMessage(), [
                'penyewa_id' => $penyewa->id,
                'request' => $request->all(),
                'trace' => $e->getTraceAsString(),
            ]);

            return back()->withInput()->with('error', 'Gagal memproses checkout: ' . $e->getMessage());
        }
    }
```
- Arti: Di dalam transaksi database, baris `Penyewa` dikunci dengan `lockForUpdate()` lalu status `'aktif'` diperiksa ulang (double-checked locking) guna mencegah eksekusi ganda bila admin mengklik submit dua kali secara bersamaan. Jika ada kerusakan, berkas `bukti_nota` disimpan ke `nota_pengeluaran` (disk `public`), saldo `$remainingDeposit` dikurangi potongan, dan satu record `Pengeluaran` kategori `maintenance` dicatat. Jika masih ada sisa deposit (`> 0`), dicatat lagi satu record `Pengeluaran` kategori `operasional` untuk pengembalian jaminan. Terakhir, `deposit` di-nol-kan dan `status` diubah ke `'nonaktif'`.
- Fungsi: Mengubah `status` ke `'nonaktif'` turut memicu `PenyewaObserver::updating()` (mengisi `tanggal_keluar` menjadi tanggal hari ini) dan `PenyewaObserver::updated()` (mencatat log `NotifikasiKhusus` event `penyewa_checkout`).
- Kegunaan: Menutup siklus sewa penyewa sambil menyinkronkan catatan kas keluar (biaya perbaikan dan pengembalian deposit) secara otomatis ke laporan keuangan.
- Manfaat & Dampak: Pessimistic lock pada `$lockedPenyewa` mencegah pencatatan ganda pengeluaran pengembalian deposit pada klik bersamaan. Satu hal yang patut dicermati: baik di blok transaksi ini maupun di `PenyewaObserver::updated()`, status `Kamar` milik penyewa tidak diubah kembali ke `'tersedia'` secara otomatis, sehingga kamar tetap perlu diubah statusnya lewat aksi status kamar bila tidak ada proses lain yang menanganinya.

#### Baris 526-550: Method perpanjang untuk perpanjangan kontrak manual harian atau mingguan
```php
    /**
     * Memproses perpanjangan kontrak manual penyewa harian/mingguan.
     */
    public function perpanjang(Request $request, Penyewa $penyewa, \App\Services\BillingService $billingService): RedirectResponse
    {
        $request->validate([
            'durasi_tambahan' => ['required', 'integer', 'min:1'],
            'tipe_sewa' => ['required', 'string', \Illuminate\Validation\Rule::in(['harian', 'mingguan'])],
        ]);

        try {
            $billingService->perpanjangKontrakManual(
                $penyewa,
                (int) $request->input('durasi_tambahan'),
                $request->input('tipe_sewa')
            );

            return redirect()->route('admin.penyewa.index')
                ->with('success', 'Kontrak penyewa berhasil diperpanjang secara manual.');
        } catch (\InvalidArgumentException $e) {
            return back()->with('error', $e->getMessage());
        } catch (\Exception $e) {
            return back()->with('error', 'Gagal memperpanjang kontrak: ' . $e->getMessage());
        }
    }
```
- Arti: Menggunakan method injection Laravel untuk mendapatkan instance `BillingService`, memvalidasi `durasi_tambahan` (integer minimal 1) dan `tipe_sewa` (hanya `harian` atau `mingguan`), lalu memanggil `$billingService->perpanjangKontrakManual()`.
- Fungsi: Memisahkan kesalahan argumen bisnis (`InvalidArgumentException`) dari error umum (`Exception`) agar pesan feedback yang tampil di halaman admin lebih tepat sasaran.
- Kegunaan: Memperpanjang masa tinggal penyewa jangka pendek (harian/mingguan) yang tidak tercover oleh penagihan otomatis bulanan.
- Manfaat & Dampak: Penyuntikan `BillingService` hanya di method ini menghindari instansiasi service yang tidak dipakai pada 13 method lain di controller ini.

#### Baris 552-574: Helper private sanitizeCurrency untuk normalisasi input rupiah
```php
    /**
     * Memformat string rupiah menjadi nilai desimal numerik.
     */
    private function sanitizeCurrency($value): mixed
    {
        if (!is_string($value)) {
            return $value;
        }

        if (preg_match('/^\d+\.\d{1,2}$/', $value)) {
            return (float) $value;
        }

        if (str_contains($value, ',')) {
            $cleaned = str_replace('.', '', $value);
            $cleaned = str_replace(',', '.', $cleaned);
            return is_numeric($cleaned) ? (float) $cleaned : $value;
        }

        $cleaned = str_replace('.', '', $value);
        return is_numeric($cleaned) ? (float) $cleaned : $value;
    }
}
```
- Arti: Mengonversi string mata uang berformat Indonesia maupun internasional ke angka `float`. Jika nilai bukan string, langsung dikembalikan; jika cocok format desimal bertitik seperti `1500.50`, langsung di-cast ke `float`; jika mengandung koma (seperti `1.500.000,50`), titik ribuan dibuang dan koma diubah jadi titik desimal; jika hanya berisi pemisah titik ribuan (seperti `500.000`), titik dibuang seluruhnya.
- Fungsi: Menyiapkan input numerik bersih sebelum masuk ke validator Laravel pada `processCheckout()`.
- Kegunaan: Mengakomodasi berbagai kebiasaan ketik admin saat mengisi nominal potongan kerusakan di form checkout.
- Manfaat & Dampak: Apabila input benar-benar non-numerik (misalnya huruf `"abc"`), helper tetap mengembalikan `$value` asli agar aturan validasi `numeric` di baris 429 menangkapnya dan memunculkan pesan validasi yang tepat.

**Catatan Baris Kritis**
- Baris 393-397: `checkoutForm()` mendeklarasikan return type `: View`, padahal baris 396 mengembalikan `RedirectResponse` ketika `$penyewa->status !== 'aktif'`. Ini akan memicu `TypeError` di PHP 8 saat penyewa nonaktif diarahkan ke URL form checkout; return type seharusnya `View|RedirectResponse`.
- Baris 208-213: Pengurutan ID (`sort($ids)`) sebelum `Kamar::whereIn('id', $ids)->lockForUpdate()` adalah pengaman anti-deadlock saat mutasi pindah kamar paralel; jangan menghapus `sort($ids)` atau mengganti `lockForUpdate()`.
- Baris 465-512: Pengecekan ulang `$lockedPenyewa->status !== 'aktif'` di dalam `lockForUpdate()` mencegah double checkout dan pencatatan pengeluaran deposit ganda. Di sisi lain, transaksi ini tidak mengubah status `Kamar` ke `'tersedia'` (dan `PenyewaObserver` juga hanya mengubah `tanggal_keluar` serta mencatat `NotifikasiKhusus`), sehingga sinkronisasi status kamar pasca-checkout perlu diperhatikan.
- Baris 159, 264, 518: Mencatat `$request->all()` ke log saat terjadi error menyimpan data sensitif (NIK, no HP, email) dalam bentuk teks biasa di file log aplikasi.
- Baris 281-308: `destroy()` tidak memblokir penghapusan penyewa yang masih berstatus `'aktif'` (hanya mengecek tagihan belum lunas) dan tidak membebaskan status `Kamar` terkait ke `'tersedia'`.

---

## `app/Http/Controllers/Admin/ReservasiController.php` (157 baris)

**Konteks File**
Controller ini mengelola daftar dan pemrosesan reservasi calon penghuni pada rute resource terbatas `admin.reservasi.*` (`index`, `show`, `destroy`) ditambah tiga rute aksi khusus: `POST /admin/reservasi/{reservasi}/konfirmasi`, `POST /admin/reservasi/{reservasi}/batal`, dan `POST /admin/reservasi/{id}/restore`. Alur inti transisi dari calon penyewa menjadi penghuni aktif didelegasikan ke `TransisiPenyewaService` dengan aturan urutan row-locking khusus terhadap tabel `kamar`.

### Bedah Per Baris / Blok Kode

#### Baris 1-24: Namespace, daftar impor, dan constructor dependency injection
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Http\Requests\Admin\KonfirmasiReservasiRequest;
use App\Models\Reservasi;
use App\Services\TransisiPenyewaService;
use App\Events\ReservasiDikonfirmasi;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\DB;
use Illuminate\View\View;
use Illuminate\Support\Facades\Auth;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;

class ReservasiController extends Controller
{
    /**
     * Create a new controller instance.
     */
    public function __construct(protected TransisiPenyewaService $transisiPenyewaService)
    {
    }
```
- Arti: Mengimpor Form Request `KonfirmasiReservasiRequest`, model `Reservasi`, `TransisiPenyewaService`, facade `DB` dan `Auth`, serta beberapa kelas pendukung, lalu menyuntikkan `TransisiPenyewaService` melalui constructor property promotion.
- Fungsi: Menyiapkan controller agar bisa langsung memanggil `$this->transisiPenyewaService->transisi(...)` tanpa membuat instance secara manual.
- Kegunaan: Menjadi pusat pengelolaan reservasi masuk dari calon penyewa di panel admin.
- Manfaat & Dampak: Impor `App\Events\ReservasiDikonfirmasi` dan `Illuminate\Support\Carbon` pada baris 9 dan 15 sebenarnya tidak lagi dipanggil di file ini karena keduanya sudah ditangani di dalam `TransisiPenyewaService`.

#### Baris 26-53: Method index untuk pencarian dan paginasi reservasi
```php
    /**
     * Display a listing of reservations.
     */
    public function index(Request $request): View
    {
        $query = Reservasi::withTrashed()
            ->with(['user', 'kamar'])
            ->filterStatus($request->input('status'));

        if ($request->filled('search')) {
            $search = $request->input('search');
            $query->where(function ($q) use ($search) {
                $q->where('order_id', 'like', '%' . $search . '%')
                  ->orWhereHas('user', function ($qu) use ($search) {
                      $qu->withTrashed()->where('nama', 'like', '%' . $search . '%');
                  })
                  ->orWhereHas('kamar', function ($qk) use ($search) {
                      $qk->withTrashed()->where('nomor_kamar', 'like', '%' . $search . '%');
                  });
            });
        }

        $reservasi = $query->latest()
            ->paginate(10)
            ->withQueryString();

        return view('admin.reservasi.index', compact('reservasi'));
    }
```
- Arti: Mengambil daftar `Reservasi` (termasuk soft-deleted lewat `withTrashed()`), eager load `user` dan `kamar`, lalu menyaring berdasarkan `status` lewat local scope `filterStatus()`. Jika admin mengisi kotak pencarian `search`, query mencari kecocokan parsial pada `order_id`, nama `user` (termasuk user terhapus), atau `nomor_kamar` (termasuk kamar terhapus), diurutkan terbaru (`latest()`) dan dipaginasi 10 baris.
- Fungsi: Pemakaian `withTrashed()` di dalam subquery `orWhereHas` memastikan reservasi historis tetap dapat ditemukan lewat pencarian nama atau nomor kamar walaupun akun user atau data kamar terkait sudah di-soft-delete.
- Kegunaan: Memudahkan admin melacak order reservasi berdasarkan kode transaksi Midtrans/order, nama pemesan, atau nomor kamar.
- Manfaat & Dampak: Pembungkusan ketiga kondisi `OR` di dalam closure `where(function ($q) ...)` menjaga agar filter `status` sebelumnya tidak bocor akibat prioritas operator `AND`/`OR` pada SQL.

#### Baris 55-64: Method show untuk detail reservasi dan riwayat obrolan
```php
    /**
     * Display the specified reservation.
     */
    public function show(Reservasi $reservasi): View
    {
        // Load relationships including chat messages
        $reservasi->load(['user', 'kamar', 'chatMessages.sender']);

        return view('admin.reservasi.show', compact('reservasi'));
    }
```
- Arti: Memuat relasi `user`, `kamar`, serta pesan obrolan beserta pengirimnya (`chatMessages.sender`) ke objek `Reservasi` hasil Route Model Binding, lalu merender view `admin.reservasi.show`.
- Fungsi: Menarik seluruh riwayat chat negosiasi atau koordinasi survei dalam satu query eager load tambahan agar tidak memicu N+1 query saat meloop daftar pesan di Blade.
- Kegunaan: Menampilkan halaman detail reservasi, status pembayaran, kotak chat admin-calon penyewa, serta formulir konfirmasi menjadi penyewa aktif.
- Manfaat & Dampak: Semua data percakapan dan rincian kamar langsung tersedia di halaman detail sehingga admin bisa memverifikasi kesepakatan sebelum menekan tombol konfirmasi.

#### Baris 66-94: Method konfirmasi dengan aturan baku urutan lock database
```php
    /**
     * Confirm the specified reservation and transition the user to a tenant.
     */
    public function konfirmasi(KonfirmasiReservasiRequest $request, Reservasi $reservasi): RedirectResponse
    {
        // Pengecekan Status Transaksi
        if (!in_array($reservasi->status, ['dp', 'lunas'])) {
            return redirect()->back()->with('error', 'Status reservasi tidak valid untuk dikonfirmasi.');
        }

        // Bungkus proses ke dalam DB::transaction()
        DB::transaction(function () use ($request, $reservasi) {
            // [ATURAN KAKU LOCK ORDER]: Kunci baris Kamar terlebih dahulu untuk menghindari kebuntuan (circular wait)
            // Hal ini dikarenakan ReservasiService::buatReservasi mengunci kamars dulu baru kemudian reservasis.
            \App\Models\Kamar::where('id', $reservasi->kamar_id)
                ->lockForUpdate()
                ->first();

            // Update catatan_admin
            $reservasi->update([
                'catatan_admin' => $request->catatan_admin,
            ]);

            // Panggil fungsi layanan inti
            $this->transisiPenyewaService->transisi($reservasi, Auth::id(), $request->validated());
        });

        return redirect()->route('admin.reservasi.index')->with('success', 'Reservasi berhasil dikonfirmasi dan penyewa telah aktif.');
    }
```
- Arti: Memvalidasi input tambahan penyewa (NIK, data wali, deposit, catatan admin) lewat `KonfirmasiReservasiRequest`, lalu memastikan status reservasi hanya `'dp'` atau `'lunas'`. Di dalam `DB::transaction`, controller mengunci baris `Kamar` terlebih dahulu dengan `lockForUpdate()`, memperbarui `catatan_admin`, dan memanggil `transisiPenyewaService->transisi()` untuk mengaktifkan penyewa, menandai kamar terisi, dan menyuntikkan tagihan sisa DP atau catatan lunas penuh.
- Fungsi: Menyelaraskan urutan penguncian baris (lock ordering: `kamars` lalu `reservasis`) agar sama persis dengan `ReservasiService::buatReservasi`, sehingga transaksi pemesanan baru dari calon penyewa lain tidak mengalami deadlock circular wait saat admin mengonfirmasi kamar yang sama.
- Kegunaan: Mengubah status calon penghuni yang sudah membayar DP/lunas menjadi penyewa kost aktif secara atomik.
- Manfaat & Dampak: Apabila terjadi error di tengah `transisi()` (misalnya gagal membuat tagihan), pembaruan `catatan_admin` ikut di-rollback karena berada dalam satu blok transaksi (dan `DB::transaction` di dalam `transisi()` otomatis menjadi savepoint bersarang di Laravel). Namun tidak ada blok `try-catch` di controller ini, sehingga exception dari service akan berakhir menjadi error page Laravel alih-alih flash message error jika ada kondisi bisnis gagal.

#### Baris 96-108: Method batal untuk pembatalan reservasi oleh admin
```php
    /**
     * Cancel the specified reservation by admin.
     */
    public function batal(Reservasi $reservasi): RedirectResponse
    {
        if (!in_array($reservasi->status, ['pending', 'dp', 'lunas'])) {
            return redirect()->back()->with('error', 'Status reservasi tidak valid untuk dibatalkan.');
        }

        $reservasi->update(['status' => 'batal']);

        return redirect()->route('admin.reservasi.index')->with('success', 'Reservasi berhasil dibatalkan.');
    }
```
- Arti: Memastikan reservasi masih berstatus `pending`, `dp`, atau `lunas` (bukan yang sudah `dikonfirmasi` atau sudah `batal`), lalu mengubah kolom `status` menjadi `'batal'`.
- Fungsi: Menutup reservasi agar tidak lagi dianggap aktif di kalender maupun dicek sebagai blokir penghapusan kamar.
- Kegunaan: Memungkinkan admin membatalkan pesanan yang batal survei, melewati batas waktu, atau diminta batal oleh calon penyewa.
- Manfaat & Dampak: Guard `in_array` mencegah reservasi yang sudah berstatus `'dikonfirmasi'` (sudah punya record `Penyewa` aktif) dibatalkan sembarangan dari menu reservasi. Pembatalan reservasi berstatus `dp` atau `lunas` di sini hanya mengubah status tanpa merekam pengembalian dana otomatis di tabel `pengeluaran`, jadi refund fisik tetap harus diinput manual bila ada.

#### Baris 110-132: Method destroy dengan percabangan forceDelete dan soft delete
```php
    /**
     * Remove the specified reservation from storage (soft delete).
     */
    public function destroy(Reservasi $reservasi): RedirectResponse
    {
        \Illuminate\Support\Facades\DB::transaction(function () use ($reservasi) {
            if ($reservasi->status === 'batal') {
                // Hapus chat messages secara cascade
                $reservasi->chatMessages()->delete();
                // Hapus permanen dari database
                $reservasi->forceDelete();
            } else {
                if ($reservasi->order_id) {
                    $reservasi->update([
                        'order_id' => $reservasi->order_id . '_deleted_' . time(),
                    ]);
                }
                $reservasi->delete();
            }
        });

        return redirect()->route('admin.reservasi.index')->with('success', 'Reservasi berhasil dihapus.');
    }
```
- Arti: Menjalankan penghapusan di dalam transaksi DB dengan dua perilaku berbeda: bila status reservasi `'batal'`, seluruh `chatMessages` dihapus lalu baris reservasi dihapus permanen (`forceDelete()`); bila status lain, `order_id` (jika ada) diberi akhiran `_deleted_{timestamp}` sebelum dilakukan soft delete (`delete()`).
- Fungsi: Membersihkan tuntas sampah reservasi batal beserta percakapannya agar database tidak membengkak, sekaligus menjaga arsip historis reservasi selain batal tetap bisa dipulihkan tanpa menahan unique constraint `order_id`.
- Kegunaan: Merapikan daftar transaksi reservasi di panel admin.
- Manfaat & Dampak: Karena reservasi berstatus `'batal'` langsung di-`forceDelete()`, penghapusannya tidak bisa dikembalikan lewat `restore()`. Sedangkan untuk status `dp`, `lunas`, atau `dikonfirmasi`, tidak ada guard penolakan di `destroy()`, jadi admin harus hati-hati karena reservasi yang masih berjalan bisa di-soft-delete.

#### Baris 134-157: Method restore untuk memulihkan reservasi soft-deleted
```php
    /**
     * Restore the specified resource from storage.
     */
    public function restore(int $id): RedirectResponse
    {
        $reservasi = Reservasi::onlyTrashed()->findOrFail($id);

        $orderId = $reservasi->order_id;
        $originalOrderId = $orderId;
        if ($orderId && str_contains($orderId, '_deleted_')) {
            $parts = explode('_deleted_', $orderId);
            $originalOrderId = $parts[0];
        }
        
        // Cek tabrakan unik key
        if ($originalOrderId && Reservasi::where('order_id', $originalOrderId)->exists()) {
            return back()->with('error', 'Gagal memulihkan reservasi. Order ID ' . $originalOrderId . ' sudah digunakan.');
        }
        $reservasi->order_id = $originalOrderId;

        $reservasi->restore();
        return redirect()->route('admin.reservasi.index')->with('success', 'Reservasi berhasil dipulihkan.');
    }
}
```
- Arti: Mencari reservasi terhapus dengan `onlyTrashed()->findOrFail($id)`, memotong suffix `_deleted_{timestamp}` dari `order_id` (bila ada), memeriksa apakah `order_id` asli sudah dipakai reservasi aktif lain, lalu memulihkan `order_id` asli dan memanggil `$reservasi->restore()`.
- Fungsi: Membalikkan soft delete secara aman tanpa melanggar indeks unik `order_id`.
- Kegunaan: Mengembalikan arsip reservasi yang tidak sengaja terhapus oleh admin.
- Manfaat & Dampak: Menjaga konsistensi kode order Midtrans asli agar tetap cocok dengan catatan di dashboard payment gateway bila sewaktu-waktu perlu diaudit ulang.

**Catatan Baris Kritis**
- Baris 78-82: Penguncian baris `Kamar` dengan `lockForUpdate()` sebelum memperbarui `Reservasi` adalah urutan baku anti-deadlock dengan `ReservasiService::buatReservasi`; jangan memindahkan pemanggilan `Kamar::lockForUpdate()` ke bawah `$reservasi->update(...)`.
- Baris 72-91: Di dalam transaksi `konfirmasi()`, baris `$reservasi` sendiri tidak di-reload dengan `lockForUpdate()`, sehingga jika dua admin mengklik konfirmasi bersamaan, keamanan anti-duplikasi sepenuhnya bertumpu pada idempotency check di `TransisiPenyewaService` dan lock baris `Kamar` di awal transaksi.
- Baris 116-120: Penghapusan reservasi berstatus `'batal'` langsung mengeksekusi `forceDelete()` secara permanen beserta seluruh riwayat `chatMessages()` tanpa bisa dipulihkan kembali.

---

## `app/Http/Controllers/Admin/TagihanController.php` (91 baris)

**Konteks File**
Controller ini mengatur pemantauan tagihan sewa, verifikasi pembayaran tunai manual oleh admin, serta tampilan cetak nota pembayaran pada rute `admin.tagihan.index`, `admin.tagihan.show`, `POST /admin/tagihan/{tagihan}/konfirmasi-cash` (`admin.tagihan.konfirmasiCash`), dan `GET /admin/nota/{pembayaran}/cetak` (`admin.nota.cetak`). Logika filter paginasi dan pencatatan pembayaran tunai didelegasikan ke `TagihanService`.

### Bedah Per Baris / Blok Kode

#### Baris 1-20: Namespace, daftar impor, dan constructor dependency injection
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Tagihan;
use App\Models\Pembayaran;
use App\Models\Setting;
use App\Http\Requests\KonfirmasiCashRequest;
use App\Services\TagihanService;
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;
use Illuminate\Http\Request;
use Throwable;

class TagihanController extends Controller
{
    public function __construct(
        protected TagihanService $tagihanService
    ) {}
```
- Arti: Mengimpor model `Tagihan`, `Pembayaran`, `Setting`, Form Request `KonfirmasiCashRequest`, service `TagihanService`, tipe respons, dan `Throwable`, lalu menyuntikkan `TagihanService` melalui constructor property promotion.
- Fungsi: Menyiapkan dependensi agar controller tetap ramping sementara aturan bisnis pembayaran tunai tersentral di service.
- Kegunaan: Mendukung operasi penagihan dan penerbitan kuitansi dari sisi admin.
- Manfaat & Dampak: Menggunakan `Throwable` (bukan hanya `\Exception`) pada penanganan error memungkinkan penangkapan baik `Exception` maupun `Error` tingkat PHP saat konfirmasi pembayaran gagal.

#### Baris 22-40: Method index dan show tagihan
```php
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): View
    {
        $tagihan = $this->tagihanService->getFilteredPaginatedTagihan($request->all());

        return view('admin.tagihan.index', compact('tagihan'));
    }

    /**
     * Display the specified resource.
     */
    public function show(Tagihan $tagihan): View
    {
        $tagihan->load(['penyewa.user', 'penyewa.kamar', 'pembayaran.dikonfirmasiOleh']);
        
        return view('admin.tagihan.show', compact('tagihan'));
    }
```
- Arti: `index()` meneruskan seluruh parameter query string ke `tagihanService->getFilteredPaginatedTagihan()` lalu merender daftar tagihan. `show()` melakukan eager loading relasi penyewa, user, kamar, dan riwayat pembayaran beserta admin yang mengonfirmasinya (`pembayaran.dikonfirmasiOleh`), lalu menampilkan halaman detail tagihan.
- Fungsi: Mengurangi query berulang di template Blade saat menampilkan siapa penghuni, kamar nomor berapa, dan admin mana yang pernah memvalidasi pembayaran tunai.
- Kegunaan: Membantu admin memantau tagihan berjalan, tunggakan, dan bukti transaksi pembayaran Midtrans maupun tunai.
- Manfaat & Dampak: Pemisahan logika filter ke `TagihanService` mempermudah pengujian query pencarian tagihan secara terisolasi.

#### Baris 42-65: Method konfirmasiCash untuk pelunasan tunai manual
```php
    /**
     * Konfirmasi pembayaran cash secara manual oleh admin.
     */
    public function konfirmasiCash(KonfirmasiCashRequest $request, Tagihan $tagihan): RedirectResponse
    {
        if (! $tagihan->canBeConfirmedManually()) {
            return back()->with('error', 'Tagihan sudah lunas atau tidak valid.');
        }

        try {
            $this->tagihanService->confirmCashPayment(
                tagihan: $tagihan,
                adminId: (int) auth()->id(),
                catatan: $request->input('catatan')
            );

            return redirect()
                ->route('admin.tagihan.show', $tagihan)
                ->with('success', 'Pembayaran cash dikonfirmasi.');
        } catch (Throwable $e) {
            report($e);
            return back()->with('error', 'Gagal mengonfirmasi pembayaran: ' . $e->getMessage());
        }
    }
```
- Arti: Memvalidasi form lewat `KonfirmasiCashRequest`, memeriksa guard domain `$tagihan->canBeConfirmedManually()`, lalu memanggil `tagihanService->confirmCashPayment()` memakai named arguments PHP 8 (`tagihan:`, `adminId:`, `catatan:`). Jika terjadi error, exception dilaporkan ke log handler melalui `report($e)` dan admin dikembalikan ke halaman sebelumnya dengan pesan gagal.
- Fungsi: Membuat baris `Pembayaran` bertipe `cash`, mengubah status `Tagihan` menjadi `lunas`, mencatat ID admin yang memverifikasi, dan menembakkan event `PembayaranCashDikonfirmasi` di dalam transaksi DB milik `TagihanService`.
- Kegunaan: Menangani penyewa yang membayar sewa langsung secara tunai atau transfer manual di luar snap Midtrans.
- Manfaat & Dampak: Named arguments membuat urutan parameter sangat terbaca dan aman dari salah posisi argumen. Guard `canBeConfirmedManually()` mencegah tagihan yang sudah lunas dikonfirmasi ulang dua kali, meski untuk ketahanan penuh terhadap klik ganda bersamaan, penguncian baris (`lockForUpdate`) idealnya tetap dijaga di level transaksi service.

#### Baris 67-91: Method cetakNota untuk tampilan kuitansi client-side PDF
```php
    /**
     * Tampilkan halaman cetak nota pembayaran (client-side PDF rendering).
     * PDF di-generate di browser admin menggunakan html2pdf.js — zero server load.
     */
    public function cetakNota(Pembayaran $pembayaran): View
    {
        if (!$pembayaran->tagihan) {
            abort(404, 'Data tagihan untuk pembayaran ini tidak ditemukan.');
        }

        $pembayaran->load(['tagihan.penyewa.user', 'tagihan.penyewa.kamar']);
        $tagihan  = $pembayaran->tagihan;
        $penyewa  = $tagihan->penyewa;

        $nominalDeposit  = $tagihan->nominal_total - $tagihan->nominal_pokok - $tagihan->nominal_denda;
        $appName         = Setting::get('logo_text', 'Asri Boarding House');
        $contactAddress  = Setting::get('contact_address');
        $contactWhatsapp = Setting::get('contact_whatsapp');

        return view('nota.cetak', compact(
            'pembayaran', 'tagihan', 'penyewa',
            'nominalDeposit', 'appName', 'contactAddress', 'contactWhatsapp'
        ));
    }
}
```
- Arti: Menerima instance `Pembayaran` melalui Route Model Binding, memeriksa ketersediaan relasi `tagihan` (melempar 404 jika yatim/hilang), melakukan eager load `tagihan.penyewa.user` dan `tagihan.penyewa.kamar`, menghitung selisih `$nominalDeposit` dari total dikurangi pokok dan denda, mengambil identitas bisnis dari `Setting`, lalu merender view bersama `nota.cetak`.
- Fungsi: Menyediakan halaman HTML siap cetak yang dapat langsung dikonversi menjadi PDF di sisi browser lewat `html2pdf.js` tanpa memakan CPU dan RAM server seperti Dompdf.
- Kegunaan: Menerbitkan bukti kuitansi resmi pembayaran sewa untuk diberikan atau dikirim ke penghuni.
- Manfaat & Dampak: Pemakaian satu template bersama `nota.cetak` (juga dipakai di portal penyewa) memastikan tata letak kuitansi konsisten. Perhatikan rumus `$nominalDeposit = $tagihan->nominal_total - $tagihan->nominal_pokok - $tagihan->nominal_denda`: angka ini mengasumsikan segala selisih positif di luar pokok dan denda pada tagihan awal adalah komponen deposit; jika sewaktu-waktu ada diskon atau potongan sehingga total lebih kecil dari pokok, nilai ini bisa menjadi negatif.

**Catatan Baris Kritis**
- Baris 47-56: Pemeriksaan `$tagihan->canBeConfirmedManually()` dilakukan di luar transaksi sebelum memanggil `TagihanService::confirmCashPayment()`, dan di dalam `TagihanService::confirmCashPayment()` sendiri belum ada `lockForUpdate()` pada baris `Tagihan`; dua permintaan POST bersamaan untuk tagihan yang sama berpotensi menghasilkan dua baris `Pembayaran` cash.
- Baris 81: Kalkulasi `$nominalDeposit` memakai pengurangan langsung `nominal_total - nominal_pokok - nominal_denda` tanpa `max(0, ...)` sehingga bergantung penuh pada asumsi tidak ada komponen diskon pada `nominal_total`.

---

## `app/Http/Controllers/Admin/PengeluaranController.php` (237 baris)

**Konteks File**
Controller ini mengelola pencatatan biaya operasional dan perawatan kost melalui resource route penuh `admin.pengeluaran.*` ditambah rute `GET /admin/pengeluaran/export-pdf` (`admin.pengeluaran.exportPdf`) dan `GET /admin/pengeluaran/export-excel` (`admin.pengeluaran.exportExcel`). Selain mencatat pengeluaran manual admin, tabel `pengeluaran` juga menerima catatan otomatis dari proses checkout penyewa (potongan perbaikan dan pengembalian sisa deposit) serta menjadi sisi arus kas keluar pada `LaporanController`.

### Bedah Per Baris / Blok Kode

#### Baris 1-15: Namespace, impor dependensi, dan deklarasi kelas
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Pengeluaran;
use App\Http\Requests\Admin\StorePengeluaranRequest;
use App\Http\Requests\Admin\UpdatePengeluaranRequest;
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Storage;
use Illuminate\View\View;

class PengeluaranController extends Controller
{
```
- Arti: Mengimpor model `Pengeluaran`, Form Request `StorePengeluaranRequest` dan `UpdatePengeluaranRequest`, kelas HTTP/View, serta facade `Storage` untuk manajemen unggahan foto bukti nota.
- Fungsi: Mempersiapkan seluruh perangkat CRUD dan pengelolaan berkas nota pengeluaran.
- Kegunaan: Menopang pencatatan kas keluar kost seperti tagihan listrik, air, perbaikan kamar, maupun gaji penjaga.
- Manfaat & Dampak: Tidak seperti `PenyewaController` dan `LaporanController` yang menyuntikkan `PdfGeneratorInterface`, controller ini langsung menginstansiasi `\Dompdf\Dompdf` di dalam `exportPdf()`.

#### Baris 16-43: Helper private getFilteredQuery untuk penyaringan pengeluaran terpusat
```php
    /**
     * Get filtered query for Pengeluaran.
     */
    private function getFilteredQuery(Request $request)
    {
        $query = Pengeluaran::query();

        if ($request->filled('search')) {
            $query->where(function ($q) use ($request) {
                $q->where('nama_pengeluaran', 'like', '%' . $request->search . '%')
                  ->orWhere('keterangan', 'like', '%' . $request->search . '%');
            });
        }

        if ($request->filled('kategori')) {
            $query->where('kategori', $request->kategori);
        }

        if ($request->filled('tanggal_mulai')) {
            $query->whereDate('tanggal_pengeluaran', '>=', $request->tanggal_mulai);
        }

        if ($request->filled('tanggal_selesai')) {
            $query->whereDate('tanggal_pengeluaran', '<=', $request->tanggal_selesai);
        }

        return $query;
    }
```
- Arti: Membangun Eloquent query builder dengan empat filter opsional: pencarian teks pada `nama_pengeluaran` atau `keterangan`, kecocokan persis `kategori`, batas bawah `tanggal_mulai`, dan batas atas `tanggal_selesai`.
- Fungsi: Menjadi satu sumber kebenaran filter yang dipakai ulang oleh `index()`, `exportPdf()`, dan `exportExcel()`.
- Kegunaan: Memungkinkan admin memfilter pengeluaran tertentu (misalnya khusus kategori `maintenance` bulan ini) lalu langsung mengekspor persis subset data yang sedang tampil.
- Manfaat & Dampak: Menggunakan `whereDate` menjaga perbandingan tanggal tetap akurat walau kolom menyimpan bagian waktu.

#### Baris 45-56: Method index untuk menampilkan daftar pengeluaran terpaginasi
```php
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): View
    {
        $pengeluaran = $this->getFilteredQuery($request)
                            ->orderBy('tanggal_pengeluaran', 'desc')
                            ->paginate(10)
                            ->withQueryString();

        return view('admin.pengeluaran.index', compact('pengeluaran'));
    }
```
- Arti: Memanggil `getFilteredQuery($request)`, mengurutkan berdasarkan `tanggal_pengeluaran` terbaru ke terlama, memaginasi 10 data per halaman sambil mempertahankan parameter filter di tautan halaman, lalu merender `admin.pengeluaran.index`.
- Fungsi: Menyajikan tabel riwayat pengeluaran yang rapi dan mudah ditelusuri per periode.
- Kegunaan: Tampilan operasional harian admin untuk memeriksa biaya-biaya terbaru yang sudah tercatat.
- Manfaat & Dampak: Pengurutan descending pada `tanggal_pengeluaran` (bukan hanya `created_at`) memastikan catatan backdate tetap muncul sesuai kronologi tanggal nota sebenarnya.

#### Baris 58-103: Method exportPdf untuk merender laporan pengeluaran langsung dengan Dompdf
```php
    /**
     * Export pengeluaran to PDF.
     */
    public function exportPdf(Request $request): \Symfony\Component\HttpFoundation\StreamedResponse
    {
        $search = $request->search;
        $kategori = $request->kategori;
        $tanggal_mulai = $request->tanggal_mulai;
        $tanggal_selesai = $request->tanggal_selesai;

        $pengeluaran = $this->getFilteredQuery($request)
                            ->orderBy('tanggal_pengeluaran', 'desc')
                            ->get();

        // Hitung total pengeluaran
        $totalPengeluaran = $pengeluaran->sum('nominal');

        // Susun teks filter secara server-side
        $filterKategori = $kategori ? ucfirst($kategori) : 'Semua Kategori';
        $filterTanggal = 'Semua Periode';
        if ($tanggal_mulai && $tanggal_selesai) {
            $filterTanggal = \Carbon\Carbon::parse($tanggal_mulai)->translatedFormat('d M Y') . ' s.d. ' . \Carbon\Carbon::parse($tanggal_selesai)->translatedFormat('d M Y');
        } elseif ($tanggal_mulai) {
            $filterTanggal = 'Mulai ' . \Carbon\Carbon::parse($tanggal_mulai)->translatedFormat('d M Y');
        } elseif ($tanggal_selesai) {
            $filterTanggal = 'S.d. ' . \Carbon\Carbon::parse($tanggal_selesai)->translatedFormat('d M Y');
        }

        $appName = \App\Models\Setting::get('logo_text', 'Asri Boarding House');

        $html = view('pdf.laporan-pengeluaran', compact(
            'pengeluaran', 'search', 'filterKategori', 'filterTanggal', 'totalPengeluaran', 'appName'
        ))->render();

        $dompdf = new \Dompdf\Dompdf();
        $dompdf->loadHtml($html);
        $dompdf->setPaper('A4', 'landscape');
        $dompdf->render();

        return response()->streamDownload(function () use ($dompdf) {
            echo $dompdf->output();
        }, 'laporan-pengeluaran.pdf', [
            'Content-Type' => 'application/pdf',
            'Content-Disposition' => 'attachment; filename="laporan-pengeluaran.pdf"',
        ]);
    }
```
- Arti: Mengambil seluruh pengeluaran sesuai filter, menjumlahkan total `nominal`, memformat label filter kategori dan rentang tanggal lokal via `Carbon::translatedFormat('d M Y')`, merender template Blade `pdf.laporan-pengeluaran` menjadi string HTML, mengonversinya memakai instance `\Dompdf\Dompdf` berorientasi A4 landscape, lalu mengirimnya sebagai unduhan `laporan-pengeluaran.pdf`.
- Fungsi: Menyusun dokumen cetak resmi pengeluaran lengkap dengan header metadata filter sehingga jelas periode mana yang sedang dicetak.
- Kegunaan: Memenuhi kebutuhan pelaporan biaya operasional dan perawatan kepada pemilik kost.
- Manfaat & Dampak: Ada dua catatan teknis di sini: pertama, `\Carbon\Carbon::parse($tanggal_mulai)` tidak dibungkus `try-catch`, sehingga parameter query string tanggal yang tidak valid akan memicu exception 500; kedua, instansiasi `new \Dompdf\Dompdf()` secara langsung tidak memakai abstraksi `PdfGeneratorInterface` (berbeda dengan `PenyewaController` dan `LaporanController`), sehingga opsi konfigurasi standar seperti `isRemoteEnabled` atau font default pada wrapper service tidak otomatis terpasang di sini.

#### Baris 105-152: Method exportExcel untuk mengunduh laporan pengeluaran format CSV
```php
    /**
     * Export pengeluaran to Excel (CSV).
     */
    public function exportExcel(Request $request): \Symfony\Component\HttpFoundation\StreamedResponse
    {
        $pengeluaran = $this->getFilteredQuery($request)
                            ->orderBy('tanggal_pengeluaran', 'desc')
                            ->get();

        return response()->streamDownload(function () use ($pengeluaran, $request) {
            // Add UTF-8 BOM
            echo "\xEF\xBB\xBF";

            $handle = fopen('php://output', 'w');

            // Header & Metadata
            fputcsv($handle, ["LAPORAN PENGELUARAN OPERASIONAL KOST"]);
            fputcsv($handle, ["Tanggal Cetak", now()->format('d-m-Y H:i:s')]);
            fputcsv($handle, ["Filter - Kata Kunci", $request->search ?: 'Semua']);
            fputcsv($handle, ["Filter - Kategori", $request->kategori ? ucfirst(strtolower($request->kategori)) : 'Semua']);
            fputcsv($handle, ["Filter - Periode", ($request->tanggal_mulai ?: 'Awal') . ' s/d ' . ($request->tanggal_selesai ?: 'Akhir')]);
            fputcsv($handle, []);

            // Header Row
            fputcsv($handle, ["ID", "Tanggal", "Nama Pengeluaran", "Kategori", "Nominal (Rp)", "Keterangan"]);

            // Data Rows
            foreach ($pengeluaran as $p) {
                fputcsv($handle, [
                    $p->id,
                    $p->tanggal_pengeluaran ? $p->tanggal_pengeluaran->format('Y-m-d') : '-',
                    $p->nama_pengeluaran ?? '-',
                    strtoupper($p->kategori ?? ''),
                    (int) ($p->nominal ?? 0),
                    $p->keterangan ?: '-'
                ]);
            }

            // Summary Row
            fputcsv($handle, []);
            fputcsv($handle, ["Total Pengeluaran", "", "", "", (int) ($pengeluaran->sum('nominal') ?? 0), ""]);

            fclose($handle);
        }, 'laporan-pengeluaran.csv', [
            'Content-Type' => 'text/csv; charset=utf-8',
            'Content-Disposition' => 'attachment; filename="laporan-pengeluaran.csv"',
        ]);
    }
```
- Arti: Menarik seluruh data pengeluaran terfilter, membuka respons streaming CSV berawalan UTF-8 BOM (`\xEF\xBB\xBF`), menuliskan blok metadata filter, 6 header kolom, baris-baris data (dengan kategori huruf besar dan nominal integer mentah tanpa pemisah titik), serta baris total di bagian paling bawah.
- Fungsi: Menghasilkan file `.csv` yang langsung siap dibuka dan diolah rumusnya di Microsoft Excel atau Google Sheets.
- Kegunaan: Mempermudah rekonsiliasi pembukuan pengeluaran oleh admin atau bendahara kost.
- Manfaat & Dampak: Menulis nominal sebagai integer murni `(int)` membuat Excel otomatis mengenalinya sebagai tipe angka agar langsung bisa dijumlahkan ulang tanpa harus membersihkan teks `"Rp"`.

#### Baris 154-179: Method create dan store pencatatan pengeluaran baru
```php
    /**
     * Show the form for creating a new resource.
     */
    public function create(): View
    {
        return view('admin.pengeluaran.create');
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(StorePengeluaranRequest $request): RedirectResponse
    {
        $data = $request->validated();

        if ($request->hasFile('bukti_nota')) {
            $file = $request->file('bukti_nota');
            $path = $file->store('nota_pengeluaran', 'public');
            $data['bukti_nota'] = $path;
        }

        Pengeluaran::create($data);

        return redirect()->route('admin.pengeluaran.index')
            ->with('success', 'Pencatatan pengeluaran berhasil ditambahkan.');
    }
```
- Arti: `create()` membuka formulir tambah pengeluaran. `store()` menerima data tervalidasi dari `StorePengeluaranRequest`, menyimpan berkas `bukti_nota` (jika diunggah) ke folder `nota_pengeluaran` di disk `public`, menimpa nilai `$data['bukti_nota']` dengan path simpanan, lalu menyimpannya lewat `Pengeluaran::create($data)`.
- Fungsi: Merekam transaksi kas keluar baru beserta bukti fisik nota digitalnya.
- Kegunaan: Dipakai admin setiap kali mengeluarkan dana kost seperti pembelian alat kebersihan, token listrik, atau biaya tukang.
- Manfaat & Dampak: Menyeragamkan folder penyimpanan `nota_pengeluaran` pada disk `public` dengan nota potongan kerusakan dari `PenyewaController::processCheckout()` membuat semua bukti kas keluar terorganisasi di satu direktori.

#### Baris 181-221: Method show, edit, dan update pengeluaran dengan proteksi path nota lama
```php
    /**
     * Display the specified resource.
     */
    public function show(Pengeluaran $pengeluaran): View
    {
        return view('admin.pengeluaran.show', compact('pengeluaran'));
    }

    /**
     * Show the form for editing the specified resource.
     */
    public function edit(Pengeluaran $pengeluaran): View
    {
        return view('admin.pengeluaran.edit', compact('pengeluaran'));
    }

    /**
     * Update the specified resource in storage.
     */
    public function update(UpdatePengeluaranRequest $request, Pengeluaran $pengeluaran): RedirectResponse
    {
        $data = $request->validated();

        if ($request->hasFile('bukti_nota')) {
            // Delete old file if exists
            if ($pengeluaran->bukti_nota && Storage::disk('public')->exists($pengeluaran->bukti_nota)) {
                Storage::disk('public')->delete($pengeluaran->bukti_nota);
            }

            $file = $request->file('bukti_nota');
            $path = $file->store('nota_pengeluaran', 'public');
            $data['bukti_nota'] = $path;
        } else {
            unset($data['bukti_nota']);
        }

        $pengeluaran->update($data);

        return redirect()->route('admin.pengeluaran.index')
            ->with('success', 'Pencatatan pengeluaran berhasil diperbarui.');
    }
```
- Arti: `show()` dan `edit()` merender tampilan detail serta form edit menggunakan Route Model Binding. `update()` memvalidasi input via `UpdatePengeluaranRequest`; jika ada file `bukti_nota` baru, berkas lama dihapus terlebih dahulu dari disk `public` lalu berkas baru disimpan. Jika tidak ada file baru yang diunggah, key `bukti_nota` dihapus dari `$data` menggunakan `unset($data['bukti_nota'])` sebelum `$pengeluaran->update($data)`.
- Fungsi: Melindungi path foto nota yang sudah ada agar tidak tertimpa nilai `null` ketika admin hanya mengubah nominal, tanggal, atau keterangan tanpa mengunggah ulang gambar.
- Kegunaan: Memperbaiki kesalahan input data pengeluaran atau mengganti foto struk yang buram.
- Manfaat & Dampak: Baris `unset($data['bukti_nota'])` mencegah hilangnya referensi nota lama secara diam-diam saat validasi mengizinkan `bukti_nota` bernilai nullable.

#### Baris 223-237: Method destroy untuk menghapus pengeluaran beserta berkas notanya
```php
    /**
     * Remove the specified resource from storage.
     */
    public function destroy(Pengeluaran $pengeluaran): RedirectResponse
    {
        if ($pengeluaran->bukti_nota && Storage::disk('public')->exists($pengeluaran->bukti_nota)) {
            Storage::disk('public')->delete($pengeluaran->bukti_nota);
        }

        $pengeluaran->delete();

        return redirect()->route('admin.pengeluaran.index')
            ->with('success', 'Pencatatan pengeluaran berhasil dihapus.');
    }
}
```
- Arti: Mengecek apakah record memiliki path `bukti_nota` dan berkasnya eksis di disk `public`, menghapus file tersebut secara fisik, lalu menghapus baris `Pengeluaran` dari database.
- Fungsi: Membersihkan file gambar yatim bersamaan dengan penghapusan data di tabel `pengeluaran`.
- Kegunaan: Menghapus pencatatan pengeluaran yang ganda atau salah input.
- Manfaat & Dampak: Karena tabel `pengeluaran` di sini dihapus langsung (dan file fisik langsung ikut dihapus), pastikan catatan pengeluaran yang terhubung ke jejak checkout penyewa tidak dihapus sembarangan agar saldo kas keluar tetap selaras dengan riwayat deposit.

**Catatan Baris Kritis**
- Baris 78-84: Pemanggilan `\Carbon\Carbon::parse($tanggal_mulai)` dan `$tanggal_selesai` pada `exportPdf()` tidak divalidasi atau dibungkus `try-catch`; input query string tanggal yang cacat akan menimbulkan HTTP 500.
- Baris 92-95: Menggunakan `new \Dompdf\Dompdf()` secara langsung alih-alih `PdfGeneratorInterface`, sehingga konfigurasi terpusat dan mock pengujian PDF generator tidak berlaku di controller ini.
- Baris 133-140: Nilai teks bebas dari `nama_pengeluaran` dan `keterangan` langsung ditulis ke CSV lewat `fputcsv()` tanpa sanitasi awalan karakter rumus (`=`, `+`, `-`, `@`); jika admin atau pihak lain memasukkan awalan formula, membuka file di Excel berpotensi memicu CSV formula injection.

---

## `app/Http/Controllers/Admin/LaporanController.php` (331 baris)

**Konteks File**
Controller ini menggerakkan modul pelaporan keuangan dan neraca kas kost pada rute `GET /admin/laporan` (`admin.laporan.index`), `GET /admin/laporan/export-pdf` (`admin.laporan.exportPdf`), dan `GET /admin/laporan/export-excel` (`admin.laporan.exportExcel`). Kelas ini menyatukan tiga sumber data keuangan utama (`Tagihan`, `Reservasi`, dan `Pengeluaran`) untuk menghitung total arus kas masuk, total kas keluar, serta saldo bersih bulanan maupun tahunan, lalu merendernya ke tabel halaman admin, dokumen PDF via `PdfGeneratorInterface`, serta file CSV spreadsheet.

### Bedah Per Baris / Blok Kode

#### Baris 1-18: Namespace, impor dependensi, dan constructor dependency injection
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Tagihan;
use App\Models\Reservasi;
use App\Services\PdfGeneratorInterface;
use Illuminate\Http\Request;

class LaporanController extends Controller
{
    /**
     * Create a new controller instance.
     */
    public function __construct(protected PdfGeneratorInterface $pdfGenerator)
    {
    }
```
- Arti: Mendefinisikan `LaporanController` di namespace admin, mengimpor model `Tagihan` dan `Reservasi` serta kontrak `PdfGeneratorInterface`, lalu menyuntikkan generator PDF lewat constructor property promotion.
- Fungsi: Mengabstraksi proses render HTML-ke-PDF sehingga controller laporan tidak terikat langsung pada implementasi Dompdf.
- Kegunaan: Menjadi fondasi mesin pelaporan dan ekspor buku besar bulanan kost.
- Manfaat & Dampak: Lebih mudah dites pada feature test karena `PdfGeneratorInterface` bisa di-mock untuk menguji struktur payload tanpa menjalankan render PDF berat berulang kali.

#### Baris 20-55: Helper private getTagihanQuery dengan pemisahan status terlambat dan pending
```php
    /**
     * Helper to get filtered tagihan query builder based on request parameters.
     */
    private function getTagihanQuery(Request $request)
    {
        $query = Tagihan::with(['penyewa.user', 'penyewa.kamar']);

        // Filter periode bulan
        if ($request->filled('bulan')) {
            $query->where('periode_bulan', $request->bulan);
        }

        // Filter periode tahun
        if ($request->filled('tahun')) {
            $query->where('periode_tahun', $request->tahun);
        }

        // Filter status tagihan
        if ($request->filled('status')) {
            if ($request->status === 'terlambat') {
                $query->where('status', 'pending')
                      ->whereDate('tanggal_jatuh_tempo', '<', today())
                      ->where('bulan_keterlambatan', '>', 0);
            } elseif ($request->status === 'pending') {
                $query->where('status', 'pending')
                      ->where(function ($q) {
                          $q->whereDate('tanggal_jatuh_tempo', '>=', today())
                            ->orWhere('bulan_keterlambatan', 0);
                      });
            } else {
                $query->where('status', $request->status);
            }
        }

        return $query->orderBy('created_at', 'desc');
    }
```
- Arti: Membangun query `Tagihan` dengan eager load `penyewa.user` dan `penyewa.kamar`, filter opsional `periode_bulan` dan `periode_tahun`, serta logika filter `status` khusus: filter `'terlambat'` mencari baris berstatus `'pending'` yang sudah lewat `today()` dan memiliki `bulan_keterlambatan > 0`; filter `'pending'` mencari status `'pending'` yang belum lewat jatuh tempo atau `bulan_keterlambatan = 0`; selain itu langsung mencocokkan nilai `status` (misalnya `'lunas'`).
- Fungsi: Menyelaraskan definisi tagihan terlambat pada tampilan laporan dengan skema penyimpanan sistem yang tetap menaruh status `'pending'` selama tagihan belum dibayar dan menandai keterlambatan lewat `tanggal_jatuh_tempo` serta `bulan_keterlambatan`.
- Kegunaan: Memberikan hasil penyaringan tagihan yang seragam di halaman indeks laporan, cetak PDF, dan unduh CSV.
- Manfaat & Dampak: Pengurutan `orderBy('created_at', 'desc')` menampilkan transaksi terbaru di baris atas. Catatan penting pada baris 39-42: jika di database ada baris yang secara eksplisit memiliki kolom `status = 'terlambat'` (seperti yang dicek di `AdminCalendarController` dan `PenyewaController::processCheckout`), filter `'terlambat'` di sini hanya menyaring `where('status', 'pending')`, sehingga baris dengan nilai literal `'terlambat'` tidak akan ikut terjaring.

#### Baris 57-91: Helper query dan eksekusi koleksi untuk tagihan serta pengeluaran
```php
    /**
     * Helper to get filtered tagihan list based on request parameters.
     */
    private function getFilteredTagihan(Request $request)
    {
        return $this->getTagihanQuery($request)->get();
    }

    /**
     * Helper to get filtered pengeluaran query builder based on request parameters.
     */
    private function getPengeluaranQuery(Request $request)
    {
        $query = \App\Models\Pengeluaran::query();

        // Filter periode bulan
        if ($request->filled('bulan')) {
            $query->whereMonth('tanggal_pengeluaran', $request->bulan);
        }

        // Filter periode tahun
        if ($request->filled('tahun')) {
            $query->whereYear('tanggal_pengeluaran', $request->tahun);
        }

        return $query->orderBy('tanggal_pengeluaran', 'desc');
    }

    /**
     * Helper to get filtered pengeluaran list based on request parameters.
     */
    private function getFilteredPengeluaran(Request $request)
    {
        return $this->getPengeluaranQuery($request)->get();
    }
```
- Arti: `getFilteredTagihan()` mengeksekusi `getTagihanQuery()->get()`. `getPengeluaranQuery()` membangun query `Pengeluaran` dengan filter `whereMonth` dan `whereYear` pada kolom `tanggal_pengeluaran` lalu mengurutkan descending, sedangkan `getFilteredPengeluaran()` mengeksekusinya menjadi `Collection`.
- Fungsi: Memisahkan query builder (yang bisa dipaginasi atau di-`sum()` langsung di SQL) dari eksekusi `get()` (yang dipakai saat ekspor seluruh baris).
- Kegunaan: Menyinkronkan periode bulan dan tahun antara tabel pemasukan tagihan dan tabel pengeluaran operasional pada satu filter yang sama.
- Manfaat & Dampak: Karena `whereMonth()` dan `whereYear()` memanggil fungsi SQL pada kolom `tanggal_pengeluaran`, pada tabel berukuran sangat besar query ini tidak memakai indeks B-Tree secara optimal dibandingkan rentang `BETWEEN`, walau untuk skala data kost bulanan kinerjanya tetap cepat.

#### Baris 93-107: Helper cursor untuk iterasi hemat memori
```php
    /**
     * Helper to get filtered tagihan list as a cursor.
     */
    private function getFilteredTagihanCursor(Request $request)
    {
        return $this->getTagihanQuery($request)->cursor();
    }

    /**
     * Helper to get filtered pengeluaran list as a cursor.
     */
    private function getFilteredPengeluaranCursor(Request $request)
    {
        return $this->getPengeluaranQuery($request)->cursor();
    }
```
- Arti: Menyediakan dua helper private yang mengembalikan `LazyCollection` (`->cursor()`) untuk query tagihan dan pengeluaran.
- Fungsi: Dirancang untuk kebutuhan streaming data besar satu per satu tanpa memuat seluruh baris sekaligus ke RAM.
- Kegunaan: Sisa atau persiapan optimasi memori bagi fitur ekspor CSV laporan keuangan.
- Manfaat & Dampak: Saat ini kedua method ini tidak dipanggil di mana pun di dalam `LaporanController` (metode `exportExcel` di baris 238-239 masih memanggil `getFilteredTagihan` dan `getFilteredPengeluaran` yang memakai `->get()`).

#### Baris 109-151: Helper private calculateCashFlowSummary untuk menghitung neraca arus kas
```php
    /**
     * Helper to calculate cash flow summary (total masuk, keluar, saldo bersih).
     */
    private function calculateCashFlowSummary(Request $request): array
    {
        $bulan = $request->input('bulan');
        $tahun = $request->input('tahun');

        $tagihanAllPeriod = Tagihan::query();
        if ($bulan) {
            $tagihanAllPeriod->where('periode_bulan', $bulan);
        }
        if ($tahun) {
            $tagihanAllPeriod->where('periode_tahun', $tahun);
        }
        $totalMasukPokok = $tagihanAllPeriod->where('status', 'lunas')->sum('nominal_total');

        $reservasiDpQuery = Reservasi::where('is_dp', true)
            ->whereIn('status', ['dp', 'dikonfirmasi']);
        if ($bulan) {
            $reservasiDpQuery->whereMonth('tanggal_mulai', $bulan);
        }
        if ($tahun) {
            $reservasiDpQuery->whereYear('tanggal_mulai', $tahun);
        }
        $totalReservasiDp = $reservasiDpQuery->sum('nominal_dp');

        $reservasiFullQuery = Reservasi::where('is_dp', false)
            ->whereIn('status', ['lunas']);
        if ($bulan) {
            $reservasiFullQuery->whereMonth('tanggal_mulai', $bulan);
        }
        if ($tahun) {
            $reservasiFullQuery->whereYear('tanggal_mulai', $tahun);
        }
        $totalReservasiFull = $reservasiFullQuery->sum('total_harga');

        $totalMasuk = $totalMasukPokok + $totalReservasiDp + $totalReservasiFull;
        $totalKeluar = $this->getPengeluaranQuery($request)->sum('nominal');
        $saldoBersih = $totalMasuk - $totalKeluar;

        return compact('totalMasuk', 'totalKeluar', 'saldoBersih');
    }
```
- Arti: Menghitung ringkasan arus kas berdasarkan filter `bulan` dan `tahun` (sengaja mengabaikan filter `status` tagihan agar neraca kas selalu mencerminkan uang masuk riil). Total pemasukan merupakan penjumlahan dari tiga komponen: (1) `sum('nominal_total')` seluruh `Tagihan` berstatus `'lunas'`, (2) `sum('nominal_dp')` dari `Reservasi` bertipe DP (`is_dp = true`) yang berstatus `'dp'` atau `'dikonfirmasi'`, dan (3) `sum('total_harga')` dari `Reservasi` non-DP (`is_dp = false`) yang masih berstatus `'lunas'`. Total pengeluaran diambil dari `getPengeluaranQuery()->sum('nominal')`, lalu `$saldoBersih = $totalMasuk - $totalKeluar`.
- Fungsi: Menghindari perhitungan ganda (double counting) pada alur transisi reservasi ke penyewa: untuk reservasi full payment, uangnya dihitung dari tabel `reservasi` selama statusnya masih `'lunas'`, lalu begitu admin mengonfirmasi (status berubah ke `'dikonfirmasi'`), uang tersebut berpindah dihitung melalui baris `Tagihan` lunas yang dibuat oleh `BillingService::injectLunasPenuh()`. Sementara untuk reservasi DP, uang muka (`nominal_dp`) tidak dimasukkan ke `Tagihan` (hanya `nominal_sisa` yang dibuatkan tagihan), sehingga `nominal_dp` tetap dihitung dari tabel `reservasi` baik saat statusnya `'dp'` maupun sudah `'dikonfirmasi'`.
- Kegunaan: Mengisi tiga kartu ringkasan keuangan (Total Pemasukan, Total Pengeluaran, Saldo Bersih) di halaman web, dokumen PDF, dan ringkasan bawah CSV.
- Manfaat & Dampak: Semua agregasi `sum()` dieksekusi langsung di SQL sehingga akurat dan ringan. Meski begitu, ada celah konsistensi periode: `Tagihan` difilter berdasarkan `periode_bulan`/`periode_tahun`, sementara `Reservasi` difilter berdasarkan `tanggal_mulai`, dan `Pengeluaran` berdasarkan `tanggal_pengeluaran`. Bila seorang penyewa melakukan DP di bulan Maret untuk `tanggal_mulai` bulan April, penerimaan DP tersebut baru muncul pada laporan periode April.

#### Baris 153-171: Method index dengan paginasi ganda independen dalam satu halaman
```php
    /**
     * Display a listing of the reports.
     */
    public function index(Request $request)
    {
        $tagihanQuery = $this->getTagihanQuery($request);
        $pengeluaranQuery = $this->getPengeluaranQuery($request);

        $summary = $this->calculateCashFlowSummary($request);

        // Paginasi server-side (10 entri per halaman)
        $tagihan = $tagihanQuery->paginate(10, ['*'], 'page_tagihan')->withQueryString();
        $pengeluaran = $pengeluaranQuery->paginate(10, ['*'], 'page_pengeluaran')->withQueryString();

        return view('admin.laporan.index', array_merge(
            compact('tagihan', 'pengeluaran'),
            $summary
        ));
    }
```
- Arti: Mengambil kedua query builder, menghitung ringkasan kas `$summary`, memaginasi masing-masing 10 baris memakai nama parameter query halaman terpisah (`page_tagihan` dan `page_pengeluaran`) beserta `withQueryString()`, lalu menggabungkan variabelnya dengan `array_merge()` untuk merender `admin.laporan.index`.
- Fungsi: Argumen ketiga pada `paginate(10, ['*'], 'page_tagihan')` membuat kedua tabel memiliki state halaman independen di URL (misalnya `?page_tagihan=2&page_pengeluaran=3`), sehingga berpindah ke halaman 2 di tabel tagihan tidak mereset posisi halaman tabel pengeluaran ke halaman 1.
- Kegunaan: Menampilkan dasbor laporan keuangan lengkap berisi kartu ringkasan arus kas serta dua tabel rincian (pemasukan tagihan dan pengeluaran operasional) dalam satu halaman.
- Manfaat & Dampak: Jika nama parameter halaman tidak dibedakan (sama-sama default `'page'`), mengklik "Next" di salah satu tabel akan ikut menggeser tabel lainnya secara bersamaan.

#### Baris 173-231: Method exportPdf untuk menyusun laporan keuangan PDF A4 landscape
```php
    /**
     * Export reports to PDF format.
     */
    public function exportPdf(Request $request)
    {
        $tagihan = $this->getFilteredTagihan($request);
        $pengeluaran = $this->getFilteredPengeluaran($request);
        $summary = $this->calculateCashFlowSummary($request);

        $bulan = $request->bulan;
        $tahun = $request->tahun;
        $status = $request->status;

        // Hitung total data tabel secara server-side
        $totalPokokTabel = $tagihan->sum('nominal_pokok');
        $totalDendaTabel = $tagihan->sum('nominal_denda');
        $totalTotalTabel = $tagihan->sum('nominal_total');
        $totalPengeluaranTabel = $pengeluaran->sum('nominal');

        // Susun teks filter secara server-side
        $bulanList = [
            1 => 'Januari', 2 => 'Februari', 3 => 'Maret', 4 => 'April',
            5 => 'Mei', 6 => 'Juni', 7 => 'Juli', 8 => 'Agustus',
            9 => 'September', 10 => 'Oktober', 11 => 'November', 12 => 'Desember'
        ];
        $bulanNama = $request->filled('bulan') ? ($bulanList[(int)$bulan] ?? null) : null;
        $filterPeriode = 'Semua Periode';
        if ($bulanNama && $tahun) {
            $filterPeriode = $bulanNama . ' ' . $tahun;
        } elseif ($tahun) {
            $filterPeriode = 'Tahun ' . $tahun;
        } elseif ($bulanNama) {
            $filterPeriode = 'Bulan ' . $bulanNama;
        }

        $filterStatus = $status ? ucfirst($status) : 'Semua Status';
        $appName = \App\Models\Setting::get('logo_text', 'Asri Boarding House');

        $pdfOutput = $this->pdfGenerator->generate(
            'pdf.laporan-keuangan',
            array_merge(
                compact(
                    'tagihan', 'pengeluaran', 'bulan', 'tahun', 'status',
                    'totalPokokTabel', 'totalDendaTabel', 'totalTotalTabel',
                    'totalPengeluaranTabel', 'filterPeriode', 'filterStatus', 'appName'
                ),
                $summary
            ),
            'A4',
            'landscape'
        );

        return response()->streamDownload(function () use ($pdfOutput) {
            echo $pdfOutput;
        }, 'laporan-keuangan.pdf', [
            'Content-Type' => 'application/pdf',
            'Content-Disposition' => 'attachment; filename="laporan-keuangan.pdf"',
        ]);
    }
```
- Arti: Mengambil seluruh data tagihan dan pengeluaran sesuai filter beserta `$summary`, menjumlahkan subtotal tiap kolom tabel (`totalPokokTabel`, `totalDendaTabel`, `totalTotalTabel`, `totalPengeluaranTabel`) di sisi server, memetakan angka bulan 1-12 menjadi nama bulan bahasa Indonesia untuk membentuk label `$filterPeriode` dan `$filterStatus`, mengambil nama kost dari `Setting`, lalu menyerahkannya ke `$this->pdfGenerator->generate('pdf.laporan-keuangan', ..., 'A4', 'landscape')` dan mengirim output biner sebagai unduhan `laporan-keuangan.pdf`.
- Fungsi: Memisahkan kalkulasi total footer tabel dari template Blade PDF agar view `pdf.laporan-keuangan` tetap bersih dan hanya fokus merender tampilan cetak.
- Kegunaan: Menghasilkan laporan keuangan resmi siap cetak atau dikirim via email/WhatsApp kepada pemilik usaha kost.
- Manfaat & Dampak: Pemakaian `$bulanList` secara eksplisit menjamin nama bulan selalu tampil dalam bahasa Indonesia tanpa bergantung pada konfigurasi locale sistem operasi server (yang di Windows/Linux sering berbeda).

#### Baris 233-266: Method exportExcel bagian persiapan data dan penulisan header metadata CSV
```php
    /**
     * Export reports to Excel format.
     */
    public function exportExcel(Request $request)
    {
        $tagihan = $this->getFilteredTagihan($request);
        $pengeluaran = $this->getFilteredPengeluaran($request);
        $summary = $this->calculateCashFlowSummary($request);

        $totalMasuk = $summary['totalMasuk'];
        $totalKeluar = $summary['totalKeluar'];
        $saldoBersih = $summary['saldoBersih'];

        $bulanList = [
            1 => 'Januari', 2 => 'Februari', 3 => 'Maret', 4 => 'April',
            5 => 'Mei', 6 => 'Juni', 7 => 'Juli', 8 => 'Agustus',
            9 => 'September', 10 => 'Oktober', 11 => 'November', 12 => 'Desember'
        ];
        $namaBulan = $request->filled('bulan') ? ($bulanList[(int)$request->bulan] ?? $request->bulan) : 'Semua';

        return response()->streamDownload(function () use ($tagihan, $pengeluaran, $totalMasuk, $totalKeluar, $saldoBersih, $request, $namaBulan) {
            // Add UTF-8 BOM
            echo "\xEF\xBB\xBF";

            $handle = fopen('php://output', 'w');

            // Header & Metadata
            fputcsv($handle, ["LAPORAN KEUANGAN & NERACA KAS KOST"]);
            fputcsv($handle, ["Tanggal Cetak", now()->format('d-m-Y H:i:s')]);
            fputcsv($handle, ["Filter - Bulan", $namaBulan]);
            fputcsv($handle, ["Filter - Tahun", $request->tahun ?: 'Semua']);
            fputcsv($handle, ["Filter - Status Tagihan", $request->status ? ucfirst($request->status) : 'Semua']);
            fputcsv($handle, []);
```
- Arti: Mengambil koleksi `$tagihan`, `$pengeluaran`, dan angka ringkasan arus kas, menerjemahkan nomor bulan ke nama bulan Indonesia, lalu membuka stream CSV dengan UTF-8 BOM (`\xEF\xBB\xBF`) dan menuliskan judul laporan beserta empat baris metadata filter aktif.
- Fungsi: Memberikan konteks periode dan waktu cetak langsung di baris atas lembar kerja spreadsheet agar berkas arsip tidak membingungkan ketika dibuka kembali beberapa bulan kemudian.
- Kegunaan: Mempersiapkan ekspor gabungan pembukuan pemasukan, pengeluaran, dan saldo bersih dalam satu lembar CSV.
- Manfaat & Dampak: Penambahan UTF-8 BOM memastikan Excel langsung mengenali karakter UTF-8. Namun karena seluruh `$tagihan` dan `$pengeluaran` sudah dimuat penuh di memori sebelum masuk closure `streamDownload()`, helper `cursor()` yang tersedia di baris 96-107 belum termanfaatkan.

#### Baris 267-300: Method exportExcel bagian penulisan tabel arus kas masuk (tagihan)
```php
            // Output CSV Header - Pemasukan
            fputcsv($handle, ["LAPORAN ARUS KAS MASUK (PEMASUKAN TAGIHAN)"]);
            fputcsv($handle, ["ID", "Order ID", "Periode", "Penyewa", "Nomor Kamar", "Sewa Pokok (Rp)", "Denda (Rp)", "Total Tagihan (Rp)", "Metode Pembayaran", "Status"]);

            // Output data rows - Pemasukan
            foreach ($tagihan as $t) {
                $periode = ($t->periode_bulan && $t->periode_tahun) ? sprintf('%02d/%d', $t->periode_bulan, $t->periode_tahun) : '-';
                $namaUser = $t->penyewa?->user?->nama ?? '-';
                
                // Format metode pembayaran
                $metode = '-';
                if ($t->metode_pembayaran) {
                    $metode = ($t->metode_pembayaran === 'cash') ? 'Tunai/Cash' : ucfirst($t->metode_pembayaran);
                }
                
                // Format status
                $status = ucfirst($t->status ?? '');

                fputcsv($handle, [
                    $t->id,
                    $t->order_id ?? '-',
                    $periode,
                    $namaUser,
                    $t->penyewa?->kamar?->nomor_kamar ?? '-',
                    (int) ($t->nominal_pokok ?? 0),
                    (int) ($t->nominal_denda ?? 0),
                    (int) ($t->nominal_total ?? 0),
                    $metode,
                    $status
                ]);
            }

            fputcsv($handle, []);
```
- Arti: Menulis judul seksi arus kas masuk dan 10 header kolom, lalu meloop setiap tagihan sambil memformat periode dua digit bulan (`sprintf('%02d/%d', ...)`), mengambil nama penyewa dan nomor kamar dengan nullsafe operator, mempercantik label `'cash'` menjadi `'Tunai/Cash'`, serta menulis nominal pokok, denda, dan total sebagai integer.
- Fungsi: Menyajikan rincian seluruh tagihan sesuai filter ke dalam bagian pertama file CSV.
- Kegunaan: Memungkinkan audit detail per penyewa, per kamar, dan per metode bayar di Excel.
- Manfaat & Dampak: Nullsafe chaining `$t->penyewa?->user?->nama ?? '-'` mencegah fatal error jika suatu tagihan lama terhubung ke data penyewa/user yang bermasalah.

#### Baris 301-331: Method exportExcel bagian arus kas keluar, ringkasan neraca kas, dan komentar penutup
```php
            // Output CSV Header - Pengeluaran
            fputcsv($handle, ["LAPORAN ARUS KAS KELUAR (REKAPITULASI PENGELUARAN OPERASIONAL)"]);
            fputcsv($handle, ["ID", "Tanggal Pengeluaran", "Nama Pengeluaran", "Kategori", "Nominal (Rp)", "Keterangan"]);

            // Output data rows - Pengeluaran
            foreach ($pengeluaran as $p) {
                fputcsv($handle, [
                    $p->id,
                    $p->tanggal_pengeluaran ? $p->tanggal_pengeluaran->format('Y-m-d') : '-',
                    $p->nama_pengeluaran ?? '-',
                    strtoupper($p->kategori ?? ''),
                    (int) ($p->nominal ?? 0),
                    $p->keterangan ?: '-'
                ]);
            }

            fputcsv($handle, []);
            fputcsv($handle, ["RINGKASAN NERACA KAS BULANAN"]);
            fputcsv($handle, ["Total Arus Kas Masuk (Penerimaan Lunas) (Rp)", (int) $totalMasuk]);
            fputcsv($handle, ["Total Arus Kas Keluar (Total Pengeluaran) (Rp)", (int) $totalKeluar]);
            fputcsv($handle, ["Saldo Bersih Akhir (Rp)", (int) $saldoBersih]);

            fclose($handle);
        }, 'laporan-keuangan.csv', [
            'Content-Type' => 'text/csv; charset=utf-8',
            'Content-Disposition' => 'attachment; filename="laporan-keuangan.csv"',
        ]);
    }
}

// Reporting Controller: Monthly revenue, expense, and net profit ledger export engines.
```
- Arti: Menulis seksi kedua berupa tabel pengeluaran (6 kolom), diikuti baris pemisah kosong dan seksi ketiga berupa ringkasan neraca kas (Total Arus Kas Masuk, Total Arus Kas Keluar, dan Saldo Bersih Akhir dalam integer rupiah), menutup file handle `php://output`, lalu mengirim respons dengan header CSV UTF-8. Baris 331 adalah komentar ringkasan fungsi controller.
- Fungsi: Menyatukan tiga blok informasi utama (pemasukan, pengeluaran, dan rekap saldo bersih) ke dalam satu berkas unduhan `laporan-keuangan.csv`.
- Kegunaan: Memberi laporan akhir periode yang lengkap kepada pengelola atau pemilik kost tanpa harus menggabungkan file ekspor tagihan dan pengeluaran secara manual.
- Manfaat & Dampak: Karena bagian pemasukan di CSV hanya menampilkan daftar `Tagihan` sementara `$totalMasuk` di bagian ringkasan ikut menjumlahkan penerimaan `Reservasi` (DP dan reservasi full payment yang belum dikonfirmasi), jumlah manual baris tabel tagihan di Excel bisa lebih kecil daripada angka `"Total Arus Kas Masuk"` di baris ringkasan apabila pada periode tersebut terdapat penerimaan DP atau reservasi lunas yang belum dikonfirmasi.

**Catatan Baris Kritis**
- Baris 39-42: Filter status `'terlambat'` pada `getTagihanQuery()` mengunci `where('status', 'pending')` bersama `tanggal_jatuh_tempo < today()` dan `bulan_keterlambatan > 0`; apabila ada baris tagihan di database yang berstatus literal `'terlambat'`, baris tersebut tidak akan muncul pada filter `'terlambat'` di halaman laporan.
- Baris 117-146: `calculateCashFlowSummary()` menggabungkan tiga sumber pemasukan dengan dasar pengelompokan periode berbeda (`periode_bulan`/`periode_tahun` untuk `Tagihan`, `tanggal_mulai` untuk `Reservasi`, dan `tanggal_pengeluaran` untuk `Pengeluaran`) serta menjumlahkan DP reservasi (`nominal_dp`) yang tidak tampil di tabel rincian tagihan, sehingga angka ringkasan bisa berbeda dari penjumlahan visual tabel tagihan.
- Baris 136-137: Query `$reservasiFullQuery` hanya mengambil status `['lunas']` agar tidak double count setelah `TransisiPenyewaService` memindahkannya menjadi `Tagihan` lunas dan mengubah status reservasi ke `'dikonfirmasi'`; jangan menambahkan `'dikonfirmasi'` ke array tersebut tanpa mengubah logika `BillingService::injectLunasPenuh()`, atau pemasukan full payment akan terhitung dua kali.
- Baris 285-315: Seperti pada ekspor CSV lainnya, kolom teks bebas (`nama`, `nama_pengeluaran`, `keterangan`) tidak disanitasi dari awalan karakter formula spreadsheet (`=`, `+`, `-`, `@`), sehingga tetap memiliki risiko CSV formula injection jika dibuka langsung di Excel.
